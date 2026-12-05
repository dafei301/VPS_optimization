# DMIT LAX.EB.CORONA + macOS/iOS Surge 端到端联合调优方案（02-tuning-plan）

- **制定时间**：2026-12-03
- **设计状态**：方案设计阶段（尚未对 VPS 或 Mac 执行任何写入/修改）
- **核心目标**：在 **1 vCPU / 965 MiB RAM** 硬件约束下，最大化逼近本地 **500 Mbps 下行 / 50 Mbps 上行** 能力，优先保证 **长期稳定、零 OOM 风险、低重传、低抖动**。

---

## 一、补充实测依据（Mac 本地与线上连接画像）

在设计方案前，已对本地 MacBook Pro（`macOS 27.2.1` / `Darwin 27.2.0` / Apple Silicon）及 VPS 当前活跃 Snell 连接（`ss -tin`）做了只读核查，获得 5 项关键实证：

1. **双栈实测延迟与当前连接分布**：
   - 本地 `ping` IPv4（`<VPS_IPv4>`）：`avg 167.7 ms`（`stddev 2.2 ms`, 0% 丢包）；VPS 侧实测 TCP `minrtt = 142–149 ms`。
   - 本地 `ping6` IPv6（`<VPS_IPv6>`）：`avg 149.2 ms`（`stddev 7.9 ms`, 0% 丢包）。
   - **关键发现**：VPS 当前有 **20 条 IPv4** Snell 活跃连接，但 **0 条 IPv6** 连接 —— 说明客户端侧尚未真正跑起双栈择优（需核对 Surge `ipv6 = true` 与策略 `ip-version = dual`）。
2. **macOS 27 窗口缩放实证（打破网传误区）**：
   - 本地 `sysctl` 显示 `net.inet.tcp.win_scale_factor = 3`，但 `doautorcvbuf = 1` 且 `autorcvbufmax = 16777216`（16 MiB）、`kern.ipc.maxsockbuf = 33554432`（32 MiB）。
   - VPS 侧 `ss -tin` 实测来自 Mac 的连接已自动协商为 **`wscale:8,7`**（即 Mac 端窗口缩放为 $2^8 = 256$，最大接收窗口 **16 MiB**；VPS 端为 $2^7 = 128$，上限 8 MiB），证明 **macOS 27 无需强改 `win_scale_factor`**。
   - 同时观测到一条 `wscale:6,7` 连接（对应 iPhone iOS 端默认 4 MiB 接收窗口上限）。
3. **初始接收窗口与空闲慢启动实证**：
   - `ss -tin` 显示新建/轻量连接的对端通告窗口普遍停在 `snd_wnd: 131072`（对应 macOS 默认 `recvspace = 131072` = 128 KiB）。
   - 空闲连接实测出现 `cwnd: 4`（受 `tcp_slow_start_after_idle = 1` 及空闲重置影响），印证了停顿后重新爬坡的体感来源。
4. **路径 MSS 与轻度乱序实证**：
   - 活跃连接 `pmtu: 1500`，但实际协商 `mss: 1388`（国内移动家宽/CGNAT 典型 MSS clamping），且存在一定乱序（`reord_seen` 可达 90–100，但重传率仅 0.027%），证明 **SACK + Timestamps + Linux 6.12 RACK-TLP + BBR 组合极为关键，绝对不可关闭**。
5. **macOS 端已默认开启的特性**：
   - `net.inet.tcp.fastopen = 3`、`pmtud_blackhole_detection = 1`、`sack = 1`、`tso = 1`、`delayed_ack = 3`、`autosndbufmax = 4194304`（4 MiB，已是 50M 上行 BDP 0.89 MiB 的 4.5 倍），且 Surge `utun4`（MTU `4000`，支持 `TSO4/TSO6/CHANNEL_IO`）已配置 IPv6 VIF。

---

## 二、全链路数学模型与 1GB 内存红线预算

### 2.1 带宽延迟积（BDP）计算

按实测 RTT `150–165 ms`（取 `160 ms` 留出抖动余量）：
- **下行（VPS → 客户端，500 Mbps）**：
  $$\text{BDP}_{\text{down}} = \frac{500 \times 10^6 \times 0.16}{8} = 10,000,000\text{ B} \approx \mathbf{9.54\text{ MiB}}$$
- **上行（客户端 → VPS，50 Mbps）**：
  $$\text{BDP}_{\text{up}} = \frac{50 \times 10^6 \times 0.16}{8} = 1,000,000\text{ B} \approx \mathbf{0.95\text{ MiB}}$$
- **回源段（美东 65ms / 欧洲 140ms → DMIT LAX，500 Mbps）**：
  - 美东 → LAX：$\text{BDP} \approx 3.88\text{ MiB}$；欧洲 → LAX：$\text{BDP} \approx 8.34\text{ MiB}$。

### 2.2 双端缓冲与 1GB 内存安全边界

- **发送端（VPS `tcp_wmem` max = `16 MiB`）↔ 接收端（Mac `autorcvbufmax` = `16 MiB`）精确对称**：
  - 16 MiB 窗口在 160 ms RTT 下理论单流上限达 $16\text{ MiB} / 0.16\text{ s} \approx 838\text{ Mbps}$；扣除 Linux `sk_buff` 元数据开销（TSO 合并后约 15–25%）后，单流仍可稳定支撑 **600+ Mbps**，足以覆盖 500 Mbps 且留出 BBR `cwnd` 增益余量。
  - Linux `tcp_wmem[2]` 是**动态上限而非预分配值**，轻量连接仍仅按 `tcp_wmem[1]`（64 KiB）起步。
- **接收端（VPS `tcp_rmem` max = `16 MiB`）**：
  - 在 `tcp_adv_win_scale = 1` 下，16 MiB 对应最大通告窗口 **8 MiB**（`wscale = 8`），既完全覆盖 50M 上行，又确保美东/欧洲单流回源不被 3 MiB 窗口卡死。
- **防内存膨胀双保险（`tcp_notsent_lowat` + `tcp_mem`）**：
  - **`tcp_notsent_lowat = 262144`（256 KiB）**：500 Mbps 速率为 `62.5 KB/ms`，256 KiB ≈ **4.1 ms** 线速缓冲。既能吸收 1 vCPU KVM 调度抖动防止 BBR pacing 饿死（`app_limited`），又把代理“高速回源 → 广域网”每条连接的未发送排队内存死锁在 256 KiB 以内（额外排队延迟 ≤ 4 ms）。
  - **`tcp_mem = 24576 32768 49152`（页，即 96 / 128 / 192 MiB）**：VPS 总内存 965 MiB（当前可用 695 MiB），系统基线+Snell 仅占 ~120 MiB 不可回收内存。将 TCP 协议栈总上限从默认 80.4 MiB 合理放宽至 **192 MiB**（占物理内存 < 20%），可从容承载 6–10 条并发高吞吐流而不触发 `TCPMemoryPressures`，同时留出 > 500 MiB 余量，彻底杜绝 OOM。

---

## 三、第一层：VPS 服务端调优方案（Debian 13 / Linux 6.12.95）

### 3.1 新增内核参数文件：`/etc/sysctl.d/99-dmit-proxy-opt.conf`

严格遵守**不重复 `/etc/sysctl.d/99-bbr-network.conf` 已有合理项**的原则（不重复写 `fq`、`bbr`、`vm.swappiness`、`kernel.panic`、`accept_ra`），仅增量写入以下经过实证的参数：

```ini
# /etc/sysctl.d/99-dmit-proxy-opt.conf
# Target: DMIT LAX.EB.CORONA (1C1G, 2Gbps) <-> China Mobile 500M/50M (~150-165ms RTT)

# 1. Socket & TCP 缓冲区（与 macOS 16MiB 接收窗口对称，兼顾 1GB RAM 安全上限）
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 131072 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
# TCP 全局内存水位（单位 4KB 页：96MiB / 128MiB / 192MiB，硬顶 <20% 物理内存防 OOM）
net.ipv4.tcp_mem = 24576 32768 49152

# 2. 代理低抖动与防 Bufferbloat（256KiB ≈ 500Mbps 下 4.1ms 线速缓冲，防 1vCPU 抖动饿死且控内存）
net.ipv4.tcp_notsent_lowat = 262144

# 3. 消除高 RTT 长连接/连接池（Surge reuse=true）空闲后的慢启动重置
net.ipv4.tcp_slow_start_after_idle = 0

# 4. 补齐服务端 TFO 位（bit0 客户端 + bit1 服务端 = 3），匹配 Snell v6 已开启的双栈 TFO
net.ipv4.tcp_fastopen = 3

# 5. 按需 PMTU 黑洞探测（1=仅检测到黑洞时启用，兼容移动 PPPoE/CGNAT MSS 1388 及 IPv6）
net.ipv4.tcp_mtu_probing = 1

# 6. 适度放宽 1vCPU 突发队列与半连接回收
net.core.netdev_max_backlog = 2500
net.ipv4.tcp_max_syn_backlog = 1024
net.ipv4.tcp_fin_timeout = 30
```

> **明确保持不变的合理默认项**：`somaxconn=4096`、`tcp_ecn=2`、`tcp_timestamps=1`、`tcp_sack=1`、`tcp_dsack=1`、`tcp_window_scaling=1`、`tcp_moderate_rcvbuf=1`、`tcp_adv_win_scale=1`、`rmem_default`/`wmem_default`（保持 208 KiB 防止空闲连接占内存）、`LimitNOFILE=65535`。

### 3.2 `/etc/sysctl.d/99-ipv6-privacy.conf` 保留与优化建议

- **尊重你的隐私意图**：保留 `use_tempaddr = 2` 以在**出站 IPv6** 时隐藏由 MAC 派生的 EUI-64 地址。
- **两项重要说明与微调**：
  1. 当前该文件在开机后创建且尚未重载，目前内核实际仍为 `use_tempaddr = 0`；执行 `sysctl --system` 后将正式生效。
  2. 原配置 `temp_prefered_lft = 3600`（1 小时）偏激进，会导致出站 IPv6 每小时更换源 IP，易触发部分 IPv6 站点风控/登录态失效。建议微调为 RFC 4941 标准日轮换：
     - `temp_prefered_lft = 86400`（24 小时）
     - `temp_valid_lft = 172800`（48 小时）
     - *(注：当前 `eth0` 的 MAC 前缀 `bc:24:11` 属于 Proxmox 虚拟化平台公共 OUI 而非物理硬件 MAC；若未来连**入站** DNS AAAA 也不希望含 EUI-64，则需改为在 `/64` 内配固定静态 IPv6 并同步修改域名 AAAA 记录，本次不改动入站地址以免断联。)*

### 3.3 清理 `tuned` 冲突并释放 32 MiB 内存

- `tuned`（`virtual-guest`）当前与 `99-bbr-network.conf` 的 `vm.swappiness`（30 vs 15）冲突，且独占 **31.8 MiB RSS**（Snell 的 3 倍），其磁盘预读/脏页策略对纯内存转发代理无实质收益。
- **建议动作**：停用并禁用 `tuned.service`（`systemctl disable --now tuned`），立即释放 ~32 MiB 物理内存并彻底消除 sysctl 覆写隐患。

### 3.4 Snell v6.0.0 服务端配置评估（`/etc/snell/snell-server.conf`）

- **暂不修改，保持当前配置**：
  - `listen = 0.0.0.0:<PORT>,[::]:<PORT>`（双栈监听正常）
  - `mode = default`（启用 Snell v6 基于 PSK 派生的协议多样性与流量整形；官方说明 `mode = unshaped` 约提升 10% 吞吐但关闭整形，仅当后续 500M 实测发现 1 vCPU 打满时才考虑评估，EPYC 9654 大概率远不达瓶颈）
  - `dns-ip-preference = prefer-ipv4`（保留最优：可规避部分目标站 IPv6 绕路及临时 IPv6 切换带来的会话波动，同时仍支持纯 IPv6 目标）
  - `1.1.1.1 / 1.0.0.1`（洛杉矶本地 Anycast 极低延迟，保持即可）

---

## 四、第二层：macOS 27.2.1（MacBook Pro）端调优方案

基于本地实测结果，**macOS 27 网络栈本身已高度现代且基本匹配 500M/50M 链路**，切忌照搬老旧 macOS（Monterey/Ventura 时代）的网传脚本！

### 4.1 明确不需要改动的项目（已验证合理）
- ❌ **不改 `net.inet.tcp.win_scale_factor`**：实测已自动协商 `wscale=8`（16 MiB）。
- ❌ **不改 `net.inet.tcp.delayed_ack`**：保持 Apple 自适应模式 `3`；设为 `0` 会使上行 ACK 包翻倍，反而在 500M/50M 非对称宽带上增加上行拥塞与抖动。
- ❌ **不改 `net.inet.tcp.fastopen`、`pmtud_blackhole_detection`、`autosndbufmax`**：均已处于理想值（`3`、`1`、`4 MiB`）。

### 4.2 精准且克制的 macOS 可选微调（两步策略）

- **策略 A（默认推荐，先零侵入验证）**：先仅落地服务端 + Surge 优化并做 500M 实测。因为 macOS 已有 `16 MiB` 自动接收缓冲，大概率仅靠服务端解除 `4 MiB tcp_wmem` 瓶颈即可逼近满速。
- **策略 B（若首包爬坡偏慢或单流在高抖动下顶到 16 MiB 天花板时启用）**：
  仅针对实测中观察到的两个真实参数做温和提升：
  ```bash
  # 将初始 TCP 接收/发送空间从 128 KiB 提升至 512 KiB / 256 KiB，加速 150ms 高 RTT 下的前 2 个 RTT 爬坡
  sudo sysctl -w net.inet.tcp.recvspace=524288
  sudo sysctl -w net.inet.tcp.sendspace=262144
  # 可选：若单流偶发触顶 16 MiB，可适度放宽至 24 MiB（严格低于 kern.ipc.maxsockbuf=32 MiB）
  sudo sysctl -w net.inet.tcp.autorcvbufmax=25165824
  ```
  - **持久化说明**：先用 `sysctl -w` 临时实测对比有效后再决定是否通过 `/Library/LaunchDaemons/com.local.tcp-tuning.plist` 持久化（现代 Apple Silicon macOS 不推荐使用 `/etc/sysctl.conf`），确保可一键删除回滚。

### 4.3 macOS 链路与无线层检查项（体感影响往往大于 sysctl）
1. **接入层稳定性**：确认连接 5GHz（80/160MHz）或 6GHz Wi-Fi（理想 PHY 速率 ≥ 1.2 Gbps）或有线网卡；无线环境下 AirDrop/隔空播放会触发 `awdl0` 信道切换造成周期性 10–30ms 抖动，压测与高实时需求时留意关闭无关隔空传输。
2. **避免双重隧道**：确认未同时开启 iCloud 专用代理（Private Relay）或其他 VPN 与 Surge `utun4` 叠加。
3. **电源模式**：插电使用时关闭低电量模式，避免 macOS 后台网络节流。

---

## 五、第三层：Surge（macOS & iOS）+ Snell v6 联合配置方案

以下参数均严格依据 Surge 官方手册（`manual.nssurge.com`）与 Snell v6 协议规范核对，无任何虚构参数：

### 5.1 `[Proxy]` 节点行推荐配置

```ini
[Proxy]
DMIT = snell, <你的域名或IP>, <你的端口>, psk=<你的PSK>, version=6, mode=default, reuse=true, tfo=true, ecn=auto, ip-version=dual, block-quic=auto
```

| 参数 | 设置值 | 端到端联动原理 |
| --- | --- | --- |
| `version` | `6` | 显式匹配服务端 `snell-server v6.0.0`（缺省会回退 v1） |
| `mode` | `default` | 与服务端 `mode = default` 严格一致 |
| `reuse` | `true` | **核心联动**：启用 Snell v4+ 连接复用池（Surge 默认 `false`），与 VPS `tcp_slow_start_after_idle=0` 配合，彻底省去重复握手（~150ms）与重复慢启动 |
| `tfo` | `true` | **核心联动**：与 VPS `tcp_fastopen=3` + macOS `fastopen=3` 配合，新建隧道时省去 1 RTT（~150ms） |
| `ip-version` | `dual` | 配合域名 A + AAAA 记录使用 Happy Eyeballs 双栈竞速，自动择优当前更低延迟/更不拥塞的协议栈（解决当前 0 条 IPv6 连接问题） |
| `ecn` | `auto` | 跟随系统，与 VPS `tcp_ecn=2`（被动响应）安全配合，避免移动网络强制 ECN 触发中间设备丢 SYN |
| `block-quic` | `auto`（或 `on`） | **Snell v6 专项**：Snell v6 已移除 v5 的 QUIC Proxy Mode；阻断代理侧 QUIC 可促使浏览器/YouTube 等自动回退 HTTP/2 over TCP，充分吃满 BBR + 16 MiB `tcp_wmem` + `reuse` 红利，避免 UDP-over-TCP 队头阻塞 |

> *注：Snell v3+ 原生支持 UDP 转发，无需也不应额外写 `udp-relay=true`；且 Snell v6 由 PSK 自动派生混淆特征，无需写 `obfs` 参数。*

### 5.2 `[General]` 核对清单（macOS 与 iOS 通用）

```ini
[General]
# 1. 开启 IPv6 解析与支持（关键：否则 Surge 不会解析域名的 AAAA 记录，导致双栈失效）
ipv6 = true
# 2. 虚拟网卡 IPv6 自动跟随本地网络（无 IPv6 环境下自动关闭，避免断网）
ipv6-vif = auto
# 3. 本地低延迟国内 DNS（确保解析 DMIT 域名本身 <10ms 且无回环）
dns-server = system, 223.5.5.5, 119.29.29.29
```

- **macOS 专项建议**：
  - Apple Silicon 运行增强模式（Enhanced Mode，`utun4` MTU `4000`）完全能轻松跑满 500M，但**务必确认 MitM 列表未误包含视频流/大文件下载域名**（如 `*.googlevideo.com`、`*.icloud-content.com`、测速站域名），否则用户态 TLS 解密重加密会成为单流吞吐与 CPU 瓶颈。
- **iOS 专项现实与建议**：
  - 实测 iOS 端单 TCP 连接接收窗口受系统限制为 **4 MiB**（`wscale=6`），150 ms RTT 下单流物理理论上限约 **223 Mbps**（多流并发仍可接近 400–500 Mbps），且 Network Extension 受 Apple **50 MB 内存硬顶**限制。
  - 因此 iOS 侧最核心的优化正是 **`reuse=true` + `tfo=true` + `block-quic=auto/on` + `ipv6=true` / `ip-version=dual`**，既降低高频建连内存开销，又最大化每条复用隧道的响应速度。

---

## 六、分步落地与验证计划（回滚保障）

为严格保证**“变更前有基线、变更后可量化、随时可秒级回滚”**，建议按以下顺序推进：

1. **Step 1（调优前测速基线）**：在 Mac 上记录当前（调优前）经 Surge→DMIT 的 IPv4/IPv6 单线程 & 多线程下载/上传速率、延迟抖动、以及 VPS 侧 `nstat` 重传/Prune 计数与 CPU/内存快照。
2. **Step 2（服务端无损落地）**：
   - 写入 `/etc/sysctl.d/99-dmit-proxy-opt.conf`；
   - 按你确认的方案微调 `/etc/sysctl.d/99-ipv6-privacy.conf` 生命周期（或保持原 3600s）；
   - 停用 `tuned.service`；
   - 执行 `sysctl --system` 即时生效并全量校验（**无需重启 VPS，SSH 与 Snell 不中断**）。
3. **Step 3（客户端 Surge 同步）**：你在 Mac/iPhone 的 Surge 配置中应用上述 `[Proxy]` 与 `[General]` 核对项。
4. **Step 4（调优后复测对比）**：执行与 Step 1 同口径测速，观察：
   - 单流/多流下行是否显著逼近 500 Mbps；
   - `ss -tin` 中 `snd_wnd`、`cwnd`、双栈 IPv4/IPv6 分布；
   - `nstat` 重传率、`TcpExtTCPMemoryPressures`（目标为 `0`）、`TcpExtPruneCalled` 变化及 VPS 内存/CPU 峰值。
5. **Step 5（按需决定 macOS 可选微调）**：若 Step 4 已稳定跑满 500M 且体感丝滑，则保持 macOS 零系统改动；若首包爬坡或单流仍有提升空间，再测试策略 B 的 `recvspace`/`autorcvbufmax`。

### 一键回滚方案
- **VPS 回滚**：删除 `/etc/sysctl.d/99-dmit-proxy-opt.conf` 并重启（或恢复原 `sysctl` 数值），重新启用 `tuned` 即可 100% 还原。
- **macOS 回滚**：未安装 LaunchDaemon 前重启即自动还原；若安装了 plist，卸载并删除即可。
