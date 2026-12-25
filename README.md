English | [简体中文](README.zh-CN.md)

# research-exec-skills

Skills for [Claude Code](https://docs.claude.com/en/docs/claude-code) that turn "vibe-coding a feature" into a **plan → execute → verify** flow where the plan is a *frozen handoff file* and every finding at the exit is *adversarially verified*.

There are two skills: `research-exec`, which lives here, and `verified-audit`, which lives in [its own repo](https://github.com/asd3358123/verified-audit) along with its benchmark. They are designed to work together, but each is usable on its own.

## The skills

### `research-exec` — two-phase development
Turns a plan into a **handoff-able, acceptance-checked, can't-move-the-goalposts** file.

- **Phase 1 · Research** — scan the project, compare approaches, write `research.md` (Goal + runnable acceptance criteria + file scope). You review the *full text*, then it **freezes**.
- **Phase 2 · Execution** — a **fresh session** works from `research.md` alone (the handoff test: if a clean context can't build from the file, the file is inadequate). Change code until acceptance goes green, under three disciplines: *freeze* (no quietly editing the acceptance criteria), *scope-lock* (touching an out-of-scope file is a signal the research was incomplete), *deviation log* (every off-plan decision recorded in the one handoff file).
- **Phase 3 · Two gates** — **Gate A** runs every acceptance criterion for real and pastes the output (living proof, not dry-run; human-only items are asked via a real prompt, not silently skipped). **Gate B** runs `verified-audit` over the final file scope so the change introduced no new problems.

### [`verified-audit`](https://github.com/asd3358123/verified-audit) — audit where every finding is verified
Produce an audit whose every finding has survived deterministic + adversarial verification, so the output can be trusted **without a human re-checking it** — trustworthy enough to run unattended (CI gate, scheduled triage, batch over many repos). Defaults to a **single strong agent + verification**, *not* multi-agent fan-out (evidence, including where the verify step falls short, is in [that repo](https://github.com/asd3358123/verified-audit)).

## How they fit together

```
research-exec  Phase 3  Gate B  ──invokes──▶  verified-audit
```

`research-exec` doesn't copy audit logic — its Gate B **invokes** `verified-audit`. This repo used to carry its own copy of that skill, and the two copies drifted apart; now there is only the one in the `verified-audit` repo. You can also run `verified-audit` completely standalone.

## Usage walkthrough

1. **Start**: say *"run the research flow — task: add an `/export` endpoint to the API server"*. (Chinese works too:「走 research 流程：…」— skills are read by the model, so you can converse in any language.)
2. Claude scans the project, compares approaches (one of which must be "minimal / do nothing"), writes `research.md`, and **pastes its full text** into the chat for your review.
3. You reply "freeze" (or request changes first). Claude stamps the file `✅ Reviewed & frozen <date>`. The Goal and acceptance criteria are now locked.
4. **Open a new session** and say *"execute research.md"*. The fresh session verifies the stamp and the anchors (commit hash / md5), then implements from the file alone — that's the handoff test: if a clean context can't build from the file, the file was inadequate and gets backfilled first.
5. Exit gates: **Gate A** runs every acceptance criterion for real and pastes the actual output; items marked `[human]` come to you as explicit questions (never silently skipped). **Gate B** runs `verified-audit` over every touched file.
6. On green, Claude deletes `research.md` by default — it's a handoff file, not documentation. Say so explicitly if you want it kept or committed.

## Install

Claude Code loads skills from `~/.claude/skills/`. Copy both skills there:

```sh
git clone https://github.com/asd3358123/research-exec-skills.git
git clone https://github.com/asd3358123/verified-audit.git
mkdir -p ~/.claude/skills/verified-audit
cp -R research-exec-skills/research-exec ~/.claude/skills/
cp verified-audit/skill/SKILL.md ~/.claude/skills/verified-audit/
```

Then in Claude Code, trigger `research-exec` by saying "run the research flow" / "research first, then build" (or invoke `/research-exec`), and `verified-audit` by saying "verified audit" / "audit this for CI".

## Provenance & credits

- `verified-audit` internalizes design layers (adapted, not copied) from `anthropics/defending-code-reference-harness` (exclusion rules, `--fp-rules` precedents, dedup-before-verify, rank-by-derived-exploitability) and `alibaba/open-code-review` (deterministic pipeline wrapping the LLM: line-bounds + content-anchoring, trust-boundary-first scoping). Full attribution is in the Provenance section of [the skill](https://github.com/asd3358123/verified-audit/blob/main/skill/SKILL.md).
- `research-exec`'s "align before starting" and "systematic debug loop" concepts are informed by the [mattpocock/skills](https://github.com/mattpocock/skills) methodology.

## License

MIT — see [LICENSE](LICENSE).
