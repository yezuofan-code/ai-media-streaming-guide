# 2026 Codex Cloud 手机预览上线：iPhone 上做 iOS 应用，29 元档和拼车都用不了

> 📍 本文首发于 **[AI与流媒体会员指南](https://ai.fanqiangdao.com/hot/codex-cloud-ios-preview/)**，持续更新以原站为准。


美西 12 月 28 日，OpenAI Developers 在 X 上宣布，Codex Cloud 现在可以在浏览器里实时预览 iPhone 与 iPad 应用，不用配置 Xcode。官方演示的提示词只有一句 add backflips to my iOS game：Codex 改了 Tricks.swift，给一个叫 Powderline 的滑雪板游戏加上 Flip 按钮，角色冲上跳台，腾空时点一下，拿 500 分。按钮太靠边、拇指够不着，还能接着让它挪位置。

先把结论摆出来。

- 谁能用：有 Codex Cloud 权限的 ChatGPT Plus、Pro（三档都算）、Business。Enterprise、Healthcare、Education 账号也在名单内，但要工作区开启并等分批推送。Free 和 Go 明确不在名单里。
- 银河与飞行派这两家里最便宜的两档用不了：银河录像局 29 元的 GPT Plus 商品说明写着「不支持使用codex」，飞行派 49.99 元的拼车专门写了一条「不包 Codex」。
- 能用的是充到自己号的规格：飞行派 ChatGPT 代充 59 元，银河 GPT 订阅代充 189 元/月；要上 Pro，899 元、1599 元、3999 元一个月三档（以平台实时标价为准）。
- 预览不是安装：打开链接不会把 App 装到手机上，构建、签名、安装仍要一台装着 Xcode 的 Mac；Android 与 Apple Watch 的预览不支持。
- 云环境要先在桌面端或网页建好并发布，手机端是接着做，不是从零开始。

我的判断是，这条更新真正的门槛不在「手机上写代码」，而在名单：Codex 本身免费号也能用，云端环境和预览却划在了 Plus 以上。

## 这次上的功能，具体长什么样

一句话说清流程：在 Codex 里选一个云端环境，描述想做的 App，聊天旁边就出现一块能点的预览。点控件、试操作，哪里不顺手直接说，Codex 改完再点一次。

| 项目 | 官方口径 |
| --- | --- |
| 发布时间 | 2026 年 12 月 28 日（美西），中文媒体 12 月 29 日凌晨跟进 |
| 形态 | Codex 云任务里，聊天旁边出现可交互的 iPhone／iPad 应用预览 |
| 入口 | 桌面端、网页、手机端都能发起；手机上看预览是打开聊天里的私有链接 |
| 名单 | 有 Codex Cloud 权限的 Plus、Pro（全部档）、Business；Enterprise、Healthcare、Education 看工作区设置 |
| 不在名单 | Free、Go；Guest、K-12、Enterprise view-only 席位不能创建云环境 |
| 不支持 | Android 与 Apple Watch 预览 |
| 安装 | 打开链接不安装；构建、签名、安装要 Mac 与 Xcode |
| 计费 | 上线时标准云环境没有单独 VM 费用；模型用量计入常规 Codex 额度 |
| 状态保留 | 保存的虚拟机状态最多可恢复 7 天（从最后一轮开始或任务恢复起算） |

有两条细节值得单独说。9to5Mac 引 OpenAI 支持文档说，预览在浏览器里跑，支持的是 SwiftUI 的一部分功能；IT之家 12 月 29 日的稿子也是这个口径。我的判断是它更适合验证交互与布局，不适合拿来验收把相机、蓝牙、后台任务全串起来的大工程。

另一条是 OpenAI 总裁 Greg Brockman 当天在 X 上的话：写了快 20 年程序，从来没真正做过一个 iOS 应用，当天用手机做出了第一个。我的看法是这句话讲的是门槛，不是质量——原型能跑起来，和能上架，中间还隔着一整套构建流程。

## 名单才是重点：Codex 免费能用，Codex Cloud 不给

帮助中心《Using Codex with your ChatGPT plan》里两句话挨着写，对照着看就明白了。一句是 Codex is included across ChatGPT plans, including Free and Go；另一句是 Codex Cloud is available to eligible Plus, all Pro tiers, Business, Enterprise, Healthcare, and Education accounts, subject to rollout and workspace settings. It is not included with Free or Go.

翻成人话：免费号和 Go 能用 Codex 的 CLI、网页和 IDE 插件写代码，但云端任务、云环境、以及这次的手机预览，都不在其中。同一页还补了几条：Guest、K-12、Enterprise view-only 席位不能创建云环境；Enterprise 工作区的云访问默认是关的，要管理员开；创建或编辑工作区共享环境还需要 Manage workspace environments 权限，这个权限默认也关着。

Plus 前面那个 eligible 也别忽略。官方写的是符合条件、分批推送、受工作区设置影响，不是买完立刻全量。做企业采购的，先在账号里看 Codex 那一栏有没有云环境入口，再谈单子。我的建议也是这个顺序：先确认权限，再谈代充或者升档。

## 手机上怎么用：三步，第一步还得回电脑


在桌面端或网页打开 Codex，选好项目，创建一个 cloud environment 并发布（帮助页原话是环境在桌面端或网页创建与发布）。
在 iPhone 或 iPad 的 ChatGPT 里打开 Codex，选中这个已发布的环境，说清楚要做的 App，让它给预览。
点预览里的控件试，不满意直接说要改哪；在手机上打开聊天里的私有链接时，要用拥有这个云环境的同一个账号登录。


第三点很容易被忽略。帮助页的原句是 sign in with the account that owns the cloud environment and open the private link from the chat——链接是私有的，认的是云环境所属的那个账号。换个号、借个号打开，对不上。

还有三句提醒。第一，手机端能选环境、能继续任务，但不能新建环境，第一次用还是得回到桌面或网页。第二，新任务会开一个新的工作区，不会恢复另一个任务里没提交的改动，重要改动先 commit；保存的虚拟机状态最多留 7 天。第三，5 月那次把 Codex 接进 iPhone 版 ChatGPT，是手机接管自己 Mac 上的任务，帮助页写明它属于另一条工作流，跟这次由 OpenAI 提供电脑的云端预览不是同一件事。

## 银河与飞行派最便宜的两档，恰好都写着不支持 Codex

更值得讲清的是价格表里那两行。

银河录像局 29 元的 GPT Plus，商品说明原话是「共享账号不保障任何回答次数以及额度，不支持使用codex」，后面还补了「仅限本人单设备使用」和「拍后不可退款」。它是共享账号，不是代充，买不到自己号上的 Codex Cloud。

飞行派 49.99 元的 ChatGPT 拼车，商品说明里专门写了一条「不包 Codex：4 人拼车的极快额度消耗，本账号仅保证 ChatGPT 核心功能正常，不提供任何 Codex 的可用性保障与售后」，同页还提醒聊天记录互见。这档买的是 ChatGPT 核心功能，不是 Codex。

| 国内路径 | 价格 | 能不能用手机预览 |
| --- | --- | --- |
| 银河录像局 GPT Plus | 29 元/月 | 不能，商品说明明写不支持使用 codex |
| 飞行派 ChatGPT 拼车 | 49.99 元/月 | 不能，4 人共享且明写不包 Codex |
| 飞行派 ChatGPT 代充 | 59 元 | 能，充到自己账号，Plus 自动发货 |
| 银河录像局 GPT 订阅代充 | 189 元/月 | 能，充到自己账号 |
| 银河录像局 Pro 代充 | 899 元、1599 元、3999 元/月 | 能，三档 Pro 都在 Codex Cloud 名单内（以平台实时标价为准） |

我再强调一次这张表的读法：预览跟的是账号权益，不是商品名字里有没有 ChatGPT。商品名都差不多，一条说明里的「不支持 codex」才是分界线。

## 第一步：网络，预览在浏览器里跑，线路一抖就转圈

名单看的是人在哪，节点只改出口 IP，这两件事分开看。ChatGPT 与 Codex 对出口 IP 的判定一向细：不只看地区，还看网段的历史使用密度。机房段里被大量注册过的地址，标着美国也可能在登录环节被要求验证。OpenAI 的支持地区名单里没有中国大陆和香港（台湾在），拿港区出口登录，等于把自己放回不支持地区。选线能解决的是登录弹地区限制、IP 干净少触发验证这一层，换节点改不了账号所在地，别把线路当成合规通行证。

预览这一步还要在浏览器里实时渲染、来回点控件，线路抖一下就是转圈。选线的关键词还是三个：原生、固定、干净；落地优先美国、日本、新加坡。

这四家的分工，我一般按使用场景分开看：

年付锁价、设备多，看 [一枝红杏](https://haiwanlink.com/16?site=12hao)：Trojan Lite 年付 99 元、每月 100G、5 台设备，1000 Mbps，全流媒体解锁；要每月 500G 且不限设备，Trojan Pro 年付 499 元。

只想要一条便宜线路顶着用，看 [瑶瑶领先](https://haiwanlink.com/18?site=12hao)：大流量套餐月付 9.9 元给 384 GB、3 台设备，超大流量套餐 19.8 元给 768 GB、6 台设备，线路实时在用人数公开可查。

对出口质量和稳定性敏感，看 [SS-ID](https://haiwanlink.com/19?site=12hao)：IEPL 专线，100G 月付 20 元、200G 月付 30 元，往上 300G 45 元、500G 72 元、600G 85 元。套餐页里只有「新疆优化」两档明写 Netflix、Disney、ChatGPT、TikTok 的解锁保证（100G 月付 32 元、200G 月付 60 元），不在新疆、也不在阻断特别严重的地区，普通档就够，想要那句承诺的先问清楚。

要多设备分流量、顺带传屏幕，看 [扬帆云](https://haiwanlink.com/59?site=12hao)：LV2 月付 29.99 元 200 GB、3 台设备；LV3 39.99 元 400 GB、4 台；LV4 49.99 元 700 GB、6 台设备、全 IEPL 专线；旗舰版 88.99 元 1.2 TB、8 台设备。

## 第二步：会员，冲着预览别乱升 Pro

官方直开这条路最干净。ChatGPT Plus 20 美元/月，帮助页写明 ChatGPT 和 Codex 共用一份 Plus 额度，高级推理、高级模型、语音、生图都从这一份里扣（以官网结算页为准）。Pro 分 100、200、500 美元三档月付，三档都是按周共享额度、没有 5 小时上限，差别在每周额度和 Ultrafast 资格——按官方速度文档，Pro 200 的 Ultrafast 只给 GPT-6.2 Sol，Pro 500 才是 Sol 与 Astra 两个模型都给，Pro 100 没有。

这里要说一句我的判断：手机预览在 Plus 就有入口，Pro 三档的钱买的是额度与 Ultrafast，不是这个功能。只冲着做原型来的，Plus 一个月足够；真正会自动撞上限的，是同时在 Codex 里跑大任务、还想开 Ultrafast 的人。

代充这条路看两家。

[银河录像局官方入口（优惠码 haiwan）](https://haiwanlink.com/60)银河录像局与 ChatGPT 有关的商品分得很开。29 元的 GPT Plus 是共享账号，前一段已经说过它不支持 codex；要开自己号的 Codex Cloud，看的是 GPT 订阅代充：189 元/月，3 个月 537 元、12 个月 2028 元，条款写明季付、年付规格都是按月续费、非一次性订阅（以平台实时标价为准）。Pro 三档代充是 899 元、1599 元、3999 元一个月（以平台实时标价为准），条款原话是「PRO 的代充因为成本高，官方风控不可控，充值后无售后」。Plus 代充的条款是有限质保：封号无售后、微软邮箱无售后、全行业大规模掉会员无售后，正常掉订阅可售后一次。下单选规格之前，把这两段条款读完。

[飞行派官方入口](https://haiwanlink.com/62)飞行派与 ChatGPT 有关的是两样。ChatGPT 代充 59 元：使用自己账号，Plus 自动发货、Pro 手动发货，标签写「正规续费 有质保」，售后只保会员权益，不提供网络环境与登录指导。ChatGPT 拼车 49.99 元：4 人共享、聊天记录互见，商品页专门写了一条不包 Codex。这两个价格放在一起差了不到十块钱，能不能用上这次的功能，却是零和一。

合租或成品号这条路，这次我不建议碰。帮助页写私有链接要用拥有云环境的同一个账号登录；共享号里多人共用一个账号，云端任务、代码、预览链接都留在同一个号里，谁能打开谁的会话，平台没给任何隔离承诺。打字聊天用共享号顶多丢点面子，把项目仓库和云环境挂在共享号上，代价不是那几十块钱差价。我的建议是这类功能走自己号，代充也比拼车稳。

第四条是按量 API。银河有个 Codex API 19.5 元/20 美元额度的规格，条款写明是 APINEBULA 中转站的额度兑换码，要到中转站兑换使用、兑换后不支持退款；另有一个 Codex Api包月 227 元，条款写明是「非 OPENAI 官方 API，为账号池转换成 API 形式使用」，在 CLI 和 Codex 端可用，不可使用 codex 内置出图、有高并发限制。这两样给的是接口额度，云端预览和私有链接是账号侧的功能，走 API 拿不到它。

## 避坑清单

- **免费号与 Go 没有 Codex Cloud。** 帮助页原句是 not included with Free or Go；Codex 的 CLI 和网页版免费能用，云环境与手机预览不在其中。
- **29 元档与 49.99 元拼车都明写不支持 Codex。** 前者是共享账号，后者是 4 人拼车，商品说明里都写了，别只看商品名。
- **预览不是安装。** 打开链接不会把 App 装到手机上；构建、签名、安装要 Mac 与 Xcode，Android 与 Apple Watch 预览也不支持。
- **只支持 SwiftUI 的一部分。** 9to5Mac 与 IT之家 都提到这个限制，重原生能力的项目别指望在浏览器预览里跑通。
- **手机不能新建环境。** 帮助页写 environment 在桌面端或网页创建与发布，手机是选已有环境接着做。
- **私有链接认账号。** 要用拥有云环境的同一个账号登录；借号、换号打开对不上。
- **企业侧有三道默认关。** Enterprise 云访问默认关闭，Guest、K-12、Enterprise view-only 席位不能创建云环境，工作区共享环境还要 Manage workspace environments 权限。
- **不是白给算力。** 上线时标准云环境没有单独 VM 费用，但模型用量计入常规 Codex 额度；12 月起 Plus、Pro、Business 的 ChatGPT 与 Codex 共享一份额度，Pro 三档按周共享、没有 5 小时上限。
- **任务之间不继承改动。** 新任务开新工作区，不恢复另一个任务未提交的改动；保存的虚拟机状态最多留 7 天，重要改动先 commit。
- **代充条款各有边界。** 银河 Plus 代充封号无售后、微软邮箱无售后、全行业大规模掉会员无售后，正常掉订阅可售后一次，Pro 代充充值后无售后；季付、年付规格按月续费。飞行派代充只保会员权益，不提供网络环境与登录指导。

## FAQ

### Codex Cloud 手机预览要什么套餐？多少钱？

在 ChatGPT Plus、Pro（三档）、Business 里拥有 Codex Cloud 权限的账号，以及按工作区开启的 Enterprise、Healthcare、Education。官方价 Plus 20 美元/月，Pro 100、200、500 美元三档月付，以官网结算页为准。国内代充看飞行派 59 元、银河 189 元/月，Pro 三档是 899 元、1599 元、3999 元一个月（以平台实时标价为准）。

### ChatGPT 免费号和 Go 能用吗？

不能。帮助页写 Codex 本身包含在 Free 和 Go 里，但下一句就是 Codex Cloud 不包含。免费号能写代码，进不了云端环境和预览。

### 手机上看预览要装 Xcode 吗？能直接装到 iPhone 上吗？

看预览不用 Xcode，浏览器里就能点。但打开聊天里的私有链接不会安装 App；要把原生应用构建、签名、安装到手机上，仍然要一台装着 Xcode 的 Mac。

### 银河 29 元的 ChatGPT Plus 能用 Codex Cloud 吗？

不能。那档商品说明原话是「共享账号不保障任何回答次数以及额度，不支持使用codex」。要用得选充到自己号的 GPT 订阅代充，189 元/月（以平台实时标价为准）。飞行派 49.99 元的拼车同样明写不包 Codex。

### 预览会额外扣额度吗？

上线时标准 Codex Cloud 环境没有单独的 VM 费用，模型用量照常计入 Codex 额度。12 月起 Plus 的 ChatGPT 与 Codex 共用一份额度，Pro 三档按周共享、没有 5 小时上限，Instant 文本聊天不计入这份额度。

### 安卓能看这个预览吗？

不支持。帮助页写明预览只支持 iPhone 与 iPad 应用开发，Android 与 Apple Watch 的预览不支持。云端任务本身可以在桌面、网页和手机端发起与继续，但这次的 iOS 预览不覆盖 Android。

## 收尾：预览只是原型，先把权限和账号选对

这次更新把「手机上做一个能点的 iOS 原型」变成了现实：浏览器里的预览不用 Xcode，边聊边改，官方演示连按钮位置都能一句话挪。它没有改变的是三件事——预览不等于安装、手机建不了云环境、Codex Cloud 的名单卡在 Plus 以上。免费号与 Go 能写代码，看不到预览；银河 29 元档和飞行派 49.99 元拼车，也恰好都写着不支持 Codex。

我的建议是按这个顺序走：先在网页或桌面端把 Codex Cloud 环境建起来，确认账号里有这个入口；只做原型就 Plus，别急着上 Pro；国内要开号就选充到自己号的代充，别为了省那一百来块去碰共享号。真要装到手机上，那台装着 Xcode 的 Mac 还是要有的，提前把它准备好。

站内可以接着看：[ChatGPT Plus 订阅教程](https://ai.fanqiangdao.com/solutions/chatgpt-plus/) 从零讲开号与付款；[ChatGPT 共享额度](https://ai.fanqiangdao.com/hot/chatgpt-shared-quota/) 讲 12 月起 ChatGPT 与 Codex 合并计费的规则；[ChatGPT Skydive](https://ai.fanqiangdao.com/hot/chatgpt-skydive/) 是另一个被卡在 Pro 的功能，用来说电脑；[GPT-6.3 Astra](https://ai.fanqiangdao.com/hot/gpt-6-3-astra/) 是当前旗舰与共享额度的关系；[GPT-Live-1.2](https://ai.fanqiangdao.com/hot/gpt-live-1-2/) 讲的是语音与摄像头；[Claude Pro vs ChatGPT Plus](https://ai.fanqiangdao.com/solutions/claude-pro-vs-chatgpt-plus/) 是两家的横向对比；[机场推荐聚合页](https://ai.fanqiangdao.com/proxy/) 按线路类型和预算排好了。
