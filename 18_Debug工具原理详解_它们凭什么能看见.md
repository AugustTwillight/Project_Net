# 18 · Debug 工具原理详解:它们凭什么能看见你看不见的东西

> 配套:`17`(操作训练营)。建议顺序:**先会操作,再读原理**——原理让你从"背命令"变成"推得出命令"。
> 体例:每个工具 = 一句话真相 → 原理拆解(图)→ 由原理推出的使用规律 → **亲手摸到原理的实验** → 一次查案复盘(全部取自本项目的真实实验)→ 面试一句话。

---

## 总纲|所有观测工具只有三条来路(没有第四条)

```
你的程序 ──► libc ──► 系统调用 ──► 内核(调度/文件/网络栈) ──► 驱动 ──► 硬件
   ▲            ▲                  ▲        ▲                    ▲         ▲
   │            │                  │        │                    │         │
 编译器插桩   ptrace 观测口      core dump  AF_PACKET 分接      (同左)   CPU 自带仪表:
 (ASan/TSan)  (gdb/strace)      (信号默认   (tcpdump)                    PMU 计数器
 valgrind:                     动作=存尸)                                调试寄存器 DR0-7
 在程序外翻译
 你的指令
```

| 来路 | 工具 | 代价 |
|---|---|---|
| **内核留了观测口** | gdb/strace(ptrace)、tcpdump(AF_PACKET)、perf(perf_events)、core(信号机制) | 进程被"暂停/分接",有一定减速 |
| **编译器改了你的代码** | ASan/UBSan/TSan(在每处内存访问前后插检查) | 内存 2~3 倍、速度 2~10 倍 |
| **CPU 留了寄存器** | 硬件断点/watchpoint(DR0-DR7)、perf 的 PMU 采样 | 几乎零开销,但资源极少(只有 4 个 DR) |

记住这张表,下面每个工具都只是表里某一行的展开。

---

## 1|断点与 gdb:一行 `0xCC` 的魔术

### 1.1 软件断点的真相(最核心的原理,背下来)

你以为"断点"是什么玄学?它是一次**运行时修改你代码的字节**:

```
设 b main 时 gdb 做的事:
  ① 保存 main 第一条指令的首字节(比如 0x55)到自己的表里
  ② 把该字节改写为 0xCC(x86 的 int3 指令,1 字节)

程序跑到 main 时:
  CPU 执行 0xCC → 触发 SIGTRAP → 内核通知"你的 tracer"gdb
  gdb:对表,发现地址=我下的断点 → 停下,给你看现场

你按 c 继续时:
  ③ 把 0xCC 恢复成 0x55
  ④ 单步执行这条真指令
  ⑤ 再改回 0xCC,继续跑
```
**由此推出的一切**:
- 断点**不修改磁盘上的文件**,只改内存里的映像——重启进程断点消失,gdb 负责每次重新插;
- 条件断点为什么**慢**:每次命中(哪怕条件不满足)都要走一遍"trap→内核→gdb→判断→恢复→单步→再插"的完整往返。**命中即停,条件由 gdb 用户态判断**;
- 为什么断在共享库/只读内存可能失败:写不进去(这时换硬件断点);
- `b *地址` 与 `b 函数名` 的区别只是"地址怎么来的"(符号表查出来的)。

### 1.2 硬件断点与 watchpoint:CPU 亲自站岗

x86 CPU 有 **4 个调试地址寄存器(DR0~DR3)+ 1 个控制寄存器(DR7)**:你告诉 CPU"地址 X 发生读/写/执行时叫醒我",CPU 在**流水线里顺手比对**,零修改代码、几乎零速度代价。
- `hbreak` = 硬件断点(最多 4 个);`watch var` = 对 var 的地址下"写断点"(本质同上)——**watchpoint 能抓"谁改的"就是靠它**;
- 软件断点没有数量限制(每个都是一次 0xCC 改写),硬件断点只有 4 个但**能看只读内存**;
- watchpoint 变量被**优化进寄存器**时就下不了(没有地址了)——Debug 构建救你。

### 1.3 单步、attach、符号表:三件配套真相

- **单步(n/s)** = 给 EFLAGS 置 Trap Flag:CPU 执行**一条**指令就 trap 一次。s 与 n 的区别只是"下一步停在函数内还是函数后"——gdb 靠解析指令/符号判断要不要先在子函数下临时断点;
- **attach 的真相**:gdb 调 `ptrace(PTRACE_ATTACH, pid)`——内核给目标进程发 **SIGSTOP**,并把 gdb 设为它的 tracer。之后 gdb 对它的所有权力(读内存/改内存/接管信号)都来自 ptrace 这一个系统调用。**attach 必冻结进程,因为 ptrace 的模型就是"tracer 全权指挥"**;
- **符号表** = `-g` 时编译器把 DWARF 调试信息(`.debug_info/.debug_line` 等段)塞进 ELF 文件:gdb 靠它把"地址 0x4011a3"翻译成"Logger.cc:45 的 log_line"。`optimized out` 的原因:`-O2` 下变量只存在于寄存器/被合并,DWARF 里就没有它的位置信息——**不是 gdb 笨,是信息根本没存**;
- **core dump 的真相**:每个信号都有默认动作,`SIGSEGV/SIGABRT` 的默认动作是 "Core"(见 `man 7 signal` 的表格)——内核把进程的寄存器组+每线程栈+内存映射打包成一个 **ELF 类型的 core 文件**(尸体快照)。gdb 打开 core = 读尸体重建现场,不是"回放执行"。

### 1.4 亲手摸到原理(四个实验)

**实验①|tracer 是谁,/proc 早写着呢**
```bash
./build/ring_test &            # 随便一个会跑一阵的
gdb -p $(pgrep ring_test)      # attach
# 另开一个终端:
grep TracerPid /proc/$(pgrep ring_test)/status
```
【看到】`TracerPid: <gdb 的 pid>`(没被 trace 时是 0)——**"被调试"是内核可见的一等状态**,不是玄学。gdb 里 `detach` 后再看,变回 0。

**实验②|硬件断点的"4 个上限"**
```
(gdb) hbreak main
(gdb) hbreak log_line
(gdb) hbreak handleRead
(gdb) hbreak handleClose
(gdb) hbreak handleWrite        # 第 5 个
(gdb) hbreak onMessage          # 第 6 个,然后 r
```
【看到】gdb 报类似 `Cannot insert hardware breakpoints ... Could not insert hardware breakpoint`(数量/环境相关,报错原文可能不同)——**硬件资源就 4 个,超额即拒**;换普通 `b` 就没有这限制。(若你的环境干脆不支持 hbreak,报错本身也是信息:虚拟化没透传 DR。)

**实验③|看看符号住在 ELF 的哪**
```bash
readelf -S ./build/log_demo | grep debug
```
【看到】`.debug_info .debug_line .debug_abbrev ...` 一串段——这就是 `-g` 塞进去的东西。再试:`strip ./build/hello` 后 `gdb ./build/hello` 打 `b main` 报 `No symbol table`,因为**这些段被删了**。

**实验④|条件断点到底多慢(量化 1.6 的结论)**
```cpp
// tests/bench_loop.cc
volatile long sum = 0;
int main() { for (long i = 0; i < 5000000; ++i) sum += i; }
```
```bash
time ./build/bench_loop                      # 基线,约 0.01s
gdb ./build/bench_loop
(gdb) b bench_loop.cc:3 if i == 99999999     # 条件永不满足
(gdb) r
```
【看到】`r` 挂着不动很久(百万次 trap 往返)→ Ctrl+C 打断,`bt` 可见停在循环里——**每次 i++ 都停了一次让 gdb 判断**。结论:热路径条件断点 = 自虐;正确姿势是把条件写进程序(`if (i==X) __builtin_trap();` 编译期埋点)或用断点命令里的 `continue`。

### 1.5 查案复盘:为什么"卡住"要看 `thread apply all bt`

`12`§RingBuffer 实验①(漏 `|| stopped_` 的永久挂起):attach 后四个消费者栈顶全是 `__pthread_cond_wait_common`。**原理视角**:条件变量的等待= `futex` 系统调用睡眠;线程"卡住"只有三种本质(等锁/等 IO/等事件源),而**调用栈就是"它此刻在等什么"的档案**——栈顶函数名直接分诊。gdb 没有魔法,它只是把每个线程"停下的那一刻"的栈(内核保存的)读给你。
【面试一句话】"软件断点是运行时把指令首字节改成 int3,命中触发 SIGTRAP 由 gdb 接管;硬件断点用 DR0-DR7 调试寄存器,不修改代码所以能断只读内存,但只有 4 个;gdb 一切能力来自 ptrace,attach 本质是让内核给目标发 SIGSTOP 并登记 tracer。"

---

## 2|tcpdump/libpcap:内核网络栈上的"分接头"

### 2.1 AF_PACKET:网络栈入口处开的旁路

网卡驱动收到一个帧后,交给内核协议栈;**在"交给协议栈之前"这个路口,内核留了一个分发点**:所有 AF_PACKET 套接字(tcpdump 的底层)都会拿到一份拷贝。发送方向同理(协议栈发往后、驱动发出前)。

```
                  ┌──► 协议栈(IP/TCP 处理)──► 应用 read()
网卡驱动收包 ──► ┤
                  └──► AF_PACKET 拷贝 ──► BPF 过滤器(内核里跑!)
                                    └──► libpcap(用户态)──► tcpdump 显示 / -w 存文件
```
**由此推出的一切**:
- tcpdump 看到的是**协议栈之前的原始帧**——所以连"即将被防火墙丢弃"的包、"应用从来没 read"的包都能看到(见 2.4 复盘);
- 需要 root:AF_PACKET 是"全流量旁路",能力越大权限越大(CAP_NET_RAW);
- 抓包有一定性能税(每包一次拷贝+过滤),生产环境用 `-w` + 精确过滤器降低影响。

### 2.2 BPF:过滤器是一段"在内核里跑的小程序"

你写的 `tcp port 9000` 会被 libpcap **编译成经典 BPF 指令**(一个小虚拟机的字节码),通过 setsockopt 挂到内核抓包点上,**每个包先在内核里跑这段程序,通过才拷贝给用户态**——过滤得早,拷贝得少。
**亲手摸到它**:
```bash
tcpdump -d 'tcp port 9000'
```
【看到】(大意)
```
(000) ldh      [12]                  ← 读以太网帧第 12 字节起的 2 字节(类型字段)
(001) jeq      #0x800       jt 2 jf 12   ← 是 IPv4 吗?不是就跳到 12(不匹配)
(002) ldb      [23]                  ← 读 IP 头协议字段
(003) jeq      #0x6         jt 4 jf 12   ← 是 TCP 吗?
(004) ldh      [20]                  ← 读目的端口
(005) jeq      #0x2328       jt 10 jf 6  ← == 9000?命中
...
```
这就是"过滤器在内核执行"的**字面证据**——你亲眼看到了那十来条指令。(`-dd` 给 C 数组版,嵌进你自己的抓包程序用。)

### 2.3 混杂模式与 pcap 文件

- **混杂模式(promiscuous)**:正常网卡只收"MAC 是我"的帧;混杂模式连"别人的"也收(hub 时代嗅探全网靠它;交换机时代用途缩小,但 tcpdump 一开会看到一些"不是你的"组播/广播帧)。`ip link` 里 `PROMISC` 标志即此,验证:`sudo tcpdump -i eth0 &` 后 `ip link show eth0`;
- **pcap 文件** = 全局头(链路类型/魔数)+ 每包一条(时间戳+长度+原始帧字节)。时间戳是**内核抓到那一刻**打的——所以"包到达顺序"以 pcap 为准,比应用日志的打印时间可靠;
- **Wireshark 的角色**:纯用户态解析器(dissector)按协议树逐层解码;`tcp.analysis.retransmission` 这类**不是包里的字段**,是 Wireshark 根据 seq/ack **推理**出来的"专家意见"(同一 seq 未被 ACK 又发=重传)——推理就可能误判(乱序被当成重传),排障时留个心眼。

### 2.4 大坑预告 + 查案复盘

**坑:抓本机发出的包,TCP 校验和显示 bad**——物理网卡有"校验和卸载":校验和由**网卡硬件在发出最后一步**填,而抓包点在这之前,你看到的校验和字段是没算完的伪值。**不是 bug**。(回环口 lo 一般没有此现象。)可关闭验证:Wireshark 首选项→Protocols→TCP→Validate the checksum;或 `ethtool -K <网卡> tx off` 做对照实验。

**复盘:`13`§实验④(ET 只读一次,数据"卡死")——tcpdump 证明数据其实到了**
ET 服务器只 read 一次,客户端剩下的数据"永远没来"。这时抓包:
【看到】客户端的数据包都到了,**服务器内核也回了 ACK**——没有任何重传。
【原理结论】tcpdump 站在协议栈入口:包进了服务器内核、躺在**接收缓冲区**里等应用来 read;是**应用没读**,不是网络没送。一次抓包,把"网络问题"和"应用问题"一刀切开——这就是这个工具的价值。

【面试一句话】"tcpdump 基于 AF_PACKET 套接字,在协议栈入口分接所有帧;BPF 过滤器编译成小字节码在内核逐包执行,通过才拷到用户态;Wireshark 的重传/乱序标记是根据 seq/ack 的推理,不是协议字段。"

---

## 3|strace:ptrace 的"系统调用版"

### 3.1 原理:每个 syscall 停两次

gdb 用 ptrace 是"等 trap";strace 用同一个系统调用的另一种模式 `PTRACE_SYSCALL`:**在每次系统调用的入口和出口各停一次**,strace 借机记下参数/返回值再放行。

```
你的程序:  执行... ──进入内核──> read(fd,...) ──返回──> 执行...
                 │停①记参数      (内核干活)     │停②记返回值
                strace 插手                    strace 插手
```
**由此推出的一切**:
- **慢是结构性的**:每个系统调用多了两次"停下→切到 strace→记录→放行"的往返。syscall 越密集,惩罚越狠(纯计算程序几乎无感);
- `-f` 能跟子进程:fork/clone 时 strace 通过 ptrace 选项自动"接管"孩子;
- 它**看得见边界**(syscall),**看不见内部**(内核里发生了什么、用户态函数调用)——所以"strace 一切正常但程序还是慢"时,该换 perf 了。

### 3.2 亲手摸到原理(两个实验)

**实验①|量化"每个 syscall 的税"**
```bash
time ./build/log_demo
time strace -o /dev/null ./build/log_demo
```
【看到】strace 版慢了数倍(log_demo 没几个系统调用,税额占比夸张地显眼——正是教学要的效果);再看账单:`strace -c ./build/log_demo` 列出每个 syscall 的次数与耗时占比。
**结论**:strace 是**诊断工具不是观测平台**——定位到"哪类调用异常"就该撤,长期观测用 perf/eBPF(它们在内核里记,不往返用户态)。

**实验②|内核把"此刻在哪个系统调用"直接挂在 /proc 里(不用任何工具)**
```bash
sleep 60 &
cat /proc/$!/syscall
```
【看到】形如 `35 0 0 0 0 0 0 0 0 ...`——35 是 `clock_nanosleep` 的系统调用号,后面是参数和栈/指令指针。**观测口本来就是内核的公开设施**,工具只是把它包装得好看。

### 3.3 查案复盘:bind"自首"案(`17`§Part 3 实战 B)

忘 htons 的服务器,`strace -e bind` 启动第一行就打出 `sin_port=htons(10275)`。
**原理视角**:strace 停在**入口**,把**寄存器里传进来的 sockaddr 结构**逐字段解码给你——bug 在参数里,而入口正是参数的展览窗口。这就是"启动类怪病先 strace"的完整逻辑链。

【面试一句话】"strace 和 gdb 同根(ptrace),用 PTRACE_SYSCALL 模式在系统调用入口/出口各停一次记录参数返回值,结构性开销是每调用两次上下文往返;所以它是诊断器,不是常驻观测。"

---

## 4|Sanitizer:编译器把你的代码变成"自带安检门的代码"

### 4.1 ASan 三大件:影子内存、红区、隔离区

**①影子内存(shadow memory)**:ASan 运行时在进程地址空间里划出一块巨大映射,规定:**应用内存每 8 字节,对应影子区 1 字节**,该字节记录这 8 字节"是否可访问"及"为什么不可访问"。x86-64 上的换算公式(背下来,实验要用):

```
影子地址 = (应用地址 >> 3) + 0x7fff8000
影子字节的取值:
  0x00        这 8 字节全部可访问
  0x01~0x07   只有前 N 字节可访问
  0xfa        堆左红区(heap left redzone)
  0xfb        堆右红区
  0xfd        已释放的堆内存(use-after-free 的"案发现场标记")
  0xf1/0xf2   栈红区
```
**②插桩**:编译器把你的每次 load/store 改写成:
```
原代码:  x = *p;
插桩后:  if (影子(p) != 0) __asan_report_load(p);   // 查 1 字节影子,而不是扫全部内存
         x = *p;
```
查影子是 O(1) 的查表,这就是"2 倍减速"而非"20 倍"的原因。
**③红区+隔离区**:malloc 时在**你请求的大小前后各垫一圈"毒化"的红区**(越界读写会先踩进红区,影子值 0xfa/0xfb 暴露它);free 时**不立刻归还**内存,而是整块标成 0xfd 丢进隔离区(quarantine)晾一段时间——所以 UAF 哪怕隔了一千行代码才发生,读到的还是被标记的"案发现场"。
**报告三段式(现场/谁释放/谁分配)的原理来源**:现场=查影子发现 0xfd;"谁释放"=free 时的插桩留下的栈;"谁分配"=malloc 时留的栈——三次记录,一次呈现。

### 4.2 亲手摸到原理(本篇最魔法的实验:摸影子内存)

`tests/asan_shadow.cc`(**只在 ASan 构建下有效**):
```cpp
#include <cstdint>
#include <cstdio>
int main() {
    char* p = new char[8];                                  // 8 字节正好占 1 个影子字节
    unsigned char* s = (unsigned char*)(((uintptr_t)p >> 3) + 0x7fff8000);
    printf("app    = %p\n", (void*)p);
    printf("shadow = %p\n", (void*)s);
    for (int i = -4; i <= 3; ++i)
        printf("  shadow[%+d] = 0x%02x\n", i, s[i]);       // 前后各看几个
    delete[] p;
    printf("after free: shadow[0] = 0x%02x\n", s[0]);      // 再看同一字节
    return 0;
}
```
【做】ASan 构建跑(注意别开 UBSan 干扰输出)。
【看到】
```
app    = 0x602000000010
shadow = 0xc0c400000020        ← (app>>3)+0x7fff8000,亲手验算!
  shadow[-4] = 0xfa            ← 左红区(毒化)
  shadow[-3] = 0xfa
  shadow[-2] = 0xfa
  shadow[-1] = 0xfa
  shadow[+0] = 0x00            ← 你那 8 字节:可访问
  shadow[+1] = 0xfb            ← 右红区
  shadow[+2] = 0xfb
  shadow[+3] = 0xfb
after free: shadow[0] = 0xfd   ← ★释放后同一字节变成 0xfd(隔离区标记)
```
你刚才**亲手读到了 ASan 的内部账本**:分配那一刻红区就位、释放那一刻打上 0xfd——报告里所有"魔法结论"都来自这张表。(地址的具体数值因运行而异,结构不变。)

### 4.3 由原理推出的使用规律

| 现象 | 原因 |
|---|---|
| Debug 默认开、Release 不开 | 影子内存≈2 倍 RSS、插桩≈2 倍耗时——**正确性工具不该上生产线**(或用极小采样率) |
| WSL2 的 `mmap_rnd_bits` 坑 | ASan 要一段**位置固定的巨大影子区**,和内核地址随机化区间撞车 |
| 越界 1 字节有时不报? | 8 字节粒度:同一影子字节内"前 7 后 1"要靠 0x01-0x07 标记;对齐空洞里的越界是 ASan 的盲区 |
| UAF 隔很久才发生也能抓 | quarantine 晾着不还,0xfd 一直在 |
| TSan 下不能同时开 ASan | 两者都要插桩/占资源,互斥;且 TSan 只管"顺序"不管"边界" |

### 4.4 TSan 与 valgrind(原理各三句话)

- **TSan**:给每个线程配"向量时钟",所有同步原语(mutex/atomic/线程创建)都被插桩上报,**两个访问之间若不存在"先行发生"(happens-before)边且至少一个是写 → race**。比 ASan 慢得多(5~15×),但**它报的 race 都是真 race**(有严格理论保证);反过来,没跑到的路径它不报(漏报)。
- **valgrind(memcheck)**:不走编译器——它把你的程序**逐指令翻译**成自己的中间码再夹带检查执行(动态二进制重写),用"影子位"逐位追踪"这 1 bit 是否已定义/可访问"。**无需重编译**所以能查第三方黑盒程序,代价 10~30× 慢。
- **对比记忆**:ASan 改代码(编译期)、valgrind 翻译代码(运行期)、TSan 记时序——三个不同的"观测点"。

【面试一句话】"ASan 靠 8:1 的影子内存+红区+free 隔离区,把每次访变成了 O(1) 查表,所以只有约 2 倍开销;UAF 能事后抓到是因为释放的内存在隔离区晾着且影子标了 0xfd;TSan 用向量时钟判定 happens-before,报告零误报但只覆盖跑到的路径。"

---

## 5|perf 与火焰图:CPU 自带的仪表盘

### 5.1 PMU:CPU 里数百万个"里程表"

现代 CPU 内部有一组**性能计数单元(PMU)**:周期数、指令数、缓存未命中、分支预测失败……每个都是"事件发生就 +1"的硬件计数器。perf 的两种模式:
- **计数**(`perf stat`):跑完读总数——宏观体检;
- **采样**(`perf record -F 199`):让计数器**每 N 个事件溢出一次产生中断**,中断里记下当前 PC+调用栈——用极低的开销"抽查"CPU 在哪,频率 199 次/秒即每 5ms 一次。
没有 PMU 时退化为**软件事件**(cpu-clock 定时器)——WSL2 里能用的就是它(WSL2 内核是微软定制,不透传硬件 PMU,也不匹配发行版的 linux-tools,这就是 `11` 里要手动 ln -s 的根因)。

### 5.2 火焰图的本质:采样直方图

`perf script` 输出 = 一列栈样本;stackcollapse 把每条栈"拍扁"、flamegraph 聚合计数画矩形——**宽度=样本数≈CPU 时间占比**。**由此推出**:①采样是统计,5ms 里的小函数可能整场零命中(**火焰图看不见 ≠ 没开销**);②两根柱子互斥地宽才说明问题,差 3% 属于采样噪声(W18 循环"每轮只改一个变量+复测"的统计学理由)。

【面试一句话】"perf 采样靠 PMU 计数器溢出中断,每秒 199 次记 PC+栈;火焰图是样本直方图,宽度是统计意义上的 CPU 占比,小函数有漏采可能。"

---

## 6|git bisect:用二分法抓"上周还好好的"

版本控制不是 debug 工具?**git bisect 是**——它是"哪次提交引入了 bug"的机器化答案。原理:提交历史是一条链,给定"好点 a、坏点 b",二分取中点测试,`log(b-a)` 次就能锁定首个坏提交。

**保姆实战(在 netkit 仓库造一次"考古")**:
```bash
# 1) 造历史:6 个 commit,第 4 个埋雷(过滤条件 < 写成 <=,级别过滤悄悄失效)
git checkout -b bisect-lab
for i in 1 2 3; do echo "// step $i" >> docs/lab.md; git add .; git commit -m "step $i"; done
sed -i 's/if (lv < g_level) return 0;/if (lv <= g_level) return 0;/' base/Logger.cc   # 以你仓库实际代码为准
git commit -am "step 4"
for i in 5 6; do echo "// step $i" >> docs/lab.md; git add .; git commit -m "step $i"; done
cmake --build build && ./build/logger_test          # 失败!但 6 个 commit 看哪个?

# 2) 二分(全程机器问你,你只回答 good/bad)
git bisect start
git bisect bad                        # 当前是坏的
git bisect good HEAD~6                # 6 个之前是好的
# git 自动 checkout 中间的 step 3/4 → 你:cmake --build build && ./build/logger_test
git bisect good   # 或 bad,按结果回答
# ...两三轮后:
# xxxxxxx is the first bad commit  ← 第 4 个,当场锁定
git bisect reset                     # 收工回原分支

# 3) 自动化版(有测试脚本就能全自动):
git bisect start HEAD HEAD~6
git bisect run sh -c 'cmake --build build >/dev/null 2>&1 && ./build/logger_test >/dev/null 2>&1'
```
**由此推出的一切**:①"测试齐全"的隐藏福利——**测试就是 bisect 的无人驾驶传感器**(doctest 在这里从"作业"变成"考古工具");②svn 没有好用的 bisect(集中式+目录级版本号,遍历成本高),这是 git 面试的常客差异点;③定位到 commit 后看 diff 通常 10 行内——**bug 的"出生证明"比 bug 的"症状"好读一百倍**。

【面试一句话】"git bisect 在提交链上二分,配 `bisect run + 测试脚本`可全自动定位首个坏提交;前提是每个 commit 可构建、测试可信——这正是我们坚持小步提交+单测的原因之一。"

---

## 7|原理速答卡(打印背面)

```
断点什么?      运行时把指令首字节改成 0xCC,trap 给 gdb;硬件断点用 DR0-7 不改代码
attach 为什么冻?ptrace 模型=tracer 全权指挥,附着即 SIGSTOP
watch 靠什么?   调试地址寄存器的"写断点",谁写这个地址 CPU 叫谁
optimized out?  -O2 下变量只在寄存器,DWARF 里没记录信息
core 是什么?    致命信号的默认动作:内核把寄存器+栈+映射写成 ELF 尸体,gdb 读尸
tcpdump 挂哪?   AF_PACKET:协议栈入口的旁路分接,root 才有
过滤在哪跑?     BPF 字节码在内核逐包执行(tcpdump -d 可见)
重传标记哪来?   Wireshark 按 seq/ack 的推理,不是协议字段
strace 为什么慢?每 syscall 入口出口各停一次,两次切换到 tracer
ASan 为什么快?  8 字节→1 字节影子,O(1) 查表;红区+隔离区抓越界/UAF
UAF 为何能抓?   free 后不还内存,影子标 0fd 晾着
TSan 判据?      向量时钟,无 happens-before 边的冲突读写;零误报但只覆盖跑到的
perf 采样原理?  PMU 计数器溢出中断记 PC+栈;火焰图=样本直方图
bisect 原理?    提交链二分,测试当传感器可全自动
```

**学习方法提醒**:这 14 行不是背的,是每条都对应你做过的一个实验(0xCC 看过 `-d` 的指令、摸过影子字节、数过 strace 的税)——**做过实验的原理才属于你**。W20 面试前,把速答卡盖住右列自测一遍。
