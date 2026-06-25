# 实验 05: LVM 逻辑卷无损模拟实验 (Loop 设备大法)

**目标:** 很多新手不敢在真机上练 LVM，怕把硬盘搞废。本实验教你用“文件”伪装成物理硬盘（也就是 Loop 设备），在绝对安全的环境下体验 PV、VG、LV 的创建和动态扩容全流程。

## 第一步：创建伪装硬盘 (Loop Devices)
我们要创建两个各 1GB 的文件，并把它们挂载为系统的虚拟块设备。
```bash
# 1. 创建两个 1G 的空文件 (用 /dev/zero 填充数据)
mkdir -p /tmp/lvm_lab && cd /tmp/lvm_lab
dd if=/dev/zero of=disk1.img bs=1M count=1024
dd if=/dev/zero of=disk2.img bs=1M count=1024

# 2. 将文件挂载为 Loop 设备
# losetup 会找出当前系统中第一个空闲的 loop 设备并绑定
sudo losetup -fP disk1.img
sudo losetup -fP disk2.img

# 3. 查看绑定结果 (假设分配到的是 /dev/loop0 和 /dev/loop1)
sudo losetup -a
```
*(接下来的步骤中，请把你终端里显示的 loop 设备名替换掉下面的 /dev/loop0 等)*

## 第二步：创建 LVM 基础架构 (PV 和 VG)
```bash
# 1. 把这两个虚拟设备初始化为物理卷 (PV)
sudo pvcreate /dev/loop0 /dev/loop1
sudo pvs   # 查看 PV

# 2. 用这两个 PV 创建一个名为 "lab_vg" 的卷组 (VG，相当于把两块 1G 硬盘拼成了一个 2G 的大水池)
sudo vgcreate lab_vg /dev/loop0 /dev/loop1
sudo vgs   # 查看 VG，你会看到 lab_vg 有接近 2G 的容量
```

## 第三步：分配逻辑卷 (LV) 并使用
```bash
# 从 lab_vg 这个池子里切出一个 500M 的逻辑卷，命名为 "data_lv"
sudo lvcreate -L 500M -n data_lv lab_vg
sudo lvs   # 查看 LV

# 把它格式化为 ext4 文件系统
sudo mkfs.ext4 /dev/lab_vg/data_lv

# 挂载到一个目录上供我们使用
sudo mkdir -p /mnt/lab_data
sudo mount /dev/lab_vg/data_lv /mnt/lab_data

# 查看挂载情况 (500M)
df -h /mnt/lab_data
```

## 第四步：无损扩容 (高潮部分)
现在模拟 `/mnt/lab_data` 空间不够用了，我们要给它扩容 800M，且不卸载目录！
```bash
# 1. 直接扩展逻辑卷的底层容量 (增加 800M)
sudo lvextend -L +800M /dev/lab_vg/data_lv

# 此时用 df -h 看，容量还没变，因为文件系统还不知道底层变大了
df -h /mnt/lab_data

# 2. 在线刷新文件系统 (针对 ext4 用 resize2fs)
sudo resize2fs /dev/lab_vg/data_lv

# 3. 再次查看，容量瞬间变成 1.3G，且原本的数据不会丢！
df -h /mnt/lab_data
```

## 第五步：打扫战场 (非常重要)
实验做完后，一定要把这些虚拟的东西拆除，释放系统资源。
拆除顺序刚好和创建相反：`umount -> lvremove -> vgremove -> pvremove -> losetup -d -> rm`。
```bash
sudo umount /mnt/lab_data
sudo lvremove /dev/lab_vg/data_lv    # 会提示你确认，输入 y
sudo vgremove lab_vg
sudo pvremove /dev/loop0 /dev/loop1
sudo losetup -d /dev/loop0
sudo losetup -d /dev/loop1
rm -rf /tmp/lvm_lab
```
**完美收工！你现在已经掌握了价值月薪 20k 的 LVM 在线扩容技能。**
