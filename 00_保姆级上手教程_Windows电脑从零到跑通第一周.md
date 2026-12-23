# 00 · 保姆级上手教程:Windows 个人电脑,从零到跑通第一周

> **适用**:Windows 10(版本 2004 及以上)/ Windows 11 的个人电脑,有管理员权限。
> **写法约定**:【做】=照抄执行;【看到】=执行后应出现的关键输出;【救】=常见报错与解法。
> **使用纪律**:前两周所有命令**亲手敲,不复制粘贴**;每步【看到】对上了才走下一步;卡壳超 30 分钟 → 查本篇排错表 → 还不行就把报错原文贴到对话里问我。

---

## Part A|环境配置(一次配好,约 2 小时)

### A0|先做两个检查(5 分钟)

**检查 1:Windows 版本**
【做】按 `Win + R` → 输入 `winver` → 回车。
【看到】版本号 ≥ 2004(19041)或直接是 Windows 11。
【救】版本太旧(1809/1903)→ 先去"设置 → Windows 更新"升级,否则 WSL2 不可用。

**检查 2:CPU 虚拟化是否开启**
【做】按 `Ctrl + Shift + Esc` 打开任务管理器 → 性能 → CPU。
【看到】右侧"虚拟化:已启用"。
【救】显示"已禁用" → 需要进 BIOS 开启:重启,开机画面狂按主板/品牌键(联想 F1/F2、戴尔 F2、华硕 Del/F2、惠普 F10/Esc),找到 `Intel Virtualization Technology (VT-x)` 或 `AMD SVM` 设为 `Enabled`,保存重启再验。

### A1|安装 WSL2 + Ubuntu 22.04(30 分钟)

【做】右键屏幕左下角"开始"按钮 → 选 **"终端(管理员)"**(Win10 是"Windows PowerShell(管理员)")→ 弹出的蓝色/黑色窗口里输入:

```powershell
wsl --install -d Ubuntu-22.04
```

【看到】开始下载安装,最后提示"需要重启电脑"。**重启。**
【救】
- 报"无法解析服务器的名称或地址"→ 网络问题,重试一两次;再不行先 `wsl --update` 后重装;
- 报"请启用虚拟机平台"→ 回 A0 检查 2,去 BIOS 开虚拟化;
- 公司电脑无管理员权限 → 用 VMware/VirtualBox + Ubuntu 22.04 桌面版 ISO 的方案(本篇不展开,需要的话单独问我)。

### A2|首次启动与账号创建(5 分钟)

【做】重启后可能自动弹出黑色 Ubuntu 窗口;没有就去开始菜单点 **Ubuntu-22.04**。
【看到】`Enter new UNIX username:` → **输入小写英文**(如 `dev`),回车 → 输入密码(**屏幕不会显示任何字符,正常,盲打完回车**)→ 再输一遍 → `Installation successful!`
【救】密码输错三次进不去?在 PowerShell(管理员)里输 `wsl -u root passwd dev` 重置。

### A3|换清华源(国内必做,否则 apt 慢到怀疑人生)(10 分钟)

【做】在 Ubuntu 窗口里**逐段**粘贴执行:

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
```
(输 sudo 后要输你的密码,盲打回车)

```bash
sudo tee /etc/apt/sources.list > /dev/null <<'EOF'
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-security main restricted universe multiverse
EOF
```

【看到】没有任何报错,回到普通提示符(类似 `dev@DESKTOP-XXX:~$`)。
【救】
- **先确认版本号**:`lsb_release -a` → `Codename: jammy` 才能用上面的内容;若是 `noble`(24.04)→ 把上面四行里的 `jammy` 全换成 `noble` 再执行;
- tee 报错 `Permission denied` → 忘了 `sudo`,重来。

### A4|安装工具链并逐个验证(20 分钟)

【做】依次执行:

```bash
sudo apt update
```
【看到】最后一行类似 `Reading package lists... Done`,无红色 Err。

```bash
sudo apt install -y build-essential gdb cmake git
```
【看到】安装过程滚屏,最后回到提示符。

【做】逐个验证(**每个都必须做**,这是"环境到底配没配好"的判据):

```bash
gcc --version     # 应看到 gcc 11.x.x
g++ --version     # 应看到 g++ 11.x.x
gdb --version     # 应看到 GNU gdb 12.x
cmake --version   # 应看到 cmake version 3.22.x
git --version     # 应看到 git version 2.34.x
```
【救】`E: Unable to locate package` → 忘了 `sudo apt update` 或 A3 换源没成功(回去看 sources.list 是否正确)。

**到这里,你已经拥有一个完整的 Linux C++ 开发环境。**

### A5|安装 Windows Terminal(可选)与 VSCode(15 分钟)

**VSCode(必装)**:
【做】Windows 浏览器打开 `https://code.visualstudio.com` → 点 Download for Windows → 双击安装(一路下一步,**勾选"添加到 PATH"**)。
【做】打开 VSCode → 左侧扩展图标(四个方块,`Ctrl+Shift+X`)→ 搜索并逐个安装:
1. `WSL`(发布者 Microsoft)
2. `C/C++`(发布者 Microsoft)
3. `CMake Tools`(可选)

【看到】扩展列表里出现已安装项,`WSL` 那条写着 `Install in WSL: Ubuntu-22.04` 的话**点它装进 WSL 侧**。

**Windows Terminal(可选,界面更好)**:Microsoft Store 搜 "Windows Terminal" 安装。装完下拉箭头里选 Ubuntu-22.04 就是更好看的终端。

### A6|创建工程并用 VSCode 连进去(10 分钟)

【做】在 Ubuntu 终端里:

```bash
mkdir -p ~/netkit/{base,apps,tests,third_party,docs}
cd ~/netkit
code .
```

【看到】第一次会显示 "Setting up VSCode Server"(装一小会儿)→ 然后弹出新窗口,左下角显示绿色 `WSL: Ubuntu-22.04`,左侧文件树能看到 base/apps/... 目录。

**两条重要纪律**:
1. 代码**永远放在 WSL 的 `~/` 下**(如 `~/netkit`),**不要**放 `/mnt/d/...`(Windows 盘挂载点,编译慢一个数量级,权限还乱);
2. 以后打开项目只有一种正确姿势:Ubuntu 终端 `cd ~/netkit && code .`。

### A7|WSL 管理命令速查 + 排错表

| 场景 | 命令(PowerShell 里跑) |
|---|---|
| 查看已装的发行版与 WSL 版本 | `wsl --list --verbose`(VERSION 列必须是 2) |
| WSL 卡死/网络异常 | `wsl --shutdown` 后重开 Ubuntu |
| 把默认版本设为 2 | `wsl --set-default-version 2` |

| 报错 | 解法 |
|---|---|
| `wsl --install` 卡在下载 | `wsl --update` 后重试;或 Microsoft Store 手动搜 Ubuntu 22.04 安装 |
| Ubuntu 里无法上网(ping 127.0.0.1 通、ping 223.5.5.5 不通) | `sudo tee /etc/resolv.conf <<< "nameserver 223.5.5.5"`(阿里 DNS);再 `curl -I https://mirrors.tuna.tsinghua.edu.cn` 验证 |
| apt 报 `Could not get lock` | 有另一个 apt 在跑,等 1 分钟;还卡就 `sudo rm /var/lib/apt/lists/lock` 后重试 |
| 22.04 上 ASan 报 `interleaves with an existing memory mapping` | `sudo sysctl vm.mmap_rnd_bits=28` 后重跑 |

---

## Part B|终端速成(1 小时,就学这 20 个,够用八周)

在 Ubuntu 终端里**把每一行都亲手敲一遍**(把 `~/netkit` 当练习场):

| 命令 | 试这个例子 | 干什么的 |
|---|---|---|
| `pwd` | `pwd` | 我在哪 |
| `ls` | `ls -l ~/netkit` | 看目录(-l 详细,-a 含隐藏) |
| `cd` | `cd ~/netkit/base` 再 `cd ..` | 进出目录(.. 是上一级) |
| `mkdir` | `mkdir /tmp/练习` | 建目录 |
| `touch` | `touch /tmp/练习/a.txt` | 建空文件 |
| `rm` | `rm /tmp/练习/a.txt` | 删文件(**rm -rf 目录 极危险,不许对 ~ 或 / 用**) |
| `cp` | `cp a.txt b.txt` | 复制 |
| `mv` | `mv b.txt c.txt` | 移动/改名 |
| `cat` | `cat c.txt` | 打印小文件 |
| `less` | `less /var/log/syslog`(q 退出) | 翻大文件 |
| `head/tail` | `tail -20 /var/log/syslog` | 看头/尾 |
| `grep` | `grep root /etc/passwd` | 在文件里找文本 |
| `which` | `which g++` | 命令装在哪 |
| `man` | `man strlen`(q 退出) | 说明书(不会就问它) |
| `echo` | `echo $HOME` | 打印/看变量 |
| `chmod` | `chmod +x run.sh` | 改执行权限 |
| `sudo` | (前面用过) | 以管理员身份跑 |
| `history` | `history \| tail` | 我敲过什么 |
| `curl` | `curl -I https://mirrors.tuna.tsinghua.edu.cn` | 命令行发 HTTP |
| `wc` | `wc -l c.txt` | 数行数 |

快捷键:`Ctrl+C` 终止当前命令;`Tab` 补全(狂用);`↑/↓` 翻历史;`Ctrl+L` 清屏。

**编辑器策略(新手最优解)**:写代码用 VSCode 图形界面(在 WSL 窗口里点文件直接编辑),终端只负责编译运行。终端里偶尔要改文件用 `nano 文件名`(`Ctrl+O` 回车保存,`Ctrl+X` 退出);vim 先会三板斧:`i` 进入编辑、`Esc` 退出编辑、`:wq` 回车保存退出(够活命)。

---

## Part C|第一个程序(30 分钟)

### C1|写

【做】VSCode 左侧文件树:右键 `netkit` → New File → 命名 `hello.cpp` → 输入(**手敲**):

```cpp
#include <iostream>
int main() {
    std::cout << "hello, netkit" << std::endl;
    return 0;
}
```
`Ctrl+S` 保存。

### C2|编译并运行

【做】Ubuntu 终端(VSCode 里按 `` Ctrl+` `` 呼出,注意左下角是 WSL):

```bash
cd ~/netkit
g++ -g -Wall -o hello hello.cpp
./hello
```

【看到】`hello, netkit`

参数逐个讲(以后天天用):`-g` 带调试信息(gdb 要用);`-Wall` 打开警告(**警告必须读**,90% 是真 bug);`-o hello` 输出文件名。

【救】
- `g++: command not found` → Part A4 没装成,回去验证;
- `error: 'cout' was not declared` → 手敲漏了 `std::` 或拼错,对照原文逐字检查;
- 警告/报错信息格式是 `文件名:行号:列号: 信息` → **行号就是路标,VSCode 里 Ctrl+G 跳过去**。

---

## Part D|第一次调试(30 分钟,gdb 完整会话,含预期输出)

【做】终端里:

```bash
gdb ./hello
```

【看到】一堆版本信息,最后一行 `(gdb)` ——这是 gdb 的命令提示符,以后所有 gdb 命令都在这里敲。

【做】依次(注释不用敲):

```
b main
```
【看到】`Breakpoint 1 at 0x...: file hello.cpp, line 3.`(断点打在 main,注意它说 **line 3**)

```
r
```
【看到】
```
Starting program: /home/dev/netkit/hello
Breakpoint 1, main () at hello.cpp:3
3           std::cout << "hello, netkit" << std::endl;
```
(程序停在第 3 行执行前)

```
n
```
【看到】执行完第 3 行,打印出 `hello, netkit`,光标停在第 4 行。

```
p 1+1
```
【看到】`$1 = 2`(p = print,能算任何表达式、看任何变量)

```
bt
```
【看到】调用栈(现在只有 main;以后调试回调地狱全靠它)

```
c
```
【看到】`Continuing.` → `exited normally`(程序跑完退出)

```
q
```
退出 gdb。

**这就是调试的完整循环:断点(b)→ 跑(r)→ 单步(n)→ 看变量(p)→ 栈(bt)→ 继续(c)→ 退(q)。背下来,以后每天用。**

---

## Part E|第一个工程:目录 + CMake + 单测(1 小时)

### E1|建目录与文件

【做】VSCode 文件树里确认有这些(没有就 New File / New Folder):
```
netkit/
├── CMakeLists.txt
├── hello.cpp
├── base/            (空,Part G 用)
├── apps/
├── tests/
├── third_party/
└── docs/
```

### E2|写 CMakeLists.txt(整个文件照抄,每行注释读一遍)

```cmake
cmake_minimum_required(VERSION 3.16)          # 允许的最低 CMake 版本
project(netkit CXX)                           # 工程名、语言是 C++
set(CMAKE_CXX_STANDARD 17)                    # 用 C++17
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)         # 给 clangd/VSCode 补全用
set(CMAKE_CXX_FLAGS_DEBUG "-g -Wall -Wextra -fsanitize=address,undefined")
add_executable(hello hello.cpp)               # 把 hello.cpp 编成可执行文件 hello
```

### E3|构建运行

【做】终端:

```bash
cd ~/netkit
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/hello
```

【看到】cmake 输出一堆 `--` 开头信息 → 编译两行 → `hello, netkit`。

**从此固定构建三板斧:`cmake -B build -DCMAKE_BUILD_TYPE=Debug`(只需第一次,改了 CMakeLists 再来)→ `cmake --build build`(每次改代码后)→ `./build/xxx` 运行。**

【救】`CMake Error: ... CXX` 相关 → CMakeLists 拼错;`ninja: build stopped`/编译错误 → 看第一行 error(不是 warning),按 `文件:行号` 跳过去改。

### E4|接入 doctest 单测框架(三选一拿到头文件)

【做】先试最简单的:
```bash
sudo apt install -y libdoctest-dev
```
成功 → 头文件在 `/usr/include/doctest/doctest.h`,直接 `#include <doctest/doctest.h>` 即可,跳到 E5。

【救】`Unable to locate package` → 方式二:
```bash
wget -O third_party/doctest.h https://raw.githubusercontent.com/doctest/doctest/master/doctest/doctest.h
```
再不行(GitHub 访问慢)→ **方式三**:Windows 浏览器打开上面那个 raw 链接,Ctrl+S 存到 `D:\` 下载目录,然后 Ubuntu 里:
```bash
cp /mnt/d/下载/doctest.h ~/netkit/third_party/doctest.h
```
(Edge/Chrome 默认下载到中文"下载"目录;若存的是 .txt 结尾,`mv /mnt/d/下载/doctest.h.txt third_party/doctest.h` 改名)

【做】建 `tests/hello_test.cc`:

```cpp
#define DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN   // doctest 自带 main
#include "../third_party/doctest.h"          // apt 装的则改成 <doctest/doctest.h>

TEST_CASE("sanity: the world is sane") {
    CHECK(1 + 1 == 2);
    CHECK(true);
}
```

CMakeLists 末尾追加一行:
```cmake
add_executable(hello_test tests/hello_test.cc)
```

【做】
```bash
cmake --build build
./build/hello_test
```
【看到】`[doctest] test cases: 1 | 1 passed | 0 failed` → **单测环境通了**。

---

## Part F|Git 与 GitHub(1.5 小时,含最坑的 PAT 令牌)

### F1|本地 Git 三分钟流

【做】
```bash
cd ~/netkit
git init
git config user.name "你的名字拼音"
git config user.email "你的邮箱"
```
(只配本仓库;想全局生效把两行里的 `git config` 后加 `--global`)

写一个 `README.md`(VSCode 新建,内容随意,先写"netkit - my C++ network toolkit")。

```bash
git add .
git commit -m "feat: hello world with cmake and doctest"
git log --oneline
```
【看到】log 里一行黄色串 + `feat: hello world ...` ——**第一个 commit 诞生**。

日常循环永远只有四句:`改代码 → git add . → git commit -m "说明" →(周期性)push`。

### F2|推上 GitHub(含 PAT,新手第一坑)

【做】
1. 浏览器注册 `https://github.com`(Sign up,邮箱验证);
2. 右上角 `+` → New repository → Repository name 填 `netkit` → 选 Public → **不要勾** "Add a README file"(本地已有)→ Create;
3. **生成令牌**(GitHub 从 2021 年起不许用密码 push):头像 → Settings → 左栏最底 Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic) → Note 随便填 `wsl` → Expiration 选 90 days → 勾选 **repo** 整组 → 拉到底 Generate → **复制那串 `ghp_` 开头的字符(只显示这一次,存到记事本)**。

【做】回 Ubuntu 终端:
```bash
git branch -M main
git remote add origin https://github.com/你的用户名/netkit.git
git config credential.helper store        # 记住令牌,下次免输
git push -u origin main
```
第一次 push:Username 填 GitHub 用户名,Password **粘贴令牌**(盲打不显示,正常)。
【看到】`Branch 'main' set up to track ... ` + `main -> main` → 刷新 GitHub 页面,代码上去了。

【救】
- push 卡住/超时 → 网络到 GitHub 不稳。**备胎方案 Gitee**:注册 `https://gitee.com` → 右上 `+` 新建仓库 netkit(不勾初始化)→ `git remote set-url origin https://gitee.com/你的用户名/netkit.git` 再 push(Gitee 支持账号密码)。**双远端**也可以:`git remote add gitee https://gitee.com/...`,之后 `git push gitee main` 同时备份;
- `! [rejected] main -> main (fetch first)` → 建仓库时勾了 README → `git pull origin main --allow-unrelated-histories` 再 push;
- `fatal: not a git repository` → 忘了 `git init` 或不在 `~/netkit` 目录。

---

## Part G|第一周主任务:Logger 保姆级四步走(v0.1 → v0.4)

> 方式:**v0.1 我给全代码带你逐行读懂,v0.2 起我只给"改哪里+关键新代码",由你来写**——这是从"抄会"到"会写"的唯一路径。每版都有验收命令,不过不下版。

### G0|目标

造一个日志库 `base/Logger`,最终形态:级别过滤(DEBUG/INFO/WARN/ERROR)、文件位置信息、按天滚动文件、多线程安全、**带单测**。它是后面 19 周所有代码的"话筒"。

### G1|v0.1:先让它能响(给全代码,逐行读懂)

**建 `base/Logger.h`:**

```cpp
#pragma once                     // 防止头文件被重复包含(#ifndef 的现代写法)
#include <cstdarg>               // va_list 可变参数,printf 那套的底层

enum class LogLevel { DEBUG = 0, INFO, WARN, ERROR };   // enum class:强类型枚举

// 返回 0 表示被过滤没输出;>0 表示实际写出的字节数(为了可测试!)
int log_line(LogLevel lv, const char* file, int line, const char* fmt, ...);
```

**建 `base/Logger.cc`:**

```cpp
#include "Logger.h"
#include <cstdio>
#include <ctime>

static const char* kTag[] = {"D", "I", "W", "E"};

int log_line(LogLevel lv, const char* file, int line, const char* fmt, ...) {
    char msg[1024];
    va_list ap;
    va_start(ap, fmt);                                  // 从 fmt 之后开始取可变参数
    vsnprintf(msg, sizeof(msg), fmt, ap);               // 格式化进 msg(带长度保护)
    va_end(ap);

    time_t t = time(nullptr);
    tm tmv;
    localtime_r(&t, &tmv);                              // 线程安全版 localtime(_r 后缀)
    char head[32];
    strftime(head, sizeof(head), "%H:%M:%S", &tmv);     // 拼时间戳

    return std::fprintf(stderr, "%s %s %s:%d] %s\n",
                        head, kTag[(int)lv], file, line, msg);
}
```

**建 `apps/log_demo.cc`:**

```cpp
#include "../base/Logger.h"

int main() {
    log_line(LogLevel::DEBUG, __FILE__, __LINE__, "pi=%.2f", 3.14);
    log_line(LogLevel::INFO,  __FILE__, __LINE__, "hello %s, count=%d", "netkit", 42);
    log_line(LogLevel::ERROR, __FILE__, __LINE__, "error code=%d", -1);
    return 0;
}
```

**CMakeLists 追加(在文件末尾):**

```cmake
add_library(netkit_base base/Logger.cc)                 # 把 Logger 编成库
add_executable(log_demo apps/log_demo.cc)
target_link_libraries(log_demo netkit_base)             # demo 链接这个库
```

【做·验收】
```bash
cmake --build build
./build/log_demo
```
【看到】三行,形如:`14:32:05 D apps/log_demo.cc:4] pi=3.14`

**逐行读懂三件事(读不懂就 gdb 进去看)**:①`va_start/vsnprintf/va_end` 三连就是"自己实现一个 printf";②`__FILE__/__LINE__` 是编译器内置宏,自动变成文件名行号;③为什么返回字节数——**为了能被单测断言**(设计可测性,面试可讲)。

### G2|v0.2:级别过滤 + 顺手用的宏(你来写,给要点)

改动清单:
1. `Logger.h` 加:`void set_log_level(LogLevel lv);` 和四个宏:

```cpp
#define LOG_DEBUG(fmt, ...) log_line(LogLevel::DEBUG, __FILE__, __LINE__, fmt, ##__VA_ARGS__)
#define LOG_INFO(fmt, ...)  log_line(LogLevel::INFO,  __FILE__, __LINE__, fmt, ##__VA_ARGS__)
#define LOG_WARN(fmt, ...)  log_line(LogLevel::WARN,  __FILE__, __LINE__, fmt, ##__VA_ARGS__)
#define LOG_ERROR(fmt, ...) log_line(LogLevel::ERROR, __FILE__, __LINE__, fmt, ##__VA_ARGS__)
```
2. `Logger.cc` 加模块级变量 `static LogLevel g_level = LogLevel::INFO;`,`log_line` 开头加 `if (lv < g_level) return 0;`,并实现 `set_log_level`。
3. `log_demo.cc` 改用宏调用,并先 `set_log_level(LogLevel::WARN);` 再打四条。

【做·验收】重编译运行后:【看到】**只剩 WARN 和 ERROR 两行**。
【讲给自己听】`##__VA_ARGS__` 的作用:没有额外参数时吞掉前面多余的逗号(GNU 扩展);`lv < g_level` 能比较是因为枚举值 0~3 有序。

### G3|v0.3:写文件 + 按天滚动(你来写,给关键段)

改动清单:
1. `Logger.h` 加 `void set_log_dir(const char* dir);`
2. `Logger.cc` 增加文件管理。**关键函数直接给**(这是本任务唯一"难"的一块):

```cpp
static FILE* g_fp = nullptr;          // 当前日志文件;nullptr 表示仍写 stderr
static char  g_dir[256] = "logs";
static char  g_cur_day[16] = {0};

static void open_by_day() {
    char day[16];
    time_t t = time(nullptr);
    tm tmv;
    localtime_r(&t, &tmv);
    strftime(day, sizeof(day), "%Y-%m-%d", &tmv);
    if (g_fp && std::strcmp(day, g_cur_day) == 0) return;   // 还是今天,继续写
    if (g_fp) std::fclose(g_fp);                            // 跨天了,关旧开新
    mkdir(g_dir, 0755);                                     // 目录不存在就建(<sys/stat.h>)
    char path[512];
    std::snprintf(path, sizeof(path), "%s/netkit-%s.log", g_dir, day);
    g_fp = std::fopen(path, "a");                           // 追加模式
    std::snprintf(g_cur_day, sizeof(g_cur_day), "%s", day);
}
```
3. `log_line` 里输出前调 `open_by_day()`,输出目标改成 `g_fp ? g_fp : stderr`,输出完 `fflush`。
4. `set_log_dir` 实现成拷贝进 `g_dir`。

【做·验收】重编译运行 → `ls logs/` 【看到】`netkit-2025-XX-XX.log`(今天日期)→ `cat logs/netkit-*.log` 内容与原来一致。
【讲给自己听】"跨天检测"发生在**每次写日志时**(对比今天日期和文件日期),不是靠定时器——这是无定时器组件时最简单可靠的设计。

### G4|v0.4:多线程安全(你来写,全靠两行)

改动清单:头文件加 `#include <mutex>`,实现里加 `static std::mutex g_mu;`,把 `open_by_day` 到 `fflush` 的整段用 `std::lock_guard<std::mutex> lk(g_mu);` 罩住。

**建 `tests/log_mt.cc`(压测程序,直接抄):**

```cpp
#include "../base/Logger.h"
#include <thread>
#include <vector>

int main() {
    set_log_level(LogLevel::INFO);
    std::vector<std::thread> ts;
    for (int t = 0; t < 4; ++t)
        ts.emplace_back([t] {
            for (int i = 0; i < 10000; ++i)
                LOG_INFO("t%d i=%d", t, i);
        });
    for (auto& th : ts) th.join();
    return 0;
}
```
CMake 追加:`add_executable(log_mt tests/log_mt.cc)` + `target_link_libraries(log_mt netkit_base)`。

【做·验收】
```bash
cmake --build build
./build/log_mt
wc -l logs/netkit-*.log
```
【看到】**恰好 40000 行**(少一行就是有覆盖丢失——这正是没加锁会发生的)。

【救】ASan 报 data race?ASan 默认不查竞态,竞态检测要 TSan(`-fsanitize=thread`,与 ASan 不能同时开,换 CMake 里那行编译)——v0.4 通过后用 TSan 再跑一遍当加练。

### G5|给它上单测

**建 `tests/logger_test.cc`:**

```cpp
#define DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN
#include "../third_party/doctest.h"     // apt 装的用 <doctest/doctest.h>
#include "../base/Logger.h"

TEST_CASE("level filter works") {
    set_log_level(LogLevel::WARN);
    CHECK(log_line(LogLevel::DEBUG, __FILE__, __LINE__, "x%d", 1) == 0);  // 应被过滤
    CHECK(log_line(LogLevel::ERROR, __FILE__, __LINE__, "boom") > 0);     // 应有输出
    set_log_level(LogLevel::DEBUG);
    CHECK(log_line(LogLevel::DEBUG, __FILE__, __LINE__, "back") > 0);     // 放开后又能出
}
```
CMake 追加:
```cmake
add_executable(logger_test tests/logger_test.cc)
target_link_libraries(logger_test netkit_base)
```
【做·验收】`cmake --build build && ./build/logger_test` 【看到】`1 passed | 0 failed`。

### G6|编译错误对照表(本周你会全遇到一遍)

| 报错关键字 | 原因 | 解法 |
|---|---|---|
| `No such file or directory`(#include) | 路径/文件名大小写错 | Linux 区分大小写;检查相对路径 `../` |
| `undefined reference to log_line(...)` | 只编译了 demo,没链 Logger.cc | 检查 CMake 里 `add_library`/`target_link_libraries` |
| `expected ';' before ...` | 上一行丢了分号 | 看报错行的**上一行** |
| `'LOG_INFO' was not declared` | 宏在头文件里,没 include | 检查 `#include "../base/Logger.h"` |
| `error: 'mkdir' was not declared` | 少头文件 | `#include <sys/stat.h>` |
| cmake 找不到新文件 | CMake 不会自动发现源文件 | 改了 CMakeLists 后重来 `cmake -B build ...` |

---

## Part H|第一周日程表(照着打勾)

| 天 | 内容 | 完成判据 |
|---|---|---|
| Day 1 上午 | Part A0~A4(WSL+工具链) | 五个 `--version` 全通过 |
| Day 1 下午 | Part A5~A6 + Part B 终端 20 命令 | VSCode 能连 WSL 打开工程;命令全部敲过一遍 |
| Day 2 上午 | Part C + D(hello + gdb) | gdb 七连(b/r/n/p/bt/c/q)不看纸敲完 |
| Day 2 下午 | Part E(CMake + doctest) | `hello_test` 1 passed |
| Day 3 上午 | Part F1(本地 git) | commit 历史有第一条 |
| Day 3 下午 | Part F2(GitHub/Gitee + PAT) | 网页上能看到你的代码 |
| Day 4 | G1(v0.1 逐行读懂)+ G2(v0.2 自己写) | 验收命令输出符合【看到】 |
| Day 5 | G3(v0.3) | logs/ 下出现带日期的日志文件 |
| Day 6 | G4(v0.4 + 40000 行压测)+ G5 单测 | `1 passed` + `wc -l` = 40000 |
| Day 7 | 提交收尾:README 写第一版(目标/结构/用法/截图)+ 面试自查 + 博客《从 Windows 到 Linux C++:第一周》 | git push;博客发出 |

## Part I|卡住了怎么办(标准求助模板)

按这个格式把信息贴到对话里,我直接帮你分析:

1. **我想做什么**:一句话;
2. **我执行的命令**:原样复制(含路径);
3. **完整报错**:从第一行 error 开始原样复制(不要只截最后一行);
4. **已试过**:试过哪些救法。

也可以把报错截图/日志文件放进 `D:\Project_Own` 工作区,我能直接读取和检查文件内容。

---

## 收尾:这份教程与资料包的关系

- 本篇 = **"第一周的驾驶课"**,保姆级带你到 `Logger v0.4 + 单测 + GitHub 上线` 为止;
- 之后切回 `01_详细执行计划` 的 W2(内存与调试)。**每个新知识点的操作入口都在 `02/03` 对应章节的【用】标注里**;
- 需要下一段"保姆级"(比如 W2 的内存池怎么一步步写、W5 的 echo 服务器怎么从空文件起步),随时说,我按同样的【做】【看到】【救】格式继续展开。
