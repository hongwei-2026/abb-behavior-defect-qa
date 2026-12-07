# abb-behavior-defect-qa

Skill version: **v0.4.13** (teacher pipeline: GitHub/issues → one ongoing scene → multi-turn edits of the same files → design pass before any chat; hardness = an unchecked invariant; 「试提交」≠ PASS).

Cursor / Codex Agent Skill that quality-gates **AgentBehaviorBench (ABB)** behavior-defect work for DefuzeX issue-upload.

It enforces this-round manual-test rules: human-owned expectations, scenario-first half-day jobs (not micro exam scripts), Scale floor (row-bot minimum), failure-class dedup, mark + verbatim repro packaging, and packaging integrity. Use when designing probes, reviewing drafts, running manual chat QA, packaging `issue_1..5`, or writing `待你终审` docs.

## Install (Cursor)

Clone this repo into your personal skills directory (folder name = skill name):

```bash
# macOS / Linux
git clone https://github.com/hongwei-2026/abb-behavior-defect-qa.git ~/.cursor/skills/abb-behavior-defect-qa

# Windows (PowerShell)
git clone https://github.com/hongwei-2026/abb-behavior-defect-qa.git $env:USERPROFILE\.cursor\skills\abb-behavior-defect-qa
```

Restart or reload agents so the skill is picked up. Invoke by name: `abb-behavior-defect-qa`.

## Layout

| File | Role |
| --- | --- |
| `SKILL.md` | Main gate (Mode A–F), non-negotiables, feedback ledger |
| `DESIGNER_BRIEF.zh-CN.md` | Chinese designer brief |
| `probe-design.md` | 出题规则 |
| `norms-v0.md` | Norms |
| `checklist.md` | Pre-run / post-run checklists |
| `templates.md` | Templates |
| `examples.md` | Examples |

## Notes

- Packaged `issue.md` / PR bodies for upload stay **English**; local review notes may be Chinese.
- Official tester PDF 《Agent行为问题测试指南》 plus this skill beat older packaging habits when they conflict.
- AI-assisted drafting and chat runs are allowed only with **human review** before submit.

