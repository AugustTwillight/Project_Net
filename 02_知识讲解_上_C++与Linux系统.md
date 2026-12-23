# 02 · 知识完整讲解(上):C++ 深度 + Linux 系统编程 + 网络编程

> 定位:不是字典,是"讲解 + 面试怎么问 + 项目里哪里用"。配合 `01` 计划的周次阅读。
> 约定:【问】= 高频面试问法;【用】= 主项目(netlib)对应位置。

---

# 第一章 C++ 系统编程核心

## 1.1 程序的内存布局

一个 C/C++ 进程的虚拟地址空间从低到高:

```
+------------------+ 高地址
| 内核空间          | 用户态不可访问
+------------------+
| 栈 stack         | 局部变量、函数帧,向低地址生长(默认 8MB,ulimit -s)
|  ↓ 增长 ↓         |
| mmap 区          | 动态库映射、大 malloc(mmap)、TUN 等设备映射
+------------------+
| 堆 heap          | malloc/new,向高地址生长(brk)
+------------------+
| .bss  未初始化全局/静态 | 不占文件体积,加载时清零
| .data 已初始化全局/静态 |
| .text 代码(只读)      |
+------------------+ 低地址
```

**malloc 的两条路径**:小块(< 128KB 阈值,ptmalloc)从 brk 管理的堆上切;大块直接 `mmap` 独立映射,free 时立即归还内核。所以 `malloc(1GB)` 只建立映射,**物理内存是第一次写页面时按页分配的**(缺页中断)——这就是"虚拟内存"的意义。

**内存对齐**:成员按自身大小对齐(struct 内 offset 是 min(成员大小, 对齐单位) 的倍数),整体大小是最大成员对齐值的倍数。手算:`struct {char a; int b; short c;}` → a 占 0,b 占 4~7(c 需 2 对齐,b 前 padding 3 字节),c 占 8~9,总大小补到 12(4 的倍数)。**为什么**:CPU 按对齐访问快(未对齐跨缓存行/可能两周期)、原子性要求、某些架构直接总线错误。

**工具矩阵**:编译期 `-fsanitize=address,undefined`;运行期 valgrind(慢但能查泄漏+未初始化);gdb + core dump 事后验尸。你的 5 个鬼 demo(W2)就是把这三种工具各练一遍。

【问】①画内存布局图并说明 .bss/.data 区别;②`malloc(1GB)` 立刻占物理内存吗;③栈默认多大、爆栈什么现象(段错误,回溯常见深递归);④new 做了哪三件事(operator new → 构造 → 失败处理)。
【用】netlib 的所有对象分配策略:连接对象为什么在堆上(生命周期跨栈帧)、为什么用对象池代替频繁 new(W18 优化点)。

## 1.2 RAII 与智能指针

**RAII 是什么**:资源(R=内存/fd/锁/连接)的生命周期绑定到栈对象的生命周期——构造获取、析构释放。C++ 系统编程的核心纪律。例子:MutexLockGuard(锁)、Socket(fd)、TcpConnection(shared_ptr 管理)、unique_ptr<TcpConnection>。

**shared_ptr 的控制块**:每个 shared_ptr 其实是两个指针——对象指针 + 控制块指针。控制块里有:**强计数、弱计数、deleter、allocator**(make_shared 的优化:对象与控制块一次分配,省一次 malloc 且缓存友好;代价是 weak_ptr 存活期间对象内存不能还)。

**三个必须记住的语义**:
- 计数操作是原子的,但**对象本身不是线程安全的**(多线程同时读写同一个 shared_ptr 变量也不安全——读时计数原子,但你读和写"这个变量"有数据竞争,需要 atomic load/store 或锁);
- 循环引用:A 持 shared_ptr<B>、B 持 shared_ptr<A> → 计数永不归零 → 泄漏;解法:所有权弱的一方用 weak_ptr,使用时 lock() 提升;
- 移动构造比拷贝构造便宜(只偷指针不增计数)。

**weak_ptr 的真实用途**(netlib 里就有):Channel 持有 TcpConnection 的 weak_ptr,事件回调时 lock() 提升为 shared_ptr——若连接已析构则提升失败,避免"回调跑到一半对象没了"。

【问】①控制块里有什么;②make_shared 与 new+shared_ptr 的差异;③为什么多线程读写同一个 shared_ptr 变量要加锁;④weak_ptr 怎么打破循环引用。
【用】W10 的 Channel::tie / TcpConnection::shared_from_this;连接生命周期管理见 §3.7。

## 1.3 移动语义

**为什么需要**:旧 C++ 把"临时对象的资源"只能拷贝再销毁——白白两遍。移动 = 把源对象的内部指针"偷"过来,源置为合法空状态。

**std::move 的真相**:它**什么都不移动**,只是一个 `static_cast<T&&>`——把表达式标成右值,从而让重载决议选中移动版本。真正干活的是移动构造/移动赋值。

**必须记住**:
- 被移动后的对象处于"有效但未指定"状态(约定:可析构、可重新赋值,不要假设其内容);
- `unique_ptr` 只能移动不能拷贝(删除了拷贝构造)——它是"独占所有权"的语言表达;
- 返回值优化(RVO/NRVO)比移动更快(零构造):`return Widget();` 直接构造在调用方栈上,C++17 起对纯右值**强制**省略拷贝。所以"return std::move(local)" 是**反模式**(禁用了 RVO)。
- Rule of Five:自定义了析构/拷贝/移动中任意一个,就要考虑全部五个。

【问】①std::move 移动了什么;②RVO 与 std::move 谁快;③unique_ptr 为什么不能拷贝;④移动后原对象能用吗。
【用】任务队列(W4 线程池)用 `std::function` 的移动避免拷贝;Buffer 增长时的数据搬迁(其实用 swap 指针)。

## 1.4 C++ 对象模型(虚函数)

- **每个多态类**有一张虚函数表(vtable,编译期生成,存函数指针);**每个对象**头部一个虚指针(vptr,构造时由编译器插入的代码初始化)。
- 调用 `p->f()` → 取 vptr → 表中第 i 项 → 间接跳转。成本:一次内存间接寻址(表项)+ 分支预测友好,普通类是直接 call。**所以虚函数"慢"是三层:间接寻址、阻碍内联、icache miss**——但单次调用差异纳秒级,真正的成本在"阻止内联展开"的场景。
- **虚析构**:通过基类指针 delete 派生类对象,若析构非虚 → 只执行基类析构 → 派生类资源泄漏。规则:**作为多态基类的类,析构要么 public virtual,要么 protected non-virtual**。
- 多继承:多个 vptr、thunk 调整 this 指针(概念级即可)。
- RTTI(typeid/dynamic_cast)依赖 vtable 中的 type_info,有空间与时间成本——嵌入式禁用主要原因:代码体积、异常栈展开的不可预测性与实时性冲突。

【问】①vptr/vtable 存在哪(vptr 在对象里,vtable 在只读段,每类一份);②为什么基类析构要 virtual;③虚函数调用成本构成;④为什么嵌入式常禁异常/RTTI。

## 1.5 并发编程

**互斥锁的原理**:Linux 的 pthread_mutex 默认基于 **futex**(fast userspace mutex)——无竞争时只在用户态 CAS 一次(纯用户态,快);有竞争才陷入内核 futex_wait/futex_wake。这就是"互斥锁并不总是慢"的原因。

**条件变量的标准用法模板**(必须形成肌肉记忆):

```cpp
std::unique_lock<std::mutex> lk(m_);
cv_.wait(lk, [&]{ return ready_ || stopped_; });  // ①防虚假唤醒 ②返回时持锁
// ... 消费 ...
```
要点:wait 前必须持锁;**用谓词版 wait(内部 while 循环)**——因为存在虚假唤醒(spurious wakeup)和"被唤醒后条件又被别人消费了"两种情况,`if` 会漏判;notify 前是否持锁皆可(持锁更稳,不持锁快——能讲出这个权衡即可)。

**生产者-消费者**:一个 mutex + 两个条件变量(notEmpty/notFull)——这就是你 W3 环形缓冲、W4 线程池任务队列的骨架。

**原子与 CAS**:compare_exchange 的循环构成 lock-free 基础;**ABA 问题**:值从 A→B→A,CAS 以为没变过——解法是带版本号的指针(tagged pointer)或 hazard pointer(概念级)。原子操作保证的是"这个变量的读写不可分割",**不保证**多变量组合的逻辑一致——那需要锁或内存序设计。

**内存序(概念级即可)**:relaxed(只保证原子性不保证顺序)、acquire/release(建立 happens-before:release 写之后的读能看到之前所有写)、seq_cst(全局顺序,默认)。面试答到"存在的原因是编译器重排+CPU 乱序,acquire/release 配对使用建立同步关系"即可。

**死锁**:四条件(互斥/持有并等待/不可剥夺/循环等待);实用防御:**固定加锁顺序**(全程序定义锁的次序)或 try_lock 回退。你的双锁死锁 demo(W3)就是故意违反第一条防御。

**线程数经验公式**:CPU 密集 = 核数或核数+1;IO 密集 = 核数 × (1 + 等待/计算) —— 真实值以压测为准,公式只给起点。**netlib 的 one loop per thread 模型下线程数 = IO 线程数 = 核数,不做业务线程池**(业务慢的话自己加)。

【问】①条件变量为什么必须配互斥锁(竞争窗口:判断与睡眠必须原子);②虚假唤醒;③mutex 的 futex 原理;④ABA;⑤固定加锁顺序;⑥std::thread 忘 join 就析构会怎样(terminate)。
【用】环形缓冲/线程池(W3~W4)、netlib 的 pendingFunctors 互斥(W10)。

---

# 第二章 Linux 系统编程

## 2.1 进程

- **fork**:一次调用两次返回。子进程获得父进程几乎一切的**副本**——但物理页靠**写时复制(COW)**共享:fork 后父子只读共享,谁写谁触发缺页中断复制那一页。所以"fork 大进程很便宜"。
- **僵尸进程**:子进程已退出但父进程没 wait——内核必须保留退出状态,进程表项不释放。大量僵尸会耗尽 pid。防御:waitpid 循环(WNOHANG)+ SIGCHLD 处理器,或 `signal(SIGCHLD, SIG_IGN)` 让内核自动回收。
- **守护进程五步**:fork + 父退出 → setsid(脱离终端) → 再 fork(防止重新获得终端) → chdir("/") + umask(0) → 关闭/重定向 0/1/2 到 /dev/null。
- **进程间通信选择**:管道(父子流式)、命名管道、消息队列(结构化,现在少用)、共享内存 + 信号量(最快,大数据量)、Unix 域套接字(本地 C/S,nginx 用它)、eventfd(事件通知)。记住一个原则:**跨机器用 TCP,本机低频用域套接字,本机高频大数据用共享内存**。

## 2.2 线程

- pthread 与 std::thread 的关系:后者是前者的 RAII 封装。**std::thread 析构时若仍 joinable → 直接 std::terminate**——这是面试经典坑。
- 每线程独立:栈(默认 8MB,可 pthread_attr 设置)、errno(TLS)、信号掩码(可选 per-thread)。
- 可取消/分离:detach 后无法再 join,资源由库回收;真实服务里几乎总是 join 或线程池管理,不用 detach。

## 2.3 文件 IO 与 fd

- **fd 的本质**:进程级数组下标,指向内核 `struct file`(文件描述符表 → 文件表 → inode 三层,多层是为了共享偏移量等语义——概念级)。dup/dup2 复制的是表项(重定向的实现)。
- 读写路径:read/write 经 **page cache**(内核页缓存)——写回由内核异步刷盘;顺序读会被预读优化。O_DIRECT 绕过 cache(数据库自管缓存时用)。
- **mmap**:把文件映射进地址空间,读文件变成内存访问(缺页时才真正 IO);适合随机访问大文件;小文件/顺序读收益不明显。
- **eventfd**:内核提供的"计数器 fd"——write 加计数,read 清零并返回,可 poll——netlib 用它做跨线程唤醒(§3.4),把"事件"统一进 epoll 事件源。
- 零散但常考:write 返回值 < 请求字节数是**合法**的(磁盘满/信号中断),必须循环写;EINTR 惯例:慢系统调用被信号打断返回 -1/EINTR,库代码必须重试。

## 2.4 信号

- 信号处理函数里只能调用 **async-signal-safe** 函数(malloc/printf 都不安全——可能死锁:打断的正是持锁的 malloc)。
- 想在事件循环里处理信号:**self-pipe 技巧**或 signalfd——处理函数只 write 一个字节到管道/signalfd,由 epoll 统一处理。这就是"统一事件源"思想的第二个应用(第一个是 timerfd)。

【问】①僵尸进程怎么产生怎么清理;②fork 后子进程能看到什么;③write 返回小于请求值怎么办;④eventfd 是什么、解决什么;⑤信号处理函数为什么不能 printf。
【用】netlib 的 EventLoop::wakeup 用 eventfd;定时器用 timerfd——两个都是"统一事件源"。

---

# 第三章 网络编程(本包核心)

## 3.1 socket API 全景与关键细节

标准服务端流程:`socket() → bind() → listen() → accept() → read/write → close()`。

**listen 的 backlog 真相**——两个队列:
- **半连接队列(SYN 队列)**:收到 SYN、还没完成握手;长度受 `tcp_max_syn_backlog` 影响;
- **全连接队列(accept 队列)**:完成三次握手、等应用 accept;**backlog 参数限制的是它**(现代内核取 min(backlog, somaxconn))。
- `accept()` 只是从全连接队列取一个已完成的连接,它**不参与握手**。全连接队列满时(默认)内核**丢弃**客户端的 ACK(等它重传),客户端视角"连接成功了但很快被重置"——高并发下必须调大 somaxconn 与 backlog,ss -lnt 的 Recv-Q/Send-Q 可观察积压。

**必背套接字选项表**:

| 选项 | 层 | 作用 | 典型场景 |
|---|---|---|---|
| SO_REUSEADDR | SOL_SOCKET | 允许绑定 TIME_WAIT 中的地址 | **所有服务器必设**,否则重启失败 |
| SO_REUSEPORT | SOL_SOCKET | 多个 socket 绑同一端口,内核按四元组哈希分发 | 多进程 accept 分摊(W16) |
| SO_KEEPALIVE | SOL_SOCKET | 内核 TCP 保活(默认 2 小时才探测,太慢) | 一般不用,改应用层心跳 |
| TCP_NODELAY | IPPROTO_TCP | 关闭 Nagle 算法(小包立即发) | 低延迟请求-响应必设 |
| SO_SNDBUF/SO_RCVBUF | SOL_SOCKET | 收发缓冲大小 | 大流量调优;0 = 不设 |
| SO_LINGER | SOL_SOCKET | close 行为(立即 RST / 等待发完) | 一般默认(on=0 即背景关闭);RST 场景要能讲 |

**错误码三巨头**:EAGAIN(非阻塞 fd 暂时无数据——**不是错误,是"再等等"**,ET 模式循环读的终止条件)、EINTR(被信号打断,重试)、ECONNRESET(对端 RST)。另外 accept 返回 EMFILE(fd 耗尽)是高并发经典——muduo 的 idleFd 技巧专门对付它(`05` 走读里讲)。

【问】①backlog 管哪个队列;②TIME_WAIT 时 bind 失败的解法;③Nagle 是什么、什么时候关;④accept 返回 EMFILE 怎么优雅处理。
【用】netlib Socket 类封装全部选项;Acceptor 处理 EMFILE。

## 3.2 五种 IO 模型与概念正名

- **阻塞 IO**:read 没数据就睡;**非阻塞 IO**:没数据立刻返回 EAGAIN(需要配合"什么时候再来读"的通知机制——即 IO 多路复用);
- **IO 多路复用**:select/poll/epoll,一个线程等一批 fd;
- **信号驱动 IO**:SIGIO,少用;
- **异步 IO(AIO)**:发起读,内核**把数据拷到你的缓冲区后**才通知——与同步的本质区别:**"拷贝数据这一步"谁做**。Linux 传统 AIO 简陋,io_uring(2019+)才是现代答案。
- 正名:epoll 是**同步非阻塞**,不是异步——epoll_wait 返回后 read 还得你自己拷贝。

**为什么非阻塞 + 复用是标配**:阻塞 IO 下一个 fd 卡死整个线程;纯非阻塞轮询浪费 CPU;复用给你"就绪通知",非阻塞保证"读了不卡"。两者配合才成立——这就是 ET 模式"必须循环读到 EAGAIN"的根源(只读一次,剩余数据来了不会再通知你,因为状态没变化)。

## 3.3 epoll 深入(网络岗第一考点)

**API 三件套**:`epoll_create1(0)` 建实例;`epoll_ctl(epfd, OP, fd, &event)` 增删改关注;`epoll_wait(epfd, events, max, timeout)` 收割就绪。

**内核侧结构**:每个 epoll 实例一棵**红黑树**(所有被关注的 fd) + 一个**就绪链表**。设备就绪(网卡数据到达中断/协议栈处理)时回调把对应项挂入就绪链表;epoll_wait 只是取走链表。所以:**注册 O(log n) 一次,等待 O(1) 起步**;select 是每次把全部 fd 拷进内核线性扫一遍——fd 一多差距巨大。

**LT vs ET 事件序列实例**(必考,照此推演):
- LT:缓冲区**只要还有**数据,每次 epoll_wait 都返回该 fd → 不会丢数据,但一个慢消费者会反复唤醒;
- ET:仅在状态**跃迁**(无→有)时通知一次 → 必须一次读干净(循环 read 到 EAGAIN),否则剩余数据永远不再通知;必须配非阻塞 fd(阻塞 fd 读到"正好读完"时下一步 read 会卡死线程)。

**EPOLLOUT 的注册时机**(新手 90% 踩坑):写数据 → 内核发送缓冲满 → write 返回 EAGAIN → **此刻才**把 fd 加入 EPOLLOUT 关注 → 缓冲腾空触发可写 → 写完剩余 → **立刻注销 EPOLLOUT**。若永远关注 EPOLLOUT,水平触发下每次 wait 都返回它(发送缓冲"可写"是常态),空转烧 CPU。

**惊群三代解法**:①多进程阻塞 accept 同一 listen fd(内核已基本解决);②epoll 惊群:多进程 epoll 同一 fd → EPOLLEXCLUSIVE 标志;③**SO_REUSEPORT**:每个进程独立 listen fd 绑同一端口,内核按四元组哈希分流——**现代解**,配合绑核效果最好(W16 用)。

【问】①epoll 为什么快(红黑树+就绪链表+回调 vs 线性扫描+全量拷贝);②ET 为什么读到 EAGAIN;③EPOLLOUT 何时注册注销;④epoll 惊群三个解法;⑤epoll 是异步 IO 吗(不是——同步非阻塞)。
【用】netlib 的 EpollPoller 整个类;对照 muduo EPollPoller(`05` 轮 2)。

## 3.4 Reactor 模式与线程模型

三种形态演进:
1. **单 Reactor 单线程**(Redis 经典):accept/读写/业务一个线程;简单无锁,但业务慢则全堵、无法用多核;
2. **单 Reactor 多 worker**:主线程 accept + IO,业务丢线程池;解决了业务慢,但 IO 单点;
3. **主从 Reactor(one loop per thread,muduo/Netty 模型)**:mainLoop 只跑 acceptor,IO 线程各跑一个 EventLoop,新连接 round-robin 派发;每个连接的所有 IO 固定在它的 loop 上——**无锁的关键:同一连接的数据只在它自己的线程出现**。

netlib 采用形态 3。核心纪律:
- **一个 fd 的生命周期事件只属于一个 EventLoop**(线程亲和);
- 跨线程操作(如别的线程想给这个连接发数据)→ `runInLoop()`:若在本 loop 线程直接执行;否则加锁投递进 pendingFunctors,并 **eventfd 唤醒**该 loop(loop 可能正阻塞在 epoll_wait);
- 为什么 pendingFunctors 执行前要 **swap 出来**:①缩短临界区;②执行 functor 期间允许继续投递;③防递归死锁。

**与 Proactor 的区别**:Reactor 等"就绪"(数据到了你来读),Proactor 等"完成"(内核拷好了通知你)。io_uring 让 Linux 有了真 Proactor 材料,面试一句话带过即可。

【问】①三种线程模型与取舍;②one loop per thread 为什么无锁;③runInLoop 的时序(先判断线程→投递→wakeup);④Reactor vs Proactor。
【用】EventLoop/TcpServer/EventLoopThreadPool 整套设计(W10)。

## 3.5 Buffer 设计(应用层缓冲)

**为什么必须有应用层读缓冲**:①粘包——一次读到"半个请求+半个请求",没攒齐不能解析,攒哪儿?应用层缓冲;②非阻塞写不完——剩余数据存哪?应用层发送缓冲,等 EPOLLOUT。

**muduo Buffer 布局**(抄它,这是教科书级设计):

```
+-------------------+------------------+------------------+
| prependable bytes |  readable bytes  |  writable bytes  |
+-------------------+------------------+------------------+
0   <=       readerIndex    <=    writerIndex        <=     size
```
- prependable 区:可直接在数据前面加长度前缀(**TLV 出帧**时不必挪数据);
- 扩容:写不下时先看"前面是否有空间"能整体挪平,不够再 vector 扩容(内存翻倍策略);
- **readFd 的 readv 技巧**:栈上开 64KB extrabuf,readv 两段(缓冲可写区 + extrabuf)一次系统调用;若读到 > 缓冲可写区就扩容再搬——**多数情况下一次系统调用搞定,且不常态占用大内存**。

## 3.6 定时器

三种实现对比:

| 实现 | 插入 | 到期检测 | 特点 |
|---|---|---|---|
| 最小堆 | O(log n) | O(1)(堆顶) | 简单,**通用首选**,netlib 用 |
| 时间轮 | O(1) | 看槽精度 | 定时器海量时优;调周期决定精度 |
| 红黑树 | O(log n) | O(log n) | Linux 内核用(还有时效需求) |

**与 epoll 的整合**:timerfd——把"到时了"变成一个可读的 fd,塞进 epoll——**统一事件源**,定时器处理与 IO 处理同一线程同一循环,天然无锁。netlib 的 TimerQueue = timerfd + 最小堆(fd 里只放"最近的下一个到期",堆里放全部)。

【问】①三种定时器结构取舍;②为什么用 timerfd 不用信号定时(timer_create 的信号不能进 epoll);③堆顶只放最近到期的意义(减少无谓唤醒)。
【用】TimerQueue(W10);HTTP keep-alive 超时踢除、LB 健康检查调度(W14)都用它。

## 3.7 连接生命周期管理(最容易翻车的地方)

**问题场景**:epoll_wait 返回连接可读 → 回调开始执行 → 期间对端关闭,某处代码 close 并析构了连接对象 → 回调继续访问已析构对象 → **UAF**。

**解法(shared_ptr + tie/weak_ptr)**:TcpConnection 由 shared_ptr 管理;Channel 保存其 weak_ptr;事件分发前 `tie.lock()` 提升为局部 shared_ptr——保证**整个回调执行期间对象活着**。这是 muduo Channel::tie 的设计,也是"为什么 enable_shared_from_this"的答案。

配套纪律:
- 连接的析构(close)只能发生在**它自己的 IO 线程**里(顺序化,无锁);
- 用户回调里主动 close 是允许的,但析构动作延后到回调栈退出(用 queueInLoop 或靠局部 shared_ptr 引用计数)。

【问】①连接对象 UAF 怎么发生怎么防;②tie/weak_ptr 的机制;③为什么 close 必须在 owner loop 线程。
【用】TcpConnection::connectDestroyed / Channel::handleEvent(W10)。

---

## 本册自测总表(答不上 → 回对应节)

| 考点 | 节 | 一句话标准答案锚点 |
|---|---|---|
| malloc/内存布局 | 1.1 | brk vs mmap、COW、按页分配 |
| 控制块/循环引用 | 1.2 | 强弱计数、make_shared 合并分配 |
| move/RVO | 1.3 | move 只是 cast、RVO 零构造 |
| vptr/vtable | 1.4 | 对象里 vptr、每类一张表 |
| condvar 模板 | 1.5 | 谓词版 wait、虚假唤醒 |
| futex | 1.5 | 无竞争用户态、有竞争进内核 |
| 两个队列/backlog | 3.1 | SYN 队列 vs accept 队列 |
| epoll 数据结构 | 3.3 | 红黑树+就绪链表 |
| ET/EAGAIN | 3.3 | 状态跃迁只通知一次 |
| one loop per thread | 3.4 | 连接线程亲和→无锁 |
| readv+extrabuf | 3.5 | 一次系统调用动态扩容 |
| tie 防竞态 | 3.7 | weak_ptr 提升保活回调期 |
