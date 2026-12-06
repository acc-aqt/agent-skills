# agent-skills

Agent skills I use alongside [mattpocock/skills](https://github.com/mattpocock/skills).

## groom

Grooms a GitHub backlog across issues, which `/triage` (one issue at a time) does not:

- **Priority**: ranks issues into `prio:high|medium|low` (current epic first, then whatever unblocks the most, then bugs, then oldest).
- **Duplicates and overlaps**: clusters issues by intent and proposes closing true duplicates.
- **Dependencies**: proposes GitHub "blocked by" links and epic parents.
- **Merge-conflict risk**: compares the modules each ready issue will likely touch with the files changed on open PRs and in-progress branches, and says "start now" or "wait for #N".

It prints a report first and applies only the changes you approve, in one batch. It reads each repo's conventions at run time from `AGENTS.md`/`CLAUDE.md` and the `docs/agents/*.md` files that `/setup-matt-pocock-skills` writes, so it needs no per-repo setup. GitHub only, via the `gh` CLI (2.94+ for `--add-blocked-by`).

### Install

```sh
npx skills add acc-aqt/agent-skills
```

Or copy `skills/groom/` into `~/.claude/skills/`. Run it with `/groom`, optionally with a focus: `/groom 89`, `/groom only conflicts`.
