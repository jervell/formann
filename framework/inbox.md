# Inbox

The inbox is a pre-lifecycle capture surface for thoughts the maintainer can't act on right now — bugs they noticed, tweaks, half-formed ideas. Entries are notes, not issues. They have no state, no header fields, and don't enter any state machine until they leave the inbox.

The inbox is optional. Projects that don't use one simply have no `.inbox.md` file.

## Conventions

- The inbox lives at the project root, parallel to `GLOSSARY.md` and `.out-of-scope/`.
- Short entries are bullets in `.inbox.md`.
- An entry that needs more than one line is a markdown link to a body file at `.inbox/<slug>.md`. Create `.inbox/` lazily — only when the first long entry appears.
- Entries are dated where useful (e.g. `2026-04-18 Dropdown misaligned on mobile`). Optional, not required.
- No `status`, no `category`, no `type`. Order doesn't matter; the inbox is a set, not a queue.

Example `.inbox.md`:

```markdown
# Inbox

- 2026-04-18 Dropdown misaligned on mobile (bug)
- 2026-04-20 Archive button doesn't update mtime (bug)
- 2026-04-22 [Rethink chat polling architecture](.inbox/chat-polling-rethink.md)
```

## Operations

### Capture

Append a bullet to `.inbox.md`. If the entry needs more space than one line, create `.inbox/<slug>.md` with the body and link the bullet to it. Then commit it, per [Committing inbox changes](#committing-inbox-changes).

### List

Read `.inbox.md` and the contents of `.inbox/`.

### Promote

When the maintainer is ready to act on an entry, route it to the right lifecycle entry point based on its scope:

- **Feature-shaped seed** — multi-issue scope, real architectural unknowns, needs scoping. Run `/grill-with-docs` with the entry as starting context. Once the feature workspace is set up, delete the entry from `.inbox.md` (and remove its body file from `.inbox/` if any).
- **One-off fix or tweak** — single slice, no PRD warranted. Set up a single-issue feature with no PRD, per `docs/formann/issue-tracker/BINDING.md`. Then delete the entry.

The judgment of which path applies belongs to the maintainer. If it's not obvious from the entry, confirm before promoting.

### Drop

When an entry won't be done:

- **Trivially gone** — the concern stopped mattering, or it's already resolved. Delete the bullet.
- **Meaningfully rejected** — write `.out-of-scope/<slug>.md` explaining the reasoning, then delete the bullet. Same format as a triage `wontfix`.

## Committing inbox changes

**Every inbox operation commits**, capture included, straight away and on the branch you are on. A capture is done when its commit exists; nothing waits in the working tree for a later commit to pick up.

- The commit holds the inbox files the operation touched (`.inbox.md`, `.inbox/<slug>.md`) and nothing else. Other pending changes in the working tree stay out of it.
- Subject line prefixed with `inbox:` so these commits can be filtered (`git log --grep '^inbox:' --invert-grep`).
- No changelog entry. The inbox is the project's notes to itself, not something it ships.
- The commit is the whole of it: no push, no merge.

Promote and drop touch other parts of the system as well:

- A promote that creates a feature workspace produces two commits: the workspace-setup commit (under the feature's branch) followed by an `inbox:` commit on the inbox-clearing change.
- A drop that writes to `.out-of-scope/` combines both edits into one `inbox:` commit.