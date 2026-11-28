# OpenWrt PVE x86-64 + OAF 7.0.2 云构建

这个项目使用 GitHub Actions 构建适用于 Proxmox VE 的 OpenWrt x86-64
EFI 镜像，不需要在本地安装 Linux 或 OpenWrt 编译工具链。

## 构建内容

- OpenWrt 25.12.6（x86/64 Generic）
- 最新 OAF 7.0.2，固定到 Git tag
- `kmod-oaf` 使用当前固件内核自动重新编译
- OAF 中文 LuCI
- PassWall2 + Xray 内核与中文 LuCI
- PVE VirtIO 网络、磁盘和 SCSI 驱动
- QEMU Guest Agent
- SquashFS 镜像：保留系统分区并支持恢复

## 使用方法

1. 在 GitHub 创建一个新的空仓库。
2. 把本目录全部文件上传到该仓库的 `main` 分支。
3. 打开仓库的 **Actions** 页面。
4. 选择 **Build OpenWrt PVE x86_64 with OAF**。
5. 点击 **Run workflow**。
6. 构建完成后，在该次运行底部下载
   `openwrt-25.12.6-x86-64-oaf-7.0.2-pve`。

GitHub 云端完成全部交叉编译，不会占用本机 CPU 或磁盘。

工作流只安装镜像实际需要的软件源码，不会执行 `feeds install -a`。
这可以避免 `knot-resolver`、`openappid` 等无关包的 Kconfig 问题阻断构建。

## PVE 导入

下载并解压镜像：

```bash
gzip -dk openwrt-25.12.6-x86-64-generic-squashfs-combined-efi.img.gz
```

在 PVE 宿主机创建虚拟机。推荐使用 OVMF（UEFI）、VirtIO SCSI、
VirtIO 网卡，并启用 QEMU Guest Agent。

示例参数中的磁盘和桥接名称需要按你的 PVE 环境修改：

```bash
qm create 100 \
  --name OpenWrt-OAF \
  --memory 2048 \
  --cores 2 \
  --ostype l26 \
  --machine q35 \
  --bios ovmf \
  --scsihw virtio-scsi-pci \
  --net0 virtio,bridge=vmbr0 \
  --serial0 socket \
  --vga serial0 \
  --agent enabled=1
```

导入前先把 PVE 的 OVMF 设置补齐，然后导入解压后的镜像：

```bash
efi_volume=$(pvesm alloc local-lvm 100 4M 2>/dev/null | awk '{print $1}')
qm set 100 --efidisk0 "$efi_volume",efitype=4m,pre-enrolled-keys=0
qm importdisk 100 openwrt-25.12.6-x86-64-generic-squashfs-combined-efi.img local-lvm
```

把 `qm importdisk` 输出中的磁盘名称设置到 `scsi0`，然后启动：

```bash
qm set 100 --scsi0 local-lvm:vm-100-disk-0
qm set 100 --boot order=scsi0
qm start 100
```

OpenWrt 初始管理地址通常是 `192.168.1.1`，也可以从 PVE 的虚拟机控制台进入
并修改 `/etc/config/network`。

## 第一启动

进入 LuCI 或 SSH 后立即设置 root 密码：

```sh
passwd
```

OAF 使用 `appfilter` 后台服务和 `kmod-oaf` 内核模块。可通过以下命令确认：

```sh
lsmod | grep oaf
/etc/init.d/appfilter status
apk list -I 'kmod-oaf*'
apk list -I 'appfilter*'
apk list -I 'luci-app-oaf*'
```
