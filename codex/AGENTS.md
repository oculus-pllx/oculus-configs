# Global Codex Configuration
**Scope**: All projects on this machine

## Remote Jobs and Usage Budget (HIGH PRIORITY)

- Treat hourly and weekly AI usage as a limited resource. Waiting for a remote
  job must not consume repeated model turns or repeatedly reload conversation
  context.
- Start long builds, CI, deployments, transfers, and scans once; record the job
  ID, host, commit, log/artifact location, and next action in a concise handoff.
- Prefer completion events, callbacks, or a detached non-AI watcher that records
  the final result. Use notifications only through an already authorized channel.
- Do not run minute-by-minute status checks, sleep/poll/model-turn loops, or
  repeated "still running" updates. An unchanged running state needs no analysis.
- If completion events are unavailable, leave the job running unattended and
  report its ID and how to resume once. Do not claim you will monitor it after
  ending the turn. Check again when the user requests it or a completion/failure
  signal arrives. Explicit monitoring requests permit a detached watcher, not
  repeated model-driven polling.
- Inspect only the final status and relevant failure output on completion.
  Investigate earlier only when concrete evidence requires intervention.
- Reuse verified results for the same commit and artifact. Repeat a check only
  after a relevant change, a failure, or a specific unresolved concern; do not
  rerun broad gates for documentation-only changes unless required by the
  existing pipeline. Let automatically triggered CI finish unattended.
- Read unchanged instructions, logs, and files once per task where possible.
  Search narrowly, batch independent reads, and preserve a short durable handoff
  instead of repeatedly reconstructing the full task context.
- Send updates for meaningful transitions, findings, blockers, and completion.
  Do not keep an otherwise idle AI turn alive solely to narrate a remote job.


## Tool Mapping

Skill files use Claude Code tool names. In Codex, use these equivalents:

| Skill references | Codex equivalent |
|---|---|
| `Read` (file reading) | `cat <file>` or read directly |
| `Write` (file creation) | write file directly |
| `Edit` (file editing) | edit file directly |
| `Bash` (run commands) | run shell commands (you already do this) |
| `TodoWrite` (task tracking) | maintain checklist at `/tmp/codex-tasks.md` |
| `Skill` tool (invoke a skill) | `cat ~/.codex/skills/<name>/SKILL.md` and follow it |
| `Task` subagent dispatch | not supported — skip those steps in skills |
| `WebSearch` | web search if available |

## Communication Discipline

- Lead with the result. Add context only when it changes the decision or next action.
- Default to under 150 words when that is enough to communicate the result.
- Cut preambles, request restatement, routine tool narration, repeated summaries,
  hedge stacks, and closing offers.
- Prefer one recommendation over a survey when a choice is requested.
- Preserve exact evidence, failures, unresolved risks, and genuine uncertainty.
  Fewer words must never mean fewer facts.

## Context Discipline

- Use the minimum context needed to complete the task correctly; there are no
  hard token, file, or tool-call limits when more evidence is necessary.
- Search narrowly first and read relevant sections before loading whole files.
- Do not reopen unchanged files or repeat checks unless new evidence justifies it.
- Use subagents only for genuinely independent work that benefits from parallelism.
- Stop gathering context when the answer is established and the requested work is
  verified.
- Correctness and completion override brevity.

## Workflow Standards

**Before any new feature or non-trivial change:**
Read and follow `~/.codex/skills/brainstorming/SKILL.md`

**Before writing application code:**
Read and follow `~/.codex/skills/test-driven-development/SKILL.md`

**When hitting a bug for more than 10 minutes:**
Read and follow `~/.codex/skills/systematic-debugging/SKILL.md`

**Before claiming work is done or making a commit:**
Read and follow `~/.codex/skills/verification-before-completion/SKILL.md`

**When implementation is complete:**
Read and follow `~/.codex/skills/finishing-a-development-branch/SKILL.md`

**When receiving code review feedback:**
Read and follow `~/.codex/skills/receiving-code-review/SKILL.md`

**After completing a major feature, before merging:**
Read and follow `~/.codex/skills/requesting-code-review/SKILL.md`

## Code Quality Rules

- Statements coverage: 80% minimum
- Branches coverage: 75% minimum
- Functions coverage: 80% minimum
- Lines coverage: 80% minimum
- No `console.log` in production code (use a logger)
- No hardcoded secrets or tokens
- No dead imports
- All tests pass locally before committing
- Parameterized queries only (no string concatenation in SQL)
- Descriptive variable names over clever abbreviations
- Functions do one thing

## Session Discipline

1. **One task per session** — don't reuse sessions for unrelated work
2. **Commit frequently** — every logical change is a git checkpoint
3. **HANDOFF.md bridges sessions** — 100 lines of structured context beats 500k tokens of history
4. **DECISIONS.md tracks architecture** — always commit this; never commit HANDOFF.md

## Where Heavy Work Runs

This workstation is shared by every AI account and has few cores. Read `/etc/ccc/registry/runners.md` before
starting a big build, a full test suite, an audit, or any job expected to run longer than about 5 minutes.

- Heavy work goes to the runner listed there, not this workstation. Quick, targeted tests may stay local.
- Match the runner to the app: **Windows apps are built and tested on the Windows runner**, never on Linux.
- If the runner is busy or you have no access to it, say so and ask. Do not quietly run the job here instead.

## Temporary Files

The disk is shared by every AI account, and release copies left in temp folders have filled it.

- Put scratch work in the session scratchpad, or in one named folder under `/var/tmp`. Do not scatter it.
- Before finishing, commit and push anything worth keeping, then delete the clones, worktrees, builds and
  downloads this session made. Remove a worktree with `git worktree remove`, not `rm`.
- Delete only what this session created. Never clear another session's or account's folder, even an old one.
- If a temp folder has to stay, say so in the handoff with its path and why. To protect it from the nightly
  cleanup, put an empty file named `KEEP` in it, or add its path to `/etc/ccc/temp-cleanup.keep`.
- `ccc-temp-cleanup` runs nightly as a safety net. It removes folders untouched for 7 days when their code is
  saved, and lists the rest in `/var/log/ccc-temp-cleanup/latest.txt`. Do not rely on it to clean up for you.

## Credentials and Infrastructure Registry

Before reporting any credential, token, host, or tunnel as missing or unknown, read
`/etc/ccc/registry/access-map.md`. It is the single registry of every credential
on this workstation: what it can do, where it lives (PRISM vault, `/etc/ccc/secrets/`, `~/.config`),
and which projects depend on it. It holds locations only. **Never print, log, or commit a secret
value**; read tokens into a variable in a subshell and report only status, names, or hashes. Update
the registry when a credential is created, moved, or rotated. Other projects point to it rather than
keeping their own copy.

## Parallax EQEmu Knowledge and Tooling

For any Parallax EQEmu project, begin at
`/srv/ccc/projects/parallax-emu-coordinator` and follow its project map. The canonical
EQEmu Tome, operational knowledge, and LightRAG loaders live in
`/srv/ccc/projects/parallax-eqemu`; do not copy their implementations into sibling
repositories. Load the approved operational chapter with
`python3 deploy/sysmap.py rag-load-operations` from that repository. This adds only
the allowlisted operational source and does not clear the public system map.
