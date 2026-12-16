# 2026 年 Lyria 4 国内怎么用：Flow Music 免费档就能起手，Gemini 应用只给 99.99 美元的 Ultra

> 📍 本文首发于 **[AI与流媒体会员指南](https://ai.fanqiangdao.com/hot/lyria-4/)**，持续更新以原站为准。


12 月 15 日美西时间，Google DeepMind 放出新一代音乐模型 Lyria 4。同一天 Flow Music 也把 Lyria 4 接了进去，Gemini API、AI Studio 的 Music Playground、YouTube Dream Track、Gemini 应用里的早期预览一起跟上。Google 给它的比喻是 Nano Banana for music：不是换一版提示词重掷一次，而是先把歌拆成带时间戳的结构，再按段落、按分轨去改。

先给结论。这次卡人的不是模型，是入口。Gemini 应用的订阅页上，「Music generation model access」那一行，免费、AI Plus、AI Pro 写的都是 Lyria 3.5，只有 AI Ultra 5x 与 20x 两格才是 Lyria 4；Flow Music 这边首页首屏挂的是 Lyria 4，底下写着 Free to start. No credit card required。想尝鲜，先去 Flow Music；想长期干活，最便宜的正规口是 4.99 美元的 Google AI Plus——它顺带含 Flow Music 的 Starter 档，单买月付要 8 美元。为了 Gemini 应用里那个预览去买 99.99 美元的 Ultra，是另一笔账，下面分开算。

## Lyria 4 比上一代多了什么

官方这次主打的是「像合作者一样改歌」，不是「一次性生成」。过去那类产品你只能整首重来，Lyria 4 把生成绑在一份带时间戳的歌单上，所以能只动一段。

| 能力 | 官方给到的程度 |
| --- | --- |
| 先排结构再出声 | 生成前先出歌曲大纲：intro、build-up、verse、chorus、bridge、outro，标 BPM、乐器、风格与歌词 |
| 时长与规格 | 45 秒到 5 分钟，48kHz 立体声 |
| 音频参考 | 上传单个鼓点、吉他 loop、合成器或人声轨当底，往上铺乐器或人声；哼唱、5 到 20 秒风格片段也能当锚点；把哼唱旋律变成乐器；按一段人声录音生成同风格原唱 |
| 段落与分轨编辑 | 按时间窗重写某段歌词或重编某段乐器；分轨可抽取、替换、重新编配；保留人声做 cover |
| 换曲风 | 整首换风格，官方举的例子是 Island Pop 换成 R&B、原声民谣换成电子 club mix |
| 歌词翻译 | 英语、西班牙语、法语、意大利语、葡萄牙语、日语，保留歌手音色、旋律与节奏 |
| 溯源 | 每条生成或编辑的音轨都带 SynthID 隐形水印，Gemini 应用或 SynthID 检测门户可验；API 输出另嵌 C2PA 元数据 |

几个边界要先说清，免得上手才发现入口不支持。人声上传在 API 侧写着 coming soon，Gemini API 目前只收纯器乐参考；网页与 App 里能不能传人声，按产品与地区不同，官方脚注单列了这条。图生音乐不在 Lyria 4 里，要用 Lyria 3.5。官方自己也列了还在改的短板：密集混音里很短的局部微调、细粒度混音调整、复杂拍号切换、部分语言的歌词发音。提示词里点名艺人只会被当成宽泛灵感，API 上点名某些艺人或歌曲还会被直接拦下。

## 五个落点，门槛完全不是一回事

把官方发布稿、Flow Music 价页、Gemini API 定价页和 Gemini 订阅页放在一起对，落点有五个。

| 入口 | 能不能用 | 门槛 |
| --- | --- | --- |
| Google Flow Music（网页、Android、iPhone） | 当天上线 | 18 岁且通过年龄验证、位于支持地区；免费档有每日积分，付费档见下 |
| Gemini 应用 | 早期预览 | 只对 eligible Google AI Ultra 订阅者；订阅页功能表里免费、Plus、Pro 是 Lyria 3.5，Ultra 5x 与 20x 才是 Lyria 4 |
| Gemini API 与 AI Studio | 当天可用 | 付费层，0.10 美元一次请求；定价页对 Lyria 4 的免费层写的是 Not available |
| Gemini for business | 私测 | 走 API 先给企业客户，公开铺开要等几个月 |
| YouTube Dream Track | 当天开铺 | Shorts 先上，Studio 稍后 |

同一批更新里还有一条容易混进来的：Google Flow（做视频那个）同一天给改版 agent 开了早期访问，只给 eligible Ultra、只限桌面网页，能排多镜头视频、最长 60 秒，配乐用的是 Lyria。它和 Lyria 4 的关系是「拿 Lyria 配乐」，不是 Lyria 4 的又一个入口，官方写 2027 年初才扩大范围。

回到 Flow Music 的门槛，官方口径有两句看着像打架。发布稿只说 Try Lyria 4 today in Google Flow Music，没挂订阅条件；首页也写 Free to start. No credit card required。帮助中心另一句写的是，想要更多积分、更多并发生成和最新模型，就升级 Flow Music 订阅或 Google AI 会员。我的读法是：免费档能进 Flow Music 摸到 Lyria 4，每天补的积分决定你能做几首；但每日到底补多少点、免费档模型列表里是否一直给最新款，官方没写数字，登录后的模型选择器才算数。看到「每天免费 N 首」的标题，别急着信。

## Flow Music 价目：价页默认勾的是年付

价页顶上有个 Monthly / Yearly 切换，默认停在 Yearly——你一眼看到的 6、18、48 都是年付折月价，切回 Monthly 才是 8、24、64。

| 档位 | 月付 | 年付折月 | 月积分 | 并发生成 | 对应 Google AI 订阅 |
| --- | --- | --- | --- | --- | --- |
| Free | 0 美元 | — | 每日补积分（未公布点数） | 2 个 | — |
| Starter | 8 美元 | 6 美元 | 3,000（约 600 首） | 8 个 | Google AI Plus，4.99 美元 |
| Plus | 24 美元 | 18 美元 | 10,000（约 2,000 首） | 12 个 | Google AI Pro，19.99 美元 |
| Member | 64 美元 | 48 美元 | 30,000（约 6,000 首） | 16 个 | Google AI Ultra，99.99 美元（另有 199.99 美元档） |

年付省 25%，这是价页自己写的。真正值得停下来算的是三组对比。

第一组，AI Plus 4.99 美元对 Starter 单买 8 美元。AI Plus 更便宜，哪怕对上年付 6 美元也还是它低，还顺带 Gemini 额度、Gemini in Gmail、400 GB 存储这些；帮助页把 Commercial use rights 也列进了 AI Plus 拿到的 Starter 权益里。只想用 Flow Music，先看 AI Plus 这条。

第二组，AI Pro 19.99 美元对 Plus 单买 24 美元。同样是订阅更便宜，还带 Gemini 4 Neon、5 TB 存储与 YouTube Premium Lite。做歌顺手要用 Gemini 分析歌词、写文案，Pro 这档比单买 Flow Music Plus 更合算。

第三组反过来了：Ultra 99.99 美元比 Member 单买 64 美元贵 35.99 美元（年付 48 美元则贵 51.99 美元）。要是只想要 Member 的 30,000 积分和 16 个并发，单买 Member 就行；只有当你要 Gemini 应用里那个 Lyria 4 预览，才必须上 Ultra——这笔钱买的是入口，不是额度。已经买了 Ultra 的人也别再去单买 Member，Ultra 本来就含 Member，双付没有第二份积分。

还有四句藏在帮助页里的话，比价目表更容易踩：Flow Music 的积分和 Google AI 的积分是两套账，别拿 Gemini 的额度去折算歌曲；用 Google AI 会员权益前，首次登录 Flow Music 必须手动勾上 Google One benefits 那个框，不勾权益不会带过来；Flow Music 每次重新登录都要重新授权；Ultra 各档都含 Member 权益，但最高档的额外权益只给最高档。

## 积分账：一首歌多少积分，加购包和 API 谁便宜

官方只给了一个换算：3,000 积分约 600 首，10,000 约 2,000 首，30,000 约 6,000 首。倒推下来一首歌约 5 积分。单次编辑扣多少、不同时长扣多少，官方没单列，别把这个倒推值当成逐项价目表。

每日补的积分（daily top-up credits）四档都有，具体点数官方没公布。并发数倒是给全了：免费 2 个、Starter 8 个、Plus 12 个、Member 16 个。要一次排十几版对比，并发比积分总数更影响手感。

积分不够时，官方写的是 Active paid subscribers 可以加购，3 美元起换 500 积分。按一首 5 积分算，500 积分约 100 首，折下来一首约 0.03 美元，只有 API 0.10 美元的三成。这里有两个限定：官方写的是「starting at」，档位可能不止一种价；AI Plus 会员算不算 active paid subscriber，帮助页没明说——AI Plus 帮助页只写了 AI credits 不对 AI Plus 出售，那说的是 Google AI 积分，不是 Flow Music 积分，两条别混。真要加购，看结算页给不给你入口。

再看 API 这侧的账，反超点很清楚。

| 项目 | 官方口径 |
| --- | --- |
| 单价 | 0.10 美元一次请求，含每次编辑 |
| 免费层 | Not available，只有付费层 |
| 输入 | 文本加一段纯器乐音频：3 秒起，上传上限约 5 分钟，风格窗口约 30 秒 |
| 输出 | 48kHz 立体声 MP3 或 WAV，约 45 秒到 5 分钟 |
| 多轮编辑 | 支持；一次调用做一次分轨编辑，总时长上限约 307 秒 |
| 图片输入 | 不支持，图生音乐走 Lyria 3.5，单价 0.08 美元 |
| 拦截计费 | 被安全过滤拦下、没出音频的请求不收费 |
| 接口版本 | 要固定 v1beta，最新 SDK 默认 v1 会报 404 |
| 已关停 | Lyria RealTime 与 Live Music API 已在 12 月 15 日关停，没有自动转接 |

一首歌从生成到定稿，按三轮算（生成、改一段、再来一次），API 是 0.30 美元；改十轮是 1 美元；一个月五十轮是 5 美元。同一笔 4.99 美元在 API 那边只够约 49.9 次请求——一个月生成加编辑超过五十轮，AI Plus 这条路的账就更好看，还没算它顺带给的 Gemini 权益。我认为这个盈亏线比「哪档积分多」更值得先算。反过来，一个月只做一两首、或者要把生成接进自己的脚本，API 的按次结账更清楚。

国内想走 API，最省事的试手是银河录像局的 Gemini API 额度包：19.5 元换 20 美元额度，按 0.10 美元一次能跑 200 次，折下来一次约 0.0975 元（按 19.5 元除以 200 次折算，实际以平台实时标价为准）。条款写得很直白——这是第三方中转站（APINEBULA）的兑换码，只支持 CLI 调用，不是官方直连的 key；接进正式流程前想清楚这层。

## 第一步：网络与账号，先把地区这关过了

Flow Music 帮助页列了三条硬条件：通过年龄验证且满 18 岁、位于支持地区、用 Google 账号免费注册。三条缺一条，你看到的是页面不可用，不是一条能看懂的报错。

地区这关多提一句。Flow Music 只写 supported regions，没有另发一张逐国清单；同属 Flow 体系的视频版地区表里，香港、澳门、台湾、新加坡、日本、韩国、美国、英国都在列，中国大陆不在。Gemini 的支持地区表里，中国大陆那一行写的是 Workspace only，香港、澳门、台湾在列。节点落点和账号地区要一起对，别一个在名单里一个不在；上传自己的录音比纯对话更吃上行带宽，链路中途断一次，传到一半就白费。Flow Music 每次重新登录都要重新走授权，线路不稳的人会在这一步被反复打断。

按预算给几条路子。

[一枝红杏](https://haiwanlink.com/16?site=12hao) 是年付锁价，Trojan Lite 年付 99 元、每月 100G、限 5 台设备，1000 Mbps，全球多线路可选；设备多、要一步到位看 Trojan Pro，年付 499 元、每月 500G、不限设备数。

对出口质量敏感的人看 [SS-ID](https://haiwanlink.com/19?site=12hao)，IEPL 专线加速，100G 月付 20 元、200G 月付 30 元。它套餐页里只有「新疆优化」两档明写 Netflix、Disney、ChatGPT、TikTok 的解锁保证，100G 32 元、200G 60 元；不在新疆、也不在阻断特别严重的地区，普通档就够，想要这句承诺的先去问清楚。

只想花一杯奶茶钱先验证能不能打开的，[瑶瑶领先](https://haiwanlink.com/18?site=12hao) 月付 9.9 元给 384G、3 台设备，全线路的实时在用人数是公开的；流量大再上 19.8 元 768G、6 台那一档。

再往上一档是 [扬帆云](https://haiwanlink.com/59?site=12hao)，LV2 29.99 元 200GB、3 台设备；要一边开会一边传音频，看 LV4 49.99 元 700GB、6 台设备、全 IEPL 专线。

## 第二步：会员怎么开，四条路各有代价

第一条是官方直开。Flow Music 单独订阅 8、24、64 美元一个月，或者直接开 Google AI Plus 4.99 美元、AI Pro 19.99 美元、Ultra 99.99 美元（另有 199.99 美元档）。需要境外支付方式、账号地区和一条能过风控的出口。这条路权益最完整：歌和上传的录音都在自己的 Google 账号下，首次登录把 Google One benefits 勾上，权益就跟账号走，不用跟第三方确认有没有权限。

第二条是代充。银河录像局这边，和 Gemini 沾边的是三个商品，价格来自官网实时抓取：

[银河录像局官方入口（优惠码 haiwan）](https://haiwanlink.com/60)GeminiPro 代充 49 元/月，周期一栏写的是「镜像月付」。条款写得很细：交付带 Gemini Pro 会员的活动账号、只保障 Pro 会员这一项、不保障其他功能、有封号概率，Pro 售后 2 次限 2 个月内，Ultra 只保 7 天。商品名是 GeminiPro 而不是 AI Pro，对应官网哪档、这号登录 Flow Music 能不能勾上 Google One benefits，条款里没有，下单前得问客服要一句准话，别默认 Flow Music 权益会跟着账号走。商品规格里还挂着两档代充：Ultra 5X 月付 1000 元、Ultra 20X 月付 1899 元（以平台实时标价为准），小字标的是「代充 不质保封号」，条款另一处又写 Ultra 质保 7 天，两处口径打架——要在 Gemini 应用里用 Lyria 4，只有 Ultra 对得上；这两档是不是充到你自己号上、质保按哪句算，下手前都要问清楚。结算时填优惠码 haiwan，折扣随产品不同，以结算页实际显示为准。

同一家还有 19.5 元的 Gemini API 额度包（20 美元额度，第三方中转、仅 CLI 调用），以及 20 元的 Google 独立账号——那件商品的条款自己写着不建议购买或开通谷歌的官方付费服务，想自开 AI Plus 的人别拿这种号去绑支付。

[飞行派官方入口](https://haiwanlink.com/62)飞行派没有 Gemini 订阅车位。它家 Google 相关的只有 15 元的 Google 账户（手动注册、质保 24 小时内首登，登录成功后无售后），不是 AI 档，买它换不来 Lyria 4 的任何权益，也勾不到 Flow Music 的 Starter。我的判断是，Google 这条线在飞行派找不到对得上的货，别为「Google」三个字花冤枉钱。飞行派的 AI 线还是 ChatGPT 代充 59 元、拼车 49.99 元、Claude 订阅 169 元那几样。

第三条是合租或成品号。便宜，但 Flow Music 这条路跟纯聊天不一样：你会把没发布的 demo、哼唱的录音、写了一半的歌词传进账号，共享账号里这些东西同号的人都看得见；每次重新登录还要重新授权，号主改一次权限，你的会员权益和草稿一起断。这种带个人音频的活，我不建议用合租号省那几十块。

第四条是按量 API。适合把生成嵌进自己流程的人：一次一结，不用管订阅周期，拦截的请求还不收费。代价是要自己处理长任务超时（官方建议把客户端超时设到 300 秒）、重试和限流，还要固定 v1beta。只打算在网页里改几版歌的人，走这条反而是给自己找事。

## 避坑清单

- **Gemini 应用里想用 Lyria 4，只有 Ultra 一条路。** 订阅页功能表写得清楚：免费、AI Plus、AI Pro 是 Lyria 3.5，Ultra 5x 与 20x 才是 Lyria 4。为它去买 19.99 美元的 Pro，钱花了模型不会变。
- **价页默认是年付。** 看到 6、18、48 那是年付折月价，切回 Monthly 才是 8、24、64 的月付价；年付确实省 25%，但别把年付价当月价跟 API 比。
- **AI Plus 比单买 Starter 还便宜。** 4.99 美元对 8 美元，还顺带 Gemini 权益；但首次登录 Flow Music 必须手动勾 Google One benefits，不勾就是白开。
- **买了 Ultra 别再单买 Member。** Ultra 本来就含 Member 的 30,000 积分与 16 并发，两份订阅不会叠出两份月积分；只为额度，Member 单买 64 美元比 Ultra 99.99 美元便宜。
- **Flow Music 积分不是 Google AI 积分。** 两套账分开，Gemini 额度再多也不能拿来出歌；免费档每日补多少点官方没公布，别按第三方数字排预算。
- **API 每次编辑都算一次请求。** 三连改 0.30 美元，十轮 1 美元；改得多，订阅的积分池会先赢，盈亏线大约在每月五十轮。
- **API 不收人声参考，也不收图片。** 上传的音频必须是纯器乐（3 秒起、上限约 5 分钟、风格窗口约 30 秒）；图生音乐要换 Lyria 3.5。
- **老的实时接口已经停了。** Lyria RealTime 与 Live Music API 12 月 15 日关停，没有自动转接，照旧教程接会直接失败。
- **免费档并发只有 2 个。** 一次出一排版本要等，付费档是 8、12、16 个；赶工的人先看并发再看积分。
- **代充条款不写 Flow Music。** 银河 GeminiPro 代充只保 Gemini Pro 会员这一项，带不带 Flow Music 权益以客服回答和实际登录为准；条款没承诺的，别拿它当卖点。
- **输出都带水印。** 生成与编辑的音轨都有 SynthID，API 输出另有 C2PA；提示词点名艺人只算宽泛灵感，点名具体歌曲或现有歌词可能被拦。

## FAQ

### Lyria 4 免费能用吗？

Flow Music 免费档可以注册，官方首页写 Free to start. No credit card required，价页的模型一行四档都打了勾；发布稿只说 Try Lyria 4 today in Google Flow Music，没挂订阅条件。但每日补多少积分、免费档模型选择器里是否一直有 Lyria 4，官方没写死，登录后看实际界面。Gemini API 那边不是免费：定价页对 Lyria 4 的免费层写 Not available。

### Google AI Plus 4.99 美元能用 Lyria 4 吗？

看入口。在 Flow Music 里，AI Plus 拿到的是 Starter 档：3,000 月积分、约 600 首、8 个并发，帮助中心写明了这项权益。在 Gemini 应用里不行：订阅页功能表里 AI Plus 对应的音乐模型是 Lyria 3.5，Lyria 4 只给 Ultra 5x 与 20x。只想在网页里做歌，AI Plus 是性价比最高的一条；要在 Gemini 应用里用，只能上 Ultra。

### Flow Music 一个月能做多少首？积分怎么算？

官方给的换算：Starter 3,000 积分约 600 首，Plus 10,000 约 2,000 首，Member 30,000 约 6,000 首。倒推一首约 5 积分；单次编辑扣多少官方没单列。免费档是每日补积分，点数未公布。并发数是免费 2、Starter 8、Plus 12、Member 16。积分不够时，官方写 Active paid subscribers 可以 3 美元起加购 500 积分，折合约 100 首。

### API 做一首歌多少钱？改一次也算钱吗？

算。Lyria 4 在 Gemini API 是 0.10 美元一次请求，每次编辑轮次单独计费：生成加两次修改是三次，0.30 美元；改十轮是 1 美元。免费层不提供。被安全过滤拦下、没返回音频的请求不收费。按国内中转额度包 19.5 元换 20 美元算，一次约 0.0975 元（折算值，以平台实时标价为准），能跑 200 次；那是第三方中转、仅 CLI 调用，不是官方直连。

### 国内怎么开比较稳？

两条主路。自己开：绑本人 Google 账号，开 AI Plus 4.99 美元或 Flow Music 单订阅，需要能过风控的支付方式和一条落在支持地区的线路。代充：银河 GeminiPro 代充 49 元/月，条款只保 Gemini Pro 会员、有封号概率、Pro 售后 2 次限 2 个月，能不能带 Flow Music 权益先问客服。要传自己的录音，我更倾向自己开号，权益和文件都在自己账号里。

### 为什么我在 Gemini 应用里找不到 Lyria 4？

因为那一档没开。Gemini 应用的音乐模型按订阅分：免费、AI Plus、AI Pro 是 Lyria 3.5，Ultra 5x 和 20x 才是 Lyria 4，而且目前是早期预览，官方写后续才放开编辑能力和更广的档位。想马上用，去 Flow Music 或 AI Studio；想用 Gemini 应用里的版本，就得是 Ultra，且账号在支持地区、完成年龄验证。

## 收尾：先选入口，再谈买哪档

这一轮最容易买错的地方，是把「Flow Music 能用」和「Gemini 应用能用」当成同一件事。事实是：Flow Music 免费档就能起手，AI Plus 4.99 美元顺带给 3,000 积分；Gemini 应用里的 Lyria 4 只给 99.99 美元的 Ultra；API 是另一套账，0.10 美元一次、每次编辑都算。

我建议的顺序是：先用免费档在 Flow Music 里做两首完整的歌，确认它改段落、换分轨的手感对你的活真有用；再决定你要的是积分（看 AI Plus 或 AI Pro）还是 Gemini 应用那个入口（只能 Ultra）；最后才去解决支付和线路。我会先按「一个月改几轮」估一遍 API 的成本，再决定这笔订阅值不值，而不是反过来。先买后试，钱花出去了，功能在不在这档还得自己猜，退款比开通麻烦。

站内可以接着看：[Nano Banana 3](https://ai.fanqiangdao.com/hot/nano-banana-3/) 讲的是同一套「入口和档位决定你能不能用」的逻辑；[Gemini 4 Live](https://ai.fanqiangdao.com/hot/gemini-4-live/) 是免费侧先给、订阅侧分档的另一例；[Gemini 4 Neon](https://ai.fanqiangdao.com/hot/gemini-4-neon/) 把 Pro 与 Ultra 的差价算到了按量单价；[Gemini 订阅教程](https://ai.fanqiangdao.com/solutions/gemini-advanced/) 从零讲开号与付款；[机场推荐聚合页](https://ai.fanqiangdao.com/proxy/) 按线路类型和预算排好了。

歌做得出来，前提是你进得去那个录音棚，点得到那个生成键。
