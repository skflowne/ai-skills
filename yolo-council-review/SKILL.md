---
name: yolo-council-review
disable-model-invocation: true
description: "Compose a custom panel of expert reviewers based on the review goal, run them in parallel, then aggregate and verify findings. Use only when the user explicitly names and requests this skill."
---

# YOLO Council Review

Compose an expert panel tailored to the original goal, run reviewers in parallel, then synthesize their reports.

Unlike the fixed [council-review](../council-review/SKILL.md) panel, **you** decide who reviews and what each expert focuses on.

## Setup

Read and apply the canonical review contract in [pr-review](../pr-review/SKILL.md). Every panelist must invoke it independently; this skill composes specialist focus but does not replace or weaken its scope, isolation, fix-verification, or test-usefulness rules.

1. Ensure environment is ready for review.
2. Fetch details about the PR you were asked to review.
3. Fetch the corresponding issue(s).
4. Read the PR diff, linked issues, and any stated review goal. Identify what actually needs scrutiny.

## Compose the panel

Before spawning sub-agents, decide the expert roster from the **original goal** — issue intent, acceptance criteria, PR scope, and risk surface. Do not default to a generic four-person panel unless the change truly warrants it.

**Principles**

- Pick **2–6** experts. Fewer for narrow changes; more when the goal spans multiple domains.
- Name each expert by **domain**, not by generic reviewer title, when a specific lens fits better (e.g. "Node graph contracts reviewer" instead of "Architecture reviewer").
- Give each expert a **distinct, non-overlapping** focus. If two experts would hunt the same bugs, merge them.
- Skip experts that the goal does not need. A backend-only refactor does not need a UI/UX reviewer unless the issue says otherwise.
- Always include at least one expert whose job is to check **implementation vs issue intent** (correctness / acceptance criteria), unless the goal is purely non-code (e.g. docs-only with no behavioral claims).
- Always include at least one expert who reviews **design soundness and root cause** — whether the seams are right, not whether the behavior is right. Same exemption as above. Its focus: for each defect, name the invariant it is really protecting and ask who owns that invariant (one mechanism, or scattered guards and duplicate machines); whether each touched component is still coherent at its current size and responsibility count; and what `git log --name-only` over the touched files shows — files recurring across consecutive `fix:` commits, or an abstraction a later commit deleted in favor of inline guards. Give this to a distinct expert rather than bolting it onto the correctness reviewer, whose incentive is to find bugs that a patch can close.

**Examples** (illustrative — compose your own panel per goal)

| Original goal | Example panel |
|---------------|---------------|
| New graph node + registry/docs | Node-system contracts reviewer; Correctness & edge cases; Test coverage reviewer |
| Auth middleware change | Security & authz reviewer; Correctness & regression reviewer; API contract reviewer |
| Compose-node UI polish | UI/UX & a11y reviewer; Interaction/state reviewer; Visual consistency reviewer |
| Provider adapter integration | Security & secrets handling; Error/retry behavior; Mock/test strategy reviewer |

Briefly state your chosen panel to the user before spawning (expert name + one-line focus each).

## Expert panel

Spawn one sub-agent per chosen expert, **all in parallel**. Each reviewer uses the same base prompt with its assigned role and focus:

```
/skill:pr-review PR #{number}, but don't post inline comments — report your findings to your parent agent instead.

Provide actual evidence for every claim. Do not rely on hypotheticals that are unlikely to materialize. If unsure, search the codebase or fetch relevant docs. For every finding, provide a concise description, a realistic failure scenario, and evidence (for example file/line references, a test result, or authoritative documentation).

A realistic failure scenario has three parts, per the Failure scenario standard in pr-review: the concrete trigger (who does what, with which inputs and state, on a path a real user or caller actually takes), the mechanism (what the code then does wrong, at the cited file:line), and the real-world impact (what the person on the other end loses, sees wrong, cannot do, or is exposed to). Also say how a user reaches that state in normal use and how often. Discard — do not hedge and report — any finding whose scenario reduces to "could cause unexpected behavior," "is not ideal," or "a caller might misuse this," and any whose trigger the call sites, types, or validation already exclude. For findings that are not user-facing, the affected party is the next person to change this code: name the realistic edit, what silently breaks when they make it, and the user-visible defect that ships as a result.

Your expert role: {role}
Your focus areas: {focus}
```

Pass each sub-agent only the PR number, original issue context, original goal, target refs, repository profile, and its assigned role and focus areas. Do not pass author rationale, prior reviews, candidate findings, or another panelist's output. Spawn all panelists from fresh context and keep their outputs isolated until synthesis.

## Synthesis

Your job is to analyze all reviewer reports with a critical mindset — do not accept findings at face value. The panel performs the primary exploration. Once reports return, adjudicate their findings rather than starting a second broad, file-by-file PR review: investigate only material findings, disagreements, and evidence gaps. Return promptly once those are resolved; do not hunt for unrelated new issues.

- Cross-check overlapping findings; deduplicate and reconcile severity.
- Anything in a reviewer report shaped like "may not accept," "documented separately," "not guaranteed to," "assumes the endpoint," or issue-cited external docs → **WebFetch** the doc before assigning severity.
- Drop findings that lack evidence or are speculative.
- **Audit every failure scenario against the standard in [pr-review](../pr-review/SKILL.md).** Drop any finding whose trigger no real user or caller reaches, or whose impact you cannot state as a concrete real-world consequence — do not rescue it by downgrading it to a nit. Where a reviewer asserted a scenario without checking call sites, types, or validation, check them yourself before keeping it.
- Note where experts disagree and resolve with code/issue evidence.
- Attribute findings by the expert area you assigned, not by a fixed taxonomy.
- Preserve each finding's concise description, realistic failure scenario (trigger, mechanism, real-world impact, plausibility), and evidence through deduplication; a finding missing any of these is invalid.
- Apply the canonical test-usefulness standard to every test finding and to test code introduced by a proposed fix. Green output or a closed comment does not prove that a test prevents a regression or that its implementation is at the correct seam.

## Root-cause classification

Mandatory, after dedupe, before you write the fix plan — regardless of which experts you composed. Group the surviving findings into **clusters** that share a root cause — same invariant, same state, same seam. A cluster may hold one finding.

Answer, per cluster:

1. Is this a local bug, or a symptom of a wrong seam / wrong state model?
2. Is this component's design still correct at its current size and responsibility count?
3. Is the architecture of the feature/module sound, judged against the invariants it must maintain?

Then classify every cluster. There is no default and no "unclear" — an unclassified cluster is an incomplete review.

| Class | Meaning | Resolution |
|-------|---------|------------|
| `local-bug` | The seam is right; the logic inside it is wrong. | Patch it in place. |
| `wrong-seam` | The invariant has no single owner, or lives in the wrong place. Patching treats a symptom. | Escalates to a refactor task. **Must not be patched.** |

Evidence that makes a cluster `wrong-seam` — any one is sufficient:

- The same invariant is enforced in more than one place (duplicate mechanisms, parallel guards protecting one piece of state).
- The obvious fix would add another guard, flag, or ref to state that already has several.
- A touched file recurs across more than two consecutive `fix:` commits.
- A previous abstraction covering this invariant was deleted in favor of inline guards.
- The finding lives in responsibility a component has accreted beyond what its name implies.

A `wrong-seam` cluster must state its invariant in one sentence — "UI always converges to the last server-accepted write," "planner entry and calendar block always describe the same range." A cluster that cannot name its invariant is `local-bug`.

**Escalation rule.** Report `wrong-seam` clusters as refactor tasks: restate the invariant, extract or redesign the mechanism that owns it (with unit tests on the extracted mechanism), then re-run the existing behavioral suite unchanged. Never as another guard clause. Do not downgrade a cluster to `local-bug` because the patch would be smaller, the round is late, or the diff is already large — say the design is wrong when it is wrong.

## Handoff

1. Drop anything already posted on the PR or tracked in a follow-up issue unless new evidence warrants an update.
2. Follow the canonical [review output contract](../pr-review/SKILL.md#review-output-contract). If no findings survive, return only `No findings.` plus material validation or limitations, then stop the handoff; do not include per-expert verdicts, clean-area summaries, empty plans, rejected candidates, or ask for plan approval.
3. When findings survive, use one severity-ordered list. Add expert area, cluster, and classification inline as compact metadata rather than separate expert sections.
4. Use one **Resolution chunks** section as the complete fix plan. Reference finding IDs rather than repeating evidence. Label `wrong-seam` chunks and name their invariant; do not duplicate them in a separate refactor list. Omit empty sections.
5. Ask the user if they accept the plan.
6. If approved, follow [github-pr-review](../github-pr-review/SKILL.md) to post the result once as a `COMMENT`, never inline or as `REQUEST_CHANGES`. Create follow-up issues only for verified work outside the current target and link them without restating their full content.
