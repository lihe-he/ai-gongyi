# 2027-01-02 来源与核验记录

## 范围与方法

- 调研时间：2027-01-02（Asia/Shanghai）；接口状态为当日晚间最后复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益与可签到额度；历史报告见 [2027-01-01](archive/2027-01-01/README.md)、[2026-12-31](archive/2026-12-31/README.md)、[2026-12-30](archive/2026-12-30/README.md)、[2026-12-29](archive/2026-12-29/README.md)、[2026-12-28](archive/2026-12-28/README.md)、[2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 01-02 读取结果 |
| --- | --- | --- |
| bytejump（ajaxws） | https://ai.ajaxws.xyz/ · https://ai.ajaxws.xyz/api/v1/settings/public | 首页、公开设置 200；`site_name=bytejump`、`version=1.1.33`、`checkin_enabled=true`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 404。 |
| Team-API（all-in-one.icu） | https://all-in-one.icu/ | 首页 200，标题为 Team-API 企业级多租户 API 网关 / 开源自托管；`/api/status`、`/api/v1/settings/public` 返回前端 HTML（非 JSON 配置）；无公开状态数据。 |
| 不 996 API | https://api.bu996.cc/ · https://api.bu996.cc/api/v1/settings/public | 首页、公开设置 200；`site_name=不 996 API`、`version=0.11.0`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 返回 HTML 入口而非 JSON。 |
| TokenLoop | https://tekii.cn/tokenloop/ | 页面 200；共享 Token 池，页面称免费领 300 积分、无需手机 / 邮箱、不充值 / 不售卖 / 不可提现；API base `https://tekii.cn/tokenloop/v1`；无公开 `/api/status`。 |
| DJBapi | https://djb.400djb.site/ | 首页 200，页内写“注册赠 $0.50 · 邀请抽奖最高 $100”；`/api/status`、`/api/v1/settings/public` 404（非标准面板）；API base `https://api.400djb.site/v1`。 |
| WUMU AI | https://wumuai.com/ · https://wumuai.com/api/v1/settings/public | 首页、公开设置 200；`site_name=WŬMÙ`、`version=0.2.34`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=true`；`/api/status` 404。 |
| VantaAPI | https://vanta.loc.cc/ · https://vanta.loc.cc/api/v1/settings/public | 首页、公开设置 200；`site_name=VantaAPI`、`version=0.2.33`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=true`；`/api/status` 404。 |
| API福利站（apixu） | https://apixu.online/ · https://apixu.online/api/v1/settings/public | 首页、公开设置 200；`site_name=API福利站`、`version=0.2.30`、`registration_enabled=true`、`email_verify_enabled=false`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 404。 |
| ChatflowsAI | https://ai.chatflowsai.com/ · https://ai.chatflowsai.com/api/v1/settings/public | 首页、公开设置 200；`site_name=ChatflowsAI`、`version=0.2.18`、`registration_enabled=true`、`email_verify_enabled=false`、`invitation_code_enabled=true`、`linuxdo_oauth_enabled=true`；菜单含 `daily-checkin`；`/api/status` 404。 |
| Agentied Free | https://free.agentied.top/ · https://free.agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 0 条。 |

## GitHub 快照

以下仓库在 2027-01-02 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `fe665aa056b28bd0afdd66ea987cb6e688c93dac` | 35 个站点，无新增；Happy Code `0.0.170`、万家灯火 `2.33.8`、Claude Agent 新版本；Pirten 仍在线。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `6a108c9bbd7206c9fec830b9d97933be8ef0ff58` | 31 个站点，无新增；本次未更新。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `2d314f0b93fccc619612cd183f43de5d1cc24385` | 01-02 健康检查：AgentRouter、ChatflowsAI、12ZX、OpenMinds HTTP 200；OmniAI 仍异常。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `b5e965ed208f18495df71ccb5abeb1965817783b` | 18 个站点，无新增；自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `577e423dfaf7ff5b99d8d0533afb91dd63bcea74` | 论坛聚合：781 条 topic、71 条 featured；01-02 创建 23 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `f976dc5bd485a4574e90f6f9b10e78b0261f20b8` | 上次补充 Wireseal；本次快照为 Arka API / BuildItOmi 条目。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `24c6451202445c41bb930ecb575f2c8e92141e5c` | MIT License；81 个站点数据未变。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛与目录线索

- 论坛源与 12-20 至 01-01 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 01-02 新线索：bytejump https://linux.sb/topic/42713 ；Team-API / GLM 免费 https://linux.sb/topic/42757 ；明珠类每日签到 1 亿 https://linux.sb/topic/42697 ；公益站恢复上线 https://linux.sb/topic/42717 ；`wanai8.com` https://linux.do/t/topic/3466152 ；`404xyz.xyz` https://linux.do/t/topic/3465914 。
- 01-02 其他被提及：DJBapi https://linux.sb/topic/42703 、https://linux.sb/topic/42745 ；Adaption + salgr https://linux.sb/topic/42772 ；灭建国生图 https://linux.sb/topic/42687 ；jackyun https://linux.sb/topic/42701 ；9key https://linux.do/t/topic/3465837 ；RelayRouter https://linux.do/t/topic/3460850 。
- linux.sb 页面未登录可读；linux.do 对脚本返回 403（Cloudflare），未绕过，相关帖只依据聚合标题与摘要。论坛聚合只提供标题、链接和标签，未登录逐帖核验全部正文。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| bytejump / ajaxws | `ai.ajaxws.xyz` 首页、公开设置 200；`site_name=bytejump`、`version=1.1.33`、`checkin_enabled=true`、注册 / 邮箱验证开启；帖称注册 100 刀 + 邀请 50。 | 列入新线索；赠额未登录确认。 |
| Team-API / all-in-one.icu | 官网 200，但 `/api/status` 与公开设置均返回前端 HTML；帖称 GLM 全部免费、密钥回帖可见。 | 列入待核实新线索；无法确认是面向公众的免费服务。 |
| wanai8 / 404xyz | `wanai8.com` 在本环境 TLS 超时 / HTTP 502；`404xyz.xyz` TLS 失败 / 超时。 | 无法核验，不列入。 |
| 42717 公益站恢复上线 | 帖称迁移后送 100 刀、签到 20、邀请双方 50，但注册地址需回复且未取得。 | 无法核实，不列入。 |
| DJBapi | 01-02 帖出现 0.01x（01-01 为 0.0001x），仍需邀请码；首页确认注册赠 $0.50；帖中提醒不要充值。 | 列入复核；极低倍率不可持续，不建议充值。 |
| TokenLoop | 页面 200；免费 300 积分、无需邮箱 / 手机；共享池靠出借闲置包月换积分，提供本机插件接入。 | 列入复核；不要挂主账号 / 工作订阅，注意上游条款与凭据边界。 |
| 不 996 API | 公开设置 200，version `0.11.0`，`linuxdo_oauth_enabled=false`；帖称 Linux SB 一键登录、1 积分 GPT 日卡、签到。 | 列入复核；登录口径不一致，未登录确认。 |
| WUMU / Vanta | 公开设置均 200；WUMU `0.2.34`、Vanta `0.2.33`；均开启 LinuxDo OAuth。 | 列入复核；群福利 / 额度未登录确认。 |
| API福利站 / ChatflowsAI / Agentied Free | 公开设置 / 状态 200；Chatflows 需邀请码、有每日签到菜单；Agentied 签到开启。 | 列入复核；签到 / 赠额未登录确认。 |
| Adaption Labs / 9key | Adaption 01-02 再推 $1000–$1250；9key 01-02 新用户 $0.3 + 1000 万 Token。 | 商业促销，未重复占位。 |
| Ziro / Pirten / salgr | Ziro `/docs` 明确完整编程会话用于训练 / 蒸馏且强制授权；Pirten 为商业数据授权；salgr 帖称每日最高 100 亿 Token 且提示“应该卖数据的”。 | 数据换额度红线，不列入。 |
| panxunying 01-02 | 35 站无新增；Happy Code `0.0.170`、万家灯火 `2.33.8`、Claude Agent 新版本；Pirten 仍在线。 | 记录；无新增公益站。 |
| jliushi 01-02 | AgentRouter / ChatflowsAI / 12ZX / OpenMinds HTTP 200；OmniAI 异常。 | 记录；12ZX 注册关闭、OpenMinds 隐私红线仍在。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、Token、积分、credits 等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- 01-02 的 `wanai8` / `404xyz` / 42717 无法核验；`all-in-one.icu` 与 DJBapi 的赠额 / 倍率也未登录确认，谨慎对待。
