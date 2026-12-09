# skills

Personal [Claude Code](https://claude.com/claude-code) skills.

Each directory is one skill: a `SKILL.md` with frontmatter, plus any reference files it discloses behind a pointer.

## Install

Symlink the repo into place:

```bash
ln -s /path/to/skills ~/.claude/skills
```

On Windows (PowerShell, as administrator):

```powershell
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills" -Target "C:\path\to\skills"
```

## Skills

| Skill | What it does |
| --- | --- |
| `check-rules` | Check a change against every rule the repo's agent docs set, and fix what breaks one. |
| `code-review` | Review changes since a fixed point on five axes (standards, rules, spec, correctness, simplification) as numbered proposals, optionally posted to a PR/MR. |
| `code-simplification` | Simplify working code for clarity without changing its behaviour. |
| `codebase-design` | Shared vocabulary for designing deep modules. |
| `commit` | Stage everything and commit it with a one-line message from session context. |
| `complete` | Commit the session's work, then write its resolution back into the tickets it came from. On a feature branch, push it and open a PR that closes the tickets on merge. |
| `domain-modeling` | Build and sharpen a project's domain model; `CONTEXT.md` and ADRs. |
| `dotodo` | Offer the next standalone `to-do` / `ready-for-agent` ticket; once accepted, reproduce it if it's a bug, grill out its gaps and build it. |
| `grilling` | Interview relentlessly to stress-test a plan or idea. |
| `grill-me` / `grill-with-docs` | Grilling on demand; `grill-with-docs` also writes ADRs and glossary entries as it goes. |
| `handoff` | Compact the conversation into a handoff document for another agent. |
| `impl` | `implement`, then `simplify`, then `check-rules`, gated on a green suite between stages. |
| `implement` | Implement a piece of work from a spec or set of tickets. |
| `implement-all` | Run `impl` on every ticket under an umbrella in parallel branches, merged back as each lands. |
| `improve-codebase-architecture` | Scan for deepening opportunities, report them as visual HTML, then grill through the one you pick. |
| `prototype` | Build a throwaway prototype to answer a design question. |
| `research` | Investigate against primary sources; capture findings as Markdown. |
| `resolving-merge-conflicts` | Resolve an in-progress merge or rebase. |
| `tdd` | Test-driven development. |
| `teach` | Teach a new skill or concept within this workspace: missions, glossaries, learning records. |
| `to-spec` / `to-tickets` | Turn intent into a spec, and a spec into tickets. |
| `vscode-add-pace-display` | Patch the Claude Code VS Code extension so each usage bar gets a time-elapsed bar beneath it. |
| `wayfinder` | Plan work too big for one session as a map of decision tickets, resolve them one by one, then hand the map over as the umbrella for implementation tickets. |
| `writing-for-agents` | How to write any document an agent consumes. |

## Credit and licence

Adapted from [`mattpocock/skills`](https://github.com/mattpocock/skills) by Matt Pocock and [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) by Addy Osmani, both MIT licensed. Several skills here started as theirs or borrow from them, most since reworked; the rest are new. See [LICENSE](LICENSE), which carries all three copyright notices.

## Writing more

`writing-for-agents` is the reference the rest are written against: context pointers, the information hierarchy, completion criteria, leading words, pruning.
