# GIT_WORKTREE_RULES.md

Companion to [`AGENTS.md`](AGENTS.md). This file is copied into every repository together with `AGENTS.md`; the two travel as a pair. It defines the **autonomous worktree mode**: an alternate replacement for rule 4 of `AGENTS.md` that applies only on machines that opt in through the mode selector in section 2.

---

## 1. Scope

When the mode selector marks the machine as autonomous, rule 4 of `AGENTS.md` ("Git stays with the user") is **replaced by this file in its entirety**. Every other rule in sections 2 through 10 of `AGENTS.md` still applies unchanged, in particular:

- Rule 2 is untouched: work may be committed and pushed, but status `Completed` still requires explicit confirmation from the user in chat.
- Rule 8 is untouched: no secrets in commits, messages, or anything pushed to a remote.

When the mode selector marks the machine as default, rule 4 of `AGENTS.md` applies as written and this file has no effect. Read-only exploration is never affected by the mode; the selector only governs whether the agent may run git.

---

## 2. Mode Selector

The selector is checked at the start of every task in which the agent would otherwise run git. It resolves to exactly one mode:

| Precedence | Source | Recognized values |
| :--- | :--- | :--- |
| 1 | Marker file `~/.config/agent-setup/git-mode` | `worktree`, `default` |
| 2 | Environment variable `AGENT_GIT_MODE` | `worktree`, `default` |

Resolution rules:

1. If the marker file exists and contains a recognized value, it wins, and the environment variable is not consulted.
2. Otherwise, if `AGENT_GIT_MODE` is set to a recognized value, that value applies.
3. If the marker file exists but is unreadable or contains an unrecognized value, or if `AGENT_GIT_MODE` is set to an unrecognized value, the state is **ambiguous**: the agent stops and asks the user which mode applies. It does not guess.
4. If neither source is present, the state is **absent**: the agent stops and asks the user which mode applies. It does not guess.
5. A marker file containing `default` is a deliberate opt-out. It suppresses the stop-and-ask on machines that want rule 4 of `AGENTS.md` applied as written.

The agent announces the active mode at the start of every task in which git mode matters.

---

## 3. Official Rules

The following is the official worktree-mode ruleset from the user, preserved verbatim:

- Never modify main or master.
- Never work in the canonical checkout.
- Create a separate worktree for every task.
- Create a new feature branch for every task.
- Base branches on origin/main.
- Never merge branches.
- Never push to main.
- Never force push.
- Never delete remote branches.
- Run relevant tests before committing.
- Commit and push completed feature branches.
- Report branch names, commits, changed files
  and test results.
- The user is responsible for reviewing
  and merging all changes.

---

## 4. Worktree-First Principle

Added clarification by the agent, not part of the official wording above. It interprets rules 3 and 4 of section 3 and must not contradict them.

In worktree mode, worktrees are the default workspace for all agent activity that writes anything: code changes, builds, test runs, experiments, and every task in the repository.

- The canonical checkout is treated as read-only reference. The agent may look at it, but never modifies it, never checks out branches in it, and never runs builds or tests there when a worktree is available.
- Concurrent work scales by adding worktrees, not by serializing: multiple tasks in progress means multiple worktrees, each with its own feature branch based on `origin/main`.
- "Whenever possible" has a stated fallback: if the environment genuinely cannot provide a worktree, the agent says so explicitly and asks before working outside a worktree.
- Read-only exploration (searching code, answering questions) is exempt. It may happen in the canonical checkout because it cannot modify anything.

---

## 5. Reporting Contract

The reporting required by the official rules is carried in the existing session log, not invented as a new channel:

- Branch names, commits, changed files, and test results are recorded in the `PROGRESS.md` session entry **and** stated in chat.
- The user reviews and merges all changes. The agent commits and pushes completed feature branches only; it never merges, and it never marks work `Completed` without the user's explicit yes (rule 2 of `AGENTS.md`).
