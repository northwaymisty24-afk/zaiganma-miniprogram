# 在干嘛 · 微信小程序技术规格

2027-01-01　｜　v0.2　｜　对应 [PRD F01–F09](PRD.md)

本文件给出一套可替换的实现建议。所有数值是首轮测试参数。本文没有声明运行代码、真实场次或平台审核已经就绪。

## 1　交付边界与工程结构

建议使用原生微信小程序、TypeScript、WXML、WXSS。本地数据和静态内容先行。纯逻辑模块不得依赖页面实例，时钟、随机数、文件与存储通过参数注入，便于脱离设备复测。首版无后端依赖。

| 模块 | 输入和职责 | 输出 |
|---|---|---|
| pages/pick | 时间、精力、来源、意外、问卷入口、日历 | 当前建议及可展开票根 |
| pages/explore | 南京内容、标签、当前时间 | 去重列表，详情共用 pages/detail |
| pages/life | 私人记录，子视图 wish / plan / memory | 心愿编辑、票根、手账详情、偏好入口 |
| pages/preferences、pages/journal | 显式修改或删除 | 保存结果或可重试错误 |
| domain/catalog、domain/pick | 校验、时效、候选池、抽取 | 建议 ID、解释码、可放宽项 |
| domain/life、domain/journal | 状态转换、快照、手账布局 | 下一版完整本地状态 |
| adapters | 文件、持久化、时钟、随机、日历表 | 可替换实现和测试桩 |
| content、assets/runtime | 编辑数据、按需导出的成品及占位图 | 运行时清单，禁止打包整个仓库 |

项目根下单独建 miniprogram/，让美术档案、PDF、外部截图、Git 元数据留在运行目录外。文档与素材保持原路径。首批切图先覆盖素材 F01 售票亭与至少一张可用单卡。若源图是拼版，先核对分格和文字，再输出独立素材。占位票面可演示，不计入定稿。核对实际素材编号以[索引](../素材索引.csv)为准。

## 2　数据契约

所有 ID 为稳定字符串，不以标题作主键。日期用 YYYY-MM-DD，时间戳采用带偏移量的 ISO 8601。南京活动按北京时间判断。开始时间包含，结束时间不含。仅有结束日时换为次日零点，界面仍显示原结束日。设备修改时间不自动生成任何记录。

```ts
type Energy = 1 | 2 | 3
type Source = 'all' | 'wish' | 'nanjing'
type Style = 'dream' | 'stage' | 'sun' | 'postcard' | 'journal'
type Item = {
  id: string
  kind: 'idea' | 'place' | 'event' | 'film' | 'personal'
  title: string
  invitation: string
  highlight: string
  category: string
  tags: string[]
  minutes: number | null
  energy: Energy | null
  recovery: ('detach' | 'relax' | 'mastery' | 'control')[]
  company: ('solo' | 'together')[]
  city?: string
  venue?: string
  priceText?: string
  bookingText?: string
  openingText?: string
  startsAt?: string
  endsAt?: string
  windows?: {start:string, end:string}[]
  sourceUrl?: string
  checkedAt?: string
  reviewBy?: string
  status: 'draft' | 'active' | 'cancelled'
  editorial?: {hook:string, cue?:string, evidence:string[]}
  film?: {workId:string, genre:string, runtime:number, sessions:{venue:string,start:string,end:string,source:string}[]}
  badges?: {label:string, source:string, validUntil:string}[]
  artwork: Partial<Record<Style,string>>
  rawText?: string
}
type Profile = {
  enabled: boolean
  interests: string[]
  recovery: Item['recovery']
  company?: 'solo' | 'together'
  pausedKeys: string[]
  mbti?: string
  useMbti?: boolean
}
type PickInput = {
  minutes: 15 | 30 | 60 | 240 | null
  energy: Energy | null
  source: Source
  surprise: number
}
type Snapshot = Pick<Item,'id'|'title'|'invitation'|'venue'|'kind'> & {artId?:string}
type Ticket = {
  itemId:string
  snapshot:Snapshot
  savedAt?:string
  plan?:{id:string,createdAt:string,date?:string}
}
type Visit = {
  id:string
  itemId:string
  snapshot:Snapshot
  day:string
  createdAt:string
  actualTitle?:string
  actualVenue?:string
  note?:string
  photoKey?:string
  decorationSeed:string
}
type StateV1 = {
  schema:1
  revision:number
  onboarding:'new'|'skipped'|'done'
  profile?:Profile
  style?:Style
  personal:Record<string,Item>
  tickets:Record<string,Ticket>
  visits:Record<string,Visit>
  processed:Record<string,string>
}
```

**字段约定。** 票根只表示个人意愿，不提供出票、预约或交易。 15、30、60、240 均为活动本身的分钟上限，半天暂按 240，界面说明不含通勤。精力从低到高为 1–3。时间和精力未选用 null。意外值 0–100，单次会话建议初值 30。画风和问卷分开存。private 内容用 personal 前缀 ID，无法进入公共目录。保留 rawText 原文，去重仅比较去掉首尾空格的完整链接，不擅自删参数。仅存文本，不自动访问或解析。

演示数据示例，卡名与生活建议来自[灵感库](../卡牌灵感库.md)，时长、分类和精力是试填值。

```json
{
  "id":"idea.dream.silent-city",
  "kind":"idea",
  "title":"世界静音",
  "invitation":"摘下耳机，安静走一段。",
  "highlight":"听一听路上最远的那个声音。",
  "category":"散步",
  "tags":["散步","安静"],
  "minutes":10,
  "energy":1,
  "recovery":["detach","relax"],
  "company":["solo"],
  "status":"active",
  "artwork":{}
}
```

### 偏好与信息源 F02

- 仅保留一套答案。偏好页把 interests、recovery、company、mbti 投影为可见标签，稳定键采用字段名和选项代码，例如 interests.walk。描述文案单独映射。来源标问卷或本人修改。选择「最近没怎么休息」不生成负面标签。
- selectEffectiveProfile 在 enabled 不为 true 时返回空，启用时剔除 pausedKeys 和 MBTI。以下所有分组、权重和理由只用这个结果。暂停保留答案，删除同时清除值、暂停标记、相关缓存；MBTI 改动时重置 useMbti。编辑或关闭后清除旧理由与推荐会话，保留已展开的卡但不继续显示旧偏好。重新打开不恢复被删除的标签。
- P0 的 useMbti 恒为 false。P2 另建编辑审核表，字段为规则 ID、来源链接或文件、版本、适用人群、题材提示、局限、审核状态、失效日。仅在有有效依据、总开关与单独开关都开、类型未暂停时，用于同组同分候选的轻微排序。不得越过明确兴趣、今日条件或改变探索分组。可解释、可单独撤回。来源未提供或规则失效即回退 P0。用户类型不发给来源方。

## 3　推荐规则 F02、F03、F09

纯函数 pick(input, catalog, state, session, now, rng) 返回 {itemId, reason, artId, onlyOne, matchedKeys, fallbackReason} 或 {emptyReason, actions}。matchedKeys 只含实际生效的偏好键，展示前再核对。拖动与轻点滑条只更新本次输入，确认取票时才消费随机数；回到首页保留当次值，冷启动重置。每次请求只计算一次。进入详情、展开票、换画风均不再次抽取。

1. **来源**　all 合并有效小事、南京可做项与本人收藏，按 ID 去重。wish 只含已收藏且无进行中计划的项目。nanjing 仅含南京编辑清单。三个池都排除有进行中计划的条目。私人内容不离开设备。
2. **硬条件**　活动窗口按 start ≤ now < end 判定。去掉草稿、取消、结束、尚未开始和过复核期限的公共条目。除固定场次按第 5 节处理外，限时活动必须有确认覆盖当前时段的开放窗口，剩余时长能容纳该活动；电影片单无具体场次只供浏览。选定时长或精力时，未知的对应字段不通过，提示可补全。指定上限不得突破。意外滑条不改变本步。
3. **去重**　先排除本轮已出 ID。用尽时重开一轮，有两个以上可选项就排除上一张。条件改变时清轮次，若仍有选择则避免立即重复。不永久拉黑「换一张」的内容。
4. **探索**　画像启用且有兴趣时，标签与兴趣有交集进熟悉组，其余进探索组。两组都有时，用 rng() < surprise / 100 选探索组；仅一组时用可用组并告知原因。须按“当前未抽完的集合”解释；不能把换一张造成的回退表述成用户主动想尝试。画像关闭或兴趣空时仅按本次会话上一张的主类别区分同类／异类，首张不分组，画像关闭时均匀抽取。关闭画像时同时重置会话。无跨会话行为推断。
5. **组内**　若画像启用，各候选权重为 1 + 恢复偏好命中值 + 同伴命中值，命中各加 1，未选为 0。否则等权。按 ID 稳定排序，以第二次随机数在累积权重中取样。MBTI、画风、是否传照片、完成次数均不计分。
6. **呈现**　先定活动，再选对应画风，无图退回原配图或通用纸票。解释只陈述已知事实，例如「10 分钟，适合想歇着的时候」「这次换个不常选的题材」。没有画像不得说「你平时喜欢」。
7. **空结果**　区分心愿为空、条目待补全、时段不可用和上限太低。返回可手动执行的调整选项；用户点击后才改参数。无来源时不伪造匹配。

**意外的边界**　0 和 100 对应两组都非空时的组选择概率。换一张会先耗尽未抽项，因此整轮的最终占比不保证等于滑条值。首版用描述词显示，避免误解为精确概率承诺。

## 4　取票与生命周期 F04、F06、F07

售票亭局部状态为 idle → printing → ready → revealed。点取票立即锁定当前建议，建议出纸 800 ms；拖动达到票高 30% 或点击展开均至 revealed，未达阈值回弹。减少动效时直接展示可展开纸票。切后台取消计时器，返回时已有结果直接 ready，已展开保持展开。换一张先检测新结果再换票。打印和揭晓只写会话状态。

以下命令在同一个串行写入队列执行。详情页、票夹和清单共用同一组命令。

| 命令 | 前置与写入 | 结果 |
|---|---|---|
| saveWish | 有有效条目，保存 snapshot、savedAt。重复点击沿用时间 | 没有 plan 才在想去显示 |
| importWish | 文字或链接非空，生成 personal 与收藏，同链接返回原 ID | 未知时长或精力保留空值 |
| unsave | 不允许误删计划；有计划时先显示撤销计划入口 | 去掉收藏，不动历史 |
| decide | 核对有效性，计划日期可空，指定日期不得早于今天或越过已知活动期 | 新增或更新唯一 plan，保留原 savedAt |
| cancelPlan | 去除 plan。原来已收藏则恢复，否则按明确选择收藏或移除 | 不写 Visit |
| confirmVisit | 用户确认，day 不晚于今天。已结束活动允许按实际有效日期补记 | 同次操作写 Visit 和基础手账，移除进行中票及本次收藏 |
| editVisit | 更改实际日期、标题、地点、感想、照片或装饰 | 保留原 ID，不增访次 |
| deleteVisit | 明确二次确认，删 Visit 和不再引用的本地照片 | 不自动恢复收藏或计划 |
| clearProfile | 清空 profile，重置当前会话及画像缓存，问卷置 skipped | 收藏、用户自选画风和手账不动 |

记录按 itemId 聚合当前票，历史按 visitId 独立。去过以后仍能再收藏或计划。确认当天已有记录时先展示原记录，仅点「再记一次」才创建新 ID。每次确认生成 operationId，重试复用，processed 仅保存操作 ID 和结果 ID，不能存答案或原文。删记录同步清理相应键。计划日期过后显示「改期／去过了／撤销」，不会自动进历史。目录下架后读快照，停止新安排。

## 5　内容与手账 F04、F05、F08

- **时间标签**　先过滤未审核、取消、结束或超出 reviewBy 的活动。未来显示「提前知道」，按开始升序放最后。正在展出且距离结束不超过 72 小时显示「还有机会」，按结束升序；其余当前项按编辑顺序。活动仍在展期与此刻可进场分别计算。未来活动可收藏和计划，不能当作此刻的建议。
- **内容校验**　编辑条目须有来源、核实日、复核日、亮点、费用或待确认说明。限时展演需起止时间和场地，核验开放窗口不越界。未知信息直说待核，不填免费。电影按作品 ID 合并标签，场次单独列出，保留各自的场地和来源。没有可核实内容时隐藏该组。示例数据与真实目录用构建开关隔离。
- **手账**　Visit 即唯一事实源。默认按 snapshot、日期章、decorationSeed 本地排版。关闭再打开不重新随机。照片经用户主动选择后保存本地持久文件，失败则保留原票和文字，提示重新选图。替换成功后再清旧文件。未写感想时不填模拟第一人称。
- **日历**　按北京时间日期键查本地复核表，显示当日农历、节气、文案及一枚民艺图。无表时只显公历和可用文案。启动、回前台和跨日刷新。图画里的示意邮戳不可显示为到访日期。
- **存储**　建议键 zaiganma.state.v1，集中读写一个版本化对象。先校验 revision 与新状态，持久化成功才更新界面，失败保留旧值并提示重试。损坏时不静默覆盖。照片独立存储。取消私人收藏或完成后若无当前票，移除不再引用的 personal 原文；有历史时仅保留用户可见的手账快照。提供「清空本机数据」二次确认，写明无云同步、清理设备数据可能丢失。无自动上传、定位和剪贴板读取。日志不含私人内容。

### 展示与事实来源

1. explore 使用分类参数复用同一列表。先按稳定 ID 去重，电影以 film.workId 合并，按场馆、开场时间去重场次。片长只描述影片，推荐含映后交流的场次时用完整时长。电影和固定演出以未开场且在所选时间窗内能结束的场次参与「此刻」，替代普通展览的开放窗口判断。无场次的电影条目可收藏，不能生成有确定场次的计划。展示预约情况与用户计划分离。
2. 卡片用 editorial.hook 作具体看点，缺失回退已审核的 highlight，详情用 cue 作观察动作。evidence 保存出处或展品说明。个人理由由本次匹配即时组装，不能写死在编辑数据。关推荐后保留编辑理由、客观条件，隐藏个人理由。先选一条时间标签，再按编辑顺序取仍有效的 badges 补至最多两个；过期热度和无出处口碑都不展示。
3. 回顾按 Visit.day 的年月检索本地票根，先按 day 降序，再按 createdAt 降序。默认最新一条，切换不改数据。显示 actualTitle、actualVenue，空值回退 snapshot，不回填未确认的计划日期。感想只引用 note 原文。跨月编辑、删除时重新计算；零记录不展示数量或分母。
4. 详情按钮从 tickets 派生「想去／已收藏／已决定」，历史独立显示访次入口。去过后「再去一次」生成新的计划或明确确认后的新经历。对过去活动补记校验当日有效性；无可靠日期证据时允许作为私人记录，不标成已核验场次。

## 验收用例

| ID | 操作或固定输入 | 必须看到 |
|---|---|---|
| T01 | 首次跳过，不选条件，取一张再重启 | 可得到建议，无强制问卷、无到访 |
| T02 | 15 分钟、精力 1，池内 10/1、30/1、10/3、未知/1，意外拉满 | 只出 10/1，清楚说明仅此一条 |
| T03 | 熟悉散步、陌生展览均合格，独立重置轮次后分别设 0 和 100 | 依次选散步、展览；仅改画风或 MBTI 结果不变 |
| T04 | 关闭画像，固定随机序列，替换问卷答案再试；随后删除画像 | 结果相同，原答案删除，票与手账仍在 |
| T05 | 快速双击取票、后台切回、轻拖回弹、点展开 | 同一个 ID，零收藏、零计划、零经历 |
| T06 | 收藏、决定、改期、撤销 | 只有一份当前票，回到想去，无日期戳 |
| T07 | 直接决定，隔天打开，撤销且不收藏 | 没有缺席记录，也没有新增心愿 |
| T08 | 确认去过连续点两次，拒绝照片，重启 | 一页带日期手账，无照片也可读 |
| T09 | 补记第二次到访，删除其中一次 | 另一张存在；未来日期被拒绝 |
| T10 | 同一片三标签、即将结束展、未来展、已结束展 | 影片一条、临期有标签、未来排末、已结束不推荐 |
| T11 | 末次开放不足所需时长，随后跨过结束时刻 | 前者只可浏览，后者退出清单，历史快照仍能打开 |
| T12 | 空心愿、粘贴同一链接两次、限时抽取、补齐信息 | 引导添加、去重、说明缺失项，补齐后可抽 |
| T13 | 存储写入失败后恢复，复用同一确认操作 | 无虚假成功，重试只存一条 |
| T14 | 无网、日历表缺失、卡图缺失、窄屏大字 | 公历可读、通用票面可用、按钮可达 |
| T15 | 三个合格条目连续换四次 | 前三张不同，第四张不紧邻复现 |
| T16 | 核对运行包、清空本机数据后重启 | 不含参考截图或演示场次；无残留私人文字与照片 |
| T17 | 暂停一个兴趣，恢复，再删除并冷启动 | 暂停不匹配，恢复可用，删除后答案和理由均不复现，其他标签保留 |
| T18 | 滑条 0→50→100，尚未取票；关闭推荐后再连抽 | 拖动不出卡；首张无画像推断，第二张仅相对上张类别探索 |
| T19 | 关闭推荐后看同一展览，检查影片过期口碑和重复场次 | 编辑看点保留，个人理由消失；列表最多两标签，失效项消失，场次去重 |
| T20 | 翻面、换画风、只收藏或计划；补记上月，再改成本月 | 前四项不写经历；回顾只按实际月份展示一次 |
| T21 | 分别构造零、一、多条经历并删除最后一条 | 空白可关闭，单条不催促，多条可切换，无统计压力或虚构心情 |
| T22 | 填 MBTI 但无来源，或关闭单独开关；P2 再撤销已批准规则 | P0 固定随机数时结果一致，P2 撤销即失效，原收藏不变 |

## 6　开发顺序

1. **一条走通**　建三页、内置三条日常小事，完成取票→想去→决定去→去过→重启回看。先跑 T01、T05–T09。
2. **让选择可信**　问卷、偏好、随机、导入、时效与南京列表。用固定时钟和随机序列跑 T02–T04、T10–T12、T15。
3. **让内容可交付**　接入成品、日历、真实照片和异常恢复。P0 跑 T01–T19 及 T20、T22 的基础部分，P1 加跑跨月与 T21，P2 验证规则撤回，记录机型、构建版本、截图、失败原因。缺少真机或平台资格时明确写未测，演示通过与正式发布分开记录。