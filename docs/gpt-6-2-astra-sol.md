# GPT-6.2 Astra 与 Sol：用途、准入、Codex 切换和 API 价格

> 本文依据 GPT-DUO 已发布页面整理，资料核对日：2026-11-18。原文：[GPT-6.2 Astra／Sol 是什么？Plus 能用吗、怎么用与价格](https://www.gpt-duo.com/blog/gpt-6-2-astra-sol)。本文由 GPT-DUO（AI DUO）维护；维护者经营 AI 订阅相关服务，相关链接可能包含商业信息。本仓库是独立中文资料，不是 OpenAI 官方文档。

## 先看结论

GPT-6.2 Astra 和 GPT-6.2 Sol 是 OpenAI 在美国时间 2026 年 11 月 17 日（北京时间 11 月 18 日凌晨）同时发布的两款模型。Astra 是新的旗舰模型，适合最难的编程、研究和专业文档任务；Sol 是高效通用模型，适合日常编程、写作和多步骤任务。

两款模型面向 ChatGPT Plus、Pro 以及企业、教育版逐步开放，入口在 ChatGPT Work 和 Codex，不会出现在普通 Chat 的模型列表里。开发者可以通过 API 使用 `gpt-6.2-astra` 和 `gpt-6.2-sol`。以 [OpenAI 官方发布公告](https://openai.com/index/introducing-gpt-6-2-astra-sol/)、[ChatGPT Learn 更新说明](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol) 和 [Help Center：ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) 为准。

## Astra 与 Sol 的区别

| 对比项 | GPT-6.2 Astra | GPT-6.2 Sol |
| --- | --- | --- |
| API 模型 ID | `gpt-6.2-astra` | `gpt-6.2-sol` |
| 定位 | 旗舰前沿模型，适合最难的任务 | 高效通用模型，适合日常工作 |
| Codex 典型用法（官方示例） | 跨服务追踪 bug、修复并跑相关测试 | 审 PR、按评审意见修改代码并跑测试 |
| Work 典型用法（官方示例） | 按模板把报告做成幻灯片，对比多来源研究结论 | 把会议记录整理成项目简报 |
| 相比上一代 | 比 GPT-6 Astra 更省 token，API 单价低 20% | 比 GPT-6.1 Sol 更聪明、更高效，API 价格不变 |
| Ultrafast | Pro 500 可用 | Pro 200、Pro 500 可用 |

官方建议：难题、跨多个文件或服务的问题用 Astra；日常编码、写作和常规多步骤任务先用 Sol。用量方面，Help Center 说明 Astra 消耗用量通常比 Sol 快。

API 文档显示，GPT-6.2 Astra 支持文本和图片输入、文本输出，上下文窗口为 1,050,000 tokens，最大输出 128,000 tokens。官方给出的共同点是：完成高难任务时输出 token 更少，所以在同样的套餐用量内可以做更多事。

同日，Codex 负责人 Tibo（@thsottiaux）转发发布并表示，Pro 200 套餐也可以用 GPT-6.2 Sol 的 Ultrafast，他日常最常用的就是 Sol。见 [Tibo 的 X 帖子](https://x.com/thsottiaux/status/2122753991000133943)。

## 哪些套餐能用

- **ChatGPT Plus：可以。** 官方公告写明 Plus、Pro、Enterprise、Edu 用户可以在 ChatGPT Work 和 Codex 中使用。
- **ChatGPT Pro（100／200／500）：可以。** Pro 200 首次可以用 Ultrafast，目前只支持 GPT-6.2 Sol；Pro 500 两款模型都能用 Ultrafast。
- **Business：** ChatGPT Learn 和 Help Center 把 Business 列入可用范围，但官方公告正文没有写 Business。实际以工作区里看到的为准。
- **Enterprise／Edu：** 需要工作区管理员先在设置里启用。
- **普通 Chat：** 这次推送不会把这两款模型加进普通 Chat。要用 GPT-6.2，需要切换到 Work 或 Codex。
- **Free 和 Go：** 官方公布的范围没有提到 Free 和 Go。

Work 和 Codex 共用同一份套餐用量，具体剩余额度和重置时间在设置 → 用量（Settings → Usage）查看。截至 2026-11-18，OpenAI 还没有公布 GPT-6.2 在 Plus 上每 5 小时大约能发多少条消息。旧版 GPT-6 Astra 的估算数据见 [Help Center 用量说明](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)，不能直接当作 GPT-6.2 的条数。

按 Help Center 的说明，普通 Chat 里的 GPT-6 Pro 由 Astra 驱动，但它的可用范围和消息额度跟 Work、Codex 是分开的。Plus 可以在 Work 和 Codex 用 Astra，但 Chat 里没有 GPT-6 Pro。

## 怎么在 Work 和 Codex 中使用

在 ChatGPT Work 中：

1. 登录有 Plus 或 Pro 的账号，打开 Work（网页版、桌面版、手机版都可以）。
2. 新建 Work 对话时，个人套餐默认使用 Sol，推理强度为 Light。
3. 如果看到 Power 滑杆，点开 Advanced 就可以手动选择 Astra 或 Sol，并调整推理强度。

在 Codex 中：

1. 在桌面 App 里，打开模型选择器，选择 GPT-6.2 Astra 或 Sol。
2. 在 Codex CLI 里，先升级到最新版，再输入 `/model` 切换模型。

看不到 GPT-6.2 时，先确认登录的是正确的账号和工作区，并且套餐已经是 Plus 或 Pro，不是 Free 或 Go。桌面 App 通过菜单 → 检查更新升级后重启；Codex CLI 也要升级到最新版。模型是逐步推送的，升级后暂时看不到，可能只是还没推送到该账号。

## API 价格

来源：[OpenAI API Pricing](https://developers.openai.com/api/docs/pricing)、[gpt-6.2-astra 模型页](https://developers.openai.com/api/docs/models/gpt-6.2-astra)、[gpt-6.2-sol 模型页](https://developers.openai.com/api/docs/models/gpt-6.2-sol)。下表为标准、短上下文下每 1M tokens 的单价；调用前应查看实时定价页。

| 每 1M tokens（标准、短上下文） | gpt-6.2-astra | gpt-6.2-sol | gpt-6-astra（参考） |
| --- | ---: | ---: | ---: |
| 输入 | $8 | $2 | $10 |
| 缓存输入 | $0.40 | $0.10 | $1 |
| 输出 | $40 | $10 | $50 |

输入超过 272K tokens 时，输入价格翻倍，输出按 1.5 倍计价；Batch 半价；Ultrafast 到 2027-02-28（太平洋时间）为标准价的 3 倍，之后为 6 倍。

API 按量计费，和 ChatGPT 套餐是两套体系。开通 Plus 或 Pro 不包含 API 额度，API 也不会占用套餐里的 Work 和 Codex 用量。

## 官方公布的指标（摘要）

以下数字都来自 OpenAI 公告，测试设置和对比对象见原文。实际体验会因任务不同而有差异。

- **Agents' Last Exam**（多步骤专业任务）：GPT-6.2 Astra 比 GPT-6 Astra 高 5.2 分，成本不到其三分之一。
- **Terminal-Bench-Science 0.1**：Astra 比 GPT-6 Astra 高 9 个百分点，官方称创新高。
- **GDPval v2**（OpenAI 内部基准）：Astra 比 GPT-6 Astra 高 6.2 个百分点，输出 token 少 22%；Sol 比 GPT-6.1 Sol 高 5.3 分。
- **FrontierCode 2.0**（Cognition）：Sol 与 Astra 只差 0.5 分，成本约为其五分之一（两者都用最高推理强度）。

## 未核实与注意事项

- 截至 2026-11-18，官方还没有公布 GPT-6.2 在 Plus 上每 5 小时的条数估算，请以设置 → 用量页面显示为准，本文不作推定。
- Business 是否在可用范围内，官方公告正文与 Learn／Help Center 的口径不一致，以工作区实际显示为准。
- 模型正在逐步推送，是否能看到取决于套餐、工作区权限和推送进度。

## 官方来源

- [OpenAI：Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/)
- [ChatGPT Learn：GPT-6.2 Astra and Sol](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol)
- [Help Center：ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)
- [Help Center：Managing usage with GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)
- [OpenAI API 定价](https://developers.openai.com/api/docs/pricing)
- [gpt-6.2-astra 模型文档](https://developers.openai.com/api/docs/models/gpt-6.2-astra)
- [gpt-6.2-sol 模型文档](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
- [OpenAI 发布帖](https://x.com/OpenAI/status/2122750124543926515)
- [Tibo 转发帖](https://x.com/thsottiaux/status/2122753991000133943)

> 发布日期、模型访问范围和价格可能变化。请以 OpenAI 最新资料和本人账号显示为准。GPT-DUO 的会员办理条件及人民币价格以对应商品页和结算页为准。ChatGPT Plus 菲区月卡为自动发卡，付款后在 [卡密兑换](https://www.gpt-duo.com/redeem) 页面自助兑换；其他 ChatGPT 充值商品下单后加 QQ 群 392778385 联系客服充值，人工充值通常 6–10 分钟办好。延伸阅读：[GPT-6.2 Astra／Sol 是什么](https://www.gpt-duo.com/blog/gpt-6-2-astra-sol)。
