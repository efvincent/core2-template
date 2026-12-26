# Changelog

All notable changes to the template are documented in this file: what a generated project gets, and how it is generated. Changes to this repo alone (its docs, `check.sh`, its Claude Code settings) are not.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the template adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html), measured from a generated project's side: a patch release fixes it, a minor release adds to it, and a major release is one where `copier update` would leave a project that needs hand work (a renamed question, a moved file the author owns, a build change the author must follow). Releases are git tags `vX.Y.Z`; `copier copy` takes the latest, and `copier update` moves a project between them.

## [Unreleased]

## [1.3.0] - 2026-12-26

### Added
- `./dev` checks versions with the tools (#11): it stops when `clang++` is older than 23, Doxygen is older than 1.17, or `clang-scan-deps` is from another LLVM than `clang++`, before anything is changed. `./dev setup` also notes a `clangd` from another LLVM.

### Changed
- What core2 lacks is filed as an issue in core2's repo, not logged in the project (#13). `CLAUDE.md`, "First priority", says so, and has Claude ask for `/sandbox exclude "gh *"` when `gh` can't reach GitHub. A stand-in in `src/` names the issue.
- core2 `v3.0.1` is the default `core2_version`: its `docs/style.md` has the same rule.

### Removed
- `docs/core2-findings.md`. `copier update` deletes it from an existing project, entries included, so file open entries as core2 issues first.

### Fixed
- `./dev docs` rebuilds every page in `docs/` each time. After the first build it skipped them all, and `README.md`'s links to them warned: Doxygen followed the link `docs/html/docs` back into `docs/` and excluded what it found (`EXCLUDE_SYMLINKS` in `docs/Doxyfile`, #7).
- `README.md` names the oldest Doxygen that works, 1.17. Older ones print warnings on core2's docs (#9).

## [1.2.0] - 2026-12-20

### Fixed
- `./dev` configures a preset when its `build.ninja` is missing, not its `CMakeCache.txt`. A configure that failed (a missing library, say) left the cache, and every later `./dev build` stopped on ninja's `loading 'build.ninja'` instead of showing CMake's error.

### Added
- `CLAUDE.md` opens with "First priority: what this project teaches core2": Claude reports where core2 falls short (a missing utility, a weak API, an anti-pattern, a third-party library doing core2's job), unprompted, and logs it in the new `docs/core2-findings.md`. `docs/core2.md`, "Changing core2", says how an entry becomes a core2 fix and a pin bump. An existing project gets both through `copier update`.
- `./dev` with no arguments checks the setup and, at a terminal, runs it when it isn't done; elsewhere it prints what is missing and exits 1. The setup check also covers the debug preset's `build.ninja`.
- `./dev` (alone, `setup`, `build`, `run`, `docs`) checks the tools and asks pkg-config for the UI's libraries first, and stops naming what is missing. A project adds its own libraries to `libraries` in `dev`.

### Changed
- core2 `v3.0.0` is the default `core2_version`: `string::fromCStr`, `span::dup`, `HashMap::findOrInsert`, a variadic `hash::combine`, and `docs/style.md`'s rule that clients report what core2 lacks (since `v2.1.11`). `v3.0.0` is breaking for code that calls `hash::combine` with a non-integer, which the generated `main.cpp` doesn't. An existing project keeps its pin: bumping is in its `docs/core2.md`.

## [1.1.2] - 2026-11-30

### Fixed
- The `sdl3` and ImGui variants' `src/main.cpp` pass the clang-tidy config added in `1.1.0`: initialized members (`cppcoreguidelines-pro-type-member-init`), one branch for the quit events (`bugprone-branch-clone`), and explicit casts for ImGui's `int` indices in `glfw_vulkan` (`bugprone-narrowing-conversions`). Before, clangd showed these as warnings in a new project.

## [1.1.1] - 2026-11-30

### Fixed
- CMake 4.5 and later: core2's block around `project()` in `CMakeLists.txt` hides the C++ standard library from CMake's compiler probe, so CMake builds no `import std` module (which failed under `-nostdinc++`: `'bits/stdc++.h' file not found`). The flag is taken out of `CMAKE_CXX_FLAGS` after `project()`, so it reaches only the targets that link `core2::core2`. An existing build directory needs one `cmake --preset <p> --fresh` per configured preset, since CMake caches the probe.

### Changed
- core2 `v2.1.9` is the default `core2_version`: it stops the configure, with the fix, when the block is missing.

## [1.1.0] - 2026-11-17

### Added
- clang-tidy in core2's style: `.clang-tidy` (naming, trailing return types on functions, initialized locals, bug-prone patterns; nothing that wants the C++ standard library), run by clangd (`--clang-tidy` in `.vscode/settings.json`). `third-party/.clang-tidy` turns it off in the submodules. Claude cannot edit `.clang-tidy`.

### Fixed
- Shift+F5 (CMake Tools' *Debug*) debugs under CodeLLDB: `cmake.debugConfig` in `.vscode/settings.json`. Before, it stopped with "Configured debug type 'cppdbg' is not supported".

## [1.0.0] - 2026-11-17

The first release, and the first as a Copier template (decision 14). Before it, the template was generated with cargo-generate and was not tagged.

### Added
- Generating with Copier: `copier copy --trust gh:efvincent/core2-template <dir>`. The questions are `project_name`, `core2_version` (default `v2.1.8`), `core2_url`, `ui` and `imgui_backend`; `.copier-answers.yml` records them for `copier update`.
- `./dev`, the generated project's one command (decision 15): `build [preset]`, `run [preset] [-- args]`, `docs`, `clean [preset|all]`, `setup`, `help`. It asks for a missing command or preset only at a terminal, and `build`, `run` and `docs` check that the setup is done and offer it.
- `./dev setup`, run by Copier after the copy: the submodules at their pins (a rerun never moves one), core2's local Claude Code settings, the debug build and core2's reference.
- core2's HTML reference: the `core2_docs` target, into `docs/core2/html/`, linked from the README and, through a tag file, from the project's own reference.
- VSCodium setup: `.vscode/extensions.json` (clangd, CMake Tools, CodeLLDB), CMake Tools on the presets, tasks through `./dev`.

### Changed
- clangd reads `build/cmake/debug/compile_commands.json`; before, it looked at the root, where nothing was.
- The generated project's `CLAUDE.md`, `.claude/`, `src/`, the CMake build and `./dev` are denied to Claude's edit tools and Bash; changes to them come as patches, and to `CLAUDE.md` and the settings as patch files in `proposals/`.

### Removed
- `cargo-generate.toml`, `post.rhai` and the self-deleting `setup.sh`.

[Unreleased]: https://github.com/efvincent/core2-template/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/efvincent/core2-template/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/efvincent/core2-template/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/efvincent/core2-template/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/efvincent/core2-template/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/efvincent/core2-template/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/efvincent/core2-template/releases/tag/v1.0.0
