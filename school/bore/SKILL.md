---
name: bore
description: Build an interactive practice-problem web app from study materials the user names, with drills grouped by course session, generated problems per type, regeneration, answer checking with error diagnosis, a hint module, and downloadable Markdown study guides. Use for practice problems, drills, quizzes, problem sets or exam prep.
---

# Bore

Builds one self-contained interactive HTML page (published as an artifact) from the study materials the user specifies. The page generates problems of each type, lets the user generate new ones, checks answers, diagnoses likely errors or shows a concept guide, and provides a hint module. Drills are organized by course session: one group per session (or run of sessions), in syllabus order, each group holding the drills for the concepts taught in it. Every page also ships two downloadable Markdown study guides (section 4), organized the same way: one specific to the problem on screen, one that covers every type. The user talks through these with an AI study agent, so they are written to be pasted into a chat.

## 1. Intake

- Get the materials: uploaded files, Drive files, CourseWorks files (use get_file, not web fetch), or pasted text. Read them with the file-reading or pdf-reading skill before designing anything.
- Read the syllabus (or course schedule) to get the session list: each session's number, date and topic. If the instructor posts a course summary or a "not covered" list, read it too and leave those topics out.
- Ask a question only if the materials are ambiguous about which problem types matter. Otherwise infer types from worked examples, problem sets and exam sections.
- A problem type is a recurring structure that is solved with one method. For each type, record: the concept it tests, the session it belongs to, the solution steps, the formulas, and the typical mistakes. Take mistakes from the materials (solution keys, instructor notes) where possible. Label anything you infer as inferred and tell the user.
- For each type, also record its source (the homework question, exam question or case it is modeled on). Model problem styles on the course's own homework and exams; do not invent formats the materials never use. The study guides cite the source.

## 2. Build the type catalog

Write a session map and one JavaScript entry per type.

**Session map (`SESSIONS`):** an ordered array of `{label, concept, types[]}` in syllabus order, for example `{label:'Session 3', concept:'The statement of cash flows', types:['fried','scf']}`. A concept taught across several sessions gets one group labeled with the range (`Sessions 4–5`). Types that integrate the whole course (for example an annual-report analysis) go in the session where they are taught, or last. Every type appears in exactly one group. The page, the full study guide and the per-problem guide all read this map, so they stay in the same order.

Each type entry has:

- `id`, `name`, `concept`, `session` (the group label), and `levels` (for example easy, medium, hard).
- `generate(rng, level)` returns `{prompt, params, answer, answerKind, tolerance}`. Compute the answer in code from the sampled params. Never hand-write answers, so the generator cannot drift from the math. Use a seeded RNG so a problem can be reproduced from its seed.
- `answerKind` is one of `numeric` (with tolerance and unit handling), `choice` (multiple choice), or `text` (normalized string, with an explicit list of accepted equivalents).
- `solutionSteps(params)` returns the method as strings with the numbers substituted, ending in the answer.
- `errorRules`: an array of `{id, test(user, correct, params), explanation}`. Write rules that test for common, specific mistakes. Examples: sign flipped (user equals the negative of correct); off by a power of ten (unit or percent slip); user equals the result of a known wrong formula (compute that wrong formula in the generator); left-to-right evaluation where precedence was needed; answer right but rounded too early.
- `hints`: a three-level ladder. Level 1 names what to identify. Level 2 names the method or formula. Level 3 shows the first step with numbers filled in. Never reveal the final answer in a hint.
- `guide`: a short concept note shown when no error rule matches.
- `study`: the type's study-guide section, as `{src, idea, steps[], traps[], talk[]}`:
  - `src`: the source question(s) the type is modeled on.
  - `idea`: one sentence on what the problem asks you to do.
  - `steps`: the mechanics, numbered, general (no specific numbers), from first principles to the answer.
  - `traps`: the common mistakes, each phrased as what goes wrong and why.
  - `talk`: two or three open questions to discuss with a study agent (why a step works, what would change if…).

Also write, once per page, `FOUNDATIONS`: the subject's first principles as a numbered list (about 6–10 items), each stated plainly with the reason behind it. Everything in the type sections should trace back to one of these.

## 3. App requirements

- One HTML file. Vanilla JS and CSS variables. No external network calls, CDNs or fonts unless the user asks. Keep it readable in the artifact viewer.
- Home view: one section per entry in `SESSIONS`, in order, headed "<label> · <concept>", each holding a card per type with its name, source, a one-line description and recent accuracy. Do not split the page into other groupings (such as mid-term vs. final) unless the user asks.
- Controls: type chips or cards, a level selector, a "New problem" button (for the current type), and one "Mixed set" option across all types. Avoid repeating any of the last 20 seeds.
- Answer input that matches `answerKind`. Enter submits.
- On a wrong answer: if an error rule matches, show its explanation labeled as a likely cause, not a certainty. If none matches, show the concept guide and a collapsed "Compare with solution" section. Offer Retry in both cases.
- Hint module: a Hint button reveals one level at a time. Track hints used for each problem.
- Session summary: correct without hints, correct with hints, incorrect, counted per type, with the types that have the most errors listed first.
- Persist progress with localStorage only if the user asks. Wrap every read and write in try/catch, because artifact storage can be empty or throw.
- Write math as plain text with Unicode symbols and superscripts. Do not add MathJax unless the user asks.
- Study-guide downloads (section 4): a "Study notes for this problem (.md)" button on every problem, and a "Full study guide (.md)" button on the home view. Save files through the artifact downloads capability (declare it on publish; load the artifact-capabilities skill first) and show a short status line (Saved …, cancelled, or not available).

## 4. Study guides

Both guides are Markdown, written to be pasted or attached into a chat with an AI study agent. Plain language, short sentences, no specific numbers outside the problem file's problem and answer sections. Both follow the session map, so the student studies in the same order the course taught it.

### Per-problem guide (`Study notes: <type name>`)

Built from the live problem on screen, in this order:

1. **Agent note** (a blockquote addressed to the study agent): who the student is and what the exam is, how to coach (Socratically: ask what comes next, check reasoning, hints before answers), the course's own conventions and vocabulary, and an explicit instruction not to reveal anything under "Answer key" until asked.
2. **Where this sits in the course**: the type's session label and concept, and the other drills in the same session.
3. **First principles**: the `FOUNDATIONS` list.
4. **The type's section**: source, the idea, Mechanics (numbered steps), Common mistakes, Talk it through.
5. **The problem**: the prompt as shown, converted to text (tables as `a | b | c` rows).
6. **What I have entered so far**: each answer field with the student's current entry, or "(blank)".
7. **Hints, in order**: the full three-level ladder with this problem's numbers.
8. **Answer key (reveal only when asked)**: correct answers and the worked solution with this problem's numbers.
9. A footer line with the date and the page's name.

### Full guide (`<course>: study guide`)

General, with no generated numbers, in this order:

1. **Agent note** (same as above, minus the answer-key line).
2. **First principles**: the `FOUNDATIONS` list.
3. **The patterns that repeat**: 4–6 cross-cutting patterns, each naming which types (and sessions) share it (for example "same equation solved in opposite directions", "methods change timing, not totals").
4. **One part per session group**, in `SESSIONS` order: a heading "<label> · <concept>", then one section per type in that group: source, the idea, Mechanics, Common mistakes, Talk it through.
5. **Out of scope**: what the instructor says is not covered, if the materials say so.

If the session is attached to a Project, also save the full guide there (for example `claude/<course>-study-guide.md`) so later chats can use it without a download.

## 5. Verify before publishing

Run the generator in Node, not in your head:

- For every type and level, generate about 200 seeds. Confirm each answer is finite, each prompt is non-empty, each solution's last step contains the answer, and the answer is reproducible from its seed.
- For every error rule, confirm it fires on at least one generated problem. A rule that never fires is dead code, so fix or remove it.
- Confirm that no error rule fires on a correct answer, and that the correct answer passes the checker for every `answerKind`.
- Confirm every type appears in exactly one `SESSIONS` group, the groups follow syllabus order, and every type has a `study` section.
- Confirm the per-problem guide builds for every type and the full guide builds once, with no errors.
- Open the page, screenshot it, and check the layout at desktop and phone widths.

Fix every failure before publishing.

## 6. Deliver

- Publish with the Artifact tool. Title it with the course and topic.
- Reply with a short summary: the session groups and the types in each, which materials each type came from, the two study-guide downloads, and the diagnosis limits (below). Name any type the materials did not support well.
- If the user asks for the .html file itself, give that file and do not publish it.

## Limits to state to the user

- Error diagnosis matches the submitted answer against known mistake patterns. It cannot see the student's working. For types where the route matters, add optional "intermediate value" fields so the checker can locate the first wrong step.
- Problems come from templates, so variety is bounded by the types in the materials. Say so when the materials cover only a few types.
- The per-problem guide contains the answer key; the agent note asks the agent to hold it back, but anyone reading the file can see it.
