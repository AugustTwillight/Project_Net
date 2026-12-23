# 08 · 保姆级教程(阶段 B,W5~W8):echo → epoll → mini HTTP → UDP 可靠传输

> 前置:三件套完成(`07`)。本篇是**网络编程的第一次亲密接触**,四周四个可运行产物。
> 核心心法:每一周都是"**先跑通最土的版本,再升级一次**"——土版本帮你理解系统调用,升级版本帮你理解模型。

---

## W5|第一台服务器:阻塞 echo(每连接一线程)

### 1. 代码(全文给,逐行注释就是解读)

`apps/echo_thread.cc`:

```cpp
#include <arpa/inet.h>
#include <cerrno>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <netinet/in.h>
#include <pthread.h>
#include <sys/socket.h>
#include <unistd.h>

static void write_all(int fd, const char* buf, ssize_t n) {   // ★写也要循环:write 可能只写一部分
    ssize_t off = 0;
    while (off < n) {
        ssize_t w = write(fd, buf + off, n - off);
        if (w < 0) {
            if (errno == EINTR) continue;                     // 被信号打断:重试
            return;                                           // 真错误:放弃
        }
        off += w;
    }
}

static void* handle_client(void* arg) {                       // ★每个连接一个线程
    int fd = (int)(long)arg;
    char buf[4096];
    for (;;) {
        ssize_t n = read(fd, buf, sizeof(buf));
        if (n < 0) { if (errno == EINTR) continue; break; }   // EINTR 重试,其它错误退出
        if (n == 0) break;                                    // ★read 返回 0 = 对端关闭,唯一退出正道
        write_all(fd, buf, n);                                // echo:原样写回
    }
    close(fd);
    return nullptr;
}

int main(int argc, char** argv) {
    int port = argc > 1 ? atoi(argv[1]) : 9000;

    int lfd = socket(AF_INET, SOCK_STREAM, 0);                // ①创建监听 socket
    int on = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof(on));// ②重启服务器不卡 TIME_WAIT,必设!

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);                 // 0.0.0.0:所有网卡
    addr.sin_port = htons(port);                              // ★htons:主机序→网络序,忘写就"连不上"
    if (bind(lfd, (sockaddr*)&addr, sizeof(addr)) < 0) { perror("bind"); return 1; }
    if (listen(lfd, 511) < 0) { perror("listen"); return 1; } // ③backlog=全连接队列上限
    printf("echo listening on %d\n", port);

    for (;;) {
        int cfd = accept(lfd, nullptr, nullptr);              // ④阻塞等新连接(只从全连接队列取!)
        if (cfd < 0) { if (errno == EINTR) continue; break; }
        pthread_t t;
        pthread_create(&t, nullptr, handle_client, (void*)(long)cfd);
        pthread_detach(t);                                    // ⑤分离:线程自己回收,main 不用 join
    }
    return 0;
}
```

CMake 追加:`add_executable(echo_thread apps/echo_thread.cc)` + `target_link_libraries(echo_thread pthread)`。

### 2. 验收

【做】
```bash
cmake --build build
./build/echo_thread 9000 &
nc localhost 9000        # 敲 hello 回车,应看到 hello;Ctrl+C 退出 nc
```
【看到】你敲什么它回什么;服务器端没崩(再连一次还能用)。

【做】**开第二个终端抓包**(以后每周都用):
```bash
sudo tcpdump -i lo -nn tcp port 9000
```
再 nc 一次,【看到】`Flags [S]`→`[S.]`→`[.]`(三次握手)… 退出 nc 后 `[F.]`×2 + `[.]`(四次挥手)。
**对着 `02`§3.1 的两个队列图,把每个包对应到"半连接/全连接队列"的哪一步——这就是 W5 的作业。**

【救】
- `bind: Address already in use` → 上个进程没退干净,或忘了 SO_REUSEADDR;`kill %1` 清后台;
- 连得上但无回显 → 检查 read 循环里是不是把 n==0 也当数据写了;
- 中文乱码无关紧要——你在 nc 里敲的是字节。

### 3. 升级:TLV 拆包(粘包问题的第一现场)

**现象复现**:把客户端改成连续快速 `send("a"); send("b")`,服务器一次 read 可能收到 `"ab"`——TCP 是字节流,没有"包"。
**解法(长度前缀)**:`[4 字节长度][payload]`,收够 4 字节才知道要不要继续等。把 handle_client 的核心改成:

```cpp
std::string pending;                                  // 每连接的应用层缓冲
for (;;) {
    ssize_t n = read(fd, buf, sizeof(buf));
    if (n <= 0) { if (n < 0 && errno == EINTR) continue; break; }
    pending.append(buf, n);
    for (;;) {                                        // ★拆包循环:一次可能拆出多个包
        if (pending.size() < 4) break;                // 连长度都读不满
        uint32_t len;
        memcpy(&len, pending.data(), 4);
        len = ntohl(len);
        if (pending.size() < 4 + len) break;          // 半包,回去继续 read
        std::string msg = pending.substr(4, len);
        pending.erase(0, 4 + len);
        // echo 回去时也要加前缀(拼 4B len + msg 再 write_all)
    }
}
```
【验收】写个小客户端(`apps/tlv_client.cc`:循环发 100 个随机长度包)连服务器,服务器逐包处理计数打印——**如果按行打印恰好 100 次,你就真的理解粘包了**。

---

## W6|epoll 版 echo:从"一个线程一个连接"到"一个线程一群连接"

### 1. 为什么要换模型

W5 的模型:1 万连接 = 1 万线程 = 每线程 8MB 栈 = **先被内存压死**。epoll:1 个线程管 1 万个 fd,谁就绪处理谁。

### 2. 代码(LT 完整版给全)

`apps/echo_epoll_lt.cc`:

```cpp
#include <cstdio>
#include <cstring>
#include <fcntl.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <arpa/inet.h>
#include <netinet/in.h>
#include <unistd.h>
#include <cerrno>
#include <cstdlib>
#include <vector>

static int set_nonblock(int fd) {                     // ★工具:设非阻塞
    int fl = fcntl(fd, F_GETFL);
    return fcntl(fd, F_SETFL, fl | O_NONBLOCK);
}

int main(int argc, char** argv) {
    int port = argc > 1 ? atoi(argv[1]) : 9000;
    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    int on = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof(on));
    sockaddr_in addr{};
    addr.sin_family = AF_INET; addr.sin_addr.s_addr = htonl(INADDR_ANY);
    addr.sin_port = htons(port);
    bind(lfd, (sockaddr*)&addr, sizeof(addr));
    listen(lfd, 511);
    set_nonblock(lfd);                                // ①监听 fd 也非阻塞(为 ET 和高并发做准备)

    int ep = epoll_create1(0);                        // ②创建 epoll 实例
    epoll_event ev{};
    ev.events = EPOLLIN; ev.data.fd = lfd;
    epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &ev);           // ③注册监听 fd

    std::vector<epoll_event> evs(1024);
    printf("epoll echo on %d\n", port);
    for (;;) {
        int n = epoll_wait(ep, evs.data(), (int)evs.size(), -1);   // ④收割就绪事件(-1 无限等)
        if (n < 0) { if (errno == EINTR) continue; break; }
        for (int i = 0; i < n; ++i) {
            int fd = evs[i].data.fd;
            if (fd == lfd) {                          // ⑤监听 fd 就绪 = 有新连接
                for (;;) {                            // ★循环 accept 直到 EAGAIN(为 ET 打底)
                    int cfd = accept4(lfd, nullptr, nullptr, SOCK_NONBLOCK | SOCK_CLOEXEC);
                    if (cfd < 0) break;               // EAGAIN:暂时没有更多连接了
                    epoll_event cev{};
                    cev.events = EPOLLIN; cev.data.fd = cfd;
                    epoll_ctl(ep, EPOLL_CTL_ADD, cfd, &cev);
                }
            } else if (evs[i].events & (EPOLLHUP | EPOLLERR)) {     // ⑥异常优先处理
                epoll_ctl(ep, EPOLL_CTL_DEL, fd, nullptr);
                close(fd);
            } else if (evs[i].events & EPOLLIN) {     // ⑦连接 fd 可读
                char buf[4096];
                for (;;) {
                    ssize_t r = read(fd, buf, sizeof(buf));
                    if (r > 0) {                      // 直接写回(教学简化;大流量会写失败,见⑧)
                        ssize_t off = 0;
                        while (off < r) {
                            ssize_t w = write(fd, buf + off, r - off);
                            if (w < 0) { if (errno==EINTR) continue; goto dead; }
                            off += w;
                        }
                    } else if (r == 0) { goto dead; }             // 对端关闭
                    else if (errno == EAGAIN) break;              // ★读干净了,LT/ET 都要这个退出条件
                    else { goto dead; }
                    continue;
                dead:
                    epoll_ctl(ep, EPOLL_CTL_DEL, fd, nullptr);
                    close(fd);
                    break;
                }
            }
        }
    }
}
```

### 3. 逐段解读(对着 `02`§3.3 边读边画)

- **④ epoll_wait 只返回"就绪"的**——这就是它和 select"全量扫描"的本质区别;
- **⑤ accept 循环**:一个就绪事件背后可能排着 N 个连接(LT 下也可以只 accept 一个,但循环到 EAGAIN 是对 ET 的预习);
- **⑥ EPOLLHUP/EPOLLERR 必须优先处理**,否则可能反复触发;注意 EPOLLHUP 时 read/write 都没意义;
- **⑦ 里 `else if (errno == EAGAIN) break`**:非阻塞 fd 读干净的标准信号——**ET 模式的生命线**;
- **⑧ 已知缺陷(故意留的)**:写回失败(EAGAIN)时我们直接断连。正确做法是把剩余数据挂到该连接的发送缓冲,并注册 EPOLLOUT——**这就是 W7 HTTP 服务器要解决的事**。

### 4. 验收 + ET 改造 + 万连接测试

【做】
```bash
cmake --build build && ./build/echo_epoll_lt 9000 &
for i in $(seq 1 200); do nc localhost 9000 &>/dev/null & done   # 200 个空闲连接
ss -tn state established '( dport = :9000 )' | wc -l
```
【看到】计数 ≈ 200(每个 nc 一个连接)。

**ET 改造(自己动手,15 分钟)**:`ev.events = EPOLLIN | EPOLLET;`(注册处都改),重编译重测 nc 正常回显即过。**想通一个问题写进笔记**:为什么 ET 下如果每次只 read 一次(不循环到 EAGAIN),某些请求会"卡死"?(答案:`02`§3.3 的事件序列推演)

**对比实验(写进博客)**:select/poll/epoll 各开 1 万空闲连接,`top` 看内存与 CPU——select 版若你想写,参考 `08` 文末链接(游双书第 9 章);不想写就引用数据但要标注来源。

---

## W7|mini HTTP 服务器(单线程 Reactor):第一次"设计"而不仅是"编码"

### 1. 目标与架构

浏览器/`curl` 访问 `http://localhost:8080/index.html` 返回文件;支持 keep-alive、404、**部分写**(W6 留下的债)。

```
            ┌────────── 单线程事件循环 ──────────┐
 lfd ──IN──►│ accept → 新建 Conn 放进 map<fd,Conn> │
 cfd ──IN──►│ read 进 conn->inbuf                 │
            │ try_parse:完整? → 生成响应          │
            │   写不完 → 存 conn->outbuf + 注册 OUT│
 cfd ─OUT──►│ 继续写 outbuf → 写完注销 OUT         │
            └─────────────────────────────────────┘
```

### 2. 代码框架(核心 Conn 结构与关键函数给全,组装是你的活)

```cpp
struct Conn {                                   // ★每连接一份状态——epoll 服务器的心脏
    int fd;
    std::string inbuf;                          // 半包堆积处
    std::string outbuf;                         // 没写完的响应
    bool want_write = false;                    // 是否已注册 EPOLLOUT
    bool keep_alive = true;
};

// ★解析:返回 1=完整请求, 0=不完整, -1=错误
// 只支持 GET;请求头以 \r\n\r\n 结束(本阶段忽略 body)
int try_parse(const std::string& in, std::string* method, std::string* path,
              bool* keep_alive) {
    size_t head_end = in.find("\r\n\r\n");
    if (head_end == std::string::npos) return 0;
    size_t line_end = in.find("\r\n");
    char m[16] = {0}, p[256] = {0}, v[16] = {0};
    if (sscanf(in.c_str(), "%15s %255s %15s", m, p, v) != 3) return -1;
    *method = m; *path = p;
    *keep_alive = in.find("Connection: close") == std::string::npos;  // 1.1 默认 keep-alive
    return 1;
}

// ★响应生成:path 以 "/" 开头映射到 ./www/ 下;防目录穿越:拒绝 ".."
std::string build_response(const std::string& path, bool* ok) {
    std::string file = "./www" + (path == "/" ? "/index.html" : path);
    if (file.find("..") != std::string::npos) { *ok = false; return http_403(); }
    std::ifstream f(file, std::ios::binary);
    if (!f) { *ok = false; return http_404(); }
    std::string body((std::istreambuf_iterator<char>(f)), {});
    *ok = true;
    return "HTTP/1.1 200 OK\r\nContent-Length: " + std::to_string(body.size()) +
           "\r\nConnection: keep-alive\r\n\r\n" + body;
}

// ★读事件处理(epoll IN 分支调用):
void on_readable(Conn& c, int ep) {
    char buf[16384];
    for (;;) {
        ssize_t r = read(c.fd, buf, sizeof(buf));
        if (r > 0) c.inbuf.append(buf, r);
        else if (r == 0) { close_conn(c, ep); return; }     // 对端关
        else if (errno == EAGAIN) break;                    // 读干净
        else { close_conn(c, ep); return; }
    }
    for (;;) {                                              // 一个 inbuf 可能粘多个请求
        std::string method, path; bool ka = true;
        int st = try_parse(c.inbuf, &method, &path, &ka);
        if (st == 0) break;                                 // 半包,等下一波
        if (st < 0) { close_conn(c, ep); return; }
        c.keep_alive = ka;
        c.inbuf.erase(0, c.inbuf.find("\r\n\r\n") + 4);     // 消费掉这个请求
        bool ok; std::string resp = build_response(path, &ok);
        queue_write(c, resp, ep);                           // ★不直接 write,统一走发送队列
    }
}

// ★发送统一入口(解决 W6 的债):
void queue_write(Conn& c, const std::string& data, int ep) {
    if (!c.want_write) {                                    // 先直接尝试写
        ssize_t w = write(c.fd, data.data(), data.size());
        if (w < 0) w = 0;
        if ((size_t)w == data.size()) { if (!c.keep_alive) close_conn(c, ep); return; }
        c.outbuf = data.substr(w);                          // 没写完的挂账
        epoll_event ev{}; ev.events = EPOLLIN | EPOLLOUT; ev.data.fd = c.fd;
        epoll_ctl(ep, EPOLL_CTL_MOD, c.fd, &ev);            // ★注册 OUT
        c.want_write = true;
    } else {
        c.outbuf += data;                                   // 已在写状态,直接追加
    }
}

// OUT 事件处理:
void on_writable(Conn& c, int ep) {
    ssize_t w = write(c.fd, c.outbuf.data(), c.outbuf.size());
    if (w > 0) c.outbuf.erase(0, w);
    if (c.outbuf.empty()) {                                 // ★写完立刻注销 OUT(防 LT 风暴)
        epoll_event ev{}; ev.events = EPOLLIN; ev.data.fd = c.fd;
        epoll_ctl(ep, EPOLL_CTL_MOD, c.fd, &ev);
        c.want_write = false;
        if (!c.keep_alive) close_conn(c, ep);
    }
}
```

### 3. 解读要点(面试全是考点)

- **Conn 是"每连接状态"**——epoll 只告诉你"哪个 fd 就绪",状态得你自己记:这就是为什么所有网络库都有连接类;
- **queue_write 的三态**:一次写完(幸运)/写一半挂账+注册 OUT/已在挂账态直接追加——**把 W6 的"直接断连"升级成正确行为**;
- **写完立刻注销 EPOLLOUT**:`02`§3.3 讲过,OUT 是"常态就绪",不注销每次 epoll_wait 都白带它;
- **`inbuf.erase(0, head_end+4)`**:消费已处理请求,剩下的留给下一个请求(keep-alive 的粘包);
- **目录穿越检查**:`..` 直接 403——安全意识从 toy 项目就要有。

### 4. 验收

【做】`mkdir -p www && echo "<h1>hi netkit</h1>" > www/index.html`,起服务器后:
```bash
curl -v http://127.0.0.1:8080/index.html     # 应 200 + 内容
curl -v http://127.0.0.1:8080/nope           # 应 404
curl -v http://127.0.0.1:8080/../etc/passwd  # 应 403(或被规范化后 404)
```
压测:`sudo apt install -y wrk`(装不上见文末链接从源码编)→
```bash
wrk -t2 -c100 -d10s http://127.0.0.1:8080/index.html
```
【看到】`Requests/sec: xxxx` + `Non-2xx: 0`。**记下这个数,W10 netlib 版要跟它比**。

---

## W8|UDP 可靠传输(亲手体会"TCP 帮你挡了多少子弹")

### 1. 协议设计(发包格式)

```cpp
#pragma pack(push, 1)                     // ★取消结构体 padding,网上传输必须定长布局
struct Pkt {
    uint32_t seq;                         // 包序号(0,1,2,...)
    uint32_t ack;                         // 确认号(ACK 包用)
    uint8_t  flags;                       // SYN=0x1 DATA=0x2 ACK=0x4 FIN=0x8
    uint16_t len;                         // payload 实际长度
    char     payload[1400];               // < 1472,防 IP 分片
};
#pragma pack(pop)
```

### 2. 实现骨架(核心循环给你,超时重传由你补)

**发送端**(`apps/ru_sender.cc` 主循环):

```cpp
Pkt p{};
p.seq = next_seq; p.flags = DATA; p.len = chunk;
memcpy(p.payload, data, chunk);
sendto(sock, &p, 4 + 4 + 1 + 2 + p.len, 0, ...);      // 头 11 字节 + payload

// ★等待 ACK:poll 带超时,超时重发
struct pollfd pf{sock, POLLIN};
int r = poll(&pf, 1, 200);                             // 200ms 超时
if (r == 0) { /* 超时:重传当前包 */ }
else if (r > 0) {
    Pkt a{}; recvfrom(sock, &a, sizeof(a), 0, nullptr, nullptr);
    if (a.flags & ACK && a.ack == next_seq) { ++next_seq; 读下一块; }
}
```

**接收端**(`apps/ru_recv.cc`):只按序收——`p.seq == expect` 就写文件并 ACK,否则丢弃并**重发上一个 ACK**(重复 ACK 的雏形,TCP 快重传的灵感来源)。

**接收端骨架(自己写,验收在下面)**:
```
for (;;) {
  recvfrom → 若 seq == expect_seq:写文件,expect_seq++,发 ACK(expect_seq)
           → 否则:发重复 ACK(expect_seq)   // 丢弃乱序包(Go-Back-N 简化版)
}
```

### 3. 验收(含恶劣网络)

【做】
```bash
head -c 1000000 /dev/urandom > /tmp/src.bin
sudo tc qdisc add dev lo root netem delay 100ms loss 5%    # ★给回环网加 100ms 延迟+5% 丢包
./build/ru_sender 127.0.0.1 9001 < /tmp/src.bin &
./build/ru_recv 9001 > /tmp/dst.bin
md5sum /tmp/src.bin /tmp/dst.bin                            # 两个 md5 必须一致
sudo tc qdisc del dev lo root                               # ★测完立刻删,否则全网卡都慢
```
【看到】两行 md5 完全一致;发送端打印了若干次 "timeout, rexmit seq=N"。
**然后做对比(W9 的引子)**:同样网络下 `scp`/`nc` 传同一文件(TCP),记录耗时与你的实现对比——差距就是"真 TCP 的拥塞控制与滑窗"的价值,W9 解剖它。

---

## 收尾

```bash
git add . && git commit -m "feat(net): echo(epoll), mini http server, reliable udp"
git push origin main
```

**博客选题**:《read 返回 0 的那一刻:一台 echo 服务器的生与死》/《EPOLLOUT 什么时候注册:我在 W7 还的债》/《tc netem 5% 丢包下,我手写的可靠 UDP 输给了 TCP 多少》。

**面试自查**:①为什么 SO_REUSEADDR 必设;②backlog 管哪个队列;③read==0 的含义;④粘包三种解法;⑤ET 为什么读到 EAGAIN;⑥EPOLLOUT 注册/注销时机;⑦Conn 结构为什么必须存在;⑧#pragma pack(1) 什么时候用;⑨重复 ACK 的作用。

## 本阶段项目网址

| 资源 | 链接 | 用途 |
|---|---|---|
| Beej 网络编程指南 | https://beej.us/guide/bgnet/ | socket 全家 API 最友好教程(英文) |
| man socket(2)/listen(2)/accept(2) | https://man7.org/linux/man-pages/man2/socket.2.html | 每个函数一页 |
| man epoll(7) | https://man7.org/linux/man-pages/man7/epoll.7.html | W6 唯一指定精读 |
| muduo examples(工业 echo 长什么样) | https://github.com/chenshuo/muduo/tree/master/examples | echo/chargen/idleconnection |
| wrk 压测工具 | https://github.com/wg/wrk | 源码编译:`git clone` 后 `make`,二进制拷到 /usr/local/bin |
| 小林图解网络 | https://www.xiaolincoding.com/ | 配合抓包理解握手挥手 |
| tc netem 手册 | https://man7.org/linux/man-pages/man8/tc-netem.8.html | 丢包/延迟/乱序全能模拟 |
| Wireshark 样本包 | https://wiki.wireshark.org/SampleCaptures | 抓不到包时练手 |
