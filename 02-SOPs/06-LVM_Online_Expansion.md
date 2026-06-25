# SOP 06: LVM 逻辑卷在线无损扩容

**场景报警：** “服务器 Zabbix 报警，`/data` 目录所在的分区使用率已经达到 98%！业务即将瘫痪！”
**运维动作：** 如果底层是 LVM（逻辑卷管理），恭喜你，可以在**不关机、不卸载目录、不中断业务**的情况下，完成热扩容。

---

## 扩容思路
无论是给虚拟机加了硬盘容量，还是插了一块全新的物理硬盘，扩容 LVM 的顺序永远是自底向上的：
`新硬盘/分区 -> 扩展 PV -> 扩展 VG -> 扩展 LV -> 刷新文件系统`

## 步骤 1: 确认当前状态 (摸底)
先看看缺什么，在哪里加。
```bash
# 1. 看哪个目录满了
df -h

# 2. 看看系统的物理硬盘有没有被识别出来
lsblk
# 假设你发现多了一块新硬盘 /dev/sdc，容量为 100G，且还没有分区。

# 3. 看看你要扩容的逻辑卷 (LV) 属于哪个卷组 (VG)
lvdisplay
# 假设你要扩的 LV 路径是 /dev/data_vg/data_lv，它属于 VG 名称为 data_vg。
```

## 步骤 2: 将新硬盘做成物理卷 (PV)
```bash
# 直接将整块新硬盘做成 PV（如果是扩容原有的云硬盘，通常需要先 fdisk /dev/sdb 调整分区表，然后再 pvresize /dev/sdb1，这里以挂载新盘为例）
sudo pvcreate /dev/sdc

# 验证 PV 是否创建成功
sudo pvs
```

## 步骤 3: 扩容卷组 (VG)
把刚刚做好的“新水管”(`sdc`) 接到现有的“大水池”(`data_vg`) 里。
```bash
# 将 /dev/sdc 加入到 data_vg 中
sudo vgextend data_vg /dev/sdc

# 验证 VG 容量是否增加了
sudo vgs
```

## 步骤 4: 扩容逻辑卷 (LV)
现在水池里有水了，可以给具体的水桶（LV）倒水了。
```bash
# 选项 1: 将刚才加进来的 100G 全部给 data_lv (-l +100%FREE 表示把 VG 里剩下的全给它)
sudo lvextend -l +100%FREE /dev/data_vg/data_lv

# 选项 2: 只给它增加 50G
# sudo lvextend -L +50G /dev/data_vg/data_lv

# 验证 LV 容量是否变大
sudo lvs
```

## 步骤 5: 在线刷新文件系统 (最关键一步！)
你虽然把底层的“桶”变大了，但上面的“水面”（文件系统）还不知道。必须刷新它。**这一步不会破坏数据！**

**根据文件系统类型的不同，使用的命令不同：**

如果你是 `ext4` 文件系统：
```bash
sudo resize2fs /dev/data_vg/data_lv
```

如果你是 `xfs` 文件系统（现代 CentOS 默认，Ubuntu 也常用）：
```bash
sudo xfs_growfs /dev/data_vg/data_lv
```

## 步骤 6: 验证扩容结果
```bash
df -h
```
看着那原本 98% 的使用率瞬间降下来，享受运维拯救世界的成就感吧。
