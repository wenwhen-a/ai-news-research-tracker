# 游戏 + AI 新闻简报（2026-12-09）

### 第一部分：游戏前沿技术与 AI（深度报道，至少 5 条）

## 开源通用游戏智能体Lumine 2单测23.7小时完整通关《赛博朋克2077》
* **日期：** 2026-12-07
* **来源链接：** https://github.com/LumineResearch/Lumine2
* **核心事实（发生了什么）：**
  * Lumine Research以Apache 2.0许可开源发布游戏智能体Lumine 2及其模型权重，基座模型为Qwen3.5-9B；配套的Lumine2-data游戏操作数据集以CC BY 4.0许可同步开源
  * 该智能体仅以5Hz频率输入720p屏幕截图作为观测，输出30Hz频率的真实操作系统级键鼠操作，不读取游戏内存、不调用作弊接口
  * 官方自测称其在《赛博朋克2077》中完整通关主线剧情耗时23.7小时，项目页面称这快于官方援引的玩家平均通关时长（27.3小时）
  * 官方披露的其他自测结果包括：《漫威蜘蛛侠2》约23小时完成33个主线任务；《原神》新建角色14.3小时通关蒙德主线；《魔兽世界》新建角色21小时升至31级
  * 项目同步发布技术报告（arXiv编号2612.02332），并在GitHub（LumineResearch/Lumine2）与Hugging Face同步公开代码、模型与数据集
* **背景与起因（为什么会发生）：**
  * 此前学界与业界已有多个游戏智能体项目（如用于单一游戏的强化学习代理），但多局限于特定游戏或需要读取游戏内部状态/接口，鲜少有开源模型能在不依赖游戏底层接口的情况下，仅凭视觉输入完整通关主线剧情较长的3A单机游戏
  * Lumine 2采用纯视觉输入加系统级键鼠输出的方案，被解读为更接近人类玩游戏的方式，也更难被游戏方以读取内存等传统反作弊手段检测
* **结果与进展（已经产生了什么结果）：**
  * 该智能体目前无法进行PvP对抗：在RTX 5090上单步推理延迟约300-475毫秒，而竞技类FPS对战通常要求数十毫秒级反应速度
  * 长程记忆与目标追踪仍是明显短板：在《魔兽世界》中出现反复重读同一道具描述、在《原神》中因未及时补充耐力值而溺水、在《赛博朋克2077》「幽影自由」DLC空闲时段又折返重玩主线结局等问题
  * 游戏自身的程序漏洞（bug）有时会打断智能体的推进流程
  * 中国游戏媒体据此讨论其对单机游戏自动化测试（如主线流程、对话触发点测试）和游戏代练/陪玩行业的潜在影响，但游戏厂商是否会将此类智能体视为外挂加以封禁仍是未定问题

**说明：** 本部分经广泛搜索（覆盖西方主要厂商/引擎/GPU厂商及腾讯、网易、米哈游、字节跳动、阿里、百度、快手等中国厂商，共动用2个独立检索子代理及额外直接检索）后，仅找到1条在过去7天窗口内、未与此前简报重复、且满足深度报道标准的游戏+AI条目，低于5条的目标。本周大量相关报道因发布日期超出7天窗口、或与此前简报已覆盖的事件（如腾讯SIGGRAPH Asia参会、DLSS 5争议、Krafton"AI优先"战略、SAG-AFTRA协议等）属同一事件而被排除，未进行任何编造或凑数。

### 第二部分：游戏与 AI 综合简讯（至少 20 条）

## AI 3D生成公司Tripo AI推出H3.5基础模型，面向游戏高精度资产生成
* **日期：** 2026-12-09
* **来源链接：** https://www.pocketgamer.biz/tripo-ai-launches-h35-model-for-high-poly-game-asset-generation/
* **概要（三句话以内，仅客观事实）：** AI驱动的3D资产生成公司Tripo AI发布新一代基础模型H3.5，可根据参考图像生成支持约500万面的高精度游戏资产，具备8K贴图、绑定及Blender/Unreal Engine/Maya插件支持，并提供"局部重生成"功能。文章援引该公司客户包括腾讯、Riot Games和育碧，网易已将该技术接入《蛋仔派对》和《燕云十六声》。该模型11月25日起在Tripo Studio预览，12月8日正式全量上线。

## 手游巨头Playrix员工规模从4500人缩减至不足900人，内部AI工具被指是裁员推手之一
* **日期：** 2026-12-08
* **来源链接：** https://www.pocketgamer.biz/playrix-reportedly-cutting-staff-from-4500-to-under-900/
* **概要（三句话以内，仅客观事实）：** 据MobileGamer.biz援引消息人士报道，《Gardenscapes》《Township》开发商Playrix员工总数已从峰值4500人降至不足900人，目标区间为700至900人。最新一轮裁员发生在10月，约15名用户获取团队员工被裁，报道称部分原因是其UA合作伙伴AppLovin带来的效率提升。报道同时指出，Playrix自研AI工具正在使更多岗位自动化，预计还会有进一步裁员。

## 英国电影电视艺术学院（BAFTA）：使用生成式AI的游戏不会被取消参赛资格，评审重点仍是"人类贡献"
* **日期：** 2026-12-08
* **来源链接：** https://www.videogameschronicle.com/news/bafta-awards-says-games-that-use-ai-wont-be-banned-but-the-emphasis-really-is-on-the-human-contribution/
* **概要（三句话以内，仅客观事实）：** BAFTA游戏委员会主席Charu Desodt向VGC表示，即便游戏在开发中披露使用了生成式AI，BAFTA也不会因此将其排除在奖项资格之外，评审标准聚焦"卓越性"与"人类在构思、塑造与创作作品过程中的贡献"。Desodt强调BAFTA是类别资格的最终裁定者，可在需要时要求提交更多信息。这一表态正值独立游戏节（IGF）多名评委联合声明拒绝为使用生成式AI的游戏投票、以及育碧《雷曼传奇：重述》被曝隐藏反AI彩蛋等争议之后。

## 腾讯、恺英系GCL先后入股苏州古神智能，布局UE5神话题材新作《古神：风里希》
* **日期：** 2026-12-08
* **来源链接：** https://www.youxituoluo.com/535128.html
* **概要（三句话以内，仅客观事实）：** 据游戏陀螺12月8日报道，腾讯投资平台旗下主体世纪汇祥已于11月2日入股苏州古神智能并持股10%，恺英系GCL子公司神方宇宙则于12月3日入股并持股20%。该团队由前苏州天魂网络创始人刘洋创立，正用Unreal Engine 5开发中国创世神话题材动作RPG《古神：风里希》。该作由GCL旗下四维游戏负责全球发行，预计2028年登陆PC、PS5及Xbox Series平台。

## 独立游戏《Lost Bitcoin》开发者公开AI全流程研发，上线4天销量估算约7万份
* **日期：** 2026-12-09
* **来源链接：** https://www.youxituoluo.com/535132.html
* **概要（三句话以内，仅客观事实）：** 据游戏陀螺12月9日报道，单人开发商Velto Games制作的3D买断制独立游戏《Lost Bitcoin》12月4日登陆Steam，并在商店页面公开披露游戏几乎全部内容借助生成式AI完成，AI还被用于解决物体物理模拟、联机同步与性能优化等问题。第三方平台VG Insights与Gamalytic估算发售4天内销量分别约6.74万与7.36万份，12月8日SteamDB显示历史峰值同时在线人数16221、好评率约82%。

## 两人团队AI派对游戏《Scam With Your Friends》靠发售日众筹填补AI调用费现金流缺口
* **日期：** 2026-12-08
* **来源链接：** https://www.youxituoluo.com/535126.html
* **概要（三句话以内，仅客观事实）：** 据游戏陀螺12月8日报道，仅两人团队Jatater Worldwide开发的AI驱动派对游戏《Scam With Your Friends》据第三方平台Gamalytic估算累计销量约80.7万份、预估流水约660万美元。由于Steam回款周期约45天，而玩家实时语音交互产生的云端AI调用费需团队自行垫付，开发者在发售当天即发起众筹缓解现金流压力，引发对AI原生游戏长期商业可持续性的讨论。

## 《流放之路2》将于12月11日结束抢先体验，上线首日即支持DLSS与Reflex
* **日期：** 2026-12-03
* **来源链接：** https://www.nvidia.com/en-au/geforce/news/path-of-exile-2-geforce-rtx-geforce-now-rtx-spark-dlss-reflex/
* **概要（三句话以内，仅客观事实）：** NVIDIA官方公告称，《流放之路2》将于12月11日结束抢先体验并转为免费游玩，同步加入最终两个主线章节、决斗者与暗影两个新职业及"瑞克拉斯特征服者"联盟内容。GeForce RTX与RTX Spark用户首日即可使用DLSS超分辨率（可通过NVIDIA App升级至DLSS 4.5模型）与NVIDIA Reflex（官方称可将PC端延迟降低最多57%）。GeForce NOW平台的Performance与Ultimate会员也可开启DLSS 4.5，Ultimate会员可获得RTX 5080级云端算力及最长8小时单次会话时长。

**说明：** 本部分同样经广泛检索后仅找到7条符合条件的新条目，低于20条的目标，原因与第一部分相同（见上方说明），未进行任何编造或凑数。

### 第三部分：24 小时游戏与投资快讯（目标至少 10 条；不限 AI 主题）

* **《南密德》将由奥巴马夫妇制作公司Higher Ground改编为电视剧**（2026-12-09）— 独立工作室Compulsion Games确认，2025年动作冒险游戏《南密德》将改编为电视剧，由Higher Ground制作、Gina Prince-Bythewood负责改编并任执行制片人；Compulsion于今年7月被微软剥离独立后开始寻求跨媒体合作。 https://www.videogameschronicle.com/news/south-of-midnight-is-being-adapted-into-a-tv-show-by-barack-and-michelle-obamas-production-company/
* **《GTA 6》领跑2027年BAFTA游戏大奖入围长名单，共获12项提名**（2026-12-08）— BAFTA公布2027年游戏大奖入围长名单，《GTA 6》以12项提名领跑，涵盖最佳游戏、英国游戏、叙事等类别；微软阵营以12项提名并列第一，颁奖礼定于2027年4月14日举行。 https://www.videogameschronicle.com/news/gta-6-leads-bafta-games-awards-2027-longlist-with-12-nominations/
* **印度UGC游戏公司MetaMob Studios完成565万美元种子轮融资**（2026-12-09）— 总部位于班加罗尔的MetaMob Studios获得约565万美元种子轮融资，由MIXI Global Investments领投，计划打造面向全球的UGC游戏业务，既自研UGC游戏也收购既有作品进行长期运营。 https://www.pocketgamer.biz/metamob-studios-raises-565m-to-build-ugc-gaming-business-in-india/
* **英国"16岁以下社交媒体禁令"明确将电子游戏排除在适用范围外**（2026-12-08）— 英国政府公布将社交媒体账号最低年龄提升至16岁的新规细则，明确将游戏排除在外，UKIE代表称游戏内沟通多为预设短语或信号；该禁令将于2027年5月26日正式生效。 https://www.pocketgamer.biz/uk-exempts-video-games-from-under-16s-social-media-ban/
* **欧盟根据《数字市场法》将亚马逊AWS与微软Azure认定为云服务"看门人"**（2026-12-08）— 欧盟委员会正式将亚马逊AWS与微软Azure云计算服务纳入《数字市场法》监管范围，两家公司须在六个月内完成合规整改；委员会称二者在欧盟云市场长期占据主导地位。 https://www.pocketgamer.biz/eu-designates-amazon-and-microsoft-as-cloud-gatekeepers-under-dma/
* **《无限暖暖》上线两年手游端玩家消费逼近6800万美元**（2026-12-08）— 据数据机构AppMagic估算，叠纸游戏《无限暖暖》自2024年12月5日全球上线至两周年，仅iOS与Google Play端净消费已达约6790万美元，尚未计入网页商店、PC及PS5渠道收入。 https://www.pocketgamer.biz/infinity-nikki-nears-70m-in-player-spending-in-two-years-on-mobile/
* **调查：仅21%的德国游戏企业预计2027年将扩大团队规模**（2026-12-09）— 德国游戏行业协会game对212家会员企业的调查显示，预计扩招的企业比例从去年的32%降至21%，预计全行业向好的比例也由29%降至17%；受访企业将行业整合、硬件涨价及欧盟监管不确定性列为主要压力来源。 https://www.pocketgamer.biz/survey-21-of-german-games-companies-expect-workforce-to-grow-in-2027/
* **英国二手连锁CeX在伯明翰开设首家专营复古及进口游戏门店**（2026-12-08）— 英国二手游戏连锁CeX于12月9日在伯明翰Bull Street开设其20多年来首家专营复古与进口游戏的门店，开业库存从其他门店调配，后续将主要依靠顾客以旧换新补货。 https://www.videogameschronicle.com/news/uk-preowned-retailer-cexs-first-retro-and-import-game-store-opens-this-week-as-videos-show-how-it-looks-inside/
* **IGDA基金会成立20周年启动3万美元筹款活动**（2026-12-09）— 国际游戏开发者协会基金会启动20周年3万美元筹款活动，目前已完成过半目标，所筹资金将用于支持游戏行业弱势与少数群体的奖学金、导师指导及职业发展项目。 https://www.pocketgamer.biz/igda-foundation-marks-20th-anniversary-with-30000-fundraising-campaign/
* **Back 4 Blood 2封闭测试在SteamDB现踪，疑似新作曝光**（2026-12-08）— SteamDB页面出现"Back 4 Blood 2 Closed Beta Test"条目，疑似表明该系列续作正在开发并即将进入内测阶段，开发商尚未就此置评。 https://www.gematsu.com/2026/12/back-4-blood-2-closed-beta-test-appears-on-steamdb
