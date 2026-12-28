# 免费 AI 与公益中转站｜2026-12-28

> 调研日期：2026-12-28（Asia/Shanghai）
>
> 今日 10 个 = 4 个新线索 / 回归 + 6 个复核，仍优先公益 / 半公益与可签到额度，单列免费 AI 平台。昨日报告在 [2026-12-27 存档](archive/2026-12-27/README.md)，更早见 [2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
>
> 只读取公开页面和公开配置；未注册、未登录、未充值、未调用模型。链接全部去掉返利参数，不含 API Key 或邀请码。

## 今日新线索 / 回归（4 个）

| # | 入口 | 目录 / 论坛规则（二手或站方自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 1 | [MX-API](https://api.maixun.icu/) | 12-28 论坛称 GPT 不降智低至 0.03x；注册送体验金 + 每日签到领额度；聚合 Claude、Gemini、DeepSeek、Kimi、GLM 等主流模型。 | 首页、`/api/v1/settings/public` 200；`site_name=MX-API`、`version=0.2.32-fusion-v2.32.3`、注册 / 邮箱验证开启、邀请码关闭、`checkin_enabled=true`；`/api/status` 404。签到金额与体验金数未公开。 |
| 2 | [OpenMo](https://openmo.dev/) | 12-28 论坛称注册送 $1，DSH 可用 500–600M Token；注册后进入“好友邀请”界面领取余额。 | 首页、公开设置 200；`site_name=OpenMo`、`version=0.2.33-us.7`、注册 / 邮箱验证开启、邀请码关闭；`/api/status` 404。官网称 ZDR：API 提示词与补全不存储、不用于训练。$1 领取方式与到账未登录确认。 |
| 3 | [RelayRouter](https://relayrouter.app/) | 12-28 帖称限时免费 GPT-6 Luna、GPT-4o、deepseek-v4.1-flash、gemini-3.5-flash-lite；Agent 客户端装上即用；回帖留 ID 再送 $0.5，每账号限领一次。 | 首页、`/api/status` 200；`system_name=RelayRouter`、`version=20261228-185353`、`checkin_enabled=false`、`email_verification=true`、GitHub / LinuxDo OAuth 开启；`/api/v1/settings/public` 404。免费模型与 $0.5 规则只见论坛 / 活动页，未登录确认。 |
| 4 | [KEY RUO](https://www.keyruo.com/) | 12-24 曾列，今日回归；12-28 帖称每天 $600 额度、可调用 GPT-6.3 Astra，支持最高思考与 5 并发。 | 首页、`/api/v1/settings/public` 200；`site_name=KEY RUO`、`version=0.2.33`、注册 / 邮箱验证开启、邀请码关闭、LinuxDo OAuth 开启；`/api/status` 404。每日 $600 与签到开关未登录确认。 |

## 今日复核（6 个）

| # | 入口 | 目录 / 站方规则（二手或自述） | 本次公开核验 / 门槛 |
| ---: | --- | --- | --- |
| 5 | [Agentied Free（公益算力卡）](https://free.agentied.top/) | 12-26 论坛称“半公益站每天签到”；由 Agentied API 赞助算力。 | 首页、`/api/status` 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`；公告 0 条。签到金额未公开。 |
| 6 | [FlushAPI](https://flushapi.fun/) | 此前目录称注册送 $15、支持 GitHub OAuth、16 个模型与价格公开；12-26 入表。 | 首页、`/api/status` 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 0 条。签到与赠额数值未登录确认。 |
| 7 | [Hollow API](https://hollowapi.cv/) | 12-22 / 12-26 帖称公益站，注册并验证 Telegram 得额度；12-26 邀请帖称每天 $500 额度、邀请额外 $25。 | 首页、`/api/status` 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`；公告 2 条；`/api/v1/settings/public` 404。每日 $500 与 TG 绑定未登录实测。 |
| 8 | [YisamaAPI](https://api.yisama.asia/) | 首页称每天全站共享 1000 万 Token，先到先得；无需会员、按量付费。 | 首页、`/api/status` 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.52-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 19 条。签到额度与共享池到账未登录确认。 |
| 9 | [VSLLM（维云模型开放平台）](https://vsllm.cc/) | 目录称约 69+ 模型、每日签到 / 任务领额度；旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）。 | 首页、`/api/status` 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`；公告 20 条。签到额度数值未公开；未调用模型验证。 |
| 10 | [Sybil Hub](https://sybil.com/) | 12-26 入表；官网仍写 `Free until Jan 1`，论坛称全模型限免至北京时间 2027-01-02 01:00。 | 官网 200；`api.hub.sybil.com/v1/models` 200，12-28 模型列表 74 个、71 个标 `unbilled`（12-27 为 104 / 101，12-26 为 109 / 106）。免费期与并发以官网为准。 |

## 今日变化 / 排除项

- **Jarvis 再次活跃，但隐私红线未变**：12-28 帖称邮箱注册首签 $300、每日签到 $300–$420，支持 GPT-6.3 Astra；其公开设置 200（`site_name=贾维斯公益站`）。但 12-20 已核其公开协议允许将提示词、代码和输出用于训练、销售与再许可且不另付报酬，不列入公益推荐。
- **“纯公益服”是游戏**：12-28 帖（41864）的 `zjp.cc` 实际是“淼世界”游戏私服，送的是游戏代金券，与 AI 无关，不列入。
- **MoMa 未核实**：12-28 帖称 10086.cn 模型广场可领 2500 万 Token，但本环境 `moma.10086.cn` 等子域连接失败，主站未找到对应入口，无法确认地址与活动规则，不列入。
- **panxunying 12-28**：35 个站点无新增；live 显示 Matrix 恢复（502→apiOk），Redapi / 万家灯火版本升至 `2.32.6`，KEY RUO `0.2.33`，Pirten 的系统名改为英文但仍在线、仍非公益。无新站。
- **商业促销不优先**：`Aowu-AI.MOE`、`CiYuan2API`、Alpha Code 第二期等为充值赠送或低价商业推广；`openmo.dev` 的 ZDR 是站方页面声明，未登录无法验证实际数据处理；`MX-API` 也是低价商业站，签到金额未公开。
- **免费 AI 持续缩水**：Sybil 模型数从 109→104→74（`unbilled` 106→101→71），`DAEX` 等免费额度也可能随时变化；不要把限时免费当成稳定供给。
- **Pirten 仍未列入**：panxunying 仍显示其在线，但站方口径是商业编程对话数据授权、非公益；仅 QQ 邮箱、18+、签署录制与第三方有偿许可。不要为免费额度提交代码或敏感数据。
- **共性风险**：第三方站的“站内刀 / Token / credits”通常不是现金，可能与美元没有公开换算；随时会限流、改规则或关站。不要大额预付、不要用主邮箱和复用密码、不要批量注册 / 自动刷签到 / 邀请造假 / 转售或共享账号；提示词和代码会经过中转站及其上游。

## 来源与存档

- 今日公开接口核验、GitHub 提交版本、论坛帖和排除记录见 [SOURCES.md](SOURCES.md)。
- 昨日 10 个入口见 [2026-12-27 存档](archive/2026-12-27/README.md)；更早见 [2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 今日没有注册、登录、充值或调用模型；额度数字主要来自第三方目录、社区帖子和站方公开页，不能视为到账或稳定性保证。HTTP 200 只表示本次读取时页面可访问。
