# 2026 年 Gemini 4 Neon 进了搜索框：只有 AI Pro 与 Ultra 能选，AI Plus 点不到

> 📍 本文首发于 **[AI与流媒体会员指南](https://ai.fanqiangdao.com/hot/gemini-4-neon/)**，持续更新以原站为准。


12 月 4 日北京傍晚，Gemini 4 Neon 出现在 Google 搜索 AI Mode 的模型下拉里。消息是 Google 搜索副总裁 Robby Stein 在 X 上自己发的，9to5Google 当天 11:00 UTC 跟进报道。

他那两句原话值得记住：Neon 用来应付「fast help on your tougher, multi-step questions」，回答是「direct & clear with fresh info and links to the web」。换成日常说法就是，问题越绕、越需要连跑几步，它比默认模型省事。

但同一条报道里还有一句更关键：AI Mode 默认仍然走 Gemini 4 Hydrogen，而 Neon 与 Carbon「从今天起对所有 Google AI Pro 与 AI Ultra 用户开放」。

AI Plus 不在这个名单里。免费号更不在。

所以这篇只解决三件事：Neon 到底是什么水平，为什么它只挂在那两档上，国内用户想真用上，钱该花在哪一步。

## Neon 是什么：11 月 18 日的中档旗舰

Google 11 月 18 日发布 Neon，11 月 23 日改过一版稿。官方定位写得很直白——前线级智能、端到端快速完成，主战场列了三个：复杂软件工程、知识工作、科研流程。

数字先摆出来，后面逐条解释。

| 指标 | Gemini 4 Neon |
| --- | --- |
| 综合智能（AA Intelligence Index） | 61 分，总榜第 3（xhigh 思考档） |
| Vals Index | 第 2，70.9% |
| Agent Arena Index | 第 2，1336 分（4,200+ 场真实 agent 会话） |
| 代码类（AA Coding Agent Index） | 第 1，58.6 |
| Terminal-Bench 4.1 | 65.2% |
| API 价格 | 输入 3 美元 / 百万 token，缓存命中 0.15 美元，输出 15 美元 |
| 上下文窗口 | 100 万 token（输入与输出共用） |
| 思考档位 | 四档可调，xhigh 最深 |

61 分排第 3，前两名是更大、更慢的模型。Google 自己在稿里就承认这一点，说它落在「larger, slower models」后面。这句是取舍：Neon 换的是速度和单价，不是绝对天花板。

缓存那一栏最容易看错。官方原文是「0.15 美元每百万缓存输入 token，95% 折扣」，意思是缓存命中的部分只按 5% 计价。中文写成「打 95 折」就反了——95 折等于只便宜 5%。

成本那条更有用。官方给的对照是三组：默认 high 档下，单任务成本比 Carbon 低 32%；在 Vals 和 Agent Arena 两条线上都站在帕累托前沿，单任务成本比头部竞品低 50% 到 80%；切到 xhigh 加深推理后，仍比同类模型的最高档便宜 36% 以上。

另外几个数字，我给判断，不给解释：代码 agent 榜第 1 的 58.6，配上 Antigravity 里 SWE-sweep 从 12.8% 拉到 39.0%，说明它强在「多文件改代码」这类长任务；WebExploitBench v1.2 拿 51.26%、SEC-bench Pro 拿 90.5%，安全那一段是给企业看的，个人用户暂时用不上。

上线两周的风向比参数表变得更快。9to5Google 12 月 3 日的 Inbox 栏目引了两处：OpenRouter 上 Neon 的周用量涨了 302%，份额从 GPT-6 系列那边分走一部分；Replit 总裁 Michele Catasta 在 X 上写「As of this morning, I defaulted everyone at Replit to Neon」，理由是两周内拿到了全公司一致的信任。同一篇还提到，OpenRouter 称此前一天用户花在 Google 模型上的钱第一次超过 Anthropic，是 2026 年头一回。

这些都是使用侧信号，不是评测结论。它们只说明一件事：Neon 的卖点不在榜首，在「够用又便宜」。

## 谁能选到 Neon：六个落点一张表

把落点按人群排一遍，比看发布稿快。

| 入口 | 能不能选 Neon | 前提 |
| --- | --- | --- |
| Gemini 应用（网页与手机） | 能 | AI Pro 或 AI Ultra |
| Google 搜索 AI Mode | 能，12 月 4 日起 | AI Pro 或 AI Ultra，搜索框「+」里选 |
| Antigravity | 能 | 付费的 AI Pro 或 Ultra |
| AI Studio 与 Gemini API | 能 | 按 token 付费；免费层没有 Neon |
| Gemini 应用里的 AI Plus | 不能 | 官网给这档写的模型是 Gemini 4 Hydrogen |
| 免费 Google 账号 | 不能 | 只有默认路由，没有手动选择权 |

Plus 那一行值得停一下。Google 自己的订阅页把三档的模型卖点写成三句话：AI Plus 是「Gemini 4 Hydrogen for everyday help」，AI Pro 是「Gemini 4 Neon for deeper analysis」，AI Ultra 是「Gemini 4 Carbon for coding & complex work」。

三档三个模型，这是官方写的分工，不是媒体推测。免费号那一档页面只写「Access to Gemini」，连模型名都不提。

搜索这一侧更容易误会。9to5Google 写的操作路径是：在搜索框旁的「+」里选模型，选完搜索自动转入 AI Mode，桌面和手机都能选。也就是说 Neon 不是 AI Mode 的新默认，是一个可选项。你不动那个「+」，用的还是 Hydrogen。

官方发布稿列开放范围时用的原话是「for Pro and Ultra subscribers in the Gemini app」和「for paid Google AI Pro and Ultra subscribers in Google Antigravity」。三处名单（发布稿、订阅页、搜索侧公告）都只写到 Pro 与 Ultra，没有一处提到 AI Plus。按「不在名单」理解，别理解成「AI Plus 明确被封」。

## 三档价格差在哪

官网订阅页现在的挂牌价是这样，以截稿时页面为准，实际支付看结账页显示。

| 档位 | 月价 | 模型卖点 | 额度倍率 | 存储 |
| --- | --- | --- | --- | --- |
| 免费 | 0 美元 | 不列模型名 | 基准 | 15 GB |
| Google AI Plus | 4.99 美元 | Gemini 4 Hydrogen | 非 AI 档的 2 倍 | 400 GB 起 |
| Google AI Pro | 19.99 美元 | Gemini 4 Neon | 非 AI 档的 4 倍 | 5 TB |
| Google AI Ultra 5x | 99.99 美元 | Carbon，Neon 额度更高 | 是 Pro 的 5 倍 | 20 TB |
| Google AI Ultra 20x | 199.99 美元 | Carbon，Neon 额度更高 | 是 Pro 的 20 倍 | 30 TB |

有两点和多数中文报道对不上。

一是 Ultra 已经分成两档。99.99 美元那档标的是「5x」，另外还有一档 199.99 美元的「20x」，额度是 Pro 的 20 倍，存储 30 TB。看到「Ultra 就是 99.99」的旧说法要留意，官网现在挂的是两行。

二是从 Plus 到 Pro 只差 15 美元。4.99 进到 19.99，多出来的正好是 Neon 这一档模型，加上 Gemini in Docs/Sheets/Drive、Antigravity 的额度提升、5 TB 存储，还有 YouTube Premium Lite 个人版。

按年付有没有折扣，页面这次没展开，我一般按「结账页看到多少就是多少」来算，不替它编一个年付价。

## 为 Neon 升到 Pro，值不值

先算一笔按量的账，把订阅价放回它该待的位置。

Neon 的 API 价是输入 3 美元、输出 15 美元每百万 token。一份 20 万 token 的长报告丢进去、再让它吐 1 万 token 的结论，单次 0.75 美元。一天跑两次，一个月 45 美元；一天五次，一个月 112.5 美元。缓存命中八成的话，单次会降到 0.29 美元左右。

结论很清楚：一天要跑五六次长任务的人，19.99 美元的 Pro 比按量便宜得多，甚至比 Ultra 的 99.99 还省。一天只问三个问题、写两段话的人，按量一个月几美元，订阅纯属浪费。

中间地带才是多数人。这时候看两件事。

一件是你的任务有没有「长」。Neon 的强项写在官方的用例里：跨文件的代码重构、把一堆 PDF 和表格汇总成结构化交付物、多步工具调用跑到底不断线。这些场景 Hydrogen 也能做，但会中途掉链子、或者需要你反复催。你如果每天只做问答和写作，免费的 Hydrogen 加免费号已经够。

另一件是你用不用得上 Pro 的附带项。5 TB 存储、Docs 与 Sheets 里的 Gemini、YouTube Premium Lite，这三样对重度办公的人值钱，对只用 Gemini 对话的人不值。

我的判断是：先把免费那条用满两周，再决定要不要跨过 15 美元这条线。Neon 是「更省事的工具」，不是「换了个更聪明的脑子」——它的 61 分排第 3，不是第 1。

## 第一步：网络这环，决定了你点不点得到那个「+」

搜索里的 AI Mode 有个特点：它不给你报错，只给你「没有」。地区没铺到、账号不对劲，你是看不到「+」按钮的，页面一切正常，就是少一个入口。

这就把网络这一环的分量提上来了。Google 对 IP 地区的判定一向细，Gemini 官方支持页列出的可用国家和地区超过 230 个，香港、澳门都在名单里，中国大陆那一行写的是「Workspace only」——个人号不在服务范围。名单是名单，能不能跑通还是看你的出口稳不稳、干不干净。

三条挑线原则没变：原生、固定、干净。原生指 IP 注册地就是使用地；固定指别让节点在一个会话里跳来跳去；干净指这条出口没有滥用历史。做搜索类任务还要多一条——AI Mode 一次回答通常会连着检索好几轮，链路抖一下，整段回答就断在半路。选线时优先挑延迟稳定、实时在用人数透明的。

按预算给几条具体路子：

[一枝红杏](https://haiwanlink.com/16?site=12hao)是年付锁价那类，Trojan Lite 年付 99 元、每月 100G、限 5 台设备，1000 Mbps，全球多线路可选；设备多、要一步到位就看 Trojan Pro，年付 499 元、每月 500G、不限设备数。搜索和对话的流量很低，100G 一个月很难吃满。

出口质量敏感的人看 [SS-ID](https://haiwanlink.com/19?site=12hao)，IEPL 专线加速，100G 月付 20 元起。套餐页里「新疆优化」两档明确写了 Netflix、Disney、ChatGPT、TikTok 等平台的解锁保证，但这两档本来就是给新疆和阻断严重地区准备的；普通档没这句，别的地方买普通档就行，想要这句承诺的先问清楚。专线出口的抖动通常比普通中转小，先买一个月验证再谈年付。

只想花一杯奶茶钱先确认能不能连上的，[瑶瑶领先](https://haiwanlink.com/18?site=12hao) 月付 9.9 元给 384G、3 台设备，全线路的实时在用人数是公开的，挑人少的线固定挂着。

再往上一档是 [扬帆云](https://haiwanlink.com/59?site=12hao)，LV2 29.99 元 200GB、3 台设备；要一边开视频会一边跑搜索和代码 agent，看 LV4 49.99 元 700GB、6 台设备、全 IEPL 专线。

## 第二步：订阅怎么开，四条路各有代价

官方直开是第一条路：绑自己的 Google 账号，19.99 美元一个月，需要一个能过风控的支付方式和一条稳的出口。这条路权益最完整，风险全在自己身上——账号是本人的，掉档就是掉档，没有第三方扯皮。

第二条是代充。银河录像局这边和 Gemini 有关的是三个商品，价格取自官网实时抓取：

[银河录像局官方入口（优惠码 haiwan）](https://haiwanlink.com/60)GeminiPro 代充标 49 元/月，周期一栏写「镜像月付」。条款写得比多数平台老实：只保障有 Gemini Pro 会员这一项、不保障其他功能、有封号概率，Pro 售后 2 次、限 2 个月内，Ultra 只保 7 天。这里有个必须自己确认的点——商品名写的是「GeminiPro」，不是「AI Pro」。Neon 是 AI Pro 档的模型，下单前问一句「这档含不含 Neon」，比事后争条款省事。结算时填优惠码 haiwan，折扣随产品不同，以结算页实际显示为准。

同一家还有 Gemini API 额度包 19.5 元，对应 20 美元额度。这是第三方中转站的兑换码，条款写明仅支持在 CLI 内调用，不是官方直连的 key。想低成本试 Neon 的 API 手感可以，别指望它会在 Gemini 应用里变成那个模型下拉。

还有 20 元的 Google 独立账号在卖，商品条款里自己写着「不建议购买或者开通谷歌的官方付费服务」。想自己开 AI Pro 的人，别拿这种号去绑支付。

[飞行派官方入口](https://haiwanlink.com/62)飞行派这边没有 Gemini 订阅车位。它的 AI 线是 ChatGPT 代充 59 元、拼车 49.99 元、Claude 订阅 169 元；Google 相关的只有一个 Google One 29.99 元 12 个月，那是 100G 存储的家庭组，不是 AI 档。冲着 Neon 去的人，在这家买不到东西——这点我说清楚，免得白跑。

第三条是合租或成品号。便宜，但 Neon 这种「按账号算额度」的模型，多人分食同一个账号的额度，冲突来得比共享 Netflix 车位早得多。而且模型选择权绑在账号的订阅档上，号一掉档，下拉里的 Neon 就没了。

第四条是按量 API。适合把它嵌进自己工作流的人，一次一结，不用管订阅周期。代价是要自己处理重试、限流和上下文拼接。

## 避坑清单

- **AI Plus 没有 Neon。** 4.99 美元那档在官网的模型卖点是 Hydrogen，不是 Neon。冲着 Neon 去买 Plus，钱花了功能也不会出现。
- **默认模型还是 Hydrogen。** 搜索里不点那个「+」，AI Mode 用的不是 Neon。每次想用它都得手动选一次。
- **看不到「+」先别怀疑账号。** 地区没铺到、出口不干净，按钮就是不出现，页面也不会报错。
- **缓存 5% 计价，不是打 95 折。** 官方写的是缓存命中按 0.15 美元计价，等于原价的 5%。中文「95 折」是便宜 5%，正好说反。
- **100 万是输入加输出共用的额度。** 单次同步输出默认只给 64K，要长输出得让它走长解码（续写或后台跑），不是一开口就吐满 100 万。
- **Ultra 不是一档。** 99.99 美元是 5x，199.99 美元是 20x。按「Ultra 就 99.99」下单的人，买到的不是顶配。
- **代充商品名不等于官方档位。** 银河那个 49 元的商品写「GeminiPro」，条款只保 Gemini Pro 会员这一项。含不含 Neon，问清楚再付。
- **中转额度码不是官方 API key。** 19.5 元那个只能 CLI 调用，换不来应用里的模型下拉。
- **别拿买来的号开官方付费。** 平台条款自己写了不建议，封了不退。

## FAQ

### Gemini 4 Neon 免费能用吗？

不能。官方三处名单都只写到 AI Pro 和 AI Ultra：Gemini 应用里 Pro 与 Ultra 有 Neon，Antigravity 里要付费的 Pro 或 Ultra，搜索 AI Mode 从 12 月 4 日起对 Pro 与 Ultra 开放。免费号的模型下拉里没有它，AI Plus 也没有。API 的免费档同样没有 Neon——官方定价页对免费层直接写「Not available」，免费额度只覆盖 Hydrogen。想真用上，只有订阅 Pro/Ultra 或按量付费两条路。

### AI Plus 和 Pro 差在哪，为什么差 15 美元？

差一档模型。官网订阅页把三档写成三句话：Plus 是 Hydrogen、Pro 是 Neon、Ultra 是 Carbon。从 Plus 到 Pro 多的 15 美元，买的是 Neon 这一档，加上 Docs/Sheets/Drive 里的 Gemini、Antigravity 更高的请求额度、5 TB 存储和 YouTube Premium Lite 个人版。你不用 Neon，这 15 美元就白花。

### 搜索里找不到 Neon，是账号问题吗？

大概率先是地区问题。AI Mode 本身按国家与地区分批开放，你的出口所在地区没开放，按钮就不出现，也不报错。先确认节点落在哪里、是不是原生 IP，再去看账号档位。两件事都对了还看不到，那就是这一批没轮到你，等下一轮。

### 为 Neon 买 Pro，还是直接按 API 付费？

看你一天跑几次长任务。一次 20 万 token 输入加 1 万 token 输出的活，按量 0.75 美元；一天两次一个月 45 美元，已经超过 Pro 的 19.99；一天五次是一百多美元，反而不如直接上 Ultra。一天只问几个问题的人，按量几美元就够，订阅是浪费。

### 国内怎么付这 19.99 美元？

两条路。自己开：绑本人 Google 账号，准备一个能过风控的支付方式，支付环境跟账号地区要对得上，出口要稳。代充：银河的 GeminiPro 代充 49 元/月，但商品名不是 AI Pro，条款只保 Gemini Pro 会员、有封号概率，下单前确认含不含 Neon。两条路的代价不一样，第一条是试错全在自己，第二条是权益可能缩水。

### Neon、Carbon、Hydrogen 怎么分工？

三个模型对应三档订阅，官方自己排的：Hydrogen 给日常（AI Plus 及以下），Neon 给「更深的分析」（AI Pro），Carbon 给编码和复杂工作（AI Ultra）。性能上 Carbon 是更大的慢模型，Neon 是快而便宜的中档，Hydrogen 是最省成本的那档，也是搜索 AI Mode 的默认。

## 收尾：先确认你能不能看到那个「+」

这一轮最容易被标题带偏的地方，是把「Neon 进了搜索」读成「搜索变强了」。准确的说法是：搜索里多了一个可选项，但这个选项只对两档订阅开放，默认还是那个更便宜的模型。

我的建议顺序是：先看搜索框旁边有没有「+」，有就说明地区这一环通了；再决定要不要为 Neon 跨过 15 美元；最后才考虑代充还是自己开。顺序反了，钱先花出去，功能没出现，退款比开通麻烦。

站内可以接着看：[Gemini 4 Hydrogen 那篇](https://ai.fanqiangdao.com/hot/gemini-4-hydrogen/)讲了三档在模型选择权上的差别，是理解这一档分工的前置；[Gemini 4 Live](https://ai.fanqiangdao.com/hot/gemini-4-live/)是同一套「先给免费侧、再给订阅侧」的路子，只是那次门槛落在 AI Pro；[Gemini Notebook](https://ai.fanqiangdao.com/hot/gemini-notebook/)讲额度怎么算；[Gemini 订阅教程](https://ai.fanqiangdao.com/solutions/gemini-advanced/)从零讲开号与付款；[机场推荐聚合页](https://ai.fanqiangdao.com/proxy/)按线路类型和预算排好了。

我劝你按「网络先通、账号后买、功能最后验」这个顺序来，中间哪一环不通就停在那一步，不往下加钱。模型再强，也是在你点得到它的前提下才算数。
