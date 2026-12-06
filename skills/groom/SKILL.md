---
name: groom
description: Groom a GitHub backlog across issues - rank priority, find duplicates and dependencies, and flag merge-conflict risk against work in flight. Report first, apply approved changes in one batch.
disable-model-invocation: true
argument-hint: "[optional focus: an epic, milestone, or label; and/or 'only <check>']"
---

# Groom

Grooming works **across** issues: how they rank, overlap, block each other, and collide with work already in flight. Per-issue work (agent briefs, moving an issue to `ready-for-agent` or `ready-for-human`) belongs to triage; groom ranks agent and human work together and never reroutes between them. If a `triage` skill is available in this session, point the user to `/triage`; otherwise say "triage" and leave the method to them.

The run is **read-only on GitHub until the user approves**. Every GitHub write happens in step 5, in one batch; the only local write is the HTML report.

**Size limit**: `MAX_BACKLOG = 150`. Above this many backlog issues, a single run gets too shallow to trust; step 2 asks for a focus instead. Change the number here if your backlogs need it.

## 1. Orient

1. Confirm the tracker is GitHub: `gh repo view --json nameWithOwner`. If the repo has no GitHub remote, or `docs/agents/issue-tracker.md` names another tracker, stop and say grooming supports GitHub only.
2. Learn the repo's **conventions** from `AGENTS.md`, `CLAUDE.md`, and `docs/agents/*.md` (all optional; `docs/agents/` is written by `/setup-matt-pocock-skills`):
   - the triage-label mapping (`docs/agents/triage-labels.md`); default to `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`;
   - which labels mean **queued**, **in progress**, and **epic**, and how epics map to releases or ordering;
   - which labels mean **high**, **medium**, and **low** priority; default to `prio:high`, `prio:medium`, `prio:low`. Every `prio:*` below means the repo's priority labels;
   - any definition of a **severe** bug, which replaces the default in step 3.
   Fallbacks where the repo is silent: in progress = open PRs plus any label containing `in-progress`; epic = any issue with sub-issues or an `epic` label.
3. Parse the user's argument, if any. It has two optional parts:
   - **scope**: an epic, milestone, or label. Narrow the backlog to it; the run only proposes changes for issues inside the scope;
   - **checks**: `only <check>`, where check is `duplicates`, `dependencies`, `priority`, or `conflicts` (several allowed, comma-separated). Run only those checks in step 3 and report only their sections in step 4. `conflicts` still needs a priority ranking for its shortlist: compute it, but propose no priority changes.
   Anything else: ask what the user meant before gathering.

Done when you can name, for this repo, the label strings for each triage state, each priority, queued, in progress, and epic.

## 2. Gather

Fetch cheaply first; read full text only where a decision needs it.

1. **Index** every open issue, without bodies or comments:
   `gh issue list --state open --limit 500 --json number,title,labels,createdAt,issueType,milestone,reactionGroups,parent,subIssuesSummary,blockedBy,blocking,assignees`
   If this returns exactly 500 issues, the index is truncated: say so and ask for a scope (step 1.3) before going on.
   The **backlog** is open issues that are unlabeled, `needs-triage`, `ready-for-agent`, `ready-for-human`, or queued, excluding epics and in-progress issues. Each ready issue has a **lane**: `human` for `ready-for-human`, `agent` for `ready-for-agent` and queued.
   **Context issues** are open `needs-info` issues. They count for duplicates and dependencies only: no priority, never in Start next.
2. **Size check**: if the backlog (after any focus) exceeds `MAX_BACKLOG`, stop. Group the backlog by epic, milestone, and label from the index, print the groups with their counts, and ask which one to groom first.
3. **Bodies** of backlog and context issues, which dependency and severity checks need:
   `gh issue view <n> --json body` (or one `gh issue list ... --json number,body` call filtered to them).
4. **Candidate clusters**: from titles, labels, and bodies of backlog and context issues, group issues that may be duplicates, overlaps, or dependencies of each other. Fetch **comments** only for issues in a cluster and for bug issues: `gh issue view <n> --json comments`. Comments are evidence: an issue whose comments say "already fixed", "duplicate of", or "blocked on" is judged by them, not by its body alone.
5. **Epics**: open epics with their sub-issues and order, and open milestones with due dates. Context for priority only; epics are not groomed themselves.
6. **In flight**: every open PR and every in-progress issue's branch, with its changed files:
   `gh pr list --state open --json number,title,headRefName,files,isDraft,labels`
   The `files` field caps at 100; for a PR showing exactly 100, use `gh pr diff <n> --name-only`.
   For an in-progress issue without a PR, find its branch (`git ls-remote --heads origin`, matching the issue number) and diff it: `git fetch origin <branch> && git diff --name-only origin/<default>...FETCH_HEAD`.

Done when every backlog and context issue has a body, every cluster member and bug has its comments, and every in-flight item has a changed-file list.

## 3. Analyse

Run the checks in this order; each uses the one before.

### Duplicates

Cluster issues by shared intent, not shared words. Within a cluster decide:
- **duplicate**: same outcome; the older or better-specified issue is the original;
- **overlap**: partly shared scope; propose a "related to" comment on both.
Also check each cluster against recently closed issues (`gh issue list --state closed --limit 100 --json number,title,stateReason`) for work already done.

### Dependencies

An issue is **blocked** when it needs another issue's output first: an API, a data model, a refactor, a decision. Read bodies for "after", "requires", "builds on", "once #N". Record each edge with its reason. Existing `blockedBy`/`blocking` edges are already recorded, and so are edges a repo convention keeps in issue text (for example a `Depends on:` line its automation reads); leave those in their convention's form and propose only missing ones, and flag recorded edges that look wrong. A scope that belongs inside an epic and is not yet its sub-issue gets a proposed `--parent`.

### Priority

Rank the backlog by the first rule that separates two issues:

0. **severe bugs**: a bug (`issueType` Bug, or a `bug` label when the issue has no type) that has a label containing `critical`, `severity`, `p0`, or `security`, or whose body or comments describe data loss, a crash, a security hole, or a broken main workflow. A repo definition from step 1 replaces this test;
1. issues in the epic currently being built: the one with in-flight work, the repo's documented next release, or the open milestone with the nearest due date;
2. issues that unblock the most other issues;
3. bugs before enhancements;
4. the rest, by total reactions (most first), then oldest first.

A blocked issue never outranks its blocker. An issue blocked by a context (`needs-info`) issue keeps its rank but cannot enter Start next; it goes to Wait.

Agent and human issues share one ranking and one set of buckets. Then cut the ranked list into buckets:
- `prio:high`: the top of the list, capped at what could start in the next cycle (about 10% of the backlog, at least one, unless the repo documents a cycle size). Severe bugs are always high, even past the cap;
- `prio:medium`: the rest of the issues decided by rules 1–3;
- `prio:low`: everything else. Low is the default.

Note the deciding rule next to each assignment.

### Conflict risk

Skip this check, and say so in the report, when nothing is in flight.

Otherwise, work out the **footprint** (likely modules touched) of the Start-next shortlist plus the next five issues by priority in each lane. Take paths and module names the issue text names. For the rest, dispatch one read-only Explore subagent with the batch to name the likely modules, or "no code" for work that changes no code (a decision, credentials, a vendor call, a design review); an issue it cannot place is "unknown".

Compare each footprint with every in-flight changed-file list, at module level (same directory or crate/package). Verdict per issue:
- **start now**: no overlap;
- **no code**: no code footprint, so nothing to collide with; counts as start now;
- **wait for #N**: overlap with in-flight item #N; name the shared modules;
- **unknown**: footprint unknown.
Conflict risk lasts only until #N merges, so it lives in the report and never on GitHub.

Done when every backlog issue has a priority, every shortlisted issue has a conflict verdict (or the check was skipped), and every cluster has a duplicate/overlap/dependency decision.

## 4. Report

The report has six sections:

1. **Start next**: two lanes, agent and human, each with up to five issues to start now, by priority, each with its conflict verdict.
2. **Wait**: issues held by conflict risk or open blockers, with what they wait on; an issue blocked by a `needs-info` issue waits on "info in #N".
3. **Duplicates and overlaps**: each cluster with the proposed action.
4. **Dependencies**: proposed edges and parent links, each with its reason; suspect existing edges.
5. **Needs triage**: unlabeled and `needs-triage` issues worth triaging soon, plus ready issues that look routed to the wrong lane (for example an agent issue that needs a product decision), with a one-line reason. Groom does not relabel them.
6. **Proposed changes**: one numbered list of every write step 5 would make, written as the exact `gh` commands. Stale-label removals (step 5.3) are listed one per line, like every other write.

### HTML report

Render the full report, plus the complete priority ranking with each issue's deciding rule, into the HTML template next to this file, `report-template.html`:

1. Write the report data as JSON (shape below) to `$TMPDIR/groom-<repo-name>-<YYYY-MM-DD>.json` (`/tmp` if `TMPDIR` is unset). Escape every `<` in string values as `<`.
2. Insert it into the template where the line `GROOM_DATA` stands:
   `awk 'FNR==NR{d=d $0 "\n"; next} /^GROOM_DATA$/{printf "%s", d; next} {print}' <json> <skill-dir>/report-template.html > <same path>.html`
3. Open it: `open <html>` on macOS, `xdg-open <html>` on Linux. If that fails, just print the path.

JSON shape (omit sections a scoped `only <check>` run skipped, and say why in `notes`):

```json
{
  "repo": "owner/name", "date": "YYYY-MM-DD", "scope": "milestone v2 or null",
  "checks": ["duplicates"], "phase": "proposed",
  "notes": ["Conflict risk skipped: nothing in flight."],
  "summary": { "backlog": 42, "high": 4, "medium": 11, "low": 27, "duplicates": 2, "overlaps": 1, "dependencies": 5, "inFlight": 3 },
  "startNext": [{ "number": 12, "title": "...", "lane": "agent | human", "priority": "high", "verdict": "start now | no code | wait for #N | unknown", "note": "shares src/api with #40" }],
  "wait": [{ "number": 15, "title": "...", "waitsOn": "#40 (src/api), blocked by #9, or info in #31" }],
  "clusters": [{ "kind": "duplicate | overlap", "issues": [7, 19], "original": 7, "action": "close #19 as duplicate of #7" }],
  "dependencies": [{ "issue": 21, "kind": "blocked-by | parent | suspect", "target": 9, "reason": "needs the schema from #9" }],
  "needsTriage": [{ "number": 30, "title": "...", "why": "reported crash, unlabeled" }],
  "ranking": [{ "rank": 1, "number": 12, "title": "...", "lane": "agent | human or null", "current": "low or null", "proposed": "high", "rule": "0: severe bug" }],
  "changes": [{ "id": 1, "description": "Raise #12 to high", "command": "gh issue edit 12 --add-label prio:high" }]
}
```

Priorities in the JSON are `high`, `medium`, `low`, or `null`, whatever the repo's label strings are. `#N` in free text becomes a link. `changes[].id` matches the numbering in the session.

### In the session

Print a short summary (backlog size, bucket counts, the Start-next issues per lane), the HTML path, and the numbered **Proposed changes** list. The other sections live in the HTML only.

Then ask which numbered changes to apply. Accept `all`, `none`, a list or ranges (`1-5, 8`), or the `apply 1, 3, 4` / `apply none` line that the report's "Copy selection" button produces.

## 5. Apply

Apply only the approved changes, in this order:

1. Create missing priority labels (only the `prio:*` defaults; repo-documented labels already exist): `gh label create prio:high --color B60205`, `prio:medium` (`FBCA04`), `prio:low` (`0E8A16`).
2. Add `needs-triage` to approved unlabeled issues.
3. Stale priority: `gh issue edit <n> --remove-label prio:<old>` for each issue whose bucket changed, and for each in-progress issue that still carries a `prio:*` label. Closed issues are left alone.
4. Priority: `gh issue edit <n> --add-label prio:<p>`.
5. Dependencies: `gh issue edit <n> --add-blocked-by <m>`; parents: `gh issue edit <n> --parent <epic>`.
6. Duplicates: copy any unique details from the duplicate into a comment on the original, then `gh issue close <dup> --duplicate-of <original> --comment "<body>"`.
7. Overlaps: comment "Related to #<m>: <one line on the shared scope>" on both.

Start every comment with:

```
> *This was generated by AI during backlog grooming.*
```

Then update the HTML report: in the same JSON set `"phase": "applied"` and give each change a `"status"` of `applied`, `skipped` (not approved), or `failed` with an `"error"` holding the command's error. Re-run the `awk` step to overwrite the same HTML file, and print its path.

Done when every approved change is applied and the HTML report shows each change's status; report any command that failed, with its error.
