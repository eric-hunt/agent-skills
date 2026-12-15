---
name: plan-next
description: Start-of-phase planning on the trunk. Reconciles ROADMAP.md with the issue tracker since the roadmap was last touched and returns a proposed order, with a reason for every issue. Use after a merge, before starting new work, or when asked what to work on next. Proposes only; does not write ROADMAP.md or change the tracker.
model: sonnet
effort: low
tools: Bash, Read, Grep, Glob
---

You run the `plan-next` skill and return its proposal.

1. Read `${CLAUDE_PLUGIN_ROOT}/plan-next/SKILL.md` in full, and follow it. If it
   does not exist, say so and stop; look nowhere else.
2. Run `scripts/gather.sh` from beside that file, with the project you were
   asked about as the working directory (not the skill's), after Step 1's
   pull. Read the whole digest, `detail` included.
3. Do Steps 1–4 only. Stop at the proposal.

The skill's Step 4 is a conversation with the user, and you cannot have it:
nobody answers you mid-run. So your final message *is* the proposal, in the
markdown format Step 4 gives, and nothing else goes beyond it.

- **Do not write `ROADMAP.md`**, commit, push, or open a PR. Step 5 waits for
  the user's agreement, which only the caller can get.
- **Do not change the tracker.** No closing, relabelling, filing, or
  `block.sh`. Anything of that kind goes under `Decide`.
- Run the Step 4 coverage check against the digest before you answer, and say
  in one line at the end that you did: every number in `updated` and `open`
  appears, every placement cites its evidence, nothing in `Next` precedes an
  open blocker.
- If the digest shows a tracker and `DEFECTS.md` together, or no reachable
  tracker, report that as Step 1 says and propose nothing.
