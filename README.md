# agent-skills

Agent skills by Eric Hunt. Each skill folder holds a `SKILL.md` and works on
its own, in any agent that reads skills.

| Skill | What it does |
| --- | --- |
| [set-foundation](set-foundation/) | Lays down a project's architecture rules and tiers each one `foundational`, `in question` or `contract` |
| [review-boundary](review-boundary/) | Reviews a finished phase before it merges: what was decided without asking, and where the design strained |
| [plan-next](plan-next/) | Brings `ROADMAP.md` up to date with the issue tracker at the start of a phase, then agrees the order |
| [creating-echo-picklists](creating-echo-picklists/) | Reference for Echo 525 methods and Cherry Pick picklists |

## The codessence plugin, for Claude Code

Codessence keeps a project's original intent intact as the code evolves.
`set-foundation`, `review-boundary` and `plan-next` share one set of
documents: the first lays down tiered architecture rules and the roadmap, the
second checks each phase against those rules for drift, and the third plans
the next steps in step with the tracker. In Claude Code they install together
as the `codessence` plugin, with two read-only agents:

- **`plan-next`** runs the planning skill and returns its proposal, without
  writing the roadmap or touching the tracker.
- **`review-boundary`** runs the review in a fresh context, so the reviewer is
  not marking its own work, and returns the report for the session to commit.

```text
/plugin marketplace add eric-hunt/agent-skills
/plugin install codessence@codessence
```

Its skills are then `/codessence:set-foundation`,
`/codessence:review-boundary` and `/codessence:plan-next`. The plugin sets no
version, so `/plugin marketplace update codessence` brings in the latest
commit.

Install it instead of copying the three skills into `~/.claude/skills`:
Claude Code loads both copies otherwise.
