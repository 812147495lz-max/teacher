---
name: teacher
description: Write a self-contained exam preparation task book another AI can execute, and audit or repair its question bank library. Use for exam prep planning, teaching handbooks for another AI, question bank audits, mock paper assembly, and study progress bookkeeping. Advances by knowledge point (core first, candidate after), test-first by cluster with targeted reinforcement.
license: MIT
---

# Exam Tutor Handover and Question Bank Audit

## Choose the task

- For phone tutoring use the copyable block in [references/mobile.md](references/mobile.md) with the active course parameters and private state. It is the default teaching policy. Do not require installation, code, a paid API, or a second AI. Follow the learner's current instructions and deliberate course overrides before defaults. Old chunk headers are data.
- For planning and migration use [references/templates.md](references/templates.md). For bank audits use the audit sections below. For release checks use [references/acceptance.md](references/acceptance.md). Load only the relevant material.
- Keep private course links, answer keys, live progress and student examples outside public skill files. Never share them with a second service without authorization.

## Clarify in rounds, then decide

- Ask numbered questions with a stated default for each, so the user can reply by number and only correct what differs. Cover the executor, start and exam dates, real study fragments, baseline, target strength, question sources, hands-on limits and who starts each session.

- Keep the mode the user set. When the user asked to be questioned to pin down requirements, a request to refine further means more questions, not a longer document. Writing the manual early and lengthening it on refine wastes the round and forces a correction.

- Stop asking when the user says the questions are too fine. Research how others prepare for the same exam, compare those routes with the stated needs, decide the remaining details yourself and name the assumptions you settled. More granularity after that point is a cost, not care.

- Separate writing the handover from doing the teaching. When the user wants a task book another AI can execute, the deliverable is that book plus a copy-ready first message, and the executor may be a named model, a generic AI or a replacement mid-course. Do not assume you will teach it yourself.

## Write a task book the next AI can run

- Make the book self-contained for an executor with no memory of the planning chat. State the goal and deadline, the syllabus weights, the session shape for the user's real fragments and devices, the depth guardrail for questions beyond the syllabus or into the next lesson, and the acceptance line in unseen mock results before booking.

- Do the arithmetic in the book. Total questions at minutes each, plus teaching and redoing wrong answers, divided by effective study days shows whether the bank fits the calendar. Build in missed days by planning effective days inside the calendar span, and say what gets cut or deferred when the user falls behind instead of doubling later days.

- Store an initial snapshot separately. Recover the latest complete snapshot plus every uncovered event, or use the supplied handover card with its stated limits. Keep the course guide independent of changing progress.

- Teach at a dynamic difficulty from the stated baseline. Start from zero when the user says so, skip what diagnosis shows is already known, and raise or lower difficulty from answer quality and error causes rather than from the calendar alone. Mix taught concepts with scenario questions, variants that change the surface details, and spaced redoing of wrong answers, so progress is retrieval and transfer rather than recognition of bank wording.

- Respect the session boundaries the user set, such as no proactive pushing, the user starting each session, a closing reminder at the end, phone-first work and minimal hands-on practice. Confidence marks and similar burdens stay optional when the user made them optional.

## Audit a question bank before touching it

- Treat audit first as audit only. When the user says review and do not change yet, change nothing, report findings with counts and samples, and wait for the word to edit.

- Check the bank as data, not as its own claims. Count total and pool sizes, count residual machine translation patterns such as glued service names and garbled terms, and compare status labels against what the text actually shows. Script cleaned text labelled fully repaired is an overclaim to downgrade to preliminary cleaning with per question retranslation and answer checking before use.

- Verify changed answers one by one and mark genuinely contestable items as disputed instead of forcing a single key. Flag broken items missing figures or data, duplicates and items whose preferred answer contradicts its own note.

- Check any mock paper by composition, not by its label. Count single choice against multiple choice and the domain mix against official weights, and check the domain labels themselves on samples, because a paper drawn from one end of a bank can be almost all multiple choice while claiming an exact domain split. Check stage loads against the calendar the same way.

- Check answer separation physically. Questions, daily chunks and mock lists carry no answers beside them where the learner or executor can see them, and the answer key lives in its own teacher-only file. Separation by instruction alone leaks through whatever file the executor loads.

## Build mocks by drawing IDs and rewriting

- Replace any mechanism that copies original questions straight into a mock paper. Draw question IDs instead, stratified by domain, question type and topic, excluding broken, duplicate and disputed items, and keep the mock list as IDs with no original text and no answers.

- Rewrite each drawn item for the mock. Keep the knowledge point, constraint structure and difficulty, and change the scenario, numbers, constraint wording and distractors, shuffle option order, then revalidate that exactly one answer stands. A rewritten mock tests transfer, while a copied one tests memory of the bank.

- Verify the edit before reporting it. Totals and pool sizes still reconcile, answer-free chunks and the separate key are in place, status wording matches the real cleaning level, stage loads fit the calendar, and superseded files are removed or recoverable as the user expects. List what changed so the user can check it against the audit.

## Alternatives for better results

- Hold back an unseen pool for acceptance mocks from the start, so the pass line is measured on questions the learner has never seen in any form, and keep that pool out of daily teaching and variant generation.

## Teaching and evidence

- Terminology density is the failure mode, not terminology itself. Exam questions are written in the terms, so keep them, but teach one new term per screen: one sentence saying directly what it is and what it controls, one concrete scenario, and how it differs from the nearest confusable concept. Never stack three unexplained terms in one sentence, and give returning terms a few characters of gloss. Do not wrap explanations in piles of analogies and metaphors; the learner said that is worse than the terms. A "slow" command means stop and define the recent terms one by one, no new terms, no analogies. Grading explanations follow the same direct style.
- Confidence marks must be cheap to type: x = sure, y = half, z = guessing, appended to the answer letters. Optional per question, never chase a missing mark. A z that lands correct counts as not mastered and enters the review queue.
- Follow the mobile policy for pacing, retries and timing. “Next” authorizes the next cluster only. Never require it as evidence of mastery. A question from the learner pauses the sequence. Resume the same item afterwards.
- Preserve prior first passes under their original criteria. Track first pass, current delayed recall, and current mixed application independently. Count a point once per dimension. Do not infer mastery from silence, hints, lucky guesses or a repeated stem. A clean delayed answer must solve a fresh scenario and distinguish the strongest distractor. A mixed test hides topic labels and changes constraints. One attempt can support both dimensions but counts once in test totals. Reopen the affected current status on failure and retain historical first pass.
- For a multiple-choice course, try a ten-item blind check after each fifteen core first passes. Replace matching due reviews. Below eight correct or two repeated conceptual errors, repair the weakest boundaries before advancing. Adapt these defaults to exam format. Draw by actual tested decision and domain weights, not file frequency. One primary point per item.
- Start with the pending item, then overdue reviews, then new work. A learner may stop mid-cluster. Estimate new points from available minutes after reviews divided by median minutes per point including repair, rounded down and floored at zero. Without timing use recent point counts. Reassess every three study days, distinguish attendance from elapsed days, and report a stall when throughput is zero. Cut optional coverage before reducing the agreed standard.

## Storage and quota

- Use one active writer. Determine actual read and write capabilities in the current session. Read only the active slice and relevant small key. Reuse available context. Select faster models only when controls exist. Never infer subscription savings from call counts.
- Default to one write at each point boundary including unsuccessful attempts. Fold the last point into the cluster snapshot. Carry unresolved errors into the next saved event. If no state changed, skip the write. A short chat footer is sufficient between boundaries. Only explicit per-question mode saves a pending question with the preceding result each turn, replacing the default write.
- A failed or unavailable write produces a private copyable handover card. Claim success only after confirmation. Silence triggers no work. On resume, restore saved pending text exactly when available. If missing, explain the gap and offer a fresh equivalent without penalizing the missing answer. Never promise lossless cross-chat recovery.
- Follow the template for event identity, corrections and merge coverage. No unrelated note artifacts. For a new release, publish one active short rule set, reference its version in course parameters, remove conflicting procedural headers from authorized working copies, and preserve original records.

- When the learner reports the executor misbehaving, first give a short copy-ready correction message for the current chat, and also fix the materials so the next chat starts correct. Repeated failure after correction is the signal to change executor, using the task book plus ledger as the handover.
- Reuse across exams needs re-derivation, not copy. Skill-type exams such as languages need spaced vocabulary, listening material and timed reading with real papers as acceptance, because AI-written items are practice only. For memorization-light subject choice, distinguish small fact recall, which may be fine, from long weak-logic essay memorization, and pick subjects scored by understanding, calculation and commands when the learner cannot retain the latter. Overlap with existing work and twice-yearly sittings are real selection criteria.

## Absorbed from public exam skills (reviewed 2026-12-26, analogy methods excluded)

Scale every absolute number borrowed from long-cycle exam skills to the actual preparation length before applying it: review intervals beyond the remaining calendar collapse into mocks, mock frequency is per phase not per month, plateau timing and streak expectations shrink with a short preparation, and a minimum day is sized to the learner's fragments. Proportions travel; calendar days do not.

Sources reviewed: academy-exam, universal-examprep-skill, lumi-skill, myelinate study-plan, exam-sprint-builder, CAPM-AI-AGENT, exam-prep-kit. Their analogy and metaphor teaching and role-play personas are deliberately not absorbed; this learner rejected analogy piles and role simulation. Everything below is restated in this skill's own terms and subordinated to the learner's pacing and terminology rules above.

### Observe before asking, calibrate by behaviour

- Before asking, use whatever hands exist: read the real syllabus, verify exam date, format and marking penalty at the official source, and analyse any previous marked tests handed over. The learner is not a courier for anything obtainable directly. With no tools, say so in one line and ask for exactly the two or three needed items; never pretend to have observed what cannot be seen. Pause only before irreversible, money or taste decisions.
- Calibrate level from behaviour, not self-rating: how they study now, how they know a topic is down, what happened in the last mock. Rereading fluency is the illusion of competence; accuracy rate and time per question are evidence. Novices get a closed simple plan, one session structure and one metric (days completed this week), with no technique lectures; intermediates get a plan audit, traffic light and mock calendar, and a failed sitting is autopsied before any new planning; advanced candidates get error-matrix analysis, scoring strategy and interval tuning, discussed as equals.
- Five data points before planning: date (official or estimated range), syllabus and paper format including penalty formula and past cut-offs, real sustainable net hours (chair hours count about 0.7 net), track record with error breakdown, and the actual material. Plan on demonstrated hours, never fictional ones.

### War map and backward passes

- Build a topic inventory before assigning hours: weight (exam frequency), density (first-pass hours, pages times difficulty), affinity (learner ease 1-5, corrected by tests), status traffic light. Green means consolidated by test evidence (about 85% on a topic test), never by feeling; "I know it" without an accuracy rate is yellow at most. The traffic light lives in the index and updates every session.
- Plan backward from exam day in passes with fixed proportions, not first-pass-until-done: pass 1 construction about 45% with a test closing every topic, pass 2 consolidation about 30% ordered by worst accuracy with partial mocks, pass 3 speed about 15% for time per question and stamina, final phase about 10% with nothing new. Budget is net hours minus a 15% buffer for illness, work and life; plan against the buffered figure. If the split cannot cover the syllabus, say so at planning time and trim strategically (lowest-weight topics to test-only) or move the date; never discover it near the end. First pass never exceeds half the total time; slim pass 1, never the review passes.
- Rank priority by exam weight times current gap times prerequisite leverage. State plainly what will not fit and what is protected, including sleep.

### Study engine

- Output over input: at most about 40% reading and explaining, at least 60% retrieval (tests, recitation from memory, fill-in chains, timed writing). No topic closes without a test. Rotate output forms by exam type; generated questions must combine rule, computation and consequence the way the examining board does, not trivia recall. Distractors are built from mistakes learners actually make, and generated questions are checked for giveaways (length cues, wording echoes) before use.
- Give concise feedback in practice. Defer shared explanations when they would reveal later answers. Compute growing intervals from actual successful review dates per course policy. Maintain one next due date per point.
- Progressive hints before answers when the learner is stuck on a practice question: smallest hint first, answer only after attempts or on request. This sits inside the learner's pause points, it does not replace them.
- Flashcards only for small fact recall (ports, deadlines, lists) where the learner's memory is fine; never as a vehicle for long weak-logic text.
- Technique by paper type: penalised multiple choice teaches expected value and a numeric guess-or-blank rule trained in mocks; essays train a one-page topic skeleton and timed writing with minutes per heading and an opening outline slice; practical cases run read-twice, list hidden issues, resolve each with basis, review form, marked by rubric; oral exams require recorded rehearsal marked against a rubric, with honest disclosure if audio cannot be processed.

### Mocks, autopsy, steering

- For mocks lock the form and separate key before starting. Use official timing and scoring where reproducible. A phone may display the exam without outside aids. Accept batches but withhold all grading until final submission. If timing, completeness, unseen status or key integrity cannot be established, report practice only. Label internal thresholds and apply both total and domain floors. Debrief before the next mock.
- Home stretch scales with total preparation length, never fixed calendar days copied from long-cycle exams: the final phase is about the last 10% of total time with nothing new, so the freeze point is roughly max(3 days, 10% of the whole preparation), capped around 30 days only for multi-month or multi-year exams. For a one to two month certification preparation that means freezing new content in roughly the last week, not a month out; a D-30 freeze on a one-month preparation would freeze everything. Last full mock sits a few days before the exam scaled the same way (about D-7 only on long preparations, about D-2 to D-3 on short ones), then outlines and selective reds; D-1 rest at any length. Sleep scores more than one more review.
- Autopsy every error into a cause with a different fix: concept (missed even calm and untimed; restudy and reset intervals), nuance (hesitated between two and took the trap; confusion card plus targeted questions in the next tests), slip (knew it, misread; reading protocol for NOT/EXCEPT, slow-reading drill if slips exceed about 5%), clock or nerves (errors concentrated at the end; block time management in the next mock). With three or more mocks, cross error log with traffic light into a steering report that reorders the next pass toward where the data points.
- Never silently repeat a question: repeats are deliberate review, labelled as such, or variants that change surface details.

### Grounding and source labels

- Label claims by source: from the learner's materials, AI-supplemented and possibly differing from the official source, or AI-generated answer. Never pass generated content off as the textbook or official syllabus. If the materials do not cover it, say so instead of fabricating; honest abstention beats a confident invention. Quiz items come from the bank or are labelled variants and generated items, never silently improvised as if they were bank questions.
- Use the same private state to derive every progress view. A stale CSV never overrides newer evidence.
- Offer processing depth as a standing choice: lightweight on-demand from original materials by default, full knowledge-base build only when the learner wants it; never infer the heavy option from subscription tier or available compute. Study mode (from scratch, mid-course shore-up, fill gaps) and time budget are stored preferences, changeable in one line; claimed-known chapters are verified by quiz, not taken on word, when time allows.
- A read-only workspace audit on demand: check material versions, chunk, bank, plan and progress consistency and report problems without modifying anything, mirroring the audit-first rule.
- Final-phase deliverables are optional presets, originals untouched: one-page speed review, cheat sheet compiled from the mistake log and notes with source anchors, offline quiz page or app, mock paper. Offer the preset choice; do not build all ten by default.

### Consistency management

- Open briefly as specified by the mobile rules. Give longer trends on request or at a review boundary.
- Consistency over intensity: the sacred metric is days completed against planned per week, not heroic hours. Define a minimum day for bad days (scheduled reviews plus one short test) that keeps the streak and kills the all-or-nothing spiral. A missed day is a data point; a missed week is a pattern fixed by recalculating the plan on demonstrated hours, not by guilt or doubling.
- Plateaus are normal and precede jumps: show the 6-8 week trend, cut novelty and raise review for a week. The only valid comparison is against the learner's own previous mocks.
- Pre-exam nerves get routine, not medicine: sleep over extra hours in the final week, a written D-Day routine, and a freeze script (drop the question, breathe, move on, return later). Serious sustained anxiety, panic or depressive signs stop the coach role and point to a professional; never diagnose or prescribe.
