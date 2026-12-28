# 2026-12-28 来源与核验记录

## 范围与方法

- 调研时间：2026-12-28（Asia/Shanghai）；接口状态为当日晚间最后复查。
- 本次只读取公开页面、公开配置 / 状态接口、GitHub 数据快照和论坛聚合元数据；未注册、未登录、未充值、未调用模型。
- HTTP 200 只表示本次读取时页面或接口可访问，不代表站点安全、合法、稳定或额度到账。
- 今日优先公益 / 半公益与可签到额度，并单列免费 AI 平台；历史报告见 [2026-12-27](archive/2026-12-27/README.md)、[2026-12-26](archive/2026-12-26/README.md)、[2026-12-25](archive/2026-12-25/README.md)、[2026-12-24](archive/2026-12-24/README.md)、[2026-12-23](archive/2026-12-23/README.md)、[2026-12-22](archive/2026-12-22/README.md)、[2026-12-21](archive/2026-12-21/README.md) 与 [2026-12-20](archive/2026-12-20/README.md)。
- 所有链接均去掉 `aff`、`ref`、`invite` 等参数；未收录 API Key、邀请码或返利链接。

## 今日 10 个站点的公开接口

| 站点 | 公开接口 / 入口 | 12-28 读取结果 |
| --- | --- | --- |
| MX-API | https://api.maixun.icu/ · https://api.maixun.icu/api/v1/settings/public | 首页、公开设置 200；`site_name=MX-API`、`version=0.2.32-fusion-v2.32.3`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`、`checkin_enabled=true`；`/api/status` 404。 |
| OpenMo | https://openmo.dev/ · https://openmo.dev/api/v1/settings/public | 首页、公开设置 200；`site_name=OpenMo`、`version=0.2.33-us.7`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=false`；`/api/status` 404。官网称 ZDR：API prompts / completions 不存储、不用于训练。 |
| RelayRouter | https://relayrouter.app/ · https://relayrouter.app/api/status | 首页、状态接口 200；`system_name=RelayRouter`、`version=20261228-185353`、`checkin_enabled=false`、`email_verification=true`、`github_oauth=true`、`linuxdo_oauth=true`；`/api/v1/settings/public` 404。 |
| KEY RUO | https://www.keyruo.com/ · https://www.keyruo.com/api/v1/settings/public | 首页、公开设置 200；`site_name=KEY RUO`、`version=0.2.33`、`registration_enabled=true`、`email_verify_enabled=true`、`invitation_code_enabled=false`、`linuxdo_oauth_enabled=true`；`/api/status` 404。 |
| Agentied Free | https://free.agentied.top/ · https://free.agentied.top/api/status | 首页、状态接口 200；`system_name=Agentied Free`、`version=v1.0.0-rc.45`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=true`、公告 0 条。 |
| FlushAPI | https://flushapi.fun/ · https://flushapi.fun/api/status | 首页、状态接口 200；`system_name=FlushAPI`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 0 条。 |
| Hollow API | https://hollowapi.cv/ · https://hollowapi.cv/api/status | 首页、状态接口 200；`system_name=Hollow API`、`checkin_enabled=false`、`register_enabled=true`、`password_register_enabled=true`、`email_verification=false`、公告 2 条；`/api/v1/settings/public` 404。 |
| YisamaAPI | https://api.yisama.asia/ · https://api.yisama.asia/api/status | 首页、状态接口 200；`system_name=YisamaAPI`、`version=v1.0.0-rc.52-yisama`、`checkin_enabled=true`、`register_enabled=true`、`password_register_enabled=false`、`github_oauth=true`、公告 19 条；首页称每日全站共享 1000 万 Token。 |
| VSLLM | https://vsllm.cc/ · https://vsllm.cc/api/status | 首页、状态接口 200；`system_name=VSLLM`、`checkin_enabled=true`、`email_verification=true`、`github_oauth=true`、公告 20 条。旧公告称 `api.vsllm.cc/v1` 曾 524，临时基址 `https://vsllm.cc/v1`（需鉴权）；未调用模型验证。 |
| Sybil Hub | https://sybil.com/ · https://api.hub.sybil.com/v1/models | 官网 200，仍带 `Free until Jan 1`；模型 API 200：74 个模型、71 个标 `unbilled`（12-27 104/101，12-26 109/106）。 |

## GitHub 快照

以下仓库在 2026-12-28 重新读取；SHA 为本次读取到的 `main` 最新提交。目录含推广、自动探活或社区投稿，不等于事实背书。

| 仓库 | 本次读取的提交 | 用途 |
| --- | --- | --- |
| [panxunying/ai-coding-welfare](https://github.com/panxunying/ai-coding-welfare) | `0b425b581fb10106821eed037ed4cf00589d2e39` | 35 个站点，无新增；live 显示 Matrix 恢复，Redapi / 万家灯火版本 `2.32.6`，KEY RUO `0.2.33`，Pirten 系统名改为英文且仍在线。 |
| [liumowan/Free-API](https://github.com/liumowan/Free-API) | `6a108c9bbd7206c9fec830b9d97933be8ef0ff58` | 31 个站点，无新增；本次未更新。 |
| [jliushi/ai-relay](https://github.com/jliushi/ai-relay) | `6d43a5d7e8737f8f9e17cb4fbd1d07a2614b5341` | 5 个公益站的实测日期和额度（未更新）。 |
| [boyan0928/ai-welfare-hub](https://github.com/boyan0928/ai-welfare-hub) | `18115ba88093cce7205808dd012ff846c7a79c77` | 18 个站点，无新增；自动探活。 |
| [xiaopeng66/ai-welfare-daily](https://github.com/xiaopeng66/ai-welfare-daily) | `bb6ab5cad409c583342377b0f57ce1873a35d13a` | 论坛聚合：741 条 topic、88 条 featured；12-28 创建 43 条主题。 |
| [guihuashaoxiang/FreeLLM-API-KeyHub](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub) | `f5590c887a55856e2701e517e9b7d47e4b20af61` | 本次未更新；上次新增国家超算互联网（SCNet）免费额度 / Token Plan 信息。 |
| [1sh1ro/ai-api-zhongzhuan](https://github.com/1sh1ro/ai-api-zhongzhuan) | `b2eb214893c134b9d5976032855a2bc2c8ba2138` | 81 个站点的交叉核验（未更新）。 |
| [tokenforfree/free-llm](https://github.com/tokenforfree/free-llm) | `5b554fb5408290755103180c74afce3e0e999430` | 旧目录，仅作交叉线索（未更新）。 |
| [bubblevv/ai-api-gongyi-nav](https://github.com/bubblevv/ai-api-gongyi-nav) | `d21f5a881b7145325f07917478db6fb6aed1e369` | 公益中转条目交叉检查（未更新）。 |

## 论坛线索

- 论坛源与 12-20 至 12-27 相同：Linux.do 福利羊毛 https://linux.do/c/welfare/36 · linux.sb https://linux.sb/ · 白嫖论坛 https://baipiao.org/bbs/ · 心流 AI 社区补给站 https://vibex.iflow.cn/c/4 · NB 社区 https://www.nextbuf.com/ · 烧饼论坛 AI 区 https://sb.sb/go/ai。
- 12-28 新线索：MX-API https://linux.sb/topic/41870 ；OpenMo https://linux.sb/topic/41887 ；RelayRouter https://linux.do/t/topic/3442295 ；KEY RUO https://baipiao.org/bbs/d/901480270-key-ruogong-yi-zhan-mei-tian-600mei-cnye-du-ke-yi-shuang-deng-gpt-63-astra 。
- 12-28 其他被提及：Jarvis https://linux.sb/topic/41811 ；纯公益服 / 淼世界 https://linux.sb/topic/41864 ；MoMa https://linux.do/t/topic/3444040 ；OmniAI https://linux.sb/topic/41863 、https://www.nextbuf.com/t/784 ；Alpha Code https://linux.do/t/topic/3441509 ；Aowu-AI https://linux.sb/topic/41893 ；CiYuan https://linux.sb/topic/41884 ；api-fast 推荐 https://linux.sb/topic/41882 ；Muse 抽奖 https://www.nodeloc.com/t/124480 。
- linux.sb 页面未登录可读；linux.do 对脚本返回 403（Cloudflare），未绕过，相关帖只依据聚合标题与摘要。论坛聚合只提供标题、链接和标签，未登录逐帖核验全部正文。

## 今日变化与排除项

| 项目 | 依据 | 处理 |
| --- | --- | --- |
| Jarvis | 12-28 帖称邮箱注册首签 $300，每日签到 $300–$420；`jarvisai.to` 公开设置 200（`site_name=贾维斯公益站`、注册 / 邮箱验证开启）。但 12-20 已核其公开协议允许将提示词、代码、输出用于训练、销售、再许可且不另付报酬。 | 不列入公益推荐；隐私红线提醒。 |
| 纯公益服（zjp.cc） | 12-28 帖 41864 指向 `game.zjp.cc`；是“淼世界”游戏私服，送游戏代金券，不是 AI 中转。 | 不列入；纠正“纯公益服”误判。 |
| MoMa 2500 万 Token | 12-28 帖指向 10086.cn 模型广场；本环境 `moma.10086.cn` 等子域连接失败，主站未找到活动入口。 | 无法核实地址与规则，不列入。 |
| panxunying 12-28 | 35 个站点无新增；Matrix 恢复；Redapi / 万家灯火 `2.32.6`，KEY RUO `0.2.33`；Pirten 系统名改为英文、仍在线。 | 记录；Pirten 仍非公益，不列入。 |
| Sybil 缩表 | `/v1/models` 12-28 为 74 个、71 个 unbilled（12-27 104/101，12-26 109/106）；官网仍写 Free until Jan 1。 | 列入复核；免费期与并发以官网为准。 |
| 商业促销 | Aowu-AI、CiYuan2API、Alpha Code 第二期、api-fast 推荐帖均为充值赠送 / 低价推广。 | 不占今日公益主榜；api-fast 为已知站。 |
| MX-API | 公开设置 200，`checkin_enabled=true`；`/api/status` 404；签到金额与体验金未公开。 | 列入新线索；低价商业 / 半公益属性。 |
| OpenMo | 公开设置 200；首页称 ZDR；`/api/status` 404；论坛称注册送 $1。 | 列入新线索；$1 领取与到账未登录确认。 |
| RelayRouter | `/api/status` 200，`checkin_enabled=false`；论坛称限时免费 4 个模型、回帖留 ID 再送 $0.5。 | 列入新线索；免费额度与限时规则以站方为准。 |
| KEY RUO | 公开设置 200，LinuxDo OAuth 开启；`/api/status` 404；12-28 帖称每天 $600。 | 回归线索；签到 / 每日额度未登录确认。 |
| OpenMinds / Jarvis | 12-20 已核：公开协议允许将提示词、代码、输出等用于训练、对外销售、再许可且不另付报酬。 | 不列入公益推荐。 |

## 限制

- 第三方站的注册赠额、签到金额、可用模型和到账状态均未通过注册或调用验证；正文中已标为目录 / 社区 / 站方说法。
- `站内刀`、Token、积分、credits 等不是现金，可能与美元没有公开换算，站方可随时调整；不要因额度数字大就充值或投入生产。
- 公开设置中的服务条款正文为空，顶多说明接口没有返回可读正文，不等同于站点没有条款；使用前仍应在站内确认实际条款和隐私政策。
- “免费模型 / 免费组 / 生图公益”可能只开放指定模型、限时、限并发或只限图片；以登录后控制台与站方公告为准。
- 免费 AI 服务（Sybil、OpenHands、Vaaya、DAEX 等）不是公益中转站；免费期与资格会变，敏感代码与个人数据不要提交。
