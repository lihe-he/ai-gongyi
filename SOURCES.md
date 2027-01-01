# 2027-01-01 来源与核验记录

## 范围与方法

- 调研时间：2027-01-01（Asia/Shanghai）；接口状态为当日晚间最后复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益与可签到额度；历史报告见 [2026-12-31](archive/2026-12-31/README.md)、[2026-12-30](archive/2026-12-30/README.md)、[2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 01-01 读取结果 |
| --- | --- | --- |
| 不 996 API | https://api.bu996.cc/ · https://api.bu996.cc/api/v1/settings/public | 首页、公开设置 200；`site_name=不 996 API`、`version=0.11.0`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 返回 HTML 入口而非 JSON。 |
| TokenLoop | https://tekii.cn/tokenloop/ | 页面 200；共享 Token 池，页面称免费领 300 积分、无需手机 / 邮箱、积分不充值 / 不售卖 / 不可提现；API base `https://tekii.cn/tokenloop/v1`；无公开 `/api/status`，未领取 / 未调用。 |
| DJBapi | https://djb.400djb.site/ | 首页 200，页内写“注册赠 $0.50 · 邀请抽奖最高 $100”；`/api/status`、`/api/v1/settings/public` 404（非标准面板）；API base `https://api.400djb.site/v1`。 |
| WUMU AI | https://wumuai.com/ · https://wumuai.com/api/v1/settings/public | 首页、公开设置 200；`site_name=WŬMÙ`、`version=0.2.34`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=true`；`/api/status` 404。 |
| VantaAPI | https://vanta.loc.cc/ · https://vanta.loc.cc/api/v1/settings/public | 首页、公开设置 200；`site_name=VantaAPI`、`version=0.2.33`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=true`；`/api/status` 404。 |
| API福利站（apixu） | https://apixu.online/ · https://apixu.online/api/v1/settings/public | 首页、公开设置 200；`site_name=API福利站`、`version=0.2.30`、`registration_enabled=true`、`email_verify_enabled=false`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 404。 |
| ChatflowsAI | https://ai.chatflowsai.com/ · https://ai.chatflowsai.com/api/v1/settings/public | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、`registration_enabled=true`、`email_verify_enabled=false`、`invitation_code_enabled=true`、`linuxdo_oauth_enabled=true`；菜单含 `daily-checkin`；`/api/status` 404。 |
| Agentied Free | https://free.agentied.top/ · https://free.agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 0 条。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页、状态接口 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.58-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 20 条。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`、公告 20 条。 |

## GitHub 快照

以下仓库在 2027-01-01 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `0f727ecc7744eaea913f71128c99b45f12bb9066` | 35 个站点，无新增；Redapi `2.33.8`、OmniAI `0.2.18`、Happy Code `0.0.167`；Pirten 仍在线。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `6a108c9bbd7206c9fec830b9d97933be8ef0ff58` | 31 个站点，无新增；本次未更新。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `f53fb4044ee01f8a01ff635829ae0ecc0d8a467a` | 01-01 健康检查：AgentRouter、ChatflowsAI、12ZX、OpenMinds HTTP 200；OmniAI 仍异常。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `f574e8359d57204cfc41df3397d107aa166eb10c` | 18 个站点，无新增；自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `97a1ac6b34c9d34706a47f3d7705a564080349d6` | 论坛聚合：771 条 topic、80 条 featured；01-01 创建 36 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `8af9f13dc60b517d998a410a9e87440c4efc9faa` | 本次未更新；上次新增 Wireseal。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `24c6451202445c41bb930ecb575f2c8e92141e5c` | MIT License；81 个站点数据未变。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛与目录线索

- 论坛源与 12-20 至 12-31 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 01-01 新线索：不 996 API https://linux.sb/topic/42630 ；TokenLoop https://www.nextbuf.com/t/822 ；DJBapi https://linux.sb/topic/42618 、https://linux.sb/topic/42623 、https://linux.sb/topic/42636 、https://linux.sb/topic/42637 ；WUMU AI https://linux.sb/topic/42610 、https://linux.sb/topic/42633 ；VantaAPI https://linux.sb/topic/42653 。
- 01-01 其他被提及：Adaption Labs https://linux.sb/topic/42643 、https://linux.sb/topic/42621 ；AdminPix https://linux.do/t/topic/3462663 ；Omni 公益站 https://linux.sb/topic/42624 ；WorkBuddy https://linux.do/t/topic/3464375 ；智谱 7 天积分 https://linux.do/t/topic/3463658 ；SAIL 抽奖 https://linux.do/t/topic/3463576 ；RelayRouter https://linux.do/t/topic/3460850 。
- linux.sb 页面未登录可读；linux.do 对脚本返回 403（Cloudflare），未绕过，相关帖只依据聚合标题与摘要。论坛聚合只提供标题、链接和标签，未登录逐帖核验全部正文。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| DJBapi | 多帖以“$0.5 + 0.0001x ≈ 官方 $5000 用量”推广，邀请码必填；帖中提醒“不要给站点充值”；官网页 200，注册赠 $0.50。 | 列入新线索，但极低倍率不可持续；不要充值、不要交敏感代码。 |
| TokenLoop | 页面 200；免费 300 积分、无需邮箱 / 手机；共享池靠出借闲置包月换积分，并提供本机插件接入。 | 列入；不要挂主账号 / 工作订阅，注意上游条款与凭据边界。 |
| WUMU AI | 公开设置 200，`site_name=WŬMÙ`、version `0.2.34`；帖称加群领 $1、开业抽奖 20 张 $5 卡。 | 列入新线索；群内福利未登录确认。 |
| VantaAPI | 公开设置 200，`site_name=VantaAPI`、version `0.2.33`；帖称额度管够但 DS 暂不稳定。 | 列入新线索；未登录确认额度 / 稳定性。 |
| 不 996 API | 公开设置 200，version `0.11.0`，`linuxdo_oauth_enabled=false`；帖称 Linux SB 一键登录、1 积分 GPT 日卡、站内签到。 | 列入；登录方式口径不同，日卡 / 签到未登录确认。 |
| Ziro / Pirten / salgr | Ziro `/docs` 明确完整编程会话用于训练 / 蒸馏且强制授权；Pirten 为商业数据授权；salgr 帖称每日最高 100 亿 Token 且提示“应该卖数据的”。 | 数据换额度红线，不列入。 |
| Adaption Labs | 01-01 再被推荐 $1000、免绑卡；官网、API 根路径 200。 | 12-30 已列，今日不重复占位。 |
| AdminPix | 01-01 帖称公益生图；首页 200，页面写“先添加中转站和模型”，API 需鉴权。 | 是 BYO 中转的画室界面，未确认自带免费额度，不列主表。 |
| Omni 公益站 | 01-01 帖称邀请 5 人进 VIP、推广首调再奖 $100；短链未解析；OmniAI 健康检查仍异常。 | 不列入；持续观察。 |
| panxunying 01-01 | 35 站无新增；Redapi `2.33.8`、OmniAI `0.2.18`、Happy Code `0.0.167`；Pirten 仍在线。 | 记录；无新增公益站。 |
| jliushi 01-01 | AgentRouter / ChatflowsAI / 12ZX / OpenMinds HTTP 200；OmniAI 异常。 | 记录；12ZX 注册关闭、OpenMinds 隐私红线仍在。 |
| 商业促销 | WUMU 抽奖、RelayRouter 留 ID、SAIL 抽奖、NexoToken 抽奖、WorkBuddy 限免、智谱 7 天积分等。 | 不占今日公益主榜；以站方规则为准。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、Token、积分、credits 等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- 01-01 为元旦促销高峰，DJBapi 等极低倍率 / 大额赠额尤其不可持续；不要充值，敏感代码与个人数据不要提交。
