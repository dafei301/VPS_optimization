# DMIT LAX.EB.CORONA 服务端只读基线体检报告（01-baseline-sys）

- **采集时间**：2026-12-03 15:36–15:38 CST（VPS 本地时间：2026-12-02 23:36–23:38 PST）
- **采集方式**：`ssh dmit` 纯只读命令，未修改任何系统文件或运行时参数
- **目标场景**：1C1G KVM VPS（2Gbps 端口，IPv4/IPv6 双栈）仅运行 Snell 代理；客户端为 macOS/iOS Surge（中国移动家宽 500Mbps 下行 / 50Mbps 上行，RTT ≈ 150ms）

---

## 一、系统与硬件基线

| 项目 | 实测值 |
| --- | --- |
| 主机名 | `<VPS_HOSTNAME>` |
| 操作系统 | Debian GNU/Linux 13 (trixie) `13.8` |
| 内核版本 | `6.12.95+deb13-amd64` (`#1 SMP PREEMPT_DYNAMIC Debian 6.12.95-1`) |
| 虚拟化 | KVM (`full`) |
| CPU | 1 vCPU — `AMD EPYC 9654 96-Core Processor` |
| 运行时长与负载 | `up 57 min`, `load average: 0.00, 0.00, 0.00`，`vmstat` 显示 CPU steal `st = 0%` |
| 物理内存 | 总计 `965 MiB` (`988,516 kB`)；已用 `269 MiB`；可用 `695 MiB` (`712,716 kB`)；Slab `92.3 MiB` |
| Swap | `/swapfile` `1024 MiB`（`PRIO -2`），当前仅使用 `268 KiB` |
| 根磁盘 | `/dev/vda1` `20 GiB`（已用 `2.4 GiB` / `13%`，剩余 `17 GiB`） |
| 拥塞控制模块 | `tcp_bbr`（Linux 6.12 主线内置 BBRv1，当前 62 个连接在使用）、`sch_fq`（引用计数 2） |
| 防火墙 / Conntrack | `nftables` 未启用、`iptables` 未安装、`nf_conntrack` 内核模块未加载 |

### 原始输出：系统、CPU、内存与负载

```text
Linux <VPS_HOSTNAME> 6.12.95+deb13-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.95-1 (2026-07-04) x86_64 GNU/Linux
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
DEBIAN_VERSION_FULL=13.8
 23:36:33 up 57 min,  1 user,  load average: 0.00, 0.00, 0.00

               total        used        free      shared  buff/cache   available
Mem:           965Mi       269Mi       249Mi       656Ki       603Mi       695Mi
Swap:          1.0Gi       268Ki       1.0Gi

NAME      TYPE  SIZE USED PRIO
/swapfile file 1024M 268K   -2

procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 0  0    268 218884   6188 632816    0    0   122   838  211    1  1  1 97  1  0  0
 0  0    268 218884   6188 632852    0    0     0     0  118   86  0  1 99  0  0  0
 0  0    268 218884   6188 632852    0    0     0     0  102   64  0  0 100  0  0  0
```

### 内存占用 Top 进程

```text
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         904  0.0  3.2 265232 31824 ?        Ssl  22:38   0:00 /usr/bin/python3 -Es /usr/sbin/tuned -l -P
root           1  0.1  1.4  23672 14356 ?        Ss   22:38   0:04 /usr/lib/systemd/systemd --system --deserialize=52
root       11859  0.0  1.1  34552 11100 ?        Ss   22:42   0:00 /usr/lib/systemd/systemd-journald
64711      15710  0.1  1.0  16708 10432 ?        Ss   22:51   0:03 /usr/local/bin/snell-server -c /run/credentials/snell.service/snell-server.conf
root         375  0.0  1.0  35744 10088 ?        Ss   22:38   0:00 /usr/lib/systemd/systemd-udevd
root         865  0.0  0.9  18676  8988 ?        Ss   22:38   0:00 /usr/lib/systemd/systemd-logind
systemd+     345  0.0  0.8  91884  8276 ?        Ssl  22:38   0:00 /usr/lib/systemd/systemd-timesyncd
root         913  0.0  0.8  11772  7920 ?        Ss   22:38   0:00 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
polkitd     1238  0.0  0.7 306540  7860 ?        Ssl  22:38   0:00 /usr/lib/polkit-1/polkitd --no-debug --log-level=notice
```

---

## 二、Sysctl 配置文件审计与冲突检查

### 2.1 文件分布

- `/etc/sysctl.conf`：**不存在**（Debian 13 / procps 4 标准行为，配置统一置于 `/etc/sysctl.d/`）。
- `/run/sysctl.d/`：不存在。
- `/etc/sysctl.d/`：
  1. `99-bbr-network.conf`（修改时间 `2026-07-09 04:36:04`，镜像预置）
  2. `99-ipv6-privacy.conf`（创建/修改时间 `2026-12-02 22:58:07 PST`，晚于本次开机约 20 分钟）
  3. `README.sysctl`
- `/usr/lib/sysctl.d/`：
  1. `10-coredump-debian.conf`
  2. `50-default.conf`
  3. `50-pid-max.conf`
- **额外配置源**：`tuned` 守护进程处于运行状态，激活配置为 `virtual-guest`（继承 `throughput-performance`），且 `/etc/tuned/tuned-main.conf` 中 `reapply_sysctl = 1`。

### 2.2 配置文件全文

#### `/etc/sysctl.d/99-bbr-network.conf`

```ini
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
# vm.swappiness=15 — light swap pressure (15 = mildly prefer keeping
# pages in RAM but allow occasional swap to free memory under
# pressure). 0 = "never swap until OOM" is fine on host-class
# hardware but causes thrashing on smaller cloud VMs that hit the
# memory limit unexpectedly. 15 is a widely-recommended balance for
# database / mixed workloads.
vm.swappiness = 15
# kernel.panic=-1 — on a panic, reboot IMMEDIATELY (no wait). A PVE
# template has no live operator to read the panic message anyway; the
# faster the VM recovers, the lower the customer's downtime. Positive
# values delay N seconds; 0 = halt forever; -1 = no delay.
kernel.panic = -1
# IPv6 Router Advertisements: accept and add default route on all
# interfaces (=2 keeps RA processing even when forwarding is on,
# which is the right default for cloud VMs that may NAT containers).
net.ipv6.conf.all.accept_ra = 2
net.ipv6.conf.default.accept_ra = 2
net.ipv6.conf.all.autoconf = 1
```

#### `/etc/sysctl.d/99-ipv6-privacy.conf`

```ini
net.ipv6.conf.all.use_tempaddr = 2
net.ipv6.conf.default.use_tempaddr = 2
net.ipv6.conf.eth0.use_tempaddr = 2

net.ipv6.conf.all.temp_prefered_lft = 3600
net.ipv6.conf.default.temp_prefered_lft = 3600
net.ipv6.conf.eth0.temp_prefered_lft = 3600

net.ipv6.conf.all.temp_valid_lft = 7200
net.ipv6.conf.default.temp_valid_lft = 7200
net.ipv6.conf.eth0.temp_valid_lft = 7200
```

#### `/usr/lib/sysctl.d/` 非注释项

- `10-coredump-debian.conf`: `kernel.core_pattern=core`
- `50-default.conf`: `kernel.sysrq = 0x01b6`, `kernel.core_uses_pid = 1`, `net.ipv4.conf.*.rp_filter = 2`, `accept_source_route = 0`, `promote_secondaries = 1`, `-net.ipv4.ping_group_range = 0 2147483647`, `-net.core.default_qdisc = fq_codel`, `fs.protected_*`, `vm.max_map_count = 1048576`
- `50-pid-max.conf`: `kernel.pid_max = 4194304`

### 2.3 冲突与生效异常审计结果

1. **`tuned` (`virtual-guest`) 与 `99-bbr-network.conf` 存在参数冲突**：
   - `virtual-guest` 配置设定 `vm.swappiness = 30`（及 `vm.dirty_ratio = 30`），而 `99-bbr-network.conf` 设定 `vm.swappiness = 15`。
   - 由于 `tuned-main.conf` 启用了 `reapply_sysctl = 1`，开机时 `tuned` 先设 `30` 再重放 `/etc/sysctl.d/` 覆写回 `15`（日志记录：`Overriding sysctl parameter 'vm.swappiness' from '30' to '15'`），导致 `tuned-adm verify` 报错失败。
   - 此外，`tuned`（Python 进程）常驻占用 **31.8 MiB RSS**，是整台 1GB VPS 上内存占用最高的单个进程（约为 `snell-server` 的 3 倍），但对纯代理工作负载增益极小。
2. **`/etc/sysctl.d/99-ipv6-privacy.conf` 当前未生效，重启后将产生行为突变**：
   - 该文件创建于开机 20 分钟后（`22:58:07 PST`），此后未执行 `sysctl --system`，因此当前内核运行值仍为 `use_tempaddr = 0`、`temp_prefered_lft = 86400`、`temp_valid_lft = 604800`。
   - **潜在影响**：一旦下次重启生效，`use_tempaddr = 2` + `temp_prefered_lft = 3600` 将导致 VPS 的**所有出站 IPv6 连接每小时轮换一次临时源 IPv6 地址**。虽然入站仍可通过固定 EUI-64 地址到达，但出站 IPv6 频繁变动可能触发目标站点的风控/会话失效，或在长连接并存时在 `eth0` 上累积 deprecated 地址（需在调优阶段与你确认该文件是否为刻意保留）。
3. **`net.core.default_qdisc` 覆盖正常**：
   - `/usr/lib/sysctl.d/50-default.conf` 设为 `fq_codel`，被 `/etc/sysctl.d/99-bbr-network.conf` 的 `fq` 正常覆盖，且 `eth0` 队列已实生效 `fq`。
4. **`net.ipv6.conf.eth0.accept_ra = 1` vs `all/default = 2`**：
   - 因 `net.ipv6.conf.eth0.forwarding = 0`，`accept_ra = 1` 与 `2` 效果一致，当前 RA 路由与 SLAAC 地址工作正常，不构成故障。

---

## 三、当前生效的核心网络内核参数

### 3.1 关键参数汇总与 BDP 对照

> **链路理论 BDP 基准**：
> - 下行（VPS → 本地，500 Mbps / 150 ms）：$\text{BDP}_{\text{down}} = 500 \times 10^6 \times 0.15 / 8 = 9,375,000\text{ B} \approx \mathbf{8.94\text{ MiB}}$
> - 上行（本地 → VPS，50 Mbps / 150 ms）：$\text{BDP}_{\text{up}} = 50 \times 10^6 \times 0.15 / 8 = 937,500\text{ B} \approx \mathbf{0.89\text{ MiB}}$

| 参数 | 当前生效值 | 状态评估 |
| --- | --- | --- |
| `net.ipv4.tcp_congestion_control` | `bbr` | ✅ 合理（可用：`reno cubic bbr`） |
| `net.core.default_qdisc` | `fq` | ✅ 合理，已挂载于 `eth0` |
| `net.ipv4.tcp_wmem` | `4096 16384 4194304` (Max **4 MiB**) | ⚠️ **显著瓶颈**：小于单流下行 BDP (8.94 MiB)，且未给 BBR `2×BDP` cwnd 与 `sk_buff` 开销留余量 |
| `net.ipv4.tcp_rmem` | `4096 131072 6291456` (Max **6 MiB**) | ⚠️ 上行 50M 足够；但代理回源（如美东/欧洲 → 洛杉矶）单流在 `tcp_adv_win_scale=1` 下通告窗口上限约 3 MiB，略紧 |
| `net.ipv4.tcp_mem` | `10287 13718 20574` 页 (**40.2 / 53.6 / 80.4 MiB**) | ⚠️ **1GB 内存红线约束**：扩大 `tcp_wmem`/`tcp_rmem` 时必须结合此阈值与 `tcp_notsent_lowat` 控制并发内存，防止触发 `TCPMemoryPressures` 或 OOM |
| `net.core.rmem_max` / `wmem_max` | `212992` / `212992` (**208 KiB**) | ⚠️ **潜在瓶颈**：虽不限制 TCP 自动调优，但严格限制显式 `SO_RCVBUF/SO_SNDBUF` 及所有 UDP Socket 缓冲（如 Snell 转发的 QUIC/UDP 流量） |
| `net.ipv4.tcp_slow_start_after_idle` | `1`（开启） | ⚠️ **明显瓶颈**：长连接/连接池空闲 >1 RTO (~250ms) 后 cwnd 回落至初始窗口，150ms 高 RTT 下造成突发卡顿与重新爬坡 |
| `net.ipv4.tcp_notsent_lowat` | `4294967295`（禁用/无限制） | ⚠️ **潜在瓶颈**：扩大 `tcp_wmem` 后若不限制未发送队列，代理高速回源向慢速广域网转发时易产生缓冲区膨胀、抖动和内存突增 |
| `net.ipv4.tcp_fastopen` | `1`（仅客户端） | ⚠️ **配置错配**：Snell v6.0.0 已在 IPv4/IPv6 监听口开启服务端 TFO，但内核值 `1` 未启用服务端 bit(`2`)，导致入站 TFO 实际无效 |
| `net.ipv4.tcp_mtu_probing` | `0`（关闭） | ⚠️ **潜在风险**：跨国移动家宽（PPPoE 1492 / IPv6 路径）若遇 PMTU 黑洞无法自动探测降级 |
| `net.core.somaxconn` | `4096` | ✅ 合理（Snell 监听 backlog 已吃满 4096） |
| `net.ipv4.tcp_max_syn_backlog` | `128` | ℹ️ 个人两台设备够用，抗突发扫描/并发连接余量偏小 |
| `net.core.netdev_max_backlog` | `1000` | ℹ️ 500M 常规够用，可适度微调应对虚拟化调度抖动 |
| `net.ipv4.tcp_ecn` | `2` | ✅ 合理（被动响应，不主动发 ECN SYN，避免中间件丢包） |
| `net.ipv4.tcp_timestamps` / `sack` / `dsack` / `window_scaling` | 均为 `1` | ✅ 合理 |
| `net.ipv4.tcp_moderate_rcvbuf` | `1` | ✅ 合理（接收缓冲自动调优已开） |
| `net.ipv4.tcp_tw_reuse` | `2`（仅 loopback） | ℹ️ Debian 13 默认值，个人代理高并发短连接较少，端口范围 `32768-60999` 充裕 |
| `net.ipv6.conf.eth0.mtu` / `hop_limit` | `1500` / `64` | ✅ 合理 |
| `net.ipv6.conf.{all,default,eth0}.use_tempaddr` | `0` / `0` / `0` | ⚠️ 与磁盘 `99-ipv6-privacy.conf` (`=2`) 不一致 |
| `vm.swappiness` / `vm.min_free_kbytes` / `kernel.panic` | `15` / `45056` (44 MiB) / `-1` | ✅ 合理 |

### 3.2 完整原始导出

```text
net.ipv4.tcp_rmem = 4096	131072	6291456
net.ipv4.tcp_wmem = 4096	16384	4194304
net.ipv4.tcp_mem = 10287	13718	20574
net.core.rmem_max = 212992
net.core.wmem_max = 212992
net.core.rmem_default = 212992
net.core.wmem_default = 212992
net.core.optmem_max = 131072
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_available_congestion_control = reno cubic bbr
net.ipv4.tcp_allowed_congestion_control = reno cubic bbr
net.core.default_qdisc = fq
net.ipv4.tcp_slow_start_after_idle = 1
net.ipv4.tcp_notsent_lowat = 4294967295
net.ipv4.tcp_mtu_probing = 0
net.ipv4.tcp_base_mss = 1024
net.ipv4.tcp_fastopen = 1
net.core.somaxconn = 4096
net.core.netdev_max_backlog = 1000
net.core.netdev_budget = 300
net.core.netdev_budget_usecs = 8000
net.ipv4.tcp_max_syn_backlog = 128
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_tw_reuse = 2
net.ipv4.tcp_fin_timeout = 60
net.ipv4.tcp_keepalive_time = 7200
net.ipv4.tcp_keepalive_intvl = 75
net.ipv4.tcp_keepalive_probes = 9
net.ipv4.tcp_timestamps = 1
net.ipv4.tcp_sack = 1
net.ipv4.tcp_dsack = 1
net.ipv4.tcp_window_scaling = 1
net.ipv4.tcp_ecn = 2
net.ipv4.tcp_no_metrics_save = 0
net.ipv4.tcp_autocorking = 1
net.ipv4.tcp_moderate_rcvbuf = 1
net.ipv4.tcp_adv_win_scale = 1
net.ipv4.tcp_pacing_ss_ratio = 200
net.ipv4.tcp_pacing_ca_ratio = 120
net.ipv4.tcp_retries2 = 15
net.ipv4.tcp_orphan_retries = 0
net.ipv4.tcp_max_orphans = 4096
net.ipv4.ip_local_port_range = 32768	60999
net.ipv4.udp_mem = 20577	27436	41154
net.ipv4.udp_rmem_min = 4096
net.ipv4.udp_wmem_min = 4096
net.ipv6.conf.all.disable_ipv6 = 0
net.ipv6.conf.all.forwarding = 0
net.ipv6.conf.all.accept_ra = 2
net.ipv6.conf.default.accept_ra = 2
net.ipv6.conf.all.autoconf = 1
net.ipv6.conf.all.use_tempaddr = 0
net.ipv6.conf.default.use_tempaddr = 0
net.ipv6.conf.all.temp_prefered_lft = 86400
net.ipv6.conf.all.temp_valid_lft = 604800
net.ipv6.route.max_size = 2147483647
net.ipv6.conf.eth0.accept_ra = 1
net.ipv6.conf.eth0.autoconf = 1
net.ipv6.conf.eth0.use_tempaddr = 0
net.ipv6.conf.eth0.temp_prefered_lft = 86400
net.ipv6.conf.eth0.temp_valid_lft = 604800
net.ipv6.conf.eth0.mtu = 1500
net.ipv6.conf.eth0.hop_limit = 64
net.ipv6.conf.eth0.forwarding = 0
vm.swappiness = 15
vm.vfs_cache_pressure = 100
vm.min_free_kbytes = 45056
vm.dirty_ratio = 30
vm.dirty_background_ratio = 10
kernel.panic = -1
fs.file-max = 9223372036854775807
fs.nr_open = 1073741816
```

---

## 四、网卡、MTU、路由与队列调度状态

- **网卡驱动**：`eth0` 使用 `virtio_net`（`parentdev virtio3`），MTU `1500`，`qlen 1000`。
- **硬件队列与 Ring Buffer**：
  - `ethtool -l`：硬件最大支持 `Combined: 2`，当前启用 `Combined: 1` —— 与 **1 vCPU** 精确匹配，无额外队列争抢。
  - `ethtool -g`：当前 RX Ring `1024` / TX Ring `256`，均已处于 VirtIO 预设最大值。
  - `ethtool -k`：`rx-checksumming`、`tx-checksumming`、`scatter-gather`、`TSO`（含 IPv4/IPv6/ECN）、`GSO`、`GRO`、`rx-gro-hw` 均已开启，大幅降低 1 vCPU 协议栈开销。
- **队列调度（Qdisc）**：
  - `eth0` root 为 `mq`，子队列 `:1` 实际运行 `fq`（`limit 10000p`, `flow_limit 100p`, `quantum 3028b`, `initial_quantum 15140b`）。
  - 实测计数：已发送 `336,464` 包 / `87.1 MB`，`dropped 0`、`overlimits 0`、`requeues 0`，`throttled 8742`（BBR pacing 正常工作），队列延迟 `19.2us`。
- **地址与路由**：
  - IPv4：`203.0.113.10/32`（脱敏示例），网关 `198.51.100.1`（点对点 `/32` 静态/cloud-init 路由，DNS `1.1.1.1`, `1.0.0.1`）。
  - IPv6：`2001:db8:1:df9::xxxx/64`（`kernel_ra` SLAAC 生成），默认网关 `fe80::xxxx`（`proto ra`, `hoplimit 64`）。

### 原始输出：网卡、路由与 Qdisc

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether bc:24:11:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    inet 203.0.113.10/32 brd 203.0.113.10 scope global dynamic eth0
       valid_lft 82901sec preferred_lft 82901sec
    inet6 2001:db8:1:df9::xxxx/64 scope global dynamic mngtmpaddr proto kernel_ra 
       valid_lft 86389sec preferred_lft 14389sec
    inet6 fe80::xxxx/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever

--- ip -4 r ---
default via 198.51.100.1 dev eth0 
198.51.100.1 dev eth0 scope link 

--- ip -6 r ---
2001:db8:1:df9::/64 dev eth0 proto kernel metric 256 expires 86388sec pref medium
fe80::/64 dev eth0 proto kernel metric 256 pref medium
default via fe80::xxxx dev eth0 proto ra metric 1024 expires 78sec hoplimit 64 pref medium

--- tc -s qdisc ---
qdisc mq 0: dev eth0 root 
 Sent 87106942 bytes 336464 pkt (dropped 0, overlimits 0 requeues 0) 
 backlog 0b 0p requeues 0
qdisc fq 0: dev eth0 parent :1 limit 10000p flow_limit 100p buckets 1024 orphan_mask 1023 bands 3 priomap 1 2 2 2 1 2 0 0 1 1 1 1 1 1 1 1 weights 589824 196608 65536 quantum 3028b initial_quantum 15140b low_rate_threshold 550Kbit refill_delay 40ms timer_slack 10us horizon 10s horizon_drop 
 Sent 87106942 bytes 336464 pkt (dropped 0, overlimits 0 requeues 0) 
 backlog 0b 0p requeues 0
  flows 110 (inactive 110 throttled 0) band0_pkts 0 band1_pkts 0 band2_pkts 0
  gc 6 highprio 0 fastpath 303745 throttled 8742 latency 19.2us
```

---

## 五、Snell 服务版本、Systemd 配置与运行状态

| 项目 | 实测值 |
| --- | --- |
| 服务名称 | `snell.service`（enabled, active running） |
| 实际版本 | `snell-server v6.0.0 (Aug  7 2026)` |
| 二进制路径 | `/usr/local/bin/snell-server` |
| 监听方式 | 双栈 TCP：`0.0.0.0:<PORT>` 与 `[::]:<PORT>`，`Send-Q (backlog) = 4096` |
| 配置文件 | `/etc/snell/snell-server.conf`（通过 systemd `LoadCredential` 安全注入） |
| 核心配置项 | `mode = default`，`dns-ip-preference = prefer-ipv4`，有效 DNS `1.1.1.1`, `1.0.0.1` |
| TFO 状态 | Snell 日志明确开启双栈 `TCP Fast Open enabled`（但受内核 `tcp_fastopen=1` 限制未在服务端生效） |
| `LimitNOFILE` | 软/硬限制均为 **`65535`**（由 `/etc/systemd/system.conf.d/99-cloud-init-nofile.conf` 全局下发，已在 `/proc/15710/limits` 核实生效） |
| 资源占用 | `PID 15710`，单线程（`Threads: 1`），`VmRSS: 10.4 MiB`（cgroup `5.6 MiB`, peak `8.3 MiB`），已打开 FD `65` 个，CPU 累计 `3.592s` |
| 隔离与加固 | `DynamicUser=yes`、`LoadCredential`、`NoNewPrivileges=yes`、`ProtectSystem=strict`、`ProtectHome=yes`、`PrivateTmp=yes`、`Restart=on-failure` |

### 原始配置与 Unit 文件（PSK 已脱敏）

```ini
# /etc/snell/snell-server.conf
[snell-server]
listen = 0.0.0.0:<PORT>,[::]:<PORT>
psk = <REDACTED>
mode = default
dns-ip-preference = prefer-ipv4
```

```ini
# /etc/systemd/system/snell.service
[Unit]
Description=Snell v6.0.0 Proxy Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
DynamicUser=yes
LoadCredential=snell-server.conf:/etc/snell/snell-server.conf
ExecStart=/usr/local/bin/snell-server -c ${CREDENTIALS_DIRECTORY}/snell-server.conf
Restart=on-failure
RestartSec=3
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

---

## 六、TCP 协议栈基线计数器（开机 57 分钟累计）

```text
TcpInSegs                       394227
TcpOutSegs                      342472
TcpRetransSegs                  92       (重传率 ≈ 0.027%)
TcpExtTCPFastRetrans            1
TcpExtTCPSlowStartRetrans       0
TcpExtTCPTimeouts               66
TcpExtTCPLossProbes             28
TcpExtTCPSynRetrans             32
TcpExtListenOverflows           0
TcpExtListenDrops               0
TcpExtTCPMemoryPressures        0
TcpExtTCPRcvCoalesce            271193
TcpExtPruneCalled               711
Ip6InReceives                   274148
Ip6OutRequests                  223637
```

- 当前线路基础质量优秀（总体重传率仅 `0.027%`，监听队列零溢出，零内存压力）。
- 值得持续关注的基线指标是 `TcpExtPruneCalled = 711`（在零内存压力下发生，通常反映高速回源写入 VPS 接收缓冲速度大于广域网转发消耗速度时的单连接背压整理），后续压测需结合 `tcp_rmem`/`tcp_wmem`/`tcp_notsent_lowat` 联合观测。
- 顺带观测：Snell 日志中有来自公网 IP 的 `Session error E01 (default: decrypt failed)` 扫描探测记录；当前无主机防火墙（`nftables` 未启用），虽然对性能有利（无 `nf_conntrack` 开销），后续可按需评估基础访问控制策略。

---

## 七、现状评估总结

### 1. 当前已合理、无需重复配置的部分
- **BBR + FQ 拥塞控制与队列调度**：Debian 13 主线 `6.12.95` 的 `tcp_bbr` 与 `sch_fq` 已正确加载并实际作用于 `eth0`（零丢包、pacing 延迟 `19.2us`）。
- **TCP 基础协议特性**：`timestamps=1`、`sack=1`、`dsack=1`、`window_scaling=1`、`moderate_rcvbuf=1`、`ecn=2`、`somaxconn=4096` 均处于健康最优默认态。
- **虚拟网卡与硬件卸载**：`virtio_net` 单队列（匹配 1 vCPU）、RX/TX Ring 已达最大值（1024/256）、TSO/GSO/GRO/Checksum Offload 全开，CPU 负载与 steal 均为 `0`。
- **内存与 Swap 基础防线**：已有 `1 GiB` `/swapfile`、`vm.swappiness=15`、`vm.min_free_kbytes=44 MiB`、`kernel.panic=-1`，可有效缓冲瞬时内存尖峰。
- **Snell v6.0.0 与 Systemd 部署**：版本最新、单线程极轻（~10 MiB RSS）、安全隔离完善、`LimitNOFILE=65535` 已全局生效，无需额外堆高 FD 上限。
- **零 Conntrack 开销**：未加载 `nf_conntrack`，为 1C1G 节省了 CPU 与内核内存。

### 2. 潜在性能瓶颈与配置隐患（下一阶段核心调优靶点）
1. **`tcp_wmem` 上限（4 MiB）不足以支撑 500Mbps × 150ms 单流满速（核心瓶颈）**：
   - 下行单流理论 BDP 约 **8.94 MiB**，而 BBR 稳态 `cwnd_gain = 2.0` 与 Linux `sk_buff` 元数据开销需要更大的发送缓冲上限。当前 4 MiB 上限在数学上直接锁死了单 TCP 连接的下行天花板（实测往往难以突破 150–220 Mbps）。
   - 同时须严格兼顾 `tcp_mem`（当前压力线 53.6 MiB / 上限 80.4 MiB），在 1GB 内存下精算安全的 `tcp_wmem`/`tcp_rmem`/`tcp_mem` 配比，绝不照搬网传 64MB/128MB 参数。
2. **`tcp_slow_start_after_idle = 1` 导致高 RTT 连接池反复慢启动**：
   - 代理长连接/复用连接在 150ms 链路下只要空闲超过 ~250ms 就会重置拥塞窗口，造成网页切换、视频拖动、间歇请求的明显延迟抖动。
3. **`tcp_fastopen = 1` 与 Snell 服务端 TFO 错配**：
   - Snell 已在 IPv4/IPv6 端口启用 TFO，但内核缺少服务端标志位（需 `3`），导致 Surge 客户端发起的 TFO 无法省去 1 RTT（~150ms）握手延迟。
4. **`tcp_notsent_lowat` 未限制（`4294967295`）**：
   - 调大 `tcp_wmem` 后若不限制内核未发送数据水位，代理在高速回源（2Gbps）向广域网（500Mbps）转发时会堆积大量待发字节，既放大端到端排队延迟（Bufferbloat），又在并发时迅速吃紧 1GB 内存。
5. **`net.core.rmem_max` / `wmem_max`（208 KiB）与 `tcp_rmem`（6 MiB）的次级限制**：
   - `rmem_max/wmem_max` 过小会限制 UDP/QUIC 转发及显式设置缓冲的 Socket 吞吐；`tcp_rmem` 6 MiB 在代理向高延迟上游（美东/欧洲）单流回源时通告窗口仅 ~3 MiB。
6. **`tcp_mtu_probing = 0`**：
   - 面对国内移动家宽 PPPoE（常见 MTU 1492）及 IPv6 路径，缺少 PMTU 黑洞自愈能力。
7. **配置文件隐患与冗余进程**：
   - `/etc/sysctl.d/99-ipv6-privacy.conf` 当前未生效，重启后会强制开启每小时轮换临时 IPv6 出站地址（需确认去留）。
   - `tuned`（`virtual-guest`）与 `99-bbr-network.conf` 存在 `vm.swappiness`（30 vs 15）冲突，且独占 ~32 MiB 内存。

### 3. 受限于物理距离 / 运营商无法通过调优改变的边界
- **物理光速下限（基础 RTT）**：中国大陆至美国洛杉矶跨太平洋海缆物理距离约 10,000–12,000 km，单程光传播+路由转发决定了基线 RTT 必然在 **130–160ms** 量级，任何内核参数都无法降低传播时延（只能减少额外的握手 RTT、慢启动轮次和排队抖动）。
- **运营商跨网/国际出口晚高峰拥塞与 QoS**：中国移动家宽至 DMIT LAX.EB（CMIN2/优化回程）虽然日常质量高，但仍受移动省网聚合、国际出口晚高峰拥塞、以及对单连接/UDP/特定特征流量的动态限速或丢包影响；内核调优只能通过 BBR pacing 和合理缓冲尽量抗丢包、保平滑，无法突破运营商链路本身的可达带宽。
- **对端上游源站与单线程限速**：访问海外目标站点时，若源站本身限速、或客户端访问非洛杉矶本地的远端源站（如欧洲/美东），瓶颈将转移到 VPS↔源站段。
- **1 vCPU 与 1GB RAM 的物理天花板**：1 核 EPYC 9654 处理 Snell 加密+协议栈跑满 500Mbps 理论完全可行，但在极高并发连接（数百并发大流）下，受限于 1GB 总内存（安全可用 TCP 缓冲池总计约百 MB 级），无法同时承载几十条满 BDP 的并发大流而不触发内存压力。
