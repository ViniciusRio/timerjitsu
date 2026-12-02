# Agent workflow

How Claude Code and Codex work in this repository: separate roles, cross-review and human approval. Rules, commands
and recurring corrections live in `AGENTS.md`; the current state, in `STATUS.md`.

## Roles

| Role | Who | Responsibility |
|---|---|---|
| Implementer | Claude Code | Implements, fixes the findings and writes the handoff |
| Adversarial reviewer | Codex | Reviews the spec and the diff **read-only**; reports problems, never fixes them |
| Approver | Vinícius | Approves the spec, tests on the device, merges and uploads to the Play Console |

Now and then, swap the roles on one task to avoid blind spots.

## Stages

### 1. Plan
- A relevant change starts with an OpenSpec change (`proposal.md`, `design.md`, `tasks.md`).
- Codex reviews the change folder before any code, the result is shown to Vinícius, and he approves it. No
  implementation (including `openspec-apply-change`) starts before both.
- **Exceptions, no change needed:**
  - Small task (typo, one-liner, trivial tweak): one agent handles it, without the full flow, explaining it in chat.
  - Process or documentation change: the approved plan counts as the spec.

### 2. Implement
- Work happens on its own branch (`feat/...`, `fix/...`, `chore/...`, `docs/...`), created before the first edit,
  never on `main`.
- Progress goes in the change's `tasks.md`. Make the smallest change that satisfies the task, no unrelated refactors.
- Commit, push and PR need explicit authorization. Approving a plan or spec that names the branch and states that it
  authorizes these operations covers that branch only. It never authorizes a push to `main`, a force-push or a merge.
- **Ready for handoff:** tests, lint and `assembleDebug` pass, run by the implementer (commands in `AGENTS.md`), and
  `STATUS.md` is updated. A failure that predates the change is reported, not hidden or silently fixed.

### 3. Handoff
The implementer opens the PR and writes the handoff in its description, following
`.github/pull_request_template.md`. In "Arquivos alterados" and "Decisões", tie code to concept with `file:line`.

### 4. Review
- The implementer triggers the Codex review right after opening or updating a PR, and the next round too, without
  waiting to be asked. This does not authorize a merge.
- Claude Code runs it read-only through the Codex plugin (`codex-companion.mjs adversarial-review`, see
  `CLAUDE.md`): the change folder for a spec, `--base origin/main --scope branch` for a PR, after `git fetch`. The
  local `main` may lag behind and pull already-merged commits into the diff. From the CLI, pass
  `--sandbox read-only`: Codex's default config allows writes.
- The reviewer starts from the change's spec and opens the code of the flows the diff touches, even when the spec
  does not name them. It does not read all the docs. Ask for explicit focus on the foreground service, permissions
  and anything that changes the Play Console declarations when the diff touches them.
- Short output with `file:line`:
  - **Bloqueante:** goes back to the implementer.
  - **Sugestão:** stays on the PR and does not block the merge.
- The next round checks every original finding against the fixed diff, not only the new code.
- **At most 2 rounds.** If a blocking finding remains, Vinícius decides.
- The output goes in a PR comment titled "Revisão do Codex, rodada N". No review files in the repository.

### 5. Approve
- Only Vinícius merges. No agent merges, by any means, even when the command is not blocked. GitHub does not let
  him approve his own PR, so **the merge is the approval**.
- The `protect-main` ruleset requires a PR (0 approvals) and blocks force-pushes and deletion, with no bypass. Check
  it with `gh api repos/ViniciusRio/timerjitsu/rules/branches/main`, which must list `pull_request`,
  `non_fast_forward` and `deletion`.
- **These protections do not enforce the rule.** The ruleset cannot require an approval, and the agents use
  credentials that can merge (Vinícius's SSH key and `gh` token). The `deny` list in `.claude/settings.json` (once it
  is on `main`) is local and covers only some command texts. Only a separate agent account without merge rights
  would enforce it; until then the rule rests on the agents following it.
- **A merge does not prove a device test.** For UI, sound, notification or background changes, the test on the A26
  with a release build happens before the merge.
- **Release:** bump `versionCode`, build the signed bundle, upload to the internal track, test, then promote to
  production. Merge, internal test, production rollout and archiving the change are separate phases; record each one
  only after it happens.

### 6. Reserve mode (Claude Code limit)
- The trigger is **10% of the quota left**. The agent cannot read the quota reliably: it stops when Vinícius says so
  or when Claude Code warns.
- It stops at a clean point and writes the handoff. It makes a WIP commit on the branch only if it has commit
  authorization for it; otherwise the changes stay in the working folder and the handoff says so.
- Codex then takes the implementer role (the exception stated in `AGENTS.md`) and carries on from the handoff,
  `git diff origin/main...HEAD` (what the branch already committed) and, for what it did not, `git status --short`
  (including untracked files), `git diff --cached` and `git diff`.
- PRs from that period get the `sem-revisao-cruzada` label. When Claude Code is back, it reviews them with the roles
  swapped. Nothing from that period reaches `main` before that.
- Make sure `ANTHROPIC_API_KEY` is not set, so the subscription is not swapped for API billing.

## Isolation

A branch does not isolate the working folder. When two agents edit at the same time, use worktrees:

```bash
git worktree add ../timerjitsu-claude feat/my-task
git worktree add ../timerjitsu-codex feat/other-task
```

In the sequential flow, the read-only reviewer can review the commit without its own worktree.

## Where things live

| File | Use |
|---|---|
| `AGENTS.md` | Single source for rules, commands, structure and recurring corrections |
| `CLAUDE.md` | Imports `AGENTS.md`; Claude Code notes only |
| `STATUS.md` | Current state, ~15 lines; single source. Updated when an agent stops |
| `openspec/changes/*/tasks.md` | Task progress |
| `design.md` in OpenSpec | A change's decision, with its reason |
| `docs/decisions/` | A decision that outlives one change (ADR). Create the folder with the first one |
| Kanzo board (`~/kanzo`, outside the repo) | Backlog and progress view; tracking only |
| PR description and comments | Handoff and review |
| `play-store/` | Store listing and Play Console answers |
| `PLAY_STORE_CHECKLIST.md`, `keystore.properties` | Local only, never committed: the repo is public |

When an agent repeats an error that was already corrected, add it to the recurring corrections in `AGENTS.md`. Leave
out what the agent can read in the code.

## Tracking board (Kanzo)

[Kanzo](https://github.com/emanuele-em/kanzo) shows backlog and progress on a local kanban (http://localhost:4242);
agents reach it through the `kanzo` MCP, which finds the project from the Git remote. It **only tracks**: specs,
`tasks.md`, `STATUS.md` and PRs stay the sources of truth.

- One card per OpenSpec change or small task. A change and its PR share the card, which gets the PR URL. The card
  holds links, not copies.
- **Picking work:** the implementer uses `next_task` and moves the card to `doing` when starting. Cards marked Human
  belong to Vinícius; agents do not take them.
- **Handoff:** when the PR opens, the card goes to `review` with a short comment. The full handoff stays on the PR.
- **Done:** only Vinícius moves a card to `done`, after the merge. Moving a card is not approval.
- **Dependencies:** use `waits_on`; `next_task` skips blocked cards.
- If the board disagrees with the repo, the repo wins and the card is fixed.

## Commits

Conventional Commits (`feat: ...`, `fix: ...`, `docs: ...`, `chore: ...`). The agent is identified by the trailer,
not the prefix. Each commit carries the trailer of the agent that wrote it, for example:

```
Co-Authored-By: Claude <noreply@anthropic.com>
```

## Saving tokens

What costs is what the agent reads: every file, log or output is resent on every turn.

- **Read on demand:** only the change's spec and the files the task touches, in reviews too.
- **Short output:** run Gradle as `set -o pipefail; <command> 2>&1 | tail -50`. On failure, search for the error
  (`grep -n "FAILED\|error:"`) before opening the report. Never print the HTML lint or test report or the full logcat.
- **Focused tests** while working (`./gradlew :app:testDebugUnitTest --tests "*EngineTest*"`); full checks once,
  before the handoff.
- **One session per task:** `/clear` in Claude Code or `/new` in Codex when switching tasks. The handoff carries the
  context.
- **Compacting mid-task:** `/compact keep: goal, changed files, failing test, next step`.
- **Isolated review:** the plugin's review returns only the result. A scripted `codex exec` runs in a subagent.
- **Switch tools only between stages** (spec, implementation, review), never in the middle of an edit.

| Task | Model | Effort |
|---|---|---|
| Spec, architecture, foreground service and Play policy | Opus / Codex's strong model | High |
| Implementation from an approved spec | Sonnet / default model | Medium |
| Search, renames, docs, store texts | Haiku / mini | Low |

## Periodic process review

Every few cycles, check:
- Does the Codex review find real problems or only nitpicks? If only nitpicks, refocus the prompt or swap roles.
- Is `STATUS.md` still short?
- Is `AGENTS.md` growing with things the code already shows?
- Is the `main` ruleset still active?
