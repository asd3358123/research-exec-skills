---
name: research-exec
description: Two-phase research → execution development flow. Phase 1 scans the project and produces research.md (Goal + acceptance criteria, frozen once reviewed); Phase 2 is a fresh session that implements from research.md alone until acceptance goes green; exit through two gates (living-proof acceptance + a verified-audit over the changed scope). Invoke when the user says "run the research flow", "two-phase dev", "research first, then build", or "write a research.md" (Chinese equivalents like「走 research 流程」「兩階段開發」also trigger); when a research.md already exists and the user says "execute research.md" (or「照 research.md 執行」), enter Phase 2 directly. Only trigger on an explicit request — an everyday "fix X / change X" must NOT auto-escalate into this heavyweight flow; pure information-research reports are not this skill (this is for code changes).
---

# Research-Exec (two-phase development)

Turn "the plan" into a file that is **handoff-able, acceptance-checked, and can't move the goalposts**. Three load-bearing mechanisms: **freeze** (once the Goal and acceptance criteria are signed off, no quiet edits), **scope-lock** (touching a file outside the list = a signal the research was incomplete), and the **handoff test** (Phase 2 runs in a fresh session with research.md as the *only* handoff artifact — if a clean context can't proceed from the file, the file is inadequate).

One iron rule runs through the whole flow: **load-bearing state must live in research.md, never only in the conversation** (the review stamp, embedded example assets, and environment preconditions are all instances of it).

## When to use / when not to

**Use**: multi-file feature work or refactors — mid-to-large changes worth researching before touching code.

**Don't use**:
- Small changes / one-shot edits → just do them
- Bug hunting → use your debugging flow, not this
- Plan only, no file, no execution → built-in Plan Mode
- Requirements too vague to even pick a direction → align with the user first (use a grilling/alignment skill if you have one), then come back
- Unattended / CI environments — this flow contains human-approval points and cannot complete without them

---

## Phase 1 — Research

1. **Confirm the requirement.** Ambiguous → resolve the ambiguity with the user first (use an alignment/grilling skill if available). Completion criterion: the Goal can be written in one sentence with only one possible reading.
2. **Scan the project.** Relevant files, dependencies, how things currently work. Completion criterion: a file-scope list (including files to be *created*, marked "(new)"), with one sentence per file on *why it will be touched*.
3. **Compare approaches.** At least 2 options, and **one of them must be "the minimal approach / do nothing"** — prevents strawman comparisons. Completion criterion: every option has a concrete "why chosen / why rejected" (not just "too complex").
4. **Write research.md** (template below; put it at the repo root; if another task already owns that name, use `research-<task-slug>.md`). Completion criteria: every field non-empty except the Deviation Log; every acceptance criterion is **a runnable command + expected output** — no vague words like "works correctly" or "handled properly"; every asset the plan references (example texts, fixtures, config values) is embedded **verbatim** or pinned to an exact path — a name alone is not a handoff.
5. **Paste the full text → user review.** Paste the freshly written research.md **in full into the conversation** (the actual file content, not a summary — the user is freezing the file itself; when it lives on a remote machine or a repo they aren't watching, reviewing a summary is signing blind). Then ask whether to freeze. On approval → **Goal and acceptance criteria freeze** (changing them later requires the user's sign-off); the file scope is a **lock**, not a freeze (Phase 2 may extend it through the backfill procedure). Completion criterion: full text pasted, explicit approval received, then write the review stamp `✅ Reviewed & frozen <date>` into the file header, and tell the user: "open a new session and say 'execute <filename>' to enter Phase 2." No stamp, no Phase 2.

### research.md template

```markdown
# Research: <task name>
<date> | <repo> | <branch> @ <commit hash or md5 snapshot — see anchor rules>
✅ Reviewed & frozen <date>  (written only after user sign-off in step 5)

## Goal (frozen)
One-sentence goal.

## Acceptance criteria (frozen)
- [ ] `<runnable command>` → <expected output>
- [ ] [human] <items only the user can verify (visual review, external accounts) — mark them in Phase 1>
- [ ] ...

## Environment preconditions
What must be in place before the acceptance commands can run: how to install deps, how to start services, which secrets, whether a jump host is needed.

## Current state & dependencies
How the relevant files work, who depends on whom, existing behavior to respect.

## Approaches compared
| Option | Summary | Why chosen/rejected |
|---|---|---|

## Implementation plan
Ordered steps.

## File scope (lock)
- `path/to/file` — why it will be touched
- `path/to/new_file` (new) — why it will be created

## Deviation Log
(Appended during Phase 2; one line each: date | what deviated / what was decided ad hoc | why)
```

**Anchor rules**: for a git directory, anchor to the commit hash — and the working tree must be clean at anchoring time; if dirty, or the directory isn't git at all, anchor instead to md5 snapshots of every file in the scope-lock list (bare hashes: macOS `md5 -q` / Linux `md5sum`, hash column only), noting the baseline machine. Multi-repo / multi-machine tasks: one anchor line per directory.

## Phase 2 — Execution (fresh session)

**Handoff test**: research.md is the only handoff artifact — do not go back and read the Phase 1 conversation. First check the header for the `✅ Reviewed & frozen` stamp — missing → stop and ask the user whether this file was actually reviewed. If you finish reading and cannot start work (key information missing) → that means research.md is inadequate: record it in the Deviation Log, backfill the research, update the file, then continue.

Before touching anything, compare the anchors against reality (commit vs HEAD, or per-file md5 vs the baseline machine's current values): any drift → first re-verify that "Current state & dependencies" and "File scope" still hold; record what broke in the Deviation Log and backfill.

Implement per the plan, run the acceptance criteria, fix until all green. Three disciplines throughout:

- **Freeze**: the Goal and acceptance criteria must not change. Failing acceptance is not a reason to edit acceptance; if you believe a criterion itself is wrong → stop, state why, change it only after the user agrees, and record it in the Deviation Log.
- **Scope-lock**: about to touch or create a file outside the list → stop. Backfill the research for that part, update "File scope" + the Deviation Log, *then* act. No "I'll just quickly change it". Derived files (lockfiles, generated code) that change as a consequence of in-scope edits are not violations and don't need listing. **Parallel tasks sharing files**: if a file you changed also sits inside another in-flight research.md's scope, write the new anchor (md5 / commit) into *that* file's Deviation Log when you're done — otherwise its session will misread your change as drift at startup and stall on backfill.
- **Deviation Log**: every decision that deviates from research.md, and every call you made that research.md didn't specify, goes in one line at the end of the file — never in a separate file; there is exactly one handoff artifact.

## Phase 3 — two exit gates

The two gates verify different things and cannot substitute for each other:

- **Gate A (Goal achieved)**: run every acceptance criterion **for real** and paste the actual output into your report message (research.md only gets its checkboxes ticked — the freeze covers the criteria's text; ticking isn't an edit). Living proof — not a dry-run, not "it should pass". For `[human]` items, "execution" means **asking the user on the spot via AskUserQuestion and getting their answer** — writing out review steps and then silently waiting is not a handoff, it's a stall. Completion criterion: every acceptance item has real execution output (`[human]` items = the user's explicit answer) matching expectations.
- **Gate B (nothing new broken)**: run `/verified-audit` (a separate skill: https://github.com/asd3358123/verified-audit), scope = the final file-scope list (including Phase 2 backfills), independent of git-diff semantics. Completion criterion: zero findings in scope, or the findings were put to the user via AskUserQuestion **and their decision received** — merely listing them is not adjudication.

**Gate re-run rule**: if code changes after either gate (e.g. fixing a Gate B finding) → re-run the affected acceptance criteria and Gate B — neither gate's evidence may predate the last code change.

## Wrap-up

- After both gates are green, **delete research.md** (the default) — it's a handoff file, not documentation; it expires the moment the task completes, and keeping it just leaves a permanent stray research file in the repo. Before deleting, if the Deviation Log is non-empty, sink the entries worth keeping into your notes / knowledge base, then delete. Multi-copy workspaces (local↔remote synced via rsync / scp): delete **every copy** — delete just one side and the next sync resurrects it (real case: one round deleted the remote copy, the next round's rsync pushed the local copy right back).
- Keep or commit it only if the user explicitly says so.
- For large efforts worth a full retrospective → archive one into your knowledge base (use a runbook-writer-style skill if you have one).
