### 在新加坡半导体测试一线，学怎么把数据讲清楚

主业是半导体制造的 final test。

下班之后干的事：把工作里搞明白的东西，写成能被验证的分析，代码开源在这儿。

**关心的三个问题**

- 一列数据缺了一半，是采集坏了，还是业务本来就那样
- Common Cause 和 Special Cause 怎么分
- 一个信号凭什么算根因，而不是 bystander（跟着变，但不是原因）

**公开的项目**

**[secom-sensor-signal-analysis](https://github.com/zengpeizhe/secom-sensor-signal-analysis)**
590 个传感器里，raw gap 排第一的那个其实是噪声。除掉波动后领先的 F59，逐月一看也塌了。
结论一句话：差异大不等于信号真。

**写东西的地方**

[知乎 · PeterZeng Lab](https://www.zhihu.com/people/wo-zhi-dao-ni-xin-li-yiding-nian-liao) ｜ 小红书 ｜ X
