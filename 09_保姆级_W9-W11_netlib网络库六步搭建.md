# 09 · 保姆级教程(阶段 C,W9~W11):TCP 深潜 + netlib 网络库六步搭建

> 前置:`08` 的 mini HTTP 服务器已能跑(W7)。本篇产出:**自研网络库 netlib + 库版 HTTP + sendfile**,tag `v0.2-netlib`。
> 结构:W9 是三个实验(操作卡);W10~11 按六步造库,**每步都有可运行验收**。
> 建库期间的任何疑问,先查 `02`§3 对应小节——本篇是"把知识编译成代码"。

---

## W9|三个 TCP 实验(操作卡)

### 实验 1|解剖一条完整的 TCP 连接(1.5 小时)

【做】
```bash
sudo tcpdump -i lo -nn -w /tmp/tcp.pcap tcp port 9001 &     # 抓包存文件
nc -l 9001 &                                                  # 服务器
echo hi | nc 127.0.0.1 9001                                   # 客户端:连、发、收、断
sudo pkill tcpdump
```
【做】把 `/tmp/tcp.pcap` 拷到 Windows 桌面(WSL 里 `cp /tmp/tcp.pcap /mnt/c/Users/你的用户名/Desktop/`),用 Wireshark 打开。
【看】点击第一个 SYN → Follow → TCP Stream:从 SYN 到 FIN 的每个包,右键"Transmission Control Protocol"逐字段看(seq/ack/窗口/选项 MSS=65495 之类)。
【作业】对照 `03`§3.2 的 11 状态图,给每个包标注"此刻客户端/服务器各处于什么状态"——写进博客《一次 TCP 连接的一生》。

### 实验 2|拥塞控制肉眼可见(1.5 小时)

【做】
```bash
sudo apt install -y iperf3
sudo tc qdisc add dev lo root netem delay 50ms loss 2%
iperf3 -s &                       # 服务器
iperf3 -c 127.0.0.1 -t 20         # 客户端跑 20 秒,记下吞吐
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr   # 切 BBR(报错就先 sudo modprobe tcp_bbr)
iperf3 -c 127.0.0.1 -t 20         # 再跑,对比
sudo tc qdisc del dev lo root
```
【看到】两种算法在 50ms+2% 丢包下的吞吐差(BBR 通常明显占优;具体数值因内核而异,**记你的实测数**)。
【作业】再抓一次包,在 Wireshark `Statistics → TCP Stream Graphs → Time-Sequence` 里看慢启动的"指数爬坡"——`03`§3.5 的数值推演第一次变成图形。

### 实验 3|给 W8 的 UDP 传输补快重传(半天)

按 `03`§3.3:收到 3 个重复 ACK 立即重传当前包(不等 200ms 超时)。改完重测 W8 验收(md5 一致 + 重传次数下降)。**记下"重传次数:超时版 X 次 → 快重传版 Y 次"**,这是 W9 博客的数据。

---

## W10|netlib 六步造库

> 目录:`net/`(类设计见 `04`§5,本篇给代码与解读)。
> 通用排错:凡是"在哪里调 assertInLoopThread 就崩" → 你在错误的线程摸了别人的 loop(回读 `02`§3.4 线程亲和)。

### Step 1|InetAddress + Socket(RAII)+ SocketsOps(半天)

`net/InetAddress.h`(要点给全):

```cpp
#pragma once
#include <arpa/inet.h>
#include <netinet/in.h>
#include <cstdint>
#include <string>

class InetAddress {
public:
    explicit InetAddress(uint16_t port, const char* ip = "0.0.0.0") {
        __builtin_memset(&addr_, 0, sizeof(addr_));
        addr_.sin_family = AF_INET;                       // ★只做 IPv4:教学库明确取舍
        addr_.sin_port = htons(port);                     // 主机序→网络序
        ::inet_pton(AF_INET, ip, &addr_.sin_addr);        // 点分十进制→二进制
    }
    explicit InetAddress(const sockaddr_in& a) : addr_(a) {}   // accept 出来时用
    const sockaddr* sockAddr() const { return reinterpret_cast<const sockaddr*>(&addr_); }
    sockaddr* sockAddrW() { return reinterpret_cast<sockaddr*>(&addr_); }
    socklen_t sockLen() const { return sizeof(addr_); }
    void setSockAddrInet(const sockaddr_in& a) { addr_ = a; }
    std::string toIpPort() const {                        // 打日志必备
        char buf[64] = {0};
        ::inet_ntop(AF_INET, &addr_.sin_addr, buf, sizeof(buf));
        size_t n = strlen(buf);
        snprintf(buf + n, sizeof(buf) - n, ":%u", ntohs(addr_.sin_port));
        return buf;
    }
private:
    sockaddr_in addr_{};
};
```

`net/Socket.h/cc`(RAII 核心,完整):

```cpp
#pragma once
#include "InetAddress.h"

class Socket {                              // ★RAII:构造拿 fd,析构必 close
public:
    explicit Socket(int fd) : fd_(fd) {}
    ~Socket() { ::close(fd_); }
    Socket(const Socket&) = delete;         // 独占,禁止拷贝(双重 close)
    Socket& operator=(const Socket&) = delete;

    int fd() const { return fd_; }

    void setReuseAddr(bool on) {            // 选项族:模板都一样
        int v = on ? 1 : 0;
        ::setsockopt(fd_, SOL_SOCKET, SO_REUSEADDR, &v, sizeof(v));
    }
    void setNoDelay(bool on) {              // 关 Nagle:低延迟必开
        int v = on ? 1 : 0;
        ::setsockopt(fd_, IPPROTO_TCP, TCP_NODELAY, &v, sizeof(v));
    }
    void bindAddress(const InetAddress& addr) { ::bind(fd_, addr.sockAddr(), addr.sockLen()); }
    void listen() { ::listen(fd_, SOMAXCONN); }        // backlog 直接顶满内核上限

    int accept(InetAddress* peer) {                    // ★accept4 一步到位拿非阻塞 fd
        socklen_t len = peer ? peer->sockLen() : 0;
        return ::accept4(fd_, peer ? peer->sockAddrW() : nullptr,
                         peer ? &len : nullptr, SOCK_NONBLOCK | SOCK_CLOEXEC);
    }
    void shutdownWrite() { ::shutdown(fd_, SHUT_WR); } // ★半关闭:发 FIN 但还能收
private:
    const int fd_;
};
```

**解读三点**:①RAII 让 fd 的归属唯一化(Socket 拥有,TcpConnection 通过 unique_ptr 拥有 Socket)——"谁拥有谁析构"纪律从 fd 层就开始;②`accept4` 的 `SOCK_NONBLOCK` 免去事后 fcntl,也消除"accept 完还没设非阻塞"的竞态窗口;③`shutdownWrite` 与 `close` 的区别:`03`§3.2 半关闭的灵魂。
【验收】写 `tests/sock_test.cc`:创建 Socket → bind 9001 → listen → 用 `nc` 连,accept 返回的 fd 打印出来即过。**每一步失败都会 perror,练"从报错定位到系统调用参数"**。

### Step 2|Channel + EpollPoller(一天,库的心脏)

`net/Channel.h/cc`:

```cpp
#pragma once
#include <sys/epoll.h>
#include <functional>

class EventLoop;

class Channel {                              // ★fd 的"事件代理":不拥有 fd!
public:
    using EventCallback = std::function<void()>;

    Channel(EventLoop* loop, int fd) : loop_(loop), fd_(fd) {}

    void setReadCallback(EventCallback cb) { readCb_ = std::move(cb); }
    void setWriteCallback(EventCallback cb) { writeCb_ = std::move(cb); }
    void setCloseCallback(EventCallback cb) { closeCb_ = std::move(cb); }
    void setErrorCallback(EventCallback cb) { errorCb_ = std::move(cb); }

    void tie(const std::shared_ptr<void>& owner) {  // ★★tie:防"回调执行中对象被析构"
        tie_ = owner;
        tied_ = true;
    }

    void handleEvent() {                            // ★★poller 回调的总入口
        if (tied_) {
            std::shared_ptr<void> guard = tie_.lock();   // 弱引用→强引用:保活整个回调期
            if (guard) handleEventWithGuard();
        } else {
            handleEventWithGuard();
        }
    }

    void enableReading() { events_ |= kReadEvent; update(); }
    void enableWriting() { events_ |= kWriteEvent; update(); }
    void disableWriting() { events_ &= ~kWriteEvent; update(); }
    void disableAll() { events_ = kNoneEvent; update(); }
    bool isNoneEvent() const { return events_ == kNoneEvent; }
    bool isWriting() const { return events_ & kWriteEvent; }

    // —— poller 维护的状态(fd 在 epoll 里的注册态)——
    int fd() const { return fd_; }
    uint32_t events() const { return events_; }
    void set_revents(uint32_t v) { revents_ = v; }
    int index() const { return index_; }
    void set_index(int i) { index_ = i; }
    void remove();

    static const int kNew = -1, kAdded = 1, kDeleted = 2;  // ★poller 三态

private:
    void update();                                   // → loop_->updateChannel(this)
    void handleEventWithGuard() {
        if ((revents_ & EPOLLHUP) && !(revents_ & EPOLLIN)) { if (closeCb_) closeCb_(); }
        if (revents_ & EPOLLERR) { if (errorCb_) errorCb_(); }
        if (revents_ & (EPOLLIN | EPOLLPRI)) { if (readCb_) readCb_(); }
        if (revents_ & EPOLLOUT) { if (writeCb_) writeCb_(); }
    }

    static const uint32_t kNoneEvent = 0, kReadEvent = EPOLLIN | EPOLLPRI,
                          kWriteEvent = EPOLLOUT;

    EventLoop* loop_;
    const int fd_;
    uint32_t events_ = 0, revents_ = 0;              // 我关注什么/epoll 报了什么
    int index_ = kNew;                               // poller 侧注册状态
    std::weak_ptr<void> tie_;
    bool tied_ = false;
    EventCallback readCb_, writeCb_, closeCb_, errorCb_;
};
```

`net/EpollPoller.h/cc` 核心给全:

```cpp
#pragma once
#include <map>
#include <vector>
#include <sys/epoll.h>
#include "Channel.h"

class EventLoop;

class EpollPoller {
public:
    explicit EpollPoller(EventLoop* loop) : ownerLoop_(loop),
        epollFd_(::epoll_create1(EPOLL_CLOEXEC)), events_(16) {}
    ~EpollPoller() { ::close(epollFd_); }

    Timestamp poll(int timeoutMs, std::vector<Channel*>* active) {   // ★唯一入口
        int n = ::epoll_wait(epollFd_, events_.data(),
                             (int)events_.size(), timeoutMs);
        if (n > 0) {
            fillActive(n, active);
            if ((size_t)n == events_.size()) events_.resize(events_.size() * 2); // 动态扩容
        } else if (n < 0 && errno != EINTR) { perror("epoll_wait"); }
        return Timestamp::now();
    }

    void updateChannel(Channel* c) {              // ★★注册/修改/删除的三态逻辑
        const int idx = c->index();
        if (idx == Channel::kNew || idx == Channel::kDeleted) {
            channels_[c->fd()] = c;               // 用户态镜像(内核红黑树的影子)
            c->set_index(Channel::kAdded);
            update(EPOLL_CTL_ADD, c);
        } else {                                  // 已注册
            if (c->isNoneEvent()) {
                update(EPOLL_CTL_DEL, c);
                c->set_index(Channel::kDeleted);
            } else {
                update(EPOLL_CTL_MOD, c);
            }
        }
    }

    void removeChannel(Channel* c) {              // 彻底删(连接销毁时)
        channels_.erase(c->fd());
        if (c->index() == Channel::kAdded) update(EPOLL_CTL_DEL, c);
        c->set_index(Channel::kNew);
    }

private:
    void update(int op, Channel* c) {
        epoll_event ev{};
        ev.events = c->events();
        ev.data.ptr = c;                          // ★挂指针:epoll_wait 回来直接找到主人
        ::epoll_ctl(epollFd_, op, c->fd(), &ev);
    }
    void fillActive(int n, std::vector<Channel*>* active) {
        for (int i = 0; i < n; ++i) {
            Channel* c = static_cast<Channel*>(events_[i].data.ptr);
            c->set_revents(events_[i].events);    // 喂给 Channel
            active->push_back(c);
        }
    }
    EventLoop* ownerLoop_;
    const int epollFd_;
    std::vector<epoll_event> events_;
    std::map<int, Channel*> channels_;            // fd → Channel
};
```

**解读**:①`ev.data.ptr = c` 是效率关键——否则你要拿 fd 反查对象;②三态(index_)存在的意义:**epoll 里"被 DEL 过的 fd 再 ADD"与"还在里面的 fd 再 ADD"是不同的系统调用**,库的职责就是替你记这个状态;③`removeChannel` 与 `updateChannel` 分开:前者连用户态镜像一起清。
【验收】暂无独立验收(它要靠 EventLoop 驱动),进入 Step 3。

### Step 3|EventLoop:loop / runInLoop / eventfd / pendingFunctors(一天,并发灵魂)

```cpp
#pragma once
#include <atomic>
#include <functional>
#include <memory>
#include <mutex>
#include <vector>
#include <unistd.h>
#include <sys/eventfd.h>
#include "Channel.h"
#include "EpollPoller.h"
#include "Timestamp.h"

class EventLoop {
public:
    using Functor = std::function<void()>;

    EventLoop()
        : threadId_(::gettid()),
          poller_(std::make_unique<EpollPoller>(this)),
          wakeupFd_(::eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC)),   // ★统一事件源
          wakeupChannel_(std::make_unique<Channel>(this, wakeupFd_)) {
        wakeupChannel_->setReadCallback([this] { handleWakeup(); });
        wakeupChannel_->enableReading();          // eventfd 也是 fd,进 epoll 统一管理
    }

    bool isInLoopThread() const { return threadId_ == ::gettid(); }
    void assertInLoopThread() { if (!isInLoopThread()) abort(); }  // 开发期最强断言

    void loop() {                                 // ★★主循环:库的发动机
        while (!quit_) {
            activeChannels_.clear();
            poller_->poll(10000, &activeChannels_);
            for (Channel* c : activeChannels_) c->handleEvent();
            doPendingFunctors();                  // ★跨线程任务在每轮事件后执行
        }
    }
    void quit() {
        quit_ = true;
        if (!isInLoopThread()) wakeup();          // ★可能在睡觉,叫醒它看 quit_
    }

    // —— 跨线程三件套(背下来,面试必考)——
    void runInLoop(Functor f) {                   // ★本线程直接跑,否则投递并唤醒
        if (isInLoopThread()) f();
        else queueInLoop(std::move(f));
    }
    void queueInLoop(Functor f) {
        { std::lock_guard<std::mutex> lk(mu_); pending_.push_back(std::move(f)); }
        if (!isInLoopThread() || callingPending_) wakeup();
        // ★callingPending_ 情况:我正在执行 functors,期间有人投递——必须再唤醒一次,
        //   否则这批新任务要等下一轮事件(可能 10 秒后)
    }
    void wakeup() { uint64_t one = 1; ::write(wakeupFd_, &one, sizeof one); }
    void handleWakeup() { uint64_t n; ::read(wakeupFd_, &n, sizeof n); }

    void doPendingFunctors() {
        std::vector<Functor> fns;
        callingPending_ = true;
        { std::lock_guard<std::mutex> lk(mu_);
          fns.swap(pending_); }                   // ★★swap:临界区缩到最短,还允许边执行边投递
        for (auto& f : fns) f();
        callingPending_ = false;
    }

    void updateChannel(Channel* c) { poller_->updateChannel(c); }
    void removeChannel(Channel* c) { poller_->removeChannel(c); }

private:
    std::atomic<bool> quit_{false};
    const pid_t threadId_;
    std::unique_ptr<EpollPoller> poller_;
    const int wakeupFd_;
    std::unique_ptr<Channel> wakeupChannel_;
    std::vector<Channel*> activeChannels_;
    std::mutex mu_;
    std::vector<Functor> pending_;                // GUARDED_BY(mu_)
    bool callingPending_ = false;
};
```

**验收(必做,证明跨线程机制活着)**`tests/loop_test.cc`:

```cpp
#include <thread>
#include <cstdio>
#include "net/EventLoop.h"
int main() {
    EventLoop loop;
    std::thread t([&] {
        for (int i = 1; i <= 3; ++i) {
            loop.runInLoop([i] { printf("task %d runs in loop thread\n", i); });
            std::this_thread::sleep_for(std::chrono::milliseconds(200));
        }
        loop.quit();
    });
    loop.loop();
    t.join();
    printf("main done\n");
}
```
【做】`cmake --build build && ./build/loop_test`
【看到】三行 `task N runs in loop thread` 按 200ms 间隔出现,最后 `main done`。
【救】卡住不输出 → queueInLoop 里忘写 `wakeup()`(loop 阻塞在 epoll_wait,永远看不到你的任务);输出顺序乱 → 正常(投递顺序即执行顺序,但与主线程打印交错是调度自由)。

### Step 4|TimerQueue(timerfd + set)+ Acceptor(idleFd)(一天)

`net/TimerQueue.cc` 核心(骨架 + 关键函数):

```cpp
// 成员:loop_ / timerfd_ / timerChannel_ /
//       std::set<std::pair<Timestamp, Timer*>> timers_;   // ★set 天然按时间排序 = 优先队列
//       std::set<std::pair<Timer*, int64_t>> active_;      // cancel 用

int64_t TimerQueue::addTimer(TimerCallback cb, Timestamp when, double interval) {
    Timer* t = new Timer(std::move(cb), when, interval);   // 原始指针,由 set 管理生命周期
    loop_->runInLoop([this, t] {                            // ★必须在 owner loop 操作
        bool earliest = timers_.empty() || when < timers_.begin()->first;
        timers_.emplace(when, t);
        active_.emplace(t, t->id());
        if (earliest) resetTimerfd(when);                   // ★只有"更早的"才需要重设 fd
    });
    return t->id();
}

void TimerQueue::handleExpire() {                           // timerfd 可读 → 到点了
    uint64_t n; ::read(timerfd_, &n, sizeof n);
    Timestamp now = Timestamp::now();
    std::vector<Entry> expired;
    // 取走所有 when <= now 的条目(set 的 lower_bound 就是干这个的)
    for (auto it = timers_.begin(); it != timers_.end() && it->first <= now;) {
        expired.push_back(*it); it = timers_.erase(it);
    }
    for (auto& [when, t] : expired) {
        active_.erase({t, t->id()});
        t->run();                                           // 执行回调
        if (t->repeat()) {                                  // 周期任务:重排下一次
            timers_.emplace(t->next(), t); active_.emplace(t, t->id());
        } else delete t;
    }
    if (!timers_.empty()) resetTimerfd(timers_.begin()->first);  // 设下一个最近的
}

void TimerQueue::resetTimerfd(Timestamp when) {             // 把"最近到期"写进内核
    auto us = when.microSecondsSinceEpoch() - Timestamp::now().microSecondsSinceEpoch();
    itimerspec its{};
    its.it_value.tv_sec  = us / 1000000;
    its.it_value.tv_nsec = (us % 1000000) * 1000;
    if (us <= 0) { its.it_value.tv_nsec = 1; }              // ★已过期:给 1ns 强制立刻触发
    ::timerfd_settime(timerfd_, 0, &its, nullptr);
}
```

`net/Acceptor.cc` 核心:

```cpp
Acceptor::Acceptor(EventLoop* loop, const InetAddress& addr)
    : loop_(loop),
      acceptSocket_(sockets::createNonblockingOrDie()),     // socket(SOCK_NONBLOCK|SOCK_CLOEXEC)
      acceptChannel_(std::make_unique<Channel>(loop, acceptSocket_.fd())),
      idleFd_(::open("/dev/null", O_RDONLY | O_CLOEXEC)) {  // ★备用 fd
    acceptSocket_.setReuseAddr(true);
    acceptSocket_.bindAddress(addr);
    acceptChannel_->setReadCallback([this] { handleRead(); });
}

void Acceptor::handleRead() {
    loop_->assertInLoopThread();
    InetAddress peer;
    int connfd = acceptSocket_.accept(&peer);
    if (connfd >= 0) {
        if (newConnCb_) newConnCb_(connfd, peer);           // → TcpServer::newConnection
        else ::close(connfd);
    } else {
        if (errno == EMFILE) {                              // ★★fd 耗尽的礼貌拒绝(muduo 原版技巧)
            ::close(idleFd_);                               // 1. 腾出一个 fd
            idleFd_ = ::accept(acceptSocket_.fd(), nullptr, nullptr);  // 2. 接下这个连接
            ::close(idleFd_);                               // 3. 立刻关:客户端收到干净 FIN 而非无响应
            idleFd_ = ::open("/dev/null", O_RDONLY | O_CLOEXEC);       // 4. 补回备用 fd
        }
    }
}
```

**解读**:①EMFILE 不处理会怎样——accept 永远失败但 listen fd 持续就绪 → **忙轮询死循环**,且客户端感觉"连上了但没人理"(全连接队列堆积后被内核丢弃);idleFd 四步让你**在无 fd 可用时也能给客户端一个回应**。这是面试"高并发细节"的加分王。
【验收】在 loop_test 里加:`loop.runAfter(0.5, []{ printf("0.5s timer!\n"); });` + `loop.runEvery(0.2, []{ printf("tick\n"); });` 【看到】tick 每 200ms 一行,0.5 秒处插入 timer。

### Step 5|TcpConnection + TcpServer(两天,最难也最值得)

**先看用户接口长什么样(目标感)**:

```cpp
EventLoop loop;
TcpServer server(&loop, InetAddress(9000), "echo");
server.setThreadNum(2);
server.setMessageCallback([](const TcpConnectionPtr& conn, Buffer* buf, Timestamp) {
    conn->send(buf->retrieveAllAsString());        // echo 一行流
});
server.start();
loop.loop();
```

`TcpConnection` **必须由 shared_ptr 管理**(生命周期协议的前提):

```cpp
class TcpConnection : public std::enable_shared_from_this<TcpConnection>,
                      noncopyable {
public:
    TcpConnection(EventLoop* loop, int sockfd, InetAddress local, InetAddress peer);
    void send(std::string data);                   // ★线程安全:任意线程可调
    void shutdown();                               // ★线程安全半关闭
    EventLoop* getLoop() const { return loop_; }
    // ...回调 setter、name()、state() 略
private:
    friend class TcpServer;
    enum State { kConnecting, kConnected, kDisconnecting, kDisconnected };

    void connectEstablished();                     // ①上线:owner loop
    void connectDestroyed();                       // ④下线:owner loop
    void handleRead(Timestamp);                    // ②读事件
    void handleWrite();
    void handleClose();
    void sendInLoop(const std::string& data);
    void shutdownInLoop();

    EventLoop* loop_;
    std::unique_ptr<Socket> socket_;               // 拥有 fd(RAII)
    std::unique_ptr<Channel> channel_;             // 事件代理(不拥有 fd)
    Buffer inputBuffer_, outputBuffer_;
    std::atomic<int> state_{kConnecting};
    ConnectionCallback connectionCallback_;        // 用户回调四件套
    MessageCallback messageCallback_;
    WriteCompleteCallback writeCompleteCallback_;
    CloseCallback closeCallback_;                  // ★内部回调:留给 TcpServer 摘 map
};
```

五个关键函数给全(其余 boilerplate 你补):

```cpp
void TcpConnection::connectEstablished() {         // ★上线:新连接的出生证明
    loop_->assertInLoopThread();
    state_ = kConnected;
    channel_->tie(shared_from_this());             // ★★tie:锁住生命周期(02§3.7)
    channel_->enableReading();
    if (connectionCallback_) connectionCallback_(shared_from_this());
}

void TcpConnection::handleRead(Timestamp t) {
    loop_->assertInLoopThread();
    int savedErrno = 0;
    ssize_t n = inputBuffer_.readFd(channel_->fd(), &savedErrno);   // 一次读 64KB+
    if (n > 0) { if (messageCallback_) messageCallback_(shared_from_this(), &inputBuffer_, t); }
    else if (n == 0) handleClose();                // ★对端 FIN 的唯一信号
    else { errno = savedErrno; handleError(); }
}

void TcpConnection::send(std::string data) {       // ★任意线程可调:转投 owner loop
    if (state_ != kConnected) return;
    if (loop_->isInLoopThread()) sendInLoop(data);
    else loop_->queueInLoop(
        [self = shared_from_this(), d = std::move(data)] { self->sendInLoop(d); });
}

void TcpConnection::sendInLoop(const std::string& data) {
    loop_->assertInLoopThread();
    ssize_t nwrote = 0;
    if (outputBuffer_.readableBytes() == 0) {      // 没挂账:先乐观直写
        nwrote = ::write(channel_->fd(), data.data(), data.size());
        if (nwrote < 0) nwrote = 0;
    }
    if ((size_t)nwrote < data.size()) {            // 写不完:挂账 + 注册 OUT
        outputBuffer_.append(data.data() + nwrote, data.size() - nwrote);
        channel_->enableWriting();
    }
}

void TcpConnection::handleWrite() {
    loop_->assertInLoopThread();
    ssize_t n = ::write(channel_->fd(), outputBuffer_.peek(),
                        outputBuffer_.readableBytes());
    if (n > 0) outputBuffer_.retrieve(n);
    if (outputBuffer_.readableBytes() == 0) {
        channel_->disableWriting();                // ★写完立刻注销 OUT(防 LT 风暴)
        if (state_ == kDisconnecting) shutdownInLoop();   // 衔接半关闭:数据发完才 FIN
    }
}

void TcpConnection::handleClose() {
    loop_->assertInLoopThread();
    state_ = kDisconnected;
    channel_->disableAll();
    if (closeCallback_) closeCallback_(shared_from_this());  // ★通知 TcpServer,不是用户
}

void TcpConnection::connectDestroyed() {           // ★最后一站:从 poller 摘除
    loop_->assertInLoopThread();
    if (state_ == kConnected) { state_ = kDisconnected; channel_->disableAll(); }
    channel_->remove();
}
```

`TcpServer` 两个关键函数:

```cpp
void TcpServer::newConnection(int sockfd, const InetAddress& peer) {
    ioPool_->start();
    EventLoop* ioLoop = ioPool_->getNextLoop();    // ★轮询派发 subLoop(one loop per thread)
    auto conn = std::make_shared<TcpConnection>(ioLoop, sockfd, localAddr_, peer);
    conn->setConnectionCallback(connectionCallback_);
    conn->setMessageCallback(messageCallback_);
    conn->setCloseCallback([this](const TcpConnectionPtr& c) { removeConnection(c); });
    {
        std::lock_guard<std::mutex> lk(mu_);
        connections_[conn->name()] = conn;         // ★map 是连接的"户口本"(shared_ptr 保活)
    }
    ioLoop->runInLoop([conn] { conn->connectEstablished(); });   // 出生在 owner loop
}

void TcpServer::removeConnectionInLoop(const TcpConnectionPtr& conn) {
    mainLoop_->assertInLoopThread();
    connections_.erase(conn->name());              // ★销户口:map 引用归零的前奏
    conn->getLoop()->queueInLoop([conn] { conn->connectDestroyed(); });  // 死亡也在 owner loop
    // ★注意 conn 按值捕获:即使 map 已 erase,这次 queueInLoop 持有的 shared_ptr
    //   保证它活到 connectDestroyed() 执行完——优雅退出的最后一环
}
```

**解读(生命周期协议四句话,面试白板要会背)**:①连接出生(established)与死亡(destroyed)都只发生在它的 owner loop;②map 与"最后一次 queueInLoop 按值捕获"共同决定对象何时真正析构;③任何线程想操作连接,一律经 runInLoop 转投;④tie 保证事件回调执行期间对象不灭。

【验收]`apps/echo_netlib.cc`(就用开头那个 20 行接口)→ `cmake --build build && ./build/echo_netlib 9000` → nc 测试回显;**wrk 换成 TCP 层压测**(或直接用 W7 的 httpd 移植,见 W11)。

---

## W11|Buffer + 库版 HTTP + sendfile + 压测对比

### Buffer(全文给,这是抄 muduo 的教科书设计)

```cpp
#pragma once
#include <cstddef>
#include <cstring>
#include <string>
#include <vector>
#include <sys/uio.h>

class Buffer {
public:
    static const size_t kCheapPrepend = 8, kInitialSize = 1024;

    explicit Buffer(size_t init = kInitialSize)
        : buf_(kCheapPrepend + init),
          readerIdx_(kCheapPrepend), writerIdx_(kCheapPrepend) {}

    size_t readableBytes() const { return writerIdx_ - readerIdx_; }
    size_t writableBytes() const { return buf_.size() - writerIdx_; }
    const char* peek() const { return begin() + readerIdx_; }        // 看但不消费
    void retrieve(size_t n) { if (n < readableBytes()) readerIdx_ += n; else retrieveAll(); }
    void retrieveAll() { readerIdx_ = writerIdx_ = kCheapPrepend; }
    std::string retrieveAsString(size_t n) { std::string s(peek(), n); retrieve(n); return s; }
    std::string retrieveAllAsString() { return retrieveAsString(readableBytes()); }
    void append(const char* d, size_t n) {
        ensureWritable(n);
        std::memcpy(begin() + writerIdx_, d, n);
        writerIdx_ += n;
    }
    void ensureWritable(size_t n) { if (writableBytes() < n) makeSpace(n); }

    ssize_t readFd(int fd, int* savedErrno) {      // ★★一次系统调用最多读 64K+
        char extrabuf[65536];                      // 栈上备用缓冲
        iovec vec[2] = {
            { begin() + writerIdx_, writableBytes() },
            { extrabuf, sizeof(extrabuf) },
        };
        int iovcnt = writableBytes() < sizeof(extrabuf) ? 2 : 1;
        ssize_t n = ::readv(fd, vec, iovcnt);      // ★readv:一次读进两块不连续内存
        if (n < 0) *savedErrno = errno;
        else if ((size_t)n <= vec[0].iov_len) writerIdx_ += n;          // 只装满第一块
        else {                                                          // ★溢出了:扩容搬回
            writerIdx_ = buf_.size();
            append(extrabuf, n - vec[0].iov_len);
        }
        return n;
    }

private:
    char* begin() { return buf_.data(); }
    void makeSpace(size_t n) {
        // 前面(含 prepend 区)够腾吗?
        if (writableBytes() + readerIdx_ - kCheapPrepend < n) {
            buf_.resize(writerIdx_ + n);           // 不够:整体扩容
        } else {                                   // ★够:把数据挪到最前,不扩容
            size_t rd = readableBytes();
            std::memmove(begin() + kCheapPrepend, begin() + readerIdx_, rd);
            readerIdx_ = kCheapPrepend;
            writerIdx_ = readerIdx_ + rd;
        }
    }
    std::vector<char> buf_;
    size_t readerIdx_, writerIdx_;
};
```

**解读四点**:①**为什么不直接用 std::string**:prepend 区要能"无挪移地加长度前缀"(`03`/`04` 的 TLV 出帧),三区布局是刻意设计;②`readv+extrabuf`:一次系统调用同时利用"堆上的缓冲"与"栈上 64K",**多数消息一次 read 就收完**,少数大的才触发扩容——两全;③makeSpace 先试挪移再扩容:**扩容是最后的手段**(内存翻倍策略);④`retrieve` 只是移动下标,**数据不删**(覆盖式循环使用)。

### HTTP 上库 + sendfile(半天)

- 把 W7 的 `HttpContext/try_parse/build_response` **原样搬来**(它们只依赖 Buffer 风格的字符串接口,这就是分层的红利);
- `HttpServer` = `TcpServer` + `HttpContext` 挂在 `TcpConnection` 的 context 上(`conn->setContext(ctx)`,`getContext<T>()` 取回);
- 大文件路径:

```cpp
// sendfile 集成要点(不阻塞 eventloop 的写法):
// 1) 打开文件 fd,fstat 拿 size
// 2) 循环 sendfile(connfd, filefd, &off, want):
//      返回 < want 且 errno==EAGAIN → 把 (filefd, off, 剩余) 挂到连接的"待续传"状态,
//      注册 EPOLLOUT;可写时继续 sendfile —— 复用 outputBuffer 的思路,数据却不经用户态
```

【验收】
```bash
dd if=/dev/zero of=www/big.bin bs=1M count=100        # 100MB 大文件
wrk -t2 -c50 --latency http://127.0.0.1:8080/big.bin
```
【看到】完成率 100%;`./build/httpd` CPU 明显低于 W7 版(用 `top` 观察)——**sendfile 省掉的用户态拷贝,肉眼可见**。记录三组数:W7 版 QPS / W11 版 QPS / W11 版 CPU。tag `v0.2-netlib`,博客《我的 netlib:从 mini HTTP 到库的进化》。

---

## 联调工具:gdb 断点地图(贴在显示器边)

```bash
gdb ./build/echo_netlib
(gdb) b EventLoop::loop                # 主循环结构
(gdb) b EpollPoller::poll              # epoll_wait 封装
(gdb) b Channel::handleEvent           # 事件分发入口
(gdb) b TcpConnection::handleRead      # 读路径
(gdb) b TcpConnection::handleClose     # 关闭路径
(gdb) b EventLoop::queueInLoop         # 跨线程投递
(gdb) b TcpServer::newConnection       # 新连接出生
(gdb) run 9000
# nc 连一下,看断点命中顺序 = "新连接→读→(写)→关" 全链路
(gdb) bt                               # 任何断点处:调用栈就是时序图
```

## 本阶段常见错误对照表

| 症状 | 根因 | 解法 |
|---|---|---|
| assertInLoopThread 崩 | 在别的线程直接调了连接/Channel 方法 | 一切经 runInLoop |
| 投递的任务"延迟很久"才执行 | queueInLoop 没 wakeup,或漏了 callingPending_ 分支 | 对照 Step 3 源码两处唤醒 |
| 回调执行时段错误 | 忘了 tie / enable_shared_from_this | Channel::tie + shared_from_this |
| 关连接后偶发崩溃 | close 后 fd 被复用,旧 Channel 还在 poller 里 | 严格执行 connectDestroyed→channel_->remove() |
| 定时不准 | resetTimerfd 没处理"已过期"分支 | its.it_value.tv_nsec = 1 强制触发 |
| 长连接第二请求丢 | 处理完没消费 inbuf / 没 erase 到 head_end+4 | 回看 W7 解析循环 |

## 本阶段项目网址(muduo 对照表)

| 你的类 | muduo 对应文件(走读问题清单见 `05`§1) | 链接 |
|---|---|---|
| Socket/InetAddress | muduo/net/Socket.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/Socket.cc |
| Channel | muduo/net/Channel.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/Channel.cc |
| EpollPoller | muduo/net/EPollPoller.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/EPollPoller.cc |
| EventLoop | muduo/net/EventLoop.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/EventLoop.cc |
| TimerQueue | muduo/net/TimerQueue.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/TimerQueue.cc |
| Acceptor | muduo/net/Acceptor.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/Acceptor.cc |
| TcpConnection | muduo/net/TcpConnection.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/TcpConnection.cc |
| TcpServer | muduo/net/TcpServer.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/TcpServer.cc |
| Buffer | muduo/net/Buffer.{h,cc} | https://github.com/chenshuo/muduo/blob/master/muduo/net/Buffer.cc |
| man eventfd/timerfd | | https://man7.org/linux/man-pages/man2/eventfd.2.html |
| 陈硕书 | 《Linux 多线程服务端编程》 | 图书馆/电商,配源码食用 |
