Welcome to the elastic-job wiki!

Introduction
Elastic-Job是ddframe中dd-job的作业模块中分离出来的分布式弹性作业框架。去掉了和dd-job中的监控和ddframe接入规范部分。
ddframe其他模块也有可独立开源的部分，之前当当曾开源过dd-soa的基石模块DubboX。

# 采用的公司和使用场景

# 希望加入的功能
* 暂无，欢迎更新

# 目前发现的较为常见的问题
* 使用Curator不同版本可能会导致问题。如：leaderlatch无法选举的问题，经过排查是curator-recipe版本问题，我用了2.9.1，和2.8.0不兼容，改成2.8就ok了。