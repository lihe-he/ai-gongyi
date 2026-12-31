# 免费 AI 与公益中转站｜2026-12-30

> 调研日期：2026-12-30（Asia/Shanghai）；补录：按 12-30 的 GitHub 快照选线，公开接口于 12-31 晚复查。
>
> 今日 10 个 = 4 个新线索 + 6 个复核，仍优先公益 / 半公益与可签到额度，并单列免费 AI 平台。昨日报告在 [2026-12-29 存档](archive/2026-12-29/README.md)，更早见 [2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索（4 个）

| # | 入口 | 目录 / 站方规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [橘子猫 API](https://cat.xpr.qzz.io/) | 12-30 帖称当天 GPT 对话免费、AI 生图 0 元；另有累计签到与进群福利。 | 首页、`/api/status` 200；`system_name=橘子猫 API`、`version=v1.0.0-rc.47-orange-cat.17`、`checkin_enabled=true`、注册 / 密码注册 / 邮箱验证开启、公告 10 条（含“开业福利第三波”）；`/api/v1/settings/public` 404。免费时段与签到数值以站内公告为准。 |
| 2 | [EazyData API](https://eazydata.org/) | 目录 / 社区称累计签到 7 次可领取 $60，模型为 DeepSeek 1017–1214（破甲）。 | 首页、`/api/status` 200；`system_name=EazyData API`、`version=v363-0e215fabe`、注册 / 密码注册 / 邮箱验证 / GitHub OAuth 开启；`/api/v1/settings/public` 404。未读取到独立签到开关，$60 与破甲说法只见目录。 |
| 3 | [Adaption Labs](https://adaptionlabs.ai/) | 12-30 帖称 Google 登录送 $1000 额度、免实名 / 免绑卡；主力 GLM-5.3 Flash、DeepSeek V4.1 Flash，可 API 调用。 | 官网 200；`api.prod.adaptionlabs.ai/api/v1` 返回 `Hello World!`，模型接口 401（需鉴权）；无公开 `/api/status`。$1000、资格与模型仅在论坛帖中，未注册核对。 |
| 4 | [商汤小浣熊](https://xiaohuanxiong.com/) | 12-30 羊毛合集帖称注册送 9000 积分 / 5 亿 Token，DeepSeek 1214 约 200 tok/s，可签到、Magpie 可反代。 | 官网 200（商汤官方 AI 助手）；无公开 `/api/status` 或配置接口。积分、Token 与反代能力只见论坛合集，未登录核对；不是中转站。 |

## 今日复核（6 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 5 | [ChatflowsAI](https://ai.chatflowsai.com/) | 12-29 jliushi 健康检查称注册送 $200、每天签到送 $100；今日继续 200。 | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、注册开放、邮箱验证关闭、LinuxDo OAuth 开启；`invitation_code_enabled=true`，菜单含“每日签到”；`/api/status` 404。赠额与签到金额未登录确认。 |
| 6 | [AgentRouter](https://agentrouter.org/) | 12-29 jliushi 收录称注册即得 $100、1x 倍率、GitHub / LinuxDo 登录。 | 首页、`/api/status` 200；`system_name=Agent Router`、`version=init-20261216-54e56f1d`、GitHub / LinuxDo OAuth 开启、公告 17 条；`/api/v1/settings/public` 404。$100 与签到开关未登录确认。 |
| 7 | [Agentied Free（公益算力卡）](https://free.agentied.top/) | 12-26 论坛称“半公益站每天签到”；由 Agentied API 赞助算力。 | 首页、`/api/status` 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、注册 / 密码注册 / 邮箱验证开启；公告 0 条。签到金额未公开。 |
| 8 | [FlushAPI](https://flushapi.fun/) | 此前目录称注册送 $15、支持 GitHub OAuth、16 个模型与价格公开；12-26 入表。 | 首页、`/api/status` 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 0 条。签到与赠额数值未登录确认。 |
| 9 | [YisamaAPI](https://api.yisama.asia/) | 首页称每天全站共享 1000 万 Token，先到先得；无需会员、按量付费。 | 首页、`/api/status` 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.53-yisama`、`checkin_enabled=true`、注册 / GitHub OAuth 开启、密码注册关闭；公告 20 条。签到额度与共享池到账未登录确认。 |
| 10 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称约 69+ 模型、每日签到 / 任务领额度；旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）。 | 首页、`/api/status` 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`；公告 20 条。签到额度数值未公开；未调用模型验证。 |

## 今日变化 / 排除项

- **数据换额度风险**：`salgr.top`（俄站，帖称最高每日 100 亿 Token，同时提醒“应该卖数据的”）、`Ziro`（文档明确会话用于训练 / 蒸馏）与 `Pirten` 都把免费额度与数据授权绑定；不要用真实项目、客户代码或凭据。`salgr` 的 Telegram 频道验证也未登录确认，不列入。
- **不是 AI 中转**：`catenry.com` 是纯 Rust 图画板软件，帖子只是送 8 折码；`1api.space` 是 Magpie / CPA 云实例；`xiaohuanxiong.com` 是商汤官方 AI 助手，非 API 中转。
- **OmniAI 探活异常**：jliushi 12-30 / 12-31 健康检查将 `sub.omniai.cc` 标为异常；此前公开设置仍要求邀请码；未列入。
- **panxunying 12-30**：35 个站点无新增；Redapi 版本升至 `2.33.5`，AnyRouter 恢复在线但仍返回非 JSON，Happy Code 升至 `0.0.163`。
- **商业促销不优先**：深龙AI 元旦充值、Xoras 回帖送 $5、SAIL、Catenry 等为充值 / 抽奖 / 工具推广，未占今日公益主榜。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、代码和输出用于训练、销售与再许可且不另付报酬；即使部分站点送额很大，也不推荐。
- **共性风险**：第三方站的“站内刀 / Token / credits”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-29 存档](archive/2026-12-29/README.md)；更早见 [2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
