# 免费 AI 与公益中转站｜2026-12-26

> 调研日期：2026-12-26（Asia/Shanghai）
>
> 今日 10 个 = 5 个新线索 / 夜间补录 + 5 个复核，仍优先公益 / 半公益与可签到额度，并单列免费 AI 平台。昨日报告在 [2026-12-25 存档](archive/2026-12-25/README.md)，更早见 [2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索 / 夜间补录（5 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [Sybil Hub](https://sybil.com/) | 12-25 晚论坛称全模型限免至北京时间 2027-01-02 01:00，111 个模型；Google / 邮箱注册、无需绑卡；前 3 天并发 2；免费期请求可能被站方存储。 | 官网、`api.hub.sybil.com/v1/models` 200；官网横幅写 `Free until Jan 1`；模型列表实测 109 个、106 个标 `unbilled`。免费期限 / 并发 / 存储提示以帖为准；敏感代码不要发。 |
| 2 | [DAEX](https://daex.dev/) | 12-25 晚论坛实测：Free 档每月 500 credits；Small 云电脑看广告不限时；免费模型含 GPT-5.6 Luna、DeepSeek V4.1 Flash 1214、GLM 5.3、Grok 4.7、Kimi K3、MiniMax M3 等，每日刷新；GitHub 登录，老号不绑卡，只授权单个不重要仓库。 | 官网 200：`Free $0/mo`、500 credits/月、Free Models 无需 AI 账号或 Key、每日刷新。论坛提醒新 GitHub 号（未满 30 天）可能需绑卡、免费模型合作方 Gravity 可能收集聊天改善广告；广告 / 免费模型开关未登录验证。 |
| 3 | [Crab AI](https://crab-ai.net/) | 12-25 晚论坛称暖冬福利：全站用户可免费调用 `gpt-6.2-astra`、`gpt-6.2-sol`；OpenAI 官渠-Gift 渠道每人限 200 次成功请求、5 RPM（是否每日重置未说明）。 | 首页、`/api/v1/settings/public` 200；`site_name=Crab ai`、`version=0.3.8-custom.0ce712c86`、注册开放、邮箱验证开启、邀请码关闭、LinuxDo OAuth 开启；`/api/status` 404。免费额度与 5 RPM 只见于论坛帖，未登录确认。 |
| 4 | [Agentied Free（公益算力卡）](https://free.agentied.top/) | 12-26 论坛称“半公益站每天签到”，指向由 Agentied API 赞助算力的 Agentied Free。 | 首页、`/api/status` 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`；公告 0 条。签到金额未公开，未登录确认。 |
| 5 | [哈吉喵](https://hajimiaoai.ccwu.cc/) | 12-26 论坛称注册送 $5、邀请送 $3，倍率低至 0.055x；进群私聊站长解锁 7 日签到（总计额度 17），邀请好友解锁永久签到；需开梯子。 | 子域首页、`/api/v1/settings/public` 200；`site_name=哈吉喵`、`version=0.2.25`、注册 / 邮箱验证开启、邀请码关闭；`/api/status` 404。主域 `ccwu.cc` 仍为 DNSHE 公共域名注册页，签到解锁条件以群内 / 站内为准。 |

## 今日复核（5 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 6 | [FlushAPI](https://flushapi.fun/) | 此前目录称注册送 $15、支持 GitHub OAuth，16 个模型与价格公开；昨日为候补，今日入表。 | 首页、`/api/status` 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 0 条。签到与赠额数值未登录确认。 |
| 7 | [Hollow API](https://hollowapi.cv/) | 12-22 / 12-26 帖称公益站，注册并验证 Telegram 得额度；12-26 邀请帖称每天 $500 额度、邀请额外 $25；可用 gpt-6.2s / 6.1s / 6.3a。 | 首页、`/api/status` 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`；公告 2 条。每日 $500、TG 绑定与邀请奖励未登录实测。 |
| 8 | [极速AI中枢](https://api-fast.com/) | 12-25 站长帖称发兑换码、0.04x 起、签到再省；12-26 帖称活动整改：200 份体验金随机抽送，新用户兑换送 2D 体验金，全模型 0.03x~0.4x 起。 | 首页、`/api/v1/settings/public` 200；`site_name=极速AI中枢`、`version=0.2.32`、注册 / 邮箱验证开启、邀请码关闭；`/api/status` 404。兑换码与签到规则未登录确认。 |
| 9 | [YisamaAPI](https://api.yisama.asia/) | 首页称每天全站共享 1000 万 Token，先到先得；无需会员、按量付费。 | 首页、`/api/status` 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.52-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 19 条。签到额度与共享池到账未登录确认。 |
| 10 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称约 69+ 模型、每日签到 / 任务领额度；旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）。 | 首页、`/api/status` 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`；公告 20 条。签到额度数值未公开；未调用模型验证。 |

## 今日变化 / 排除项

- **Pirten 仍不列公益**：panxunying 12-26 数据仍有 Pirten，站方口径仍是商业编程对话数据授权合作模式，非公益服务；不要为免费额度提交代码、聊天或敏感数据。其 live 探活 12-26 显示在线，但性质未变。
- **自动探活变化**：panxunying 12-26 的 live 中，无限可能 API、DoCode、Mirasim、Claude Agent 超时掉线，Matrix 返回 502；AnyRouter、AgentRouter 返回非 JSON。`FlushAPI` 恢复正常（200，签到开启），今日已纳入复核。
- **OmniAI 重新开闸**：12-25 晚“Omni公益站”帖中的短链实际跳转到 `sub.omniai.cc`，即昨日已列 OmniAI；公开设置 200 但 `invitation_code_enabled=true`，帖称新人默认 $88、首次调用后 $800 等，未登录确认，今日不重复占位。
- **群内发鸡蛋不列主榜**：`ai.vincentjia.kdns.fr`、`api.2token.org` 首页 / 设置可访问，但均靠 QQ 群发 1B Token 或临时鸡蛋，前者还称会删号，属于临时群福利，不是公开稳定的公益签到站。
- **商业优惠不优先**：`mzlynk.top`（工单申请测试额度）、`laomaai.xyz`（注册 $5、充值赠送）、NexusV / 真CC（免费 FAST 与低价混合）、`oranexa.top`（抽奖 / 低价渠道）等属于商业促销或抽奖，未占今日公益主榜；`ccwu.cc` 主域仍是 DNSHE 注册页，勿把主域当 AI 站。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、上下文、代码和模型输出用于训练、对外销售和再许可，且不另付报酬；Sybil 帖和 DAEX 实测也分别提示数据可能被存储或用于广告，敏感代码别发。
- **共性风险**：第三方站的“站内刀 / 积分 / 额度”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-25 存档](archive/2026-12-25/README.md)；更早见 [2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
