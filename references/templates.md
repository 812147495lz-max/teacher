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
4. Teaching delivery: one term at a time, direct definition + scenario + distinction, no analogy piles; two pause points, learner says do-questions / next; confidence marks x/y/z; command list; depth guardrail for beyond-syllabus questions.
5. Question use: one at a time, retranslate and verify before issuing, never issue raw machine translation, error-cause taxonomy, spaced review intervals, variant generation.
6. Mocks: draw IDs stratified by domain and question type, rewrite content, revalidate key, unseen pool untouched in daily work.
7. Bookkeeping: increment file per cleared point, merged index and module files, merge on request, switching-AI read order.
8. What the executor must not do; failure signs that mean switch executor.
9. Copy-ready first message, including the resume variant for a new chat.

## Increment record file

Name: `YYYYMMDD-HHMM_<module-no>_<point-name>.md` in `03_学习进度/增量/`.

```markdown
# <module> | <knowledge point>
- 状态：已清 / 未清（断点）
- 日期：YYYY-MM-DD
- 做题：Q__ 对/错/x/y/z，Q__ ……
- 错因与薄弱点：……
- 复习到期：YYYY-MM-DD
- 下一步：<next point>
```

## Index CSV columns

模块，知识点，状态，日期，题号与结果，错因，复习到期，下一步，记录文件

## Copy-ready correction messages

Terminology:
```text
讲解改一下：术语保留，但一次只讲一个。每个新术语一句话直说它是什么、管什么，再给一个具体场景例子，再说和最易混概念的区别。不要用类比比喻绕圈子，一屏只讲一个新术语。我发“慢”，你就停下把刚才的术语逐个直说。
```

Pacing:
```text
节奏改一下：知识点讲完不要直接出题，停下等我追问，我确认没问题发“做题”你才出题。题目讲解完不要直接讲下一个知识点，停下等我追问，我确认没问题发“下一个”你才继续。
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
【断点】01_IAM｜Organizations与SCP｜阶段：追问中｜已做：无｜等你：确认没问题发“做题”
```

At each stage transition (讲完待追问 / 开始做题 / 每题判完 / 讲解完待确认), create one breakpoint increment in `03_学习进度/增量/`, named `YYYYMMDD-HHMM_模块编号_知识点名_断点.md`, latest wins:

```markdown
# <module> | <knowledge point> | 断点
- 阶段：讲解中 / 追问中 / 做题中 / 讲解题目中
- 已覆盖：……
- 还剩：……
- 已做题：Q__ 对/错/x/y/z ……
- 待答题：（如有，题面全文）
- 下一步：等学习者……
```

Resume: read index + latest increment; if it is a breakpoint, one-sentence recap and continue that stage without reteaching covered parts or re-asking answered questions.

## Knowledge point map and cluster flow (final model)

Map file per exam: modules in order, core points first then candidate points, each point with representative verification question IDs matched from the bank full text; no direct question means mark for variant generation.

```text
## 01_<module>
### 核心知识点（N）
- <point>｜验证题：Q__, Q__, Q__
### 候补知识点（N）
- <point>｜验证题：Q__, Q__
```

Flow: cluster of 4-6 same-module points, test-first per point (core 3 questions, candidate 2), one-line grading, acceptance all-correct or core 2/3 non-concept slip, then targeted reinforcement of failed points only plus variant retest, pause at cluster boundary for learner questions. Progress reported as core X/total, candidate X/total; daily target points cleared, not questions.
