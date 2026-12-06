### 第一部分：游戏前沿技术与 AI（深度报道，至少 5 条）

## Epic Games在《堡垒之夜》UEFN v44.00中上线AI生成工具"Unreal Canvas"，可一键生成可玩角色
* **日期：** 2026-12-05
* **来源链接：** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes
* **核心事实（发生了什么）：**
  * UEFN（Unreal Editor for Fortnite）v44.00版本于2026年12月5日全球上线，核心新功能是内嵌编辑器的AI生成工作区"Unreal Canvas"，创作者可用文字提示或参考图直接生成角色、道具与环境素材。
  * Unreal Canvas默认集成的生成模型为第三方模型：图像生成使用Google的Nano Banana 2，3D网格生成使用Tripo（VAST）的Tripo3D；创作者也可接入自己的API密钥使用其他模型，官方默认额度为"每位创作者每月生成配额"，具体数额未披露。
  * 同版本推出"自定义可玩角色"（Custom Playable Characters）功能，基于新的Fort Player Template与Cosmetic API，生成或导入的网格体会自动适配并绑定到《堡垒之夜》标准骨骼。
  * 自定义角色作为玩家主控角色的功能已"生产就绪"（production-ready）；但将自定义装扮应用于NPC守卫模板仍为"实验性"（Experimental）功能，使用该功能的创意岛屿暂无法发布。
  * 官方说明使用自定义玩家角色的岛屿，其Engagement Payout（参与度分成）资格会发生变化；同版本动画工具同步更新了Rig Mapper与CrossRig面部表情绑定自动映射工具。
* **背景与起因（为什么会发生）：**
  * Epic此前已多次表态要把生成式AI"深度集成"进Unreal Engine 6与UEFN创作流程，Unreal Canvas是这一战略在《堡垒之夜》创作者生态中的首次大规模落地，目的是让没有3D建模/绑骨技能的创作者也能自制可玩角色资产，以扩充UEFN创意岛屿的内容供给。
* **结果与进展（已经产生了什么结果）：**
  * 功能已在UEFN v44.00中全球正式上线（非测试版），自定义玩家角色功能被列为"生产就绪"，但应用于NPC的分支仍处实验阶段且无法发布；市场反馈与具体使用量尚无披露数据。

## 腾讯游戏公共技术线亮相SIGGRAPH Asia 2026：发布AI原生3DGS游戏引擎MagicLomix
* **日期：** 2026-12-04
* **来源链接：** https://news.bjd.com.cn/2026/12/04/12054761.shtml
* **核心事实（发生了什么）：**
  * SIGGRAPH Asia 2026于12月2日至4日在马来西亚吉隆坡会展中心举行，腾讯游戏公共技术线前沿渲染团队负责人李超作题为《Making Gaussian Splats Playable: The First AI-Native Game Engine for 3DGS》的演讲，介绍自研AI原生3D高斯泼溅（3DGS）游戏引擎MagicLomix。
  * 该引擎从零重建渲染架构，支持硬件光栅化与计算着色器双渲染路径及HDR输出，可将传统三角网格与高斯泼溅资产混合渲染于同一场景。
  * 据报道在消费级GPU上可实现约百帧实时渲染，并能承载数千万级高斯球的大场景。
  * 配套面向美术人员的3DGS工具链可从照片、视频等重建资产，支持清理、调色、分层编辑与撤销/重做；美术人员还可用自然语言指令调用MagicLomix Agent完成编辑。
  * 同场腾讯游戏公共技术线还就角色动画（Motus管线）、实时渲染、三维表达、场景推演等方向进行了多场技术分享。
* **背景与起因（为什么会发生）：**
  * 腾讯游戏此前已在GDC 2026展示渲染方案MagicDawn，并在ChinaJoy 2026集中展出MagicDawn、MagicLomix、Code Craft与LAP四款自研AI工具；此次SIGGRAPH Asia亮相进一步明确MagicLomix作为AI原生3DGS游戏引擎的技术路线，意在解决高斯泼溅资产难以融入传统游戏开发管线（材质、光照、阴影系统）的行业痛点。
* **结果与进展（已经产生了什么结果）：**
  * 媒体报道称该引擎已具备在消费级硬件上流畅运行3DGS内容的能力，并可与现有工作室开发流程协同；具体商用化时间表尚未公布。

本部分今日仅verify到2条合格报道（目标至少5条）：经广泛搜索（含SIGGRAPH Asia、NVIDIA/Unity/Epic/Roblox/Adobe官方渠道及腾讯/字节/网易/阿里/米哈游中文信源），本周游戏+AI深度报道源确实稀少，未发现其他可验证的合格候选，故未凑数。

### 第二部分：游戏与 AI 综合简讯（至少 20 条）

## 《PUBG》创作者工作室PlayerUnknown Productions确认已破产，机器学习"地球级"世界生成项目夭折
* **日期：** 2026-12-03
* **来源链接：** https://kotaku.com/pubg-creators-independent-studio-has-filed-for-bankruptcy-2001003374
* **概要（三句话以内，仅客观事实）：** 《PUBG》创作者Brendan Greene的独立工作室PlayerUnknown Productions已于8月18日依荷兰法律正式宣告破产并基本停止运营，Kotaku于12月3日独家确认此事。该工作室旗下《Preface: Undiscovered World》曾是展示"地球级"机器学习世界生成技术的技术演示，其第二作《Prologue: Go Wayback!》因销量不及预期、2025年全年未能引入新投资而耗尽资金。第三部作品、完成度约30%的"3D互联网"项目《Artemis》随之夭折。

## 【更新】NVIDIA公布《流放之路2》12月11日正式版上线日期，新增多款游戏DLSS支持
* **日期：** 2026-12-03
* **来源链接：** https://www.nvidia.com/en-us/geforce/news/path-of-exile-2-geforce-rtx-geforce-now-rtx-spark-dlss-reflex/
* **概要（三句话以内，仅客观事实）：** 相较12月1日的驱动新闻，NVIDIA官方博客进一步确认《流放之路2》将于12月11日结束抢先体验并转为免费开放的正式版，支持DLSS超分辨率、DLAA及宣称可降低PC端延迟最高57%的NVIDIA Reflex。公告同时新增多款游戏DLSS支持：《雷曼：传奇携手合作版重制》支持DLSS多帧生成，《NBA 2K27》接入DLSS 5的3D引导神经渲染技术，《沙丘：觉醒》免费资料片同样支持动态多帧生成。

## 中国新兴职业观察："AI陪伴游戏制作人"浮现，预计2028年中国AI情感陪伴市场将超595亿元
* **日期：** 2026-12-02
* **来源链接：** https://www.chinanews.com/sh/2026/12-02/10741420.shtml
* **概要（三句话以内，仅客观事实）：** 中新网报道了"AI陪伴游戏制作人"这一新兴职业，以在研游戏《代号如意》制作人木鱼为例，介绍其兼具项目负责人与AI产品经理双重角色的工作方式，涉及语音选角、Unity实测、版本规划及AI生成的"玲珑镜"内心独白玩法设计等。报道引用中研普华产业研究院数据称，中国AI情感陪伴市场规模预计2028年将突破595亿元，年复合增长率最高达148.74%。

## 《桌面模拟器》开发商回应"AI开发"质疑：2.0版本"零AI资产"
* **日期：** 2026-12-06
* **来源链接：** https://www.pcgamer.com/gaming-industry/game-development/tabletop-simulator-creator-declares-the-game-uses-zero-ai-assets-after-its-massive-2-0-update-arouses-suspicion-from-the-community/
* **概要（三句话以内，仅客观事实）：** 《桌面模拟器》（Tabletop Simulator）开发商Berserk Games在其大型2.0更新（界面重做、付费模组市场等）发布后引发部分社区成员怀疑该更新用AI"糊弄"制作，开发者随后公开声明游戏"零AI资产"。该报道由PC Gamer记者于12月6日发布，是本周内生成式AI引发的又一起开发者与玩家社区信任摩擦事件。

本部分今日仅verify到4条合格报道（目标至少20条）：经广泛搜索西方及中国大厂官方渠道、主流游戏/科技贸易媒体，并额外核查反作弊AI、无障碍AI、SAG-AFTRA、模组AI、电竞AI教练、Krafton/Nexon/Square Enix等角度，本周游戏+AI交叉报道确实稀少（与12月5日简报记录的"thin AI+games week"情况一致），另有候选"腾讯光子「造化工坊」上线一周661款作品"因与11月24日已发布报道（state/news_previous_items.json）属同一事件被剔除。未发现足够新的合格候选，故未凑数。

### 第三部分：24 小时游戏与投资快讯（目标至少 10 条；不限 AI 主题）

* **[Sensor Tower：2026年11月全球手游玩家消费约60亿美元，环比下降3.8%]**（2026-12-05）— 据Sensor Tower最新月报，2026年11月全球App Store及Google Play手游玩家消费总额约60亿美元，环比下降3.8%，Roblox继续保持全球手游收入榜首位置，Free Fire为下载量冠军。 https://sensortower.com/blog/top-10-worldwide-mobile-games-by-revenue-and-downloads-in-november-2026

本部分今日仅verify到1条严格落在过去24小时（2026-12-05至2026-12-06）窗口内的报道（目标至少10条，为软性目标）：经多轮广泛搜索（英文及中文游戏/投资媒体、G Research/36氪/游戏陀螺等），本窗口内可验证的新鲜报道极少——大量候选（Twitch换CEO、Playtika裁员、苹果App Store Awards、《糖果传奇》150亿美元里程碑、《Petit Planet》上线、GTA6后移动策略游戏玩家流失、Machina Games种子轮融资、Yager Development破产等）经核实均发布于12月1日至12月4日，超出严格24小时窗口而被剔除，未纳入凑数。
