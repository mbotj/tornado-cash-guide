# Tornado Cash Guide · TORN Tracker & DAO Governance

[Tornado Cash data guide](data-guide/README.md)

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tornado Cash data guide](https://tornadocash.vip/guides/en/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme)

**[简体中文指南](README.zh-CN.md)** · [Website](https://tornadocash.vip/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) · [Telegram Mini App](https://t.me/SBWBOT) · [Channel](https://t.me/TornClub) · [Chinese group](https://t.me/TornadoCashChinese)

**[Look up a transaction](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) · [Track TORN transfers](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme#torn-flow) · [Check a proposal](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme)**

Explore public data without connecting a wallet. [Why can 10 TORN show up as 20 TORN of volume?](TORN.md) Follow two transfers to see how the dashboard counts activity.

中文入口　[龙卷风混币器原理与风险](https://tornadocash.vip/zh/tornado-cash/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) · [TORN 流向解读](TORN.md#zh) · [交易等待排查](troubleshooting.md#zh)

This guide covers the read-only tools on **tornadocash.vip**, an independently operated community interface. It is unaffiliated with the Tornado Cash protocol, DAO and development team. This repository contains documentation only.

[Read the community data guides](flowkit/guides.md)

## Tornado Cash data center

This unofficial guide explains how to compare public data across tools.

- Start with [My dashboard](https://tornadocash.vip/center/en/dashboard/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme). Use [Practice mode](https://tornadocash.vip/center/en/demo/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) to try the controls with sample data.
- Compare [TORN price](https://tornadocash.vip/center/en/price/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) with [Network history](https://tornadocash.vip/center/en/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) over the same dates. A price change alone cannot explain a change in activity.
- Check the proposal number in [Governance tracker](https://tornadocash.vip/center/en/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) before adding a deadline from [Voting calendar](https://tornadocash.vip/center/en/calendar/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme). If the vote is extended, update your calendar entry.
- Look for announcements in [Community news](https://tornadocash.vip/center/en/news/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme). If a figure seems out of date, check [Service status](https://tornadocash.vip/center/en/status/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) for delays and recovery times.
- Use [Domain check](https://tornadocash.vip/center/en/security/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) for the public hostname only. In [Contract directory](https://tornadocash.vip/center/en/contracts/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme), match both the network and the full address. A match alone cannot guarantee safety.

### How to interpret a report

Open [Protocol reports](https://tornadocash.vip/center/en/reports/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) and check the timestamps. The windows cover roughly 1, 7 and 30 days. A partial window may be shorter. A missing value means the result is unknown.

For example, if a cumulative counter rises from 1,200 to 1,218, the change is 18 deposits. One person may make several deposits. The figures cover the protocol across interfaces and include estimated withdrawal counts. They cannot tell you how many people used this website.

## Find the right page

| What you want to know | Where to look | What to check |
| --- | --- | --- |
| Is voting still open? | [Governance](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) | Match the proposal number, voting status and deadline. |
| Has a public transaction been included? | [Transaction lookup](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) | Select the original network and look for a receipt. |
| How has pool activity changed? | [Protocol monitor](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) | Compare the same network, pool and time period. |
| Why do two panels disagree? | [Diagnostics](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) | Compare each data source’s last update before interpreting the numbers. |
| Where are my saved items? | [Watchlist](https://tornadocash.vip/following/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) | Check the browser profile in which you saved them. |
| How can I get help? | [Help center](https://tornadocash.vip/help/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) | Search by topic, such as network, wallet or privacy. |

## Three things worth checking

**A missing receipt is inconclusive.** A network mismatch, a pending transaction or a delayed data provider can all produce an empty result. [Walk through a missing receipt](troubleshooting.md#missing-receipt).

**A vote ending does not prove execution.** Look at the proposal record for its current state. A reminder only tells you that a deadline was reached.

**A dashboard count is not a user count.** Public pool activity can come through many interfaces. A single address can appear more than once.

## Telegram and languages

Open [@SBWBOT](https://t.me/SBWBOT) in a private chat, send `/start`, choose your language and select **Open App**. The bot also offers a separate read-only app. If your client cannot display the embedded page, use [the browser version](https://tornadocash.vip/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme).

The interface supports English, 简体中文, Español, Français, Русский, Türkçe and Українська.

## Support and updates

[FAQ and troubleshooting](troubleshooting.md) · [What's available](UPDATES.md) · [Site identity](https://tornadocash.vip/about/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme) · [Business enquiries](https://t.me/duyuesheng)

Never post wallet secrets, Tornado Notes, passwords or private support conversations in a GitHub issue. For documentation corrections, describe the page and the wording that needs attention. Use fictional examples.

## Why do two dashboards show different totals?

Compare the same network and UTC time range. A rolling 24-hour window differs from a calendar day. Check the last synced block before treating missing data as zero.

[Network history ↗](https://tornadocash.vip/center/en/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_readme)
