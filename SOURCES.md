# 2026-12-29 来源与核验记录

## 范围与方法

- 调研时间：2026-12-29（Asia/Shanghai）；接口状态为当日晚间最后复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益与可签到额度；历史报告见 [2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-29 读取结果 |
| --- | --- | --- |
| AgentRouter | https://agentrouter.org/ · https://agentrouter.org/api/status | 首页、状态接口 200；`system_name=Agent Router`、`version=init-20261216-54e56f1d`、`email_verification=false`、`github_oauth=true`、`linuxdo_oauth=true`、公告 17 条；`/api/v1/settings/public` 404。 |
| ChatflowsAI | https://ai.chatflowsai.com/ · https://ai.chatflowsai.com/api/v1/settings/public | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、`registration_enabled=true`、`email_verify_enabled=false`、`invitation_code_enabled=true`、`linuxdo_oauth_enabled=true`；自定义菜单含 `daily-checkin`；`/api/status` 404。 |
| HeyHub | https://heyhub.cn/ | 首页 200；`/api/status`、`/api/v1/settings/public` 均 401，未读取到公开配置；12-29 论坛帖称免费 Kimi 3.2 Flash、生图、1 日体验卡、DS1214 免费分组。 |
| 星驰API公益站 | https://t.me/xingchi66bot | Telegram 页面 200（星驰管家）；panxunying 12-29 live：`systemName=星驰API公益站`、`version=0.2.33`、`registerOpen=true`、`passwordRegister=true`、`loginMethods=[LinuxDO, 账号密码]`；无公开 web 面板。 |
| Agentied Free | https://free.agentied.top/ · https://free.agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 0 条。 |
| FlushAPI | https://flushapi.fun/ · https://flushapi.fun/api/status | 首页、状态接口 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 0 条。 |
| Hollow API | https://hollowapi.cv/ · https://hollowapi.cv/api/status | 首页、状态接口 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=false`、公告 1 条；`/api/v1/settings/public` 404。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页、状态接口 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.53-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 20 条；首页称每日全站共享 1000 万 Token。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`、公告 20 条。旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）；未调用模型验证。 |
| KEY RUO | https://www.keyruo.com/ · https://www.keyruo.com/api/v1/settings/public | 首页、公开设置 200；`site_name=KEY RUO`、`version=0.2.33`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=true`；`/api/status` 404。 |

## GitHub 快照

以下仓库在 2026-12-29 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `c9a61609241bdad40e51e5278cacfbc9d420ccc5` | 35 个站点，无新增；live 中星驰可读为“星驰API公益站”，AnyRouter 超时掉线，Happy Code `0.0.162`；Pirten 仍在线。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `6a108c9bbd7206c9fec830b9d97933be8ef0ff58` | 31 个站点，无新增；本次未更新。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `b9c2038e31212499835a45aa67f9b5c268c841c7` | 12-29 更新健康检查：AgentRouter、ChatflowsAI、OmniAI、12ZX API、OpenMinds 均 HTTP 200；前两者用于今日线索。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `8a3b28f7d4b4255fb36937e4a15b24572546411a` | 18 个站点，无新增；自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `3629e7a296e27b2e6008f8aa3f06e43e29ef0eb1` | 论坛聚合：764 条 topic、87 条 featured；12-29 创建 45 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `8af9f13dc60b517d998a410a9e87440c4efc9faa` | 新增开源免绑卡 AI 网关 Wireseal（工具，不是中转站）。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `24c6451202445c41bb930ecb575f2c8e92141e5c` | 新增 MIT License；81 个站点数据未变。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛与目录线索

- 论坛源与 12-20 至 12-28 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-29 新线索：HeyHub https://linux.sb/topic/42078 ；扬芳鱼 https://linux.sb/topic/42013 ；极限X LimitX https://linux.sb/topic/42021 ；GrooRoute https://linux.sb/topic/42055 ；GPTZZZ https://linux.sb/topic/42047 ；Ziro https://linux.sb/topic/42046 ；1API https://linux.do/t/topic/3445834 ；h-s https://linux.sb/topic/42134 。
- 12-29 其他被提及：深龙AI 跨年充值 https://linux.sb/topic/42085 ；Sophteam https://linux.sb/topic/42044 ；Akari https://linux.sb/topic/42111 ；Muse 抽奖 https://www.nodeloc.com/t/124480 ；免费平台汇总 https://linux.sb/topic/41971 。
- 12-29 jliushi 健康检查：AgentRouter https://agentrouter.org/ · ChatflowsAI https://ai.chatflowsai.com/ · 12ZX https://api.12zx.net/ · OpenMinds https://openminds.one/ ；12ZX 注册关闭，OpenMinds 隐私红线仍在。
- linux.sb 页面未登录可读；linux.do 对脚本返回 403（Cloudflare），未绕过，相关帖只依据聚合标题与摘要。论坛聚合只提供标题、链接和标签，未登录逐帖核验全部正文。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Ziro | 12-29 帖 42046 称 `ziro.bot.cd` 自研公益站、邀请制；`/docs` 写明完整编程会话会记录并提供第三方用于训练/蒸馏，注册强制确认、无关闭开关。 | 数据换额度红线，不列入；不要提交个人项目 / 敏感代码。 |
| 12ZX | `api.12zx.net` 首页、`/api/status` 200，`system_name=12ZX`、`checkin_enabled=true`，但 `register_enabled=false`。 | 新用户无法注册，不列入。 |
| OpenMinds | `openminds.one` 首页、公开设置 200；jliushi 12-29 列表仍收录；12-20 已核其协议允许训练、销售、再许可且不另付报酬。 | 隐私红线不变，不推荐。 |
| Pirten | panxunying 12-29 live 在线；仍为商业编程对话数据授权、非公益。 | 不列入；勿提交代码或敏感数据。 |
| panxunying 12-29 | 35 站无新增；星驰 live 可读为“星驰API公益站”，AnyRouter 超时，Happy Code `0.0.162`。 | 星驰纳入回归线索；其他记录。 |
| 商业新站 | 扬芳鱼（回帖领 5 元）、GrooRoute（回帖 UID 领 5U）、GPTZZZ（新人券 5 元）、LimitX（0.5U 体验码）、Sophteam（手机注册 100 元）等为商业促销 / 拉新。 | 不占今日公益主榜。 |
| 1API | `1api.space` 首页、`/api/meta` 200：应用为 Magpie / CPA 云实例（限制 QQ / Linux.do 邮箱），不是 token 中转。 | 不列入 token 榜单。 |
| h-s / SAIL | `cubex.h-s.tech` 返回 403；`sailapi.top` TLS 连接失败。 | 无法核验，不列入。 |
| 目录更新 | guihua 新增 Wireseal；1sh1ro 新增 MIT License；jliushi 更新健康检查。 | 仅记录；Wireseal 是工具非中转。 |
| OpenMinds / Jarvis | 12-20 已核：公开协议允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、Token、积分、credits 等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- 免费 AI 服务与邀请制公益站可能要求数据授权；Ziro、Pirten 等数据条款尤需先读，敏感代码与个人数据不要提交。
