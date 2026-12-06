---
name: groom
description: Groom a GitHub backlog across issues - rank priority, find duplicates and dependencies, and flag merge-conflict risk against work in flight. Report first, apply approved changes in one batch.
disable-model-invocation: true
argument-hint: "[optional focus, e.g. an epic number or 'only conflicts']"
---

# Groom

Grooming works **across** issues: how they rank, overlap, block each other, and collide with work already in flight. Per-issue work (agent briefs, moving an issue to `ready-for-agent`) belongs to `/triage`; point the user there instead of doing it.

The run is **read-only until the user approves**. Every write happens in step 5, in one batch.

## 1. Orient

1. Confirm the tracker is GitHub: `gh repo view --json nameWithOwner`. If the repo has no GitHub remote, or `docs/agents/issue-tracker.md` names another tracker, stop and say grooming supports GitHub only.
2. Learn the repo's **conventions** from `AGENTS.md`, `CLAUDE.md`, and `docs/agents/*.md` (all optional):
   - the triage-label mapping (`docs/agents/triage-labels.md`); default to the canonical names `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`;
   - which labels mean **queued**, **in progress**, and **epic**, and how epics map to releases or ordering.
   Fallbacks where the repo is silent: in progress = open PRs plus any label containing `in-progress`; epic = any issue with sub-issues or an `epic` label.
3. Note the user's focus argument, if any, and narrow the run to it.

Done when you can name, for this repo, the label strings for each triage state, queued, in progress, and epic.

## 2. Gather

1. **Backlog**: open issues that are unlabeled, `needs-triage`, `ready-for-agent`, or queued.
   `gh issue list --state open --limit 500 --json number,title,body,comments,labels,createdAt,parent,subIssues,blockedBy,blocking,assignees`
   Comments are evidence: an issue whose comments say "already fixed", "duplicate of", or "blocked on" is judged by them, not by its body alone.
2. **Epics**: open epics with their sub-issues and order. Context for priority only; epics are not groomed themselves.
3. **In flight**: every open PR and every in-progress issue's branch, with its changed files:
   `gh pr list --state open --json number,title,headRefName,files,isDraft,labels`
   The `files` field caps at 100; for a PR showing exactly 100, use `gh pr diff <n> --name-only`.
   For an in-progress issue without a PR, find its branch (`git ls-remote --heads origin`, matching the issue number) and diff it: `git fetch origin <branch> && git diff --name-only origin/<default>...FETCH_HEAD`.
4. **Footprint** of each backlog issue: the modules it will likely touch. Take paths and module names the issue text names. For a `ready-for-agent` or queued issue whose text names none, dispatch a read-only Explore subagent (batch several issues per agent) to name the likely modules.

Done when every backlog issue has a footprint (or is marked "unknown") and every in-flight item has a changed-file list.

## 3. Analyse

Run all four checks over the whole backlog.

### Duplicates

Cluster issues by shared intent, not shared words. Within a cluster decide:
- **duplicate**: same outcome; the older or better-specified issue is the original;
- **overlap**: partly shared scope; propose a "related to" comment on both.
Also check each backlog issue against recently closed issues (`gh issue list --state closed --limit 100`) for work already done.

### Dependencies

An issue is **blocked** when it needs another issue's output first: an API, a data model, a refactor, a decision. Read bodies for "after", "requires", "builds on", "once #N". Record each edge with its reason. Existing `blockedBy`/`blocking` edges are already recorded, and so are edges a repo convention keeps in issue text (for example a `Depends on:` line its automation reads); leave those in their convention's form and propose only missing ones, and flag recorded edges that look wrong. A scope that belongs inside an epic and is not yet its sub-issue gets a proposed `--parent`.

### Priority

Assign `prio:high`, `prio:medium`, or `prio:low` by this order:
1. issues in the epic currently being built (the one with in-flight work, or the repo's documented next release);
2. issues that unblock the most other issues;
3. bugs before enhancements;
4. the rest, oldest first.
A blocked issue never outranks its blocker. Note the deciding rule next to each assignment.

### Conflict risk

Compare each `ready-for-agent` or queued issue's footprint with every in-flight changed-file list, at module level (same directory or crate/package). Verdict per issue:
- **start now**: no overlap;
- **wait for #N**: overlap with in-flight item #N; name the shared modules;
- **unknown**: footprint unknown.
Conflict risk lasts only until #N merges, so it lives in the report and never on GitHub.

Done when every backlog issue has a priority, a conflict verdict (if `ready-for-agent` or queued), and has been compared against every other issue for duplicates and dependencies.

## 4. Report

Print the report in the session:

1. **Start next**: up to five issues to start now, by priority, each with its conflict verdict.
2. **Wait**: issues held by conflict risk or open blockers, with what they wait on.
3. **Duplicates and overlaps**: each cluster with the proposed action.
4. **Dependencies**: proposed edges and parent links, each with its reason; suspect existing edges.
5. **Needs `/triage`**: unlabeled and `needs-triage` issues worth triaging soon.
6. **Proposed changes**: one numbered list of every write step 5 would make, written as the exact `gh` commands.

Then ask which numbered changes to apply (all, a subset, or none).

## 5. Apply

Apply only the approved changes, in this order:

1. Create missing priority labels: `gh label create prio:high --color B60205`, `prio:medium` (`FBCA04`), `prio:low` (`0E8A16`).
2. Add `needs-triage` to approved unlabeled issues.
3. Priority: `gh issue edit <n> --add-label prio:<p>`, removing any other `prio:*` label.
4. Dependencies: `gh issue edit <n> --add-blocked-by <m>`; parents: `gh issue edit <n> --parent <epic>`.
5. Duplicates: copy any unique details from the duplicate into a comment on the original, then `gh issue close <dup> --duplicate-of <original> --comment "<body>"`.
6. Overlaps: comment "Related to #<m>: <one line on the shared scope>" on both.

Start every comment with:

```
> *This was generated by AI during backlog grooming.*
```

Done when every approved change is applied; report any command that failed, with its error.
