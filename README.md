# agent-skills

Agent skills I use alongside [mattpocock/skills](https://github.com/mattpocock/skills).

## groom

Grooms a GitHub backlog across issues, which `/triage` (one issue at a time) does not:

- **Priority**: ranks issues into high, medium, and low, using the repo's priority labels or `prio:high|medium|low` by default (severe bugs first, then the current epic, then whatever unblocks the most, then bugs, then by reactions and age). `prio:high` is capped at roughly one cycle's worth; `prio:low` is the default. Each run clears `prio:*` labels that went stale.
- **Duplicates and overlaps**: clusters issues by intent and proposes closing true duplicates.
- **Dependencies**: proposes GitHub "blocked by" links and epic parents.
- **Merge-conflict risk**: compares the modules the top-ranked ready issues will likely touch with the files changed on open PRs and in-progress branches, and says "start now", "no code", or "wait for #N".

Agent work (`ready-for-agent`) and human work (`ready-for-human`) share one ranking; the report's "Start next" list has a lane for each. `needs-info` issues are checked for duplicates and dependencies but not ranked.

It writes the report as an HTML page (opened in your browser) with a short summary in the session, and applies only the changes you approve, in one batch. Approve in the terminal (`all`, `1-5, 8`), or tick changes in the page and paste the line its "Copy selection" button copies. After applying, the page is updated with each change's status. It reads each repo's conventions at run time from `AGENTS.md`/`CLAUDE.md` and the `docs/agents/*.md` files that `/setup-matt-pocock-skills` writes, so it needs no per-repo setup. It is built as a companion to mattpocock/skills but works without them, falling back to default label names. Backlogs over 150 issues are groomed one epic, milestone, or label at a time (the limit is set at the top of `SKILL.md`). GitHub only, via the `gh` CLI (2.94+ for `--add-blocked-by`).

### Testing

Tested by use on real backlogs, not by an automated suite. Report bad rankings or false duplicates as issues.

### Install

```sh
npx skills add acc-aqt/agent-skills
```

Or copy `skills/groom/` into `~/.claude/skills/`. Run it with `/groom`, optionally with a scope (an epic, milestone, or label) and/or `only <check>` (`duplicates`, `dependencies`, `priority`, `conflicts`): `/groom 89`, `/groom only conflicts`, `/groom 89 only duplicates,dependencies`.
