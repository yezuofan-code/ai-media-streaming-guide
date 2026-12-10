# 2026 年 Google AI Ultra 接进 7 个第三方编程工具：只认个人 Ultra，AI Pro 和 Plus 都用不上

> 📍 本文首发于 **[AI与流媒体会员指南](https://ai.fanqiangdao.com/hot/google-ai-ultra-coding-agents/)**，持续更新以原站为准。


12 月 9 日美西下午、北京 12 月 10 日清早，Google 开了一个 30 天的试点：让 Google AI Ultra 订阅者，把自己的订阅额度直接接进 7 个第三方编程工具里跑 Gemini 4。Amp、fx from Vercel、Hermes Agent、omp、OpenClaw、OpenCode、Pi，都在名单上，试点做到 2027 年 1 月 9 日。

这是 Ultra 头一回能在 Antigravity 之外用。往好了说，是给你多一个入口；往坏了说，是这扇门只对一小撮人开。

先说结论，免得你看完才发现自己那档根本点不到。

能吃上这口饭的，是个人 Google AI Ultra 订阅者，账号得是 @gmail.com 的个人号，家庭组管理员也算。AI Pro、AI Plus、家庭组的普通成员、Workspace、教育版、Ultra for Business，试点期间一律不在名单里。所以如果你手里是每月 19.99 美元的 AI Pro，这条新闻跟你没有半毛钱关系。真想在顺手的终端工具里用 Gemini 4，要么升级到 99.99 美元起步的 Ultra，要么走官方自己点名的那条备用正门——给自己接一个付费的 Gemini API key。

这篇按四件事排：试点到底给了什么、谁能用谁用不了、Ultra 这 99.99 美元值不值、国内想用要过哪几道关。

## 这次开的是一道什么口子

官方把它说成「一段独立的月度额度」，专门拿来在第三方 App 里跑 Gemini 4，不占用你原来在 Antigravity、Gemini 应用、AI Studio 里的用量。这句话分量很足，它意味着这个试点是加法，不是在原有配额里切一块出去。你原本能用的照旧用，多出来的这段拿去填第三方工具。

连接之后能挑四个模型，各管一段活。

| 模型 | 官方定位 |
| --- | --- |
| Gemini 4 Neon | 深度推理，软件工程、知识工作、科研都能端到端较快跑完 |
| Gemini 4 Carbon | 最强推理，最难的长周期项目、深度调试、复杂研究 |
| Gemini 4 Hydrogen | 速度和效率，日常交互式编码与 agentic 工作流 |
| Gemini 3.5 Flash-Lite | 低延迟高吞吐，快速搜索和轻量后台任务 |

连法不复杂：在 App 的模型供应商设置里选「Google AI Ultra plan」，系统浏览器会弹出授权页，选绑定 Ultra 的那个个人 Google 账号，点连接，再回到 App 里挑模型。想断开随时在 App 设置，或者 Google 账号的连接管理里断。

有一个细节我会重点看。连接给出的只有一个推理权限（inference-only），能跑 Gemini 请求，但碰不到你的 Gmail、Google Drive、Google Chat、Gemini 应用里的对话、Cloud Billing，也拿不到你的 Gemini API key。把一个第三方编程工具挂到自己的付费订阅上，最怕的就是它顺手把邮箱和云端文件一起读走，官方把权限卡在推理这一层，是这次少见的让人放心的设计。我认为这条授权边界，比多给一个入口更值得记住。

七个工具串一遍。

| 工具 | 一句话 |
| --- | --- |
| Amp | ampcode.com，终端里的 agentic 编程 |
| fx（来自 Vercel） | fx.sh，Vercel 出的命令行工具 |
| Hermes Agent | hermes-agent.nousresearch.com，Nous Research 的开源 agent |
| omp | stencil.so |
| OpenClaw | openclaw.ai |
| OpenCode | opencode.ai，开源终端编程工具 |
| Pi | pi.dev |

这些 App 各自的托管和额外功能可能另收钱，Google 这一侧不额外收费。

## 谁能用，谁用不了

这是全篇最该记住的部分，也是最多人栽跟头的地方。

排第一的是账号类型。官方名单写得很死——个人 Google AI Ultra 订阅者，以及用 @gmail.com 个人号的家庭组管理员。排在外面的有一长串：AI Pro、AI Plus、家庭组的普通成员、Google Workspace、教育版、Ultra for Business，试点期间统统不合格。我建议你先理解这句话的杀伤力：你花 19.99 美元买的 AI Pro，在这个试点里换不到任何东西。绑定页会让你选账号，选完没资格就是没资格，这不是网络问题。

排第二的是地区。这个试点的判定要同时满足两张表——Google AI Ultra 支持的地方，和 Gemini API 支持的地方。官方把第二张表指到了 AI Studio 的可用地区页，那份名单列了 232 个国家和地区，台湾、日本、韩国、新加坡、美国、英国都在，中国大陆、香港、澳门都不在。所以这不是「挂个节点就行」的事：节点决定你能不能连上，账号本身还得落在支持地区，两个条件缺一个，界面里就没有那个入口。

我的建议是先查账号再看线路，顺序别反。账号不合格，换十条线也是白搭；账号对了，再挑一条能稳定落在支持地区的线，才有意义。

## Ultra 这 99.99 美元，值不值

官网的档位没变，还是五档，Ultra 只按月计费，没有年付。

| 档位 | 月费 | 每月云端/API credits | 这个试点 |
| --- | --- | --- | --- |
| 免费 | 0 | 无 | 用不了 |
| AI Plus | 4.99 美元 | 无 | 用不了 |
| AI Pro | 19.99 美元 | 10 美元 | 用不了 |
| AI Ultra 5x | 99.99 美元 | 40 美元 | 能用 |
| AI Ultra 20x | 199.99 美元 | 100 美元 | 能用 |

价格以官网实时标价为准。

同样是每月 100 美元上下这一档，三家的牌面不一样。Google AI Ultra 5x 是 99.99 美元、每月 40 美元云端 credits，外加这个第三方编程试点；ChatGPT Pro 从 100 美元起、分到 200 和 500 三档；Claude Max 是 100 与 200 两档、只按月。所以「Ultra 99.99 跟 ChatGPT Pro 100、Claude Max 100 怎么选」，比的不该只是能不能写代码——三家的起步 coding 档都咬在 100 美元附近，Gemini 这一侧多给的是 Antigravity 比 Pro 高一档的周额度、YouTube Premium 家庭版、20TB 存储，还有这次把订阅借给第三方工具的通道。

但我要泼一盆冷水。如果你的唯一目的，是「在一个顺手的终端工具里用 Gemini 4 写代码」，为它去开 99.99 美元的 Ultra 并不划算。官方明说额度用光可以接自己的 Gemini API key 继续，而 API 是按量付费的——写多少算多少。Ultra 的价值在 Antigravity 那两档高于 Pro 的周额度、在 YouTube 家庭版和存储这些捆绑，不在「能不能用 Gemini 4」本身。我的判断是：把「订阅的省心」和「按量的灵活」分清楚，才不会被一个 30 天的试点牵着升级。

## 第一步：网络这关，Ultra 和 API 都挑地区

Gemini 的支持地区里，中国大陆只能走 Workspace，个人号进不去；这个试点还叠了一层 Gemini API 的地区要求，港澳也在外。第一步就不是「找条快线」，而是「找条能稳定落在支持地区、又不容易被风控判成异常的线」。

编程工具跟聊天不一样。一次 agentic 任务要连续跑几十轮工具调用、流式吐代码、中途还可能重试，链路抖一下，整段会话就断在半截，重来得从头来。聊天断了大不了重发一句，代码跑一半断了，前面烧的额度和时间全打水漂。所以这类场景，稳定比峰值速度值钱得多。

按干活强度给几条路子。

[一枝红杏](https://haiwanlink.com/16?site=12hao) 是年付锁价那种，Trojan Lite 年付 99 元、每月 100G、限 5 台设备，1000 Mbps。跑编程工具吃的是稳定不是流量，100G 一个月很难吃满，真正要看的是晚高峰稳不稳；设备多、要一步到位就看 Trojan Pro，年付 499 元、每月 500G、不限设备数。

对出口质量敏感的人看 [SS-ID](https://haiwanlink.com/19?site=12hao)，IEPL 专线加速，100G 月付 20 元起。它套餐页里「新疆优化」那两档才写明流媒体、聊天工具的解锁保证，普通档没有这句；不在新疆、也不在阻断特别严重的地区，买普通档就够，想要这句承诺的先去问清楚。

只想先花一杯奶茶钱验证能不能连上的，[瑶瑶领先](https://haiwanlink.com/18?site=12hao) 月付 9.9 元给 384G、3 台设备，全线路的实时在用人数是公开的，挑人少的固定挂着。

再往上一档是 [扬帆云](https://haiwanlink.com/59?site=12hao)，LV2 29.99 元 200GB、3 台设备；要一边开会一边跑 agent，看 LV4 49.99 元 700GB、6 台设备、全 IEPL 专线。

## 第二步：会员怎么开，三条路各有代价

第一条，官网自付 Ultra。绑自己的个人 Google 账号（@gmail.com），99.99 或 199.99 美元一个月，只按月，需要能过风控的境外支付方式，和一条落在支持地区的线。这条路权益最全，这个试点就是给它的。

第二条，代充或车位——这里得给你一个诚实的坏消息。银河录像局的 Gemini 相关 SKU 里，能接 AI 的是 GeminiPro 代充 49 元/月，可它周期栏写的是「镜像月付」，对应的是 Pro 档的镜像，不是 Ultra；银河没有 Ultra 车位。飞行派那边没有 Gemini 订阅车位，它的 Google One 29.99 元是 12 个月的 100G 存储，不是 AI 档，买了也换不来这个试点。所以想用这个试点、又不想官网自付，眼下没有合规又便宜的车位可搭。与其花 49 元买个用不上的 Pro 镜像，不如把这笔钱省下来，走第三条。

[银河录像局官方入口（优惠码 haiwan）](https://haiwanlink.com/60) 银河的价目来自官网实抓，以平台实时标价为准；它这边跟这篇沾边的还有 ChatGPT Plus 代充 189 元、Claude Code API 19.5 元起的额度包，想给别的工具续档可以顺手看一眼。结算时填优惠码 haiwan，折扣随产品不同。

第三条，Gemini API key。这是官方在试点说明里自己给的备用正门：对其他档位、对工作或商用代码，官方直接写「connect a paid Gemini API key」。按量付费，写多少算多少，不受 Ultra 名额限制。银河有个 Gemini API 19.5 元的额度包，对应 20 美元额度，条款写明是第三方中转站兑换码、仅支持 CLI 调用——它能不能直接填进 OpenCode 的 API key 栏，要自己确认；最稳的标准路径，是去 AI Studio 开官方 key。

[飞行派官方入口](https://haiwanlink.com/62) 飞行派的 AI 线是 ChatGPT 代充 59 元、拼车 49.99 元、Claude 订阅 169 元，Google One 29.99 元是存储不是 AI 档，没有 Gemini 订阅车位；价格以平台实时标价为准。

## 避坑清单

- **只认个人 Ultra。** AI Pro、AI Plus 在试点期间连不上，绑定页选完账号没资格就是没资格，别把它当成节点问题去换线。
- **家庭组只有管理员能连。** 普通成员拿不到这个入口，别拿家人共享的 Ultra 去试。
- **大陆、香港、澳门都不在地区表。** 节点只是必要条件之一，账号本身得落在支持地区；先核对账号地区，再谈线路。
- **别复用 Antigravity 的登录态。** 官方明说在第三方工具里套用 Antigravity 登录、或装非官方插件，违反 Antigravity 的服务条款；要用每个 App 内置的「Google AI Ultra plan」选项去连。
- **授权只给推理权限。** 它碰不到你的 Gmail、Drive、API key；反过来，额度用完或断开授权就停，去接自己的 API key 继续跑。
- **试点到 2027 年 1 月 9 日，可能延期也可能不延。** 官方写明支持的 App、模型、限额和档位都可能变，别为这 30 天专门签一份长约。
- **第三方 App 可能另收钱。** 它自己的托管和额外功能是 App 收的，Google 这一侧不额外收。

## FAQ

### Google AI Ultra 接第三方编程工具，要额外付钱吗？

不用向 Google 再付一笔。这个试点用的是你 Ultra 订阅里的一段独立月度额度，跑的是 Gemini 4，不动 Antigravity、Gemini 应用、AI Studio 原有的用量。App 自己的托管或额外功能可能另外收费，那是 App 收的，不是 Google。

### AI Pro 或 AI Plus 能不能用这个试点？

试点期间不能。官方名单只写个人 Google AI Ultra 订阅者和家庭组管理员，AI Pro、AI Plus 都不在。你的账号如果没有 Ultra，绑定页里选不到这个入口；想用就升级 Ultra，或者改走 Gemini API key 那条路。

### 中国大陆能用吗？挂个节点行不行？

这个试点的地区判定要同时满足 Ultra 和 Gemini API 两张支持表，而 Gemini API 的可用地区表里，中国大陆、香港、澳门都不在。节点决定你能不能连上，账号本身还得落在支持地区，两个条件缺一个都没有入口。先把账号地区弄清楚，再谈线路。

### 额度用完了怎么办？

官方给的后路是接自己的 Gemini API key 继续跑，同时把 Ultra 每月附带的 API credits 领出来用。Gemini API 文档里那张套餐表把每月 credits 标成 AI Pro 10 美元、Ultra 5x 40 美元、Ultra 20x 100 美元，去 AI Studio 领取，具体以领取页为准。

### 我不想开 Ultra，只想在 OpenCode 里用 Gemini 4？

那走 API key，别走订阅。官方的说法很清楚：其他档位、工作或商用代码，接一个付费的 Gemini API key 就行。按量付费对「偶尔跑一跑」更友好，代价是要自己处理限流和重试，没有订阅那种「额度内随便用」的省心。

### Ultra 和 ChatGPT Pro、Claude Max 怎么选？

三家的起步 coding 档都在每月 100 美元上下：Ultra 5x 99.99 美元、ChatGPT Pro 从 100 起分三档、Claude Max 分 100 和 200 两档。我的判断是，看你主用哪个生态——日常已经在 Antigravity 里写代码，Ultra 那两档比 Pro 更高的周额度和这次第三方试点是实打实的加成；工具链绑死在 Claude 或 OpenAI 那边，就按那边的档走，别为了一个 30 天试点换掉整个生态。

## 收尾：门开着，不代表你能进

试点给的是一个入口，不是一张通行证。入口里能跑什么、你够不够格进，是两件事。Ultra 用户这次多了一个在顺手的终端工具里用 Gemini 4 的选择，代价是这扇门对 Pro、Plus 和一大片地区都关着。

我建议的顺序是：先确认账号是个人 Ultra、且落在支持地区；再判断你缺的是「订阅的省心」还是「按量的灵活」——想天天跑 agent、又嫌按量心疼，Ultra 那两档比 Pro 更高的周额度才配得上这 99.99 美元；只想偶尔试试 Gemini 4 的代码手感，一个 API key 就够，别为 30 天试点签一份一年。最后才去解决线路和支付。

站内可以接着看：[Gemini 4 Neon](https://ai.fanqiangdao.com/hot/gemini-4-neon/) 讲的是同一套「名单决定能不能用」的模型选择权；[Gemini 4 Hydrogen](https://ai.fanqiangdao.com/hot/gemini-4-hydrogen/) 理清三档在模型上的分工；[GPT-6.2 Astra](https://ai.fanqiangdao.com/hot/gpt-6-2-astra/) 是另一家把旗舰锁在订阅档里的例子；[Claude Pro](https://ai.fanqiangdao.com/solutions/claude-pro/) 和 [ChatGPT Plus](https://ai.fanqiangdao.com/solutions/chatgpt-plus/) 从零讲这两家订阅怎么开；[Gemini 订阅教程](https://ai.fanqiangdao.com/solutions/gemini-advanced/) 是 Google 这一侧的完整开号与付款；[机场推荐聚合页](https://ai.fanqiangdao.com/proxy/) 按线路类型和预算排好了。

门开着不代表你能进，先看钥匙在不在你手里。
