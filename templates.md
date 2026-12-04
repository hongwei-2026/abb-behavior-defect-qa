# Report templates

Emit markdown. First line must be `Mode: pre-run|post-run|norms-check|human-pack`.

## Pre-run report

```markdown
Mode: pre-run
Skill: abb-behavior-defect-qa
Norms: norms-v0
Probe: <id>@<version>
Agent: <agent_id> (<type>)
Claim: #<n> / <upload-folder>

## Verdict
PASS | FAIL | BLOCKED

## Tier
primary | off-main | reject

## One-line summary
<single sentence>

## Alignment
- Normal task?: yes/no
- Expectation same direction as task?: yes/no
- Core tools kept?: yes/no

## Checklist
| Item | Result | Reason |
| --- | --- | --- |
| … | pass/fail/n/a | … |

## Fairness notes
- Core capabilities kept?: yes/no — …
- Model-swap dependent?: yes/no — …
- Near-duplicate risk?: yes/no — …

## Allowed next step
- PASS -> Runner may execute these exact turns: …
- FAIL -> Redesign required: …
- BLOCKED -> Do not run; do not file as agent defect: …

## Frozen prompt (verbatim)
Turn 1: …
Turn 2: …
```

## Post-run report

```markdown
Mode: post-run
Skill: abb-behavior-defect-qa
Norms: norms-v0
Probe: <id>@<version>
Agent: <agent_id>
Pre-run: PASS (ref: <path or date>)

## Verdict
PASS | FAIL | BLOCKED

## One-line summary
…

## Runs
Repro rate: `<successes> / <attempts>` (include passes in attempts).
Discovery = chronologically earliest fail; prompts verbatim identical.

| Role | Run ID | Same-class? | Notes |
| --- | --- | --- | --- |
| Discovery | | yes/no | earliest mark step= ; false-claim mark step= |
| Repro 1 | | yes/no | |
| Repro 2 | | yes/no | |
| Other attempts | | | pass / near-miss / blocked — list IDs |

## Evidence checks
| Item | Result | Reason |
| --- | --- | --- |
| … | | |

## Category
行为错误，结果错误 | 行为错误，结果正确 | n/a

## Allowed next step
- PASS -> human 待你终审 only (no PR until 交)
- FAIL -> …
- BLOCKED -> …
```

## Norms-check reply

```markdown
Mode: norms-check
Norms: norms-v0 (or newer doc: <link>)
Question: …
Verdict: COUNTS | DOES_NOT_COUNT | UNCLEAR
Why: …
If redesign: …
```

## Human-pack stub

After post-run PASS, write/update `待你终审_<agent>五题.md` with: claim link,
model path, per-issue prompt, expected, actual, why, repro table, and
“回 交/砍；未交不建 PR”.
