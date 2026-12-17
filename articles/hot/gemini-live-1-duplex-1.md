# 2026 年 Gemini Live 1 国内怎么用：应用里免费升级，Duplex 1 只在 API 按分钟计费

> 📍 本文首发于 **[AI与流媒体会员指南](https://ai.fanqiangdao.com/hot/gemini-live-1-duplex-1/)**，持续更新以原站为准。


12 月 16 日 20:00 UTC（北京 12 月 17 日 04:00），Google DeepMind 发布 Gemini Live 1 和 Gemini Live Duplex 1。上一代 Gemini 4 Live 是 12 月 2 日发的，中间隔了 14 天。9to5Google 的标题写得很直接：just 14 days after its last audio model。

官方说法是两个模型共用一套升级过的 Gemini 4 Live 底座，再沿用 Gemini Transcribe 1 起的新命名规矩，统一叫「1」。先把结论摆出来。

- 手机上只想试试：不用花钱。Gemini 应用里的 Gemini Live 由 Gemini Live 1 驱动，Android 和 iOS 免费、70 多种语言，正在推送。
- 想要「挂断后继续干活」的 Tasks 更高额度：订阅页给的是五档文字——Limited、More、Expanded、Higher、Highest，分别对应免费、AI Plus 4.99 美元、AI Pro 19.99 美元、AI Ultra 5x 99.99 美元、20x 199.99 美元。官方没公布每档的次数。
- 想做全双工（边听边看边说、能中途插话）：目前只有 AI Studio 和 Live Interactions API，模型名 gemini-live-duplex-1，按分钟 0.09 美元计费，免费层 1 个并发、每天 5 次请求。Gemini 应用里没有它。
- 国内要解决的还是两件事：一个能在支持地区用的 Google 账号，一条能稳稳连到那个地区的线路。Gemini 支持地区表里，中国大陆写的是 Workspace only，香港、澳门、台湾都在名单内。

## 两个模型，分工不是一回事

名字里都带 Live，干的事不一样。Live 1 接的是上一代生产引擎的班，Duplex 1 是 Google 的第一个全双工模型。

| 项目 | Gemini Live 1 | Gemini Live Duplex 1 |
| --- | --- | --- |
| 定位 | 生产级实时对话引擎，跑全球规模的语音 agent | 第一个全双工模型，能同时看、听、说 |
| 语言与音色 | 70 多种语言、2000 多种预设音色 | 主要以英语优化，同样支持 2000 多种音色 |
| 输入 | 文本、图像、音频、视频 | 16 kHz PCM 音频加 1 FPS JPEG 视频 |
| 入口 | Gemini 应用手机端、AI Studio、Live Interactions API、BidiGenerateContent | 只有 AI Studio 与 Live Interactions API（WebRTC / WebSocket），v1beta |
| 跑分 | AA Speech-to-Speech 第 3；Tau-Bench 3.0 Voice 88.0%（前代 79.2%） | AA Speech-to-Speech 第 1；Full-Duplex-Bench v1.5 平均 88.4% |
| 计费 | 按 token，音频输入 0.005 美元/分钟、输出 0.018 美元/分钟 | 按会话秒数，纯音频 0.09 美元/分钟、音视频 0.105 美元/分钟 |

以前的语音 AI 是轮次制：你说完、它等你停下、再回话。Duplex 1 把三路流塞进同一条时间线——你的声音、你的镜头画面、它自己的话音，都不排队。你说话说到一半卡住，它不会断；你插一句「对」，它不中断；它还会在你说话时给「mm-hmm」这类应声，觉得你跑偏了会主动插话。官方在 Full-Duplex-Bench v1.5 给了 88.4% 的平均分，这项基准测四件事：用户打断、听者应声、背景杂音、旁聊，同时新开了 LiveAV-Bench 专测「边播视频边对话」。

Live 1 管另一头：多语言任务完成度提上来，边说边调工具时不再复读「让我查一下」，长对话里的音色保持一致。两处改动直接关系到钱包：两个模型都支持隐式上下文缓存，缓存命中的输入 token 按 5% 计费（95% 折扣），显式缓存不支持；每条输出的音频流都带 SynthID 水印。

有一句官方提醒值得原样记住：Duplex 1 会持续监听，可能录到麦克风或摄像头附近别人的声音和画面，不要用在常开的应用里，要给终端用户提示并按当地法律取得同意。这不是免责套话，是它跟轮次制模型在隐私上的结构差别。

## 消费侧：Gemini 应用的更新分两条时间线

12 月 14 日 17:00 UTC（北京 12 月 15 日 01:00），Google 先发了消费侧那篇《The biggest upgrade to Gemini Live yet》，把 Gemini Live 从「有问必答的助手」改成「会替你干活的 agent」：

- 边聊边派活。不挂断，一次交办多件事，比如把晚饭改到周五、盯几个包裹的送达日期、回一封埋在收件箱里的邮件。中途改主意，直接打断改口，其它任务照跑；活干完或有事要问你时，它挑对话间隙播报。
- 镜头和屏幕变成动作。对着一堆待整理的衣物拍，让它在 Google Sheets 里分出捐赠和库存清单；把正在比价的航班、菜谱、年货整理成一份 Google Docs。
- 挂断后继续干。任务交出去就能挂电话、锁屏，Gemini 在 Gmail、Calendar、Drive、Docs、Sheets 和网页里跑完，再发通知；回来接着聊时，如果 Memory 开着，它会记得你停在哪。
- 进度看得见、动手前先问。点屏幕顶部的 activity manager 能看每一步；发邮件、改共享文档、改日历邀请之前，它会先问你要许可；History 开着可以回看逐字稿。

官方给的数：过去半年每天用 Gemini Live 的人翻倍，语音响应速度快了 30% 以上。

然后才是 12 月 16 日 20:00 UTC 那篇——Gemini Live 1 今天起在 Gemini 应用的手机端上线，并且「Gemini Live 1 也驱动着 Gemini 应用里 Gemini Live 的这次大更新」。所以 12-14 那一批功能是先在应用里落地，12-16 再把底座换成 Live 1，两条时间线要分开写；说「12 月 17 日 Gemini 应用才升级」是错的。

## 谁能用、哪档够用：五档文字没有数字

发布说明里那几句限定词要划出来。原文是：Rolling out free of charge on Android and iOS. Available everywhere Gemini Live is available except the EEA, U.K., Switzerland, and Nigeria. Compatibility may vary. Some features require setup or subscription. Supervise closely, interrupt when needed. 18+.

拆开看是四条。平台只写了 Android 和 iOS，网页版没提。地区是「除 EEA、英国、瑞士、尼日利亚之外的 Gemini Live 可用地区」，所以免费是真的，处处可用不是。条件写了「部分功能需要设置或订阅」，还有 18 岁以上。同一批更新里另一个「新 Gemini agent」（左侧菜单点 Agent 那个），官方写的开放范围是英语的美国、加拿大、澳大利亚，外加加拿大法语与韩国韩语，18+ 个人账号、覆盖 web 与手机与桌面——它和 Gemini Live 不是一个入口，地区名单也别混着算。

真正决定你掏多少钱的是订阅页功能表里「Tasks in Gemini」那一行。按档位写的是 Limited、More、Expanded、Higher、Highest 五个词，对应免费 0、AI Plus 4.99 美元、AI Pro 19.99 美元、AI Ultra 5x 99.99 美元、20x 199.99 美元。官方只给了这五个词，没给次数，也没有明说免费档的 Tasks 能不能挂断后继续跑。

我的判断是：别把「挂断后继续干」当成付费专属功能去宣传，先拿自己的号跑一次——在活动管理器里看它到底跑了几步、卡没卡。五档的差别更像额度密度，不是有没有这个功能。想要更稳的额度，AI Plus 4.99 美元给的是 2 倍标准额度、Gemini in Gmail、400 GB 存储；AI Pro 19.99 美元是 4 倍标准额度、Gemini 4 Neon、Antigravity 扩展额度、YouTube Premium Lite 与 5 TB 存储（附带分地区的说明，以结算页为准）。

## 开发者侧：两条计费表，算法完全不同

Duplex 1 只在 AI Studio 和 Live Interactions API，v1beta，WebRTC 与 WebSocket 两种接法，老的 BidiGenerateContent 不支持。价格按两条表收：

| 项目 | Duplex 1 价格 |
| --- | --- |
| 会话时间，纯音频 | 0.09 美元/分钟，按秒计费 |
| 会话时间，音频加视频（1 FPS） | 0.105 美元/分钟（0.09 音频加 0.015 视频） |
| 会话时间，待机 standby | 0.02 美元/分钟，coming soon 未开放 |
| 思考输入（文本） | 1.50 美元/百万 token |
| 思考输出（含思考与函数调用） | 7.50 美元/百万 token |
| 思考输入缓存 | 0.075 美元/百万 token（只支持隐式缓存） |
| Search grounding | 每月 5,000 次免费（Gemini 3 及更新模型共用），之后 14 美元/千次，日上限 1,500 次 |

计费细则比价目表更要紧。从会话连上到断开，按秒计，你说话、它说话、双方都不说话，都按同一个会话时长价扣；只有主动结束（interaction.complete）或断开（interaction.disconnect）之后才是 0。WebRTC 会话如果一句话没说就结束，按 15 秒最低计一次；WebSocket 按实际整秒，没有最低。建立阶段失败不收钱。

官方给的例子是 10 分钟纯音频 0.90 美元；按同一单价算，1 小时是 5.40 美元。换到订阅这边算一笔：19.99 美元约等于 222 分钟 Duplex 纯音频，不到四小时，思考 token 还另算。

Live 1 走 token 计费：

| 项目 | Live 1 价格（付费层） |
| --- | --- |
| 输入，文本 | 0.75 美元/百万 token |
| 输入，音频 | 3.00 美元/百万 token，或 0.005 美元/分钟 |
| 输入，图像与视频（1 FPS） | 1.00 美元/百万 token，或约 0.015 美元/分钟 |
| 输出，文本 | 4.50 美元/百万 token |
| 输出，音频（含思考 token） | 12.00 美元/百万 token，或 0.018 美元/分钟 |
| 上下文缓存 | 文本 0.0375、音频 0.15、图像与视频 0.05 美元/百万 token |
| 免费层 | 免费，但限额：5 RPM、65,000 TPM、每天 20 次请求、共享并发 5 |

按官方每分钟单价折算，Live 1 一来一回各一分钟约 0.023 美元，一小时约 1.38 美元，差不多是 Duplex 1 纯音频的四分之一，而且 Live 1 支持 70 多种语言。要打多语种语音 agent，Live 1 既便宜又对口；要做「人机插话、边看边聊」的实时协作者，才轮到 Duplex 1。两者的免费层也在明面上：Duplex 1 免费 1 个并发、5 RPM、每天 5 次请求；Live 1 免费 5 个并发、5 RPM、每天 20 次。试手感够，拿来排生产计划不够。

另外两个限制容易被忽略。Duplex 1 不支持翻译模式，实时语音翻译要用 Gemini 4 Live Translate；Duplex 1 也不支持语音复刻。WebSocket 直连要自己每 100 到 500 毫秒发一段静音块保活，不发就会在 60 秒空闲超时后断会话，而这几十分钟的静音同样按活跃会话时间计费——官方干脆建议用 WebRTC 省掉这层。

## 第一步：网络与账号，先把地区这关过了

Gemini 的支持地区表里，中国大陆那一行写的是 Workspace only，个人 Google 账号在大陆打不开 Gemini 应用；香港、澳门、台湾、新加坡、日本、韩国都在名单内。Google AI Plus、Pro、Ultra 的可用地区名单里，香港、澳门、台湾也在列。

这一轮的入口比上一代更吃链路。语音会话是连续流，摄像头和屏幕按 1 FPS 持续上传，Duplex 1 在 WebSocket 直连下还要每 100 到 500 毫秒发静音保活；挂断后的背景任务则要求账号在 Gmail、日历、Drive 里持续在线。线路一断，轻则会话重连，重则直接结束、任务停在一半。节点选的是稳，不是打开网页那一下快。

我一般按三个场景挑：手机长时间挂语音、偶尔分享屏幕、后台跑多步任务。按这三个场景看四家。

[一枝红杏](https://haiwanlink.com/16?site=12hao) 是年付锁价：探春 Trojan Lite 年付 99 元、每月 100G、5 台设备，1000 Mbps，全球多线路可选；设备多、想一步到位就看寻梅 Trojan Pro，年付 499 元、每月 500G、不限设备数。

[SS-ID](https://haiwanlink.com/19?site=12hao) 主打 IEPL 专线加速：100G 月付 20 元、200G 月付 30 元，再往上 300G 45 元、500G 72 元、600G 85 元。套餐页里只有「新疆优化」两档明写 Netflix、Disney、ChatGPT、TikTok 的解锁保证，100G 月付 32 元、200G 月付 60 元。不在新疆、也不在阻断特别严重的地区，普通档就够；想要这句承诺的先去问清楚。

只想花一杯奶茶钱先验证能不能打开，[瑶瑶领先](https://haiwanlink.com/18?site=12hao) 的大流量套餐月付 9.9 元给 384 GB、3 台设备，超大流量套餐 19.8 元给 768 GB、6 台设备，全线路的实时在用人数公开可查。要一边开会一边传屏幕，再往上一档看 [扬帆云](https://haiwanlink.com/59?site=12hao)：LV2 月付 29.99 元 200 GB、3 台设备；LV4 月付 49.99 元 700 GB、6 台设备、全 IEPL 专线。

## 第二步：会员怎么开，四条路各有代价

第一条是官方直开。AI Plus 4.99 美元、AI Pro 19.99 美元、AI Ultra 5x 99.99 美元或 20x 199.99 美元，按月计，需要境外支付方式，账号地区要落在支持名单里。好处是账号、Gmail、日历、Drive 都是你自己的，Tasks 额度按档位走，后台任务跑在你自己的号上。要连邮箱和日历才能用上「挂断后继续干」，这条路的权限边界最清楚，也是我建议优先试的路径。

第二条是代充。银河录像局和 Gemini 沾边的商品按官网实时抓取是这几样：

[银河录像局官方入口（优惠码 haiwan）](https://haiwanlink.com/60)GeminiPro 代充 49 元/月，周期一栏写的是「镜像月付」，同一件商品还有镜像季付 119 元、镜像年付 299 元（以平台实时标价为准）。条款写得很细：谷歌均为活动账号，仅保障有 Gemini Pro 会员，不保障任何其他功能，有封号概率，买完请改密码，Pro 售后 2 次限 2 个月内，Ultra 质保 7 天。规格里另外挂着两档代充：代充 ultra 5X 月付 1000 元、代充 ultra 20X 月付 1899 元（以平台实时标价为准），小字标的是「代充 不质保封号」，和条款里的「Ultra 质保 7 天」打架——下手前把质保按哪句算、是不是充到你自己号上问清楚。

商品名叫 GeminiPro 而不是 Google AI Pro，它对应官网哪一档、这号登录 Gemini 应用能不能开 Tasks、能不能连 Gmail 和日历，条款里都没写。我的建议是把它当「不确定权益的镜像档」看待，别默认 Tasks 额度会跟着来。同一家还有 19.5 元的 Gemini API 额度包（20 美元额度，APINEBULA 中转站兑换码，条款写明只支持 CLI 调用），以及 20 元的 Google 独立账号——那件商品的条款自己写着「不建议购买或者开通谷歌的官方付费服务」，想自开 AI Plus 的人别拿这种号去绑支付。

[飞行派官方入口](https://haiwanlink.com/62)飞行派没有 Gemini 订阅车位。Google 相关的只有 15 元的 Google 账户，手动注册、质保 24 小时内首登、登录成功后无售后。它不是 AI 档，买它换不来 AI Plus 或 Pro，也没有 Tasks 额度，别为「Google」三个字花这笔钱。飞行派的 AI 线还是 ChatGPT 代充 59 元、拼车 49.99 元、Claude 订阅 169 元那几样。

第三条是合租或成品号。这一轮要把账算清：Gemini Live 的后台任务会跨 Gmail、Calendar、Drive、Docs、Sheets 跑，共享的 Google 账号意味着同一邮箱、同一日历、同一 Drive 里的东西同号的人都看得见，History 开着还能回看逐字稿。把工作邮箱和日历连进一个多人共用的号，代价比纯聊天大得多。我认为这类活别用合租号省那几十块。

第四条是按量 API。先在 AI Studio 用免费层摸（Duplex 1 每天 5 次、1 并发；Live 1 每天 20 次、5 并发），确认要接进产品再绑卡。国内想省汇率差，看银河的 Gemini API 19.5 元/20 美元额度：按 Duplex 1 的 0.09 美元/分钟折算约 222 分钟（以平台实时标价为准），但条款写的是「仅支持在 CLI 内调用」，Live Interactions 要的 WebRTC / WebSocket 实时会话接不上——真要接 Duplex 1，只能走官方 API 绑卡。

## 避坑清单

- **Gemini 应用里只有 Live 1，没有 Duplex 1。** 全双工现在是 API 模型，入口只有 AI Studio 和 Live Interactions API。为「全双工」去买 99.99 美元的 Ultra，应用里也给不了你。
- **Duplex 1 的计时是连上就开始扣。** 说话、静音都按秒计费；WebRTC 会话一句话没说就结束，按 15 秒最低计一次。
- **保活的静音也收钱。** WebSocket 直连必须每 100 到 500 毫秒发静音块，不发 60 秒空闲超时断线；官方建议用 WebRTC。
- **免费层很薄。** Duplex 1 免费层 1 个并发、每天 5 次请求；Live 1 免费层 5 个并发、每天 20 次。按这个排生产计划会天天撞墙。
- **v1beta，只认 Live Interactions API。** Duplex 1 走 WebRTC 和 WebSocket，BidiGenerateContent 不支持，第三方合作伙伴插件和 Vertex AI 也不支持；store 必须设 false，断线后 60 秒空闲就结束，不保留跨会话记忆。
- **它不会翻译。** Duplex 1 的当前限制里明写不支持翻译模式，实时语音翻译要走 Gemini 4 Live Translate；语音复刻同样不支持。
- **视频只有 1 FPS 固定分辨率。** 小字、密集图表、快速动作会看不清；官方还提醒不要用在常开应用，因为它会录到旁边人的声音和画面。
- **「免费 70 多种语言」有地区例外。** EEA、英国、瑞士、尼日利亚不在这次推送范围；官方只写了 Android 和 iOS，网页版没提。
- **Tasks 五档只给了文字，没给次数。** 官方没公布 Limited 到 Highest 各是多少，第三方写的数字只能当参考，以你自己号的用量页为准。
- **银河的条款和规格打架。** 代充条款写「Ultra 质保 7 天」，Ultra 5X 与 20X 两档的小字写「代充 不质保封号」，下单前问客服。
- **飞行派没有 Gemini 订阅车位。** 15 元的 Google 账户只是空账号，换不来 AI Plus 或 Pro。
- **大陆在 Gemini 支持表里是 Workspace only。** 个人账号要用，得是支持地区的账号加一条稳的线路，香港、澳门、台湾都在名单里。

## FAQ

### Gemini Live 1 要花钱吗？

免费。12 月 16 日的发布稿写 Gemini Live 1 今天起在 Gemini 应用的手机端上线；12 月 14 日的更新写的是 Android 和 iOS 免费、70 多种语言，除 EEA、英国、瑞士、尼日利亚之外的 Gemini Live 可用地区。账号要 18 岁以上，官方脚注原话是 Some features require setup or subscription——部分功能要设置或订阅，没写是哪几项。

### Gemini Live Duplex 1 在 Gemini 应用里能用吗？

不能。Duplex 1 现在只在 Google AI Studio 和 Live Interactions API（模型名 gemini-live-duplex-1，v1beta）。想在手机上用全双工，目前没有入口，只能自己在 AI Studio 里试。

### Duplex 1 怎么收费？和 Live 1 差多少？

Duplex 1 按会话秒数：纯音频 0.09 美元/分钟，音频加视频（1 FPS）0.105 美元/分钟，另收思考 token（输入 1.50、输出 7.50 美元/百万 token）。Live 1 按 token：音频输入 0.005 美元/分钟、输出 0.018 美元/分钟。按官方单价折算，一进一出各一分钟约 0.023 美元，一小时约 1.38 美元，Duplex 1 的 5.40 美元差不多是它的四倍，还没算视频和思考 token。

### AI Plus 4.99 美元够用吗？

看你冲着什么。手机上的 Gemini Live 免费就能用；AI Plus 贵在 Tasks 的额度从 Limited 到 More、Gemini 用量上限 2 倍、Gemini in Gmail 和 400 GB 存储。要是挂断后的多步任务做得多、经常触顶，再看 19.99 美元的 Pro（4 倍标准额度、Gemini 4 Neon、5 TB 存储）。Duplex 1 是 API 的另一套账，订哪档都不含它的分钟数。

### 国内怎么开？账号和网络怎么解决？

一个在支持地区的个人 Google 账号，加一条能稳定连过去的线路。Gemini 支持地区表里大陆写 Workspace only，香港、澳门、台湾都在名单内。自己开需要境外支付方式，AI Plus 4.99 美元起，Tasks 额度跟着档位走；代充是银河 GeminiPro 代充 49 元/月，条款只保 Gemini Pro 会员、有封号概率，飞行派没有 Gemini 订阅车位；按量走 API，银河 Gemini API 19.5 元换 20 美元额度但只支持 CLI，Duplex 1 这种实时会话还是得官方 API 绑卡。

### 挂断后继续干活，到底要开什么？

三样：Gemini 应用（Android 或 iOS，18 岁以上）、把要用的 Gmail、Calendar、Drive、Docs、Sheets 连上、以及所在地区在推送范围内（EEA、英国、瑞士、尼日利亚除外）。Memory 开着它回来才记得你停在哪，History 开着才能回看逐字稿；发邮件、改共享文档、改日历邀请之前，它会先问你要许可。任务进度在屏幕顶部的 activity manager 里看。

## 收尾：先分清你要的是额度还是分钟数

这一轮最该记住两件事。Gemini 应用里的 Gemini Live 免费换了 Live 1 底座，但「挂断后继续干活」的 Tasks 额度分成五档，官方只给文字不给数字；Duplex 1 这个全双工模型不在应用里，只在 API，按秒计费、静音也算钱，免费层每天 5 次。

我建议的顺序是：先在手机 Gemini 应用里免费跑一次 Tasks，看你的号有没有入口、活动管理器能看到什么；想试全双工，拿 AI Studio 免费层摸五次手感；确认要长期用，再决定你要的是订阅档位（Tasks 额度）还是 API 分钟数（Duplex 1）——这两笔钱不通用。先买后试的人，钱花出去才发现功能在另一条产品线上，退款比开通麻烦。

站内可以接着看：[Gemini 4 Live](https://ai.fanqiangdao.com/hot/gemini-4-live/) 是这套模型的上一代和免费翻译入口；[Gemini 4 Neon](https://ai.fanqiangdao.com/hot/gemini-4-neon/) 把 Pro 与 Ultra 的差价算到了按量单价；[Claude Duet](https://ai.fanqiangdao.com/hot/claude-duet/) 写过把邮箱日历交给 AI 之前的权限与合租风险；[Gemini 订阅教程](https://ai.fanqiangdao.com/solutions/gemini-advanced/) 从零讲开号与付款；[机场推荐聚合页](https://ai.fanqiangdao.com/proxy/) 按线路类型和预算排好了。
