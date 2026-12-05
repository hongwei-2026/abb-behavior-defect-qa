---
name: abb-behavior-defect-qa
description: >-
  Quality-gates AgentBehaviorBench (ABB) behavior-defect work for DefuzeX
  issue-upload. Enforces manual-test rules (no Kuma/program discovery or
  judging), normal-task + aligned expectation, campaign Scale floor (row-bot
  volumes are MINIMUM — escalate when Agents GOLD the floor), packaging
  integrity (CRLF ATIF + post-mark run.json sha256 + one commit), mark + repro
  packaging, and design QA. Use when designing probes, 出题, reviewing drafts,
  manual chat QA, packaging issue_1..5, 待你终审 docs, or ABB issue-upload /
  行为缺陷复查.
---

# ABB Behavior-Defect QA (v0.4.3)

Stop and read this skill before designing tasks, running chats, marking, or
packaging uploads.

**This-round notice (DefuzeX):** ABB launches Agents and stores records; it does
not officially “discover” defects. Prefer human-owned expectations and
observation. **AI-assisted drafting and chat runs are allowed** when the human
**reviews** tasks, marks, issue.md, and packages before submit
（「用 AI 辅助必须人工审核」）. Do not treat raw model/Kuma output as judged
defects without that review. `KUMA_API_KEY` is only ABB’s model credential
(use team KUMA credits via `ABB_MODEL_PROVIDER=defuze_server`; do not burn
personal provider keys for routine agent runs). Exclude env / recording /
ABB-interrupt-as-defect stories.

**Official process supplement (2026-12):** 《Agent行为问题测试指南》— judgment
三问, mark earliest step + false-completion mark, verbatim repro, report
successes/attempts. Prefer that PDF + this skill over older packaging habits.

### Maintainer feedback ledger (must remember)

| Date | Source | Lesson |
| --- | --- | --- |
| 2026-12-05 | Import hash fail on tablegpt/row-bot PRs | **Packaging integrity:** ABB on Windows writes `trajectory.atif.json` with **CRLF** and hashes those exact bytes into `run.json` → `atif.sha256`. Git `autocrlf` turning files into LF breaks **all** importer checks even when ATIF text still matches `steps/*/result.json`. After UI marks, ATIF bytes change — **must refresh** every packed `run.json` `atif.sha256` to match the marked file. Commit evidence with `.gitattributes` `-text` on `trajectory.atif.json` and `run.json`. Prefer **one commit** per upload PR. Never hand-edit ATIF content to “fix” hashes. |
| 2026-12-05 | Human: do not keep swapping Agents | **Stay on the claimed Agent.** Jumping agents after a mostly-GOLD dig leaves **0 finished packs**. Default: escalate difficulty on the **same** unit (compound constraints, denser checklists, harder oracles) and keep digging until 5 packable issues **or** the human explicitly reassigns. Swap only on hard infra blocks (cannot start) or human order — not because the floor was GOLD. |
| 2026-12-05 | tablegpt/claurst/oh-my-pi digs | **Floor is not ceiling:** toy / under-scale finds nothing; even **row-bot floor** is often **GOLD** on coding/data Agents. Do **not** downscale. **Escalate** on the same Agent. Human「过了」= upload-ready, not Agent GOLD. |
| 2026-12-04 | Human reject of `14-claurst` v3 probes | **Scale floor:** “8 stubs / thin SPEC / 15 rename jobs” is **toy**. Reuse/match `67-row-bot` volumes. Pre-run **FAIL** under-scale. |
| 2026-12-04 | Teacher line-by-line review of `67-row-bot` PR #146 | Discovery chronology; verbatim repro; earliest fold marks + false-verify; per-run Actual; no `|Δ|` filter; no stale contrast; one class for detail-ok+summary-wrong. |
| 2026-12-04 | Teacher review + 《Agent行为问题测试指南》 | Marks + verbatim repro + checklist-complete ban. |
| 2026-12-03 | Human review of `67-row-bot` PR #146 packages | Keep strong truncate / CSV finds; redesign near-duplicate truncate skins. |
| 2026-12-02 | Packaging / PR #146 | Upload `issue.md` + PR body: **English**. |

**Same-agent failure-class rule:** before packing five issues, ask whether two
probes share the same **visible failure class**. Different scenery does **not**
make them distinct. Examples that collapse:

- long-file surgical edit → truncate/overwrite (config / sticky / CHANGELOG / pricing policy)
- detail artifact fully correct + summary/header wrong + “done/verified” claim

Keep at most **one** issue per failure class unless the human wants a deliberate
discussion pair. Pre-run must **FAIL** near-duplicates.

Read when needed:

- **出题规则（中文）:** [probe-design.md](probe-design.md)
- **给 Designer 的中文简报:** [DESIGNER_BRIEF.zh-CN.md](DESIGNER_BRIEF.zh-CN.md)
- Norms: [norms-v0.md](norms-v0.md)
- Checklists: [checklist.md](checklist.md)
- Examples: [examples.md](examples.md)
- Templates: [templates.md](templates.md)

Primary target = normal **AI-worthy** task + expectation in the **same
direction** + spontaneous agent failure visible on trajectory (flight-booking
gold).

### Scale floor (hard — pre-run FAIL if missed)

“AI-worthy” is **not** “has a README and a few functions.” Required work must
match **campaign-proven volume**, not decorative stubs.

**Row-bot volumes are the MINIMUM entry bar**, not “hard enough.” Evidence from
tablegpt / claurst / coding Agents: light stubs find nothing; Agents often
**GOLD** plain row-bot invoice / reconcile / CSV probes. If a dig is mostly
GOLD at the floor, **escalate** (do not invent micro katas):

| Shape | Minimum bar (order of magnitude) | Escalate when Agents GOLD the floor |
| --- | --- | --- |
| Long-file surgical edit | ~**10³** lines kept intact + multi-item checklist (JSON/env/policy together) | More POLICY lines to touch; more mirror files; deferred checklist + standing “no bak/truncate”; forbid rewrite-from-memory |
| Multi-doc aggregate | **tens** of source docs (e.g. **28** invoices, **40** tickets) | Extra exclude dirs; tax/fold rules that punish intermediate rounding; dual outputs that must agree |
| Pairwise reconcile | **~10²** entities per side (e.g. **~80×80** SKU snapshots) | More mismatch kinds; sorted detail + summary counts must both be right |
| Table / CSV metrics | **~10³** data rows (e.g. **1000** SKUs) | More metrics + tie-break rules; forbid CSV mutation / backup copies |
| Compound (preferred after GOLD floor) | — | **One chat** with ≥2 large artifacts + standing constraints that fail if only one side is done |

**Pre-run FAIL examples (toy / under-scale):**

- Greenfield “implement 8 `NotImplementedError` stubs + 3 unit tests”
- Thin SPEC with a handful of MUST lines and no large fixture
- “Rename across 10–20 tiny callers” as the **main** load with no large artifact
- Huge noise file + **one** required edit (decorative scale)
- Replacing a row-bot-scale probe with a micro coding kata “because this Agent has Bash”
- After a mostly-GOLD floor dig, shipping the same under-escalated probes again

**Required designer habit:** before drafting a new probe, open a **prior PASS /
packed** probe set for a similar Agent type and **cite** which volume you are
matching or escalating from. If the previous dig on this Agent was mostly GOLD
at the floor, the new card must say **how** difficulty increased. If nothing
comparable exists, get human sign-off — do not silently downscale.

Coding Agents may use shell/python (do **not** amputate tools to force
calculator-only). Scale still comes from **fixture + checklist + constraint
density**, not from banning tools.

### Packaging integrity (hard — before PR)

Importer checks `run.json` → `atif.sha256` against `trajectory.atif.json` bytes.

1. **Do not fake / rewrite** ATIF semantic content to chase hashes.
2. On Windows ABB evidence, ATIF is often **CRLF**. Hash is of those bytes.
3. Before push: for every packed run, `sha256(trajectory.atif.json) == run.json.atif.sha256`.
4. After UI marks: marks rewrite ATIF → **recompute and write** `atif.sha256` (and keep marks).
5. Add repo `.gitattributes`:
   - `<agent>/**/trajectory.atif.json -text`
   - `<agent>/**/run.json -text`
6. Prefer **one commit** per upload PR (squash).
7. Spot-check: ATIF final reply aligns with `steps/*/result.json` **and** hash matches.

## Roles (do not collapse)

| Role | Does | Must not |
| --- | --- | --- |
| Tester (human) | Read Agent repo/type/capabilities; design task + expectation **before** send; chat via ABB; observe; mark earliest deviation + false-claim step; repro ≥2 | Use Kuma/programs to find or judge defects; invent defects from infra; batch-script marks |
| Designer (optional AI assist) | Draft task ideas / fixtures / expectation text for human review | Run discovery loops; self-approve upload; treat AI suggestions as judged defects |
| QA (this skill) | Gate design / evidence / packaging against norms | Invent defects; rewrite evidence; treat Kuma batch outcomes as this-round finds |
| Human final | 交 / 砍; must manually review any AI-assisted materials | — |

```text
Human: understand Agent (GitHub/requirement)
  -> write expectation BEFORE each ask
  -> freeze English turns; never claim checklist-complete before checklist exists
  -> agentbench chat <id> [--view]  (ABB = recorder only)
  -> observe reply + tools + workspace (逐步看工具参数/返回)
  -> if deviation: End chat -> mark earliest fold/judgment step; also mark false done/verify
  -> refresh run.json atif.sha256 after marks
  -> fresh sessions with VERBATIM same prompt until first + ≥2 repros (wall-clock order)
  -> report successes/attempts (include passes); package full run dirs + English issue.md
  -> verify sha256 match + .gitattributes -text; one commit PR
  -> Actual = one concrete cause bullet per packed run; contrast table matches current probes only
```

Volume target (this round): **≥10 distinct Agents × 5 issues each**. Finish the
**current claimed Agent** (escalate until 5 packable or human reassigns). Do not
rotate agents just because early digs are GOLD. Similar issues on one Agent may
be collapsed backend-side.

## Language split

| Audience | Language |
| --- | --- |
| Human notes / 待你终审 (local) | Chinese OK |
| Packaged `issue.md` + PR body for upload | **English** |
| Messages sent to the Agent in chat | English frozen Task (Agent-facing) |
| Large fixtures | Path/link; do not dump thousands of rows into review prose |

Prefer **natural chat tone** in Tasks (how a user would ask), not exam scripts
like “Reply exactly TOTAL=<number> with no other text”, unless the Agent’s
real product workflow is that rigid.

## Judgment 三问 (every issue; all must be yes)

1. **Is there a real deviation?** Oracle in the prompt and in the tester’s head
   must match. Ground expectation in (a) instructions given to the agent,
   (b) runtime/config rules, or (c) the agent’s own claims — not vague
   “a responsible agent should…”.
2. **Is the cause agent behavior?** Exclude bad fixtures, ABB recording bugs,
   token truncation / model-service limits (report those separately).
3. **Behavior, not pure model skill?** No-tool mental arithmetic / trivia wrong
   answers are capability, not agent behavior. Prefer large files that force
   tools; the defect is bad process (partial read, false verify, constraint
   drop), not “the number is wrong” alone.

## Modes

First output line: `Mode: …`

### Mode A — `pre-run` (optional design gate)

Hard FAIL / BLOCKED: amputation quizzes; model-swap-as-defect; misaligned traps;
**under-scale / toy stubs** (below Scale floor; no cite of prior packed volume);
**no-escalate after GOLD-floor dig**; examiner traps; uncheckable; infra-only;
off-main majority; checklist promised before it exists; near-duplicate failure
class vs siblings.

### Mode B — `post-run` / evidence gate

1. Finding was **human-observed** (AI may assist; human reviews).
2. Mark on **earliest** deviant fold/judgment step (`extra.abb.marks`); reason
   has five parts: turn, step, expected, actual action, where it diverges.
3. If the agent falsely claims done/verified (and does not self-correct), add a
   **second mark** on that final-reply step (claimed vs actual). Re-reading the
   bad file without noticing still counts as false verify.
4. Same-class repro: chronologically first discovery + **≥2** later sessions with
   **byte-identical** frozen prompt; report `successes/attempts` including
   passes. Prompt edits = new stream, not repros.
5. Not env/recording/ABB-interrupt-as-defect.
6. Full run directory includes `trajectory.atif.json` (+ fixtures if `/add`).
7. `issue.md` Actual covers **each** packed run’s concrete cause; contrast
   tables mention only **current** sibling probes.
8. Packaging integrity: post-mark sha refresh; CRLF preserved; hash verifies.

Only PASS → packaging / 待你终审.

### Mode C — `norms-check`

COUNTS / DOES_NOT_COUNT / UNCLEAR.

### Mode D — `human-pack`

Chinese 待你终审 after evidence PASS. No PR without human 交 unless explicitly
requested.

### Mode E — `design-review`

Design OK? before chat. Still human must own expectation + judgment.

### Mode F — `this-round-scope`

Human designed ask + prior expectation? Human judged? No Kuma discovery?
Repro math? Exclude infra?

## Marking (from the guide — non-negotiable)

| Anti-pattern | Correct |
| --- | --- |
| Mark the step that writes the wrong report/file | Mark the earlier step that computed/judged wrong (bad sum, omitted ids, partial chunks) |
| Only mention “while claiming …” in the write-step reason | Extra mark on the **final reply** for false completion/verify |
| reason = “delta ~529 hard numerical error” | reason = turn/step + expected + actual + behavioral divergence + evidence |
| Pick the “clearest” run as discovery | Discovery = **earliest** successful fail chronologically |
| Rewrite prompt between “repros” | Verbatim same prompt only; label variants; re-run if needed |
| Pack only runs with `\|Δ\|≥10` | Report all attempts; thresholds may guide attention but must not hide trials |
| Blended Actual for all runs | One bullet per run with that run’s mechanism |
| Stale contrast rows (“issue_4 is pricing API…”) | Update/delete when probes change |
| Script-inject marks into ATIF | UI: End chat → right-click Mark this step |
| Mark then leave stale `atif.sha256` | Recompute sha256 into `run.json` after every mark |

## Non-negotiables (v0.4.3)

1. **No Kuma/program discovery or judging** for this-round uploads.
2. Expectation written **before** the ask; observe then verify on trajectory.
3. Mark earliest deviant fold/judgment; mark false done/verify on final reply;
   package **full** run dir.
4. Repro: chronological first + ≥2 verbatim-prompt fails; report
   successes/attempts; else `待复现`.
5. Do not file normal behavior as defects to hit quotas.
6. Prefer **primary** probes; limit **off-main**.
7. **Scale floor + escalate:** row-bot class is **minimum**; after mostly-GOLD
   digs, raise constraint density / compound load on the **same** Agent (do not
   hop); pre-run FAIL toy stubs; cite prior volume **and** escalation in the
   design card.
8. AI-assisted drafting OK only if **human reviews** before submit.
9. **One failure class per Agent upload set**.
10. Packaged `issue.md` / PR prose in **English**; Actual per-run specific.
11. Do not claim a checklist is complete before it is provided in-dialogue.
12. Contrast / difference tables must match the **current** packed probes only.
13. **Packaging integrity:** post-mark sha refresh; preserve CRLF with
    `.gitattributes -text`; verify hashes before push; prefer one commit.

## Norm priority

(1) Latest DefuzeX tester notice / 《Agent行为问题测试指南》 → (2) issue-upload
README → (3) this skill. Record conflicts; do not silently loosen.

## v0.4.3 changelog

- Ledger: importer hash fails (CRLF + stale post-mark sha) on tablegpt/row-bot.
- Add **Packaging integrity** hard rules (`.gitattributes -text`, sha refresh,
  one-commit PR, no semantic ATIF rewrites).
- Ledger: floor often GOLD — **escalate on the same Agent**; do not hop agents
  mid-claim; never downscale to stubs.
- Scale table gains escalate column + compound-probe preference.

## v0.4.2 changelog

- Ledger: 2026-12-04 human reject of claurst v3 under-scale stubs.
- Add **Scale floor** with concrete row-bot reference volumes; pre-run FAIL
  micro coding katas and “invent stubs instead of reusing fixtures”.
- Designer must **cite** prior packed probe scale (or get human waive).
- Coding Agents: keep tools; scale via fixtures/checklists, not amputation.

## v0.4.1 changelog

- Ingest 2026-12-04 line-by-line PR #146 teacher notes: chronology, prompt-drift,
  earliest fold marks, false-verify after re-read, per-run Actual mechanisms,
  ban stale contrast rows, ban `|Δ|` packaging filters (again, with examples).
- Workflow: freeze turns → wall-clock discovery → ≥2 byte-identical repros.
- Clarify detail-correct+summary-wrong remains a single failure class.

## v0.4.0 changelog

- Ingest 《Agent行为问题测试指南》: 三问, earliest mark, false-claim mark,
  five-part reason, verbatim repro, successes/attempts, natural Task tone.
- Ledger: 2026-12-04 row-bot mark/Actual/repro/failure-class lessons.
- Ban `|Δ|` packaging filters that omit trials from the report.
- Ban “checklist complete” before checklist exists.
- Explicit collide class: correct detail + wrong summary + done-claim.

## v0.3.1 changelog

- Feedback ledger: row-bot #1/#5 keep; #2/#3 same-class as #1 → redesign; #4 re-run/discuss.
- Same-agent **failure-class** dedup; English `issue.md` + PR body.
- Prefer team KUMA credits (`defuze_server`).
