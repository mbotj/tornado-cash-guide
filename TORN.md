# TORN transfer tracker · TORN 转账数据怎么看？

[Open TORN flow · 查看 TORN 流向](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide#torn-flow) · [中文说明](#zh) · [All tools](README.md)

## Why can the same 10 TORN appear twice?

Suppose A sends 10 TORN to B and B later sends 10 TORN to C. Within a window covering both transfers, the dashboard can show **20 TORN of volume, two transfers and three distinct addresses**. B received and sent equal amounts. Its net change across those two transfers is zero.

| Question | Check | Watch out for |
| --- | --- | --- |
| Did activity increase? | Compare transfer counts over equal time periods. | A 24-hour window overlaps the latest seven days. |
| Was one transfer unusually large? | Compare the largest transfer with total volume for the same period. | A large transfer alone cannot tell you whether a sale occurred. |
| Why is a recent transfer missing? | Check the last confirmed block included in the dashboard. | The latest block can be ahead of the indexed data. |

The dashboard tracks standard TORN token transfer events over a rolling window. For a specific transaction, [check its public receipt](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide). If the data looks stale, [check the data sources](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide).

<a id="zh"></a>
## 为什么同一笔 10 TORN 会计入两次？

假设 A 转给 B 10 TORN，随后 B 又转给 C 10 TORN。在覆盖这两笔转账的时间段里，**累计转账量为 20 TORN，转账 2 次，涉及 3 个地址**。只看这两笔记录，B 的净变化为零。示例中的地址和数值均为假设。

打开 [TORN 流向](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide#torn-flow)，可以按下面的顺序核对。

1. **看时间范围。** 最近 7 天包含最近 24 小时，把两者相加会重复计算。
2. **看最大单笔和总量。** 转账量突然上升可能由一笔大额转账造成，单凭转账记录无法判断是否发生买卖。
3. **看已确认区块。** 如果交易所在区块比页面统计到的区块新，可以先查[公开交易回执](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)，再看[数据更新时间](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)。

这里统计的是 TORN 代币转账事件。地址数无法直接换算成用户数，转账次数也不能当作资金池存款笔数。

[返回中文指南](README.zh-CN.md) · [常见问题](troubleshooting.md#zh)
