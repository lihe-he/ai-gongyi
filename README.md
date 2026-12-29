# 免费 AI 与公益中转站｜2026-12-29

> 调研日期：2026-12-29（Asia/Shanghai）
>
> 今日 10 个 = 4 个新线索 / 回归 + 6 个复核，仍优先公益 / 半公益与可签到额度。昨日报告在 [2026-12-28 存档](archive/2026-12-28/README.md)，更早见 [2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索 / 回归（4 个）

| # | 入口 | 目录 / 站方规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [AgentRouter](https://agentrouter.org/) | jliushi 12-29 健康检查收录：注册即得 $100 额度、1x 倍率，模型含 GPT-6-astra、Opus 5.5、DeepSeek V4.1 Flash；GitHub / LinuxDo 登录。 | 首页、`/api/status` 200；`system_name=Agent Router`、`version=init-20261216-54e56f1d`、GitHub 与 LinuxDo OAuth 开启、17 条公告；`/api/v1/settings/public` 404。$100 与签到开关未登录确认。 |
| 2 | [ChatflowsAI](https://ai.chatflowsai.com/) | jliushi 12-29 健康检查称注册送 $200、每天签到送 $100，模型含 GPT-6.1 Sol、GPT-6.3 Astra、GPT-6 Astra。 | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、注册开放、邮箱验证关闭、LinuxDo OAuth 开启；`invitation_code_enabled=true`（需邀请码），菜单含“每日签到”；`/api/status` 404。赠额与签到金额未登录确认。 |
| 3 | [HeyHub](https://heyhub.cn/) | 12-24 曾列、今日回归。12-29 帖称 Kimi 3.2 Flash 满血版上线；免费无限生图（Image2.6）、新老用户 1 日免费体验卡、DS1214 免费分组、新人 1 元鸡蛋。 | 首页 200；`/api/status` 与 `/api/v1/settings/public` 均 401，未能读取公开配置；优惠只见论坛帖，未登录确认。 |
| 4 | [星驰API公益站](https://t.me/xingchi66bot) | panxunying 12-29 live 转为可读；目录称通过邀请注册可得 $1000 额度、0.25x、可用 GPT6a。入口为 Telegram 机器人。 | Telegram 页面 200；panxunying live 显示 `systemName=星驰API公益站`、`version=0.2.33`、注册 / 密码注册开启、LinuxDo / 账号密码登录；无公开 web 控制台。额度与模型未在机器人内验证。 |

## 今日复核（6 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 5 | [Agentied Free（公益算力卡）](https://free.agentied.top/) | 12-26 论坛称“半公益站每天签到”；由 Agentied API 赞助算力。 | 首页、`/api/status` 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`；公告 0 条。签到金额未公开。 |
| 6 | [FlushAPI](https://flushapi.fun/) | 此前目录称注册送 $15、支持 GitHub OAuth、16 个模型与价格公开；12-26 入表。 | 首页、`/api/status` 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 0 条。签到与赠额数值未登录确认。 |
| 7 | [Hollow API](https://hollowapi.cv/) | 12-22 / 12-26 帖称公益站，注册并验证 Telegram 得额度；12-26 邀请帖称每天 $500 额度、邀请额外 $25。 | 首页、`/api/status` 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`；公告 1 条；`/api/v1/settings/public` 404。每日 $500 与 TG 绑定未登录实测。 |
| 8 | [YisamaAPI](https://api.yisama.asia/) | 首页称每天全站共享 1000 万 Token，先到先得；无需会员、按量付费。 | 首页、`/api/status` 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.53-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 20 条。签到额度与共享池到账未登录确认。 |
| 9 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称约 69+ 模型、每日签到 / 任务领额度；旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）。 | 首页、`/api/status` 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`；公告 20 条。签到额度数值未公开；未调用模型验证。 |
| 10 | [KEY RUO](https://www.keyruo.com/) | 12-24 曾列，12-28 回归；12-28 帖称每天 $600 额度、GPT-6.3 Astra、最高思考与 5 并发。 | 首页、`/api/v1/settings/public` 200；`site_name=KEY RUO`、`version=0.2.33`、注册 / 邮箱验证开启、邀请码关闭、LinuxDo OAuth 开启；`/api/status` 404。每日 $600 与签到开关未登录确认。 |

## 今日变化 / 排除项

- **Ziro 是数据换额度，不是普通公益站**：12-29 帖（42046）称 `ziro.bot.cd` 自研公益站、额度 / 并发递增、邀请制；其 `/docs` 明确写明“完整请求体、系统指令、工具定义与调用、模型回复、会话标识、用量”会被记录并提供给第三方用于训练/蒸馏，注册强制确认且无关闭开关，撤回授权等同注销。不要提交个人项目或敏感代码，未列入今日 10 个。
- **12ZX 注册关闭**：jliushi 12-29 的健康检查列入 `api.12zx.net`；公开 `/api/status` 200，`system_name=12ZX`、`checkin_enabled=true`，但 `register_enabled=false`，新用户无法直接注册，不列入。
- **OpenMinds 仍在榜单**：jliushi 12-29 列表有 `openminds.one`，公开设置 200；但 12-20 已核其公开协议允许将提示词、代码和输出用于训练、销售与再许可且不另付报酬，不推荐。
- **panxunying 12-29**：35 个站点无新增；live 显示星驰转为 `星驰API公益站`、AnyRouter 超时掉线、Happy Code 升至 `0.0.162`。`Pirten` 仍在线但仍是商业编程对话数据授权、非公益。
- **数据条款红线**：`ziro` 的文档把“免费额度”与“编程会话数据用于训练/蒸馏”直接绑定；`Pirten` 也是同类数据授权。凡此类“免费无限”站，先看数据条款再决定，别用主邮箱、真实项目或敏感代码。
- **商业试用不优先**：扬芳鱼（回帖领 5 元）、GrooRoute（回帖 UID 领 5U）、GPTZZZ（新人券 5 元）、极限X LimitX（0.5U 体验码）、Sophteam（手机注册 100 元）、`cubex.h-s.tech`（页面 403）等为促销 / 拉新；未占今日公益主榜。`1api.space` 是 Magpie / CPA 云实例，不是 token 中转，未列入。
- **其他目录更新**：guihua 12-29 新增开源免绑卡 AI 网关 Wireseal（工具，不是中转站）；1sh1ro 增加 MIT License；jliushi 每日健康检查显示 AgentRouter、ChatflowsAI 等 HTTP 200。
- **共性风险**：第三方站的“站内刀 / Token / credits”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-28 存档](archive/2026-12-28/README.md)；更早见 [2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
