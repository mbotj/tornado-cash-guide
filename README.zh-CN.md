# Tornado Cash 中文指南｜龙卷风混币器与链上数据查询

[Tornado Cash 链上数据怎么看](data-guide/README.zh.md)

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tornado Cash 链上数据怎么看](https://tornadocash.vip/guides/zh/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

[English](README.md) · [访问网站](https://tornadocash.vip/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) · [Telegram 机器人](https://t.me/SBWBOT) · [通知频道](https://t.me/TornClub) · [交流群组](https://t.me/TornadoCashChinese)

中文用户常用「龙卷风混币器」指代 Tornado Cash。初次了解这个名称，可以先读[原理与风险说明](https://tornadocash.vip/zh/tornado-cash/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)。如果你想查一笔公开交易、跟踪治理提案，或判断页面上的数据是否过期，可以直接从下表进入。

**tornadocash.vip 由社区成员独立运营，属于非官方网站，与 Tornado Cash 协议、DAO 及开发团队无隶属关系。** 这里仅发布使用文档。

## Tornado Cash 数据中心

查看公开数据无需连接钱包。

- 从[我的看板](https://tornadocash.vip/center/zh/dashboard/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)选择想看的内容。初次使用可先在[模拟体验](https://tornadocash.vip/center/zh/demo/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)中熟悉示例数据。
- 对照同一时段的[TORN 行情](https://tornadocash.vip/center/zh/price/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)和[多链历史数据](https://tornadocash.vip/center/zh/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)，仅凭价格变化无法判断链上活动增减的原因。
- 在[治理追踪](https://tornadocash.vip/center/zh/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)核对提案编号，再通过[投票日历](https://tornadocash.vip/center/zh/calendar/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)添加截止日期。若投票延期，记得手动更新日历。
- 在[社区动态](https://tornadocash.vip/center/zh/news/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)查看公告。遇到数据长时间不变，可到[服务状态](https://tornadocash.vip/center/zh/status/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)查看数据源延迟和恢复记录。
- 在[域名核对](https://tornadocash.vip/center/zh/security/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)中只输入公开域名。查阅[合约目录](https://tornadocash.vip/center/zh/contracts/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)时同时核对网络和完整地址。匹配结果无法保证操作安全。

### 如何读懂报告

打开[协议报告](https://tornadocash.vip/center/zh/reports/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)，先看起止时间。日、周、月对应约 1 天、7 天、30 天的滚动窗口。部分数据可能只覆盖较短时段，缺失值表示结果未知。

举例来说，累计存款笔数从 1,200 增至 1,218，期间增加了 18 笔。同一个人可能操作多次。这些数字涵盖不同入口的协议活动，提款笔数含估算，无法据此推算本站用户数。

## 快速查询

**[查交易回执](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)　·　[看 TORN 流向](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide#torn-flow)　·　[查治理提案](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)**

[为什么 10 TORN 转两次，统计会显示 20 TORN？](TORN.md#zh) 通过一个例子看懂转账量、地址数和净变化。

## 按问题找入口

| 我想了解 | 打开页面 | 重点看什么 |
| --- | --- | --- |
| 为什么交易还在等待？ | [交易查询](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) | 先核对网络，再查看交易回执和确认数。 |
| 提案还有多久截止？ | [治理中心](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) | 核对提案编号、投票状态和截止时间。 |
| 最近资金池活跃吗？ | [协议数据](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) | 比较同一网络、同一资金池、同一时间范围的数据。 |
| 页面显示数据过期怎么办？ | [故障自检](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) | 分别检查协议、中继器、历史记录和治理数据的更新时间。 |
| 上次关注的项目去哪了？ | [我的关注](https://tornadocash.vip/following/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) | 回到添加关注时使用的浏览器和用户配置。 |
| 钱包、网络或隐私有疑问？ | [帮助中心](https://tornadocash.vip/help/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) | 按关键词搜索，查看对应主题的说明。 |

## 怎样读懂页面上的数字？

**交易查询为空**可能是网络选错、交易仍在等待，或数据源尚未更新。仅凭空结果无法判断交易失败。[查看排查步骤](troubleshooting.md#zh)

**投票已到期**表示截止时间已过。提案是否通过、是否执行，需要分别查看提案详情。

**资金池存款笔数**统计的是公开链上活动。一名用户可以有多笔记录，其他网站产生的活动也可能计入，因此不能据此推算本站使用人数。

## 在 Telegram 里打开网站

1. 私聊 [@SBWBOT](https://t.me/SBWBOT)，发送 `/start`。
2. 选择服务语言，点击输入框左侧的「打开应用」。
3. 想在浏览器单独查看时，使用欢迎菜单里的「打开网站」。需要查看订阅或提醒时，选择「只读应用」。

支持中文、英语、西班牙语、法语、俄语、土耳其语和乌克兰语。

## 联系与反馈

[常见问题](troubleshooting.md#zh) · [功能更新](UPDATES.md) · [关于本站](https://tornadocash.vip/about/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) · [商务合作 @duyuesheng](https://t.me/duyuesheng)

GitHub 问题区对所有人公开。反馈文档错误时只需提供页面名称、语言和出错的文字。请勿上传私钥、助记词、Tornado Note、密码或私人客服记录。

## 为什么两个看板的统计数字不同？

先核对网络和 UTC 起止时间。过去 24 小时和今天的统计范围不同。再看数据同步到了哪个区块，缺失的数据不能当作零。

[多链历史数据 ↗](https://tornadocash.vip/center/zh/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)
