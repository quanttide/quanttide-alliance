# 更新日志

本文档记录项目所有重要变更。格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

## [Unreleased]

### 变更

- `apps/qtrecurit` 子模块更新：site/lite 分工对齐 qtclass——site 门户新增通向 lite 考核台的入口（lite.recurit.quanttide.com），lite 是候选人完整站，考核全流程站内点得进去不跳外部
- `docs/handbook` 子模块更新：`qtrecurit/funnel.md` 旧口径清理——三级漏斗改用现行三级（标准模式 → 众包模式 → 课堂模式），逆向导流删「转正式学员」，与招聘官网考核页对齐
- `apps/qtrecurit`、`data/brochure` 子模块更新：课堂模式重写——任选量潮课堂一个课程，完成一个完整的作品，即可有机会选拔为班委，带领其他人一起学习；作品提交入口 recurit@quanttide.cn；审议者改为对应班级的代表大会；site 考核页与雇主页、lite 考核台、studio 资产、考核正本与报名方式五处同步
- `docs/handbook`、`docs/tutorial` 子模块更新：手册的 `qtrecurit/connect/`（招聘邮箱标签、沟通模板）与 `qtrecurit/workflow/`（三步工作流程）迁至教程仓——手册给方法，教程带人上手；手册只留 `index.md`、`tracks.md`、`funnel.md`，教程带 `connect/`、`workflow/`
- `docs/handbook`、`data/roadmap` 子模块更新：规则信息全部出仓并按主题分解——新增 `qtrecurit/tracks.md`（轨道、序列与考核分层）与 `qtrecurit/funnel.md`（漏斗与准入）；roadmap 三篇只留定位与阶段目标，定义行改为指针
- `data/roadmap` 子模块更新：删除招聘侧阶段目标第 3 条「明确教学实习的录取规则」——不再跟踪教学实习通过之后的去向
- `apps/qtrecurit`、`data/profile` 子模块更新：删除已废弃的「课堂学员与招聘申请者共用同一套考核方式，只在分数线上有所区别」——改为分级后该句不再成立，site 考核页、lite 支持资源节、考核档案正本三处同步删除；已随 site/v0.4.1 补发清除（Deploy Site 成功）
- `docs/essay` 子模块更新：新增 `qtrecurit/framework.md` 随笔——三级制度框架的设计思想，贯穿三层的原则与课堂/基地/公司各层的制度设计；生产实习已降为量潮课堂的一门课程，不再套用招聘标准，原拟的「标准统一」原则改为「各层用自己的验收」
- `apps/qtrecurit` 子模块更新：考核页头部新增三级漏斗决策图（正式考核 → 教学实习 → 学员，上一级不过淘汰到下一级），新增教学实习考核标准（选课 → 学习 → 交付含自己的创造 → 实训基地代表大会审议），导航补「考核」入口，首页与量潮实训基地雇主页补齐互链；雇主 id `quanttide-academy` 改 `qtacademy`，URL 同步改 `/employers/qtacademy`
- `data/roadmap` 子模块更新：招聘规则信息出仓——training-base 删题目全文、分成、审议主体与教学实习细则，只留三级漏斗结构与阶段目标，规则改指官网与档案正本；同时清理过时信息（index 删执行条款与已下线的看板表述、product 删已废的问卷/笔试前置筛选）
- `apps/qtrecurit` 子模块更新：评分规则定稿——四项改「前三项分档评定 + 第四项为必须通过的闸门，不设档位」，审议项写明时序与未过后果；金额不封顶、四项合成结论故意模糊、免费交付不作说明，按口径均不写入
- `data/roadmap` 子模块更新：教学实习考核定稿——题目为「任选量潮课堂的一门课，学习并交付成果，成果要有自己的创造」，不设付费任务（正式考核要客户付费，这里换成创造）；审议闸门降为实训基地代表大会（正式考核是三级代表大会与创始人）；不出自游戏/小说部门；验收人是甲方不是教他的老师；不通过的落点为量潮课堂免费学员；用意是把人员再往课堂上压（两层难点各给下一层引流）
- `apps/qtrecurit` 子模块更新：考核页新增评分规则，表述为正式书面语并逐项消歧——客户支付金额（未支付为最低标准，1/10/100 元及以上逐档）、复盘质量（全过程记录完整为最低标准，按对量潮体系的启发程度逐档）、协作过程（官方飞书群沟通为最低标准，主动谈判形成新决议加分）、审议结果（实训基地/公司/联盟代表大会及创始人等审议并一致通过）
- `apps/qtrecurit`、`docs/essay`、`data/roadmap`、`data/profile` 子模块更新：考核题目补分成规则——全靠自己完成的收益归候选人（标尺，多数人完不成），需量潮下场支持的与量潮分成；招聘路径补分工预期：求助即成交，分成才是考核本身的收入来源
- `docs/essay`、`data/profile` 子模块更新：考核随笔与《考核方式》《人才孵化器》对齐最新题目（OPC 四方向付费任务），并清除众包/代金券口径——众包平台暂时下线，学习支持指向量潮课堂
- `docs/essay`、`data/roadmap` 子模块更新：随笔考核段与招聘路径的「选题制考核」条目对齐最新题目（OPC 四方向付费任务），删除「固定笔试题已淘汰——考核不会以固定题目为主」旧口径
- `apps/qtrecurit` 子模块更新：site「微型创业」考核题目由自主选题改为给定一道题——扮演量潮的合作伙伴 OPC（一人公司），从数据、课堂、云、咨询四个方向中选其一，完成一次客户付费任务并收获客户好评，收益归候选人自己所有；流程第 2 步改「选定方向」，雇主页主营业务补量潮云
- `apps/qtrecurit` 发布 site/v0.3.0：招聘官网增加实训基地主体，岗位档案按 2026-11 政策重排（公司 5 岗高级岗位、基地 14 岗细分全量；兼职删除改走渠道合作）
- 两子模块按端定位裁决清理：Studio 重定位为企业/招聘者工作台（第一版只服务量潮）并移除候选人透明窗口整套实现，Lite 归求职者端；三篇商业文档与产品路线图阶段二至四标注暂缓（暂时不考虑商业模式、qtcloud-human 解耦）；CLI 定位改指 Provider/Site/Studio/Lite
- 三子模块对齐《招聘考核课题立项评审章程》：选题制考核条目挂章程指针（双轴独立评审）；《人才孵化器》与产品路线图清除章程禁止措辞（降本增效、AI 辅助、无指标的「优化」）改为可核算/可检查表述；CLI 补章程边界注记

### 移除

- 实训基地管理职能移出联盟第二大脑：四个子仓的 `qtacademy/` 全部内容按资产类型移交 `defaults/quanttide-academy` 对应仓的 `default/`，联盟侧不再保留副本。README 定位补一句边界——实训基地管理归 `defaults/quanttide-academy`。

### 新增

- 新增子模块 `docs/tutorial`（`quanttide-tutorial-of-innovation-alliance`，公开仓）：联盟首个教程仓，scaffold 照 academy 同类仓体例
- `apps/qtcrowd` 子模块（quanttide/qtcrowd，量潮众包平台）：与 qtrecurit 同属培养体系（课堂→众包→招聘），招聘考核的课题与阶梯任务来自众包平台
- 新增 `data/intention` 子模块（quanttide-intention-of-innovation-alliance）：联盟新增意图类目仓，首批迁入招聘意图（`qtrecurit/index.md`，自量潮人力资源意图仓平移）
- `docs/bylaw` 子模块更新：迁入《量潮招聘考核课题立项评审章程》（`qtrecurit/proposal.md`），自量潮人力资源章程仓迁入，与招聘审计章程同区；招聘事务归联盟主体
- 初始化仓库。
- 新增宣传册子模块 `data/brochure`（`quanttide-brochure-of-innovation-alliance`）：联盟主体的对外宣传与介绍材料。
- 新增日志子模块 `data/journal`（`quanttide-journal-of-innovation-alliance`）：联盟主体的工作日志。
- 新增档案子模块 `data/profile`（`quanttide-profile-of-innovation-alliance`）：联盟主体的稳定档案。
- 新增招聘应用子模块 `apps/qtrecurit`（`qtrecurit`）：联盟招聘相关产品应用。

### 变更

- 仓库更名为 `quanttide-alliance`（原 `quanttide-innovation-alliance`），GitHub 地址与档案库路径同步更新。
- `data/context` 与 `data/brochure` 子模块更新：语境草稿《选拔方式》移入宣传册 `qtrecurit/index.md`，源文件按移动纪律删除。
- `data/brochure` 子模块更新：《选拔方式》补充创始人渠道与首个练手项目《滁州夜市 · 串串摊》。
- `data/brochure` 子模块更新：新增《为什么这样选拔》（`qtrecurit/why.md`）。
- `data/brochure` 子模块更新：新增《选拔方式是什么》（`qtrecurit/what.md`）。
- `data/brochure` 子模块更新：新增《怎么加入公司》（`qtrecurit/how.md`），共同流程与考核标准移出《选拔方式是什么》。
- `data/brochure` 子模块更新：《选拔方式》收敛为入口页，正文拆分到 why / what / how。
- `data/brochure` 子模块更新：《选拔方式是什么》新增渠道选择建议。
- `data/brochure` 子模块更新：《选拔方式是什么》重写概述。
- `data/brochure` 子模块更新：新增《在哪里进行》（`qtrecurit/where.md`）。
- `data/brochure` 子模块更新：新增《什么时候进行》（`qtrecurit/when.md`）。
- `data/brochure` 子模块更新：新增《谁在参与》（`qtrecurit/who.md`）。
- `data/brochure` 子模块更新：《选拔方式》重写绪论。
- `data/context` 子模块更新：`qtacademy/journal/` 与 `qtrecurit/journal/` 的 5 篇日志移入 `data/journal`，按域与月份分二级目录。
- `data/journal` 子模块更新：追加实训基地 2026-10-21 日志（组织构建的选人、留人与流程）。
- `data/journal` 子模块更新：2026-10-21 日志补入选人方案的具体执行口径（问卷信息、证据收集、评价与筛选/通过标准）。
- `data/profile` 子模块更新：《组织》选人流程补充可执行口径（问卷信息、证据收集、评价顺序、筛选评分与通过标准）。
- `data/brochure` 子模块更新：新增《SVIP 特权》（`qtacademy/svip.md`），自语境 `qtacademy/bylaw/svip.md` 迁入；暂不具备制定章程的条件，先作为宣传材料整理。
- `data/context` 子模块更新：`qtacademy/bylaw/svip.md` 移入宣传册，源文件按移动纪律删除。
- `data/context` 子模块更新：新增《量潮模拟经营游戏任务书》（`qtacademy/intention/qtgame-tycoon.md`）。
- `apps/qtrecurit` 子模块更新：考核页改为三级漏斗（标准模式、众包模式、课堂模式），新增众包模式并同步 lite 与 studio 载荷。
- `data/context` 子模块更新：新增 qtrecurit 日志 3 篇（2026-11-01、11-08、11-09）、历史政策文档 `qtrecurit/history/policy.md` 与 default 日志 2026-11-09。
- `data/brochure` 子模块更新：《为什么这样选拔》重写为《考核方式》（`qtrecurit/assessment.md`），按标准、众包、课堂三种模式组织。
- `data/brochure` 子模块更新：5W1H 内容并入《选拔方式》（`qtrecurit/index.md`）与《考核方式》，删除 what / who / how / where / when 五篇。
- `data/brochure` 子模块更新：《考核方式》删除规则以外文字，只保留三种模式、流程与考核标准。
- `data/brochure` 子模块更新：《考核方式》修正审议单位并写入各模式（标准模式不含实训基地、众包模式为公司），补充众包录取资格；《选拔方式》同步。
- `data/brochure` 子模块更新：《考核方式》「流程」与「考核标准」改为「报名方式」（模式+姓名、简历/自荐信/工作计划书、recurit@quanttide.cn、回复后邀请进入飞书群），《选拔方式》同步。
- `data/brochure` 子模块更新：《考核方式》扩写报名方式（邮件、简历、自荐信、工作计划书与后续流程）。
- `data/brochure` 子模块更新：技术序列与面试两篇合并为《招聘标准》（`qtrecurit/criteria.md`），删除 tech-sequence / interview。
- `data/brochure` 子模块更新：《考核方式》自荐信要求改为说明如何理解 AI 原生组织及自己的角色。
- `data/brochure` 子模块更新：《考核方式》改题为《量潮招聘考核方案》。
- `data/brochure` 子模块更新：《考核方式》展开自荐信要求（AI 原生组织理解与自身角色）。
- `data/brochure` 子模块更新：报名方式独立为《报名方式》（`qtrecurit/applyment.md`），《量潮招聘考核方案》不再包含报名方式。
- `data/brochure` 子模块更新：《考核方案》改题。
- `data/brochure` 子模块更新：《考核方案》课堂模式改为在课堂 Lite 任选一个标准课程，《选拔方式》同步。
- `data/brochure` 子模块更新：《考核方案》众包审议者改为公司代表大会，课堂模式指向量潮课堂Lite（lite.class.quanttide.com）；《选拔方式》同步。
- `data/brochure` 子模块更新：发布 v0.1.0（《考核方案》《报名方式》《招聘标准》，重构《选拔方式》）。
- `data/brochure` 子模块更新：新增《岗位列表》（`qtrecurit/positions.md`）。
- `data/brochure` 子模块更新：《岗位列表》按正式实习与教学实习区分分组。
- `data/brochure` 子模块更新：《岗位列表》删除文末链接。
- `data/brochure` 子模块更新：《岗位列表》量潮科技岗位改为市场经理与行政经理。
- `data/brochure` 子模块更新：《报名方式》补充不按要求投递不予回复。
- `data/brochure` 子模块更新：`index.md` 重写为招聘简介与文档导航。
- `data/brochure` 子模块更新：《招聘标准》删除面试章节，索引描述同步。
- `data/brochure` 子模块更新：`index.md` 精简为一段简介，README 链接同步。
- `data/brochure` 子模块更新：《岗位列表》教学实习岗位按类别排序。
- `data/brochure` 子模块更新：《岗位列表》重写实习类型说明（教学实习依托课堂Lite标准课程）。
- `data/brochure` 子模块更新：《岗位列表》修正实习类型说明（实训基地为模拟公司，活动含游戏、小说、数据标注）。
- `data/brochure` 子模块更新：《岗位列表》删除教学实习免费/付费与不设同名岗说明。
- `data/brochure` 子模块更新：《岗位列表》补充公司通过量潮课堂提供免费的实践教学服务。
- `data/brochure` 子模块更新：《考核方案》更新各模式审议者。
- `apps/qtrecurit` 子模块更新：官网教学实习岗位按类别排序。
- `apps/qtrecurit` 子模块更新：官网岗位名称改为市场经理与行政经理。

- 新增 docs/handbook、docs/essay 子模块：迁入 qtrecurit 手册与随笔（自量潮科技）
- 招聘口径统一：qtrecurit 手册与随笔按托管口径改写（docs/handbook、docs/essay 子模块更新）；brochure TODO 招募主体口径项关闭（data/brochure 子模块更新）
- data/brochure 子模块更新：迁入 qtrecurit 招聘宣传三篇（自量潮科技宣传册）
- 新增 data/insight、data/history 子模块：迁入 qtrecurit 招聘洞察九篇与历史文章三篇（自量潮科技）
- data/history 子模块更新：修正 qtrecurit 历史目录拼写（accessment → assessment）
- data/journal 子模块更新：迁入 qtrecurit 日志 20 篇（2026-06~08，自量潮科技归档仓）
- 新增 data/archive 子模块：平移 qtrecurit 归档（profile/intention/context，自量潮科技工作归档）
- 新增 data/roadmap、data/report、docs/bylaw 子模块：qtrecurit 招聘路线图、招聘报告（含生成技能）、招聘审计章程迁入（自量潮科技）
- data/profile 子模块更新：迁入 qtrecurit 招聘政策档案（自 qtadmin CLI 数据目录，已脱敏）
- data/profile 子模块更新：新增 strategy/open-vs-close.md（开源与闭源战略）
- data/profile 子模块更新：新增 strategy/acquisition.md（获客战略）
