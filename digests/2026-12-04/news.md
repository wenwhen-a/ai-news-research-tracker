### 第一部分：游戏前沿技术与 AI（深度报道，至少 5 条）

## Google Labs推出AI游戏创作工具Pillowfort，基于Gemini 4构建可玩2D/3D游戏
* **日期：** 2026-12-03
* **来源链接：** https://labs.google.com/pillowfort/about （次要来源：https://www.gamedeveloper.com/pc/google-unveils-another-experimental-ai-game-dev-tool-called-pillowfort）
* **核心事实（发生了什么）：**
  * Google Labs发布实验性生成式AI工具Pillowfort，定位为用于构建、迭代和导出可玩2D/3D游戏的创作画布，基于Gemini 4构建
  * 用户可在实时游玩中暂停，用圈注、草图或评论标记问题，再通过对话式指令直接修改游戏
  * 支持通过浏览器链接直接游玩，也可将项目导出为ZIP文件供线下继续开发
  * Google称用户上传的数据不会被用于训练其模型；目前为限量预览，面向18岁以上特定地区用户，存在每周/每次生成次数限制
  * Ustwo Studios等合作方正在平台上制作示例游戏以展示能力
* **背景与起因（为什么会发生）：**
  * Pillowfort是Google继数周前上线的AI游戏试玩/创作平台Google Playground之后，在AI原生游戏创作工具赛道上的又一产品，被视为对标Unity Spark、Meta Horizon Create等竞品的动作
  * 产品方向由Google Labs产品经理Elliott Breece对外介绍，并称Google Labs与专业及独立开发者共同打磨产品方向
* **结果与进展（已经产生了什么结果）：**
  * 工具已在labs.google/pillowfort开放免费预览
  * Elliott Breece表示："Pillowfort fits directly into your creative process, and it's designed for hands-on co-creation"

## 【更新】Unity产品高管：AI时代开发者或可"从不打开Unity编辑器"即可做游戏
* **日期：** 2026-12-04
* **来源链接：** https://kotaku.com/unity-promises-ai-vibecoding-tools-that-would-let-anyone-make-a-game-without-even-booting-its-engine-2001003448
* **核心事实（发生了什么）：**
  * Kotaku援引Unity产品高级副总裁Adam Smith接受日本媒体4Gamer采访时的表态：原话为"In the age of AI game development, there's a possibility developers may not ever have to actively launch Unity"
  * AI智能体（如Claude）可被指示自主选择Unity引擎、配置插件，并通过Unity命令行工具（CLI）搭建开发管线
  * AI智能体可直接从Unity素材库（Asset Library）调取美术资源，意味着人类可能不再主导游戏视觉方向
  * Smith称，无论游戏是否由AI自动构建，Unity仍可通过构建报告（build reports）追踪使用情况，并据此收取授权费用
  * 报道同时提及Unity据称正与沙特PIF就潜在收购事宜进行谈判
* **背景与起因（为什么会发生）：**
  * 此表态延续自Unity此前在Unite Tokyo 2026主题演讲中披露的AI开发路线图，包括Unity CLI 1.0上线、收购Synty Studios、Unity 7路线图等已被报道的内容；本次为该主题演讲之后，4Gamer对Unity高管的后续专访，新增了AI智能体完全替代人工操作引擎的具体愿景与许可费商业模式细节
  * 与此同时，Epic Games也在推动Unreal Engine 6向AI优先方向转型
* **结果与进展（已经产生了什么结果）：**
  * 报道引发评论担忧，认为该愿景可能导致人类创作成就感流失、同质化"克隆游戏"泛滥
  * 多位游戏行业人士已将AI列为导致行业裁员的因素之一

## 动视QA测试员工会批准首份合同，设定AI部署"护栏"条款
* **日期：** 2026-12-03
* **来源链接：** https://www.gamedeveloper.com/production/activision-qa-testers-win-a-victory-with-a-ratified-union-contract
* **核心事实（发生了什么）：**
  * 动视（Activision）质量保证测试员工会AQAU-CWA在历时两年谈判后，正式批准与公司的首份集体合同，为期三年，覆盖260名QA测试员
  * 合同设定了"对工作场所单方面部署AI的广泛护栏"（extensive guardrails on unilateral AI implementations），首次明确要求公司在单方面实施AI技术前须与工会协商
  * 合同同时新增涨薪、限制强制性加班（crunch）、建立正式申诉机制，以及裁员后的召回权
  * 工会称该协议使公司与员工避免了罢工
* **背景与起因（为什么会发生）：**
  * 此前暴雪（Blizzard）工会已于2026年9月批准首份含AI协商条款的全公司合同
  * 动视所属微软Xbox部门近期持续推进约3200人规模的裁员与业务重组，AI相关劳资议题在游戏行业持续升温
* **结果与进展（已经产生了什么结果）：**
  * 合同已获批准生效，为动视QA团队首份正式劳资协议

## 腾讯游戏学堂举办「初光2026 AI游戏论坛」：GIGA团队公布FPS智能体突破，GNPC AI教练长会话准确率从30%提升至80%以上
* **日期：** 2026-12-01
* **来源链接：** https://qbitai.com/2026/12/514008.html
* **核心事实（发生了什么）：**
  * 腾讯游戏学堂在武汉举办「初光2026 AI游戏论坛」，腾讯GIGA、GNPC、ARC Lab等多个内部团队首次公开披露游戏AI智能体与NPC系统的具体技术指标和基准测试结果
  * GIGA团队的FPS智能体通过强化学习训练（输入与人类玩家一致，无透视作弊），在无语音沟通情况下自主形成了包抄战术，相关能力已拓展至《终极角逐》并支持可破坏地形
  * GNPC团队的AI教练系统（已部署于《洛克王国：世界》《桃源深处有人家》）经1000轮测试，长会话事实准确率从30%以下提升至80%以上，响应时间从6秒以上降至1.5秒，策略正确率从60%提升至84%
  * 腾讯光子与混元联合香港科技大学、中国科学技术大学推出的ASIWorld基准在生存沙盒中测试了9个前沿大模型，部分智能体因过度专注任务而"饥饿死亡"
  * 一篇NeurIPS 2026论文介绍的3A-VLA模型据称可零样本迁移至《无畏契约》、CS2、GTA V、《艾尔登法环》等多款游戏
  * 腾讯2026游戏创作大赛AI赛道收到360份作品，同比增长350%；配套黑客松吸引508所高校、近7000名学生参与
* **背景与起因（为什么会发生）：**
  * 该论坛是腾讯游戏学堂「初光·AI游戏夜话」系列的延续，与腾讯2026游戏创作大赛AI赛道相配套，是腾讯GIGA、GNPC、ARC Lab、混元3D等多条游戏AI研发线多年持续投入后首次系统性对外公开具体性能数据
* **结果与进展（已经产生了什么结果）：**
  * 多项此前未公开的内部基准测试结果首次披露（如GNPC准确率/延迟改善数据、GIGA智能体战术行为）
  * 现场发言者提醒，约98%的AI生成内容难获流量，AI能力本身不等于产品成功

（说明：第一部分经广泛检索（含三支子代理分头检索西方/中国厂商及24小时快讯、以及本会话另行补充的十余次定向检索）后，严格验证通过且在过去7天窗口内、未与此前运行重复的深度报道仅找到以上4条，低于5条的目标下限；这是因为过去两周的每日追踪已高强度覆盖了本窗口内大多数西方与中国游戏+AI事件，未发现更多可验证的新事件。）

### 第二部分：游戏与 AI 综合简讯（至少 20 条）

## 【更新】Steam"AI游戏泛滥"最新数据：11月新游戏数暴增至5820款，近三成标注使用AI
* **日期：** 2026-12-02
* **来源链接：** https://kotaku.com/steams-ai-slop-problem-is-up-500-percent-even-if-nobodys-playing-2001002633
* **概要（三句话以内，仅客观事实）：** Kotaku援引SteamDB、GamesRadar及分析机构Alinea Analytics的数据报道，2026年11月Steam新上架游戏达5820款，较2025年同期的2153款近乎翻三倍，2026年至今已有12573款游戏标注使用了AI（2024年为2217款、2025年为4676款）。上月上线的11127款游戏/演示/DLC中，Alinea Analytics数据显示约仅17%（1925款）同时在线人数超过10人。该报道紧随Valve于12月1日宣布取消原定2027年2月的Steam Next Fest（因AI游戏提交量激增导致审核积压）之后发布，提供了支撑该决定的最新量化数据。

## Krafton拟投资527亿韩元（约3.98亿美元）自建AI数据中心，设立全资子公司Krafton Grid
* **日期：** 2026-12-01
* **来源链接：** https://www.koreatimes.co.kr/business/companies/20261201/pubg-developer-krafton-bets-3976-mil-to-build-own-ai-data-center
* **概要（三句话以内，仅客观事实）：** PUBG发行商Krafton宣布投资527亿韩元（约3.976亿美元）用于AI基础设施建设，其中250亿韩元用于设立全资子公司Krafton Grid、277亿韩元用于采购GPU，Krafton Grid将统一负责AI数据中心的设施管理、运营与安全。该投资是Krafton 2025年10月宣布的"AI优先"战略的延续，须依法向韩国公平交易委员会报备。Krafton CEO金昌汉表示，此举将以"稳定且具成本效益的方式"确保扩张AI业务所需的计算基础设施。

## 行业观察：AI从"可选工具"变为游戏业"研运基础设施"，三七互娱、巨人网络、恺英网络最新AI投入数据曝光
* **日期：** 2026-12-01
* **来源链接：** https://wap.stockstar.com/detail/IG2026120100020394
* **概要（三句话以内，仅客观事实）：** 一篇引用多家券商研报与协会调研数据的行业分析文章披露，中国音像与数字出版协会调研显示国内游戏研发环节AI普及率达86.36%，美术设计环节普及率超84%；三七互娱2026年半年报显示其2D美术资产超80%经AI辅助，巨人网络前三季度营收66.85亿元（+98.45%），恺英网络前三季度营收72.58亿元（+78.11%）。文章指出截至发稿尚无一款中国AI原生游戏达到"原神级"独立爆款规模，现有收益主要来自既有产品叠加AI功能带来的效率提升。

## 游族网络三季度由盈转亏：42.25亿元GPU采购合同叠加AI转型投入拖累单季利润
* **日期：** 2026-12-02
* **来源链接：** https://stock.10jqka.com.cn/20261202/c682428592.shtml
* **概要（三句话以内，仅客观事实）：** 中国游戏发行商游族网络第三季度营收3.66亿元（同比增长10.75%），但单季归母净利润亏损1.11亿元（同比下滑522.46%）；市场普遍将其解读为公司11月3日签订的一笔42.25亿元GPU采购合同及AI转型投入带来的短期代价。公司上半年海外收入占比创历史新高达72.08%，并允许员工发起内部AI创业项目、保留项目首年全部净利润。

## 【更新】AI互动影游《京门之下》今日正式登陆Steam发售，此前已于12月1日定档公告
* **日期：** 2026-12-04
* **来源链接：** https://www.gameres.com/901203790.html
* **概要（三句话以内，仅客观事实）：** 杭州瀚文元境科技旗下AI互动影游《京门之下》于12月4日正式在Steam发售，定价29.9元（开售前14天享8折优惠23.9元）。此前12月1日的报道仅公布了"定档12月4日"的消息，本次发售新增了具体分支结构（100多个分支节点、20种结局）与玩法细节（水墨风格场景取证、口供交叉比对、限时QTE）。截至发稿游戏刚上线，尚无销量或Steam评价数据。

（说明：第二部分经同样广泛检索后，严格验证通过且在过去7天窗口内、未与此前运行重复的简讯仅找到以上5条，远低于20条的目标下限，原因与第一部分相同——本窗口内的游戏+AI新闻已被此前每日运行高强度覆盖，诚实检索后未能找到更多可验证的新发行信源。未放宽验证标准、未虚构或拼凑条目以凑数。）

### 第三部分：24 小时游戏与投资快讯（目标至少 10 条；不限 AI 主题）

* **Activision揭晓新工作室Methodical Games，将主导下一部《光环》游戏开发**（2026-12-03）— 动视/微软宣布，下一部《光环》游戏的开发将由新曝光的工作室Methodical Games主导，而非仅由343 Industries/Halo Studios负责。 https://www.videogameschronicle.com/news/activision-reveals-new-studio-to-lead-next-halo-game/
* **分析：上月Steam新发行游戏中83%未能达到10名同时在线玩家**（2026-12-03）— 一项针对Steam新发行游戏的分析发现，上月上线的游戏中有83%从未达到10名同时在线玩家，凸显平台持续存在的市场饱和与可发现性问题。 https://www.videogameschronicle.com/news/83-of-steam-games-released-last-month-failed-to-hit-10-concurrent-players-analysis-finds/
* **索尼六周内第四次更新PS5固件，持续打击解锁破解**（2026-12-03）— 索尼发布新一轮PS5系统软件更新，这是六周内的第四次，旨在封堵近期流传的解锁破解与漏洞利用方法。 https://www.videogameschronicle.com/news/sony-updates-ps5-firmware-for-the-fourth-time-in-six-weeks-as-it-continues-to-fight-jailbreaks/
* **《异形三部曲：决定版》公布，登陆PS5、Xbox Series、Switch 2等多平台**（2026-12-03）— Nightdive Studios宣布将1996年PS1射击游戏《异形三部曲》重制为《异形三部曲：决定版》，2027年登陆当代及上代主机与PC，保留全部30个原版关卡。 https://www.gematsu.com/2026/12/alien-trilogy-definitive-edition-announced-for-ps5-xbox-series-switch-2-ps4-xbox-one-switch-and-pc
* **《Dispatch》第二季正式公布**（2026-12-04）— AdHoc Studio确认其互动剧集《Dispatch》第二季已在开发中，承接第一季发布后的后续内容。 https://www.gematsu.com/2026/12/dispatch-season-2-announced
* **《监狱建筑师2》定档2027年春季发售**（2026-12-03）— 监狱管理模拟游戏续作《监狱建筑师2》公布了2027年春季的发售窗口。 https://www.gematsu.com/2026/12/prison-architect-2-launches-in-spring-2027
* **仅5家游戏企业回应欧盟《数字公平法案》意见征集**（2026-12-04）— 欧盟《数字公平法案》针对数字市场消费者保护规则的公众意见征集中，仅有5家游戏企业提交了回应，游戏行业参与度明显偏低，而该政策可能直接影响该行业。 https://www.pocketgamer.biz/just-five-games-developers-and-publishers-responded-to-the-digital-fairness-act-consultation/
* **米哈游旗下HoYoverse《Petit Planet》全球上线**（2026-12-04）— HoYoverse将新作《Petit Planet》在全球范围正式发行，进一步扩充其现有长线运营产品之外的手游产品线。 https://www.pocketgamer.biz/hoyoverse-launches-petit-planet-worldwide/
* **苹果公布2026年App Store年度大奖获奖名单**（2026-12-04）— 苹果公布了2026年App Store年度大奖的获奖应用与游戏名单，此前已于11月公布过入围名单。 https://www.pocketgamer.biz/apple-reveals-winners-of-the-2026-app-store-awards/
* **《2026年中国电子竞技产业报告》发布：实际销售收入300.61亿元，用户规模近5亿**（2026-12-04）— 一份行业报告显示，2026年中国电子竞技产业实际销售收入达300.61亿元人民币，用户规模接近5亿人。 https://www.ithome.com/1/036/924.htm
* **itch.io宣布接手独立游戏新品节活动，明确禁止批量提交低质AI作品**（2026-12-04）— 独立游戏分发平台itch.io宣布接手运营一项独立游戏新品节活动，并规定禁止开发者批量提交低质量的AI生成作品参赛。 https://www.ithome.com/1/036/891.htm
* **据报道《GTA6》累计收入已超50亿美元，PS5平台贡献超七成**（2026-12-04）— 据报道，《GTA6》累计收入已突破50亿美元，其中PS5平台贡献了超过七成的收入份额，为该游戏发售以来披露的最新营收里程碑。 https://www.ithome.com/1/036/686.htm
* **《旅行青蛙》中国版官宣不关服，三个月停运风波落幕**（2026-12-04）— 《旅行青蛙》中国版官方宣布游戏将继续运营，距此前公告的停服日期仅剩4天，全平台下载、新用户注册及充值功能同步恢复。 https://www.youxituoluo.com/535117.html
