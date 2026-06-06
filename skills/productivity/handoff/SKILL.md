---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up — and the protocol for resuming from one.
argument-hint: "What will the next session be used for?"
---

A handoff is a contract between two sessions. The next session treats it as ground truth and acts on it **without re-checking** — so one unverified claim ("X is done", "feature Y isn't built", "table Z is dead") becomes wrong work it can't trace back. Confident phrasing is not verification. This skill governs both writing a trustworthy handoff and safely resuming from one.

## Writing

### 1. Capture state by running commands, not from memory

Before writing prose, run these and paste the real output — this is the anchor the reader checks for drift, plus the in-flight state that's easy to forget:

```sh
echo "anchor: $(git branch --show-current) @ $(git rev-parse --short HEAD) · $(date -u +%FT%TZ)"
git status --short            # uncommitted work the next session must not clobber
git worktree list             # work possibly in flight in another tree
gh pr list --state open       # PRs that may already contain the "remaining" work
```

### 2. Tag every load-bearing claim

A load-bearing claim asserts something is **done / not done / exists / missing / passing / broken** — anything the next session would act on. Tag each one:

- `[verified: <probe>]` — checked this session, with the probe: `[verified: grep — route exists in router]`, `[verified: SELECT count=0]`, `[verified: tests 52/52]`.
- `[UNVERIFIED: <source>]` — carried from memory, a prior handoff, an issue, or a code comment/label and not re-checked.

No probe? Either run the one-liner now and mark it `[verified: …]`, or mark it `[UNVERIFIED]`. Never write a done/not-built/dead claim as a bare fact.

### 3. Don't launder inherited claims

Repeating a prior handoff, an issue, or a "TODO"/"deprecated"/"done" comment doesn't make it true — that's how false claims propagate between sessions. A label is a claim to falsify, not a fact to forward. Re-verify it, or tag it `[UNVERIFIED: source]`.

### 4. Record reasoning, not just conclusions

- **Dead ends** — what you tried and rejected, so the next session doesn't repeat it.
- **Riskiest assumptions** — the claims most likely to be wrong, flagged so the reader attacks those first.
- **Source of truth** — name the canonical artifact (PRD / design doc / issue) and say "read it first, don't re-derive."
- **Next steps, each risk-tagged**: `[safe]` · `[irreversible — confirm first]` · `[blocked on <x>]`.

Keep a "Verified state" section visibly separate from "Assumptions / next steps" so the reader can tell checked from conjecture at a glance. Include a short **re-grounding commands** block: the probes the reader can re-run to confirm the verified state still holds (state drifts between write and read).

### 5. Logistics

- Save to the OS temp directory — not the workspace.
- Include a "Suggested skills" section.
- Don't duplicate other artifacts (PRDs, plans, ADRs, issues, commits, diffs) — reference by path/URL.
- Redact secrets and PII. If the user passed arguments, tailor the doc to that focus.

Before saving, re-read every load-bearing claim: is it `[verified: probe]` or `[UNVERIFIED]`? A bare "done / not built / dead" with neither is the defect this skill exists to prevent — probe it or flag it.

## Resuming from a handoff

A handoff is a starting hypothesis, not gospel. Before acting on it:

1. **Check drift** — compare the anchor SHA to current `HEAD` (`git log --oneline <anchor>..HEAD`); re-run `gh pr list` / `git worktree list`. "Remaining" work may have merged or be in flight since it was written.
2. **Re-probe every `[UNVERIFIED]` claim** before building on it — especially any "not built / missing / dead": grep the codebase first, so you don't rebuild what exists or delete what's live.
3. **Read the named source of truth** before re-deriving anything.
4. Run the handoff's **re-grounding commands** to confirm the verified state still holds.
