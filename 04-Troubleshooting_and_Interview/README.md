# 04-Troubleshooting_and_Interview (故障排查与高频面试题)

这是本项目最硬核、最具含金量的模块。
日常敲命令只是基本功，真正的运维专家/SRE 工程师的核心价值体现在**系统出故障时的排查能力（Troubleshooting）**。

同时，这部分内容也是各大互联网公司运维/服务端开发岗位的**高频面试题（八股文）**来源。

## 模块结构

本模块分为实战排查和理论面试题两部分：

### 实战排障 (Troubleshooting)
这里不只教你用什么命令，更重要的是教你**排查思路**（例如 Brendan Gregg 大神提出的 USE 方法论：Utilization 使用率、Saturation 饱和度、Errors 错误数）。

1.  **[01-CPU_and_Load_Average.md](./01-CPU_and_Load_Average.md)**: 服务器卡顿？Load 飙高？教你定位到具体的耗时函数。
2.  **[02-D_State_Processes_and_IO.md](./02-D_State_Processes_and_IO.md)**: `kill -9` 都杀不掉的“僵尸”进程是什么？磁盘 IO 瓶颈怎么查？
3.  **[03-OOM_Killer_Analysis.md](./03-OOM_Killer_Analysis.md)**: 进程跑着跑着神秘消失了？带你揪出内核 OOM 杀手。
4.  **[04-Network_Troubleshooting.md](./04-Network_Troubleshooting.md)**: 网络不通？从 Ping 到抓包的一条龙诊断套路。

### 面试八股 (Interview)
5.  **[05-Linux_Interview_Questions.md](./05-Linux_Interview_Questions.md)**: 收集了经典的 Linux 操作系统底层面试题（启动流程、inode、链接等），帮你从容应对技术面。

## 给你的建议
排错是一门艺术，需要经验的积累。阅读这里的文档时，要在脑海中模拟那个“线上报警铃声大作，几百个人盯着你解决”的紧张场景，体会每一条排查命令的作用。
