# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

### 新增

- 新增 `quanttide-tech/qtdata/mcp/`、`quanttide-tech/qtclass/mcp/`：两个产品接入 WorkBuddy 的连接器资产包（connector-meta.json、mcp.json、token-schema.json、icon.svg、skills/*/SKILL.md、README），工具清单按各自 provider 的实际路由写；两包都按公开上线写，走 token 认证（provider 本身无鉴权，鉴权落在 MCP Server 上），MCP Server、令牌签发与主机地址待补
- qtclass 三篇补 12-02 收尾提炼：`content` 质量观补百花齐放（同题异果，差异即吸引力）；`activity`「学员自己发」补铺开顺序（班长与助教先建反馈循环，收敛后扩大）；`mechanism` 产品栈补作品守不住、守得住的是上下文与生产线体系
- qtclass 三篇补 12-02 晚间提炼：`mechanism` 产品栈补「链条的形态是剧本」实证（明确主题→AI 出框架→微调，接近互动影院剧本）；`content` 短视频生产纪律补双件套格式与标实际时间；`activity`「学员自己发」补统一录制格式与堆一批案例
- qtclass 四篇补 12-02 讨论提炼：`channel` 补载体迁移（文字/公众号/知乎 → 短视频/图文）与长短内容生命周期差异；`content` 新增「短视频生产纪律」（单条可丢弃、快发快淘汰、反馈走两头、系列迭代、自己操作录下来）、「每个作品是一个入口」补内容即课程；`mechanism`「作品的循环」补档案生产线（学习档案 → 课程研发档案 → 上架）；`activity` 新增「两轮与动手」（两轮法、demo 纪律、2 小时上限）
- `quanttide-tech/qtcloud/index.md` 落位补课程侧实据：两级档案流水线，档案是官方内容的来源
- 新增 `quanttide-tech/qtcloud/index.md`：量潮云服务业务线，核心定位「隐性经验显性化、显性经验系统化」及营销云/课程云落位（quanttide-tech 业务线四家：qtdata、qtclass、qtcloud、qtconsult，qtdata 待建）

### 新增

- 删除全部交叉引用：qtclass/qtconsult 六篇与 qtconsult 正文里的「见 xxx.md」「方法论正本」「关联」节全部移除，单篇自足（出处标注保留）

- `qtclass` 定整体逻辑：画像 → 内容 → 渠道 → 活动，依次从模糊到精确（index 正文开头点明、关联重排、content 重复条目合并）；`qtclass/activity.md` 活动方向按逻辑顺序排：演示 → 自媒体（官方发/学员自己发）→ 投放 → 拉新，每步素材与线索来自上一步、出口接回演示
- `quanttide-tech/qtclass/activity.md` 改为「方向 → 细分」组织：自媒体（官方发/学员自己发）、投放、演示、拉新四方向
- 新增 `quanttide-tech/qtclass/activity.md`：营销活动组织——节奏由土壤定不由日历定、五种长在土上的活动形态、开动前三问、日常与节拍分工（方法论指回 essay 的 grow-the-soil-first）
- `qtconsult/index.md` 分开服务模式与服务价值两层重写（模式：上课+陪跑 vs 顾问+实施；价值：提高认知 vs 提高经营效率；结构类似只指模式分段，价值不互换）
- `qtconsult/index.md` 补商业模式：顾问费用 + 实施费用，与 qtclass 结构一一对应（理清→交付两段，共用提示词链条，计费单位不同）
- 新增 `quanttide-tech/qtconsult/index.md`：企业咨询档案从 qtclass 分离（qtclass 提高认知、qtconsult 提高经营效率；服务围绕解决问题不围绕上课，商业模式不混用）；qtclass 侧同步清除企业内容（mechanism 删少数人路径条目与高姐案例、persona 删现实业务画像、content 删对应金句、index 关联补姊妹档案）
- `quanttide-tech/qtclass/quotes.md` 定位改为营销金句及证据：删状态组（原话移入 mechanism 氛围段），每条补出处/证据；mechanism 补效率实测（单次 1~1.5 小时、反馈快于设计者预期）；index 买不买补短课时回答时间顾虑
- `quanttide-tech/qtclass/` 补 11-30 深夜群讨论：content 补「料有两种：成品与过程（学生自发贴学习记录）」；mechanism 氛围自持补互荐工具实锤；persona 补画像被现场验证（价格敏感、自己摸路）
- `quanttide-tech/qtclass/` 补「氛围自持」：mechanism 循环节记「设计者什么也没做，氛围自己起来」为机制成立的最强证据；quotes 状态组存原话
- `quanttide-tech/qtclass/` 以「堆数量即策略」改写：content 重写（数量即可信度、零成本放量、每个作品一个入口、质量是底线非精修）；index 内容节同步；channel 补不求爆款求铺开；mechanism 循环补营销只负责录下来发出去；quotes 存原话
- `quanttide-tech/qtclass/` 以「作品是活的循环」为纲重写：mechanism 重写为对上课的理解 + 作品循环 + 学习路径，四条机制降为循环上的位置；index 总纲改挂循环；content/persona/channel 各补一行活作品视角；quotes 补四条本质句
- `quanttide-tech/qtclass/` 补 11-30 晚群讨论卖点：content 补互评试玩链与「黄金矿工」好评原话；index 补「AI 短板=我们的难度」；mechanism 掌控力补多 AI 工作流；quotes 补三条；quotes 增「状态」组存班级观察
- 新增 `quanttide-tech/qtclass/mechanism.md`：产品机制设计专篇（对上课的理解 + 由它设计的学习路径六步），index 产品机制节收敛为摘要+指针
- 新增 `quanttide-tech/qtclass/quotes.md`：金句集（边玩边学、不体验真的学不明白等，分机制与营销两组）
- `quanttide-tech/qtclass/index.md` 重写：立「产品机制」四条（游戏规则、实践课、收作业、直接反馈）为正文第一节，信不信/买不买/渠道改为机制的认知侧投影；channel 选人带动改标为游戏规则的投影
- `quanttide-tech/qtclass/` 三篇补 11-30 AI编程群讨论：channel 补没反馈就主动推、选人带动；content 补活案例（游戏上线与返工痕迹）；index 补上头体验的具体说法
- `quanttide-tech/qtclass/index.md` 按「信不信 / 买不买」两步重写为总纲：真的能学会（案例、收作业、实践课）→ 买与不买有很大区别（演示预览）→ 导流渠道；补案例带失败痕迹、卡点即付费点、为什么是现在
- `quanttide-tech/qtclass/channel.md` 补拉新用券计价（接入 qtclass 价目表）、评论区收口（固定话术接上演示）
- 新增 `quanttide-tech/qtclass/channel.md`：投放渠道（短视频平台投放、参与过课程人员拉新）
- 新增 `quanttide-tech/qtclass/persona.md`：营销画像（浅用 AI 未编程者，门槛是纸糊的）
- 新增 `quanttide-tech/qtclass/content.md`：用户案例内容计划（官方参考答案 + N 个学生案例，数量质量双控）
- 新增 `quanttide-tech/qtclass/index.md`：AI 编程班营销档案（用户案例堆成果、收作业进班级机制、短视频吊胃口、实践课不怕放出内容），自课堂营销讨论提炼
- 新增 `quanttide-academy/index.md`：实训基地教学实习模式的营销档案（摆事实的内容、筛选即营销、规则让步差异点），自 09-05 与 11-03 日志提炼
- `quanttide-tech/index.md` 补 2026-11-03 日志增量：营销三部分定义与第二大脑优先级（营销高于商务、商务管定价）、「不做什么比做什么更重要」、渠道选型（小红书不适合，AI 社区与 GitHub 更适合）；日志正本计数 5 → 6 篇
- 新增 `quanttide-tech/index.md`：量潮科技营销档案（内容、活动、渠道），自 5 篇营销日志提炼
- 《同理心》入仓后按分类归位转至 `data/insight`（quanttide-insight-of-market-management），本仓不留副本（原始来源 quanttide-context-of-meta-engineering 的 `profile/quanttide-market/`）
- 迁入《同理心》（同理心的形式化建模：结构识别+位置映射+行为预测，锚点为营销问题≈甲方看市场问题），自 quanttide-context-of-meta-engineering 的 `profile/quanttide-market/` 迁入，源侧不留副本
- 仓库初始化：README、CHANGELOG 与许可
