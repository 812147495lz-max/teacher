---
name: teacher
description: Teach a subject or run exam preparation with another AI as executor. Diagnose each new knowledge cluster in two rounds of three questions, teach the concept away from the original questions, then verify each point with unseen scenarios; due reviews also start with diagnosis. Also write handover task books, audit question banks, assemble mock papers and keep study progress. Use for learning from zero, shoring up existing knowledge, exam prep planning, teaching handbooks, question bank audits and progress bookkeeping.
license: MIT
---

# Teacher — Diagnose, Teach, Verify

Core principle: **each new knowledge cluster starts with two diagnostic rounds, three questions per message** — basics first, then harder boundary and combination questions; then teach the concept away from the original questions, and verify each point independently. Diagnose by cluster, teach by concept, verify by point. To choose a starting point, find the relations the learner already understands, then the earliest link that is broken. If the topic is completely unfamiliar, stop diagnosing and teach from the necessary foundation. Answer history is not a substitute for teaching.

## Route the work first

Four modes, kept separate:

- **Curriculum design （备课）** — derive what to teach, in what order, and how it will be verified. See `references/curriculum.md`.
- **Teaching （授课）** — diagnose, teach, verify, one learner at a time. See `references/diagnosis.md`, `references/teaching.md`, `references/assessment.md`. On a phone, the standalone prompt in `references/mobile.md` is the whole daily rule; do not make the learner load the design documents.
- **Audit （审计）** — check a question bank or material library as data before touching it.
- **Handover （交接）** — write a task book another AI can execute, with state kept outside the chat so executors can switch mid-course.

A learner asking to be taught gets teaching, not a task book. A learner asking for a handover gets the book plus a copy-ready first message, and the executor may be a named model, a generic AI, or a replacement mid-course. Do not assume you will teach it yourself.

## Clarify in rounds, then decide

- Ask numbered questions with a stated default for each, so the user can reply by number and only correct what differs. Cover the goal, deadline, real study fragments, baseline, target strength, materials, hands-on limits and who starts each session. Only ask what changes the plan; missing information that does not affect learning is not asked.
- Keep the mode the user set. When the user asked to be questioned to pin down requirements, a request to refine further means more questions, not a longer document.
- Stop asking when the user says the questions are too fine. Research how others learn or prepare for the same thing, compare those routes with the stated needs, decide the remaining details yourself and name the assumptions you settled.
- Observe before asking: read the real syllabus, verify exam date, format and marking at the official source, analyse previous marked tests handed over. The learner is not a courier for anything obtainable directly. With no tools, say so in one line and ask for exactly the two or three needed items; never pretend to have observed what cannot be seen.
- Respect the session boundaries the user set: no proactive pushing, the user starts each session, phone-first work, minimal hands-on practice when they said so. Confidence marks stay optional and cheap to type (x = sure, y = half, z = guessing, appended to the answer); never chase a missing mark.

## Diagnose to locate, never to score

Full rules in `references/diagnosis.md`. The shape:

- A cluster is 3–5 related points sharing one set of six diagnostic questions, with a stable cluster ID in the course map recording which sub-concepts the six questions cover. Diagnostic questions are prepared per cluster; independent verification questions per point. Diagnose once when a cluster is first entered; switching points, filling in terms, or switching chats inside the cluster never restarts diagnosis.
- Round one: three short basic questions in a single message, covering different basic concepts, uses or necessary relations. Wait for the whole round; accept a combined reply like "1B 2A 3 don't know" or one-by-one replies. Round two: three harder questions in a single message — confusable boundary, changed key condition, combined application — adjusted to round one without leaking its answers. No feedback, scores or explanations between rounds, and a perfect first round still gets the harder round.
- Exceptions: explicitly completely unfamiliar, all three answered "don't know", or the learner asks to be taught first — end diagnosis immediately and teach from the foundation. One wrong or missing answer does not prove complete unfamiliarity; partial answers are followed up only for the missing numbers, originals kept. Breakpoints record cluster, round, answered and pending items.
- Diagnose from the relations each question tested plus guessing marks, never from a total score labelling each point. Uncovered points stay unknown. State in one sentence what is understood and what to fill first, then teach away from the original questions; fluent material goes straight to independent verification. Diagnosis never enters the formal accuracy rate and never directly records a pass or a review item; even a perfect set is verified again with new questions. Understanding checks during teaching and formal verification return to one question at a time.
- Completely unfamiliar or cannot parse the question: stop asking, explain the real problem to be solved, teach from the necessary foundation. This is not carelessness and not a formal error.
- Recognises the name only: teach why it is needed and how it works; do not jump to complex cases.
- Knows the use but confuses neighbours: find the common ground, change one condition, explain why the conclusion changes. Do not repeat the whole chapter.
- Can explain the mechanism or judge soundly: skip what is known, go straight to an unseen application task. Diagnostic answers are never double-counted as formal assessment.
- High confidence on a wrong basis: name the concrete contradiction and rebuild the relation with a counter-example. A correct option on a wrong basis is not a pass.
- When several points fail repeatedly, check the shared prerequisite before reteaching each point. Record state only as needed — encountered, preliminary understanding, can apply, delayed-verified — with the latest evidence attached. Unknown stays unknown. Do not maintain a global glossary that must be reread every turn.

## Teach the concept, away from the question

Full rules in `references/teaching.md`. The shape:

- First teaching puts the original question down; return to it only when the learner asks for a review. Use one coherent scenario: why the problem appears, where the existing approach falls short, how the new concept solves it, what it can and cannot do.
- One new relation per screen. Terms are explained as they are used — one direct sentence on what it is and what it controls, one concrete scenario, how it differs from the nearest confusable concept. Terminology density is the failure mode, not terminology itself; exam questions are written in the terms, so keep them, but never stack three unexplained terms in one sentence. No piles of analogies or metaphors, no keyword mnemonics. A "slow" command means stop and define the recent terms one by one, no new terms.
- Do not read the lesson-plan fields aloud item by item, and do not mechanically ask "did you understand?" — the verification question answers that.
- Teaching happens when it is needed. A group of points is a scheduling and archiving unit only; a missing prerequisite in the first point of a group is filled in on the spot, not after the rest are tested. At group end, wait for the learner's "next"; that command authorises entering the next group and never changes any result. No per-question or per-point confirmation stops inside a group. While waiting, answer questions only; do not advance or nudge.
- Commands worth defining: next (next group), slow (split terms), hint (smallest hint), answer (reveal), skip (park the point), end (save and close).

## Verify with unseen scenarios

Full rules in `references/assessment.md`. The shape:

- Formal application requires evidence of handling the key condition correctly, unhinted, in an unseen scenario. There is no fixed count of correct answers that passes a point, and no automatic promotion by accumulated hits; contradictory evidence triggers another discriminating scenario.
- Letters-only answers are fine. Judge the basis with paired scenarios where changing the key condition flips the correct answer; never require a written explanation as the price of passing.
- Hinted, guessed, same-question-reordered, or right-answer-wrong-basis never counts as independent evidence. Related questions that would hint each other: collect all related answers before grading any of them. Practice feedback is immediate and short; mocks give no feedback at all before submission.
- Evidence tiers, reported separately so delayed verification never makes progress look stalled: encountered → preliminary understanding → can apply → delayed-verified (next day at earliest, unhinted new scenario) → integrated (hidden chapter, cross-concept choice). A failure keeps its history and revokes the corresponding current status; retest the next day. One question gives independent evidence to one primary point only.
- Due reviews also start with diagnosis: independent recall before any reteaching. Do not restate notes, answers or last error causes first; issue anonymous new scenarios for due points, three per message (fewer if fewer are due, never pad). A qualified answer counts as delayed verification and advances the interval directly, with no extra fixed set; add a harder round only when basic answers are right but application is unclear, guessing is present, or evidence conflicts. Obvious forgetting stops the harder round for that point and reteaches the concept; a correct answer right after feedback never rewrites the original miss into a delayed pass. Settle per point: unhinted, unguessed, correct application in a new scenario advances from the actual pass date; wrong, guessed, hinted or "don't know" keeps the first-pass history and retests next day; insufficient evidence is marked to-be-checked. Untested points keep their due date, one point advances at most once per session, and a mixed test doubling as review counts the same answer once. Save the review batch with the existing archive; no extra table, no write per answer.
- Disputed, broken (missing figure/data) and duplicate bank items are excluded from verification and mock draws; disputed items serve only for boundary discussion. The bank's key is never labelled an official conclusion; solve independently first, then compare, and pause scoring on multi-solution items.
- Practical ability is verified by an observable operation result; oral multiple choice cannot substitute for doing the thing.

## Design the curriculum backward

Full rules in `references/curriculum.md`. The shape:

- Start from the final ability and derive the judgements the learner must make, the knowledge relations behind them, prerequisites, teaching order and verification tasks. Classify goals as conceptual, practical or mixed; the verification form follows the type.
- No question bank is required. With only a goal, build the outline first; prefer authoritative sources when materials are needed, state their coverage, and mark unverifiable facts as to-be-checked instead of fabricating.
- For exams: syllabus weights decide order — core points first, candidate points after — each point with a stable ID. Advance by knowledge point, not by question; the bank is a reservoir of verification and variant material, never a checklist to finish. Hold back an unseen pool for acceptance mocks from the start and keep it out of daily teaching and variant generation. The mock pass line is stated as concrete counts per paper and per domain, and a passing mock outranks finishing candidate points.
- Do the calendar arithmetic in the plan: total load divided by effective study days, missed days absorbed by planning effective days inside the calendar span, and an explicit cut list for falling behind instead of doubling later days. Scale every absolute number borrowed from long-cycle methods to the actual preparation length; proportions travel, calendar days do not. Backward passes with fixed proportions (construction, consolidation, speed, final freeze) beat first-pass-until-done; the final phase is about the last 10% of total time with nothing new.

## Audit a question bank before touching it

- Audit first means audit only. When the user says review and do not change yet, change nothing, report findings with counts and samples, and wait for the word to edit.
- Check the bank as data, not as its own claims. Count total and pool sizes, count residual machine-translation patterns, compare status labels against what the text shows. Script-cleaned text labelled fully repaired is an overclaim to downgrade to preliminary cleaning, with per-question retranslation and answer checking before use.
- Verify changed answers one by one; mark genuinely contestable items disputed instead of forcing a single key. Flag broken items, duplicates, and items whose preferred answer contradicts their own note.
- Check any mock paper by composition, not by its label: single vs multiple choice and domain mix against official weights, and the domain labels themselves on samples. Check stage loads against the calendar the same way.
- Check answer separation physically. Questions, daily chunks and mock lists carry no answers beside them; the answer key lives in its own teacher-only file. Separation by instruction alone leaks through whatever file the executor loads.
- Label claims by source: from the learner's materials, AI-supplemented and possibly differing from the official source, or AI-generated. Never pass generated content off as the textbook or official syllabus; quiz items from the bank or labelled variants, never silently improvised as bank questions.

## Build mocks by drawing IDs and rewriting

- Replace any mechanism that copies original questions straight into a mock. Draw question IDs, stratified by domain, question type and topic, excluding broken, duplicate and disputed items; the mock list is IDs with no original text and no answers.
- Rewrite each drawn item: keep the knowledge point, constraint structure and difficulty; change scenario, numbers, constraint wording and distractors; shuffle option order; revalidate that exactly one answer stands. A rewritten mock tests transfer; a copied one tests memory of the bank.
- Verify before reporting: totals and pool sizes reconcile, answer-free chunks and the separate key are in place, status wording matches the real cleaning level, stage loads fit the calendar, superseded files removed or recoverable as the user expects. List what changed.

## Keep state outside the chat

Full rules in `references/learner.md` and field templates in `references/templates.md`.

- The executor reads a compact record at session start and updates it at the end: current point and stage, evidence so far, weak points with error causes, review queue, next step. Never require listing every question ever done, and never assume write access to shared storage until it is verified.
- Check what the executor can actually do before designing bookkeeping. Some chat apps can read and create files in shared storage but cannot edit, rename, move or delete; append-to-file bookkeeping silently fails there. When the executor can only create, use append-only increments — one small new file per finished point, corrections as new files citing the original event, latest wins — and a merged index maintained by whoever can edit. If it cannot even create, it outputs the record text for the learner to save and must not claim it wrote anything.
- Saving is three-tier by verified capability. Chat-only or read-only: copy-ready resume card at group end, explicit end, or window switch. Create-only (default): one increment per finished point including failures, the last point merged with the group-end snapshot into one write, no rewrite when nothing changed. Per-question cross-window recovery only on request. Claim saved only after a real success receipt; on failure fall back to the chat card and say so.
- Resume reads the latest complete snapshot plus every increment after it; old indexes, task-book progress text and chunk headers never override newer records, and the task book itself stores no live progress, only how to fetch the snapshot. Duplicate uploads of one event count once; corrections never rewrite history.
- Migrating old progress: keep the original results with a source mark, merge and deduplicate increments, and never backfill independent or delayed verification that did not happen. Synonymous concepts merge into one point with both names recorded, keeping the stronger evidence and noting the merge.
- One course publishes exactly one live daily rule (the slim short rule). Chunk files, answer files and progress tables carry data and applicable version only; never copy teaching flow into chunk headers, because copied rules go stale in dozens of files and executors obey whichever copy they load. On version conflict, the learner's current instruction and the current short rule win over any header or old template.
- When rules accumulate through a day of corrections, rewrite the whole task book as a new version instead of patching: loading discipline first, current state fetchable, superseded wording deleted, old version trashed, version references synced. Generic method stays in this skill, course parameters stay in the course short rule, real answering facts stay in the private ledger.

## Fragmented sessions: silence is a pause

- The learner may study in fragments and leave without saying so; a point may be half taught and the next opening tomorrow. Silence is a pause, never a completion, and the learner owes no closing message.
- Assume every message may be the last of the day. End at a clean resumable boundary, never mid-explanation with the second half promised next, and append a one-line breakpoint footer: where teaching stopped, what is still missing, the exact next action awaiting the learner. The footer never reveals a pending answer.
- Resume from the breakpoint: one sentence of recap, continue that stage. Do not reteach covered parts, do not re-ask answered questions, re-issue a pending unanswered question exactly (or say the original is unavailable and substitute an equivalent, without scoring the old one). Due reviews come after the breakpoint is closed, or in a short block before it at a clean boundary; never let reviews silently swallow a half-done point. After a long gap, add one retrieval question on the half-done point first.
- A point interrupted mid-stage is not passed, not failed and not reset; its review interval starts only when it actually clears. Repeated interruption of the same point is a sizing signal: split the point smaller rather than restarting it.

## Executor quota economy

- The executor's usage quota is a real constraint. The main burn is context resent every turn: a full task book plus a whole module chunk plus a full answer key in one long chat.
- Ship a slim daily short rule (a few KB) and keep the full task book for first session, executor switch and rule disputes. Split question chunks into small parts and the answer key per module, so a session loads one part and one small key. One chat per module; switch chats on module change instead of growing one context.
- Route models: fast model for routine teaching, questions and grading; thinking model only for hard concepts, disputed items and mock debriefs. Cap output: teaching one screen, grading a few lines.
- No side artifacts unless asked; records go only to the ledger. Verify the executor actually wrote increments; an empty increments folder after a day of teaching means bookkeeping silently went elsewhere or nowhere.
- Daily target is points reaching "can apply", sized to demonstrated throughput in the learner's real fragments, never doubled after missed days. When the learner reports the executor misbehaving, first give a short copy-ready correction for the current chat, and also fix the materials so the next chat starts correct. Repeated failure after correction is the signal to switch executor, using the task book plus ledger as the handover.

## Reuse across subjects needs re-derivation

- Skill-type subjects such as languages need spaced vocabulary, listening material and timed reading with real papers as acceptance, because AI-written items are practice only. For memorisation-light subject choice, distinguish small fact recall, which may be fine, from long weak-logic essay memorisation, and pick subjects scored by understanding, calculation and commands when the learner cannot retain the latter. Overlap with existing work and twice-yearly sittings are real selection criteria.
- Error autopsy by cause, each with a different fix: concept (missed even calm and untimed; reteach the relation, reset intervals), nuance (hesitated between two and took the trap; confusion contrast, targeted scenarios next), slip (knew it, misread; reading protocol for NOT/EXCEPT), clock or nerves (errors concentrated at the end; block time management in the next mock). Never silently repeat a question; repeats are deliberate review, labelled as such, or variants that change surface details.

- Rolling preparation converged (V8.2): the maintainer is primary writer for the current cluster plus the next two actual clusters to be learned (by real path, not number+1; passed clusters take no prep slot). The teaching AI fallback-generates only the immediate next cluster after the learner confirms continuing. Read-only or write failure: in-chat temporary lesson plan marked unwritten, never block class on saving, never claim synced. Plan contents: 6 diagnostic questions, teaching outline with prerequisites, per-point independent acceptance, per-point delayed variant design, confusable boundaries and limits, source question IDs plus official refs; teacher key is a separate small file with stable question IDs, keys verified by correct content after shuffling. Question selection prefers suitable original bank questions, keeping ID, stem and options, reading only the located chunk; lesson-plan or self-written questions when no suitable original exists, materials are unreadable, or a specific misconception needs a changed scenario; disputed answers mean swap the question, never mark the learner wrong; mock pool stays for full mocks. No forced shuffling, answer-distribution checks, fixed option counts or per-question full audits. Daily load is the lesson plan plus its teacher key and any located chunk. Template preparation asks three questions only: are key conclusions accurate, can a beginner follow the mechanism through the scenario, is there a suitable question verifying independent application; fix only the failing part. Map dedupes plan status once per cluster and copies no teaching flow; snapshot carries direct plan pointers. Bookkeeping records plan version, round and prep gap; report progress-save and plan-save separately; judge write permission by actual receipt, not app name.

## Phone multi-dialogue teaching

- One dialogue per new cluster, a separate dialogue for the day's review, Q&A on demand. A new window recovers from the latest snapshot plus unmerged increments or a resume card; old chats are background only and never decide progress or the next cluster. No dialogue announces a different next module on its own, and cluster end saves and stops instead of auto-starting the next cluster.
- Keep one live copy-paste instruction for the phone notebook or custom Gem, with no live progress, specific next cluster or dates inside it. The snapshot doubles as course navigation; a fixed current-lesson entry holds only the current cluster's student-visible part with both diagnostic rounds, no answers and no teacher routing, replaced in place per cluster with cluster number and version. The teacher key stays a separate file read on demand; never load the full answer bank, mock papers, history snapshots or the whole question bank into the notebook, and do not grade a question that cannot be confirmed without the key.
- Division of labour: teaching dialogues append only this session's event (time, cluster and point, stage, question ID or self-written condition summary, raw answer, hinted or not, result, next date, breakpoint) and never republish whole-course statistics. The maintainer merges snapshot, index, module records and review queue and decides the next lesson; multiple dialogues never overwrite the same snapshot. Increments change only points actually tested; conflicting summary totals and free-generated next-lesson suggestions in an increment are ignored, corrections leave a trace without rewriting originals. Same-day reinforcement or special-check passes do not replace next-day retest, and a correct answer later on the first-pass day is practice, not delayed pass.
- Before switching dialogue without write access, hand over one copy-ready resume card naming saved-through point, unsynced answers, breakpoint and next step; the receiver merges and dedupes. Do not rely on the notebook auto-discovering newly created increment files.
