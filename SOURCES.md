# 2026-12-27 来源与核验记录

## 范围与方法

- 调研时间：2026-12-27（Asia/Shanghai）；接口状态为当日晚间最后复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益与可签到额度，并单列免费 AI 平台；历史报告见 [2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-27 读取结果 |
| --- | --- | --- |
| LLMlux | https://llmlux.com/ · https://llmlux.com/pricing | 首页、`/pricing`、`/login` 200；`/pricing` 显示 268 个模型；`/api/status`、`/api/v1/settings/public` 404。目录称 310 个模型、注册送 ¥0.5 + 每日签到 ¥0.1（累积不清零）；未登录确认。 |
| cdn01（LinkAI） | https://token.cdn01.us/ · https://token.cdn01.us/api/v1/settings/public | 首页、公开设置 200；`site_name=LinkAI`、`version=0.2.32-qqverify`、`registration_enabled=true`、`email_verify_enabled=false`、`qq_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；邮箱白名单 `@qq.com`，服务条款正文为空；`/api/status` 404。主域 `https://cdn01.us/` 200，但标题为“哆啦小站”。 |
| Vaaya Free LLM API | https://vaaya.ai/free-llm-api · https://vaaya.ai/ | 专题页、首页 200；200,000 tokens/日、4 个开放模型、OpenAI 兼容、免绑卡；每 GitHub 账号 1 个免费 Key，账号至少 90 天（新号可一次性 ₹99 / $1 验证）；页面称提示词不用于训练，额度按 IST 午夜重置。 |
| OpenHands（× micro1） | https://openhands.dev/ · https://app.all-hands.dev/ | 官网、应用 200；官网横幅写 OpenHands 加入 micro1，应用 `/api/status` 返回 401；登录后的 Billing & Credits 页不可未登录查看。论坛称填表申请后到账 $100。 |
| 9key | https://9key.cc/ · https://9key.cc/api/status | 首页、状态接口 200；`system_name=9key`、`api_base_url=https://api.9key.cc`；公开 options：`CheckinEnabled=true`、`FreeTokenEnabled=true`、`FreeTokenInviteBonusTokens=10000000`、`FreeTokenInviteNeedCalls=3`、`FreeTokenInviteDailyLimit=10`；公告 1 条。 |
| Agentied Free | https://free.agentied.top/ · https://free.agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 0 条。 |
| FlushAPI | https://flushapi.fun/ · https://flushapi.fun/api/status | 首页、状态接口 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 0 条。 |
| Hollow API | https://hollowapi.cv/ · https://hollowapi.cv/api/status | 首页、状态接口 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=false`、公告 2 条；`/api/v1/settings/public` 404。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页、状态接口 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.52-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 19 条；首页称每日全站共享 1000 万 Token。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`、公告 20 条。旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）；未调用模型验证。 |

## GitHub 快照

以下仓库在 2026-12-27 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `152307a97555a382f0130fe77e270ee3606890f7` | 站点 34→35，新增 LLMlux；live 显示无限可能 API、DoCode、Mirasim、Claude Agent 恢复，OmniAI 版本 `0.2.18-openai-models`，Happy Code `0.0.161`；Pirten 仍在线。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `6a108c9bbd7206c9fec830b9d97933be8ef0ff58` | 31 个站点，无新增；自动同步站点数据与同步报告。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `6d43a5d7e8737f8f9e17cb4fbd1d07a2614b5341` | 5 个公益站的实测日期和额度（未更新）。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `adc1dc8b838ba67ae9d504ef666fdbf9a8a256d9` | 18 个站点，无新增；自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `6c94f2851ce0cff65b99d69831047c7b5d5cd5d5` | 论坛聚合：727 条 topic、87 条 featured；12-27 创建 28 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `f5590c887a55856e2701e517e9b7d47e4b20af61` | 本次未更新；上次新增国家超算互联网（SCNet）免费额度 / Token Plan 信息。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `b2eb214893c134b9d5976032855a2bc2c8ba2138` | 81 个站点的交叉核验（未更新）。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛线索

- 论坛源与 12-20 至 12-26 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-27 新线索：cdn01 https://linux.sb/topic/41733 ；Vaaya https://linux.do/t/topic/3436809 ；OpenHands https://linux.do/t/topic/3437602 、https://linux.do/t/topic/3438115 ；9key https://linux.do/t/topic/3438080 ；LLMlux 见 panxunying 12-27 新增及官网。
- 12-27 其他被提及：哈吉喵 https://linux.sb/topic/41707 、https://linux.sb/topic/41668 ；OmniAI https://linux.sb/topic/41676 ；Pirten https://linux.sb/topic/41743 ；最全 API https://linux.sb/topic/41719 ；每日鸡蛋 https://linux.sb/topic/41766 ；Zynk https://linux.sb/topic/41761 ；OpenOrange https://linux.do/t/topic/3437103 ；RelayFor https://linux.do/t/topic/3437619 。
- linux.sb 页面未登录可读；linux.do 对脚本返回 403（Cloudflare），未绕过，相关帖只依据聚合标题与摘要。论坛聚合只提供标题、链接和标签，未登录逐帖核验全部正文。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Pirten 再次推广 | 12-27 帖 41743 以“无限量免费 gpt-6.3-astra”为标题，实际仍指向 Pirten；panxunying live 仍在线；站方为商业数据授权、非公益。 | 不列入；提醒不要提交代码或敏感数据。 |
| panxunying 12-27 | 34→35 个站点，新增 LLMlux；live 中无限可能 API、DoCode、Mirasim、Claude Agent 恢复；OmniAI 版本变化、Happy Code 0.0.161。 | 新增 LLMlux 入表；其余只记录。 |
| Sybil / DAEX / Crab AI | Sybil `/v1/models` 104 个模型、101 个 unbilled（昨日 109 / 106）；DAEX 首页 200；Crab AI 公开设置 200，version `0.3.8-custom.f382afae1`。 | 昨日 10 个内，今日不重复占位；免费期 / 名额以各自页面为准。 |
| 哈吉喵 / OmniAI | 12-27 哈吉喵多帖把倍率写到 0.045x–0.05x，签到仍需进群解锁；OmniAI 12-27 再发“放量免费开闸”，公开设置仍要求邀请码。 | 12-26 已列，今日不重复占位。 |
| cdn01 主域 | 入口 `token.cdn01.us` 自报 LinkAI，公开设置 200；`cdn01.us` 主域是“哆啦小站”，不是该公益入口。 | 使用子域；提醒核对归属和 QQ 群验证。 |
| 9key | 首页、状态 200；`CheckinEnabled=true`、`FreeTokenEnabled=true`、邀请奖励 1000 万 Token；论坛称注册 2000 万、每日 1000 万、留言再送 1000 万。 | 列入新平台，但为商业 Token 交易市场、非公益；赠额未登录确认。 |
| OpenHands | 官网、app 200；app `/api/status` 401；论坛称填表申请后 $100 credits。 | 列入免费 AI 线索；官方限时申请，非注册即得、非公益中转。 |
| LLMlux | panxunying 新增；`/pricing` 200 显示 268 个模型；`/api/status`、公开设置 404；目录称 310 个模型、签到 ¥0.1。 | 列入新线索；低价商业站，签到与赠额未登录确认。 |
| 最全 API | `zuiquangpt.top` 首页、`/api/status` 200，版本 `v1.0.0-rc.53`，`checkin_enabled=false`，注册 / 邮箱验证开启；帖称邀请奖励 50 / 被邀 20。 | 邀请拉新为主，未入主表。 |
| OpenMinds / Jarvis | 12-20 已核：公开协议允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、Token、积分、credits 等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- 免费 AI 服务（Vaaya、OpenHands、Sybil、DAEX 等）不是公益中转站；免费期与资格会变，敏感代码与个人数据不要提交。
