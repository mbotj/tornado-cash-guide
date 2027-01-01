# Troubleshooting · 常见问题

[English home](README.md) · [中文首页](README.zh-CN.md) · [跳到中文](#zh)

## Missing receipt

1. Check the network shown in the original wallet activity. A transaction hash alone does not tell the lookup tool which network to query.
2. On [Tools](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide), select that network. Only use a **public transaction hash** copied from transaction history. Never paste a private key. Some secrets and transaction hashes look alike.
3. Compare the result with the public explorer for that network. If both have no receipt, the result is still unresolved. If only one source is behind, check [Diagnostics](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) and retry the lookup later.

## One dashboard is out of date

A green governance indicator can coexist with stale pool data. Each panel can refresh separately. Check the timestamps on the specific panels before comparing them. Treat missing values as unknown, not zero.

## Telegram opens in the wrong language

Choose the language again via `/start`, close the previous Mini App and open it from the updated menu. Buttons in older messages can carry the previous language.

<a id="zh"></a>
## 中文排查指南

### 交易一直等待，查不到回执

1. 在钱包的交易历史里确认原始网络。不同网络的查询结果可能不同。
2. 打开[交易查询](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)，选择对应网络。只使用从交易记录复制的**公开交易哈希**。部分私钥与交易哈希外观相似，切勿从密钥备份里复制内容。
3. 对照该网络的区块浏览器。如果两边都没有回执，暂时无法确定结果。如果只有一边落后，先看[故障自检](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)，稍后再查询。

### 为什么治理显示最新，资金池却显示过期？

两个模块可能在不同时间更新。先核对各自的时间戳，再比较同一时段的数据。缺失的数据不能按零计算。

### 为什么 Telegram 还是之前的语言？

通过 `/start` 重新选好语言，关闭已打开的 Mini App，再从最新菜单进入。旧消息里的按钮可能仍带有当时的语言设置。
