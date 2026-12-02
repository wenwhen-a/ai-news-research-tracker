### 第一部分：游戏前沿技术与 AI（深度报道，至少 5 条）

## 《龙之信条2：黑暗觉者》Switch 2移植专访：随从(Pawn)AI决策与生物AI行为树全解析
* **日期：** 2026-12-01
* **来源链接：** https://80.lv/articles/dragon-s-dogma-2-devs-on-switch-2-optimization-and-expanding-the-world-for-dark-arisen/
* **核心事实（发生了什么）：**
  * Capcom《龙之信条2：黑暗觉者》导演木下建人与制作人大山直人接受80.lv采访，详细介绍随从(Pawn)新增主动行为：在危险时为玩家格挡攻击、在攀爬巨型怪物时抓住玩家的手将其托举上去。
  * 随从的AI决策依据职业(Vocation)、性格倾向(Inclination)和专精(Specialization)等特质动态变化，例如同一情况下有的随从选择击晕怪物而非为主角格挡；在诺根地区的暴风雪天气中，特定随从能够主动带领队伍前往安全营地躲避。
  * 怪物AI制作流程为：概念设计与参考资料→占位模型→骨骼绑定→动画/特效/音效→引擎实现→调整碰撞箱、攻击范围、AI行为树与地形碰撞→反复playtest，以诺根巨人为例，其"拔剑"机制是开发后期才加入的。
  * RE Engine复用本篇游戏的基础工具制作了超过1000个NPC、地形、地下城与建筑，并新增暴风雪可视度、随运动变化的雪地形变与堆积、局部风力影响移动等系统。
  * Switch 2版最大性能瓶颈是自主行动的随从、NPC与怪物带来的CPU负载，团队通过逐一分析高负载区域进行大量小幅优化，没有单一的"一招解决"方案；CPU负载降低后GPU瓶颈又显现，需按平台分别调整渲染设置。
  * Switch 2版首次在Capcom游戏中加入AMD FSR 3帧生成技术，玩家可在60帧流畅模式与画质优先模式之间选择。
* **背景与起因（为什么会发生）：**
  * 随从(Pawn)系统是《龙之信条》系列标志性的NPC AI设计，强调队友基于规则与特质的自主判断，而非纯脚本化行为；相比多数以脚本驱动叙事为主的游戏，《龙之信条2》开放世界中存在大量同时进行自主AI运算的随从、NPC与怪物，这使其成为考察NPC AI在受限硬件（Switch 2）上性能开销的典型案例。
  * Capcom在移植过程中借鉴了同样基于RE Engine开发的《PRAGMATA》与《生化危机9：安魂曲》的优化经验。
* **结果与进展（已经产生了什么结果）：**
  * 通过持续性能画像分析与大量局部优化而非单一修复，团队成功将原本由AI角色引发的CPU瓶颈降至可控水平；随从AI行为变得更具情境感知能力，例如恶劣天气下的路径规划、基于角色特质的战斗决策分化，以及新增的协助类动作。
  * Switch 2版本凭借FSR 3帧生成技术实现了帧率与画质的可调节平衡，这是Capcom首次在自家游戏中采用该AI帧生成技术。

说明：经三轮独立检索（西方/官方渠道、中国与亚洲厂商、以及最终一轮专门针对深度报道的补充检索）并逐条与过去14天`state/news_previous_items.json`核对去重后，第一部分仅找到以上1条真正符合条件、过去7天内且未与此前简报重复的深度新闻（低于5条目标）。多条候选线索——腾讯ACE跨区域安全协作备忘录（与11月26日已报道的"腾讯ACE联合快手、金山等20余家企业发布AI时代游戏攻防实践"为同一事件）、网易/叠纸《无限暖暖》3.0 Arm NSS神经超采样（与11月27日已报道的"叠纸游戏《无限暖暖》3.0接入Arm神经超采样技术"为同一事件）、中国游戏大厂AI漫剧布局报道（与11月27日已报道的"中国大型游戏发行商加码投入AI漫剧，中小团队被挤出市场"为同一现象）——经核实均为此前简报已覆盖的事件，仅因独立检索得到不同标题/角度而一度被误判为新项，故予以剔除。本周期游戏+AI深度新闻本身供给有限。

### 第二部分：游戏与 AI 综合简讯（至少 20 条）

## 【更新】Unity官方发布Unity Spark新手指南，AI游戏创作工具进入邀请制封闭测试阶段
* **日期：** 2026-12-02
* **来源链接：** https://unity.com/blog/how-to-use-unity-spark
* **概要（三句话以内，仅客观事实）：** 此前已公布的浏览器端AI游戏创作工具Unity Spark，于12月2日由Unity官方博客发布完整新手指南：用户通过聊天描述想做的游戏，AI代理会从Unity Asset Store调取或现场生成素材搭建场景，并支持多人协作编辑与一键发布到Unity Play/Playground。该工具目前仅限受邀的部分地区18岁以上创作者参与封闭测试。

## 古风AI互动影游《京门之下》定档12月4日登陆Steam
* **日期：** 2026-12-01
* **来源链接：** https://www.gameres.com/901203757.html
* **概要（三句话以内，仅客观事实）：** 杭州瀚文元境科技开发的古风探案AI互动影游《京门之下》（改编自橙光经典作品）定档12月4日登陆Steam，玩家扮演衙门书吏谢宁调查多年悬案。游戏基于该公司自研VIAVIA互动影游编辑器制作，支持证据拼接、QTE战斗、剧情分支与隐藏结局等玩法。

## Supercell CEO谈AI：小团队也能做出更好游戏，但AI复刻品体验只有八成
* **日期：** 2026-11-30
* **来源链接：** https://mobilegamer.biz/supercell-boss-ilkka-paananen-on-ai-hitmaking-community-backlash-and-thinking-differently-about-failures/
* **概要（三句话以内，仅客观事实）：** Supercell CEO伊尔卡·帕纳宁在采访中表示，AI将改变游戏制作方式，使更小团队能做出更好的游戏并减少繁琐流程，但他认为AI目前仍不具备人类的"品味"。他指出AI复刻的游戏大约只能还原原作八成的体验，玩家最终仍会偏好人类创作的完整版本。

## GameMaker采纳Godot引擎AI贡献准则，限制AI生成代码与自动化提交
* **日期：** 2026-12-02
* **来源链接：** https://www.gamesindustry.biz/gamemaker-adopts-godot-engine-projects-ai-contribution-guidelines-to-protect-the-ongoing-stability-and-maintainability-of-its-engine
* **概要（三句话以内，仅客观事实）：** 游戏引擎GameMaker宣布在向外部贡献者开放更多源代码之际，采纳Godot引擎项目的AI贡献准则。新规禁止AI生成文本用于人际交流、禁止自治AI代理自动提交拉取请求，并限制AI生成的代码、图像和音频内容，官方表示目标是确保每次改动都有人类把关。

## AI操作系统公司IrisGo为宏碁掌机加入游戏内语音助手
* **日期：** 2026-12-01
* **来源链接：** https://gamesbeat.com/irisgo-brings-in-game-ai-assistance-to-acers-handheld-gaming-devices/
* **概要（三句话以内，仅客观事实）：** AI操作系统公司IrisGo宣布其技术将整合进宏碁掌机Predator Atlas 8与Atlas 7，玩家游戏中可通过专属按键唤起语音助手截图、查看性能数据或调节音量而无需退出游戏。官方表示针对具体游戏内容提供实时攻略提示等更进阶的AI功能尚未在首发版本中提供。

## 游戏公司Entity CEO：AI正推动网页游戏分发模式迎来转折点
* **日期：** 2026-11-30
* **来源链接：** https://gamesbeat.com/entity-ceo-richard-barnwell-says-web-gaming-is-reaching-a-tipping-point-as-ai-reshapes-distribution/
* **概要（三句话以内，仅客观事实）：** 游戏公司Entity的CEO理查德·巴恩韦尔认为，网页技术与AI开发工具的进步让高品质PC游戏可直接在浏览器中运行，有望帮助发行商绕开平台分成直接触达玩家。他同时警告，AI辅助的逆向工程可能让下载版游戏更容易被破解并免费传播，这一问题难以单靠法律手段解决。

## 休闲游戏公司Arkadium用上百款游戏打造"认知能力排行榜"评测AI模型
* **日期：** 2026-11-30
* **来源链接：** https://gamesbeat.com/using-wwe-to-evaluate-how-good-ai-models-are-at-human-reasoning-arkadiums-kenny-rosenblatt/
* **概要（三句话以内，仅客观事实）：** 休闲游戏公司Arkadium的CEO肯尼·罗森布拉特介绍，公司利用旗下上百款休闲游戏从七个认知维度测试AI模型能力并发布"认知能力排行榜"，还举办了AI模型互相对战的WWE主题测试。结果显示AI在物理、空间与策略推理方面仍明显落后于人类。

说明：经多轮检索（西方/官方渠道、中国与亚洲厂商、商业与投资角度）并逐条与过去14天已发布简报核对去重后，第二部分仅找到以上7条符合条件且未与此前报道重复的简讯（低于20条目标）。多条候选线索（NVIDIA GeForce驱动更新《流放之路2》DLSS支持、EA Sports FC 27 John Motson AI解说争议、Ludo.ai地砖生成器、前微软战略师Kate Edwards访谈、投资人Alex Xu访谈、育碧"不使用生成式AI须说理由"报道、腾讯游戏创作大赛AI赛道获奖结果）经核实均与近14日已发布简报报道同一事件（部分为同一篇文章在不同候选检索中被重复发现），故予以剔除。本周期游戏+AI简讯供给同样有限。

### 第三部分：24 小时游戏与投资快讯（目标至少 10 条；不限 AI 主题）

* **微软为旗下Arkane里昂工作室寻得买家，据报道买家并非育碧**（2026-12-02）— 据The Verge报道，微软已为旗下Arkane里昂工作室找到买家（身份未公开，但非育碧），交易若达成将使工作室获得资源完成《Blade》并登陆Xbox Game Pass，微软需先与法国员工工会完成磋商程序。 https://gameworldobserver.com/2026/12/02/report-a-buyer-has-been-found-for-arkane-lyon-and-its-not-ubisoft
* **社交赌场游戏商SciPlay任命Matt Labbat为新任CEO**（2026-12-02）— 社交赌场游戏公司SciPlay宣布Matt Labbat出任执行副总裁兼CEO，他此前任职于Aristocrat旗下移动游戏部门Product Madness，任内带领该部门营收从约4亿美元增长至超10亿美元。 https://www.pocketgamer.biz/sciplay-names-matt-labbat-executive-vice-president-and-ceo/
* **Roblox开启Chrome浏览器免下载玩游戏公测**（2026-12-02）— Roblox上线公测功能，用户可在桌面及Android端的Chrome浏览器中点击链接直接玩游戏，无需下载App，公司表示未来数月将支持更多浏览器。 https://www.pocketgamer.biz/roblox-begins-public-beta-for-browser-based-game-access-on-chrome/
* **Crunchyroll旗下手游《街头霸王：对决》将于2027年3月停服**（2026-12-02）— Crunchyroll Games运营的手游《街头霸王：对决》宣布将于2027年3月1日正式停服，内购和新账号注册将于2026年12月22日提前关闭，官方未说明具体停运原因。 https://www.pocketgamer.biz/street-fighter-duel-to-end-service-in-march-2027/
* **Meta将应用内购买价值优化窗口从7天延长至28天**（2026-12-02）— Meta宣布广告主可将应用内购买价值优化窗口从7天延长至28天（原7天选项仍保留），据报道休闲游戏厂商Playrix测试显示新窗口下购买量提升约60%、单次购买成本降低约38%。 https://www.pocketgamer.biz/meta-extends-in-app-purchase-value-optimisation-window-to-28-days/
* **Google Play与Unity联合培训500名非洲游戏开发者**（2026-12-01）— Google Play与Unity联合GameUp Academy项目，为尼日利亚、肯尼亚和南非共500名新人游戏开发者提供免费的五个月Unity培训并颁发认证，报名将于2026年12月13日截止，培训于2027年1月15日开始。 https://www.pocketgamer.biz/google-play-and-unity-partner-to-train-500-african-game-developers-via-gameup-academy/
* **动视公布《使命召唤：现代战争4》第1赛季"重装上线"更新**（2026-12-01）— 动视宣布《使命召唤：现代战争4》第1赛季"重装上线"更新将于12月2日太平洋时间上午9点全平台上线，新增Ministry与Overflow地图、"反击"模式、"特种兵"模式回归，以及《战区》节日限时活动内容。 https://gamesbeat.com/activision-unveils-call-of-duty-modern-warfare-4-season-1-reloaded/
* **生存建造游戏《Enshrouded》公布2027年路线图，将登陆Xbox**（2026-12-01）— 开发商Keen Games公布《Enshrouded》2027年路线图，计划上半年推出免费创造模式、下半年加入免费坐骑系统，并于明年春季登陆Xbox Series X|S，此外还将推出付费外观包及更大型内容扩展。 https://gamesbeat.com/enshrouded-roadmap-sets-out-creative-mode-mounts-and-xbox-launch-for-2027/
* **DreamHack公布2027年全球巡回赛程，美西安纳海姆回归、奥兰多首秀**（2026-12-01）— 电竞游戏嘉年华DreamHack公布2027年四站巡回赛程（伯明翰、安纳海姆、斯德哥尔摩、奥兰多），其中安纳海姆站是该品牌自2023年以来首次重返美国西海岸，奥兰多站则取代原亚特兰大站成为新的东海岸站点。 https://gamesbeat.com/dreamhack-announces-2027-global-tour-anaheim-returns-and-orlando-debuts/
* **Fortnite手游孵化器Chartis向第二期创作者注资25万美元**（2026-12-01）— 专注移动端Fortnite创作者的孵化器Chartis宣布向第二期入选团队投入共25万美元资金，每款游戏可按里程碑分阶段获得最高5万美元，创作者保留岛屿内容及知识产权。 https://gamesbeat.com/chartis-will-back-creators-in-2nd-cohort-of-fortnite-mobile-game-incubator-with-250k-in-funding/
* **Skillprint与PlayVS扩大合作，助力学生电竞选手对接大学机会**（2026-12-01）— 游戏化人才评估公司Skillprint与北美学生电竞平台PlayVS扩大合作，旨在帮助学生电竞选手发现自身认知优势并对接大学机会，双方将先在PlayVS的Super Coaches社群试点。 https://gamesbeat.com/skillprint-and-playvs-partner-to-help-student-esports-players-discover-college-opportunities-through-gaming/
* **Rovio将《愤怒的小鸟》拓展至Fortnite、Roblox与Nex Playground**（2026-12-02）— Rovio宣布将《愤怒的小鸟》IP拓展至多个平台：12月16日Fortnite上线《Angry Birds: Egg Wars》，Roblox推出《Angry Birds Tower Defense》，Nex Playground推出《Angry Birds: Once Upon a Slingshot》，此举配合电影《愤怒的小鸟3》12月23日院线上映进行造势。 https://gamesbeat.com/angry-birds-enters-new-era-with-fortnite-roblox-and-nex-playground-games/
* **Coinbase谈电竞国际增长机遇，与Riot Games赞助合作延续至2027年**（2026-12-02）— 加密货币交易所Coinbase表示电竞是其触达亚洲等地快速增长用户群的重要渠道，其与拳头游戏(Riot Games)的赞助合作将持续至2027年，此前双方在《英雄联盟》全球总决赛期间举办的Mundo Dodgeball赛事吸引约1800人报名参与。 https://gamesbeat.com/why-coinbase-sees-esports-as-an-international-growth-opportunity/

说明：另有1条候选（Animoca/The Sandbox Studio AI原生多人游戏创作平台上线）经核对与12月1日已发布简报报道同一事件（来源链接完全相同）而剔除。本次共得13条，均为过去24小时内经核实的真实新闻，未经填充。
