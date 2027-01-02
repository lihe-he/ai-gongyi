# 免费 AI 与公益中转站｜2027-01-02

> 调研日期：2027-01-02（Asia/Shanghai）
>
> 今日 10 个 = 2 个新线索 + 8 个复核，仍优先公益 / 半公益与可签到额度。昨日报告在 [2027-01-01 存档](archive/2027-01-01/README.md)，更早见 [2026-12-31](archive/2026-12-31/README.md)、[2026-12-30](archive/2026-12-30/README.md)、[2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索（2 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [bytejump（ajaxws）](https://ai.ajaxws.xyz/) | 01-02 帖称注册得 100 刀国模站额度，邀请再送 50 刀，合计 150 刀。 | 首页、`/api/v1/settings/public` 200；`site_name=bytejump`、`version=1.1.33`、`checkin_enabled=true`、注册 / 邮箱验证开启、邀请码关闭、LinuxDo OAuth 关闭；`/api/status` 404。100 + 50 刀与签到额度未登录确认。 |
| 2 | [Team-API（all-in-one.icu）](https://all-in-one.icu/) | 01-02 帖称国产 GLM 全模型免费使用，GLM-5.3 / 5.3-flash / 5.4；地址 all-in-one.icu，密钥回复可见。 | 首页 200，标题为 Team-API 企业级多租户 API 网关 / 开源自托管；`/api/status`、`/api/v1/settings/public` 返回前端 HTML，不是 JSON 配置；密钥与免费模型未登录核实。 |

## 今日复核（8 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 3 | [不 996 API](https://api.bu996.cc/) | 01-01 开业：LINUX SB 一键登录、GPT 福利组 0.039x、1 积分兑 GPT 日卡、站内签到兑日卡。 | 首页、公开设置 200；`site_name=不 996 API`、`version=0.11.0`、注册 / 邮箱验证开启、邀请码关闭；`linuxdo_oauth_enabled=false` 与帖称一键登录口径不同；`/api/status` 返回 HTML，未登录确认。 |
| 4 | [TokenLoop](https://tekii.cn/tokenloop/) | 01-01 帖：纯 Token 互助共享池，免费领 300 积分，无需手机 / 邮箱；可接 DeepSeek、Kimi；积分不充值、不售卖、不可提现。 | 页面 200；API base `https://tekii.cn/tokenloop/v1`；无公开 `/api/status` 或标准配置。共享池需出借闲置包月，注意上游条款与凭据边界，未领取 / 未调用。 |
| 5 | [DJBapi](https://djb.400djb.site/) | 01-01 多帖：注册赠 $0.50、邀请码必填、极低 GPT 倍率，并提醒“不要给站点充值”；01-02 仍有 0.01x 帖。 | 首页 200，页内写“注册赠 $0.50 · 邀请抽奖最高 $100”；`/api/status`、`/api/v1/settings/public` 404（非标准面板）；API base `https://api.400djb.site/v1`。倍率 / 赠额未登录确认；不建议充值。 |
| 6 | [WUMU AI（WŬMÙ）](https://wumuai.com/) | 01-01 新站：GPT 不降智福利组 0.03x、特惠 0.05x 起；加群领 $1、回帖抽 20 张 $5 余额卡。 | 首页、公开设置 200；`site_name=WŬMÙ`、`version=0.2.34`、注册 / 邮箱验证开启、邀请码关闭、LinuxDo OAuth 开启；`/api/status` 404。群内福利未登录确认。 |
| 7 | [VantaAPI](https://vanta.loc.cc/) | 01-01 帖称新公益 DeepSeek 与 GPT 接口、额度管够，但 DeepSeek 暂不稳定。 | 首页、公开设置 200；`site_name=VantaAPI`、`version=0.2.33`、注册 / 邮箱验证开启、邀请码关闭、LinuxDo OAuth 开启；`/api/status` 404。额度与稳定性未登录确认。 |
| 8 | [API福利站（apixu）](https://apixu.online/) | 12-31 帖称公益站：注册 $10、首次跑通 +$10、每天签到、每周消费返 50%、每晚抽奖。 | 首页、公开设置 200；`site_name=API福利站`、`version=0.2.30`、注册开放、邮箱验证关闭、邀请码关闭；`/api/status` 404。签到 / 返利 / 赠额未登录确认。 |
| 9 | [ChatflowsAI](https://ai.chatflowsai.com/) | jliushi 01-02 健康检查继续 200；称注册送 $200、每天签到送 $100。 | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、注册开放、邮箱验证关闭、LinuxDo OAuth 开启；`invitation_code_enabled=true`，菜单含“每日签到”；`/api/status` 404。赠额未登录确认。 |
| 10 | [Agentied Free（公益算力卡）](https://free.agentied.top/) | 12-26 论坛称“半公益站每天签到”；由 Agentied API 赞助算力。 | 首页、`/api/status` 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、注册 / 密码注册 / 邮箱验证开启；公告 0 条。签到金额未公开。 |

## 今日变化 / 排除项

- **01-02 有站点打不开**：`wanai8.com`（帖子称重新开放注册、200tps、DS 1214 / GLM 5.4 / Kimi 3.1）与本环境 TLS 超时、HTTP 502；`404xyz.xyz`（帖称 CapGate 打码公益站开站、有签到）TLS / 超时。均未读取到可核页面，不列入。
- **“公益站恢复上线”帖无公开链接**：01-02 帖 42717 称迁移后恢复、注册送 100 刀、签到 20、邀请双方 50，但注册地址需回复且本环境未取得，无法核实，不列入。
- **all-in-one.icu 待核实**：只从帖中看到 GLM 全模型免费、密钥回帖可见；官网是 Team-API 自托管网关界面，`/api/status`、公开设置均为前端 HTML，无法确认是面向公众的免费服务，也未验证密钥。
- **DJBapi 仍不建议充值**：01-02 帖出现 0.01x（比 01-01 的 0.0001x 略高），但仍以邀请码解锁；站点自身页面只确认注册赠 $0.50，极低倍率与稳定性均未登录验证。
- **数据换额度红线**：`Ziro` 文档明确完整编程会话提供给第三方训练 / 蒸馏、强制授权无开关；`Pirten` 为商业编程对话数据授权；`salgr.top` 帖称最高每日 100 亿 Token，同时提示“应该卖数据的”。均不列入，不提交真实项目、代码或凭据。
- **其他商业推广 / 待核实**：Adaption Labs 01-02 再被推荐 $1000–$1250、9key 01-02 新用户 $0.3 + 1000 万 Token 等均为促销；Adaption 12-30 已列，今日不重复占位。`wanai8` / `404xyz` 未核实。
- **panxunying 01-02**：35 个站点无新增；Happy Code 升至 `0.0.170`、万家灯火 `2.33.8`、Claude Agent 换到新版本；Pirten 仍在线但非公益。jliushi 健康检查 AgentRouter / ChatflowsAI / 12ZX / OpenMinds 200，OmniAI 仍异常。
- **隐私红线仍在**：OpenMinds、Jarvis 的公开协议允许将提示词、代码和输出用于训练、销售与再许可且不另付报酬；即使送额大，也不推荐。
- **共性风险**：第三方站的“站内刀 / Token / credits”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2027-01-01 存档](archive/2027-01-01/README.md)；更早见 [2026-12-31](archive/2026-12-31/README.md)、[2026-12-30](archive/2026-12-30/README.md)、[2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
