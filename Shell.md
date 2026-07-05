# Shell 命令详解

> **学习目标**：掌握 Linux Shell 的核心概念与常用命令，能够独立在命令行环境中完成文件管理、权限配置、进程控制、网络诊断及 Shell 脚本编写等日常操作。

---

## 一、Shell 基础

### 1.1 什么是 Shell

计算机操作系统由**内核（Kernel）**和**外壳（Shell）**两层构成。内核负责直接管理硬件资源（CPU、内存、磁盘、网络等），但普通用户无法直接与内核通信——这太危险也太复杂。Shell 就是包裹在内核外面的一层"壳"，它接收用户输入的命令，翻译后交给内核执行，再将结果返回给用户。

```
┌─────────────────────────────────┐
│          用  户                 │
├─────────────────────────────────┤
│   Shell（bash / zsh / fish）     │  ← 命令行解释器
├─────────────────────────────────┤
│   内核（Kernel）                 │  ← 管理硬件
├─────────────────────────────────┤
│   硬件（CPU / 内存 / 磁盘）      │
└─────────────────────────────────┘
```

常见的 Shell 有以下几种：

| Shell  | 说明                                              |
| ------ | ------------------------------------------------- |
| `sh`   | 最早的 Unix Shell（Bourne Shell），POSIX 标准基础 |
| `bash` | Bourne Again Shell，Linux 默认 Shell，兼容 sh     |
| `zsh`  | 功能更强，支持更智能的补全和主题，macOS 默认      |
| `fish` | Friendly Interactive Shell，开箱即用，无需配置    |

> **提示**：可以通过 `echo $SHELL` 查看当前使用的 Shell，通过 `cat /etc/shells` 查看系统安装了哪些 Shell。

### 1.2 命令的基本结构

Linux 命令遵循统一格式：

```
命令名  [-选项]  [参数...]
```

| 组成   | 说明                                          | 示例                  |
| ------ | --------------------------------------------- | --------------------- |
| 命令名 | 要执行的程序                                  | `ls`                  |
| 选项   | 短选项 `-`（可合并），长选项 `--`（不可合并） | `ls -l -a` → `ls -la` |
| 参数   | 命令操作的对象（文件、目录等），可以有多个    | `ls /home /etc`       |

**示例分析**：

```bash
ls -la /home
│  ││  │
│  ││  └── 参数：要列出哪个目录的内容
│  │└── 短选项 a：显示隐藏文件（以 . 开头的文件）
│  └── 短选项 l：以长格式显示（权限、大小、时间等）
└── 命令：列出目录内容
```

> **规则**：选项和参数之间、多个参数之间用**空格**分隔。Linux 中空格是重要的分隔符，**不要随意在等号、路径中加空格**。

### 1.3 路径的概念

Linux 使用**单一根目录**的树形文件系统，所有文件和目录都从 `/` 开始。这与 Windows 的多盘符（C:、D:）完全不同。

- **绝对路径**：从根 `/` 开始的完整路径，如 `/home/alice/Documents/report.txt`
- **相对路径**：从当前工作目录开始的路径，如 `Documents/report.txt`（假设当前在 `/home/alice`）
- **特殊目录**：
  - `.`  表示当前目录
  - `..` 表示上级目录
  - `~`  表示当前用户的家目录（如 `/home/alice`）
  - `-`  表示上一次所在的目录

```bash
# 示例：路径的使用
pwd                     # 假设输出 /home/alice
cd /etc                 # 绝对路径 → 切换到 /etc
cd ../var/log           # 相对路径 → 从 /etc 出发，到 /var/log
cd ~/Documents          # 使用 ~ → /home/alice/Documents
cd -                    # 回到 /etc（上一次的目录）
```

---

## 二、文件与目录管理

> **学习目标**：掌握在 Linux 中创建、查看、复制、移动、删除文件和目录的全部基本操作。

### 2.1 浏览文件系统

#### ls —— 列出目录内容

`ls` 是使用频率最高的命令之一，用于查看目录下有哪些文件和子目录。

**基本用法**：

```bash
ls              # 列出当前目录（简洁模式，只显示名称）
ls /home        # 列出指定目录
ls -l           # 长格式：显示权限、硬链接数、所有者、组、大小、时间、名称
ls -a           # 显示所有文件，包括 . 开头的隐藏文件
ls -h           # 与 -l 配合，文件大小显示为 K/M/G（人类可读）
```

**`ls -l` 输出解读**：

```
drwxr-xr-x  2 alice  staff  4096  Mar 15 10:30  Documents
-rw-r--r--  1 alice  staff   256  Mar 14 09:12  notes.txt
│├─┤├─┤├─┤  │  │       │      │     │           │
││ ││ ││ │  │  │       │      │     │           └── 文件名
││ ││ ││ │  │  │       │      │     └── 最后修改时间
││ ││ ││ │  │  │       │      └── 文件大小（字节）
││ ││ ││ │  │  │       └── 所属组
││ ││ ││ │  │  └── 所有者
││ ││ ││ │  └── 硬链接数
││ ││ ││ └── 其他用户权限 (r=读, w=写, x=执行, -=无)
││ ││ └┴── 组权限
││ └┴── 所有者权限
└── 文件类型：-普通文件  d目录  l符号链接
```

**常用组合**：

```bash
ls -ltr         # 长格式 + 按时间排序 + 反向（最新的在最后）
ls -lhS         # 人类可读 + 按文件大小排序（大的在前）
ls -R           # 递归列出所有子目录
```

#### cd —— 切换工作目录

Linux 中每个进程都有一个**当前工作目录**（Current Working Directory），`cd` 命令用于改变它。

```bash
cd /var/log         # 切换到绝对路径
cd nginx            # 相对路径：进入当前目录下的 nginx 子目录
cd ..               # 回到上一级
cd ../../            # 回到上两级
cd                  # 不带参数 = 回到家目录
cd ~                # 同上
cd -                # 回到上一次所在目录（极其常用！）
```

#### pwd —— 打印当前工作目录

```bash
pwd                 # 如 /home/alice/projects
pwd -P              # 如果当前目录是符号链接，显示真实的物理路径
```

> **场景**：假如 `/home/link` 是一个指向 `/data/real` 的符号链接：
> - `cd /home/link && pwd` → `/home/link`（逻辑路径）
> - `cd /home/link && pwd -P` → `/data/real`（物理路径）

### 2.2 创建与删除

#### mkdir —— 创建目录

```bash
mkdir notes             # 创建一个目录
mkdir -p a/b/c/d        # 递归创建多级目录（父目录不存在时自动创建）
mkdir -m 700 private    # 创建时直接指定权限（700 = 仅所有者可读写执行）
```

> **最佳实践**：创建嵌套目录时始终使用 `-p`，避免因父目录不存在而报错。

#### touch —— 创建空文件或更新文件时间戳

```bash
touch newfile.txt               # 文件不存在则创建空文件，存在则更新修改时间为当前时间
touch -t 202501011200 old.txt   # 设置指定的修改时间（格式：[[CC]YY]MMDDhhmm）
```

> **底层原理**：`touch` 实际上调用的是系统的 `utime` 系统调用，修改文件的 access time 和 modification time。如果文件不存在，`touch` 会以 `O_CREAT` 模式创建。

#### rm —— 删除文件或目录

```bash
rm file.txt             # 删除文件（可能提示确认，取决于别名设置）
rm -i *.txt             # 每个文件删除前逐一确认
rm -f file.txt          # 强制删除，不提示（即使文件不存在也不报错）
rm -r project/          # 递归删除目录及其所有内容
rm -rf project/         # 强制递归删除——⚠️ 极度危险，无确认
```

> **⚠️ 严重警告**：`rm -rf` 是 Linux 中最危险的命令之一。一旦执行，文件**不可恢复**（Linux 没有回收站）。
>
> **防护建议**：
> 1. 删除前用 `ls` 确认路径。
> 2. 先 `cd` 到目标目录，再用相对路径。
> 3. 关键目录操作前做备份。
> 4. 考虑使用 `trash-cli` 等工具替代原生 `rm`。

#### rmdir —— 删除空目录

```bash
rmdir emptydir          # 只能删除空目录（安全性比 rm -r 高）
rmdir -p a/b/c          # 递归删除空目录链
```

### 2.3 复制与移动

#### cp —— 复制文件和目录

```bash
cp source.txt dest.txt              # 复制文件
cp file1.txt file2.txt dest_dir/    # 复制多个文件到目录
cp -r sourcedir/ destdir/           # 递归复制整个目录
cp -i source.txt dest.txt           # 目标已存在时询问是否覆盖
cp -p source.txt dest.txt           # 保留权限、时间戳等元信息
cp -a sourcedir/ destdir/           # 归档模式（= -dpR），完整保留所有属性及链接
cp -u source.txt dest.txt           # 仅当源文件比目标新（或目标不存在）时才复制
cp -v source.txt dest.txt           # 显示复制过程
```

> **注意**：`cp` 默认**覆盖**同名目标文件且不提示。许多发行版通过 `alias cp='cp -i'` 来规避，但不要依赖别名——写脚本时用 `cp -i` 或 `/bin/cp`。

#### mv —— 移动（重命名）文件

```bash
mv oldname.txt newname.txt          # 重命名
mv file.txt /target/directory/      # 移动文件
mv -i source.txt dest.txt           # 目标已存在时询问
mv -v *.txt archive/                # 显示移动过程
```

> **设计思考**：Linux 为什么没有单独的"重命名"命令？因为在 Unix 哲学中，重命名本质上就是移动——将文件从一个名称"移动"到另一个名称。同一个操作，统一为一个命令。

### 2.4 查看文件内容

#### cat —— 连接并显示文件内容

`cat` 的名称来自 concatenate（连接），它最原始的设计目的是将多个文件的内容拼接在一起。

```bash
cat file.txt                        # 显示全部内容（适合小文件）
cat -n file.txt                     # 显示行号
cat file1.txt file2.txt             # 依次显示多个文件
cat file1.txt file2.txt > merged.txt # 合并到新文件
```

> **注意**：`cat` 会将整个文件一次性输出。对于大文件（几百 MB 以上），这会导致终端卡死。大文件请用 `less`。

#### less —— 分页浏览文件（推荐）

`less` 是对 `more` 的增强——"less is more"。它不会一次性加载整个文件到内存，而是按需读取，因此即使是几个 GB 的日志文件也能流畅浏览。

```bash
less file.txt           # 打开文件
less -N file.txt        # 显示行号
less +100 file.txt      # 从第 100 行开始
```

**less 内部操作键（最常用）**：

| 按键       | 功能           |
| ---------- | -------------- |
| `Space`    | 向下翻一页     |
| `b`        | 向上翻一页     |
| `Enter`    | 向下滚动一行   |
| `g`        | 跳到文件开头   |
| `G`        | 跳到文件末尾   |
| `100g`     | 跳到第 100 行  |
| `/keyword` | 向下搜索关键词 |
| `?keyword` | 向上搜索关键词 |
| `n`        | 下一个匹配项   |
| `N`        | 上一个匹配项   |
| `q`        | 退出           |

#### head / tail —— 查看文件的头尾

最常用的场景是快速看一眼文件的开头或末尾，比如检查日志最新内容。

```bash
head file.txt               # 默认显示前 10 行
head -n 20 file.txt         # 显示前 20 行
head -c 100 file.txt        # 显示前 100 个字节

tail file.txt               # 默认显示最后 10 行
tail -n 50 file.txt         # 显示最后 50 行
tail -f /var/log/syslog     # 🔥 实时追踪：文件新增内容立刻显示
tail -F /var/log/syslog     # 同上，但文件被删除重建后自动重新追踪
```

> **`tail -f` 使用场景**：排查线上问题时，开一个终端跑 `tail -f app.log`，另一个终端触发请求，实时观察日志输出——这是后端开发者的日常操作。

### 2.5 链接文件

Linux 中的"链接"类似于 Windows 中的"快捷方式"，但机制更底层。

#### 硬链接（Hard Link）

硬链接是同一个文件实体（即同一个 inode）的另一个名字。删除原文件不影响硬链接。

```bash
ln original.txt hardlink.txt
```

**特点**：
- 硬链接与原文件**共享同一个 inode**，不可区分谁先谁后
- 不能跨文件系统（不能从 `/home` 硬链接到 `/mnt`）
- 不能给目录创建硬链接（防止循环引用）

#### 符号链接（Symbolic Link / 软链接）

符号链接是一个特殊的"指针文件"，指向另一个文件的路径。类似于 Windows 快捷方式。

```bash
ln -s /usr/bin/python3 python      # 创建软链接
ls -l python                       # 输出: python -> /usr/bin/python3
```

**特点**：
- 可以跨文件系统
- 可以链接目录
- 原文件删除后，软链接变为"悬空链接"（broken link）

**硬链接 vs 软链接对比**：

| 特性         | 硬链接               | 符号链接             |
| ------------ | -------------------- | -------------------- |
| 本质         | 同一文件的另一个名字 | 独立文件，存的是路径 |
| 跨文件系统   | ❌ 不可以             | ✅ 可以               |
| 链接目录     | ❌ 不可以             | ✅ 可以               |
| 删除原文件后 | 数据仍然存在         | 链接失效             |
| inode        | 共享同一 inode       | 拥有独立 inode       |

---

## 三、文件权限系统

> **学习目标**：理解 Linux 的权限模型，能读懂 `ls -l` 输出，会使用 `chmod`/`chown`/`chgrp` 管理权限。

### 3.1 为什么需要权限

Linux 是一个**多用户**操作系统。服务器上可能同时有 root、开发者、数据库用户、Web 服务用户在工作。权限系统确保：
- 用户 A 不能偷看用户 B 的私密文件
- 普通用户不能修改系统关键配置
- Web 服务器即使被入侵，攻击者也拿不到 root 权限

### 3.2 权限的三个维度

每个文件/目录对三类用户分别设置权限：

| 用户类别 | 符号 | 说明                              |
| -------- | ---- | --------------------------------- |
| 所有者   | `u`  | user，文件的创建者                |
| 所属组   | `g`  | group，文件所属的组               |
| 其他人   | `o`  | other，既非所有者也非组成员的用户 |

每一类用户有三种基本权限：

| 权限 | 符号 | 对文件的意义     | 对目录的意义              |
| ---- | ---- | ---------------- | ------------------------- |
| 读   | `r`  | 可以读取文件内容 | 可以列出目录中的文件名    |
| 写   | `w`  | 可以修改文件内容 | 可以在目录中创建/删除文件 |
| 执行 | `x`  | 可以运行该文件   | 可以 `cd` 进入该目录      |

> **关键理解**：目录的 `x` 权限是"通行证"——没有目录的 `x`，即使有 `r` 也无法 `cd` 进去，即使知道里面的文件名也读不到内容。

### 3.3 权限的数字表示

```
r = 4    w = 2    x = 1
```

| 数字 | 权限        | 含义           |
| ---- | ----------- | -------------- |
| 7    | 4+2+1=r w x | 读 + 写 + 执行 |
| 6    | 4+2  =r w - | 读 + 写        |
| 5    | 4+1  =r - x | 读 + 执行      |
| 4    | 4    =r - - | 只读           |
| 0    | 0    =- - - | 无任何权限     |

**示例**：`755` = `rwxr-xr-x` 的含义：

```
  7       5       5
 r w x   r - x   r - x
  │ │ │   │ │ │   │ │ │
所有者    组     其他人
可读写执行 可读执行 可读执行
```

### 3.4 修改权限的命令

#### chmod —— 修改文件权限

**数字方式**（最常用）：
```bash
chmod 755 script.sh         # rwxr-xr-x
chmod 644 config.txt        # rw-r--r--
chmod 600 ~/.ssh/id_rsa     # rw------- （私钥必须 600 否则 SSH 拒绝）
chmod 777 public/           # rwxrwxrwx（⚠️ 极度不安全，任何人均可读写执行）
chmod -R 755 project/       # 递归修改整个目录树
```

**符号方式**（更精细）：
```bash
chmod u+x script.sh         # 所有者增加执行权限
chmod g-w shared.txt        # 所属组去掉写权限
chmod o= report.txt         # 其他人设为无权限
chmod a+r public.txt        # 所有人增加读权限（a = u+g+o）
chmod u=rwx,g=rx,o= script  # 一次性设置三类用户权限
```

> **`chmod 777` 的危险性**：任何人（包括 Web 攻击者）都能修改文件内容。生产环境中绝不应该出现 777 权限的文件或目录。

#### chown —— 修改所有者

```bash
chown alice report.txt              # 将文件所有者改为 alice
chown alice:devteam report.txt      # 同时修改所有者和组
chown :devteam report.txt           # 只修改组（冒号前留空）
chown -R alice:devteam project/     # 递归修改
```

#### chgrp —— 修改所属组

```bash
chgrp developers project/           # 将组改为 developers
chgrp -R developers project/        # 递归修改
```

### 3.5 特殊权限位

| 权限   | 数字 | 文件                     | 目录                             |
| ------ | ---- | ------------------------ | -------------------------------- |
| SUID   | 4000 | 以**文件所有者**身份运行 | （无意义）                       |
| SGID   | 2000 | 以**文件所属组**身份运行 | 目录内新建文件继承目录的组       |
| Sticky | 1000 | （已过时）               | 只有文件所有者才能删除自己的文件 |

```bash
chmod 4755 /usr/bin/passwd    # 设置 SUID（普通用户改密码需要修改 /etc/shadow）
chmod 2770 shared/            # 设置 SGID（组内成员协作目录）
chmod 1777 /tmp               # 设置 Sticky Bit（所有人可写但只能删自己的文件）
```

`ls -l` 中的显示：
```
-rwsr-xr-x    SUID（所有者 x → s）
-rwxr-sr-x    SGID（组 x → s）
drwxrwxrwt    Sticky（其他人 x → t）
```

---

## 四、文件查找与定位

> **学习目标**：掌握在浩如烟海的文件系统中快速定位目标文件的方法。

### 4.1 find —— 瑞士军刀级搜索

`find` 是 Linux 中最强大的文件搜索工具，它**实时遍历**文件系统，支持按名称、类型、大小、时间、权限等数十种条件筛选。

**基本语法**：
```
find [搜索起点] [匹配条件] [动作]
```

**按名称查找**：
```bash
find /home -name "*.txt"            # 精确匹配（区分大小写）
find /home -iname "*.txt"           # 忽略大小写
find / -name "nginx.conf"           # 全盘搜索
```

**按类型查找**：
```bash
find . -type f                      # 只找普通文件
find . -type d                      # 只找目录
find . -type l                      # 只找符号链接
```

**按大小查找**：
```bash
find . -size +100M                  # 大于 100 MB
find . -size -10k                   # 小于 10 KB
find . -size 0                      # 空文件
```

**按时间查找**：
```bash
find . -mtime -7                    # 最近 7 天内修改过
find . -mtime +30                   # 30 天前修改过
find . -mmin -60                    # 60 分钟内修改过
find . -newer reference.txt         # 比 reference.txt 新
```

**按权限查找**：
```bash
find . -perm 777                    # 权限恰好是 777
find . -perm -u+w                   # 所有者可写
find / -user alice                  # 按所有者
```

**对结果执行操作**：
```bash
find . -name "*.log" -delete                    # 查找并删除
find . -name "*.tmp" -exec rm {} \;             # 查找并逐一执行 rm
find . -name "*.jpg" -exec mv {} /backup/ \;    # 查找并移动
find . -name "*.txt" -exec grep "error" {} \;   # 查找并在每个文件中搜索
find . -type d -empty -delete                   # 删除所有空目录
```

> **`-exec` 语法说明**：`{}` 是匹配到的文件名的占位符，`\;` 表示命令结束（`;` 对 Shell 有特殊意义，所以加 `\` 转义）。

### 4.2 locate —— 闪电搜索

`locate` 不直接遍历文件系统，而是查询预建的文件名数据库，因此**速度极快**（毫秒级）。

```bash
locate nginx.conf                   # 毫秒级全盘搜索
locate -i readme                    # 忽略大小写
locate -r '\.py$'                   # 正则匹配（以 .py 结尾）
```

> **局限**：数据库通常每天更新一次（由 `updatedb` cron 任务执行）。刚创建的文件搜不到，刚删除的文件还在结果中。可手动运行 `sudo updatedb` 更新。

### 4.3 which / whereis —— 找命令

```bash
which python                # /usr/bin/python —— 当前会执行哪个
which -a python             # 所有匹配路径（PATH 中可能有多个）

whereis python              # 二进制位置 + 源码 + 手册页位置
```

### 4.4 find vs locate 如何选择

| 场景                               | 推荐工具 |
| ---------------------------------- | -------- |
| 需要按大小/时间/权限等复杂条件搜索 | `find`   |
| 刚创建的文件，需要立即找到         | `find`   |
| 只知道大概的文件名，要快速全盘搜索 | `locate` |
| 需要在结果上执行批量操作           | `find`   |

---

## 五、文本处理三剑客

> **学习目标**：掌握 `grep`、`sed`、`awk` 三个核心文本处理工具的基础用法，能应对日常日志分析、数据处理需求。

### 5.1 grep —— 文本搜索

`grep`（Global Regular Expression Print）在文件中搜索匹配的行并输出。它是命令行下最常用的文本搜索工具。

```bash
grep "error" app.log                        # 搜索包含 error 的行
grep -i "error" app.log                     # 忽略大小写
grep -v "debug" app.log                     # 排除包含 debug 的行
grep -n "error" app.log                     # 显示行号
grep -c "error" app.log                     # 只统计匹配行数
grep -r "TODO" src/                         # 递归搜索整个目录
grep -w "main" code.c                       # 匹配整个单词（不匹配 maintain）
grep -E "error|fail|fatal" app.log          # 扩展正则（多个关键词）
grep -A 3 "error" app.log                   # 显示匹配行 + 后 3 行（After）
grep -B 3 "error" app.log                   # 显示匹配行 + 前 3 行（Before）
grep -C 3 "error" app.log                   # 显示匹配行 + 前后各 3 行（Context）
```

**实战：分析 Nginx 访问日志**
```bash
# 统计访问量前 10 的 IP
grep -o '^[0-9.]*' access.log | sort | uniq -c | sort -rn | head -10

# 统计 404 错误数量
grep -c ' 404 ' access.log

# 查看某 IP 的访问记录（含前后上下文）
grep -C 2 '192.168.1.100' access.log
```

**常用正则元字符（grep -E 模式）**：

| 元字符  | 含义              | 示例                    |
| ------- | ----------------- | ----------------------- |
| `.`     | 任意单个字符      | `h.t` 匹配 hot、hat     |
| `*`     | 前一个字符 0-N 次 | `ab*c` 匹配 ac、abc     |
| `+`     | 前一个字符 1-N 次 | `ab+c` 匹配 abc         |
| `?`     | 前一个字符 0-1 次 | `ab?c` 匹配 ac、abc     |
| `^`     | 行首              | `^ERROR` 以 ERROR 开头  |
| `$`     | 行尾              | `;$` 以分号结尾         |
| `[abc]` | 字符组            | `[Ee]rror` 匹配两个变体 |
| `(a     | b)`               | 分组/选择               | `(error | fail)` |

### 5.2 sed —— 流编辑器

`sed`（Stream Editor）逐行读取文本，按指令处理后输出。它不会修改原文件（除非加 `-i`），因此可以安全地预览修改效果。

```bash
# 替换操作（s = substitute）
sed 's/old/new/' file.txt          # 每行第一个 old → new
sed 's/old/new/g' file.txt         # 每行所有 old → new（g = global）
sed 's/old/new/2' file.txt         # 每行第 2 个 old → new
sed 's/old/new/gi' file.txt        # 全局 + 忽略大小写

# 原地修改文件（⚠️ 使用前先不带 -i 预览）
sed -i 's/http:/https:/g' *.html   # 批量替换多个文件

# 按行号操作
sed '3d' file.txt                   # 删除第 3 行
sed '2,5d' file.txt                 # 删除第 2~5 行
sed -n '5,10p' file.txt             # 只打印第 5~10 行

# 插入与追加
sed '2i\新的一行' file.txt          # 在第 2 行之前插入
sed '2a\新的一行' file.txt          # 在第 2 行之后追加
```

**实战**：
```bash
# 删除配置文件中的注释行和空行
sed '/^#/d; /^$/d' config.ini

# 将 DOS 换行符（\r\n）转为 Unix 格式（\n）
sed -i 's/\r$//' file.txt

# 在所有行首添加缩进
sed 's/^/    /' file.txt
```

### 5.3 awk —— 文本处理语言

`awk` 是一个完整的文本处理语言，最擅长**按列处理结构化数据**。

```bash
# 基本格式：awk '条件 {动作}' 文件

# 打印第 1 列和第 3 列（默认按空白字符分列）
awk '{print $1, $3}' data.txt

# 指定分隔符
awk -F: '{print $1, $7}' /etc/passwd         # 冒号分隔
awk -F',' '{print $2}' data.csv               # 逗号分隔

# 按条件筛选
awk '$3 > 100' data.txt                       # 第 3 列大于 100
awk '/error/ {print $0}' app.log              # 包含 error 的行

# 内置变量
awk '{print NR, $0}' file.txt                 # NR = 行号
awk '{print NF, $0}' file.txt                 # NF = 列数
awk '{print $NF}' file.txt                    # $NF = 最后一列

# 统计计算
awk '{sum+=$2} END {print "总和:", sum}' data.txt
awk '{sum+=$2} END {print "平均值:", sum/NR}' data.txt
```

**实战：分析 /etc/passwd**
```bash
# 列出所有用户名和 Shell
awk -F: '{print $1, $7}' /etc/passwd

# 找出 UID 大于 1000 的用户
awk -F: '$3 >= 1000 {print $1, $3}' /etc/passwd

# 统计使用 /bin/bash 的用户数
awk -F: '$7=="/bin/bash" {count++} END {print count}' /etc/passwd
```

**grep vs sed vs awk 选择指南**：

| 要做什么                 | 用哪个 |
| ------------------------ | ------ |
| 搜索包含某个词的行       | grep   |
| 替换文本                 | sed    |
| 按列提取/计算/格式化输出 | awk    |
| 复杂条件 + 数值运算      | awk    |

### 5.4 其他实用文本工具

#### sort —— 排序

```bash
sort file.txt               # 字典序升序
sort -n file.txt            # 数值序排序
sort -r file.txt            # 逆序
sort -u file.txt            # 排序 + 去重
sort -k 2 file.txt          # 按第 2 列排序
sort -t ',' -k 3 file.csv   # 逗号分隔，按第 3 列排序
```

#### uniq —— 去重

```bash
uniq file.txt               # 去除连续重复行
uniq -c file.txt            # 计数每行出现次数
uniq -d file.txt            # 只显示重复的行
sort file.txt | uniq -c     # 经典组合：先排序再去重并计数
```

> **注意**：`uniq` 只看**相邻行**。输入 `a\na\nb\na\n`（第 1 和第 4 行都是 a 但不相邻），`uniq` 会保留第 4 行的 a。因此通常 `sort | uniq` 组合使用。

#### wc —— 统计

```bash
wc file.txt                 # 输出：行数 词数 字节数 文件名
wc -l file.txt              # 只统计行数
wc -w file.txt              # 只统计词数
wc -c file.txt              # 只统计字节数
find . -name "*.py" | xargs wc -l   # 统计所有 Python 文件的总行数
```

#### cut —— 按列截取

```bash
cut -d: -f1 /etc/passwd         # 分号分隔，取第 1 列
cut -d: -f1,7 /etc/passwd       # 取第 1 和 7 列
cut -c 1-5 file.txt             # 取每行第 1~5 个字符
```

---

## 六、管道与重定向

> **学习目标**：理解 Linux 的 I/O 流模型，掌握管道和重定向的使用，能够串联多个命令完成复杂任务。

### 6.1 三个标准流

Linux 中每个进程启动时都有三个默认的 I/O 通道：

| 名称     | 编号 | 文件描述符 | 默认目标 |
| -------- | ---- | ---------- | -------- |
| 标准输入 | 0    | stdin      | 键盘     |
| 标准输出 | 1    | stdout     | 终端屏幕 |
| 标准错误 | 2    | stderr     | 终端屏幕 |

> **为什么要区分 stdout 和 stderr？** 这样你可以把正常输出保存到文件，同时仍然在屏幕上看到错误信息。

### 6.2 重定向

重定向就是**改变这些流的方向**。

```bash
# 输出重定向
command > file          # stdout → 文件（覆盖）
command >> file         # stdout → 文件（追加）

# 错误重定向
command 2> file         # stderr → 文件
command 2>> file        # stderr → 文件（追加）
command 2>/dev/null     # 丢弃错误信息（/dev/null 是黑洞设备）

# stdout 和 stderr 一体
command &> file         # stdout + stderr → 同一个文件（bash 4+）
command > file 2>&1     # 同上（兼容写法，老版本可用）

# 输入重定向
command < file          # 从文件读取输入
command << EOF          # Here Document：多行文本作为输入
line1
line2
EOF
command <<< "string"    # Here String：单行文本作为输入
```

**实战示例**：
```bash
# 编译项目，正常输出存到 build.log，错误打印到屏幕
make > build.log

# 跑后台服务，所有输出丢弃
nohup java -jar app.jar &> /dev/null &

# 统计代码量
wc -l < input.txt
```

### 6.3 管道

管道（Pipe）`|` 是 Unix 哲学的精髓——**小工具组合完成大任务**。它将前一个命令的 stdout 直接连接为后一个命令的 stdin。

```bash
command1 | command2 | command3
```

**实战示例**：

```bash
# 查找最大的 5 个文件
du -sh * | sort -rh | head -5

# 统计 error 日志中出现最多的关键词
grep "ERROR" app.log | awk '{print $5}' | sort | uniq -c | sort -rn | head -10

# 查找占用 8080 端口的进程并杀掉
ss -tlnp | grep ':8080' | awk '{print $NF}' | cut -d= -f2 | xargs kill

# 统计当前目录下所有 Python 文件的总行数
find . -name "*.py" | xargs wc -l | tail -1
```

> **管道 vs 重定向的本质区别**：管道是**命令到命令**的数据传递（内存中），重定向是**命令到文件**的数据写入（磁盘上）。

### 6.4 tee —— 一箭双雕

`tee` 将 stdin 的数据同时输出到文件和屏幕，像一个 T 型三通管。

```bash
# 运行程序的同时把日志写入文件并在屏幕上查看
python app.py 2>&1 | tee app.log

# 追加模式
echo "new config" | tee -a config.ini
```

### 6.5 xargs —— 将输入变成参数

有些命令（如 `rm`、`mkdir`）不接受管道输入作为操作对象，这时需要 `xargs` 把 stdin 转成命令行参数。

```bash
# find + xargs：删除 7 天前的日志
find /var/log -name "*.log" -mtime +7 | xargs rm -f

# -n：每次只传 N 个参数
echo "a b c d e" | xargs -n 1 echo     # 逐行输出每个字母

# -I：自定义占位符
find . -name "*.txt" | xargs -I {} cp {} /backup/{}

# -P：并行执行（加速批量操作）
find . -name "*.jpg" | xargs -P 4 -I {} convert {} -resize 800x {}

# -0：处理含空格/换行的文件名（配合 find -print0）
find . -name "*.log" -print0 | xargs -0 rm
```

> **关键区别**：
> ```bash
> # 管道：把 find 的文本输出送给 grep 作为输入
> find . -name "*.txt" | grep "report"
>
> # xargs：把 find 的结果作为参数拼到 rm 后面
> find . -name "*.txt" | xargs rm
> # 等价于：rm ./a.txt ./b.txt ./c.txt
> ```

---

## 七、压缩与归档

> **学习目标**：学会使用 `tar`、`gzip`、`zip` 等工具对文件进行打包和压缩。

### 7.1 归档 vs 压缩

- **归档**（Archive）：把多个文件合并成一个文件，不减小体积
- **压缩**（Compress）：用算法减少文件体积

`tar` 负责归档，`gzip`/`bzip2` 负责压缩。实际使用中通常先归档再压缩（一步完成）。

### 7.2 tar —— 几乎所有场景的首选

```bash
# 打包（不压缩）
tar -cvf archive.tar dir/

# 打包 + gzip 压缩（.tar.gz 或 .tgz）—— 最常用
tar -czvf archive.tar.gz dir/

# 打包 + bzip2 压缩（.tar.bz2）—— 更高压缩比但更慢
tar -cjvf archive.tar.bz2 dir/

# 打包 + xz 压缩（.tar.xz）—— 压缩比最高
tar -cJvf archive.tar.xz dir/

# 解压（tar 会自动检测压缩格式，一行搞定）
tar -xvf archive.tar.gz
tar -xvf archive.tar.bz2

# 不解压，只查看内容
tar -tvf archive.tar.gz

# 解压到指定目录
tar -xvf archive.tar.gz -C /target/path/
```

**选项速记**：

| 字母 | 含义     | 原文    |
| ---- | -------- | ------- |
| `c`  | 创建     | create  |
| `x`  | 解压     | extract |
| `t`  | 查看     | list    |
| `v`  | 显示过程 | verbose |
| `f`  | 指定文件 | file    |
| `z`  | gzip     | gzip    |
| `j`  | bzip2    | bzip2   |
| `J`  | xz       | xz      |

### 7.3 gzip / gunzip —— 单文件压缩

```bash
gzip file.txt               # → file.txt.gz（原文件被删除！）
gzip -k file.txt            # 保留原文件
gunzip file.txt.gz          # 解压
gzip -d file.txt.gz         # 同上（解压）
```

> `gzip` 只能压缩单个文件，要压缩目录必须配合 `tar`。

### 7.4 zip / unzip —— 跨平台兼容

```bash
zip -r archive.zip dir/             # 递归压缩目录
zip -r -e secret.zip dir/           # 加密压缩（会提示输密码）
unzip archive.zip                   # 解压
unzip -l archive.zip                # 只看不解
unzip archive.zip -d /target/       # 解压到指定目录
```

---

## 八、进程管理

> **学习目标**：理解进程的概念，掌握查看、监控、终止进程的方法，能管理前后台任务。

### 8.1 什么是进程

**程序**是磁盘上的静态文件，**进程**是程序被加载到内存中运行的一个实例。同一个程序可以启动多个进程（如多个终端窗口），每个进程有唯一的进程 ID（PID）。

### 8.2 查看进程

#### ps —— 进程快照

```bash
ps                  # 当前终端中运行的进程
ps aux              # BSD 格式：所有用户的所有进程（最常用）
ps -ef              # Unix 格式：所有进程（输出风格不同）
```

**`ps aux` 关键字段解读**：

| 字段    | 含义                                                 |
| ------- | ---------------------------------------------------- |
| USER    | 进程的运行用户                                       |
| PID     | 进程 ID（唯一标识）                                  |
| %CPU    | CPU 使用百分比                                       |
| %MEM    | 物理内存使用百分比                                   |
| VSZ     | 虚拟内存大小（KB），包含未实际驻留的部分             |
| RSS     | 实际驻留物理内存大小（KB）                           |
| STAT    | 状态：R=运行, S=睡眠, D=不可中断睡眠, Z=僵尸, T=停止 |
| START   | 启动时间                                             |
| TIME    | 累计占用 CPU 的时间                                  |
| COMMAND | 命令及参数                                           |

**常用查询**：
```bash
ps aux | grep nginx                     # 查找 nginx 相关进程
ps aux --sort=-%mem | head -10          # 内存占用前 10
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head   # 自定义列 + 按 CPU 排序
```

#### top —— 实时监控

```bash
top                 # 启动交互式进程监控界面
```

**常用交互命令**（在 top 运行中按）：

| 按键 | 功能                      |
| ---- | ------------------------- |
| `q`  | 退出                      |
| `P`  | 按 CPU 使用率排序（默认） |
| `M`  | 按内存使用率排序          |
| `1`  | 切换显示每个 CPU 核心     |
| `k`  | 输入 PID 杀死进程         |
| `u`  | 只显示指定用户的进程      |
| `c`  | 切换显示完整命令行        |
| `h`  | 帮助                      |

`top` 第一行摘要信息：
```
top - 14:30:15 up 30 days,  2:15,  3 users,  load average: 0.15, 0.10, 0.08
      │         │            │      │          │
      │         │            │      │          └── 过去 1/5/15 分钟的负载均值
      │         │            │      └── 登录用户数
      │         │            └── 空闲会话数
      │         └── 系统运行时间
      └── 当前时间
```

> **负载均值解读**：数值是等待 CPU 的进程平均数。单核 CPU 的负载 >1 表示需要排队，多核要除以核心数。比如 8 核机器负载 8 表示刚好满负荷。

#### htop —— 增强版 top

```bash
htop        # 彩色界面，支持鼠标点击、垂直/水平滚动、进程树视图
```

如果未安装：`sudo apt install htop`。

### 8.3 终止进程

```bash
kill PID                # 发送 SIGTERM（礼貌地请求进程自行退出）
kill -9 PID             # 发送 SIGKILL（强制立即终止，进程无法拒绝）
kill -15 PID            # 同上（SIGTERM 的编号，默认值）
kill -l                 # 列出所有信号
```

**常用信号表**：

| 编号 | 名称    | 含义                         | 触发方式    |
| ---- | ------- | ---------------------------- | ----------- |
| 1    | SIGHUP  | 挂起（常用于让进程重读配置） | 终端断开    |
| 2    | SIGINT  | 中断                         | `Ctrl+C`    |
| 9    | SIGKILL | 强制杀死（内核级，无法捕获） | `kill -9`   |
| 15   | SIGTERM | 终止（默认，可被程序捕获）   | `kill`      |
| 19   | SIGSTOP | 暂停                         | `Ctrl+Z`    |
| 18   | SIGCONT | 继续运行                     | `bg` / `fg` |

> **SIGTERM vs SIGKILL**：`kill`（SIGTERM）给进程一个清理资源、关闭连接的机会；`kill -9`（SIGKILL）直接枪毙，可能导致数据丢失。**始终先尝试 `kill`，不行再用 `kill -9`**。

```bash
killall firefox         # 按进程名结束所有匹配的进程
pkill -f "python app"   # 按命令行模式匹配并结束
```

### 8.4 前台与后台

Linux 终端同一时刻只能有一个**前台**任务（接收键盘输入）。其他任务可以放到**后台**运行。

```bash
command &               # 在命令末尾加 &，放到后台运行
Ctrl+Z                  # 暂停当前前台任务
jobs                    # 查看所有后台任务
fg %1                   # 将 1 号任务调回前台
bg %1                   # 让 1 号任务在后台继续运行
```

```bash
# 🛡️ 防断线：即使退出终端也不终止
nohup long_running_job &
# 输出会被重定向到 nohup.out

# 更现代的做法（Systemd 系统）
systemctl start myservice
```

---

## 九、用户与组管理

> **学习目标**：理解 Linux 多用户模型，掌握用户/组的创建、删除及权限分配。

### 9.1 为什么是多用户

Linux 从诞生之初就是多用户系统——一台服务器上可能同时有几十个开发者在工作。操作系统需要严格隔离每个人的文件、进程和资源。

### 9.2 用户管理命令

```bash
# 添加用户
sudo useradd -m alice              # -m = 自动创建家目录 /home/alice
sudo useradd -m -s /bin/bash bob   # -s = 指定 Shell
sudo passwd alice                  # 设置/修改密码

# 查看用户信息
id alice                           # uid、gid、所属组
whoami                             # 我是谁
who                                # 当前谁在登录
w                                  # 更详细：谁在干什么

# 切换用户
su - alice                         # 切换到 alice（- 表示重新加载环境）
sudo command                       # 以 root 身份执行此命令
sudo -i                            # 切换到 root 用户

# 修改用户
sudo usermod -aG docker alice      # 将 alice 加入 docker 组（-a 追加，不用 -a 会覆盖！）
sudo usermod -s /bin/zsh alice     # 修改 Shell

# 删除用户
sudo userdel alice                 # 只删用户
sudo userdel -r alice              # 删用户 + 家目录 + 邮件
```

### 9.3 组管理

```bash
sudo groupadd developers           # 创建组
sudo groupdel developers           # 删除组
groups alice                       # 查看 alice 属于哪些组
```

### 9.4 关键系统文件

| 文件           | 格式简介                                 | 安全    |
| -------------- | ---------------------------------------- | ------- |
| `/etc/passwd`  | `用户名:x:UID:GID:描述:家目录:Shell`     | 公开    |
| `/etc/shadow`  | `用户名:加密密码:上次修改:最短:最长:...` | 仅 root |
| `/etc/group`   | `组名:x:GID:成员列表`                    | 公开    |
| `/etc/sudoers` | sudo 权限配置（用 `visudo` 编辑）        | 仅 root |

---

## 十、磁盘与存储管理

> **学习目标**：掌握磁盘空间监控、挂载管理、分区查看等基础运维技能。

### 10.1 查看磁盘使用

```bash
df                  # 所有挂载的磁盘分区信息
df -h               # 人类可读（自动选 G/M/K 单位）
df -T               # 显示文件系统类型（ext4/xfs/btrfs等）
df -i               # 查看 inode 使用（文件数超限但磁盘有空也会报 "No space"）

du -sh dir/         # 目录占用总大小（-s=汇总，-h=人类可读）
du -h --max-depth=1 # 查看当前目录及一级子目录各自大小
du -sh * | sort -rh | head -10   # 当前目录下最大的 10 项
```

> **df vs du 差异排查**：`df` 显示磁盘满了但 `du` 显示没多少文件？ 可能是某个进程还持有已删除文件的句柄，空间没释放。用 `lsof | grep deleted` 查找并重启该进程。

### 10.2 挂载与卸载

```bash
mount                       # 查看当前所有挂载
mount /dev/sdb1 /mnt/usb    # 挂载设备
umount /mnt/usb             # 卸载
umount -l /mnt/usb          # 强制卸载（设备忙时）
```

### 10.3 块设备信息

```bash
lsblk               # 树形显示所有块设备（磁盘、分区、挂载点）
lsblk -f            # 含文件系统类型和 UUID
fdisk -l            # 详细的分区表信息
```

---

## 十一、网络操作

> **学习目标**：掌握网络诊断、HTTP 请求、文件下载和端口查看等常用网络命令。

### 11.1 网络连通性诊断

```bash
ping www.baidu.com                  # 测试是否通（Ctrl+C 停止）
ping -c 4 www.baidu.com             # 只发 4 个包
ping -i 0.2 www.baidu.com           # 发包间隔 0.2 秒（需 root）

# 路由追踪
traceroute www.baidu.com            # 查看经过的每一跳路由

# DNS 解析
nslookup www.baidu.com              # 查询 DNS 记录
dig www.baidu.com                   # 更详细（推荐）
dig +short www.baidu.com            # 只输出 IP
```

### 11.2 HTTP 请求 —— curl

`curl` 是命令行下的 HTTP 客户端，支持几乎所有网络协议。

```bash
curl https://api.example.com/data               # GET 请求
curl -o file.html https://example.com           # 下载保存为指定文件名
curl -O https://example.com/file.tar.gz         # 按原文件名保存
curl -I https://example.com                     # 只显示 HTTP 响应头
curl -L https://bit.ly/xxx                      # 跟随重定向
curl -v https://example.com                     # 显示完整请求/响应过程（调试必用）

# POST 请求
curl -X POST -d "name=alice&age=25" https://api.example.com/users
curl -X POST -H "Content-Type: application/json" \
     -d '{"name":"alice","age":25}' https://api.example.com/users

# 认证
curl -u username:password https://api.example.com
curl -H "Authorization: Bearer token123" https://api.example.com

# 忽略证书（测试环境）
curl -k https://self-signed.example.com
```

### 11.3 文件下载 —— wget

```bash
wget https://example.com/file.tar.gz            # 下载
wget -O custom_name.tar.gz https://...          # 指定保存名
wget -c https://example.com/large.iso           # 断点续传
wget -b https://example.com/large.iso           # 后台下载
```

### 11.4 查看网络状态

```bash
# ss —— 查看 Socket（现代替代 netstat）
ss -tlnp                    # TCP 监听中的端口（最常用）
ss -ulnp                    # UDP 监听
ss -an                      # 所有连接
ss -s                       # 统计摘要

# 查看 IP 地址
ip addr                     # 同 ip a
ip addr show eth0           # 指定网卡
hostname -I                 # 只看 IP（多个网卡全显示）

# 旧命令对照
ifconfig                    # → ip addr
netstat -tlnp               # → ss -tlnp
route -n                    # → ip route
```

**`ss -tlnp` 输出解读**：
```
State    Recv-Q   Send-Q   Local Address:Port   Peer Address:Port   Process
LISTEN   0        128      0.0.0.0:80           0.0.0.0:*           nginx
         │        │        │                    │                   │
         │        │        │                    └── 远程地址（* = 任意）
         │        │        └── 本地监听地址和端口
         │        └── 发送队列（待发送数据）
         └── 接收队列（待处理连接）
```

---

## 十二、软件包管理

> **学习目标**：掌握不同发行版的包管理命令，能够安装、更新、卸载软件。

### 12.1 为什么需要包管理器

手动编译安装软件会面临依赖地狱（dependency hell）——A 依赖 B v1.2，C 依赖 B v1.5，两者不兼容。包管理器自动解决依赖关系、下载二进制包、管理版本和更新。

### 12.2 Debian/Ubuntu 系 —— apt

```bash
sudo apt update                      # 刷新软件源列表（安装任何包之前先做！）
sudo apt upgrade                     # 升级所有已安装的包
sudo apt install nginx               # 安装
sudo apt remove nginx                # 卸载（保留配置文件）
sudo apt purge nginx                 # 彻底卸载（含配置文件）
sudo apt autoremove                  # 清理不再需要的依赖
apt search keyword                   # 搜索
apt show nginx                       # 查看详情
apt list --installed                 # 列出已安装
apt list --upgradable                # 列出可升级的
```

**`/etc/apt/sources.list`**：软件源配置文件，决定了 `apt` 从哪里下载软件包。国内用户通常替换为清华、阿里等镜像源以加速。

### 12.3 RHEL/CentOS 系 —— yum / dnf

```bash
# yum（CentOS 7 / RHEL 7）
sudo yum install nginx
sudo yum remove nginx
sudo yum update
sudo yum search keyword

# dnf（Fedora / RHEL 8+ / CentOS 8+，yum 的现代替代）
sudo dnf install nginx
sudo dnf remove nginx
sudo dnf update
sudo dnf search keyword
```

### 12.4 Arch Linux —— pacman

```bash
sudo pacman -S nginx         # 安装
sudo pacman -R nginx         # 卸载
sudo pacman -Syu             # 全系统更新
sudo pacman -Ss keyword      # 搜索
```

---

## 十三、Shell 脚本编程

> **学习目标**：掌握 Shell 脚本的基本语法，能编写自动化脚本来提高工作效率。

### 13.1 第一个 Shell 脚本

```bash
#!/bin/bash
# 上面这行叫 shebang，告诉系统用哪个解释器执行此脚本

echo "Hello, World!"
echo "当前日期：$(date)"
echo "当前用户：$(whoami)"
```

保存为 `hello.sh`，然后：
```bash
chmod +x hello.sh       # 添加执行权限
./hello.sh              # 执行
```

### 13.2 变量

```bash
#!/bin/bash
# 定义变量：等号两边决不能有空格！
name="Alice"
age=25
readonly PI=3.14159         # 只读变量

# 使用变量：$变量名 或 ${变量名}
echo "Name: $name"
echo "Age: ${age}"          # {} 可以明确变量边界
echo "File: ${name}_report.txt"   # 如果不加 {}，系统会找 $name_report 变量

# 命令替换：将命令的输出赋给变量
current_date=$(date +%Y-%m-%d)
file_count=$(ls | wc -l)

# 特殊变量（由系统自动设置）
echo "脚本名：$0"
echo "第1个参数：$1"
echo "第2个参数：$2"
echo "参数总数：$#"
echo "所有参数（独立）：$@"
echo "所有参数（一个字符串）：$*"
echo "上一条命令的退出码：$?"
echo "当前进程 PID：$$"
```

**退出码的含义**：`0` 表示成功，`非0`（1-255）表示失败。每个命令执行后都会设置 `$?`。

### 13.3 条件判断

```bash
#!/bin/bash
if [ "$1" = "hello" ]; then
    echo "你说了 hello！"
elif [ "$1" = "bye" ]; then
    echo "再见！"
else
    echo "你说的是：$1"
fi
```

**文件测试**：
```bash
[ -f file ]     # 是普通文件吗？
[ -d dir ]      # 是目录吗？
[ -e path ]     # 存在吗（文件或目录都行）？
[ -r file ]     # 可读吗？
[ -w file ]     # 可写吗？
[ -x file ]     # 可执行吗？
[ -s file ]     # 非空文件吗？
[ -L file ]     # 是符号链接吗？
```

**字符串测试**：
```bash
[ -z "$str" ]           # 长度为 0 吗？
[ -n "$str" ]           # 长度不为 0 吗？
[ "$a" = "$b" ]         # 相等吗？
[ "$a" != "$b" ]        # 不等吗？
```

**数字测试**：
```bash
[ $a -eq $b ]   # equal（等于）
[ $a -ne $b ]   # not equal
[ $a -gt $b ]   # greater than
[ $a -lt $b ]   # less than
[ $a -ge $b ]   # greater or equal
[ $a -le $b ]   # less or equal
```

**逻辑运算**：
```bash
[ condition1 ] && [ condition2 ]        # 与（and）
[ condition1 ] || [ condition2 ]        # 或（or）
[ ! condition ]                         # 非（not）
```

> **`[` 不是语法标记，它是一个命令！** `/usr/bin/[` 是一个真实存在的程序。因此 `[` 后面的每个元素之间都必须有空格。——`if [$a=1]` 是错的，`if [ $a = 1 ]` 才是对的。

### 13.4 循环

```bash
# for 循环
for i in 1 2 3 4 5; do
    echo "数字: $i"
done

for i in {1..100}; do          # 范围
    echo "$i"
done

for file in *.txt; do          # 遍历文件
    echo "处理: $file"
done

# C 风格 for 循环
for (( i=1; i<=10; i++ )); do
    echo "$i"
done

# while 循环
count=1
while [ $count -le 10 ]; do
    echo "Count: $count"
    ((count++))
done

# 读取文件每一行
while IFS= read -r line; do
    echo "行: $line"
done < input.txt

# until 循环（条件为假时持续执行）
until [ -f /tmp/ready ]; do
    echo "等待 /tmp/ready 文件..."
    sleep 1
done
```

### 13.5 函数

```bash
#!/bin/bash
# 函数定义
greet() {
    local name="$1"                         # local = 局部变量，只在函数内可见
    echo "Hello, ${name}!"
    return 0                                # 返回值 0-255
}

# 函数调用
greet "Alice"                               # 输出：Hello, Alice!
greet "Bob"                                 # 输出：Hello, Bob!
echo "函数返回值：$?"                       # 输出：函数返回值：0
```

### 13.6 case 分支

```bash
#!/bin/bash
case "$1" in
    start)
        echo "启动服务..."
        ;;
    stop)
        echo "停止服务..."
        ;;
    restart)
        echo "重启服务..."
        ;;
    status)
        echo "服务状态：运行中"
        ;;
    *)
        echo "用法: $0 {start|stop|restart|status}"
        exit 1
        ;;
esac
```

### 13.7 实用脚本示例

**示例 1：备份脚本**
```bash
#!/bin/bash
BACKUP_DIR="/backup/$(date +%Y%m%d)"
SOURCE_DIR="/var/www/html"

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/backup.tar.gz" "$SOURCE_DIR"

if [ $? -eq 0 ]; then
    echo "✅ 备份成功：$BACKUP_DIR/backup.tar.gz"
else
    echo "❌ 备份失败！"
    exit 1
fi

# 删除 7 天前的旧备份
find /backup -type d -mtime +7 -exec rm -rf {} \;
echo "已清理过期备份"
```

**示例 2：日志监控**
```bash
#!/bin/bash
LOG_FILE="/var/log/app.log"
KEYWORDS="ERROR|FATAL|CRITICAL"

tail -f "$LOG_FILE" | while read line; do
    if echo "$line" | grep -qE "$KEYWORDS"; then
        echo "⚠️  [$(date '+%H:%M:%S')] 发现问题：$line"
        # 可以在这里加发送告警的逻辑
    fi
done
```

---

## 十四、终端效率提升

> **学习目标**：掌握快捷键和技巧，大幅提升命令行操作效率。

### 14.1 常用快捷键（Emacs 风格）

| 快捷键       | 功能                      |
| ------------ | ------------------------- |
| `Ctrl+A`     | 光标移到行首              |
| `Ctrl+E`     | 光标移到行尾              |
| `Ctrl+U`     | 删除光标之前的所有内容    |
| `Ctrl+K`     | 删除光标之后的所有内容    |
| `Ctrl+W`     | 删除前一个单词            |
| `Ctrl+L`     | 清屏（同 `clear`）        |
| `Ctrl+C`     | 中断当前运行的程序        |
| `Ctrl+D`     | 发送 EOF（退出 Shell）    |
| `Ctrl+Z`     | 暂停当前程序（`fg` 恢复） |
| `Ctrl+R`     | 🔥 反向搜索历史命令        |
| `Ctrl+P`/`N` | 上一条 / 下一条历史命令   |
| `↑` / `↓`    | 同上（方向键版）          |
| `Tab`        | 自动补全命令/文件名/路径  |

### 14.2 历史命令技巧

```bash
history                 # 查看全部历史
history | grep git      # 搜索历史
!123                    # 执行历史编号 123 的命令
!!                      # 执行上一条命令（sudo !! 是常用组合）
!$                      # 引用上一条命令的最后一个参数
!*                      # 引用上一条命令的全部参数
!git                    # 执行最近一条以 git 开头的命令
```

### 14.3 命令别名

```bash
alias                   # 查看所有别名
alias ll='ls -alF'      # 创建临别别名（仅当前会话）
alias rm='rm -i'        # 安全 rm
alias please='sudo $(history -p !!)'  # 忘敲 sudo 时的补救

unalias ll              # 删除别名
```

> 永久别名：将 alias 定义写入 `~/.bashrc` 或 `~/.bash_aliases`，然后 `source ~/.bashrc` 生效。

### 14.4 获取帮助

```bash
man ls                  # 详细手册（q 退出，/ 搜索）
man -k keyword          # 按关键词搜索手册
ls --help               # 简要帮助（大多数 GNU 工具支持）
info ls                 # 更详细（Texinfo 格式）
whatis ls               # 一行简介
tldr ls                 # 🔥 社区维护的实用示例（需安装 tldr）
```

---

## 附录 A：常用命令速查

| 分类       | 命令                                               |
| ---------- | -------------------------------------------------- |
| 文件操作   | `ls` `cd` `pwd` `mkdir` `rm` `cp` `mv` `touch`     |
| 文件查看   | `cat` `less` `head` `tail`                         |
| 权限管理   | `chmod` `chown` `chgrp`                            |
| 文件查找   | `find` `locate` `which` `whereis`                  |
| 文本处理   | `grep` `sed` `awk` `sort` `uniq` `wc` `cut`        |
| 压缩归档   | `tar` `gzip` `gunzip` `zip` `unzip`                |
| 进程管理   | `ps` `top` `htop` `kill` `jobs` `fg` `bg`          |
| 用户管理   | `useradd` `usermod` `userdel` `passwd` `su` `sudo` |
| 磁盘管理   | `df` `du` `mount` `umount` `lsblk`                 |
| 网络操作   | `ping` `curl` `wget` `ss` `ip`                     |
| 系统信息   | `uname` `hostname` `uptime` `date` `free`          |
| 包管理     | `apt` `yum` `dnf` `pacman`                         |
| 管道重定向 | `\|` `>` `>>` `<` `2>` `&>` `tee` `xargs`          |

## 附录 B：进一步学习

1. 阅读 `man bash` —— Bash 的完整参考手册
2. [Bash 脚本教程](https://www.gnu.org/software/bash/manual/)
3. [ExplainShell.com](https://explainshell.com/) —— 粘贴命令即可看到逐部分解释
4. [ShellCheck](https://www.shellcheck.net/) —— 检查脚本中的常见错误
5. 深入学习正则表达式（`man 7 regex`）
6. 学习 systemd 服务管理（`systemctl`）
