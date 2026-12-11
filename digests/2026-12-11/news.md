### 第一部分：游戏前沿技术与 AI（深度报道，至少 5 条）

## Unity 6.7 LTS 正式发布，引入神经纹理压缩并铺垫 Unity 7
* **日期：** 2026-12-09
* **来源链接：** https://unity.com/blog/unity-6.7-lts-is-now-available
* **核心事实（发生了什么）：**
  * Unity 6.7 LTS 于 2026 年 12 月 9 日发布，提供两年技术支持，是 Unity 6 系列的最后一个长期支持版本
  * 新增 Neural Texture Compression（神经纹理压缩），使用训练模型以接近无损质量压缩纹理，降低运行时内存占用和下载体积
  * 新增 Unity CLI，可自动化构建流程，并让 AI 编码代理直接在 Unity 项目中工作
  * 新增 Project Auditor 视图，用于标记项目中依赖 Mono 特有行为的部分，便于迁移到 Unity 7 前排查问题
  * 新增 Surface Cache 全局光照技术，支持从高端主机到移动设备的实时间接光照，无需预烘焙
* **背景与起因（为什么会发生）：**
  * Unity 7 计划采用基于 CoreCLR 的引擎核心，预计 2027 年初发布
  * Unity 6.7 LTS 被官方定位为通往 Unity 7 最平稳的过渡版本
* **结果与进展（已经产生了什么结果）：**
  * 新项目默认启用 Fast Enter Play Mode 以加快迭代
  * 新增 Steam 构建配置文件，并支持 XREAL AURA 和 Meta VR Glasses 等平台

## NVIDIA 在 TGA 上公布《原子之心：魔方》将支持 DLSS 5 神经渲染
* **日期：** 2026-12-10
* **来源链接：** https://www.nvidia.com/en-us/geforce/news/atomic-heart-the-cube-exodus-demo-geforce-rtx-geforce-now-rtx-spark-dlss/
* **核心事实（发生了什么）：**
  * NVIDIA 于 2026 年 12 月 10 日宣布，DLSS 5（含 3D 引导神经渲染）将用于提升 Mundfish 新作《原子之心：魔方》（The CUBE）的最终画面表现，支持 GeForce RTX 50 系列、GeForce NOW 和 RTX Spark
  * 该游戏实机预告在 The Game Awards 2026 上公布，目前尚未公布具体发售日期
  * 开发商 Mundfish 还计划为该作使用 DLSS 超分辨率、动态多帧生成、光线重建以及 Reflex 降低延迟等全套 DLSS 技术
  * 免费试玩版 EXODUS Demo 已在 GeForce RTX、GeForce NOW 和 RTX Spark 上线，可通过 Steam 和 Epic Games Store 下载，仅提供 DLSS 超分辨率支持，未提及 DLSS 5 或 3D 引导神经渲染
  * 《原子之心》前传新作 EXODUS 预计 2027 年 4 月 7 日正式发售
* **背景与起因（为什么会发生）：**
  * 此前有报道称 Mundfish 对是否全面采用 DLSS 5 持观望态度，称其“非常新、非常有前景”但尚未正式承诺用于日常生产
* **结果与进展（已经产生了什么结果）：**
  * 暂无额外已验证的后续进展，具体发售日期待官方公布

## 腾讯 LightSpeed Studios 推出 AI 游戏创作与社交发布平台 Kubee
* **日期：** 2026-12-10
* **来源链接：** https://www.pocketgamer.biz/lightspeed-studios-launches-ai-powered-game-creation-platform-kubee/
* **核心事实（发生了什么）：**
  * Kubee 由腾讯 LightSpeed Studios（光速工作室群）于 2026 年 12 月 10 日发布，是集创作、发布、社交玩法于一体的 AI 游戏平台
  * 核心引擎 ForgeaX 使用 AI 辅助构建超过 100 种玩法类型的游戏，包括动作 RPG、竞速、多人竞技场和互动故事等
  * 采用基于 TypeScript 的架构，代码、场景和视觉资产均可编辑；内置自动化 playtest 与诊断功能，可在发布前检测问题
  * 游戏无需单独下载即可直接启动；若创作者开放权限，其他玩家可对已发布游戏进行二次创作（remix），修改规则或剧情分支
  * Kubee 插件可连接现有 AI 工具，辅助测试、生成标题与封面图、添加云存档与排行榜，并一键发布到 Kubee 平台
* **背景与起因（为什么会发生）：**
  * 暂无已验证的官方背景说明
* **结果与进展（已经产生了什么结果）：**
  * 目前已在桌面网页端全球上线，iOS 与 Android 客户端将在后续推出，暂未公布具体时间

## 腾讯混元 3D 发布智能拓扑模型 Hy3D PolyGen 3.0，15 秒生成美术级低模
* **日期：** 2026-12-09
* **来源链接：** https://www.ithome.com/1/039/165.htm （另见 https://technode.com/2026/12/10/tencent-launches-polygen-3-0-to-turn-images-and-detailed-models-into-game-assets/ ）
* **核心事实（发生了什么）：**
  * Hy3D PolyGen 3.0 旗舰版与快速版（flash）于 2026 年 12 月 9 日同步上线；flash 版最快 15 秒生成低模，旗舰版约 30 秒交付终版资产
  * 支持两种工作流：从单张图片生成可旋转查看的低模，或对已有高模/扫描模型进行重拓扑，可预先设定目标面数（如 3000/6000/12000/20000 等档位）
  * 几何空间精度由每轴 1024 级提升至 4096 级（4K），可用顶点位置增至 64 倍；单模型面数上限由 2 万面提升至 6 万面
  * 官方测试显示，五组案例的四边面占比平均达 88.6%，此前版本平均仅 58.7%（在有机模型上甚至低至 19.8%）
  * 生成的低模会自动拆分为可编辑部件（如将坦克拆分为车身、炮塔、履带等），已上线腾讯游戏专业资产生成平台 LAP、AI 创意智能体 Miora、影视创作平台 WorkRally、腾讯云 TokenHub 及 ADP 平台
* **背景与起因（为什么会发生）：**
  * 该模型是腾讯混元 3D 系列的最新迭代，此前该系列已发布 Hy3D 3.6（专业 3D 创作，2026 年 11 月）等版本，PolyGen 本身也在持续迭代
* **结果与进展（已经产生了什么结果）：**
  * 官方建议先用 flash 版快速生成多套方案确定方向，再用旗舰版生成可直接用于游戏引擎的终版低模资产，以提升游戏美术资产生产效率

## Epic 发布 Unreal Engine 5.9，原生整合 Claude Code、Codex 等 AI 编程代理
* **日期：** 2026-12-11
* **来源链接：** https://www.gamebusiness.jp/article/2026/12/11/29104.html
* **核心事实（发生了什么）：**
  * Epic Games 于 2026 年 12 月 11 日正式发布 Unreal Engine 5.9
  * 新增实验性的内置 Unreal MCP 服务器及 Unreal Assistant 功能，可将 Claude Code、Codex、Cursor、OpenCode 等外部 AI 编程代理直接接入编辑器，以自动执行开发任务
  * 新增实验性工具 Unreal Canvas，可用 AI 生成图像与 3D 素材
  * 提供支持 AI 代理自动化的 MetaHuman Animator 工作流
* **背景与起因（为什么会发生）：**
  * 暂无已验证的官方背景说明
* **结果与进展（已经产生了什么结果）：**
  * 以上功能均处于实验性阶段，Epic 暂未公布进一步的正式上线或推广计划

## Nexon 旗下《冒险岛：世界》开启 AI 创作功能“휙”国内试运营
* **日期：** 2026-12-11
* **来源链接：** https://www.inven.co.kr/webzine/news/?news=324511
* **核心事实（发生了什么）：**
  * Nexon 在首尔举办的创作者交流日上公布沙盒创作平台《冒险岛：世界》（MapleStory World）全新 AI 创作功能“휙”（Hwick）
  * 该功能于 12 月 11 日起在韩国进行约四个月的试运营
  * 无编程基础的用户可通过向 AI 团队下达指令制作游戏作品“휙플”与网络漫画“휙툰”
  * 官方计划 2027 年 4 月全球正式上线，并加入 3D 内容创作能力
* **背景与起因（为什么会发生）：**
  * 暂无已验证的官方背景说明
* **结果与进展（已经产生了什么结果）：**
  * 目前仅限韩国国内试运营阶段，全球上线与 3D 能力尚待 2027 年 4 月兑现

## 斯坦福与 Roblox 研究者公布 AI 测试工具，1.4 万倍速自动搜寻关卡漏洞
* **日期：** 2026-12-09
* **来源链接：** https://automaton-media.com/articles/newsjp/20261209-483610/
* **核心事实（发生了什么）：**
  * 斯坦福大学与 Roblox 研究者在 SIGGRAPH Asia 2026 发表论文，提出名为“Go-Explore Policy-Selection”的 AI 测试方法
  * 该方法可在限定检查点、禁区、跳跃与时间等规则下，以约 1.4 万倍于真人游玩的速度大规模并行搜索 3D 障碍关卡中的意外穿关路径与设计漏洞
  * 10 秒内即可完成相当于约 39 小时的游玩量
* **背景与起因（为什么会发生）：**
  * 暂无已验证的官方背景说明
* **结果与进展（已经产生了什么结果）：**
  * 该方法已帮助设计者发现并修复多处关卡漏洞

## 【更新】AMD 下一代 FSR Diamond 技术曝光，或对标 NVIDIA DLSS 5 神经渲染
* **日期：** 2026-12-07
* **来源链接：** https://www.tomshardware.com/pc-components/gpus/amds-upcoming-fsr-diamond-might-compete-with-dlss-5-amd-wants-to-give-gamers-affordable-photorealism-potentially-offering-neural-rendering-to-older-gpus
* **核心事实（发生了什么）：**
  * 本次为新进展：此前（12 月 4 日）AMD 高管已证实正研发神经渲染技术以对标 NVIDIA DLSS 5；据 Tom's Hardware 报道，这项技术现被曝代号为“FSR Diamond”
  * 该技术旨在为包括较旧 GPU 带来更具性价比的照片级真实感画面，被视为对标 NVIDIA DLSS 5 的新一代 AI 渲染方案
* **背景与起因（为什么会发生）：**
  * AMD 此前已公开承诺将 FSR 持续向老款显卡扩展，此次曝光的“FSR Diamond”代号是该承诺的具体化细节
* **结果与进展（已经产生了什么结果）：**
  * 截至发稿，AMD 官方尚未就“FSR Diamond”这一代号本身发表正式声明，细节以报道为准

### 第二部分：游戏与 AI 综合简讯（至少 20 条）

## NVIDIA Reflex 2 Frame Warp 技术正式登陆《THE FINALS》，延迟最高降低 74%
* **日期：** 2026-12-09
* **来源链接：** https://www.nvidia.com/en-us/geforce/news/reflex-2-frame-warp-available-now-in-the-finals/
* **概要（三句话以内，仅客观事实）：** NVIDIA 于 12 月 9 日宣布，其基于 AI 预测补帧算法的 Reflex 2 Frame Warp 延迟优化技术已正式在竞技射击游戏《THE FINALS》中上线。在 RTX 5070、4K 画质测试下，该技术可将 PC 延迟从 50 毫秒降至 13 毫秒，降幅最高达 74%。该技术支持全系列 GeForce RTX 显卡及 RTX Spark 平台，NVIDIA 表示后续将推出 SDK 供其他工作室接入。

## 字节跳动宣布组织架构调整，CEO 梁汝波兼任大模型部门负责人
* **日期：** 2026-12-08
* **来源链接：** https://www.ithome.com/1/038/841.htm
* **概要（三句话以内，仅客观事实）：** 字节跳动于 12 月 8 日宣布新一轮组织架构调整，CEO 梁汝波将直接兼任大模型（Seed Model）部门负责人。此次调整同时推动抖音、今日头条等信息平台业务的产品与技术职能整合，官方表示意在提升“计算换智能”的效率。

## 【更新】HoYoverse《小小星球》AI 聊天 NPC 引发玩家争议
* **日期：** 2026-12-07
* **来源链接：** https://massivelyop.com/2026/12/07/petit-planets-use-of-an-ai-chatbot-for-its-npc-conversations-gets-tested-by-players/
* **概要（三句话以内，仅客观事实）：** 本次为新进展：HoYoverse 旗下治愈系星球生活模拟游戏《小小星球》（Petit Planet）已于 12 月 4 日全球上线，而上线后游戏中接入的大语言模型驱动 AI 聊天 NPC“商人 Nalo”引发了玩家对 AI 使用的争议。该功能默认开启，但玩家可自由关闭。

## PlayStation Studios 技术高管警告游戏预算“膨胀”已变得危险，称 AI 是解决方案
* **日期：** 2026-12-10
* **来源链接：** https://www.pcgamer.com/software/ai/playstation-studios-cto-warns-that-ballooning-game-budgets-are-becoming-dangerous-for-the-industry/
* **概要（三句话以内，仅客观事实）：** PlayStation Studios 技术高管 Luis Villegas 公开表示，3A 游戏预算持续膨胀已对行业构成“危险”，部分工作室因此重新评估项目规模。他表示 AI 是应对这一问题的真正解决方案。

## Com2uS Platform 旗下 AI 游戏后端 Hive Axyl 新增 HTML5 网页游戏支持
* **日期：** 2026-12-09
* **来源链接：** https://biz.heraldcorp.com/article/10964295
* **概要（三句话以内，仅客观事实）：** Com2uS Platform 宣布将其 AI 游戏后端服务 Hive Axyl 的支持范围扩展至 HTML5 网页游戏。开发者可通过 ChatGPT 插件以自然语言添加登录、支付、礼券与数据分析等功能。该公司计划将服务对象从移动端与 PC 开发者拓展至借助 AI 开发游戏的个人开发者与独立团队。

## Krafton 论文入选 NeurIPS 2026 主赛道 9 篇，技术支撑小语言模型 Raon-1 nano
* **日期：** 2026-12-07
* **来源链接：** https://biz.heraldcorp.com/article/10960944
* **概要（三句话以内，仅客观事实）：** Krafton 宣布 9 篇论文入选 NeurIPS 2026 主赛道，为该公司历史最高纪录，其中 1 篇获口头报告资格。该口头报告论文提出的专家混合模型剪枝蒸馏技术，已被用于今年 11 月发布的 31 亿参数小语言模型 Raon-1 nano，使其初始训练所需算力较从零训练降低约 40%。

## MaliyoCon 2 在拉各斯开幕，聚焦 AI 与非洲游戏产业发展
* **日期：** 2026-12-10
* **来源链接：** https://www.pocketgamer.biz/maliyocon-2-kicks-off-in-lagos-with-ai-and-gaming-focus/
* **概要（三句话以内，仅客观事实）：** 尼日利亚 Maliyo Games 主办的第二届 MaliyoCon 在拉各斯开幕，为期三天，主题为“AI 与非洲游戏产业”。活动旨在帮助非洲工作室借助 AI 打造具全球竞争力的 IP 并争取国际发行与授权合作，包含投资人对接环节 MaliyoVest 与公众游戏文化节 MaliyoFest，Google、Supercell 等为赞助方。

## 风投人士 Mike Fischer：资本匮乏地区的小型工作室将借 AI 胜出
* **日期：** 2026-12-11
* **来源链接：** https://www.pocketgamer.biz/small-studios-in-undercapitalised-regions-will-win-with-ai-says-firstpoint-vcs-mike-fischer/
* **概要（三句话以内，仅客观事实）：** Firstpoint VC 普通合伙人、前 Square Enix 美国 CEO Mike Fischer 在采访中表示，AI 让资本不足但人才充足地区（如尼日利亚）的小团队能以五人规模完成过去近百人的工作量。他强调 AI 能提速却不保证品质，呼吁开发者避免一味扎堆做容易实现的聊天机器人类角色。

## 约旦两家工作室分享游戏开发中使用 AI 的经验与教训
* **日期：** 2026-12-11
* **来源链接：** https://www.pocketgamer.biz/golden-lynx-maysalward-ai-value-pgc-jordan/
* **概要（三句话以内，仅客观事实）：** 在约旦 Pocket Gamer Connects 活动上，Golden Lynx 与 Maysalward 两家工作室分享了各自应用 AI 的经验。Maysalward 表示将约 25% 的工作交给 AI 处理测试、修复 Bug 等重复性任务，但坚持由人主导游戏设计。两家工作室均强调从业经验须先于提示词技巧，AI 无法独立完成一款完整游戏。

## 《雨中世界》开发者谴责针对周边画师的 AI“猎巫”式网络骚扰
* **日期：** 2026-12-10
* **来源链接：** https://kotaku.com/rain-world-dev-fans-falsely-accused-merch-artist-ai-out-2001007055
* **概要（三句话以内，仅客观事实）：** 《雨中世界》（Rain World）周边商品画师被部分玩家误指使用 AI 作画，进而遭受网络骚扰。游戏开发方与发行商公开为画师澄清、谴责这一“猎巫”式指控。

## 《世嘉嘎嘎》制作人冈野哲全面使用生成式 AI 制作新作《緋修羅》
* **日期：** 2026-12-08
* **来源链接：** https://www.gamebusiness.jp/article/2026/12/08/29052.html
* **概要（三句话以内，仅客观事实）：** 前世嘉创作者冈野哲（笔名“ゾルゲ市蔵”）在采访中介绍，其新作 2D 清版射击游戏《緋修羅 HIJURA SCARLET GEAR》大量运用生成式 AI、历时约半年完成，并选择公开使用 AI 而非隐瞒。他认为 AI 产出止步于“及格线”，创作者须自行把关创意方向与独特性，方能避免作品同质化。

## 中国游戏孵化器涌入 AI 创业者，Token 成本成最大门槛
* **日期：** 2026-12-09
* **来源链接：** http://www.chuapp.com/article/291822.html
* **概要（三句话以内，仅客观事实）：** 触乐报道称，受 AI 浪潮推动，北京、上海等地游戏孵化器吸引更多学生与独立开发者入驻，部分孵化器已与腾讯 NExT Studios 衍生团队合作举办创作赛事。文章指出 AI 生产力带来机会的同时，token 调用成本、团队组建与原型同质化仍是初创团队面临的主要挑战。

## 红杉投资的 Astrocade 完成 6000 万美元 B-1 轮融资，押注 AI 生成游戏
* **日期：** 2026-12-09
* **来源链接：** https://techcrunch.com/2026/12/09/sequoia-backed-astrocade-bets-ai-generated-games-can-hook-you-but-roblox-and-google-are-building-rivals/ （另见 https://dealroom.co/news/180454-astrocade-raises-60m-series-b-as-roblox-google-enter-its-turf/ ）
* **概要（三句话以内，仅客观事实）：** AI 游戏创作平台 Astrocade 完成 6000 万美元 B-1 轮融资，由红杉资本参与投资，据报道其平台月活跃用户已达约 1500 万。TechCrunch 报道指出，该公司正与 Roblox Build、Google Pillowfort 等同类 AI 游戏创作平台形成竞争。

## Unity 分享案例：员工用 AI 工具 Spark 为妻子做维京主题游戏表达思念
* **日期：** 2026-12-08
* **来源链接：** https://unity.com/blog/egor-viking-game-unity-spark
* **概要（三句话以内，仅客观事实）：** Unity 在官方博客分享员工 Egor 的故事：他在出差期间使用 AI 游戏创作工具 Unity Spark，制作了以妻子为原型的维京主题游戏《Nordkvinden》并在完成后立即发送给妻子，以表达思念。Unity 以此案例展示 Spark 快速产出个性化小型游戏的应用场景。

## 开发者用 Claude AI 将 1998 年老游戏机器码翻译为 C 语言，完成开源移植
* **日期：** 2026-12-10
* **来源链接：** https://www.ithome.com/1/039/749.htm
* **概要（三句话以内，仅客观事实）：** 一名开发者使用 Claude AI 将 1998 年发布的赛车游戏《极品飞车 III》（Need for Speed III）的 x86 机器码翻译为 C 语言代码。该工作最终完成了这款老游戏的开源移植。

## 《勇者斗恶龙》之父堀井雄二谈 AI 时代创作：灵感仍需由人提出
* **日期：** 2026-12-04
* **来源链接：** https://game.watch.impress.co.jp/docs/kikaku/2161852.html
* **概要（三句话以内，仅客观事实）：** 《勇者斗恶龙》系列创作者堀井雄二在采访中谈及 AI 时代的游戏创作，提及由 Gemini 驱动的伙伴角色“Oshaberi Slime”（会说话的史莱姆）。他表示即便借助 AI 工具，创意与灵感仍需由人类提出。

## AI 在《杀戮尖塔 2》苦修 10 难度斩获 99.8% 胜率，主打“强化防御”打法
* **日期：** 2026-12-09
* **来源链接：** https://automaton-media.com/articles/newsjp/20261209-483584/
* **概要（三句话以内，仅客观事实）：** 据报道，一套 AI 在卡牌爬塔游戏《杀戮尖塔 2》（Slay the Spire 2）最高的苦修（Ascension）10 难度下，取得了 99.8% 的胜率。该 AI 采用的策略以非常规的“强化防御（defend-stacking）”打法为主。

**本部分合计 17 条，低于目标的 20 条。** 在排除与过去 14 天内已发布内容属同一事件的候选项后，经过四轮独立检索与交叉验证，本次仅找到以上 17 条符合标准、未被重复报道的游戏 + AI 简讯；为避免注水或降低核实门槛，未补足剩余条数。

### 第三部分：24 小时游戏与投资快讯（目标至少 10 条；不限 AI 主题）
本部分覆盖过去 24 小时内的游戏行业动态与游戏相关投资（融资、并购、IPO、战略入股、重大财报等），不与第一、二部分及上次简报重复。

* **GTA VI 荣获 The Game Awards 2026"年度游戏"大奖**（2026-12-10）— Rockstar Games 的《GTA VI》在 The Game Awards 2026 颁奖典礼上荣获"年度游戏"（Game of the Year）大奖。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **That's No Moon 与 Smilegate 公布新作《CROSSFIRE》**（2026-12-10）— 由《内战》系列创作者组建的工作室 That's No Moon 与 Smilegate 合作，在 The Game Awards 2026 上公布基于《穿越火线》IP 打造的新作《CROSSFIRE》。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **《生化危机：维罗妮卡》重制版公布**（2026-12-10）— Capcom 在 The Game Awards 2026 上公布《生化危机：维罗妮卡》（Resident Evil: Code Veronica）重制版。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **Ghost Story Games 公布新作《Judas》最新预告**（2026-12-10）— Ken Levine 的 Ghost Story Games 在 The Game Awards 2026 上展示新作《Judas》的最新预告片。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **FromSoftware 公布《装甲核心：囚徒的守夜》**（2026-12-10）— FromSoftware 在 The Game Awards 2026 上公布新作《Armored Core: Prisoner's Vigil》。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **《古惑狼》新作《Spyro: A Realm Beyond》公布**（2026-12-10）— Toys for Bob 在 The Game Awards 2026 上公布《古惑狼》（Spyro）系列新作《Spyro: A Realm Beyond》。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **Hazelight 公布《双人成行》续作《It Takes Another Two》**（2026-12-10）— Hazelight Studios 在 The Game Awards 2026 上公布《双人成行》（It Takes Two）续作《It Takes Another Two》。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **《逆转裁判：下一章》公布**（2026-12-10）— Capcom 在 The Game Awards 2026 上公布《逆转裁判》系列新作《Ace Attorney: Next Chapter》。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **《Back 4 Blood 2》公布**（2026-12-10）— Turtle Rock Studios 在 The Game Awards 2026 上正式公布《Back 4 Blood 2》，此前该作封闭测试已在 SteamDB 现踪。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **《仙剑奇侠传 4》重制版公布**（2026-12-10）— 大宇旗下《仙剑奇侠传 4》重制版在 The Game Awards 2026 上公布。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **Cygames 公布新作《Lost Order》**（2026-12-10）— Cygames 在 The Game Awards 2026 上公布新作《Lost Order》。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
* **《女神异闻录 6》主角预告在 TGA 上曝光**（2026-12-10）— The Game Awards 2026 展示了《女神异闻录 6》（Persona 6）主角的预告片段。 https://www.gematsu.com/2026/12/the-game-awards-2026-winners
