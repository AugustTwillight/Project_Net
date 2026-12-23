# 03 · 知识完整讲解(下):TCP/IP 协议深潜 + 高性能专题 + 数据结构包

> 定位:网络岗面试的**主战场**。配合 W9~W19 阅读。每节末尾【问】为高频面试题。

---

# 第一章 分层模型与一次 send() 的全旅程

**五层模型**(面试用这套讲,比 OSI 七层实用):应用(HTTP/DNS)→ 传输(TCP/UDP)→ 网络(IP)→ 数据链路(以太网)→ 物理。

**发送侧全旅程**(你的 LB/代理的每个字节都走这条路):

```
应用 send()
  ↓ 拷贝进内核 socket 发送缓冲
TCP 按 MSS 切段(加 TCP 头)
  ↓
IP 加头、查路由表、邻居解析(ARP 查 MAC)
  ↓
qdisc 排队规则(默认 fq_codel,整形/排队)
  ↓
网卡驱动:DMA 把包送到网卡 FIFO
  ↓
网卡发到线缆
```

**接收侧**:网卡中断 → 内核 **NAPI**(先中断后轮询的混合:先关中断开轮询,防中断风暴)→ 软中断 `NET_RX`(ksoftirqd/线程化)→ 协议栈逐层剥离 → 放入 socket 接收缓冲 → 标记 epoll 就绪。**si(软中断)CPU 高 = 网络收包瓶颈**,解法:RSS 多队列/RPS/绑核/开启 GRO。

【问】①一次 send() 数据经过哪些层;②si 高说明什么;③NAPI 为什么先中断再轮询。

# 第二章 ARP / IP / ICMP / UDP(用户态协议栈的地基,W17B 全用得上)

- **ARP(RFC 826)**:IP → MAC 的解析。请求(广播"谁是 192.168.1.1")→ 应答(单播"我是 xx:xx")。要点:**ARP 表/缓存**、**免费 ARP**(主动广播自己,用于冲突检测与故障切换)、ARP 欺骗原理(伪造应答→流量劫持,安全岗爱问)。
- **IP(RFC 791)**:头部核心字段——TTL(每跳减 1,防环路)、协议号(6=TCP,17=UDP,1=ICMP)、分片(DF 标志+偏移;**TCP 通过 MSS 避免 IP 分片,UDP 应用自己负责**——这就是"UDP 超过 1472 字节开始分片"的经典坑)。NAT 改写 IP+端口,连接表维持映射。
- **ICMP(RFC 792)**:echo request/reply(ping)、TTL 超时(traceroute 的原理:故意 TTL=1,2,3…收各跳的超时消息)、不可达(端口/网络)。
- **UDP**:8 字节头(源端口/目的端口/长度/校验和),无连接、不保证顺序/到达。**MTU 1500(以太网)- 20 IP - 8 UDP = 1472 字节安全载荷**。

【问】①ping 的完整过程(含 ARP);②traceroute 为什么能逐跳;③UDP 为什么容易分片、分片丢一片会怎样(整包重组失败)。

# 第三章 TCP 深潜(RFC 793,网络岗笔试面试第一权重)

## 3.1 头部全解(20 字节起)

| 字段 | 作用 | 考点 |
|---|---|---|
| 源/目的端口 | 定位应用 | 五元组 = 源IP+源端口+目的IP+目的端口+协议 |
| seq | 本段数据第一个字节的编号 | **初始序号随机化**(防历史连接旧包混入/序号预测攻击) |
| ack | 期望收到的下一个字节号(=收到的最后字节+1) | ACK 标志位恒为 1(建连后) |
| 数据偏移 | TCP 头长(选项存在时 >20B) | |
| 标志位 | SYN/ACK/FIN/RST/PSH/URG | RST=异常终止,不挥手的"掀桌" |
| 窗口 | 我的接收缓冲还能收多少(**流量控制**) | rwnd |
| 校验和 | 覆盖头+数据+伪头部 | |
| 选项 | MSS/窗口缩放/SACK/时间戳 | MSS 默认协商 1460;WS 让窗口 >64KB |

## 3.2 状态机(11 状态,必须徒手画)

```
                        ┌─────────┐
        主动开          │ CLOSED  │          被动开
   ─── SYN_SENT ◄──┐    └────┬────┘    ┌──► LISTEN
                  │         │syn        │        │syn
                  │send SYN │           │        │
                  └─────────┴───► SYN_RCVD
                                    │  ← 三次握手完
                                    ▼
       ┌────────────► ESTABLISHED ◄────────────┐
       │主动关                   被动关          │
  FIN_WAIT_1                          CLOSE_WAIT │
       │recv ACK                          │close()
       ▼                                  ▼
  FIN_WAIT_2 ◄──FIN─── LAST_ACK ──FIN──┘(图示:两条路径)
       │recv FIN+回ACK              recv ACK→CLOSED
       ▼
   TIME_WAIT ──2MSL──► CLOSED
```

(上图示意,画不准没关系,**表必须背**:`CLOSED/LISTEN/SYN_SENT/SYN_RCVD/ESTABLISHED/FIN_WAIT_1/FIN_WAIT_2/CLOSE_WAIT/LAST_ACK/TIME_WAIT/CLOSING`。CLOSING=双方同时关闭。)

**三次握手逐包 + 队列变化**:c→s SYN(进**半连接队列**,s→c SYN+ACK;c→s ACK(连接移入**全连接队列**,等 accept)。**为什么不是两次**:s 无法确认 c 能收(死连接请求复活后建起幽灵连接,资源被占);同时 s 的 rwnd/初始 seq 需要被确认。

**四次挥手与 TIME_WAIT**:主动关方发 FIN→FIN_WAIT_1;对端 ACK→FIN_WAIT_2;对端 close 发 FIN→我方 ACK→**TIME_WAIT 等 2MSL**。**2MSL 的两个理由**:①让本连接的旧报文自然死亡,不污染可能复用四元组的新连接;②若最后的 ACK 丢了对端会重发 FIN,我方还能重答(直接关就对端永远 LAST_ACK 卡死)。**TIME_WAIT 是主动关闭方的正常行为,不是 bug;CLOSE_WAIT 堆积才是 bug**——对端关了我没 close,应用层句柄泄漏的铁证。

**TIME_WAIT 过多的处理顺序**(面试标准答案):查代码是不是没关/短连接风暴 → tcp_tw_reuse(仅出方向、需时间戳)→ 增大端口范围/多 IP → 长连接改造。**不提 tcp_tw_recycle**(已移除,NAT 环境出过大事)。

## 3.3 可靠传输三件套

- **确认机制**:累计 ACK——"ack=N 表示 N 之前全收到"。不逐包确认,省流量。
- **超时重传(RTO)**:RTO 基于 RTT 的加权移动平均(SRTT)+ 波动因子(RTTVAR),`RTO = SRTT + 4·RTTVAR`(思路即可)。超时是**大事件**:RTO 指数退避、cwnd 打回 1。
- **快速重传**:收到 **3 个冗余 ACK** → 不等超时立即重传对应段(说明后面的段到了,只有这个洞)。**SACK(RFC 2018)**:选项里报告收到的区间块,发送方精确补洞,不用退 1 重传。

## 3.4 流量控制(滑窗)

接收方在每个 ACK 里通告 rwnd(接收缓冲剩余);发送窗口 = min(rwnd, cwnd)。**零窗口** → 发送方启动**窗口探测**(Persist 定时器,防死锁:对方缓冲腾空了但 ACK 丢失,双方互等)。**糊涂窗口综合征**:接收方每次只腾出几字节就通告,浪费严重——接收方策略(不通告小窗口)+ 发送方 Nagle(攒小包)双端配合。

## 3.5 拥塞控制(数值推演必会)

四个算法协同,**控制变量是 cwnd**,发送窗口 = min(rwnd, cwnd)。经典 Reno 推演(MSS 为单位,ssthresh 初始 8):

```
慢启动(cwnd 指数增):  1 → 2 → 4 → 8   (到 ssthresh)
拥塞避免(cwnd 线性增): 9 → 10 → 11    (每 RTT +1)
丢包(超时):ssthresh = cwnd/2 = 5(取整),cwnd = 1,重回慢启动
丢包(3个冗余ACK,快重传+快恢复):ssthresh = cwnd/2,cwnd = ssthresh,直接进入拥塞避免
```
- **慢启动为什么"慢"叫慢**:起点低(1)但**指数增长**,其实不慢——"慢"是相对"一上来就灌满"的旧策略;
- **cubic**(Linux 默认):丢包后在新的 ssthresh 附近用**三次函数**逼近上次丢包的窗口,长肥管道(高 BDP)上比 Reno 激进;
- **BBR**(Google,`net.ipv4.tcp_congestion_control=bbr`):不看丢包,而是**主动测量瓶颈带宽 B 与最小 RTT**,按 BDP 调节发送速率——把"丢包=拥塞"这个 1988 年假设扔了,在高丢包/深缓冲网络收益巨大。W9 实验会亲手对比。

## 3.6 三个工程陷阱(全在你项目里出现)

- **Nagle × 延迟确认 = 40ms 卡顿**:Nagle 说"有未确认小包就攒着",延迟确认说"ACK 我等一等捎带",互相等 → 40ms。低延迟场景:**两端 TCP_NODELAY**,或应用层一次写完。
- **keepalive vs 应用层心跳**:内核 keepalive 默认 2 小时无数据才开始探测,粒度/语义都不可控;**服务必须自己做心跳**(你的 LB/代理用 TimerQueue 做空闲踢除就是心跳机制)。
- **粘包拆包**:TCP 是**字节流,没有消息边界**,"包"是应用层概念。三种解法:定长(浪费)/分隔符(转义烦恼)/**长度前缀 TLV(首选,你的 W5 协议、SOCKS5、HTTP 都本质如此)**。

【问】①11 状态 + 每次挥手各处状态;②2MSL 两理由;③CLOSE_WAIT 堆积排查思路;④累计 ACK 与 SACK;⑤快重传为什么 3 个;⑥数值推演慢启动到快恢复;⑦BBR 思想;⑧40ms 问题;⑨为什么初始序号随机。

# 第四章 DNS / HTTP / HTTPS / QUIC(代理项目直接相关)

- **DNS**:递归(本地服务器替你问)vs 迭代(逐级问根→顶级→权威);浏览器→hosts→本地缓存→resolver 链。代理里的"域名谁解析"是必考(SOCKS5 ATYP=域名=远程解析,你 W13 亲手实现)。
- **HTTP/1.1 要点**:请求行+头部+体;**Connection: keep-alive** 长连接复用;**chunked** 传输编码(长度未知流式);**CONNECT 方法**:客户端说"帮我建到 target:443 的隧道",代理回 200 后退化为**字节管道**——HTTPS 代理的原理,你 W12 实现。
- **HTTPS**:TLS 握手概念级:TCP 三次握手 → ClientHello/ServerHello(协商套件)→ 证书验证 → 密钥交换 → 对称加密通信。**代理不解密 HTTPS**(没有私钥只能隧道转发);MITM 需客户端装根证书。
- **QUIC(RFC 9000)**:跑在 UDP 上。动机:①**传输层队头阻塞**(TCP 一个段丢了,后面已到的也得等)——QUIC 流之间独立;②握手延迟:与 TLS 1.3 融合,**1-RTT 甚至 0-RTT**;③连接迁移(Connection ID,换网络不断流);④用户态实现迭代快(不用改内核)。

# 第五章 高性能专题(简历数字的来源)

## 5.1 C10K → C10M:瓶颈迁移史

| 时代 | 瓶颈 | 解法 | 代表 |
|---|---|---|---|
| C10K(1999) | 每连接一进程/线程 | epoll + 事件驱动 + 非阻塞 | nginx/Redis/muduo |
| C100K~1M | fd/内存/锁/系统调用次数 | one loop per core、REUSEPORT、零拷贝、批量 syscall | 现代 epoll 服务器 |
| C10M | **内核协议栈本身** | 内核旁路:DPDK/XDP、用户态栈 | DPDK 网关、Cloudflare |

理解成一句话:**每过一关,就把一段"通用但慢"的内核机制换成"专用但快"的自己实现**。

## 5.2 零拷贝三代(必考,算清楚拷贝次数)

- **传统 read+write**:DMA→page cache(1)、page cache→用户(2,CPU)、用户→socket 缓冲(3,CPU)、socket→NIC(4,DMA);上下文切换 4 次。**2 次 CPU 拷贝 + 4 次切换**;
- **sendfile(fd_out, fd_in, …)**:数据全程留在内核 page cache → socket 缓冲(1 次 CPU 拷贝;支持 SG-DMA 的网卡时,只传描述符,**0 次 CPU 拷贝**),**不经过用户态**;W11 实测对比;
- **splice**:两个 fd 之间借**管道缓冲区**传"页面引用",不拷数据——LB/代理转发场景的理论最优(TCP→TCP 转发可以 splice)。
- 纠偏:零拷贝≠没有拷贝,是**没有 CPU 参与的拷贝/没有用户态往返**。

## 5.3 SO_REUSEPORT(多进程终极解)

每个 worker 独立 socket()+bind(同端口)+listen;内核收到连接按**四元组哈希**选一个 socket 分发——accept 惊群彻底消失,且天然亲和(同一客户端总到同一进程)。配套:worker 绑核(`sched_setaffinity`)、独立内存池——做到"进程间零共享"。W16 对比单进程多线程版本的数据差异就是简历素材。

## 5.4 内核参数与排查工具清单(W16 调优手册)

| 参数 | 默认 | 调整 | 说明 |
|---|---|---|---|
| fs.file-max / ulimit -n | 1024(软) | 1000000 | fd 上限,服务器第一件事 |
| net.core.somaxconn | 128/4096 | 32768 | 全连接队列上限(listen backlog 被它钳制) |
| net.ipv4.tcp_max_syn_backlog | 256 | 8192 | 半连接队列 |
| net.ipv4.ip_local_port_range | 32768-60999 | 1024-65535 | **压测端**端口耗尽 |
| net.ipv4.tcp_tw_reuse | 0 | 1 | 出方向 TIME_WAIT 复用(需时间戳) |
| net.core.rmem_max/wmem_max | 小 | 16MB+ | 大流量缓冲 |

工具:`ss -lnt`(监听/队列积压)、`ss -s`(连接数总览)、`ss -ti`(每连接 cwnd/rto!)、`netstat`、`ip -s link`(丢包统计)、`ethtool -S`(网卡级丢包)。

## 5.5 perf 与火焰图(W18 操作卡)

```bash
perf record -F 99 -g -p <pid> -- sleep 30     # 采样 30s,带调用栈
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
```
读法:**横向宽 = 占 CPU 多**,从下往上是调用关系;找最宽的"平顶"。us 高→应用代码;sy 高→系统调用/内核路径(copy_from_user、锁);si 高→网络软中断。

## 5.6 DPDK 架构(W17A 理论底座)

**为什么快——五件事**:
1. **内核旁路**:UIO/VFIO 把网卡映射到用户态,**驱动自己写**(PMD 轮询模式驱动),收包不走内核协议栈;
2. **轮询代替中断**:PMD 死循环 `rte_eth_rx_burst`,无中断开销、无上下文切换——代价是**核占满 100%**;
3. **hugepage**:2MB/1GB 大页,TLB miss 数量级下降;
4. **无锁结构**:rte_ring(SPSC/MPMC 环)+ per-core mempool(rte_mempool),核间不抢锁;
5. **绑核 + CPU 隔离**(isolcpus),流水线分工:收包核→worker 核→发包核。

**代价**(面试必答):独占网卡端口(内核不可见)、CPU 空转耗电、自己实现整个协议栈(或用 VPP/f-stack)。**学习路径**:虚机 virtio + testpmd 跑通 → l2fwd 走读改造(`05` §4)→ 五元组哈希分流。

## 5.7 eBPF/XDP(观测与快路径)

- eBPF:经**验证器**检查安全后注入内核运行的小程序;挂载点:kprobes/tracepoints/perf/XDP;
- **XDP**:驱动收包**最早点**(skb 分配之前)执行——丢弃/转发/改包,**DDoS 清洗神器**;
- 与 DPDK 定位差异:DPDK=完全旁路(独占),XDP=内核内的快路径(共存)。bpftrace 一行侦探(实测很好用):
  `bpftrace -e 'tracepoint:tcp:tcp_set_state { @[args->newstate] = count(); }'`(TCP 状态跃迁计数)

## 5.8 负载均衡理论(W14~W15 的设计依据)

- **L4 vs L7**:L4 按五元组转发(不改内容,快,你的 LB);L7 解析 HTTP 路由/改写头(nginx/Envoy);
- **三种转发形态**:DNAT 型(LVS,内核 netfilter 改包,回程要 DR/隧道处理)、**代理型**(用户态终结 TCP 再建后端连接——你做的;缺点:双倍连接、代理成为瓶颈;优点:可控、健康检查容易、能 splice)、DR 型(改 MAC 直接给后端,后端直答,最快但同网段限制);
- **调度算法**:RR/加权 RR(权重=容量)/最少连接(长连接公平)/源 IP 哈希/一致性哈希(ketama);
- **健康检查**:主动(TCP connect/HTTP GET,定时探测,连续 N 失败摘除)+ 被动(转发失败计数,立即摘除);**探活周期与失败阈值的窗口权衡**;
- **优雅上下线**:新后端上线先探活通过再接流量;下线先摘除新连接、放存量连接跑完( drains);
- **Maglev 思想**(Google L4 LB):固定大小查找表(如 65537 项)填充所有后端,后端增减时最小扰动——一致性哈希的工程极致版。

# 第六章 数据结构包(项目内实现清单)

| 结构 | 用在哪 | 要点 |
|---|---|---|
| 最小堆 | TimerQueue(W10) | `push/pop` O(log n),`std::priority_queue` 或手写 sift;只把**最近到期**放进 timerfd |
| 时间轮 | 海量定时器备选 | 哈希轮+tick 精度换插入 O(1);讲清与堆的取舍即可 |
| 一致性哈希环(ketama) | LB(W15) | 每后端 150 虚拟节点,`std::map<uint32, Backend*>` + `lower_bound` 环形查找;扰动 ≈ 1/N |
| SPSC 无锁环 | DPDK 核间(W17) | 2 的幂容量,头尾原子索引,单生产者单消费者免 CAS(读尾写头不冲突);讲 ABA |
| LRU | 代理连接复用/缓存 | `list + unordered_map`,O(1) 淘汰 |
| 布隆过滤器 | 大规模去重(讲概念) | k 个哈希的位数组;**只会假阳性不会假阴性**;不支持删除(计数布隆才行) |

【问】①堆与时间轮取舍;②ketama 虚拟节点作用;③布隆过滤器两性质;④SPSC 环为什么免 CAS。

---

## 本册自测总表

| 考点 | 节 | 锚点 |
|---|---|---|
| 11 状态机 | 3.2 | TIME_WAIT/CLOSE_WAIT 分工 |
| 2MSL | 3.2 | 旧报文死亡 + 最后 ACK 可重发 |
| 快重传 | 3.3 | 3 个冗余 ACK |
| 拥塞推演 | 3.5 | 慢启动指数→CA 线性→丢包减半 |
| BBR | 3.5 | 测 B 与 minRTT,不信丢包 |
| 队头阻塞 | 4 | QUIC 流独立 |
| 零拷贝 | 5.2 | 4→2→0 次 CPU 拷贝 |
| REUSEPORT | 5.3 | 四元组哈希分发 |
| DPDK 五件事 | 5.6 | 旁路/轮询/hugepage/无锁/绑核 |
| 一致性哈希 | 5.8/6 | 虚拟节点+扰动 1/N |
