# Status

Open work is in [this repo's issues](https://github.com/efvincent/core2-template/issues), the only backlog (decision 21). This file keeps none: it says where things stand, and what a session needs to know. What each release changed is in [CHANGELOG.md](../CHANGELOG.md); the work before 2026-12-26 is in this file's git history.

## State (2026-12-26)
- **Released:** `v1.2.0`. On `main` and not released yet (#15): #7, #9, #11 (clang and Doxygen) and #13, with core2 `v3.0.1` as the default. **Next:** release it as `v1.3.0`, a minor release (decision 16): the version and date in `CHANGELOG.md`, the tag, the GitHub release.
- **Checks:** `./check.sh` passes on core2 `v3.0.1` (the author's run, #14).
- **Waiting for core2:** the real CMake minimum (#8, then the CMake check in #11), on efvincent/core2#124.
- **In core2's hands:** adopting this template's `.clang-tidy` (efvincent/core2#125).

## Notes for a session in Claude's sandbox
- `gh` works once the author runs `/sandbox exclude "gh *"`, and only as a command of its own: in a loop or a script it stays in the sandbox and can't reach `api.github.com`.
- core2 can't be cloned over SSH (the sandbox hides `~/.ssh`): use `CORE2_DIR=~/code/cpp/core2 ./check.sh plain`.
- Copier caches remote templates in `~/.cache/copier`, which the sandbox does not let it write: set `XDG_CACHE_HOME="$TMPDIR/cache"` for a `gh:` source. A local path, as `check.sh` uses, needs no cache.
- `git branch -m` renames the branch but can't write its tracking in `.git/config`.
