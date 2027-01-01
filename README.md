# 免费 AI 与公益中转站｜2027-01-01

> 调研日期：2027-01-01（Asia/Shanghai）
>
> 今日 10 个 = 5 个新线索 + 5 个复核，仍优先公益 / 半公益与可签到额度，并单列免费 AI 平台。昨日报告在 [2026-12-31 存档](archive/2026-12-31/README.md)，更早见 [2026-12-30](archive/2026-12-30/README.md)、[2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索（5 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [不 996 API](https://api.bu996.cc/) | 01-01 开业帖：LINUX SB 一键登录；GPT 福利组 0.039x，1 积分兑 GPT 日卡（首批 100 张），进群再领 $2 通用码；站内福利中心每天签到攒积分兑日卡（活动 01-01–01-30）。 | 首页、`/api/v1/settings/public` 200；`site_name=不 996 API`、`version=0.11.0`、注册 / 邮箱验证开启、邀请码关闭；`/api/status` 返回 HTML 入口而非 JSON。公开设置的 `linuxdo_oauth_enabled=false` 与帖称一键登录口径不同；日卡与签到未登录确认。 |
| 2 | [TokenLoop](https://tekii.cn/tokenloop/) | 01-01 帖：纯 Token 互助共享池，点击免费领 300 积分，无需手机 / 邮箱；可用 DeepSeek V4.1 Flash 1214、Kimi K3.2 Flash，OpenAI / Anthropic 兼容；积分不充值、不售卖、不可提现，邀请或出借闲置包月可再得积分。 | 页面 200；API base `https://tekii.cn/tokenloop/v1`；无公开 `/api/status` 或标准配置接口。页面称调用失败预扣积分自动退回、用完即停；未领取 / 未调用验证。 |
| 3 | [DJBapi](https://djb.400djb.site/) | 01-01 多帖：新用户 $0.50 站内余额、邀请码必填、解锁 0.0001x 满血 GPT；多帖明确“不要给站点充值”。官网页称注册赠 $0.50、邀请抽奖最高 $100。 | 首页 200；`/api/status`、`/api/v1/settings/public` 404（非标准面板），未读取公开开关；API base 为 `https://api.400djb.site/v1`。极低倍率与赠额仅见帖子 / 官网页，未登录确认；不建议充值。 |
| 4 | [WUMU AI（WŬMÙ）](https://wumuai.com/) | 01-01 新站开业：GPT 不降智限时福利组 0.03x、特惠 0.05x、Pro 混池 0.08x 起；加 QQ / TG 群找客服领 $1 体验，回帖另抽 20 张 $5 余额卡。 | 首页、`/api/v1/settings/public` 200；`site_name=WŬMÙ`、`version=0.2.34`、注册 / 邮箱验证开启、邀请码关闭、LinuxDo OAuth 开启；`/api/status` 404。群内 $1 与抽奖未登录确认。 |
| 5 | [VantaAPI](https://vanta.loc.cc/) | 01-01 帖称新公益 DeepSeek 与 GPT 接口，额度管够，但 DeepSeek 暂不稳定。 | 首页、公开设置 200；`site_name=VantaAPI`、`version=0.2.33`、注册 / 邮箱验证开启、邀请码关闭、LinuxDo OAuth 开启；`/api/status` 404。额度与稳定性未登录确认。 |

## 今日复核（5 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 6 | [API福利站（apixu）](https://apixu.online/) | 12-31 帖称公益站：注册 $10、首次跑通 +$10、每天签到连签 7 天最多 $0.5、每晚抽奖、每周消费返 50%（每天上限 $2）。 | 首页、公开设置 200；`site_name=API福利站`、`version=0.2.30`、注册开放、邮箱验证关闭、邀请码关闭；`/api/status` 404。签到 / 返利 / 赠额未登录确认。 |
| 7 | [ChatflowsAI](https://ai.chatflowsai.com/) | jliushi 01-01 健康检查继续 200；称注册送 $200、每天签到送 $100。 | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、注册开放、邮箱验证关闭、LinuxDo OAuth 开启；`invitation_code_enabled=true`，菜单含“每日签到”；`/api/status` 404。赠额未登录确认。 |
| 8 | [Agentied Free（公益算力卡）](https://free.agentied.top/) | 12-26 论坛称“半公益站每天签到”；由 Agentied API 赞助算力。 | 首页、`/api/status` 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、注册 / 密码注册 / 邮箱验证开启；公告 0 条。签到金额未公开。 |
| 9 | [YisamaAPI](https://api.yisama.asia/) | 首页称每天全站共享 1000 万 Token，先到先得；无需会员、按量付费。 | 首页、`/api/status` 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.58-yisama`、`checkin_enabled=true`、注册 / GitHub OAuth 开启、密码注册关闭；公告 20 条。签到额度未登录确认。 |
| 10 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称约 69+ 模型、每日签到 / 任务领额度；旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）。 | 首页、`/api/status` 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`；公告 20 条。签到额度数值未公开；未调用模型验证。 |

## 今日变化 / 排除项

- **DJBapi 风险提示**：多帖以“$0.5 + 0.0001x ≈ $5000 用量”吸引注册，同时明确“不要给站点充值”；邀请码必填。极低倍率不可持续，可能随时改规则 / 关站；未登录验证，勿充值、勿提交敏感代码。
- **TokenLoop 共享边界**：共享池靠出借包月订阅换积分，页面还提供本机插件接入说明；出借主账号可能违反上游条款并暴露会话凭据。不要把主账号 / 工作订阅挂入，只做轻量备用；积分不是现金，不可充值、不可提现。
- **数据换额度红线**：`Ziro` 文档明确完整编程会话提供给第三方训练 / 蒸馏、强制授权无开关；`Pirten` 为商业编程对话数据授权；`salgr.top` 帖称最高每日 100 亿 Token，同时提示“应该卖数据的”。均不列入，不提交真实项目、代码或凭据。
- **其他 01-01 线索**：Adaption Labs 再被推荐（$1000、免绑卡、官网 200，未重复占位）；`adminpix.com` 是私人 AI 画室界面，页面需先添加中转站和模型，是否自带免费生图额度未确认；`Omni 公益站` 邀请 5 人进 VIP 的短链未解析，OmniAI 健康检查仍异常。
- **panxunying 01-01**：35 个站点无新增；Redapi 升至 `2.33.8`、OmniAI 版本 `0.2.18`、Happy Code `0.0.167`；Pirten 仍在线但非公益。jliushi 健康检查 AgentRouter / ChatflowsAI / 12ZX / OpenMinds 为 200，OmniAI 仍异常。
- **未入主表的商业促销**：WUMU 抽奖、RelayRouter 元旦留 ID、SAIL 抽奖、NexoToken 抽奖、WorkBuddy 限免、智谱 7 天积分等；优惠 / 抽奖不是公益承诺。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、代码和输出用于训练、销售与再许可且不另付报酬；即使送额大，也不推荐。
- **共性风险**：第三方站的“站内刀 / Token / credits”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-31 存档](archive/2026-12-31/README.md)；更早见 [2026-12-30](archive/2026-12-30/README.md)、[2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
