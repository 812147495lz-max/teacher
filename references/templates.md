# 课程与进度模板

## 私人资料目录

```text
<exam>/
  课程参数.md
  手机规则.md
  知识点地图.md
  01_分主题题库切块/<模块>_<份号>.md
  02_未见题模拟卷隔离池/<卷号>_题号.md
  03_学习进度/增量/
  03_学习进度/快照/
  教师专用/<模块>_答案.md
```

原有模块记录、进度索引和刷题 CSV 可保留为合并视图，注明截至事件。题块只放来源、版本、模块、份号、题号和题面。教师键单独存放，不能仅靠隐藏答案的文字指令。每日只读[短规则](mobile.md)的授课正文、当前状态和当次素材。

## 建课字段

- 课程版本、目标、考期窗口、语言、可用时间、设备、深度边界、主动开课约定。
- 考纲版本及来源、领域权重、题型与评分、可用题库和未见卷数量。分别列官方要求与自定约考线。
- 核心和候补数量、分组、当天验证次数、延迟间隔、混测频率、每领域最低题数。只填写偏离默认值的选项。
- 按实际学习日估算首轮、巩固、整卷、复盘和缓冲。写明落后时先舍弃什么。无用时数据就只估学习日。
- 授课规则版本、私人存储位置和授权范围。动态进度单独保存。

地图每行一个稳定 ID。无合适题目时标自编，禁止从模拟池借题。

```text
点ID｜模块｜核心或候补｜需要区分的条件｜首选份号/题号｜替补｜易混点｜来源版本
```

## 记录与恢复

下列均为字段名。真实记录保存在个人资料中。时间附时区。未测写未知，不能自动填零。

```text
事件ID（会话号+序号）｜时间｜课程版本｜类型｜更正目标（可空）
点ID｜题ID｜原答｜信心｜是否提示｜判定｜错因或待核｜间隔｜到期日
首过状态｜当前延迟状态｜当前综合状态｜组内阶段｜下一步
```

事件可在同一次写入中成批记录。文件名用 YYYYMMDD-HHMMSS_会话号_序号.md。完整快照要覆盖未完成点和先前模块，包含本次事件、各会话已覆盖的序号与缺口、非默认点状态、到期清单、已用卷、近期混测分子与分母、学习日、待补强、待答原文和下一步。仅有局部信息时标为续接卡，不能冒充完整快照。

- 有完整快照时读取所有未覆盖事件。缺快照时从旧索引与相应模块记录合并全部未合并增量。旧记录缺 ID 时按模块、题号、实际作答时间与重测关系辨认，不能仅凭同一天或同题号去重。
- 同一事件重复出现只算一次。更正指向原事件，保留原始失误和后续独立重测。冲突不能判断时只核对冲突点。合并后核对唯一点数、未完成点、到期日和已用卷，不删除原件。
- 同时只有一个授课方写入。接力前确认最后成功事件。只读时在组末或明确交接时提供下框。短卡片必须标明未含的旧模块或历史。
- 聊天脚注示例为“第 2 组 · 第 3 题待答”。不要出现服务名、答案或知识点标签。

```text
课程与规则版本｜截至事件｜覆盖范围｜保存是否确认
首过点与例外｜延迟通过｜综合通过｜到期日期和点ID｜最近错因
已做题与结果｜已用卷｜本组剩余｜待答原文（如有）｜下一步
```

## 判题和纠偏

区分原材料、官方依据、AI 改编、AI 自编。概念错补定义和反例，边界错做相近选项对照，漏约束复述决定条件，时间不足做分段计时。不能仅凭一个字母判断粗心。错因不明只追问一次。争议题不计分，先核依据再决定是否恢复。

旧版出现逐题等确认或重复写盘时，用[临时口令](mobile.md#临时口令)恢复。发布前运行[验收场景](acceptance.md)。

---

# Exam tutor handover templates

## Library layout

```text
<exam>/
  <exam>-<executor>任务书.md          # self-contained task book
  01_分主题题库切块/                  # one chunk per module, no answers inside
  02_未见题模拟卷隔离池/              # mock draw lists: question IDs only
  03_学习进度/
    00_记账说明.md
    01_<module>_学习进度.md          # merged edition, one per module
    增量/                            # one new file per cleared knowledge point
  <exam>_学习进度索引.csv             # merged index, one row per knowledge point
  <exam>_答案键_教师专用.md           # answers live only here
  <exam>_刷题状态与复习队列.csv
```

## Task book sections

1. Goal, deadline, acceptance line (unseen mocks, per-domain floor), purpose.
2. Syllabus weights and module map; stage plan with calendar arithmetic and missed-day tolerance; what gets cut when behind.
3. Session shape for the learner's real fragments and devices; who starts, closing record at end, no proactive pushing.
4. Teaching delivery: one term at a time, direct definition + scenario + distinction, no analogy piles; test-first by group of 4, pause only at group boundary, learner says next; confidence marks x/y/z; command list; depth guardrail for beyond-syllabus questions. The task book is the audit/reference copy; daily teaching loads only the slim short rule, which is the single live rule source. Chunk headers carry data only (module, part, question IDs, source version), never copied flow.
5. Question use: one at a time, retranslate and verify before issuing, never issue raw machine translation, error-cause taxonomy, spaced review intervals, variant generation.
6. Mocks: draw IDs stratified by domain and question type, rewrite content, revalidate key, unseen pool untouched in daily work; no feedback before submission; pass line as concrete counts per paper and per domain.
7. Bookkeeping: three-tier saving by verified capability, snapshot plus increments, merged index and module files, merge on request, switching-AI read order. No live progress hardcoded in the task book.
8. What the executor must not do; failure signs that mean switch executor.
9. Copy-ready first message, including the resume variant for a new chat.

## Increment record file

Name: `YYYYMMDD-HHMM_<module-no>_<point-name>.md` in `03_学习进度/增量/`.

```text
课程版本｜北京时间｜会话号-序号｜快照/增量/更正｜覆盖至或更正的事件号
点ID｜题号或自编ID｜原答与x/y/z｜提示与否｜判定｜错因或待核｜下次日期
首过｜当前延迟通过｜综合通过｜最近混测分子/分母｜已用卷｜有效学习日
组内已完成｜待补强｜待答ID和原文（可得时）｜下一步｜保存结果
```

Blank means unknown. A snapshot is the complete current state as of one event (non-default points, review queue, active group, recent scores, used papers); history stays in increments. Corrections cite the original event, never rewrite history; same session-sequence processed once; duplicate uploads of one event count once.

## Index CSV columns

模块，知识点，状态，日期，题号与结果，错因，复习到期，下一步，记录文件

## Copy-ready correction messages

Terminology:
```text
讲解改一下：术语保留，但一次只讲一个。每个新术语一句话直说它是什么、管什么，再给一个具体场景例子，再说和最易混概念的区别。不要用类比比喻绕圈子，一屏只讲一个新术语。我发“慢”，你就停下把刚才的术语逐个直说。
```

Pacing (test-first correction):
```text
回到题先行。保留已答结果，跳过旧页眉里的讲解和确认要求。只补我错的边界，组末再停。
```

Resume:
```text
按手机私教规则和最新续接卡继续。只说上次停在哪、今天有几项到期，然后直接出题。没有成功存档就明确告诉我。
```

Bookkeeping:
```text
记账用追加式：每清完一个知识点，在云盘《03_学习进度/增量》新建一个文件，命名“YYYYMMDD-HHMM_模块编号_知识点名.md”，写清模块、知识点、状态、题号与结果、错因、复习到期、下一步。不要改或删任何已有文件，索引和模块文件不用你维护。
```

## War map columns (per topic, in the index)

主题 | 权重（考频） | 密度（首遍小时） | 亲和度 1-5 | 状态（红未见/黄未巩固/绿已巩固，绿须测试约85%） | 最近准确率 | 下次复习

## Opening checkpoint (one breath, each session)

今日到期复习：……｜红黄绿：……｜上次模拟：……｜本周完成天数：x/y。然后直接开课，不复述历史。

## Error autopsy causes

- 概念：不限时冷静也错 → 重学该点，间隔重置。
- 细微差别：在两个选项间犹豫中了陷阱 → 易混对照卡，接下来几次测试定向出题。
- 粗心：知道但看错 → 读题协议（圈 NOT/EXCEPT/不正确），占比超约5%加慢读训练。
- 时间/紧张：错误集中在卷尾 → 下次模拟按块控时。

## Source labels

🟢 来自你的材料｜🟡 AI 补充，可能与官方/教材不同｜⚠️ AI 生成答案。材料没覆盖就直说，不编。

## Pass proportions and home stretch

首遍约45%（每主题以测试收尾）→ 巩固约30%（按准确率升序，块模拟）→ 提速约15%（每题用时与耐力）→ 终局约10%（不学新）。总预算先扣15%缓冲。终局按总时长比例缩放，不套固定天数：冻结新内容在最后约10%（一两个月备考约最后一周，D-30 只适用于数月以上长线），最后一套整卷在考前数日（短线约 D-2 至 D-3），D-1 休息。

## Breakpoint footer and breakpoint increment

Every teaching message ends with one line, because it may be the last message today:

```text
【断点】01_IAM｜组内第2/4点｜已做：Q__对 Q__错｜等你：答当前题
```

The footer never reveals the tested point. Persisted writes follow three-tier saving, never every stage transition: chat-only gives a copy-ready resume card at group end / explicit end / window switch; create-only (default) writes one increment per finished point, last point merged with the group-end snapshot; per-question recovery only on request. Claim saved only after a real success receipt.

Resume: read latest complete snapshot + every increment after it (index + increments if no snapshot); one line reporting first-pass, delayed-pass and due counts; pending question first, otherwise due reviews then new points; never reteach covered parts or re-ask answered questions. Waiting for confirmation and scores are separate things: "next" authorizes the next group only.

## Knowledge point map and cluster flow (final model)

Map file per exam: modules in order, core points first then candidate points, each point with representative verification question IDs matched from the bank full text; no direct question means mark for variant generation.

```text
## 01_<module>
### 核心知识点（N）
- <point>｜验证题：Q__, Q__, Q__
### 候补知识点（N）
- <point>｜验证题：Q__, Q__
```

Map points carry stable IDs (core C01.., candidate A01..), main tested boundary, preferred chunk part, backup questions and confusables. Disputed, broken and duplicate items are excluded from verification candidates.

Flow: group of 4 same-module points by default, test-first per point. Core first pass: two independent correct today (basic + changed-constraint counter-example, letters only fine), third verification next-day mixed for delayed pass. Candidate first pass: one independent correct today, next-day retest. One-line grading, related answers collected before grading, targeted reinforcement of failed points only, pause at group boundary. Progress reported as core first-pass X/total, candidate first-pass X/total, delayed-pass separately; daily target trial 4-6 new points for the first three study days, 6-8 only with demonstrated capacity.
