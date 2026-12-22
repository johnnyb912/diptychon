# CLAUDE.md

This is a personal fork of Diptychon, a dual-panel file manager for macOS. The
original is `Tvk-sd/diptychon` (remote `upstream`); this fork is
`johnnyb912/diptychon` (remote `origin`). Changing the app here is expected.

## Branches

- **`main`** mirrors `upstream/main`. Never commit to it.
- **`main-edit`** is this fork's version of the app. Finished work merges here.
- **`feature/<name>`** branches from `main-edit`, for changes to this fork.
- **`fix/<name>`** branches from `main`, for changes offered to the original
  through a pull request. Keep this file's changes out of those.

Before editing, check the current branch. If it is `main`, switch first.

To take in the original's updates:

```sh
git fetch upstream
git switch main && git merge --ff-only upstream/main && git push
git switch main-edit && git merge main
```

If `--ff-only` fails, `main` has diverged from the original. Stop and say so; do
not force it.

## Build and test

`Diptychon.xcodeproj` is generated from `project.yml` and gitignored. Never edit
it by hand. Regenerate it after cloning, adding a file or editing `project.yml`:

```sh
xcodegen generate
xcodebuild -scheme Diptychon -destination 'platform=macOS' build
scripts/test.sh    # unit tests, with memory and time limits
```

Prefer `scripts/test.sh` for unit tests: it stops a runaway test host.

## Read before changing code

- `CODING_STANDARDS.md`: rules that each come from a real bug.
- `CONTEXT.md`: the glossary. Say *Panel*, never pane or window.
- `docs/adr/`: the decisions behind the architecture.
- `CONTRIBUTING.md`: conventions, including the rules for new dependencies.

A changed key binding needs `docs/keyboard-reference.md` updated in the same
commit; a test checks it.

## This fork is public

Do not commit secrets, scratch files or working notes.
