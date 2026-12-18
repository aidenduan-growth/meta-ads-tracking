# Meta Ads 数据追踪课 · v1.0

**Codex Skill** · **Meta Ads** · **中文互动教学** · **虚构数据**

[课程内容](#课程内容)　·　[快速开始](#快速开始)　·　[四种用法](#四种用法)　·　[文件说明](#文件说明)　·　[English](#english)

## 课程内容

顾客付了 40 元买了一个帆布包。浏览器和服务器各报了一次 Purchase，财务应该记多少钱？广告平台有没有重复记账？

**Meta Ads 数据追踪课** 用这笔虚构订单带广告主学完 Meta 网站数据追踪的关键判断。目标是能独立解释一个数字、指出它的局限，并提出一个可以验证的下一步。全程离线可用，不需要连接广告账户。

| 课 | 主题 | 要学会的判断 |
| --- | --- | --- |
| 01 | 一笔付款，两个报告者 | 区分收款次数与报告次数，比较服务端接入方式 |
| 02 | 三种线索，三个问题 | UTM、fbc、fbp 各回答什么，动态参数、同意管理与浏览器存储限制 |
| 03 | 换设备之后 | 邮箱覆盖率不等于匹配率，参数规范化与哈希对照表 |
| 04 | 如何读 EMQ | 评分不是百分比 |
| 05 | 两个覆盖率为什么差很远 | 数量比超过 100% 仍可能漏单 |
| 06 | 有编号，仍可能重复 | 事件名与编号配对、去重时间范围、重复发送来源 |
| 07 | 事件在路上花了多久 | 拆分延迟，警惕只统计已收到的事件 |
| 08 | 谁拿到了广告功劳 | 对齐口径、归因窗口与 ROAS |
| 09 | 换成订阅制产品 | 注册、试用、订阅、续费的口径，支付回调前保存匹配线索 |
| 10 | 怎么确认追踪真的配对了 | 各类检查工具能证明什么，最小验收清单 |

## 快速开始

把本仓库作为一个技能目录放进所用 Agent 的技能目录。以 Codex 为例：

```bash
git clone https://github.com/aidenduan-growth/meta-ads-tracking.git ~/.codex/skills/meta-ads-tracking
```

如果下载的是源码 ZIP，请去掉解压目录名的 `-main` 后缀。然后在对话中调用：

```text
用 $meta-ads-tracking 带我从一笔订单开始学习，每次只问一道题。
```

## 四种用法

| 入口 | 示例提问 |
| --- | --- |
| 从零学习 | 带我从一笔订单开始学习 Meta 数据追踪，每次只问一道题。 |
| 查概念 | fbc 覆盖率是什么意思？为什么不是越接近 100% 越好？ |
| 考试或复习 | 给我出三道关于事件去重的题，我答完再讲评。 |
| 报表带读 | 这是我脱敏后的事件汇总：服务端 Purchase 72 条，浏览器 60 条，EMQ 7.0。帮我看看能确认什么。 |

## 文件说明

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 技能入口，包含四种用法、教学方式与边界 |
| [references/course.md](references/course.md) | 十堂课讲义与 Meta 官方资料链接 |
| [references/practice.md](references/practice.md) | 情景练习题 |
| [references/answers.md](references/answers.md) | 参考答案、合格回答要点与迁移追问 |
| [references/review.md](references/review.md) | 脱敏截图与汇总表的带读方法 |
| [agents/openai.yaml](agents/openai.yaml) | Codex 界面配置，其他客户端可忽略 |
| [LICENSE](LICENSE) | MIT 许可证 |

本仓库根目录是一个 [Agent Skills](https://agentskills.io/specification) 标准目录包。

> **数据安全**　课程与练习全部使用虚构数据。请勿把真实邮箱、哈希、点击串、Cookie、账户截图或广告导出提交到公开仓库。

本技能只做教学和分析，不连接账户、不发送测试事件、不修改广告。独立编写，与 Meta 无官方隶属关系。相关技能：[Meta Ads Standardize](https://github.com/aidenduan-growth/meta-ads-standardize)。

## English

**Meta Ads Tracking** is a Chinese interactive Agent Skill for learning Meta Ads website tracking. It follows one synthetic 40-yuan canvas bag purchase through Meta Pixel and the Conversions API, covering click and browser identifiers, customer information matching and hashing, Event Match Quality, deduplication, reporting delay, order reconciliation and attribution. Two further lessons cover subscription funnels and how to verify a tracking setup.

It offers four entry points: guided lessons, concept explanations, quizzes with answers and follow-up questions, and walkthroughs of anonymized screenshots or summary tables. It works offline, uses synthetic data only, and never connects to an ad account or changes ads.

[Skill instructions](SKILL.md) · [Course](references/course.md) · [Practice](references/practice.md) · [Answers](references/answers.md) · [Report walkthrough](references/review.md) · [Codex interface](agents/openai.yaml)
