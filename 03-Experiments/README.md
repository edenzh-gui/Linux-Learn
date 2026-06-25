# 03-Experiments (实战实验)

"纸上得来终觉浅，绝知此事要躬行。"
在运维领域，如果不亲自敲两下键盘，看再多教程也记不住。

这个模块精心设计了一系列**无损、安全**的小实验，让你可以在自己本地的 Linux 环境（甚至是 WSL）中安全地模拟真实的运维场景。

## 实验清单

1.  **[01-Shell_Scripting_Basics](./01-Shell_Scripting_Basics)**:
    从编写一个自动化的批量重命名脚本开始，掌握 Shell 编程的变量、循环与判断。
2.  **[02-Nginx_Log_Analysis](./02-Nginx_Log_Analysis)**:
    文本三剑客实战。我会提供一份模拟的 Nginx 访问日志，请你用一行命令找出恶意攻击你的 TOP 10 IP。
3.  **[03-UFW_Firewall_Simulation](./03-UFW_Firewall_Simulation)**:
    实战配置防火墙规则，了解如何封锁、放行特定 IP 和端口。
4.  **[04-System_Backup_and_Restore](./04-System_Backup_and_Restore)**:
    写一个带有时间戳的备份脚本，配合 Cron 实现自动化，并模拟一次误删恢复。
5.  **[05-LVM_Simulation_Lab](./05-LVM_Simulation_Lab)**:
    不敢在真实服务器上玩 LVM 怕把数据搞丢？没关系！这个实验教你用“文件”伪装成“硬盘”（Loop 设备），随便你怎么折腾，让你彻底掌握无损扩容。

## 如何开始
进入具体的实验目录，阅读该目录下的 `README.md` (或指令文档)，按步骤操作。遇到不懂的命令，随时回顾 `01-Basic_Commands` 里的笔记。
