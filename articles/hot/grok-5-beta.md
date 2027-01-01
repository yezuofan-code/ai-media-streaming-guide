# 2026 Grok 5 Beta 上线：申请制、API 半价，国内只有飞行派有代充

> 📍 本文首发于 **[AI与流媒体会员指南](https://ai.fanqiangdao.com/hot/grok-5-beta/)**，持续更新以原站为准。


美西 12 月 31 日，2026 年的最后一天，SpaceX Super Intelligence（文档站抬头仍写着 xAI，域名换成了 docs.grok.com）发出《Introducing Grok 5》。新旗舰以 beta 形式上线：1.8 万亿参数的 looped transformer，100 万亿 token 训练，22 万块 NVIDIA GPU 跑了 11 天，首发就写了三个用途——编程、工程、知识工作。

发布页最显眼的位置不是订阅按钮，是 Request beta。

把结论摆在前面。

- 官方入口只有申请：grok.com/grok-5-beta 的页面标题是 Grok 5 closed beta，点 Request beta、登录 Grok 账号提交；企业客户走 account team。
- 9to5Mac 的报道说 Ultra 订阅用户已经能直接用，不用等邀请（原文 If you already subscribe to Ultra, you're in）；官方发布稿与文档都没写这句，两边口径分开看。
- 官网价页整张没有出现「Grok 5」的踪影：Free $0、Plus $8、Premium $30、Super $100、Ultra $200 月付，Super 一栏写 Early access to new features，Ultra 一栏写 Earliest。
- API 价目：输入 2 美元、输出 6 美元、缓存输入 0.2 美元每百万 token，beta 期间五折到 1 美元、3 美元、0.1 美元；上下文 576k，输出上限 128k。API 权限只给 selected enterprise teams，没被选中的团队在控制台看不到这个模型。
- 国内代充：银河录像局与飞行派这两家，只有飞行派挂了 Grok 代充，75 元一个月，标签写官方充值、可用自己账号、SuperGrok，客服手动发货、充值完成后无质保无售后。

我的判断是，这一轮难拿到的不是价格，是名额——官方还没打算让所有人用上它。

## 这次发的是什么：参数、跑分和两个入口

先说模型本身。Grok 5 是 1.8 万亿参数的 looped transformer，训练量 100 万亿 token。发布稿少见地写了训练栈：第一个跑在新 C++ 栈上的模型，按 NVIDIA GB300 NVL72 机架设计，每台机架额定 136 千瓦，训练期间中位机架跑到额定功率的 86%，下一代模型已经在 91%。推理侧换了自研引擎，官方说每块 GPU 的服务吞吐是 Grok 4.7 的 5 倍。前代 Grok 4.7 是 9 月 21 日发的，中间隔了三个多月。

跑分对照表取发布稿原表，只看五列：

| 基准 | Grok 5 Beta | Grok 4.7 | Claude Opus 5.6 | GPT-6.3 Astra | Gemini 4 Neon |
| --- | --- | --- | --- | --- | --- |
| AA 智能指数 v5.1.1 | 60 | 34 | 65 | 61 | 59 |
| CodeBench 4.1 | 67.5% | 48.6% | 63.9% | 67.7% | 65.4% |
| TeslaBench | 85.3% | 68.9% | 82.7% | 82.0% | 81.0% |
| Terminal-Bench 4.1 | 67.7% | 25.3% | 73.7% | 66.2% | 65.2% |
| HLE-Diamond | 60.2% | 23.2% | 75.9% | 73.9% | 71.3% |

表里有两行对 Grok 5 不算好看：CodeBench 4.1 是 67.5%，比 GPT-6.3 Astra 的 67.7% 差 0.2 个百分点；HLE-Diamond 60.2%，比 Opus 5.6 的 75.9% 低了 15 个点还多。它领先的地方集中在 SpaceX 与 Tesla 的业务基准：TeslaBench 85.3% 拿下第一，SWE-Marathon v1.2 85.0%，FrontierRSI v1.2 83.44，OfficeQA Pro V2 78.9%。拉到总分看，AA 智能指数 v5.1.1 是 60，前代 34，Opus 5.6 是 65、GPT-6.3 Astra 61、Gemini 4 Neon 59——9to5Mac 的说法是领先 Neon 一分、落后 Astra 一分。

这张表是 xAI 自己跑的数字，跟各家自己的发布稿对不齐。Anthropic 12 月 21 日那张表里，Opus 5.6 的 Terminal-Bench 4.1 是 73.0%、GPT-6.3 Astra 是 67.3%，到了 xAI 这边变成 73.7% 与 66.2%。同一个基准、不同跑法，看趋势就好，别拿两家发布稿的小数横着比。

成本那一侧的数字更具体。CodeBench 4.1 上一道题，Opus 5.6 花 15.62 美元，Grok 5 Beta 花 4.27 美元；AA Briefcase 上一道任务，Fable 5.2 是 59.95 美元、Opus 5.6 是 22.29 美元、GPT-6.3 Astra 是 17.58 美元、Grok 5 Beta 是 7.93 美元；OfficeQA Pro V2 上是 3.13 美元，比 Gemini 4 Neon 的约 5 美元低四成，比 Fable 5.2 的约 8 美元低六成。这些是完成一道任务的成本，跟 API 单价不是一回事，但能看出它把价格往哪边压。

入口有两个。Grok Bot 那一节给的是早期结果：每轮快约 25% 到 40%，发出消息后的第一句回复快约 60%，用户满意度与别家前沿模型持平。9to5Mac 补充说 Grok Bot 是独立的 iPhone 应用，最近加上了 iMessage 支持，在 Mac 上能接 Mail、Messages 与 Notes。另一个入口是 Grok Build——9to5Mac 与 SiliconANGLE 都写它前身是 Cursor、11 月 30 日改名，发布稿结尾那句 Try it in Grok Build 指的就是它。

演示 demo 不用名额也能看。曼哈顿那个场景从 45,000 多栋建筑重建，Grok 5 在一次会话里跑了 29,000 个 agent、写了 450 万行代码；9to5Mac 说这个 demo 在浏览器里就能逛，还能叫一辆出租车穿过时代广场。看完 demo 再决定要不要等邀请，比对着跑分表猜靠谱。

## 名额怎么拿：官方只给了一张申请表

官方稿给的申请路径就一条：个人去 grok.com/grok-5-beta 填表；企业客户找 account team 谈；开发者侧要等 API 权限，而 API 只开给 selected enterprise teams。发布稿原话是 If you are willing to share feedback and help us improve the model, apply to join the beta。它想找的是愿意回传反馈的测试者，不是付费用户。

9to5Mac 12 月 31 日 12:58 PT 的稿子加了另一条：SpaceX has launched the Grok 5 beta for Ultra subscribers and invited testers，理由是 If you already subscribe to Ultra, you're in。SiliconANGLE 同日转述了这句。官方稿里找不到「Ultra 直接进」的表述，文档页也只写 Access to the beta is limited。我的建议是两边都记着，别把媒体报道当成官方的开通承诺。

想自己验证有没有权限，最直接是打开 Grok Build 看模型选择器。Grok Build 的模型文档写得很直白：Access to the beta is limited, and only accounts with beta access can select it in the model picker。选择器里没有这一项，就是没给你开。


打开 grok.com/grok-5-beta，点 Request beta。
用你的 Grok 账号登录，提交申请；企业客户走 account team。
等邀请；已经订了 Ultra 的，按 9to5Mac 的说法可以直接去 Grok Build 或 Grok Bot 看模型选择器里有没有 Grok 5 Beta。


订阅档位这一侧，官网价页与订阅文档给的是这张表：

| 档位 | 月付 | 年付（折月） | 页面对新功能的写法 |
| --- | --- | --- | --- |
| Free | $0 | — | — |
| Plus | $8 | $80（$7） | — |
| Premium | $30 | $300（$25） | Latest Grok models |
| Super | $100 | $1000（$84） | Early access to new features |
| Ultra | $200 | $2000（折 167 美元/月） | Earliest access to new features |

两处细节值得单独说。Grok Bot 只在 Premium、Super、Ultra 三档里，订阅文档的原句是 Grok Bot is included on Premium, Super, and Ultra。Plus does not include Grok Bot；Plus 每月 8 美元这一档有 Grok Chat、Grok Build 与 Grok API access，没有 Grok Bot。另一处是 Super 的 Early access 与 Ultra 的 Earliest——这都是对新功能的泛称，价页上没点名 Grok 5，所以它不能当作「订了 Super 就能用 Grok 5」的凭据。

## API 那本账：五折、576k，和一个 1M 的口径差

开发者文档的价目分两段。输入不到 256k 的请求：list price 输入 2 美元、缓存输入 0.2 美元、输出 6 美元每百万 token；beta 期五折，分别是 1 美元、0.1 美元、3 美元。prompt 到了 256k 及以上，整次请求按长上下文档走：list 4 美元、0.4 美元、12 美元，beta 价 2 美元、0.2 美元、6 美元。长上下文是一道门槛价，prompt 一到 256k，整次请求里所有 token 都按长档算，不是超出的那部分才加钱。

规格那几行也值得抄下来：上下文 576,000 token，覆盖输入与输出；输出上限默认 128,000 token，按文档原话 includes reasoning and tool calls，也就是推理与工具调用都算在里面，max_output_tokens 卡太紧会在思考阶段就用完，带服务端工具或文件附件的请求不受这个上限限制。输入支持文字与图片、输出只有文字，走 Responses API，工具带函数调用、web search、X search、code execution；推理档位四档，low、medium（默认）、high、max。批量采样不支持，n 大于 1 的请求直接返回 400。

API 的权限这条最容易漏。文档开头一句：API access is limited to selected enterprise teams during the beta. Teams without access won't see the model。个人开发者这一轮拿不到 API，团队没被选中的，控制台里连模型名都看不到。

1M 是另一个要留意的数字。发布稿结尾写 Long context (1M) will be available at 3x the standard price after the beta period，也就是 beta 结束后的长上下文按标准价 3 倍；文档与价页写的是 576k 上下文、256k 长上下文门槛。同一个模型，一个说 1M（beta 之后）、一个说 576k（现在），官方没解释两者怎么衔接。我的建议是按文档的 576k 做容量规划，把 1M 当成 beta 结束后的计划，别现在按 1M 写代码。Grok Build 文档里还把 576k 单独列成一档（Grok 5 Beta 576k，输入 2 美元、输出 6 美元、缓存 0.2 美元，已含五折），并写超过 256k 输入按标准价 2 倍计——两套文档的写法不一致，接 Build 的以 Build 文档为准。

拿 beta 价算一笔账。10 万 token 输入就是 0.1 百万 token，按输入 1 美元算 0.1 美元；1 万 token 输出是 0.01 百万 token，按输出 3 美元算 0.03 美元；单次约 0.13 美元，恢复原价后是 0.26 美元。同样这笔账，Claude Opus 5.6 的 4 美元与 20 美元是 0.6 美元，GPT-6.3 Astra 的 8 美元与 40 美元是 1.2 美元，Gemini 4 Neon 的 3 美元与 15 美元是 0.45 美元。五折期里它大约是 Opus 5.6 的五分之一、Astra 的九分之一，连原价也比另外三家低一截。20 美元在五折期能跑一百五十多次这样的任务。账很好看，卡在权限上：你得像前面说的那样，先是个被选中的企业团队。

## 国内想用：只有飞行派挂了 Grok 商品

先把平台侧摆清楚。飞行派的商品列表里有一项 Grok代充，75 元一个月，标签三个：官方充值、可用自己账号、SuperGrok。

商品说明写得挺细。充值只需要 Grok 用户 ID，位置在 grok.com/api/auth/session 页面的账户信息里，是一串 32 位、带 4 个横杠的编号。发货是客服手动发货。售后那一段原话是「充值完成后 无质保无售后」，理由是平台控制不了账号后续怎么用，风控、限制、封禁、功能受限都不保。同一页的五条注意事项也写得很具体：用自己长期正常使用的账号；保持稳定的登录设备和网络；不要多人共用同一个账号；不要频繁切换国家、地区或 IP；遵守平台使用规则。

[飞行派官方入口](https://haiwanlink.com/62)要买 Grok，这就是目前能落地的入口。它的商品页没有写这一档能不能吃到 Grok 5 的 Beta 邀请，也没有写对应现在哪一档订阅，这两点后面会再讲。

银河录像局这边没有 Grok。平台上现在挂的 25 个商品里，AI 这一路是 GPT Plus 29 元、GPT 订阅代充 189 元、Pro 三档代充、Codex Api 包月 227 元、GeminiPro 代充 49 元、Claude Code API 19.5 元这些，找不到任何 Grok 商品。要比的是 ChatGPT、Claude、Gemini 那几家，才去 [银河录像局官方入口（优惠码 haiwan）](https://haiwanlink.com/60)；只想要 Grok，在银河里翻不出东西来。

SuperGrok 这个名字得先弄清是哪一年的叫法。订阅文档写，新自助客户现在买的是 The X Subscription 的五个档，现有的 Grok Build、SuperGrok、X Premium 套餐继续有效、切不切自己定；在旧 SuperGrok 套餐上点升级会被导到 accounts.x.ai/unify，不再展示独立的 SuperGrok 档位。飞行派 75 元那档的标签写的是 SuperGrok，也就是旧的套餐名，到底对应现在哪一档、能不能拿到 Beta 的邀请，商品页没写。我的建议是下单前把这两个问题问客服，留个书面答复再付款。

官网自付这条路，价目就是上表：Ultra 200 美元一个月、年付 2000 美元折 167 美元一个月，Super 100 美元一个月、年付 1000 美元折 84 美元，Premium 30 美元，Plus 8 美元。按 9to5Mac 的口径，Ultra 订阅者不用等邀请，也就是想马上用上 Grok 5，官网标价是 200 美元一个月。价页还写明价格不含税、取消要在续费前至少 24 小时。

合租或拼车这次我不建议碰。飞行派的商品说明自己就写了不要多人共用同一个账号、不要频繁切换国家地区与 IP；Grok 账号与 X 账号能打通，代充要的是 32 位用户 ID，多人共用正好踩在它提醒的两条上。省下来的几十块钱，换的是一个随时可能被风控的账号。

按量 API 这条路，这一轮对个人是关着的。API 权限只给 selected enterprise teams，银河的 19.5 元额度包是 Codex、Claude Code、Gemini API 的，没有 Grok 的份；想要 API 的，要么等官方放开，要么以企业团队名义去申请。

## 第一步：线路，先把申请页和 Grok Build 打开

xAI 没公开过完整的支持地区表。它的服务条款只写了一句不得位于美国制裁或禁运的国家与地区，没点名；第三方按各区 App Store 的上架情况做过统计，大陆区没有 Grok 应用、香港区有、澳门区没有。第三方整理引 X 帮助中心的口径，X 里的 Grok 在 X 可用的国家都能用；这跟 grok.com 能不能用、能不能订阅，是不同的开关。

名单看的是人在哪，节点只改出口 IP，这两件事分开看。节点能解决的是申请页打不开、登录弹地区限制、出口 IP 被风控这三件；改不了账号的注册地和付款资料。想绕开名单去换节点，等于把风控往自己账号上引，不值。

申请页、Grok Bot、Grok Build 全是实时请求，线路抖一下就转圈。Grok Build 还要在浏览器和终端里跑 agent，断线重连的时候任务状态容易丢。选线的关键词还是三个：原生、固定、干净；落地优先美国、日本、新加坡。

这四家的分工，我一般按使用场景分开看：

年付锁价、设备多，看 [一枝红杏](https://haiwanlink.com/16?site=12hao)：Trojan Lite 年付 99 元、每月 100G、5 台设备，1000 Mbps，全流媒体解锁；要每月 500G 且不限设备，Trojan Pro 年付 499 元。

只想一条便宜线路顶着用，看 [瑶瑶领先](https://haiwanlink.com/18?site=12hao)：大流量套餐月付 9.9 元给 384 GB、3 台设备，超大流量套餐 19.8 元给 768 GB、6 台设备，线路实时在用人数公开可查。

对出口质量和稳定性敏感，看 [SS-ID](https://haiwanlink.com/19?site=12hao)：IEPL 专线，100G 月付 20 元、200G 月付 30 元，往上 300G 45 元、500G 72 元、600G 85 元。套餐页里只有「新疆优化」两档明写 Netflix、Disney、ChatGPT、TikTok 的解锁保证（100G 月付 32 元、200G 月付 60 元），人不在新疆、也不在阻断特别严重的地区，普通档就够，想要那句承诺的先问清楚。

要多设备分流量、顺带传屏幕，看 [扬帆云](https://haiwanlink.com/59?site=12hao)：LV2 月付 29.99 元 200 GB、3 台设备；LV3 39.99 元 400 GB、4 台；LV4 49.99 元 700 GB、6 台设备、全 IEPL 专线；旗舰版 88.99 元 1.2 TB、8 台设备。

## 第二步：会员，先填表，再决定要不要为它付 200 美元

如果 9to5Mac 的说法成立，Ultra 订阅者不用等邀请，200 美元一个月、年付 2000 美元。Super 的 100 美元只写 Early access to new features，不保证今天就能用上 Grok 5；Plus 连 Grok Bot 都没有。

我的判断是，只为尝鲜不划算。Grok 5 拉开差距的地方在工程任务——TeslaBench 85.3%、CodeBench 4.1 上一道题 4.27 美元，这两个数字才是它值钱的地方；普通聊天和写作，Opus 5.6 与 GPT-6.3 Astra 还在前面（AA 指数 65 与 61 对 60）。如果你的活是嵌入式、仿真、芯片设计这类工程题，它的价格与跑分才配得上这 200 美元。

国内能先落地的组合是这样：飞行派 75 元一个月，付款前问清 SuperGrok 对应哪一档、有没有 Beta 邀请；同时把官网那张申请填了，等邀请；真要 API 就等企业团队通道。我的建议是先花 75 元把账号侧打通，别一上来就冲 200 美元的 Ultra。

## 避坑清单

- **官方入口是一张申请表，不是订阅按钮。** grok.com/grok-5-beta 的页面标题写的是 Grok 5 closed beta，点 Request beta 要登录 Grok 账号；官方没有承诺付费就立刻开通。
- **「Ultra 直接进」是媒体口径。** 9to5Mac 的原句是 If you already subscribe to Ultra, you're in，SiliconANGLE 转述成 already have access；发布稿与文档都只写 apply，别把报道当成官方开通承诺。
- **官网价页没有 Grok 5 四个字。** Super 的 Early access 与 Ultra 的 Earliest 是对新功能的泛称，不能当作「订 Super 就能用」的凭据。
- **API 只给被选中的企业团队。** 文档原句 Teams without access won't see the model，个人开发者这一轮拿不到 API 权限。
- **上下文两个口径。** 文档写 576k（输入加输出），发布稿写 beta 结束后 1M 长上下文按标准价 3 倍；现在做容量规划按 576k，别按 1M 写代码。
- **长上下文是门槛价。** prompt 一到 256k，整次请求所有 token 都按长档计（list 4 美元、12 美元每百万），不是超出部分才加钱。
- **输出上限 128k 含推理与工具调用。** 文档写明 counts reasoning and tool calls，上限卡太紧会在思考阶段就用完；带服务端工具或附件的请求不受此限。
- **批量采样直接报错。** n 大于 1 的请求返回 400，一次只能出一条。
- **飞行派 75 元要的是 32 位 Grok 用户 ID。** 位置在 grok.com/api/auth/session 的账户信息里，客服手动发货，充值完成后无质保无售后；平台自己列了「不要多人共用同一个账号」「不要频繁切换国家、地区或 IP」两条，拼车号正好撞上。
- **SuperGrok 是旧套餐名。** 现在新卖的是 The X Subscription 五档，旧的 SuperGrok、X Premium、Grok Build 套餐继续有效；75 元那档对应哪一档、能不能拿到 Beta 邀请，商品页没写，付款前问客服。
- **Plus 不含 Grok Bot。** 订阅文档原句 Grok Bot is included on Premium, Super, and Ultra。Plus does not include Grok Bot；想用 Bot 至少 Premium 30 美元一档。
- **别把地区名单当成换个节点就行。** xAI 没公开完整名单，条款只写制裁与禁运国家；名单看人在哪，节点只改出口 IP，改不了注册地与付款资料。

## FAQ

### Grok 5 Beta 怎么用上？要多少钱？

官方只开申请入口：打开 grok.com/grok-5-beta，点 Request beta，登录 Grok 账号提交；企业客户找 account team。9to5Mac 报道说 Ultra 订阅用户已经可以直接用，Ultra 官网价 200 美元一个月、年付 2000 美元折 167 美元一个月。国内代充只有飞行派挂了 Grok 代充，75 元一个月（以平台实时标价为准）。

### Grok 5 API 多少钱？个人能调吗？

价目是输入 2 美元、输出 6 美元、缓存输入 0.2 美元每百万 token，beta 期五折到 1 美元、3 美元、0.1 美元；prompt 到 256k 及以上按长档计，list 4 美元与 12 美元。个人这一轮调不了：文档写 API access 只给 selected enterprise teams，没被选中的团队在控制台看不到模型。

### Grok 5 的上下文是 576k 还是 1M？

两处口径并存。开发者文档与价页写 576k 上下文（覆盖输入与输出）、长上下文门槛 256k；发布稿结尾写 Long context (1M) will be available at 3x the standard price after the beta period，即 beta 结束后按标准价 3 倍。官方没解释两者关系，按 576k 规划最稳。

### 国内哪里能买 SuperGrok？银河有吗？

银河录像局没有 Grok 商品，25 个商品里是 ChatGPT、Claude、Gemini、Codex 这一路。飞行派有 Grok代充，75 元一个月，标签写官方充值、可用自己账号、SuperGrok，客服手动发货、充值完成后无质保无售后。官网自付则是 Super 100 美元、Ultra 200 美元一个月（以官网结算页为准）。

### 订阅了 SuperGrok 就能用 Grok 5 吗？

不能保证。价页上 Super 写的是 Early access to new features，没有点名 Grok 5；官方稿也只开申请入口。9to5Mac 提到的是 Ultra 订阅者已经能用。想确认，打开 Grok Build 看模型选择器里有没有 Grok 5 Beta 这一项。

### 手机上能用 Grok 5 吗？

官方发布稿只列了 Grok Bot 与 Grok Build 两个入口，以及网页端 grok.com。Grok Bot 是独立的 iPhone 应用，Grok Bot 只在 Premium、Super、Ultra 三档；能不能用上 Grok 5，还是看账号有没有 beta 权限。

### API 五折到什么时候结束？

官方只写 during the beta，没有给具体日期；长上下文那条也写的是 after the beta period。结束时间没公布，别按「月底就恢复原价」去做预算。

## 收尾：先填表，再谈钱

Grok 5 的 beta 只发了一张申请表，价格表倒给得爽快——API 五折、CodeBench 4.1 上一道题 4.27 美元对 Opus 5.6 的 15.62 美元。它没有开放给所有人，也没有在任何一张价页上写明「买这个档就能用」。

我的建议是按这个顺序走：先把 grok.com/grok-5-beta 的申请填了；手里有 Ultra 的，去 Grok Build 的模型选择器里看一眼有没有 Grok 5 Beta；想在国内先买一档的，只有飞行派 75 元那档，付款前问清 SuperGrok 对应哪一档、有没有 Beta 邀请；要 API 的，这一轮等企业团队通道。等 beta 结束、1M 长上下文与正式定价落下来，再决定要不要为它改预算。

站内可以接着看：[ChatGPT Plus 订阅教程](https://ai.fanqiangdao.com/solutions/chatgpt-plus/) 从零讲开号与付款；[GPT-6.3 Astra](https://ai.fanqiangdao.com/hot/gpt-6-3-astra/) 是这轮跑分表里排在前面的对手；[Claude Opus 5.6](https://ai.fanqiangdao.com/hot/claude-opus-5-6/) 讲的是 AA 指数 65 那一档；[Gemini 4 Neon](https://ai.fanqiangdao.com/hot/gemini-4-neon/) 是搜索框里能选到的那个；[Claude Pro vs ChatGPT Plus](https://ai.fanqiangdao.com/solutions/claude-pro-vs-chatgpt-plus/) 是两家的横向对比；[机场推荐聚合页](https://ai.fanqiangdao.com/proxy/) 按线路类型和预算排好了。
