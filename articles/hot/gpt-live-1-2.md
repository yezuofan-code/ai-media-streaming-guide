# 2026 年 ChatGPT 语音能看摄像头了：GPT-Live-1.2 上线，免费号只能纯听

> 📍 本文首发于 **[AI与流媒体会员指南](https://ai.fanqiangdao.com/hot/gpt-live-1-2/)**，持续更新以原站为准。


2026 年 12 月 18 日（美西），OpenAI 发布 GPT-Live-1.2。官方标题写的是 with full-duplex video，副标题是「A new voice model that can listen, speak, and see—all at the same time」。上一代 GPT-Live-1 把语音做成了全双工音频，这一代把摄像头画面塞进同一条时间线：一边听你说，一边说话，一边看你手机镜头对着的东西。

先把结论摆出来。

- 免费和 Go：默认语音模型换成 GPT-Live-1.2 Quip。帮助页的原话是 audio-only conversations——能听能说，不能开摄像头、不能共享屏幕。
- Plus 和 Pro：默认语音模型是 GPT-Live-1.2，iOS 与 Android 客户端上可以边语音边共享摄像头或手机屏幕，Chat 与 Work 两个界面都能用。
- Business 与 Enterprise：发布稿写的是「all Plus, Pro, Business, and Enterprise users」都有实时视频与屏幕共享；帮助中心那条更新只写了 On Plus and Pro。两处口径对不上，企业号下单前先实测一遍。
- 开发者：API 已经能用 gpt-live-1.2，活跃会话 0.05 美元/分钟（纯音频）、0.07 美元/分钟（带视频）、待机 0.02 美元/分钟，按秒计费。
- 国内：要一个能用语音的 ChatGPT 账号（摄像头这一档要 Plus 起），加一条稳的线路。视频是持续上传，比只打字吃线路得多。

## 全双工视频，多出来的是「看」

轮次制的语音助手是排队做事：你说完、它停顿、它回答、你再说。GPT-Live-1 先把「边听边说」做成了全双工——你话说到一半停一下，它不会急着抢，你插一句「对」，它也不断。这一代把第三路流加了进来：摄像头画面。

官方描述是模型在语音对话里持续处理你说的话，和摄像头或共享屏幕传来的画面，同时判断什么时候该开口、什么时候把复杂的推理交给前沿模型。三路同时进行，它能在你瑜伽姿势开始走形的那一刻提醒，也能在你对着菜单翻页时读出上面的字。

入口只有两个，官方写得很明确：开始一次语音对话，点右上角的视频图标，进入实时视频；共享屏幕是语音对话里打开「+」菜单，选 Share screen。镜头只在你自己打开实时视频时才工作，这句官方专门强调了——You're always in control of what ChatGPT sees。

官方举的用例有四类：认东西（植物、地标、看不懂的停车牌）、一步步排障（洗碗机坏了、换轮胎、学做菜）、学新东西（动作纠正这类主动提醒）、翻译写出来的文字（菜单、路牌、博物馆说明牌）。还有一个是共享屏幕，让 ChatGPT 看着你的手机屏幕，教你看新 App 或改设置。

官方也把限制写在了同一页：实时视频可能漏掉快速动作、读错小字，或者把你没做的某一步说成已经做了。这类「嘴瓢」在语音场景里比文本更常见，别拿它当验收工具。

## 一档之差：能不能「看见」的界线画在 Plus

发布说明与发布稿两处的档位表拆开看，是这样的：

| 档位 | 默认语音模型 | 摄像头与屏幕共享 |
| --- | --- | --- |
| Free / Go | GPT-Live-1.2 Quip | 不支持，帮助页写的是 audio-only conversations |
| Plus | GPT-Live-1.2 | 支持，仅 iOS 与 Android 客户端，Chat 与 Work 都行 |
| Pro（100 / 200 / 500） | GPT-Live-1.2 | 支持，同上 |
| Business | 发布稿列在可用名单里，帮助页的 Sharing 那段只写了 Plus 和 Pro | 两处口径打架 |
| Enterprise | 同上 | 同上 |

帮助中心 12 月 18 日那条更新的原话值得抄下来：On Free and Go, you can use it for audio-only conversations in ChatGPT on the web, on desktop, and in the iOS and Android apps. On Plus and all Pro plans, Live 1.2 also powers audio in Work. On Plus and Pro, you can share your camera or screen while you talk in Chat or Work. Sharing is available only in the ChatGPT apps for iOS and Android.

有三件事值得单独划线。

第一，共享屏幕和摄像头只在手机客户端上。网页版和桌面版没有这个入口，官方用词是 only in the ChatGPT apps for iOS and Android。电脑上想让它看着屏幕替你操作，走的是另一个产品 Skydive（语音操控电脑，门槛在 Pro），和手机端这个实时视频不是同一条入口。

第二，这段更新里「On Plus and Pro」和发布稿的「all Plus, Pro, Business, and Enterprise users」对不上。做企业采购的按发布稿走可能踩空。我的建议是先在业务号的手机端看有没有视频图标，再谈单子。

第三，「开视频不会加快额度消耗」这句话有范围。帮助页原句是 Turning on video won't use up your allowance any faster for Plus, Pro, and Business users，只列了三档。反过来也要看清：不加速不等于不消耗——语音会话照样从 ChatGPT 与 Codex 的共享额度里扣，Instant 才是不计入共享池的那一档。12 月起 Plus、Pro、Business 的 ChatGPT 与 Codex 额度合并按 token 计算，这条规则没变，摄像头也没绕开它。

## 声音：15 个新音色，普通话第一次进语音列表

这次一起上的是 15 个新声音：英语四个地区口音（英国、印度、澳大利亚、爱尔兰）、埃及阿拉伯语、普通话、西班牙（西班牙）和土耳其语。官方给的合计数是 ChatGPT 一共 41 个声音、覆盖 11 种语言；API 侧上新 10 个（土耳其、普通话、西班牙、韩语、埃及阿拉伯语、印度英语），可选声音总数到 40 个。帮助页写的是 New voices across eligible plans, including Free and Go——声音这一项免费号也有份。

开发者文档里能查到普通话的两个音色：女声 Bailin、男声 Tanyang。整张声音表按语言列，API 名字、性别、来源逐行写着，做多语种 Agent 的不用再猜。

声音和视频是两条线：这 15 个新音色是 all eligible plans，视频这个功能卡在 Plus 以上。

## 和 Gemini Live Duplex 1 比：各报各的分，价钱能横着算

OpenAI 在评测里把 Gemini Live Duplex 1 拉了进来，注明测法是经 Gemini Live API、默认系统指令、medium thinking 档。视频 5 个基准里 GPT-Live-1.2 有 4 个高于或持平所有对手，语音 5 个基准里 4 项第一。逐行看三个没拿第一的位置：

| 视频基准 | GPT-Live-1.2 | Gemini Live Duplex 1（medium 档） | Gemini 4 Live（high 档） |
| --- | --- | --- | --- |
| ProactiveVideoQA（PAUC＠0.5） | 52.3 | 37.7 | 49.8 |
| Charades（mean temporal IoU） | 37.7 | 17.8 | 未报 |
| RepCount-A（±1 内命中率） | 44.7 | 12.5 | 未报 |
| OmniInteract（global IA-QTF1） | 61.5 | 57.8 | 62.0 |
| AV-SpeakerBench（多选准确率） | 80.0 | 54.4 | 未报 |

OmniInteract 那一行 Gemini 4 Live 拿了 62.0，比 GPT-Live-1.2 高 0.5 分，是视频五项里唯一没赢也没平的。ProactiveVideoQA 那一行 OpenAI 和 Inkling Interaction 并列 52.3；官方脚注还补了一句：Gemini 4 Live 只报了 WEB+EGO 子集，同一个子集上 GPT-Live-1.2 是 50.6%。

语音五项里，丢的那行是 Full-Duplex-Bench 1.5 的打断与应声——Grok Voice 3.0 拿 96.2，GPT-Live-1.2 是 95.5，差 0.7 分。真正拉开差距的是旁聊与背景声那一行：GPT-Live-1.2 是 94.0，Gemini Live Duplex 1 是 81.0，Gemini Live 1 是 38.0，GPT-Live-1.2 Quip 只有 18.5。这一项测的是旁边有人说话、电视开着的时候，它还分不分得清谁在叫它。

| 语音基准 | GPT-Live-1.2 | Gemini Live 1（high 档） | Gemini Live Duplex 1（medium 档） |
| --- | --- | --- | --- |
| τ-Voice 2.0（多语） | 88.3 | 88.0 | 82.0 |
| τ-Voice 2.0（英语） | 91.3 | 86.9 | 84.7 |
| τ-Entity（多语，三项全中才过） | 60.8 | 50.2 | 未报 |
| Full-Duplex-Bench 1.5（打断与应声） | 95.5 | 95.2 | 92.7 |
| Full-Duplex-Bench 1.5（旁聊与背景声） | 94.0 | 38.0 | 81.0 |

两张表都是 OpenAI 自己跑的；Gemini 那边的 AA 语音榜第一、Full-Duplex-Bench 平均 88.4%，是 Google 在 12 月 16 日发布稿里自己报的。测法、提示词、思考档位都不同，我的判断是这些分数只在同名基准里看趋势，不适合横着比大小。

能横着算的是价格：

| 项目 | GPT-Live-1.2 | Gemini Live Duplex 1 |
| --- | --- | --- |
| 活跃，纯音频 | 0.05 美元/分钟 | 0.09 美元/分钟 |
| 活跃，带视频 | 0.07 美元/分钟（音频 0.05 加视频 0.02） | 0.105 美元/分钟（1 FPS） |
| 待机 | 0.02 美元/分钟 | 0.02 美元/分钟（coming soon） |
| 计费粒度 | 按秒 | 按秒，WebRTC 会话 15 秒最低 |
| 免费层 | 定价页没有单列 | 1 个并发、每天 5 次请求 |

按官方单价折算：GPT-Live-1.2 纯音频 1 小时 3 美元，开着视频 1 小时 4.2 美元；Gemini Live Duplex 1 纯音频 1 小时 5.4 美元。同样 20 美元，GPT-Live-1.2 能买 400 分钟纯音频或约 285 分钟带视频，Duplex 1 是 222 分钟纯音频。带视频贵出来的 0.02 美元只在共享画面时计，这一点两家一致。

## 第一步：网络与账号，语音视频比打字更吃线路

ChatGPT 对出口 IP 的判定一向细：不只看地区，还看这个网段的历史使用密度。机房段被大量注册过的地址，标着美国也可能在登录环节被要求验证。OpenAI 的支持地区名单里没有中国大陆和香港（台湾在），拿港区出口登录，等于把自己放回不支持地区。

实时视频把这条要求又抬高了一档：音频是连续流，视频按帧持续上传，中间还要能打断、能插话，抖一下体感就很明显。选线的关键词还是三个——原生、固定、干净。落地优先美国、日本、新加坡。

这四家的分工，我一般按使用场景分三档来看：

年付锁价、设备多，看 [一枝红杏](https://haiwanlink.com/16?site=12hao)：Trojan Lite 年付 99 元、每月 100G、5 台设备，1000 Mbps，全球多线路可选；要每月 500G 且不限设备，Trojan Pro 年付 499 元。

对出口质量和稳定性敏感，看 [SS-ID](https://haiwanlink.com/19?site=12hao)：IEPL 专线，100G 月付 20 元、200G 月付 30 元，往上 300G 45 元、500G 72 元、600G 85 元。套餐页里只有「新疆优化」两档明写了 Netflix、Disney、ChatGPT、TikTok 的解锁保证（100G 月付 32 元、200G 月付 60 元），不在新疆、也不在阻断特别严重的地区，普通档就够，想要那句承诺的先问清楚。

只想先花一杯奶茶钱验证能不能连上，看 [瑶瑶领先](https://haiwanlink.com/18?site=12hao)：大流量套餐月付 9.9 元给 384 GB、3 台设备，超大流量套餐 19.8 元给 768 GB、6 台设备，全线路的实时在用人数公开可查。

要一边开会一边传屏幕、还要给多台设备分流量，看 [扬帆云](https://haiwanlink.com/59?site=12hao)：LV2 月付 29.99 元 200 GB、3 台设备；LV3 39.99 元 400 GB、4 台；LV4 49.99 元 700 GB、6 台设备、全 IEPL 专线；旗舰版 88.99 元 1.2 TB、8 台设备。

## 第二步：会员怎么开，四条路的代价不一样

第一条是官方直开。Plus 20 美元/月，Pro 分 100、200、500 美元三档月付，以官网结算页为准。这条路的优点是账号是你自己的，摄像头、屏幕、聊天记录、共享额度都按你的号走。只想要「语音能看东西」，Plus 这一档就够；Pro 那三档是给共享额度上限和 Skydive 准备的，官方把 Skydive 卡在 Pro 以上。我的建议是：冲着实时视频来的，别为它上 Pro。

第二条是代充，看银河录像局与飞行派这两家。

[银河录像局官方入口（优惠码 haiwan）](https://haiwanlink.com/60)银河录像局与 ChatGPT 有关的商品分得很开。29 元的 GPT Plus 是共享账号，商品说明原话是「共享账号不保障任何回答次数，不支持使用 codex」——它不是代充，买不到你自己号上的语音视频。要开自己号的实时视频，看的是 Plus 代充：189 元/月，3 个月 537 元，年付 2028 元；商品条款写明季付、年付规格都是按月续费、非一次性订阅（以上以平台实时标价为准）。Pro 三档的代充报价是 899 元、1599 元、3999 元一个月（以平台实时标价为准），条款写明「PRO 的代充因为成本高，官方风控不可控，充值后无售后」。Plus 代充的条款是有限质保：封号无售后、微软邮箱无售后、全行业大规模掉会员无售后，正常掉订阅可售后一次。

[飞行派官方入口](https://haiwanlink.com/62)飞行派与 ChatGPT 有关的是两样。ChatGPT 代充 59 元：使用自己账号，Plus 自动发货、Pro 手动发货，标签写「正规续费 有质保」，售后只保会员权益，不提供网络环境与登录指导。ChatGPT 拼车 49.99 元：4 人共享同一个号、聊天记录互见，商品说明里加粗写着「不包 Codex」——不提供 Codex 的可用性保障与售后，而这一代 GPT-Live-1.2 恰好也接管了 Codex 里的语音。

第三条是合租或成品号。这一次要格外小心：实时视频让你把摄像头对准家里、对准手机屏幕，屏幕上的通知、聊天窗、余额都会入镜；同一账号的另一头，也能看到这个号里的会话记录。打字聊天用共享号顶多丢点面子，让 AI 看屏幕、看屋子，代价就不是那几十块钱的差价了。我认为这类功能该用自己号，语音和视频都别走拼车。

第四条是按量 API。gpt-live-1.2 官方 0.05 美元/分钟纯音频、0.07 美元/分钟带视频、待机 0.02 美元/分钟，按秒计费；接法是 v1/live/sessions，WebRTC 或 WebSocket，音视频走同一条连接。回复节奏有个新参数 speech_eagerness，取 low、medium、high 三档，默认 medium，只能在建会话时设，中途不能改。国内想省汇率差常被问到的银河 Codex API 19.5 元/20 美元额度：条款写明是 APINEBULA 中转站的兑换码、在 CLI 和 Codex 端可用，属于账号池转出来的文本接口。实时语音会话要的是 WebRTC 长连接，属性对不上，想自己接 GPT-Live-1.2 的语音 Agent，这条别指望。

## 避坑清单

- **免费号开不了摄像头。** Free 与 Go 的默认语音模型是 GPT-Live-1.2 Quip，帮助页原话是 audio-only conversations。15 个新声音你能用，视频图标没有。
- **摄像头和共享屏幕只在 iOS 与 Android 客户端。** 帮助页写 Sharing is available only in the ChatGPT apps for iOS and Android，网页版与桌面版没这个入口。
- **Business 与 Enterprise 的口径打架。** 发布稿写 all Plus, Pro, Business, and Enterprise users，帮助页那段只写 On Plus and Pro。企业号先在手机端看有没有视频图标。
- **「开视频不加速耗额度」只列了 Plus、Pro、Business 三档。** 而且不加速不等于不消耗，语音通话照样从 ChatGPT 与 Codex 的共享额度里扣，Instant 那档才不计入。
- **视频在 Pro 上也不是无限。** Pro 100、200、500 是按周计的共享额度，语音、Codex、Skydive 都从这一个池子里舀。
- **官方自己列了视频的短板。** 漏掉快速动作、读错小字、把你没做的步骤说成做了。别把它当验收或安全类判断的凭据。
- **两种共享号的坑不同。** 银河 29 元 GPT Plus 明写共享账号、不支持 codex、不保障回答次数；飞行派 49.99 元拼车明写 4 人共享、聊天记录互见、不包 Codex。
- **代充有售后边界。** 银河 Plus 代充是封号无售后、微软邮箱无售后、全行业大规模掉会员无售后；Pro 代充写的是充值后无售后。季付、年付规格按月续费，不是一次性订阅。
- **Advanced Voice 本月退役。** 官方写明实时视频与屏幕共享「不再由 Advanced Voice 驱动」，旧入口已经换掉，别照着旧教程找。
- **API 计费按秒，但待机也收钱。** 活跃会话纯音频 0.05 美元/分钟，待机 0.02 美元/分钟；带视频那 0.02 美元只在共享画面时计。连上就扣，别挂着不关。

## FAQ

### GPT-Live-1.2 免费号能用吗？

能，但只到纯语音。帮助中心写的是 Free 和 Go 用 GPT-Live-1.2 Quip 做 audio-only conversations，网页、桌面、iOS、Android 都可以；实时视频与屏幕共享要 Plus 起。

### ChatGPT 语音看摄像头要什么档位？多少钱？

Plus 或 Pro，客户端要 iOS 或 Android。Plus 官方 20 美元/月，以官网结算页为准；Pro 分 100、200、500 美元三档。发布稿把 Business 与 Enterprise 也列进了可用名单，帮助页只写 Plus 和 Pro，企业号自己实测一遍。

### 开了视频会不会多扣额度？

帮助页原话是 Turning on video won't use up your allowance any faster for Plus, Pro, and Business users——不加速。但语音会话本身照常计入 ChatGPT 与 Codex 的共享额度：12 月起 Plus、Pro、Business 是一份额度两边用、按 token 计，Instant 不计入。

### GPT-Live-1.2 和 Gemini Live Duplex 1 选哪个？

看你要什么。做多语种语音 Agent、算分钟钱：GPT-Live-1.2 纯音频 0.05 美元/分钟、带视频 0.07，比 Duplex 1 的 0.09 与 0.105 便宜；想免费层试手感：Gemini 侧有免费层（1 个并发、每天 5 次请求）。消费侧更简单——ChatGPT 的实时视频在手机 App 里有现成入口，Gemini 的 Duplex 1 只在 API，应用里没有。

### 国内怎么开？

一个在支持地区的 ChatGPT 账号加一条稳定线路。OpenAI 的支持地区名单里没有中国大陆和香港（台湾在），落地优先美国、日本、新加坡。账号这条，官方直开要境外支付方式；代充看银河 Plus 代充 189 元/月（以平台实时标价为准）或飞行派 ChatGPT 代充 59 元，都是充到自己号上。

### API 怎么接？多少钱？

模型名 gpt-live-1.2，会话入口 v1/live/sessions，WebRTC 或 WebSocket 都行，音视频走同一条连接；输入支持音频、文本、视频，输出是音频与文本。价格按会话时长算：活跃纯音频 0.05 美元/分钟，带视频 0.07 美元/分钟（其中音频 0.05、视频 0.02），待机 0.02 美元/分钟，按秒计费。

## 收尾：免费号能听见，Plus 才看得见

这一轮的界线很清楚：语音模型全档换了代，免费与 Go 拿到的是纯语音的 Quip，能听能说；把摄像头打开、把屏幕分享出去这一步，划在 Plus 以上，而且只有 iOS 与 Android 客户端有入口。开发者那边按秒计价，纯音频 0.05 美元/分钟，带视频贵 0.02 美元。

我的建议是先花 20 美元买一个月 Plus 自己试：拿手机对着说明书、对着路牌、对着要装的家具跑几次，看它认不认得准、会不会把你没做的步骤说成做了。确认用得上，再考虑长周期的代充或年付；只准备接 API 的，先按官方单价算清楚一分钟多少钱，再决定要不要包月。别反过来——先买了 Pro 才发现视频在 Plus 上就够，那三档的钱本来是给共享额度和 Skydive 的。

站内可以接着看：[Gemini Live Duplex 1](https://ai.fanqiangdao.com/hot/gemini-live-1-duplex-1/) 是它正面对标的那篇，Gemini 侧的全双工只在 API；[ChatGPT 共享额度](https://ai.fanqiangdao.com/hot/chatgpt-shared-quota/) 讲 12 月起 ChatGPT 与 Codex 合并计费的规则；[ChatGPT Skydive](https://ai.fanqiangdao.com/hot/chatgpt-skydive/) 是另一个 Pro 才能用的语音功能，用来说电脑；[GPT-6.3 Astra](https://ai.fanqiangdao.com/hot/gpt-6-3-astra/) 是当前旗舰与共享额度的关系；[ChatGPT Plus 订阅教程](https://ai.fanqiangdao.com/solutions/chatgpt-plus/) 从零讲开号与付款；[机场推荐聚合页](https://ai.fanqiangdao.com/proxy/) 按线路类型和预算排好了。
