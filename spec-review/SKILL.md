---
name: spec-review
description: Read a specification document (any kind — frontend, backend, API, product, RFC, technical design) and produce a review file next to it with grouped suggestions covering completeness gaps, clarity/ambiguity, technical feasibility, consistency, and miscellaneous technical improvements. Use when the user asks to "review a spec", "critique this spec", "check my spec for gaps", or points at a spec doc and asks for suggestions.
---

# spec-review

Reads ONE specification document and emits ONE Markdown review file next to it. The review is grouped by category, ranked by severity within each group, and every finding cites the section (and line where possible) it refers to so the author can jump to it.

## Ground rules

1. **Read the whole document first.** Do not start writing findings until you have read every section top to bottom. Cross-section consistency issues are invisible if you skim.
2. **Cite locations.** Every finding names the section heading and, where useful, the line number (`§4. Authentication, line 127`). Vague findings ("this is unclear") are useless.
3. **Concrete over generic.** "The retry policy is undefined — is it fixed, exponential, or bounded by a max? Section 6 assumes retries happen but §8 does not specify." beats "Retry behavior needs work."
4. **Suggest, don't rewrite.** The author's job is to fix; your job is to surface. Propose *one* concrete option per finding when it clarifies the ask, but do not draft the full replacement text.
5. **Distinguish blocking from nit.** A missing auth flow is not the same as a typo. Use the severity labels below consistently.
6. **Do not invent facts.** If the spec is silent on a topic, that's a completeness gap — do not fill it in with what you assume the author meant.

## Steps

Track progress with TaskCreate so the user can see where you are.

### 1. Identify the target spec

If the user named a file, use it. Otherwise ask which spec to review — do not guess from files that happen to be open in the IDE. Confirm the absolute path before proceeding.

### 2. Read it end-to-end

Read the entire document in one pass. Use the Read tool on the whole file (not partial ranges) unless it exceeds the tool's limit — then read it in contiguous chunks so nothing is skipped.

While reading, take internal notes on:

- **Structure** — what sections exist, what's missing that a doc of this kind usually has.
- **Terminology** — every domain term used, and whether it's defined.
- **Cross-references** — every "see §X" or forward reference. Track them; you'll verify them in step 4.
- **Assumptions** — every "the system will…" / "the user must…" statement. Track them; each is a claim that may or may not be feasible.
- **TBDs, TODOs, question marks, "TBD", "TODO", "?", "???", "to be determined", empty subsections** — these are explicit gaps.

Do not start writing the review until this pass is done.

### 3. Analyze across five categories

For each category, list every finding you can substantiate. It's fine (and expected) that some categories yield many findings and others yield none.

**A. Completeness gaps** — what's missing that a reader would need to implement or evaluate the spec?
- Explicit TBDs / TODOs / empty sections.
- Undefined behavior at edges (empty state, error state, concurrent access, timeouts, retries, permissions, offline).
- Missing sections a doc of this kind should have (e.g., a frontend spec with no auth section, an API spec with no error-response format, a product spec with no acceptance criteria).
- Referenced-but-not-defined artifacts ("the settings page" is mentioned but never specified).

**B. Clarity & ambiguity** — where can two competent readers reach different conclusions?
- Vague quantifiers ("fast", "many", "large", "recent", "sometimes") without numbers.
- Undefined domain terms.
- Passive voice hiding *who* does the thing ("the token is refreshed" — by client or server?).
- Requirements phrased as descriptions ("the system supports X") vs. behaviors ("when the user does A, the system does B").
- Sentences that admit more than one reasonable reading.

**C. Technical feasibility** — is anything specified physically or architecturally hard, impossible, or risky?
- Race conditions implied by the described flow.
- Security anti-patterns (secrets in localStorage, tokens in URLs, unbounded retries, missing rate limits).
- Scale assumptions unsupported by the described design (N+1 queries, unbounded fan-out, sync operations on hot paths).
- Dependencies on unavailable / deprecated / expensive components.
- Latency-, memory-, or storage-budget claims that the described design won't hit.

**D. Consistency** — where does the spec contradict itself?
- Terminology drift — the same concept named two different ways, or one name used for two concepts.
- Section A says X, Section B implies not-X.
- Type / schema mismatches across sections (e.g., `userId: string` in §4 vs `userId: number` in §7).
- Cross-references that point at the wrong section, a missing section, or nothing at all.
- Diagrams that don't match the prose next to them.

**E. Miscellaneous technical suggestions** — anything else a careful reviewer would flag.
- Non-standard approaches where a standard exists (mint your own JWT lib vs. use a library).
- Testability concerns (how would you verify this behavior?).
- Observability gaps (nothing logged / metered on a critical path).
- Naming / API-shape smells (verbs mixed with nouns, plural/singular drift, inconsistent casing).
- Accessibility, i18n, or privacy considerations that appear absent.

For each finding, capture:

- **Category** (A–E)
- **Severity**: `blocker` (spec cannot be implemented as-is), `major` (implementation will be wrong or costly to fix later), `minor` (should fix but non-blocking), `nit` (style / polish)
- **Location** — section heading, line number if useful
- **Finding** — one or two sentences stating the problem concretely
- **Why it matters** — one sentence: what breaks, or what a reader gets wrong
- **Suggested direction** — optional; one concrete option, not a rewrite

### 4. Verification pass

Before writing the review, walk your findings list once and check:

- Every finding cites a specific location. Drop any that don't.
- No finding is a duplicate of another. Merge duplicates.
- Every "consistency" finding names both sides of the contradiction.
- Every "feasibility" finding names the concrete failure mode, not just "this seems hard".
- Severities are calibrated: if everything is a blocker, nothing is.

### 5. Write the review file

Output path: same directory as the spec, filename `<spec-basename>.review.md` (e.g., `FRONTEND-IMPLEMENTATION-SPEC.md` → `FRONTEND-IMPLEMENTATION-SPEC.review.md`). Confirm the path with the user before writing if the target already exists.

Use this outline:

```markdown
# Review of <spec filename>

**Reviewed:** <YYYY-MM-DD from the # currentDate block in context, or ask if absent>
**Reviewer:** Claude (spec-review skill)
**Spec version reviewed:** <first line / title of the spec, or the file's last-modified date if no version marker>

> **Where fixes are applied.** The original spec is treated as a stable baseline. Fixes for findings in this review are applied to `<spec-basename>-EDIT.md` (a sibling working-edit copy), which carries a **Change log** at its end mapping each edit back to a finding ID here. Checkboxes in the "Findings by severity" section below are ticked as edits land in the EDIT file. If the user has said "just make suggestions, don't touch anything", omit this block and leave the checkboxes as plain bullets.

## Summary

<3–6 sentences: overall shape of the spec, its biggest strengths, and the 2–3 most important things to fix. Name counts by severity: "N blockers, N major, N minor, N nits.">

## A. Completeness gaps
<Findings, most-severe first. Each finding as its own subsection.>

### A1. <short title> — <severity>
**Location:** §<n>. <section heading>, line <n>
**Finding:** <one or two sentences>
**Why it matters:** <one sentence>
**Suggested direction:** <optional, one option>

<...more findings...>

## B. Clarity & ambiguity
<same shape>

## C. Technical feasibility
<same shape>

## D. Consistency
<same shape>

## E. Miscellaneous technical suggestions
<same shape>

## Findings by severity

Format each entry as a GitHub-flavored task-list checkbox so the user can tick fixes off as they land. Once a fix is applied (see step 7), append `— fixed <YYYY-MM-DD> in EDIT` (or `— fixed <YYYY-MM-DD>` if the fix went to the baseline).

### Blockers
- [ ] A3 (short label)
- [ ] C1 (short label)
- [ ] D2 (short label)

### Major
- [ ] A1 (short label)
- [ ] B2 (short label)
- [ ] C4 (short label)
- [ ] D1 (short label)

### Minor
- [ ] B1 (short label)
- [ ] B3 (short label)
- [ ] E2 (short label)

### Nits
- [ ] E1 (short label)

## What's already strong

<Optional but encouraged: 2–5 bullets naming what the spec does well. Reviews that are only critical are hard to act on — this section anchors the tone.>
```

Sections A–E with zero findings should still appear with the text `No findings.` — a missing section reads as "not checked", which is worse than "checked, nothing found".

### 6. Hand-off

Print:

```
Review written.
- Spec: <full path>
- Review: <full path>
- Findings: <N total> (<X> blockers, <Y> major, <Z> minor, <W> nits)
- Categories with findings: <A, C, D>
- Categories with no findings: <B, E>
```

Do not commit the file. The user reviews and decides.

### 7. Applying fixes (only when the user asks)

Writing the review is one job; applying its findings is another. Do not start applying fixes as part of the initial run — wait for the user to ask ("let's fix these", "work through them", "apply the fixes", or similar).

When the user does ask, use this workflow so document progress stays trackable and the original spec stays a stable baseline:

1. **Make a working-edit copy.** If `<spec-basename>-EDIT.md` doesn't exist yet, copy the original spec to it (`cp` is fine — preserve exact content). All fix edits go to this EDIT file, **never** to the original spec, unless the user explicitly says otherwise. The reader-note at the top of the review file already tells the user this is the arrangement.
2. **Add a top-of-file banner** to the EDIT file on first creation:
   > **Working-edit copy.** This is a trackable-edit fork of `<original spec filename>`. Findings from `<review filename>` are applied here so the original stays a stable baseline. See the **Change log** at the bottom of this file for what has been changed and why.
3. **Append a `## Change log` section at the end of the EDIT file.** Every edit lands as a dated bullet naming the finding ID, severity, section touched, and a one-sentence description of the change. Example:
   > - **2026-07-23 — D2 (blocker).** §9.1 room-status state diagram: added `useSupervisorInspections=true` to the "Move to Inspect (no checklist items exist)" transition so it symmetrically gates on the same flag as the "Mark Clean" transition below it.
4. **Tick the checkbox in the review file** as each fix lands. Format: `- [x] D2 (short label) — fixed <YYYY-MM-DD> in EDIT`. If a fix is only partial (e.g., a suggested-direction that names three moves and you only did two), say so in the change log entry and leave the box unchecked, or tick it and add `— partial:` with what wasn't done.
5. **Do not apply a fix that requires product/backend input.** Blockers/majors flagged as "needs a decision from Architecture / product / DBA" should stay unchecked. Say what you'd need before you'd act.
6. **If the user asks you to edit the original spec directly** (not the EDIT copy), confirm once — most users prefer the EDIT-file workflow so review-driven changes are trackable and reversible. Only skip the EDIT copy if the user is explicit that they want in-place edits.

The goal is that at any point the user can (a) see which findings remain by scanning the checkboxes in the review file, and (b) see what changed and why by reading the change log in the EDIT file — with the original spec preserved as an untouched baseline for diffing or rollback.

## Notes

- If the spec is very large (>1000 lines), it is still one document — do not split the review across multiple files.
- Do not modify the spec itself while writing the review (step 5). The review lives alongside it. Edits to the spec only happen in step 7, and even then they go to `<spec-basename>-EDIT.md`, not the original — unless the user explicitly asks for in-place edits.
- If the user asks you to *also* fix the findings, that is step 7 — finish the review first so the fix work can be scoped.
- "The spec is silent on X" is a completeness gap (category A), not a feasibility issue. Do not conflate them.
- If the spec is a work-in-progress and the user knows some sections are stubs, ask which sections are in-scope for review before starting — reviewing a section the author knows is empty wastes both of your time.
