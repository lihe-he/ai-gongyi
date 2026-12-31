# 2026-12-31 来源与核验记录

## 范围与方法

- 调研时间：2026-12-31（Asia/Shanghai）；接口状态为当日晚间最后复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益与可签到额度；历史报告见 [2026-12-30](archive/2026-12-30/README.md)、[2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-31 读取结果 |
| --- | --- | --- |
| API福利站（apixu） | https://apixu.online/ · https://apixu.online/api/v1/settings/public | 首页、公开设置 200；`site_name=API福利站`、`version=0.2.30`、`registration_enabled=true`、`email_verify_enabled=false`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 404。 |
| 明珠Ai | https://mz.rqez.cn/ · https://mz.rqez.cn/api/v1/settings/public | 首页、公开设置 200；`site_name=明珠Ai`、`version=0.2.25-respchat`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 404。 |
| 最全API | https://zuiquangpt.top/ · https://zuiquangpt.top/api/status | 首页、状态接口 200；`system_name=New API`、`version=v1.0.0-rc.53`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 3 条。 |
| LogicBit API | https://logicbitapi.top/ · https://logicbitapi.top/api/status | 首页、状态接口 200；`system_name=Logic Bit Api`、`version=v1.0.0-rc.51-logicbit27`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 5 条。 |
| 拉咖 API（luckyapi） | https://luckyapi.vip/ · https://luckyapi.vip/api/status | 首页、状态接口 200；`system_name=拉咖 API`、`version=52058fdaa-go1.27.5`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 2 条。 |
| ChatflowsAI | https://ai.chatflowsai.com/ · https://ai.chatflowsai.com/api/v1/settings/public | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、`registration_enabled=true`、`email_verify_enabled=false`、`invitation_code_enabled=true`、`linuxdo_oauth_enabled=true`；菜单含 `daily-checkin`；`/api/status` 404。 |
| Agentied Free | https://free.agentied.top/ · https://free.agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 0 条。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页、状态接口 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.53-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 20 条。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`、公告 20 条。 |
| KEY RUO | https://www.keyruo.com/ · https://www.keyruo.com/api/v1/settings/public | 首页、公开设置 200；`site_name=KEY RUO`、`version=0.2.33`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=true`；`/api/status` 404。 |

## GitHub 快照

以下仓库在 2026-12-31 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `7d1da31939149c61f640bf5684702d9e306f9c08` | 35 个站点，无新增；Happy Code `0.0.166`、万家灯火 `2.33.7`、Claude Agent `rentals-v95`；Pirten 仍在线。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `6a108c9bbd7206c9fec830b9d97933be8ef0ff58` | 31 个站点，无新增；本次未更新。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `4f24ba6c244355e5c0d59c4dbfaf308a71c13d1a` | 12-31 健康检查：AgentRouter、ChatflowsAI、12ZX、OpenMinds HTTP 200；OmniAI 仍标为异常。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `1810ad15f505ac19081577b9351bf3d7a23c9eef` | 18 个站点，无新增；自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `ff4362d982100693da947017c2f07182190b470b` | 论坛聚合：751 条 topic、83 条 featured；12-31 创建 39 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `8af9f13dc60b517d998a410a9e87440c4efc9faa` | 本次未更新；上次新增 Wireseal。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `24c6451202445c41bb930ecb575f2c8e92141e5c` | MIT License；81 个站点数据未变。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛与目录线索

- 论坛源与 12-20 至 12-30 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-31 新线索：API福利站 https://linux.sb/topic/42337 、https://linux.sb/topic/42365 、https://linux.sb/topic/42356 ；明珠Ai https://linux.sb/topic/42357 ；LogicBit https://linux.sb/topic/42435 ；最全API https://linux.sb/topic/42481 ；拉咖 API https://linux.do/t/topic/3460619 。
- 12-31 其他被提及：KEY RUO https://linux.sb/topic/42400 ；克劳德 APi https://linux.sb/topic/42406 ；HeyHub https://linux.sb/topic/42502 ；9key https://linux.do/t/topic/3460328 ；RelayRouter https://linux.do/t/topic/3460850 ；X6AI https://linux.do/t/topic/3460005 ；梦幻 AI https://linux.sb/topic/42447 ；小明的中转站 https://linux.sb/topic/42446 。
- linux.sb 页面未登录可读；linux.do 对脚本返回 403（Cloudflare），未绕过，相关帖只依据聚合标题与摘要。论坛聚合只提供标题、链接和标签，未登录逐帖核验全部正文。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| 数据换额度红线 | `Ziro` 的 `/docs` 写明完整编程会话提供第三方用于训练 / 蒸馏、强制授权无开关；`Pirten` 为商业编程对话数据授权；`salgr.top` 帖称最高每日 100 亿 Token 且提示“应该卖数据的”。 | 不列入；不要提交真实项目、客户代码或凭据。 |
| API福利站（apixu） | 公开设置 200；帖称注册 $10、签到、每周返 50%、抽奖与邀请奖励。 | 列入新线索；签到 / 返利 / 赠额未登录确认。 |
| 明珠Ai | 公开设置 200，`email_verify_enabled=true`；帖称每日签到 1 亿 DS1214、连签 7 天 10 亿。 | 列入新线索；奖励在活动入口、未登录确认。 |
| 最全API | `/api/status` 200，`checkin_enabled=true`、版本 `v1.0.0-rc.53`；帖称注册 20、每日签到 10–20、仅 QQ 邮箱。 | 列入新线索；额度未登录确认。 |
| LogicBit API | `/api/status` 200，`checkin_enabled=true`、公告 5 条；帖称年末倍率与 500 刀福利。 | 列入新线索；500 刀规则与签到额度未登录确认。 |
| 拉咖 API | `/api/status` 200，`checkin_enabled=false`，公告 2 条；12-31 聚合帖称送 1000 刀 6.3-astra。 | 列入新线索；1000 刀规则未登录确认。 |
| 克劳德 APi | `api.kelaode.si` 首页、公开设置 200；版本 1.1.6、LinuxDo OAuth 开启；帖称跨年免费发鸡蛋。 | 未重复占今日 10 个名额；免费鸡蛋以站内规则为准。 |
| HeyHub | 12-31 再发 Kimi K3.2 Flash 0.15x、免费无限生图、24h 体验卡；首页 200，状态 / 设置仍 401。 | 已在 12-29 入表，今日不重复占位。 |
| 9key / RelayRouter | 9key 12-31 帖称每天送 2000 万 Token、共释放 10000 亿；RelayRouter 12-31 发抽奖与 7 天折扣。 | 商业促销，未列主榜。 |
| OmniAI | jliushi 12-31 健康检查仍标 `sub.omniai.cc` 为异常。 | 持续观察，不列入。 |
| panxunying 12-31 | 35 站无新增；Happy Code `0.0.166`、万家灯火 `2.33.7`、Claude Agent `rentals-v95`；Pirten 仍在线。 | 记录；无新增公益站。 |
| OpenMinds / Jarvis | 12-20 已核：公开协议允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、Token、积分、credits 等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- 12-31 为年末促销高峰期，签到 / 抽奖 / 返利规则变更频繁；以站内公告与登录后控制台为准，敏感代码与个人数据不要提交。
