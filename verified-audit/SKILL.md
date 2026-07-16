---
name: verified-audit
description: Audit a codebase for security/correctness issues where EVERY reported finding is deterministically and adversarially verified — trustworthy enough to run unattended (CI gate, scheduled triage, batch over many repos). Use when the audit output's correctness matters and no human will hand-check each finding. Defaults to a single strong agent + verification, NOT multi-agent fan-out. Trigger on "verified audit" or "audit this for CI".
---

# Verified Audit

Produce an audit whose every finding has survived verification, so the output can be trusted **without a human re-checking it**. The value here is not finding *more* — it's that what you report is *real*.

## When to use
- **Unattended / repeatable runs**: CI audit gate on a PR, scheduled triage, batch over many repos — nobody is in the loop to catch a hallucinated finding.
- **High-stakes output** you won't manually review line by line.

## When NOT to use
- Quick interactive exploration where you'll read the output anyway — just audit directly. **You** are the verifier; the apparatus is overhead.

## Method (in order)

### 1. Scope
Pin down: the target (path / files), what classes of issue to look for, and what "done" means.

**Also pin the trust boundary** — where does untrusted input enter? (internet-facing web service = HTTP is untrusted / internal service = callers are authenticated peers / library = the caller is the boundary / operator CLI = operator inputs trusted, file inputs not / firmware = physical access in scope). Reachability *and* severity are judged against this: "command injection from an env var" is a real bug in a multi-tenant web service and a non-issue in an operator-run CLI. Get this wrong and every downstream verdict is calibrated to the wrong threat model.

If the project keeps a standing **FP-precedent file** (§3, exclusion rules), load it now.

### 2. Audit — a single strong agent, structured output
Run **one** strong agent (high effort) over the target. Require **structured** findings — each with `file`, `line`, `type`, `attack` (concrete impact), and `evidence` (a verbatim quote of the offending line).

**Do NOT fan out across many agents by default** (evidence: *Why these defaults* below). Only consider fan-out if the target genuinely exceeds one agent's context window (tens of thousands of lines); even then, score it against the single-agent baseline (§6) before trusting it.

### 3. Dedup before verify — batch mode only
When the input is a *batch* (many findings, multi-scanner output, or many repos), collapse duplicates **before** spending verifiers — verifying the same root cause N times is wasted spend and double-counts in the report. Skip this entirely for a handful of findings; it only pays off at scale.
- **Deterministic pass** (inline): cluster where same `file` (after path normalization) + same `category` (case-insensitive) + `line` within ~10. Keep the best-described record as canonical; mark the rest `duplicate → <canonical>`. A line-less record must not absorb a located one.
- **Semantic pass** (one cheap subagent, only if clusters stay ambiguous): "would fixing one fix the other?" DUP = same root cause / a shared vulnerable helper reported per call-site / a missing global protection reported per endpoint. DISTINCT = different tainted variables reaching different sinks / two independent bugs in the same helper. Give it only `id | file:line | category | title` — enough to cluster, not enough to leak one finding's reasoning into another's verification.

### 4. Verify — the load-bearing step
Every finding must survive **all** checks, or it is dropped:

- **Deterministic check** (do this first, it's free): the cited `file:line` must exist **and the verbatim-quoted `evidence` must still match that line**. If the line drifted, relocate by the quoted content — never trust a bare line number. A citation whose line is outside the file (or, in diff mode, outside the changed hunk range) is a **hallucinated reference — drop it.** Also drop findings whose severity/`status` is internally inconsistent. *(This is the "validate the model's output structurally before trusting it" layer — line-bounds + content-anchoring — that a deterministic pipeline wraps around every LLM claim.)*

- **Adversarial check**: an independent skeptic reads the cited code and tries to **refute** the finding, starting from the code itself (never the audit's description — start from the summary and you inherit its misreading). Default to *not-a-bug* when uncertain. Drop refuted findings.

- **Exclusion rules** — drop a finding that matches a standard false-positive class **even if technically accurate**, and cite which rule. These are the industry-standard-behavior calls a fresh skeptic re-litigates every run:
  1. Volumetric DoS / missing rate-limiting (infra layer) — but ReDoS / algorithmic-complexity / unbounded recursion still count.
  2. Test-only / dead / example / fixture code, or a crash with no security impact.
  3. Intended design (compression middleware; a weak algorithm offered *alongside* a strong one for back-compat).
  4. Memory-safety worries in memory-safe languages outside `unsafe`/FFI.
  5. SSRF where the attacker controls only the path, not host or protocol.
  6. User input flowing into an LLM prompt (prompt-injection is not a code vuln in the target).
  7. Object-storage path traversal where `../` doesn't escape a trust boundary.
  8. Trusted operator inputs (env vars, CLI flags) as the attack vector — **unless** the §1 trust boundary marks them untrusted.
  9. Client-side code flagged for a server-side vuln class; 10. outdated deps (separate process); 11. weak random for non-security use; 12. low-impact nuisance (log spoofing, CSRF-on-logout, self-XSS, open redirect); 13. missing-hardening with no concrete exploit path; 14. XSS in an auto-escaping framework (React/Vue/Jinja autoescape) unless a raw-HTML escape hatch (`dangerouslySetInnerHTML`, `v-html`, `|safe`); 15. unguessable-by-construction IDs (UUIDv4, 128-bit tokens) flagged "predictable"; 16. theoretical-only race/TOCTOU with no realistic window.
  - **Project precedents (`--fp-rules`)**: keep a per-project file of org-specific "this is by-design" calls and feed it to every verifier — e.g. `internal-only admin endpoint with admin:admin is intended auth`, `service X's stream/provider is internal, zero-auth by design`. These are exactly the calls that burn a re-audit's time every single run; write them down once.

- **Verify the source, not just the sink**: for any injection/taint class (SQLi, SSRF, command-exec), a confirmed verdict on the *sink* is not enough — trace backwards and **quote the first call-site `file:line`** that proves attacker-controlled input actually reaches it. The LLM reliably spots `fmt.Sprintf`-into-SQL but routinely *assumes* the input is attacker-controlled; if every caller passes a constant, it's a hardening note, not an exploitable HIGH. Treat confirmed HIGH/CRITICAL as provisional until the source is traced.

- **Fail loud, never silent**: a verifier that errors, times out, or returns an unparseable/empty verdict is **inconclusive — neither a pass nor a refute.** Bucket it separately and surface it; never let it silently fall through (a dropped real finding is a false-negative — the dangerous failure for a security gate). Same for the *audit* pass: if a batch's response fails to parse, the scan is **incomplete** — say so loudly, because "no findings" from a failed call is indistinguishable from "no findings because the code is clean." An incomplete scan does **NOT** pass the gate. *(This invariant — incomplete-scan ≠ clean — is the one that's been re-broken most; when you touch the scan→gate path, re-walk all of it, not just the line you were pointed at.)*

**How many votes.** One blind skeptic per finding is the **default and usually sufficient** — a single default-*skeptic* already supplies the independent view, and stacking votes mostly buys cost + false-positive noise (this is the adversarial≠fan-out finding: parallelism belongs at *per-finding* granularity, not stacked on one finding). Escalate to **N independent blind votes** — each starting from the code, none seeing the others' reasoning — only for a **high-stakes batch** where a single wrong verdict is expensive; then majority decides. On a split/tie or majority-inconclusive, break by the run's **noise policy**: `precision` → drop (fewer FPs, right for a hard CI gate); `recall` → keep as `needs_manual_test` (fewer misses, right when a false-negative is worse than review noise).

With more than a few findings, run the per-finding verification **in parallel**. Where an orchestration/Workflow tool exists (Claude Code has it; some headless / cloud runners don't — there, use parallel Agent dispatch with the same prompt + schema), use it (needs the user's opt-in to orchestration). Pattern (votes=1 default; set VOTES>1 only for high-stakes):

```js
// findings: [{file, line, type, attack}]  — from §2 (deduped in §3 if batch)
const VOTES = 1  // escalate only for high-stakes batches
const verdicts = await parallel(findings.flatMap(f =>
  Array.from({length: VOTES}, () => () =>
    agent(
      `Adversarially verify a claimed issue. Start from the CODE, not this description. ` +
      `Read ${f.file} around line ${f.line}. Claim: "${f.type} — ${f.attack}". ` +
      `Trace backwards: quote the first call-site file:line proving untrusted input reaches it. ` +
      `Drop if it matches a standard FP class (test/dead code, unreachable, intended design, ` +
      `trusted-operator input, auto-escaped XSS, …) or a project --fp-rules precedent. ` +
      `Is this a REAL, exploitable issue at that EXACT location? Default real=false if uncertain ` +
      `or if the cited line does not contain the described flaw.`,
      { schema: { type: 'object', properties: {
          real: { type: 'boolean' }, reason: { type: 'string' },
          first_link: { type: 'string' }, exclusion_rule: { type: 'string' } },
        required: ['real', 'reason'] } }
    ).then(v => ({ ...f, verdict: v }))))
const ok           = verdicts.filter(v => v.verdict && typeof v.verdict.real === 'boolean')
const confirmed    = ok.filter(v => v.verdict.real)          // majority-true if VOTES>1
const refuted      = ok.filter(v => !v.verdict.real)
const inconclusive = verdicts.filter(v => !v.verdict || typeof v.verdict.real !== 'boolean')
// inconclusive = verify call failed/empty — report it, do NOT drop (silent drop = false-negative)
```

A subtle measurement trap: when matching findings to files, use the **full path** (`dir/file.py`), never the basename — repeated filenames across directories silently collide and corrupt your scoring.

### 5. Rank by derived exploitability — confirmed findings only
"Real" and "critical" are **separate** judgments; don't let confirmation inflate severity. For each confirmed finding, recompute severity from **preconditions + access level**, independent of the scanner's/audit's claimed severity:
- Count every precondition that must hold to exploit; state the minimum access (unauthenticated-remote / authenticated / local / physical).
- Severity = the **LOWER** of the precondition tier (0 → HIGH, 1–2 → MEDIUM, 3+ → LOW) and the access tier. 3+ preconditions is almost never HIGH.
- A stated **threat-model match** may raise it **one** step, never two (so a named threat can't re-inflate a LOW to HIGH and defeat the precondition rule).
- Separately score the **claimed** severity −5..+5 from the stance of someone allergic to alert inflation, so the report surfaces over-claims (LOW dressed as HIGH). Sorting always uses the derived severity; the claimed label is presentation-only.

### 6. (Optional) Baseline calibration — not every run
Occasionally run a **second, independent** audit agent over the same target and diff: did the baseline surface anything the first pass missed? Tells you whether the single pass is leaving things on the table. A calibration check, not part of every run.

### 7. Report
Output **only the verified findings** — sorted by derived severity, then confidence — each with `file:line`, the concrete attack, the first-link reachability evidence, and the verifier's reason. Then list what was **refuted** and why (the exclusion rule # or refute reason — transparency is what makes the report trustworthy). Give **inconclusive** findings (verify failed) their own section so they're not mistaken for cleared. If any audit batch failed to parse, put an **"⚠️ scan incomplete"** banner at the top — a partial scan must not read as a clean one. End with one confidence line, e.g. *"N findings, each verified deterministically + adversarially; M refuted; K inconclusive."*

## Why these defaults (the evidence behind them)
- **Single agent, not fan-out** — across five benchmark configurations (4–46 planted defects; strong and weak models; forced and unforced decomposition; up to 90 files / 30 services), recursive/fan-out decomposition **never beat** a single strong agent on recall. It only added cost and false-positive noise. Decomposition is predicted to help only when the input genuinely overflows one agent's context — a threshold those tests never reached.
- **Verification is load-bearing** — LLM self-assessment over-claims; a deterministic reference check plus an adversarial skeptic catch plausible-but-wrong findings. This is precisely what makes the output safe to trust when no human is watching.
- **One vote, not N** — stance-splitting on a *single* finding hits diminishing returns fast; the independence that matters comes from the skeptic's default-refute stance, not from vote count. Votes>1 is a high-stakes escalation, not the baseline.

## Provenance (design layers adapted — not copied)
- **Exclusion rules + `--fp-rules` project precedents, dedup-before-verify, rank-by-derived-exploitability, precision/recall noise policy** — from `anthropics/defending-code-reference-harness` triage skill (its `--votes N` / `--fp-rules` design). Adapted: votes default **1** (the adversarial≠fan-out finding — parallelism belongs at per-finding granularity, not stacked on one finding), not its default 3.
- **Structural validation of model output (line-bounds + content-relocation), trust-boundary-first scoping** — from `alibaba/open-code-review`'s "deterministic pipeline wraps the LLM" (ASSURANCE_CASE.md: strict input parsing + JSON-schema'd responses + line-range checks against the actual diff).
- Not imported: their checkpoint/resume machinery (`_lib/checkpoint.py`) and interactive interview — both assume a repo-embedded harness this skill doesn't ship. If a batch ever gets large enough to exhaust context mid-run, revisit per-phase checkpointing then.
