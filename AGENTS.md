# AGENTS.md

Timer Jitsu: an interval workout timer for Android (Kotlin + Jetpack Compose, single `app` module, package
`dev.timerjitsu`).

## Commands

    ./gradlew :app:testDebugUnitTest   # unit tests
    ./gradlew :app:lintDebug           # Android lint
    ./gradlew :app:assembleDebug       # build and type-check
    ./gradlew :app:bundleRelease       # signed only when keystore.properties exists

Definition of done before a handoff: tests, lint and `assembleDebug` pass, run by the implementer, and `STATUS.md`
is updated. Run Gradle as `set -o pipefail; <command> 2>&1 | tail -50`.

## Structure

- `Engine.kt`: workout logic with no Android dependencies, covered by `EngineTest.kt`. Keep it Android-free.
- `play-store/`: store listing texts, images and Play Console answers. `docs/`: privacy policy and agent workflow.
- `openspec/`: specs and changes. Progress goes in `openspec/changes/*/tasks.md`.
- `STATUS.md`: current state, at most ~15 lines, updated when an agent stops.

## Workflow

Claude Code implements, Codex reviews read-only (up to 5 rounds), AGY runs acceptance QA on the running app,
Vinícius approves and merges. Details (stages, handoff, review rounds, QA, reserve mode, Kanzo): [docs/AI-WORKFLOW.md](docs/AI-WORKFLOW.md).

- Relevant changes start with an OpenSpec change, reviewed by Codex and approved by Vinícius before code. No
  implementation (including `openspec-apply-change`) starts before both. Small fixes (typo, one-liner) skip the spec.
  Process or docs changes use the plan Vinícius approved, naming the branch, as the spec; Codex reviews it in the PR.
- Work on a `feat/...`, `fix/...`, `chore/...` or `docs/...` branch created before the first edit, never on `main`.
  Commit, push and PR need explicit authorization.
- The handoff goes in the PR description (`.github/pull_request_template.md`). The reviewer is read-only and leaves
  comments on the PR. Only Vinícius merges; agents never merge, by any means.
- Exception, reserve mode: at 10% of Claude Code's quota, AGY becomes the implementer on that branch and Codex keeps
  reviewing. Its PRs get the `sem-qa-independente` label and reach `main` only after Claude Code runs the acceptance
  scenarios.

## Conventions

- Code, comments and docs are in English. UI strings are in Portuguese, hardcoded in Kotlin for now.
- All sounds are synthesized in `Feedback.kt`. Do not add audio files.

## Recurring corrections

- The repo is public. Never commit `PLAY_STORE_CHECKLIST.md` (kept out through `.git/info/exclude`),
  `keystore.properties`, keystores or passwords. Check with `git check-ignore` and `git ls-files` before claiming
  a file is ignored.
