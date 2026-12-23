# 17 · 保姆级 Debug 工具全家桶:gdb / tcpdump+Wireshark / strace / Sanitizer / svn

> 定位:前 16 份文档里工具都是"随用随讲";本篇是**集中训练营**——每个工具从安装到查案全流程,并标注**"第几周第一次上手、配合哪个实验"**。
> 用法:不用今天全学。照着 Part 6 的"引入时间表",到周了回来翻对应 Part。

---

## Part 0|一次性环境准备(5 分钟,以后零安装)

```bash
sudo apt install -y gdb tcpdump strace ltrace valgrind subversion
```
逐个验证:`gdb --version` / `tcpdump --version` / `strace -V` / `valgrind --version` / `svn --version`(每个都应出版本号——和 `00`§A4 同一纪律)。
Wireshark **装在 Windows 侧**(GUI 用 Windows 版,抓包文件从 WSL 拷过去):浏览器开 https://www.wireshark.org/download.html → Windows x64 安装包 → 一路下一步(组件页保持默认,**勾上安装 Npcap**)。
【为什么这样分工】WSL2 的 lo(回环)在 Windows 侧看不见;所以标准工作流 = **WSL 里 tcpdump 存文件 → 拷到 /mnt/c → Windows Wireshark 打开**。

---

## Part 1|gdb:从入门到查案(五级台阶)

> ▶ 引入节点:W1 就用 L1(`00`§D);W3 上 L3+L4(查 `12` 实验①的挂起);W10 用 L5 断点地图(`14`§一);W20 面试白板默写 L1。
> 前提:所有可执行文件都带 `-g` 编译(我们的 CMake Debug 模式已带)。

### L1|基本盘(背下来,天天用)

```bash
gdb ./build/log_demo
```
```
(gdb) b main              # 断点(b 是 break 缩写)
(gdb) b base/Logger.cc:45 # 按文件:行号打断点——看报错行号后第一反应
(gdb) r                   # run;程序停在 main
(gdb) n                   # next:单步(不进函数)
(gdb) s                   # step:单步(进函数)
(gdb) finish              # 把当前函数跑完、停在返回处
(gdb) p msg               # print 任意变量/表达式
(gdb) p head_->next       # 链表也能顺着摸:p 是"在你的程序里再写一行代码"
(gdb) bt                  # backtrace:调用栈——"我是怎么走到这的"
(gdb) frame 2             # 跳到栈的第 2 层(配合 bt 用)
(gdb) info locals         # 当前帧全部局部变量
(gdb) c                   # continue:跑到下一个断点
(gdb) q                   # 退出
```

**进阶三板斧(第二周就该会)**:
```
(gdb) b log_line if lv == 1                     # ★条件断点:只在 ERROR 级停
(gdb) watch count_                              # ★数据断点:谁改了 count_ 立刻停(并发 bug 猎枪)
(gdb) display pool.used()                       # 每步自动打印——盯变化
(gdb) commands 1                                # ★断点命令:把断点变成"免费日志"
> silent
> printf "log_line lv=%d line=%d\n", lv, line
> continue
> end
(gdb) catch throw                               # C++ 异常抛出的瞬间停下(比在 catch 打断点准)
```

**看 C++ 容器**:`p vec` 直接能看(gdb 自带 libstdc++ pretty printer);`p vec._M_impl._M_size` 看长度;`p str.c_str()` 看字符串内容。

### L2|第一次实战:把 `00`§G1 的 Logger 调一遍

【做】`gdb ./build/log_demo` → `b log_line` → `r` → 到站后:
1. `p lv` `p fmt` `p line`——把参数看全;
2. `n` 走过 `va_start` 后 `p ap`(看到的地址就是栈上的可变参数区);
3. `finish` 走完函数,`p $rax`(返回值=写出的字节数,x86-64 返回值在 rax);
4. `bt`——看看是谁调的它(main)。
【目的】练"停在函数→看参数→单步→看返回值"的肌肉记忆。

### L3|多线程三板查(死锁/挂起的标准流程)

```
(gdb) info threads               # 线程列表:号/LWP/正在哪
(gdb) thread 3                   # 切到 3 号线程
(gdb) thread apply all bt        # ★★所有线程的调用栈,一张图看全场
(gdb) thread apply all p state_  # 所有线程里打印同一个变量(状态对账)
(gdb) set scheduler-locking on   # 单步时锁住别的线程(多线程单步专用,用完 off)
```

**【实战案例】查 `12`§RingBuffer 实验①的永久挂起**:
```bash
./build/ring_test &            # 卡死
gdb -p $(pgrep ring_test)
(gdb) thread apply all bt
# 看到 4 个消费者栈顶全是 __pthread_cond_wait_common → 铁证:谓词漏了停机条件
(gdb) p stopped_               # 再看一眼:true,但没人会再醒 → 实锤
(gdb) detach                   # ★放走进程(不打死),回去改代码
```
**记住这个模式:挂起类问题 = attach + thread apply all bt + 看大家卡在哪。**`12` 的线程池自死锁、`14` 的实验③,全用同一招。

### L4|attach 生产线上的进程(不重启、不打扰)

```bash
gdb -p $(pgrep -f echo_netlib)      # 直接附上
(gdb) b TcpConnection::handleRead   # 服务器在跑,断点照样下
(gdb) c                              # nc 连一下,立刻停在读路径
... 查完 ...
(gdb) detach                         # ★礼貌离开:进程继续跑
```
【救】`ptrace: Operation not permitted` → WSL2 的 yama 限制:`sudo sysctl kernel.yama.ptrace_scope=0`(或干脆 `sudo gdb -p ...`)。
【纪律】attach 调试会**冻结进程**,生产环境慎用;学习期放心用。

### L5|core dump:事后验尸(崩了人不在现场)

```bash
ulimit -c unlimited                          # 当前 shell 允许 core(写进 ~/.bashrc)
cat /proc/sys/kernel/core_pattern            # 看 core 文件生成规则
# 若输出是 "core":崩在当前目录生成文件 core
./build/ring_test                            # 假设它崩了,当前目录出现 core
gdb ./build/ring_test core
(gdb) bt                                     # ★崩溃瞬间的完整栈,人不在也能查案
```
【WSL2 提醒】若 core 一直不出现:core_pattern 可能被 systemd/apport 接管,`echo core | sudo tee /proc/sys/kernel/core_pattern` 改回简单模式(改完生效,重启失效,学习够用)。
**【必练】**把 `14`§实验①(use-after-free)在**关掉 ASan** 的构建下跑几次——它可能直接崩出 core,拿 gdb 验尸;对比"ASan 三段式报告"与"裸奔 core"的信息量差,体会为什么我们把 ASan 设为默认。

### L6(选)|gdb 的"IDE 感"(TUI)

```
(gdb) layout src      # 上源码下命令的界面
Ctrl+X 2 / Ctrl+X A   # 切换窗口
```
VSCode 里调试(图形断点,鼠标悬停看变量):`Run and Debug → create launch.json`,最小配置:
```json
{ "version": "0.2.0", "configurations": [
  { "name": "debug current file", "type": "cppdbg", "request": "launch",
    "program": "${workspaceFolder}/build/${fileBasenameNoExtension}",
    "args": [], "cwd": "${workspaceFolder}", "stopAtEntry": false } ] }
```
(先 `cmake --build build` 再 F5;GUI 适合日常,**命令行 gdb 是面试技能,别只会按 F5**。)

### gdb 恐慌对照表

| 报错/症状 | 原因 | 解法 |
|---|---|---|
| `No symbol table is loaded` | 没带 -g / 跑了 strip 过的包 | Debug 构建重编 |
| `<value optimized out>` | -O2 把变量优化没了 | 调试用 Debug(-O0) |
| `Reading symbols ... no debugging symbols` | 编的不是这个文件 | 确认路径,用 `file` 命令载符号 |
| 断点下了但不停 | 多进程 fork 出去的子进程没跟 | `set follow-fork-mode child` |
| p 打印 std::string 是乱码结构 | pretty printer 没加载 | `p str.c_str()` 兜底 |

---

## Part 2|tcpdump + Wireshark:网络程序的显微镜

> ▶ 引入节点:W5 第一次抓包(`08`§W5);W5-8 的三大标注作业(`13`§一.2);W9 看拥塞曲线;W16 压测行为存证;W17 看自己发的 SYN-ACK(`16`§一.2)。

### 1|tcpdump 保姆参数表(先背 6 个)

| 参数 | 意思 | 例 |
|---|---|---|
| `-i lo` | 抓哪块网卡(lo=回环) | 本机自测全用 lo |
| `-nn` | 端口/IP 不做名字解析 | 输出快且干净,建议常带 |
| `-w 文件` | 存成 pcap(给 Wireshark) | `sudo tcpdump -i lo -nn -w /tmp/a.pcap tcp port 9000` |
| `-r 文件` | 回放 pcap | `tcpdump -r /tmp/a.pcap` |
| `-X` | 十六进制+ASCII(SOCKS5 逐字节走读用) | `13`§一.1 |
| `-c 100` | 抓 100 个包就停 | 自动化脚本用 |

**过滤器(BPF 语法,写在最后)**:`tcp port 9000` / `udp port 53` / `host 10.0.0.2` / `tcp port 9000 and host 127.0.0.1` / `not arp`。
组合拳(最常用):
```bash
sudo tcpdump -i lo -nn -w /tmp/netkit.pcap 'tcp port 9000 or tcp port 9101'   # 抓两头
cp /tmp/netkit.pcap /mnt/c/Users/你的Windows用户名/Desktop/                    # 拷给 Wireshark
```

### 2|Wireshark 五个必会动作(装好后的第一次操作)

1. **打开 pcap**:文件→打开(或直接双击)。每行=一个包;点中一个包,中间窗显示协议分层,底窗显示字节——**三层对照读一个包**就是走读;
2. **Follow TCP Stream**(用得最多):右键任意 TCP 包 → Follow → TCP Stream → 弹出窗口里**两个方向两种颜色**,HTTP 请求/响应一眼看完(过滤栏自动变成 `tcp.stream eq N`);
3. **Expert Information**(体检报告):左下角圆点/分析菜单 → 汇总所有异常:**红色=RST/重传风暴,黄色=重传/快速重传/零窗口**——打开任何 pcap 先点它;
4. **Time-Sequence 图**(看拥塞控制):统计→TCP Stream Graphs→Time Sequence:锯齿=丢包重传回退,**指数上升段=慢启动**——`11`§W9 实验 2 的图形证据;
5. **IO Graph**(看吞吐曲线):统计→IO Graph,横轴时间纵轴包数——压测时"吞吐掉崖"的时刻在这里对齐。

### 3|显示过滤器速查(顶部过滤栏,和 BPF 不是一套语法!)

| 想看什么 | 过滤器 |
|---|---|
| 所有 SYN | `tcp.flags.syn == 1` |
| 纯 SYN(不带 ACK,即第一次握手) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| 所有重传 | `tcp.analysis.retransmission` |
| 所有 RST | `tcp.flags.reset == 1` |
| 某 TCP 流 | `tcp.stream eq 3` |
| HTTP 404 | `http.response.code == 404` |
| ICMP | `icmp` |

### 4|实战作业(把 `13` 的三作业升级到 Wireshark)

- [ ] 作业 A:抓一次完整 nc 会话,Follow Stream 看你敲的字;Expert Info 应无异常;
- [ ] 作业 B:`kill -9` 杀 nc,过滤 `tcp.flags.reset == 1` 找到 RST,和正常 FIN 的四次挥手对比截图;
- [ ] 作业 C:netem loss 5% 下抓 30 秒,过滤 `tcp.analysis.retransmission` 数重传数,和 Time-Sequence 图的锯齿对上;
- [ ] 作业 D(W16):压测 LB 时同时抓前端与后端口,对比"客户端视角"与"后端视角"的包行为——你转发面是否引入了额外延迟,Follow 两条 stream 的时戳差一目了然。

---

## Part 3|strace:系统调用的行车记录仪

> ▶ 引入节点:W5(看服务器启动的 socket/bind/listen/accept 全家福);W12(htons 错位实验的第二证据);任何时候"程序卡住/行为怪异"的第一反应。

### 1|四种用法

```bash
strace -e trace=network ./build/echo_thread 9000   # ① 启动期网络调用全家福
strace -p $(pgrep -f httpd) -e trace=read,write    # ② attach:只看读写
strace -p PID -f                                   # ③ 跟踪 + 子进程(-f)
strace -c -p PID                                   # ④ 统计模式:各 syscall 次数/耗时总表
```

### 2|两个必做实战

**实战 A|启动全家福(W5,第一次跑 echo 就做)**
【做】`strace -e trace=network ./build/echo_thread 9000`
【看到】(逐行就是 `08`§W5 的代码对应的系统调用)
```
socket(AF_INET, SOCK_STREAM, IPPROTO_IP) = 3
setsockopt(3, SOL_SOCKET, SO_REUSEADDR, ...) = 0
bind(3, {sa_family=AF_INET, sin_port=htons(9000), sin_addr=inet_addr("0.0.0.0")}, 16) = 0
listen(3, 511) = 0
accept4(3, ...)         ← 卡在这里(阻塞等待),nc 连一下就继续
```
**认知升级**:你写的每个库函数(socket/bind/listen)都精确对应一行系统调用——**代码和内核之间没有魔法**。

**实战 B|htons 错位的第二证据(W12 复习 `13`§实验③)**
【做】把忘写 htons 的版本用 `strace -e bind ./build/echo_thread 9000` 启动。
【看到】`bind(3, {... sin_port=htons(10275) ...})`——**不用 ss、不用连不上,启动第一行就"自首"了**。
【结论】strace 是"**让程序自己交代**"的工具;排障优先级:先让程序自述(strace/gdb),再外部观察(ss/tcpdump)。

**实战 C|卡住类问题的 30 秒流程**
`strace -p PID` → 看最后一行卡在哪个 syscall:`futex`(等锁/条件变量,去 L3 的 gdb) / `read`(等网络,去 tcpdump) / `poll/epoll_wait`(等事件,正常或事件源没来)——**一行输出分流三类问题**。

---

## Part 4|Sanitizer 三兄弟:让 bug 自己举手

> ▶ 引入节点:W1 起 ASan 常开(Debug 构建默认);W3 用 TSan 验 RingBuffer;W10 netlib 全绿门槛(`14`§三.3)。
> 三兄弟分工:**ASan 管内存(越界/UAF/泄漏)**,**UBSan 管未定义行为(溢出/错位)**,**TSan 管数据竞争**。ASan 与 TSan 不能同时开。

### 1|开关与常见误报处理

```cmake
# Debug 默认(已有):
set(CMAKE_CXX_FLAGS_DEBUG "-g -Wall -Wextra -fsanitize=address,undefined")
# 换 TSan 周(验并发模块时):
set(CMAKE_CXX_FLAGS_DEBUG "-g -Wall -Wextra -fsanitize=thread")
```
【WSL2 坑】ASan 报 `Shadow memory range interleaves with an existing memory mapping` → `sudo sysctl vm.mmap_rnd_bits=28`(详见 `00`§A7 排错表)。

### 2|读懂 ASan 报告(三段式取证)

```
==18541==ERROR: AddressSanitizer: heap-use-after-free on address 0x602000000010
READ of size 8 at 0x602000000010 thread T2                    ← ①案发现场:谁、在哪读了
    #0 TcpConnection::connectDestroyed() net/TcpConnection.cc:88   ← 你的代码第一行就是凶手
    #1 ...
                                                              ← ②谁释放的(freed by ... here)
    #0 operator delete(void*) ...
    #1 ~TcpConnection() ...
                                                              ← ③谁分配的(previously allocated)
    #0 operator new(unsigned long)
    #1 std::make_shared<TcpConnection> ...
SUMMARY: AddressSanitizer: heap-use-after-free net/TcpConnection.cc:88
```
**读法**:①现场(读/写/多大/哪个线程)→ ②释放栈(**谁杀的**)→ ③分配栈(**生于何处**)。三段拼起来就是完整案情——把 `14`§实验①跑一遍,亲眼看这三段对着你的代码。

### 3|valgrind(Sanitizer 的备胎)

```bash
valgrind --leak-check=full ./build/log_demo
```
**差异表**:ASan 快(2×减速)、需重编译、报错即崩;valgrind 慢(10~30×)、无需重编译、适合"第三方编译好的程序"与精算泄漏。**项目主线用 ASan,valgrind 当备用技能**——面试问"不用重新编译怎么查内存"时答它。

---

## Part 5|svn:实习生存包(公司还在用,一天学会)

> ▶ 引入节点:**W20 之前任意周末,1 小时**;滨江部分公司(海康系等)内部仍在 SVN,实习第一天就用的概率不低。
> 心智定位:**本项目主线仍是 git(GitHub 是简历资产);svn 是"入职生存技能"**。两者不冲突。

### 1|核心差异(先改世界观,再学命令)

| | git(分布式) | svn(集中式) |
|---|---|---|
| 历史 | 每人本地全有 | 只在服务器 |
| commit | 本地提交,push 才上服务器 | **commit 直接进服务器**(没网=没版本控制) |
| 版本号 | 每提交一个 hash | **全仓库统一递增整数**(r1234) |
| 分支 | 指针,秒建 | **目录拷贝**(svn copy),重 |
| 撤销本地改动 | git checkout -- 文件 | svn revert 文件(危险:直接丢,没有 stash) |

**命令映射表(会 git 就等于会一半 svn)**:

| 你会的 git | svn 等价 |
|---|---|
| git clone URL | svn checkout URL(简写 co) |
| git pull | svn update(up) |
| git commit + git push | svn commit -m "..."(ci) |
| git status | svn status(st) |
| git diff | svn diff(di) |
| git log | svn log -l 20 |
| git add 文件 | svn add 文件(svn 不自动跟踪新文件,**忘 add 是新手第一大事故**) |
| git checkout -- 文件 | svn revert 文件 |
| git branch / merge | svn copy URL URL -m "branch" / svn merge |

### 2|保姆实操(用 Apache 公开仓库练手,不装任何服务器)

```bash
mkdir -p ~/svnlab && cd ~/svnlab
svn ls https://svn.apache.org/repos/asf/ --depth=immediates   # ①只"看",不下东西
svn co --depth=immediates https://svn.apache.org/repos/asf/subversion/trunk svnsample  # ②浅检出
cd svnsample
svn info                # ③看仓库信息:URL、当前 revision
svn st                  # ④工作区状态(只读检出应为空;A=新增 M=改 ?=未跟踪 C=冲突)
svn log -l 5            # ⑤最近 5 条提交:revision + 作者 + 时间 + 消息
svn up                  # ⑥更新到最新(注意 svn 里"先 update 再 commit"是铁律,减少冲突)
svn diff -r HEAD~1:HEAD # ⑦看上一个 revision 改了什么
```
【看到】`Checked out revision 19xxxxx` 一行 + log 里真实的历史提交。
【只读纪律】Apache 仓库你没提交权限,**commit 会失败——正好体会"权限/评审"环节**;想练提交,让导师/同事给你公司仓库的读写权限后同流程。
【冲突流程(背)】up 时出现 `C conflict.txt` → 手动编辑解决 → `svn resolved conflict.txt` → commit。
【一句话工具】`git svn`(git 自带)可以在 svn 仓库上用 git 工作流,知道存在即可,实习先老实用原生。

---

## Part 6|工具×周织入表(把全家桶"一步步"装进 20 周)

| 周 | 新上手的工具 | 具体动作(配合已有文档) |
|---|---|---|
| W1 | gdb L1;git 基础;ASan 常开 | `00`§D 七连;Debug 构建默认 ASan |
| W2 | gdb L1 进阶(条件断点/watch);ASan 报告初读 | MemPool 实验③ |
| W3 | **gdb L3 多线程 + L4 attach**;TSan | `12`§Ring 实验①挂起查案(本篇 L3 案例);TSan 跑 4×4 |
| W4 | gdb 断点命令(免费日志) | 线程池实验①自死锁:attach + `thread apply all bt` |
| W5 | **tcpdump 入门 + strace 实战 A/B** | `08`§W5 抓包;本篇 Part 3 实战 A/B(启动全家福/htons 自首) |
| W6 | Wireshark 装机 + Follow Stream | 抓 ET 实验的"卡死"包 |
| W7 | Wireshark Expert Info / 显示过滤器 | `13`§作业 A、B(RST 对比) |
| W8 | netem 故障注入 + Time-Sequence 图 | `13`§作业 C;UDP 重传包逐个看 |
| W9 | Wireshark IO Graph;`ss -s` | bbr 对比实验的图形证据 |
| W10 | **gdb L5 断点地图 + core dump** | `14`§一三条线逐站断点;关 ASan 跑实验①收 core |
| W11 | perf 初识(可选)/ strace -c | 压测时 `-c` 看 syscall 热点总表 |
| W12 | tcpdump -X(SOCKS5 逐字节) | `15`§一.1;本篇 Part 2 抓包作业 |
| W13 | Wireshark 双流对比 | 客户端流 vs 上游流时戳差 |
| W14~15 | chaos 中的抓包存证 | `15`§实验③:DOWN/UP 时刻各留一个 pcap |
| W16 | 压测公平抓包;`pidstat`/`ss` 常态化 | `15`§三.3 checklist;本篇作业 D |
| W17 | **ip route / scapy 手术刀** | `16`§一.1;实验④⑤(坏包注入) |
| W18 | **perf + FlameGraph 全流程** | `11`§W18;`16`§二验证循环表 |
| W19 | 按选型:bpftrace / reuseport 观测 | `11`§W19 |
| W20 | **svn 生存包(1 小时)**;模拟面试白板 | 本篇 Part 5;`16`§四日程 |

**每天收工前的"工具复盘"一行**(加进错题本):今天用了哪个工具?哪个命令第一次用?有没有"本可以用工具 5 分钟定位但我手瞪眼 1 小时"的时刻?——**工具流不进肌肉记忆,等于没学**。

## 工具速查卡(打印贴显示器)

```
崩了      → ASan 三段式(现场/谁释放/谁分配) → 定位 → 复现 → 修
卡了      → gdb -p + thread apply all bt(等锁?) / strace -p(等 syscall?)
网怪      → tcpdump 存 pcap → Wireshark Expert Info → Follow Stream
启动怪    → strace -e trace=network 让程序自首
想看变量谁改的 → gdb watch
事后验尸  → core + gdb ./app core → bt
```
