# 免费 AI 与公益中转站｜2026-12-27

> 调研日期：2026-12-27（Asia/Shanghai）
>
> 今日 10 个 = 5 个新线索 + 5 个复核，仍优先公益 / 半公益与可签到额度，单列免费 AI 平台。昨日报告在 [2026-12-26 存档](archive/2026-12-26/README.md)，更早见 [2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索（5 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [LLMlux](https://llmlux.com/) | panxunying 12-27 新增。目录称低价按量多模型中转：在架 310 个模型，注册送 ¥0.5 + 每日签到 ¥0.1（累积不清零），邮箱 / Google 登录，原生 Anthropic + OpenAI 双协议。 | 首页、`/pricing`、`/login` 200；`/pricing` 当前显示 268 个模型；`/api/status`、`/api/v1/settings/public` 均 404。签到与赠额只见目录，未登录确认。 |
| 2 | [cdn01（LinkAI）](https://token.cdn01.us/) | 12-27 论坛称公益站，deepseek1214，注册送 $100 + 网页每日签到随机 $0.01–10，需 QQ 群验证。 | 首页、公开设置 200；`site_name=LinkAI`、`version=0.2.32-qqverify`、注册开放、QQ 验证开启、仅 `@qq.com` 邮箱白名单、邀请码关闭；`/api/status` 404，服务条款正文为空。主域 `cdn01.us` 是“哆啦小站”，不是该入口。 |
| 3 | [Vaaya Free LLM API](https://vaaya.ai/free-llm-api) | 12-27 论坛称每天 20 万 Token、GitHub 满 90 天登录、不绑卡；免费 API 覆盖 4 个开源模型。 | 专题页、首页 200：每天 200,000 tokens、4 个开放模型、OpenAI 兼容、免绑卡；GitHub 账号至少 90 天（新号可一次性 ₹99 / $1 验证）；页面称提示词不用于训练，额度按 IST 午夜重置。 |
| 4 | [OpenHands（× micro1）](https://app.all-hands.dev/) | 12-27 论坛实测：填表申请后 $100 credits，GitHub 登录 `app.all-hands.dev` 后在 Billing & Credits 到账；非注册即送。 | `openhands.dev`、`app.all-hands.dev` 200，官网横幅显示 OpenHands 加入 micro1；app 的 `/api/status` 返回 401，需登录查看。活动为论坛实测，申请入口与有效期以官方为准。 |
| 5 | [9key](https://9key.cc/) | 12-27 论坛称新开多商家 Token 聚合交易市场：注册送 2000 万 Token、每日 1000 万、留言再送 1000 万。 | 首页、`/api/status` 200；`system_name=9key`、API base `api.9key.cc`；公开 options 显示 `CheckinEnabled=true`、`FreeTokenEnabled=true`、`FreeTokenInviteBonusTokens=10000000`、`FreeTokenInviteNeedCalls=3`、`FreeTokenInviteDailyLimit=10`；公告 1 条。具体赠额未登录确认；商业平台，不是公益站。 |

## 今日复核（5 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 6 | [Agentied Free（公益算力卡）](https://free.agentied.top/) | 12-26 论坛称“半公益站每天签到”；由 Agentied API 赞助算力。 | 首页、`/api/status` 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`；公告 0 条。签到金额未公开。 |
| 7 | [FlushAPI](https://flushapi.fun/) | 此前目录称注册送 $15、支持 GitHub OAuth、16 个模型与价格公开；12-26 已入表。 | 首页、`/api/status` 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 0 条。签到与赠额数值未登录确认。 |
| 8 | [Hollow API](https://hollowapi.cv/) | 12-22 / 12-26 帖称公益站，注册并验证 Telegram 得额度；12-26 邀请帖称每天 $500 额度、邀请额外 $25；可用 gpt-6.2s / 6.1s / 6.3a。 | 首页、`/api/status` 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`；公告 2 条；`/api/v1/settings/public` 404。每日 $500 与 TG 绑定未登录实测。 |
| 9 | [YisamaAPI](https://api.yisama.asia/) | 首页称每天全站共享 1000 万 Token，先到先得；无需会员、按量付费。 | 首页、`/api/status` 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.52-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 19 条。签到额度与共享池到账未登录确认。 |
| 10 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称约 69+ 模型、每日签到 / 任务领额度；旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）。 | 首页、`/api/status` 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`；公告 20 条。签到额度数值未公开；未调用模型验证。 |

## 今日变化 / 排除项

- **Pirten 再次换皮推广**：12-27 论坛又出现“无限量免费使用 gpt-6.3-astra”帖（41743），实际入口仍是 Pirten；其口径为商业编程对话数据授权合作模式、非公益服务，仅 QQ 邮箱、18+、签署录制与第三方有偿许可。不要为免费额度提交代码、聊天或敏感数据；今日不列入。
- **panxunying 12-27 变化**：站点 34→35，新增 LLMlux；live 显示无限可能 API、DoCode、Mirasim、Claude Agent 恢复，OmniAI 版本变为 `0.2.18-openai-models`，Happy Code 升至 `0.0.161`；Matrix 仍为 502，AnyRouter / AgentRouter 仍返回非 JSON。
- **昨日免费 AI 仍可查**：Sybil `/v1/models` 12-27 返回 104 个模型、101 个标 `unbilled`（12-26 为 109 / 106）；DAEX、Crab AI 公开页仍 200。今日不重复占 10 个名额，免费期与名额以各自页面为准。
- **哈吉喵 / OmniAI 继续活跃**：12-27 哈吉喵多帖把 GPT 倍率写到 0.045x–0.05x，仍靠进群解锁 7 日签到，已在 12-26 主表；OmniAI 12-27 又发“放量免费开闸”帖，公开设置仍 `invitation_code_enabled=true`，昨日已列，今日不重复占位。
- **入口域名注意**：`cdn01.us` 主域是“哆啦小站”，cdn01 公益入口是 `token.cdn01.us`（LinkAI）；`9key.ai` 会跳到 `9key.cc`；`ccwu.cc` 主域仍是 DNSHE 注册页，哈吉喵要用子域 `hajimiaoai.ccwu.cc`。
- **非公益 / 不优先**：9key 是商业 Token 聚合交易市场，OpenHands 是官方 coding agent 的限时申请额度，LLMlux 属低价商业，cdn01 是带 QQ 验证的半公益 / 福利站；不要把“注册送大额”当成长期公益承诺。12-27 的“最全 API 复活”（`zuiquangpt.top`）以邀请奖励为主，未入主表。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、上下文、代码和模型输出用于训练、对外销售和再许可，且不另付报酬；Sybil 帖和 DAEX 实测也分别提示数据可能被存储或用于广告，敏感代码别发。
- **共性风险**：第三方站的“站内刀 / Token / credits”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-26 存档](archive/2026-12-26/README.md)；更早见 [2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
