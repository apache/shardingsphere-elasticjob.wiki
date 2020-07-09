# 投票

elastic-job 2.0.0即将功能冻结。进入最后的功能和性能测试阶段。
目前我们的roadmap：
https://github.com/dangdangdotcom/elastic-job/blob/master/ROADMAP.md
可以看到，在cloud job目前并无pause/ disable等功能，而且daemon类型作业也并无failover和misfire功能。我们原定于9月中旬开始做sharding-jdbc，在elastic-job冻结之前，想和大家讨论下，作业的pause，failover等功能，是否必要，是否应该出现在2.0的初版中，欢迎大家反馈。如果确实有必要，我们会权衡时间，把任务优先级排列一下。

请直接修改此页面的投票数字，投票截止至2016年9月12日。

希望加入的功能：

1. 作业操作API（暂停/恢复、禁用/启用） 票数：13
2. Deamon作业Failover              票数：1
3. Deamon作业Misfire               票数：0
4. 就这样发版，其他功能以后再更新       票数：1
5. 其他语言支持                     票数：2
6. 其他功能，请填写


