# 2026-12-30 来源与核验记录（补录）

## 范围与方法

- 调研日期：2026-12-30（Asia/Shanghai）；**补录**：站点线索按 12-30 GitHub 快照选取，公开页面 / 接口于 12-31 晚复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益与可签到额度，并单列免费 AI 平台；历史报告见 [2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-30 线索 / 12-31 复核结果 |
| --- | --- | --- |
| 橘子猫 API | https://cat.xpr.qzz.io/ · https://cat.xpr.qzz.io/api/status | 首页、状态接口 200；`system_name=橘子猫 API`、`version=v1.0.0-rc.47-orange-cat.17`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 10 条；`/api/v1/settings/public` 404。 |
| EazyData API | https://eazydata.org/ · https://eazydata.org/api/status | 首页、状态接口 200；`system_name=EazyData API`、`version=v363-0e215fabe`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、`github_oauth=true`；`/api/v1/settings/public` 404；状态中未返回独立签到开关。 |
| Adaption Labs | https://adaptionlabs.ai/ · https://api.prod.adaptionlabs.ai/api/v1 | 官网 200（Adaptive AI That Continuously Learns）；API 根路径 200 返回 `Hello World!`，`/models` 401（需鉴权）；无公开 `/api/status`。 |
| 商汤小浣熊 | https://xiaohuanxiong.com/ | 官网 200（商汤小浣熊官方 AI 助手）；无公开 `/api/status` 或配置接口。 |
| ChatflowsAI | https://ai.chatflowsai.com/ · https://ai.chatflowsai.com/api/v1/settings/public | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、`registration_enabled=true`、`email_verify_enabled=false`、`invitation_code_enabled=true`、`linuxdo_oauth_enabled=true`；菜单含 `daily-checkin`；`/api/status` 404。 |
| AgentRouter | https://agentrouter.org/ · https://agentrouter.org/api/status | 首页、状态接口 200；`system_name=Agent Router`、`version=init-20261216-54e56f1d`、`email_verification=false`、`github_oauth=true`、`linuxdo_oauth=true`、公告 17 条；`/api/v1/settings/public` 404。 |
| Agentied Free | https://free.agentied.top/ · https://free.agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 0 条。 |
| FlushAPI | https://flushapi.fun/ · https://flushapi.fun/api/status | 首页、状态接口 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 0 条。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页、状态接口 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.53-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 20 条。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`、公告 20 条。 |

## GitHub 快照（12-30 历史提交）

以下为 2026-12-30 当日的 GitHub 快照；SHA 为截至 2026-12-30 23:59（Asia/Shanghai）的 `main` 最新提交。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `3fbd9648c122b113a3110f820c6f8ab617278576` | 35 个站点，无新增；Redapi `2.33.5`；AnyRouter 恢复在线但仍非 JSON；Happy Code `0.0.163`；Pirten 仍在线。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `6a108c9bbd7206c9fec830b9d97933be8ef0ff58` | 31 个站点，无新增；本次未更新。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `0879a55890bf961fbd2c4ce3f619b99291b66040` | 12-30 健康检查：AgentRouter、ChatflowsAI、12ZX 等 HTTP 200；OmniAI 标为异常。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `86beb822c6818bb3bb9da36abe33944b10bdba95` | 18 个站点，无新增；自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `1572d773d466e0980dd22f01ae1e039cb25a1ffa` | 论坛聚合：744 条 topic、84 条 featured；12-30 创建 69 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `8af9f13dc60b517d998a410a9e87440c4efc9faa` | 上次新增 Wireseal；本次未更新。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `24c6451202445c41bb930ecb575f2c8e92141e5c` | MIT License；81 个站点数据未变。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛与目录线索

- 论坛源与 12-20 至 12-29 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-30 新线索：橘子猫 https://linux.sb/topic/42284 、https://linux.sb/topic/42292 ；Adaption Labs https://linux.sb/topic/42320 、https://linux.sb/topic/42297 、https://linux.sb/topic/42270 ；小浣熊 / 羊毛合集 https://linux.sb/topic/42280 ；EazyData https://www.nextbuf.com/t/809 ；每日签到 1 亿 Token https://linux.sb/topic/42312 。
- 12-30 其他被提及：俄站 Salgrouter https://linux.sb/topic/42281 、https://linux.sb/topic/42265 、https://linux.sb/topic/42294 ；0.06x 公益站合集 https://linux.sb/topic/42309 ；Catenry 画板 https://linux.sb/topic/42283 ；SophNet https://linux.sb/topic/42225 ；DeepSeek 签到 1 亿 https://linux.sb/topic/42312 ；12-31 后续线索见 12-31 存档。
- linux.sb 页面未登录可读；linux.do 对脚本返回 403（Cloudflare），未绕过，相关帖只依据聚合标题与摘要。论坛聚合只提供标题、链接和标签，未登录逐帖核验全部正文。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Salgrouter / Ziro / Pirten | `salgr.top` 首页需 Telegram 频道验证，帖称最高每日 100 亿 Token 并提醒“应该卖数据的”；`ziro.bot.cd/docs` 明确会话用于训练 / 蒸馏且强制授权；`Pirten` 同类数据授权。 | 不列入；数据换额度红线，勿提交真实项目 / 代码 / 凭据。 |
| Catenry | `catenry.com` 是纯 Rust 图画板软件，帖只送 8 折码，不是 AI 服务。 | 不列入。 |
| 小浣熊 | `xiaohuanxiong.com` 是商汤小浣熊官方 AI 助手；羊毛帖称注册 9000 积分 / 5 亿 Token、可签到、Magpie 反代。 | 列入免费 AI 线索，但非中转；金额与反代未登录核对。 |
| OmniAI | jliushi 12-30 健康检查标 `sub.omniai.cc` 为异常；公开设置此前要求邀请码。 | 不列入；持续观察。 |
| panxunying 12-30 | 35 站无新增；AnyRouter 恢复在线但非 JSON；Happy Code `0.0.163`；Pirten 仍在线。 | 记录；无新增公益站。 |
| 橘子猫 | 12-30 帖称当日免费 GPT / 生图；状态 200，`checkin_enabled=true`，公告 10 条（含 12-31 更新）。 | 列入新线索；免费时段以站内公告为准。 |
| EazyData | 状态 200，注册 / 邮箱 / GitHub OAuth 开启；无独立签到字段；帖称连签 7 次 $60。 | 列入；金额 / 签到未登录确认。 |
| Adaption Labs | 官网 200；API 根 200、models 401；帖称 Google 登录送 $1000、免绑卡。 | 列入免费 AI 线索；额度与资格未注册确认。 |
| ChatflowsAI / AgentRouter | jliushi 12-30 健康检查均为 HTTP 200；公开设置 / 状态 200。 | 列入复核。 |
| 商业促销 | 深龙AI 元旦充值、Xoras 回帖送 $5、SAIL、小浣熊外其他 0.06x 站合集等为充值 / 抽奖 / 返佣推广。 | 不占今日公益主榜。 |
| OpenMinds / Jarvis | 12-20 已核：公开协议允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、Token、积分、credits 等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- 补录报告的公开接口于 12-31 复查；12-30 当时的页面可能已变化，时间敏感活动以站内公告为准。
