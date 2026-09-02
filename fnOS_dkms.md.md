# 飞牛 OS（fnOS）ARM64 镜像修改与 DKMS 驱动植入操作指导书

---

## 1. 概述与适用场景

* **目标镜像类型**：飞牛 OS（fnOS）ARM64 架构完整磁盘镜像（`.img`，基于 GPT 分区表，如 NanoPC-T6 / RK3588）。
* **操作宿主机**：x86_64 Linux 系统（如 Ubuntu 24.04/22.04）。
* **核心目标**：在 x86_64 宿主机上通过 QEMU 模拟与 `chroot` 技术，挂载 ARM64 根文件系统，植入指定的 Git 分支驱动源码（`G98_DSA`），在镜像内部完成 `yt921x` 与 `tag_yt921x` 双模块的 DKMS 构建与系统固化。

---

## 2. 前期准备（宿主机环境）

在 x86_64 宿主机上安装跨架构二进制模拟工具与必要工具链：

```bash
sudo apt update
sudo apt install -y qemu-user-static binfmt-support rsync git
```

---

## 3. 挂载镜像（Mount）

### 3.1 探测并建立分区回环设备

由于 `.img` 是包含 GPT 分区表的整盘镜像，需通过 `losetup -Pf` 自动识别并建立分区映射：

```bash
# 将镜像映射为 loop 设备（替换为实际镜像文件路径）
sudo losetup -Pf /path-to-fnos.img

# 查看映射的 loop 设备名称及分区
lsblk | grep loop
```
> **说明**：通常生成形如 `/dev/loop0` 的设备。其中：
> * `loop0p1`：`/boot` 引导分区（约 370MB）
> * `loop0p2`：`/` 根文件系统分区（rootfs，约 3.2GB）

---

### 3.2 挂载文件系统

```bash
# 创建工作挂载点
mkdir -p ~/fnos_work/target_root

# 1. 挂载 rootfs (第 2 分区)
sudo mount /dev/loop0p2 ~/fnos_work/target_root/

# 2. 挂载 /boot (第 1 分区)
sudo mount /dev/loop0p1 ~/fnos_work/target_root/boot/
```

---

### 3.3 注入 QEMU 模拟器并绑定虚拟文件系统

```bash
# 复制 x86->ARM64 指令转换模拟器到目标根系统
sudo cp /usr/bin/qemu-aarch64-static ~/fnos_work/target_root/usr/bin/

# 挂载宿主机虚拟文件系统到 chroot 目录
sudo mount --bind /dev ~/fnos_work/target_root/dev
sudo mount --bind /proc ~/fnos_work/target_root/proc
sudo mount --bind /sys ~/fnos_work/target_root/sys
sudo mount --bind /run ~/fnos_work/target_root/run
```

---

## 4. 植入源码与修改系统（Modify）

### 4.1 植入设备树

~~将适配好的dtb文件覆盖至boot分区指定文件夹下：~~

```bash
#sudo cp /mnt/armbian/armbian/cache/sources/linux-kernel-worktree/6.18__rockchip64__arm64/arch/arm64/boot/dts/rockchip/rk3588-G98.dtb  boot/dtb/rockchip/rk3588-nanopc-t6.dtb
```

1. 植入独立命名的 DTB 文件（避免内核更新钩子覆盖）：
```bash
sudo cp /mnt/armbian/armbian/cache/sources/linux-kernel-worktree/6.18__rockchip64__arm64/arch/arm64/boot/dts/rockchip/rk3588-G98.dtb ~/fnos_work/target_root/boot/dtb/rockchip/rk3588-G98.dtb
```

2. 修改 `fnEnv.txt` 引导配置文件，在文件末尾增加fdtfile，指定加载自定义设备树：
```bash
echo "fdtfile=rockchip/rk3588-G98.dtb" | sudo tee -a ~/fnos_work/target_root/boot/fnEnv.txt
```

 按此方案修改后，即使系统执行 OTA 升级或内核升级触发 `10-sync-dtb`，系统依然会从 `/boot/fnEnv.txt` 读取 `fdtfile=rockchip/rk3588-G98.dtb`，不会跳回至使用原始设备树。

---

### 4.2 植入指定分支驱动源码

将源码仓库中 `G98_DSA` 分支的代码导出并植入目标系统的 `/usr/src/` 目录下：

```bash
# 创建 DKMS 源码规范目录（命名格式：<包名>-<版本号>）
sudo mkdir -p ~/fnos_work/target_root/usr/src/yt921x-0.001.00

# 从github提取 G98_DSA 分支代码文件（不携带庞大的 git 元数据）
sudo git clone --single-branch -b G98_DSA --depth 1 https://github.com/spdffxyp/yt_sdk ~/fnos_work/target_root/usr/src/yt921x-0.001.00/

# 创建 DKMS 源码规范目录（命名格式：<包名>-<版本号>）
sudo mkdir -p ~/fnos_work/target_root/usr/src/r8125-9.018.00

# 从github提取 G98 分支代码文件（不携带庞大的 git 元数据）
sudo git clone --single-branch -b G98 --depth 1 https://github.com/spdffxyp/realtek-r8125-dkms ~/fnos_work/target_root/usr/src/r8125-9.018.00/
```

> **注意（RTNL 锁修复）**：请确保 `yt921x` 源码中 `yt921x_dsa_port_setup` 函数在调用 `netdev_update_features(dev)` 及修改 `wanted_features` 前后已包含 `rtnl_lock()` 和 `rtnl_unlock()`，以消除内核 `RTNL: assertion failed` 刷屏警告。

---

### 4.3 chroot 进入目标 ARM64 系统

```bash
sudo chroot ~/fnos_work/target_root /bin/bash
```

---

### 4.4 网络配置与 DKMS 安装（在 chroot 环境下运行）

```bash
# 1. 临时配置 DNS 确保 chroot 内可正常联网
echo "nameserver 223.5.5.5" > /etc/resolv.conf
echo "nameserver 8.8.8.8" >> /etc/resolv.conf

# 2. 安装 dkms 软件包
apt update
apt install -y dkms
```

---

### 4.5 编译、安装驱动与更新 initramfs（在 chroot 环境下运行）

```bash
# 1. 获取目标 ARM 内核版本（例如 6.18.18.c951-trim）
KERNEL_VER=$(ls /lib/modules | sort -V | tail -n 1)
echo "Target Kernel: $KERNEL_VER"

# 2. 注册、构建并安装 DKMS 模块
dkms add -m yt921x -v 0.001.00
dkms build -m yt921x -v 0.001.00 -k $KERNEL_VER
dkms install -m yt921x -v 0.001.00 -k $KERNEL_VER --force

dkms add -m r8125 -v 9.018.00
dkms build -m r8125 -v 9.018.00 -k $KERNEL_VER
dkms install -m r8125 -v 9.018.00 -k $KERNEL_VER --force
# 3. 更新 initramfs，确保开机阶段即可加载驱动
update-initramfs -u -k all
```

---

### 4.6 验证构建结果（在 chroot 环境下运行）

```bash
# 查看 DKMS 状态
dkms status

# 检查内核模块是否已正确安装到 updates 目录
modinfo -k $KERNEL_VER yt921x
modinfo -k $KERNEL_VER tag_yt921x
modinfo -k $KERNEL_VER r8169
```
> **预期**：`dkms status` 显示 `installed`，`modinfo` 能够打印出模块的详细签名与依赖信息。

---

### 4.7 固化 fnOS OTA 升级全自动构建体系（在 chroot 环境下运行）

由于 fnOS 系统升级由后台守护进程（`updatemgr`）直接调用 `dpkg -i *.deb` 安装，完全绕过 APT 前端，且升级时头文件包与内核包安装存在时序差。配置 **`dpkg` 事务钩子 + 关机守护服务** 双保险：

#### 1. 编写通用的全内核自动构建脚本

```bash
tee /usr/local/sbin/dkms-autoinstall-all << 'EOF'
#!/bin/bash
# 遍历 /lib/modules/ 下所有具备编译头文件的内核版本
for k in $(ls /lib/modules 2>/dev/null); do
    if [ -d "/lib/modules/$k/build" ]; then
        echo "[DKMS-Auto] 检查并构建内核: $k" >> /var/log/dkms-autoinstall.log
        dkms autoinstall -k "$k" >> /var/log/dkms-autoinstall.log 2>&1
    fi
done
EOF

chmod +x /usr/local/sbin/dkms-autoinstall-all
```

#### 2. 配置第一道保险（`dpkg` 全局后置钩子）

```bash
tee /etc/dpkg/dpkg.cfg.d/99-dkms-autoinstall << 'EOF'
post-invoke=/usr/local/sbin/dkms-autoinstall-all
EOF
```

#### 3. 配置第二道保险（系统关机/重启守护服务，预留 180s 编译时间）

```bash
tee /etc/systemd/system/dkms-reboot-guard.service << 'EOF'
[Unit]
Description=DKMS Build Guard Before Reboot/Shutdown
DefaultDependencies=no
Before=reboot.target shutdown.target poweroff.target halt.target
RequiresMountsFor=/ /boot /usr /var

[Service]
Type=oneshot
TimeoutStopSec=180
ExecStart=/bin/true
ExecStop=/usr/local/sbin/dkms-autoinstall-all
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

# 启用关机守护服务
# 实测不需要，所以默认不开启，可以按需开启
# systemctl enable dkms-reboot-guard.service
```

---

### 4.8 配置 DSA 主端口防漂移与非托管（在 chroot 环境下运行）

防止 RK3588 片内 GMAC 控制器与 PCIe 网卡抢占 `ethX` 造成名称漂移，并禁止 NetworkManager 对 DSA 内部主管道分配 IP：

#### 1. 配置 udev 硬件基地址固定命名与非托管标记

```bash
tee /etc/udev/rules.d/99-dsa-master.rules << 'EOF'
# 1. 根据硬件物理基地址固定重命名dsa cpu口
SUBSYSTEM=="net", ACTION=="add", KERNELS=="fe1b0000.ethernet", NAME="dsa-master0"
SUBSYSTEM=="net", ACTION=="add", KERNELS=="fe1c0000.ethernet", NAME="dsa-master1"

# 2. 重命名2.5G网口
SUBSYSTEM=="net", ACTION=="add", KERNELS=="0002:21:00.0", NAME="2G5p1"
SUBSYSTEM=="net", ACTION=="add", KERNELS=="0003:31:00.0", NAME="2G5p2"

# 3. 对重命名后的 dsa-master* 始终标记为非托管（对 add/move/change 全部事件生效）
SUBSYSTEM=="net", KERNEL=="dsa-master*", ENV{NM_UNMANAGED}="1"
EOF
```

#### 2. 配置 NetworkManager 原生非托管（最强优先级）

```bash
tee /etc/NetworkManager/conf.d/99-dsa-unmanaged.conf << 'EOF'
[keyfile]
unmanaged-devices=interface-name:dsa-master*
EOF
```

#### 3. 禁用 trim_nic_name_consistency服务

1.2.0602系统中存在`trim_nic_name_consistency`服务，会对根据`/usr/trim/etc/trim_nic_name_consistency.conf`文件对网卡进行命名，所以需要禁用这个服务

```bash
systemctl stop trim_nic_name_consistency.service
systemctl disable trim_nic_name_consistency.service
systemctl mask trim_nic_name_consistency.service
```

---

### 4.9 注入动态钩子：全自动在前端 Web 隐藏非托管网口（在 chroot 环境下运行）

由于 fnOS 闭源 C++ 网络服务（`network_service`）会将底层拥有真实硬件节点的设备无条件列入网页端，导致未配 IP 的 `unmanaged` 端口（如 `dsa-master0/1`）在页面上永远显示为“连接中...”。

通过编译极简 C 共享库拦截 `nm_device_is_software`，**凡是在 NetworkManager 中被标记为 `unmanaged` 的网口，自动对前端 Web 界面隐形**：

#### 1. 编译零依赖动态钩子库

```bash
cat << 'EOF' > /tmp/dsa_hide.c
#define _GNU_SOURCE
#include <dlfcn.h>
#include <stdio.h>

#define NM_DEVICE_STATE_UNMANAGED 10

typedef int (*orig_is_software_t)(void *dev);
typedef int (*orig_get_managed_t)(void *dev);
typedef int (*orig_get_state_t)(void *dev);

int nm_device_is_software(void *dev) {
    static orig_is_software_t orig_is_software = NULL;
    static orig_get_managed_t orig_get_managed = NULL;
    static orig_get_state_t orig_get_state = NULL;

    if (!orig_is_software) {
        orig_is_software = (orig_is_software_t)dlsym(RTLD_NEXT, "nm_device_is_software");
        orig_get_managed = (orig_get_managed_t)dlsym(RTLD_NEXT, "nm_device_get_managed");
        orig_get_state   = (orig_get_state_t)dlsym(RTLD_NEXT, "nm_device_get_state");
    }

    if (dev) {
        // 核心判断 1：如果是 unmanaged 设备（未托管），直接向 network_service 伪装为虚拟设备（跳过显示）
        if (orig_get_managed && orig_get_managed(dev) == 0) {
            return 1;
        }

        // 核心判断 2：如果状态是 NM_DEVICE_STATE_UNMANAGED (10)，同样跳过
        if (orig_get_state && orig_get_state(dev) == NM_DEVICE_STATE_UNMANAGED) {
            return 1;
        }
    }

    // 其他正常受管设备，调用原生检测
    if (orig_is_software) {
        return orig_is_software(dev);
    }
    return 0;
}
EOF

# 编译为共享库并安装至 /usr/local/lib/
gcc -shared -fPIC -O2 -o /usr/local/lib/libdsa_hide.so /tmp/dsa_hide.c -ldl
rm -f /tmp/dsa_hide.c
```

#### 2. 注入到 `network_service` 的 systemd 服务中

```bash
mkdir -p /etc/systemd/system/network_service.service.d/

tee /etc/systemd/system/network_service.service.d/override.conf << 'EOF'
[Service]
Environment="LD_PRELOAD=/usr/local/lib/libdsa_hide.so"
EOF
```

---


### 4.10 镜像瘦身与历史痕迹清理（在 chroot 环境下运行）

为了避免操作记录和缓存留在最终镜像中，在退出前执行清理：

```bash
# 1. 清理 APT 包缓存与临时文件
apt clean
rm -rf /var/lib/apt/lists/*
rm -rf /tmp/* /var/tmp/*

# 2. 清理临时设置的 DNS 配置
rm -f /etc/resolv.conf

# 3. 彻底清空 root 操作历史
history -c
rm -f /root/.bash_history
rm -f ~/.bash_history

# 4. 退出 chroot 环境
exit
```

---

## 5. 卸载与释放（Unmount）

完成系统修改后，必须在宿主机上按序卸载虚拟文件系统与磁盘挂载点，并断开回环设备：

```bash
# 1. 清理宿主机复制进系统的 QEMU 模拟器
sudo rm -f ~/fnos_work/target_root/usr/bin/qemu-aarch64-static

# 2. 依次卸载虚拟文件系统挂载点
sudo umount ~/fnos_work/target_root/run
sudo umount ~/fnos_work/target_root/sys
sudo umount ~/fnos_work/target_root/proc
sudo umount ~/fnos_work/target_root/dev

# 3. 卸载磁盘系统分区
sudo umount ~/fnos_work/target_root/boot
sudo umount ~/fnos_work/target_root

# 4. 释放 loop 回环设备（根据前面实际生成的 loop 名称执行）
sudo losetup -d /dev/loop0
```

---

## 6. 验证与产物交付

此时原始的 `.img` 文件（如 `/tmp/fnos_Mainland-PE_arm_1.2.0302_nanopc-t6_2288.img`）已就地修改完成。

1. **刷写测试**：使用 Etcher 或 `dd` 命令将该 `.img` 镜像直接刷写入 TF/SD 卡或 eMMC 模块。
2. **设备开机验证**：
   ```bash
   # 查看驱动模块加载情况
   lsmod | grep -E "yt921x|tag_yt921x|dsa"
   
   # 查看网络端口初始化状态
   ip link
   ```
3. **Web 页面验证**：
   登录飞牛 OS 网页端（系统设置 $\rightarrow$ 网络设置），界面将**自动隐藏 `dsa-master0/1`**，只显示整洁的 10 个物理网口（2个 2.5G 网卡 + 8个 LAN 子端口）。
4. **OTA 升级验证**：
   直接在 fnOS Web 页面点击「系统升级」，升级并自动重启后，运行 `dkms status` 与 `uname -r`，验证新内核驱动是否已全自动就绪。

---

## -1. 命令行记录


   ```bash
root@G98:/# dkms status
r8125/9.018.00, 6.18.18.c951-trim, aarch64: installed
r8125/9.018.00, 6.18.18.c963-trim, aarch64: installed
yt921x/0.001.00, 6.18.18.c951-trim, aarch64: installed
yt921x/0.001.00, 6.18.18.c963-trim, aarch64: installed
root@G98:/# nmcli device status
DEVICE       TYPE      STATE                   CONNECTION
lan4         ethernet  connected               Wired connection 6
enP3p49s0    ethernet  connected               Wired connection 2
lan6         ethernet  connected               Wired connection 8
lo           loopback  connected (externally)  lo
docker0      bridge    connected (externally)  docker0
enP2p33s0    ethernet  unavailable             --
lan1         ethernet  unavailable             --
lan2         ethernet  unavailable             --
lan3         ethernet  unavailable             --
lan5         ethernet  unavailable             --
lan7         ethernet  unavailable             --
lan8         ethernet  unavailable             --
dsa-master0  ethernet  unmanaged               --
dsa-master1  ethernet  unmanaged               --
root@G98:/# cat /usr/local/sbin/dkms-autoinstall-all
#!/bin/bash
# 遍历 /lib/modules/ 下所有具备编译头文件的内核版本
for k in $(ls /lib/modules 2>/dev/null); do
    if [ -d "/lib/modules/$k/build" ]; then
        echo "[DKMS-Auto] 检查并构建内核: $k" >> /var/log/dkms-autoinstall.log
        dkms autoinstall -k "$k" >> /var/log/dkms-autoinstall.log 2>&1
    fi
done
root@G98:/# cat /etc/dpkg/dpkg.cfg.d/99-dkms-autoinstall
post-invoke=/usr/local/sbin/dkms-autoinstall-all
root@G98:/# cat /etc/systemd/system/dkms-reboot-guard.service
[Unit]
Description=DKMS Build Guard Before Reboot/Shutdown
DefaultDependencies=no
Before=reboot.target shutdown.target poweroff.target halt.target
RequiresMountsFor=/ /boot /usr /var

[Service]
Type=oneshot
# 关键：分配 180 秒充足的编译时间，绝不被 3 秒强杀
TimeoutStopSec=180
ExecStart=/bin/true
ExecStop=/usr/local/sbin/dkms-autoinstall-all
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
root@G98:/# cat /etc/udev/rules.d/99-dsa-master.rules
# 1. 根据硬件物理基地址固定重命名
SUBSYSTEM=="net", KERNELS=="fe1b0000.ethernet", NAME="dsa-master0"
SUBSYSTEM=="net", KERNELS=="fe1c0000.ethernet", NAME="dsa-master1"

# 2. 对重命名后的 dsa-master* 始终标记为非托管（对 add/move/change 全部事件生效）
SUBSYSTEM=="net", KERNEL=="dsa-master*", ENV{NM_UNMANAGED}="1"
root@G98:/# cat /etc/NetworkManager/conf.d/99-dsa-unmanaged.conf
[keyfile]
unmanaged-devices=interface-name:dsa-master*
root@G98:/#

```