Welcome to the elastic-job wiki!

Introduction
Elastic-Job是ddframe中dd-job的作业模块中分离出来的分布式弹性作业框架。去掉了和dd-job中的监控和ddframe接入规范部分。
ddframe其他模块也有可独立开源的部分，之前当当曾开源过dd-soa的基石模块DubboX。

# 采用的公司和使用场景

# 希望加入的功能
* 分片排序重功能，增加按照jobname的hash值取奇偶数分片和按jobname的一致性hash分片策略。