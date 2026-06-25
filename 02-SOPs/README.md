# 02-SOPs (标准作业程序)

欢迎来到运维的核心区域。
"SOP" 全称 Standard Operating Procedure (标准作业程序)。在企业级运维中，我们不鼓励“即兴发挥”。针对每一个常见场景，有一套经过验证的、标准化的操作流程，能够最大限度地避免人为故障，这就是 SOP。

这里的内容不再是干瘪的单条命令，而是将基础命令串联起来，解决实际生产环境中的特定问题。

## 目录清单

*   **[01-Ubuntu_Initial_Server_Setup.md](./01-Ubuntu_Initial_Server_Setup.md)**: 【安全必修】新拿到一台光秃秃的 Ubuntu 服务器，第一步该做什么配置才能保证最基本的安全？
*   **[02-Docker_Installation_on_Ubuntu.md](./02-Docker_Installation_on_Ubuntu.md)**: 抛弃网上的毒教程，按照官方源标准姿势安装 Docker 引擎与 Docker Compose。
*   **[03-LEMP_Stack_Setup.md](./03-LEMP_Stack_Setup.md)**: 如何从零搭建一套工业级的 Nginx + MySQL + PHP/Python 运行环境。
*   **[04-Creating_Systemd_Services.md](./04-Creating_Systemd_Services.md)**: 自己写了一个牛逼的 Python 脚本，怎么让它变成系统后台服务，开机自启并在崩溃后自动重启？
*   **[05-Setting_up_Cron_Jobs.md](./05-Setting_up_Cron_Jobs.md)**: 生产环境配置定时任务有哪些暗坑？如何保证日志不丢失？
*   **[06-LVM_Online_Expansion.md](./06-LVM_Online_Expansion.md)**: 报警根目录满了？带你在不重启服务器、不中断业务的情况下，安全扩容 LVM 磁盘。
*   **[07-NFS_Server_and_Client_Setup.md](./07-NFS_Server_and_Client_Setup.md)**: 构建跨主机的分布式存储，搭建与挂载网络文件系统。

## 如何使用
在实际工作中遇到类似需求时，建议直接复制这里的流程文档，甚至可以将其作为贵公司的运维文档模板。
