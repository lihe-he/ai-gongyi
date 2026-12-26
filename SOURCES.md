# 2026-12-26 来源与核验记录

## 范围与方法

- 调研时间：2026-12-26（Asia/Shanghai）；接口状态为当日晚间最后复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益与可签到额度，并单列免费 AI 平台；历史报告见 [2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-26 读取结果 |
| --- | --- | --- |
| Sybil Hub | https://sybil.com/ · https://api.hub.sybil.com/v1/models | 首页 200；API 模型列表 200，109 个模型、106 个标 `unbilled`（论坛帖称 111 个）；官网横幅 `Free until Jan 1`。帖称限免至北京时间 2027-01-02 01:00、前 3 天并发 2、免费期请求可能被站方存储。 |
| DAEX | https://daex.dev/ | 首页 200：`Free $0/mo`、500 credits/月、Free Models 无需 AI 账号或 Key、每日刷新；帖称 Small 云电脑看广告不限时、GitHub 登录；合作方 Gravity 可能收集聊天改善广告。 |
| Crab AI | https://crab-ai.net/ · https://crab-ai.net/api/v1/settings/public | 首页、公开设置 200；`site_name=Crab ai`、`version=0.3.8-custom.0ce712c86`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=true`；`/api/status` 404。 |
| Agentied Free | https://free.agentied.top/ · https://free.agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 0 条；页脚写“由 Agentied API 赞助算力”。 |
| 哈吉喵 | https://hajimiaoai.ccwu.cc/ · https://hajimiaoai.ccwu.cc/api/v1/settings/public | 子域首页、公开设置 200；`site_name=哈吉喵`、`version=0.2.25`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 404。主域 `https://ccwu.cc/` 200，但标题为 DNSHE “Public Domain Name Registration Service”。 |
| FlushAPI | https://flushapi.fun/ · https://flushapi.fun/api/status | 首页、状态接口 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 0 条。 |
| Hollow API | https://hollowapi.cv/ · https://hollowapi.cv/api/status | 首页、状态接口 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=false`；公告 2 条；`/api/v1/settings/public` 404。 |
| 极速AI中枢 | https://api-fast.com/ · https://api-fast.com/api/v1/settings/public | 首页、公开设置 200；`site_name=极速AI中枢`、`version=0.2.32`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 404。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页、状态接口 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.52-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`；公告 19 条；首页称每天全站共享 1000 万 Token，先到先得。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`；公告 20 条。旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权；裸 GET 404 属正常）；未调用模型验证。 |

## GitHub 快照

以下仓库在 2026-12-26 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `d8a17e7d6aed967d096c61e11696606f8e7a24a6` | 34 个站点，无新增；live 显示无限可能 API、DoCode、Mirasim、Claude Agent 超时掉线，Matrix 返回 502，AnyRouter / AgentRouter 返回非 JSON；Pirten 仍在线。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `e442bc07743dedbe983792f70b606d8e8ebf395a` | 31 个站点，无新增；自动同步站点数据与同步报告。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `6d43a5d7e8737f8f9e17cb4fbd1d07a2614b5341` | 5 个公益站的实测日期和额度（未更新）。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `c0254891ad734688eee41300c6d66e34ad6b5a27` | 18 个站点，无新增；自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `660d933865914d10a288801a3b855fb6110d66f0` | 论坛聚合：775 条 topic、89 条 featured；12-26 创建 21 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `f5590c887a55856e2701e517e9b7d47e4b20af61` | 新增国家超算互联网（SCNet）免费额度 / Token Plan 信息（官方免费活动，非中转站）。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `b2eb214893c134b9d5976032855a2bc2c8ba2138` | 81 个站点的交叉核验；本次未更新。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛线索

- 论坛源与 12-20 至 12-25 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-25 晚至 12-26 新线索：Sybil https://linux.sb/topic/41539 ；DAEX https://linux.sb/topic/41540 ；Crab AI https://linux.do/t/topic/3430000 ；Agentied Free https://linux.sb/topic/41611 、https://linux.sb/topic/41636 ；哈吉喵 https://linux.sb/topic/41587 、https://linux.sb/topic/41581 ；极速AI中枢 https://linux.sb/topic/41596 ；Hollow API https://linux.sb/topic/41564 。
- 其他被提及：OmniAI 重新开闸帖 https://linux.sb/topic/41530 （短链实际跳转到 `sub.omniai.cc`）；社区鸡蛋 https://linux.sb/topic/41567 、https://linux.sb/topic/41631 ；MZLynk https://linux.sb/topic/41593 ；老马API https://linux.sb/topic/41594 ；NexusV / 真CC https://linux.sb/topic/41612 ；橘API https://linux.sb/topic/41635 ；Pirten https://linux.sb/topic/41521 、https://linux.sb/topic/41462 。
- linux.sb 页面未登录可读；linux.do 对脚本返回 403（Cloudflare），未绕过，相关帖只依据聚合标题与摘要。论坛聚合只提供标题、链接和标签，未登录逐帖核验全部正文。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Pirten 开发者计划 | panxunying 12-26 仍列且 live 在线；站方口径仍为“商业编程对话数据授权合作模式，非公益服务”，仅 QQ 邮箱、18+、签署录制与第三方有偿许可。 | 不列入公益推荐；不要提交代码、聊天或敏感数据。 |
| 自动探活变化 | panxunying 12-26 live：无限可能 API、DoCode、Mirasim、Claude Agent 超时；Matrix 502；AnyRouter / AgentRouter 非 JSON。 | 仅记录，不新增入表；持续观察。 |
| FlushAPI | 12-25 早间 TLS 失败，晚间恢复；12-26 首页、状态接口 200，`checkin_enabled=true`、`register_enabled=true`、`github_oauth=true`。 | 今日纳入复核，签到金额未登录确认。 |
| OmniAI 重新开闸 | 12-25 晚短链实际跳转 `sub.omniai.cc`；公开设置 200，`invitation_code_enabled=true`；帖称新人 $88、首次调用后 $800 等。 | 昨日已列，今日不重复占位；未登录确认。 |
| 社区发鸡蛋 | `ai.vincentjia.kdns.fr`、`api.2token.org` 首页 / 设置可访问，但均为 QQ 群临时发 1B Token / 鸡蛋；前者称会删号。 | 临时群福利、非公开稳定公益站，不列入。 |
| 商业优惠 / 抽奖 | `mzlynk.top` 需工单申请测试额度；`laomaai.xyz` 注册 $5 但主推充值赠送；NexusV / 真CC 为低价 + 免费 FAST 混合；`oranexa.top` 以抽奖 / 低价渠道为主。 | 不占今日公益主榜。 |
| 哈吉喵主域 | `hajimiaoai.ccwu.cc` 首页 / 公开设置 200；主域 `ccwu.cc` 仍为 DNSHE 公共域名注册页。 | 子域列入，提醒核对归属与签到解锁条件。 |
| 极速AI中枢 | `/api/status` 404，`/api/v1/settings/public` 200；12-26 帖称 200 份体验金随机抽、新用户兑换 2D 体验金。 | 列入复核，签到 / 兑换规则未登录确认。 |
| OpenMinds / Jarvis | 12-20 已核：公开协议允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、积分、算力、credits 等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- 免费 AI 服务（Sybil、DAEX 等）不是公益中转站；论坛提示请求可能被存储或用于广告，敏感代码与个人数据不要提交。
