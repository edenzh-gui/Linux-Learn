# 08. 磁盘与存储管理

随着业务增长，服务器硬盘总有塞满的一天。如何挂载新硬盘、扩容、乃至跨网络挂载存储，是高级运维的必备技能。

## 1. 查看磁盘与空间状态

### `df` (Disk Free)
查看已挂载文件系统的磁盘空间使用情况。
```bash
# 黄金组合：以人类可读格式显示，并排除虚假的文件系统类型（如 tmpfs）
df -hT -x tmpfs -x devtmpfs
# 重点看 "Use%" 和 "Mounted on"（挂载点）。如果根目录 / 到达 100%，系统可能随时崩溃。
```

### `du` (Disk Usage)
当你发现磁盘满了，如何找出“是谁占用了空间”？用 `du`。
```bash
# 查看当前目录下各个文件夹的大小，并给出总计 (-h 人类可读, -s 汇总摘要)
du -sh *

# 经典排查组合：找出当前目录下最大的 10 个文件/目录
du -sh * | sort -rh | head -n 10
```

### `lsblk` (List Block Devices)
用树状结构直观地显示所有的块设备（硬盘、分区、LVM 等）。非常适合在分区或挂载前摸底。
```bash
lsblk
```

## 2. 传统磁盘分区与挂载

### `fdisk` (MBR 分区) & `parted` (GPT 分区)
当服务器插入一块新硬盘时，第一步是分区。
- `fdisk`：老牌工具，最高支持 2TB 的磁盘（MBR格式）。
- `parted`：支持超过 2TB 的大硬盘（GPT格式），现代服务器首选。

### `mkfs` (Make File System)
分区后，必须格式化（创建文件系统）才能使用。
```bash
# 将 /dev/sdb1 分区格式化为 ext4 (Linux 主流) 文件系统
sudo mkfs.ext4 /dev/sdb1

# 或者格式化为 xfs (适合大文件，高并发 I/O 表现更好)
sudo mkfs.xfs /dev/sdb1
```

### `mount` & `umount`
将文件系统挂载到 Linux 的目录树上。
```bash
# 临时挂载：将 /dev/sdb1 挂载到 /mnt/data 目录
sudo mount /dev/sdb1 /mnt/data

# 卸载
sudo umount /mnt/data
# 常见报错："target is busy"。这说明有进程正在使用该目录（比如你正好 cd 进去了）。离开目录，或用 lsof /mnt/data 查出凶手进程。
```

### `/etc/fstab` (开机自动挂载)
通过 `mount` 命令挂载的，重启就没了！必须把配置写死到 `/etc/fstab` 里。
**危险警告：如果 `/etc/fstab` 写错，服务器可能重启失败进入紧急模式！** 修改完后一定要用 `sudo mount -a` 测试一下是否报错。

## 3. LVM (逻辑卷管理) 基础核心

传统分区的痛点：一旦分好区，容量就固定了。
LVM 的魔法：将多块物理硬盘抽象成一个大水池，然后可以从水池里动态划拉空间给不同的目录，而且支持**在线扩容**！

**LVM 三层架构：**
1. **PV (Physical Volume, 物理卷)**：底层的硬盘或分区。
2. **VG (Volume Group, 卷组)**：由多个 PV 组成的“大水池”。
3. **LV (Logical Volume, 逻辑卷)**：从 VG 中切出来的一块空间，最终被格式化并挂载给用户用。

**核心命令速览：**
```bash
pvcreate /dev/sdb     # 1. 把 sdb 变成物理卷
vgcreate data_vg /dev/sdb  # 2. 创建一个名为 data_vg 的大水池
lvcreate -L 100G -n my_data data_vg # 3. 从水池里切出一个 100G 叫 my_data 的逻辑卷
# 此时逻辑卷的路径是 /dev/data_vg/my_data，拿它去 mkfs 和 mount。

# 扩容逻辑卷 (增加 50G)
lvextend -L +50G /dev/data_vg/my_data
resize2fs /dev/data_vg/my_data   # 刷新文件系统 (针对 ext4) 让系统看到扩容的空间
```
*(详见 02-SOPs 中的无损扩容实战)*

## 4. NFS (网络文件系统) 简介

将另一台服务器的硬盘，通过网络挂载到当前服务器上当本地盘用。
```bash
# 客户端临时挂载 NFS 服务端的分享目录
sudo mount -t nfs 192.168.1.100:/shared_folder /mnt/local_folder
```
*(详见 02-SOPs 中的跨主机 NFS 搭建与挂载)*
