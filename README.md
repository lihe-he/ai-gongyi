# 免费 AI 与公益中转站｜2026-12-31

> 调研日期：2026-12-31（Asia/Shanghai）
>
> 今日 10 个 = 5 个新线索 + 5 个复核，仍优先公益 / 半公益与可签到额度，并单列免费 AI 平台。昨日补录报告在 [2026-12-30 存档](archive/2026-12-30/README.md)，更早见 [2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索（5 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [API福利站（apixu）](https://apixu.online/) | 12-31 帖称公益站：注册 $10、首次跑通 +$10、消费达标再加；每天签到连签 7 天最多 $0.5、每晚抽奖、每周消费返 50%（每天上限 $2），全程不用充值。 | 首页、`/api/v1/settings/public` 200；`site_name=API福利站`、`version=0.2.30`、注册开放、邮箱验证关闭、邀请码关闭；`/api/status` 404。签到 / 返利 / 赠额规则来自论坛，未登录确认。 |
| 2 | [明珠Ai](https://mz.rqez.cn/) | 12-31 帖称原明珠中转站：每日签到领 1 亿 DS1214，拉新再得 5 亿，连签 7 天加奖 10 亿；奖励在活动入口领取。 | 首页、公开设置 200；`site_name=明珠Ai`、`version=0.2.25-respchat`、注册 / 邮箱验证开启、邀请码关闭；`/api/status` 404。签到与连签数值只见论坛帖，未登录确认。 |
| 3 | [最全API](https://zuiquangpt.top/) | 12-31 帖称注册送 20、每天签到 10–20，可用 GPT-6.3 Astra；仅 QQ 邮箱注册。 | 首页、`/api/status` 200；`system_name=New API`、`version=v1.0.0-rc.53`、`checkin_enabled=true`、注册 / 密码注册 / 邮箱验证开启、公告 3 条。具体额度未登录确认。 |
| 4 | [LogicBit API](https://logicbitapi.top/) | 12-31 站长帖：年末活动 GPT 0.018x、Claude 0.07x、Gemini 0.08x、国产 0.02x；宣称送 500 刀额度，支持降智检测。 | 首页、`/api/status` 200；`system_name=Logic Bit Api`、`version=v1.0.0-rc.51-logicbit27`、`checkin_enabled=true`、注册 / 密码注册 / 邮箱验证开启、公告 5 条。500 刀规则与签到额度未登录确认。 |
| 5 | [拉咖 API（luckyapi）](https://luckyapi.vip/) | 12-31 聚合帖称“元旦助力送 1000 刀 6.3-astra（第三话）”。 | 首页、`/api/status` 200；`system_name=拉咖 API`、`version=52058fdaa-go1.27.5`、`checkin_enabled=false`、注册 / 密码注册 / 邮箱验证开启、公告 2 条。1000 刀规则未登录确认。 |

## 今日复核（5 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 6 | [ChatflowsAI](https://ai.chatflowsai.com/) | jliushi 12-31 健康检查继续 200；称注册送 $200、每天签到送 $100。 | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、注册开放、邮箱验证关闭、LinuxDo OAuth 开启；`invitation_code_enabled=true`，菜单含“每日签到”；`/api/status` 404。赠额未登录确认。 |
| 7 | [Agentied Free（公益算力卡）](https://free.agentied.top/) | 12-26 论坛称“半公益站每天签到”；由 Agentied API 赞助算力。 | 首页、`/api/status` 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、注册 / 密码注册 / 邮箱验证开启；公告 0 条。签到金额未公开。 |
| 8 | [YisamaAPI](https://api.yisama.asia/) | 首页称每天全站共享 1000 万 Token，先到先得；无需会员、按量付费。 | 首页、`/api/status` 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.53-yisama`、`checkin_enabled=true`、注册 / GitHub OAuth 开启、密码注册关闭；公告 20 条。签到额度未登录确认。 |
| 9 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称约 69+ 模型、每日签到 / 任务领额度；旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）。 | 首页、`/api/status` 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`；公告 20 条。签到额度数值未公开；未调用模型验证。 |
| 10 | [KEY RUO](https://www.keyruo.com/) | 12-24 曾列；12-31 帖称签到 300/天、5 并发、主力 GPT-6.3 Astra、1 积分 = $1。 | 首页、`/api/v1/settings/public` 200；`site_name=KEY RUO`、`version=0.2.33`、注册 / 邮箱验证开启、邀请码关闭、LinuxDo OAuth 开启；`/api/status` 404。签到开关与 300/天未登录确认。 |

## 今日变化 / 排除项

- **数据换额度红线仍在**：`Ziro`（`docs` 写明完整编程会话提供给第三方训练 / 蒸馏，强制授权且无关闭开关）、`Pirten`（商业编程对话数据授权）、`salgr.top`（帖称每日最高 100 亿 Token，同时提示“应该卖数据的”）都属于用数据换额度；不要提交真实项目、客户代码或凭据，不列入。
- **免费鸡蛋 / 跨年推广**：`api.kelaode.si`（克劳德 APi，公开设置 200、LinuxDo OAuth 开启）帖称跨年免费发鸡蛋；`HeyHub` 12-31 再发 Kimi K3.2 Flash、免费无限生图、24h 体验卡；两者未重复占今日 10 个名额。
- **9key / RelayRouter 继续加码**：9key 12-31 帖称每天送 2000 万 Token、共释放 10000 亿；RelayRouter 12-31 发元旦抽奖与 7 天模型折扣。均属商业平台促销，未列主榜。
- **OmniAI 仍异常**：jliushi 12-31 健康检查仍把 `sub.omniai.cc` 标为异常；此前公开设置要求邀请码。
- **panxunying 12-31**：35 个站点无新增；Happy Code 升至 `0.0.166`、万家灯火 `2.33.7`、Claude Agent 更新到 rentals-v95；Pirten 仍在线但非公益。
- **商业活动不优先**：X6AI 抽奖、梦幻 AI 元旦兑换码、`xiaoming.cloudharbor.cloud` 迁移红包、`x6.ai`、Muse 抽奖等均为商业促销 / 抽奖，未占主榜。`逻辑比特 / 最全API / 拉咖` 是低倍率商业站，赠额未登录确认。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、代码和输出用于训练、销售与再许可且不另付报酬；即使送额大，也不推荐。
- **共性风险**：第三方站的“站内刀 / Token / credits”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日补录见 [2026-12-30 存档](archive/2026-12-30/README.md)；更早见 [2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
