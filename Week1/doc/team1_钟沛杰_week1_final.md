# Week1 实验报告

## 1. 实验任务

本周实验任务主要包括：

1. 完成 **Windows 11 + Ubuntu 20.04 双系统安装**，通过 GRUB 启动菜单在 Windows 与 Ubuntu 之间切换。
2. 在 **Ubuntu** 下安装并配置 **VSCode**，安装 C++ 相关插件，完成 C++ Hello World 程序的编写、编译与运行。
3. 完成 **Ubuntu** 基础配置，包括换源、安装常用工具 `git`、`vim`、`curl`、`build-essential` 等。
4. 学习并实践 **Git** 基础操作：`init`、`config`、`add`、`commit`、`branch`、`remote`、`push`。
5. 学习使用 **Markdown** 编写实验报告，掌握 **标题** 、 **粗体** 、 **代码块** 、 **图片** 、 **列表**等基本语法。

实验环境说明：

- 操作系统：**Windows 11 + Ubuntu 20.04 LTS**
- 开发工具：**VSCode**
- 编译环境：**g++ / build-essential**
- 版本管理：**Git** + **GitHub**
- 报告格式：**Markdown**

## 2. 实现过程

### 2.1 Windows 11 + Ubuntu 20.04 双系统安装

#### 2.1.1 安装前准备

1. 备份 Windows 中的重要数据，避免分区操作导致数据丢失。
2. 准备一个容量不小于 **8 GB** 的 U 盘，用于制作 Ubuntu 20.04 启动盘。
3. 下载 **Ubuntu 20.04 ISO** 镜像，并使用 **Rufus** 或 **Ventoy** 制作启动盘。
4. 在 Windows 中关闭 **“快速启动”**，并根据需要确认 **BitLocker** 状态。
5. 在 BIOS 中关闭安全启动选项，必要时可以删除 **安全密钥** 以清空缓存问题。
6. 使用 Windows 磁盘管理压缩出 **未分配空间**，用于安装 Ubuntu。

![2.1.1.1](../imgs/2_1_1_1.png)

#### 2.1.2 BIOS 设置与启动

重启电脑进入 BIOS，进行以下设置：

- 启动模式设置为 **UEFI**；
- 根据安装需要设置 **Secure Boot**；
- 将 U 盘调整到 **启动顺序前列** ；
- 保存设置并从 Ubuntu 启动盘启动。

![2.1.2.1](../imgs/2_1_2_1.jpg)

#### 2.1.3 Ubuntu 手动分区

进入 Ubuntu 安装界面后，选择 **“手动分区”** 或 **“Something else”**，主要分区如下：

- **EFI 分区**：约 512 MB～1 GB，类型为 EFI System Partition；
- **SWAP 分区**：根据内存大小设置，例如 8 GB～16 GB；
- **EXT4 根分区 `/`**：使用剩余空间，挂载点为 `/`。

分区完成后继续安装，设置用户名、密码和时区，等待安装完成并重启。

#### 2.1.4 GRUB 启动菜单与系统切换

安装完成后重启，出现 **GRUB** 启动菜单，可选择进入 **Ubuntu** 或 **Windows 11**。

![2.1.4.1](../imgs/2_1_4_1.jpg)

![2.1.4.2](../imgs/2_1_4_2.png)

### 2.2 Ubuntu 基础配置

#### 2.2.1 换源

为提高软件下载速度，将 Ubuntu 软件源更换为中科大或清华源。建议修改前先备份原文件：

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo vim /etc/apt/sources.list
```

![2.2.1.1](../imgs/2_2_1_1.png)

![2.2.1.2](../imgs/2_2_1_2.png)

替换镜像源后执行：

```bash
sudo apt update
sudo apt upgrade -y
```

#### 2.2.2 安装常用工具

执行以下命令安装常用开发工具：

```bash
sudo apt install -y git vim curl build-essential
```

安装完成后检查版本：

```bash
git --version
g++ --version
```

### 2.3 VSCode 安装与 C++ 环境配置

#### 2.3.1 安装 VSCode

在 Ubuntu 中安装 **VSCode** ，可使用官方 `deb` 包或 **软件商店** 安装。安装完成后打开 VSCode。

#### 2.3.2 安装 C++ 插件

在 **VSCode** 扩展商店中安装 **C/C++** 插件；

![2.3.2.1](../imgs/2_3_2_1.png)

#### 2.3.3 编写并运行 C++ Hello World

新建文件 `HelloWorld.cpp`，输入以下代码：

```bash
#include <iostream>

int main() {
    std::cout << "Hello World!" << std::endl;
    return 0;
}
```

在终端中编译并运行，运行结果应输出：

```bash
Hello World!
```

![2.3.3.1](../imgs/2_3_2_2.png)

### 2.4 Git 基础操作

#### 2.4.1 配置 Git 用户信息

```bash
git config --global user.name "yourname"
git config --global user.email "your@email.com"
```

检查配置：

```bash
git config --global --list
```

#### 2.4.2 初始化仓库并提交

```bash
git init
git add .
git commit -m "week1 submit"
```

#### 2.4.3 关联远程仓库并推送

```bash
git branch -M main
git remote add origin https://github.com/xxx/xxx.git
git push -u origin main
```

### 2.5 Markdown 报告编写

使用 **Markdown** 编写，要注意使用以下语法：
- 标题：#、##、###；
- 粗体：**...**；
- 代码块：使用 **三个反引号** ` ``` ` 首尾闭合；
- 图片：使用 **`![说明](图片路径)`**；

## 3.问题与解决方法

### 3.1  Ubuntu 20.04 双系统安装重启后黑屏闪烁问题

#### 3.1.1 问题分析

如果能够成功进入 **Ubuntu 预览界面** 并安装，说明启动盘卷的镜像文件没有损坏情况并能正常运行。由于 **20.04 版本** 为最旧版本且缺少补丁，推测问题可能出现在 **显卡驱动** 与 **内核** 不兼容。需要尝试对原有 **显卡驱动** 进行卸载，随后安装适配驱动软件。
以下是对 **NVIDIA驱动** 问题进行的解决方案：

#### 3.1.2 解决方案

##### 3.1.2.1 通过 Recovery Mode 进入系统

无论哪种显卡，黑屏后通常无法进入图形界面，需要先从 **“恢复模式”** 获得操作权限。
1. 重启电脑，在 BIOS Logo 消失后按住 Shift（UEFI 机器可尝试连续点按 Esc），调出 **GRUB** 菜单。
2. 选择 **“Advanced options for Ubuntu”** ，然后选择内核版本带 **“(recovery mode)”** 的选项。
3. 在恢复菜单中，选择 **“root”（Drop to root shell prompt）** ，按回车进入命令行。如果提示需要按键，直接按回车进入 `shell`。此时文件系统可能是只读的，建议先执行：

```bash
mount -o remount,rw /
```

让根分区可写，方便后续修改配置。

##### 3.1.2.2 NVIDIA 独立显卡驱动的修复步骤

**NVIDIA** 黑屏的根源通常是驱动版本与内核不匹配，或 **Nouveau** 开源驱动与专有驱动冲突，需要先彻底清理，再重新安装。

1. 彻底卸载所有残留的 **NVIDIA 驱动**

在 `root shell` 中执行，注意使用 `--purge` 同时删除配置文件：

```bash
apt remove --purge '^nvidia-.*'
apt autoremove
apt autoclean
```

如果之前是手动下载 `.run` 文件安装的，还需要额外执行 `nvidia-uninstall` 来清除。卸载后可以运行 `dpkg --list | grep nvidia-` 检查是否还有残留包。

2. 检查并处理 **Nouveau** 的禁用状态

NVIDIA 专有驱动要求 Nouveau 必须被禁用，但如果禁用不彻底（例如黑名单文件写了但 `initramfs` 没更新），也会导致黑屏。先检查黑名单配置：

```bash
grep -r "nouveau" /etc/modprobe.d/
```

如果看到 `blacklist nouveau` 和 `options nouveau modeset=0`，说明 Nouveau 已被禁用，这通常是正常状态，保留即可。
如果看不到任何输出，说明 Nouveau 没有被禁用，可以手动创建黑名单文件：

```bash
echo -e "blacklist nouveau\noptions nouveau modeset=0" > /etc/modprobe.d/blacklist-nouveau.conf
```

无论哪种情况，修改后都必须更新 `initramfs`，否则配置不会在下次启动时生效：

```bash
update-initramfs -u
```

3. 重新安装 **NVIDIA** 专有驱动

推荐使用 `Ubuntu` 官方仓库的 “附加驱动” 或 `ubuntu-drivers` 工具，它会自动选择与当前内核匹配的驱动版本，比手动下载 `.run` 文件稳定得多。

```bash
apt update
apt install ubuntu-drivers-common
ubuntu-drivers autoinstall
```

### 3.2 无线驱动掉载问题

#### 3.2.1 问题分析

由于 `Ubuntu 20.04` 内载内核版本过旧，会出现无法识别无线网络驱动的问题。
因此需要对内核进行升级来适配无线驱动。

#### 3.2.2 解决方案

准备以下设备：

- 设配 **网络适配器** 的 **移动端设备**；
- 适配 **主机** 和 **移动端 **的 **合规数据线**；

1. 首先使 **移动端设备** 处于 **网络连接状态** 并打开 **个人热点** 或 **USB共享功能**，随后使用移动端设备与主机用数据线连接，在主机系统界面查看网络 **有线设置** 进行网络连接。
2. 然后根据下列文档链接进行内核更新和网络驱动更新。
3. 完成后重启主机，更新配置。

参考文献：
https://zhuanlan.zhihu.com/p/16617931696无线网络内核问题

## 4.总结与心得

本周实验任务进行了对 `Ubuntu 20.04` 版本的系统安装和后续软件配置，并解决一系列相关启动和运行问题，用于后续的备份与处理。
通过本次实验任务了解系统安装及其磁盘分配的操作，以及通过解决过旧版本与新驱动引发的问题，提升自主查询资料和问题解析的解决能力。