---
name: implement-all
description: Burn through every ticket nested under an umbrella in one run: dependency order, the whole frontier built in parallel on branches, each merged back as it lands, pausing only on a question a builder can't answer.
disable-model-invocation: true
---

A **burst**: every ticket under one umbrella, built by fresh agents, one per ticket, each on its own branch. It is /impl in a loop (implement, simplify, check the rules, per ticket); what the loop adds is the dependency order, a clean context and worktree per ticket, a merge per landing, and a rule for where to stop.

The argument is the umbrella: a ticket whose body lists child tickets (a to-tickets umbrella, a handed-over wayfinder map). A child that is itself an umbrella expands into its own children.

`impl`, `complete` and `commit` are user entry points, reserved from the Skill tool. The burst follows their documents instead, the way complete itself follows commit.

## One PR per umbrella

On an external tracker with a remote, the whole burst ships as **one PR** for the umbrella. Before the first dispatch, land on one feature branch: from the default branch, `git switch -c <umbrella-slug>`; a feature branch you already stand on is that branch. complete's feature-branch path then does the rest per landing: the first opens the PR, titled with the umbrella's title, and each later one pushes and adds its ticket's line to the same PR. On an in-repo tracker, land where you stand.

A ticket is **landed** once it is closed, or, in a PR burst, once the PR carries its `Closes` line: the tracker still shows it open until the merge, so the burst keeps its own tally of what landed.

## The loop

1. **Read the tree.** Fetch the umbrella and every ticket beneath it, recursively, with each ticket's blocking edges. Report the running order before you build anything: the **frontier** (not landed, every blocker landed), and what each ticket unblocks.
2. **Dispatch the whole frontier**, one fresh subagent per ticket, in a single message so they build concurrently. Each gets a worktree of its own, branched from the current HEAD: the harness's worktree isolation where it has one, else `git worktree add <temp dir outside the repo> -b burst/<ticket>`. Tell each builder, passing resolved paths since it isn't sitting in the skills directory:
   - Read [`../impl/SKILL.md`](../impl/SKILL.md) and follow its stages for that ticket alone, through the rules check. Its hand-over goes to the burst, in the return below.
   - A fresh worktree has none of the untracked state (installed dependencies, env files); set it up the way the repo does before building.
   - Once impl's last gate is met, follow [`../commit/SKILL.md`](../commit/SKILL.md) on its branch. A branch lands only what's committed, so this overrides implement's no-commit rule.
   - Stay off the tracker. Every ticket update goes through the burst, so parallel builders never race on the umbrella's tick list.
   - Return the branch name, the worktree path, and impl's hand-over report.

   The subagent cannot reach the user: a builder that needs a human answer (a seam to agree, an ambiguity the spec never settled, a rule check-rules leaves unclear) returns the question rather than guessing at it. Put it to the user, then re-dispatch the ticket with the answer. A question pauses its ticket while the rest build on; a burst left running alone simply waits there.
3. **Land each builder as it returns**, one at a time, in this worktree:
   1. `git merge --no-ff --no-commit <branch>`. Resolve a conflict with /resolving-merge-conflicts.
   2. Run the full suite on the merged tree: a clean textual merge can still break.
   3. **Green**: read [`../complete/SKILL.md`](../complete/SKILL.md) and follow it exactly for that ticket; its commit concludes the merge, and the tracker tells the truth mid-burst. Then remove the worktree and delete the branch.
      **Red**: `git merge --abort` and keep the branch. The ticket hasn't landed.
4. **Roll the frontier.** After each landing, re-read the tree and dispatch whatever it unblocked, from the new HEAD. The burst is over when every ticket under the umbrella has landed. In a PR burst, finish by adding `Closes` lines for the umbrella and every nested umbrella to the PR body (`gh pr edit --body`), so the merge closes the whole tree, and report the PR URL.

## Where the burst stops

Stop at the first ticket that doesn't land: the merged suite stays red, a conflict has no plain resolution, the work is blocked on something absent, or the ticket turns out to need a decision rather than an implementation. A question is a pause, this is a full stop: dispatch nothing more. Builders already in flight finish and land through the same gate, since each merge proves itself green. Leave every unlanded ticket open with a resolution naming what stopped it and its branch, then report where the burst got to, what landed (and the PR carrying it, in a PR burst), and what remains. A run that pushes past a red suite spreads the damage across every ticket after it.
