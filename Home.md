Welcome to the elastic-job wiki!

Introduction
Elastic-Job是ddframe中dd-job的作业模块中分离出来的分布式弹性作业框架。去掉了和dd-job中的监控和ddframe接入规范部分。
ddframe其他模块也有可独立开源的部分，之前当当曾开源过dd-soa的基石模块DubboX。

# 希望加入的功能：
* 增加offset存储功能，用于记录上次处理数据的位置。目前考虑记录在zk中。