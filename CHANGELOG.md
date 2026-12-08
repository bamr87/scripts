# Changelog

## [0.3.1](https://github.com/bamr87/scripts/compare/v0.3.0...v0.3.1) (2026-12-08)


### Fixed

* **forkme,stashme:** exit 130/143 on Ctrl-C and SIGTERM ([#63](https://github.com/bamr87/scripts/issues/63)) ([f835bef](https://github.com/bamr87/scripts/commit/f835befd55c235f79497c1930a25448d912d2ceb))
* **stashme:** exit 2 on every argument error ([126c328](https://github.com/bamr87/scripts/commit/126c3288000698a7e4d3f9262c91fa5d868eb92a))

## [0.3.0](https://github.com/bamr87/scripts/compare/v0.2.1...v0.3.0) (2026-11-18)


### Added

* add --dry-run to project-init, rename-directory and create_package; --yes and --force guards ([dd51001](https://github.com/bamr87/scripts/commit/dd510013c58aef8d6dad93a960e54eec0e99c007))
* **completions:** add bash and zsh tab completion for forkme, stashme and git-init ([267a94a](https://github.com/bamr87/scripts/commit/267a94ad1001a8370ea4eb809a80f5f2cc3c145a))
* **completions:** add bash and zsh tab completion for forkme, stashme and git-init ([efcd021](https://github.com/bamr87/scripts/commit/efcd021255ae505288b4dd017c6e32ac630af912)), closes [#35](https://github.com/bamr87/scripts/issues/35)
* **create_package:** add --dry-run and refuse a non-empty target without --force ([f02b9d3](https://github.com/bamr87/scripts/commit/f02b9d3c0ae31522b53a7e1c5d4b5be3cfa89a4c)), closes [#31](https://github.com/bamr87/scripts/issues/31)
* **install:** add --dry-run, --no-shell-rc, --force and --uninstall to install.sh ([0fbbf29](https://github.com/bamr87/scripts/commit/0fbbf29bc8ebfd7782f3da2ba12d28a4c30cf8f4))
* **install:** add --dry-run, --no-shell-rc, --force and --uninstall to install.sh ([9ca333a](https://github.com/bamr87/scripts/commit/9ca333a52d7ca203a7bfd6411819cffb76a7aaca))
* **project-init:** add --dry-run that prints the plan and calls no gh ([aa54cd8](https://github.com/bamr87/scripts/commit/aa54cd8cc22fa0b8020578d1aadb435e54855ee1)), closes [#31](https://github.com/bamr87/scripts/issues/31)
* **rename-directory:** add --dry-run and unattended --yes/--backup/--no-backup ([62430a8](https://github.com/bamr87/scripts/commit/62430a8c50fb190298817864d9509a6186994640)), closes [#31](https://github.com/bamr87/scripts/issues/31)


### Fixed

* keep project-init --dry-run when a sourced file sets DRY_RUN=false ([d23b801](https://github.com/bamr87/scripts/commit/d23b80172d9abe2a875dd6cd54bb0eb0212ccc03))
* **security:** treat prompt, .env and flag input as data, never shell ([01057d5](https://github.com/bamr87/scripts/commit/01057d500e28d1a63d7fdcf47b4b0dbd3c389317))
* **stashme,forkme:** bump counters without tripping set -e ([d9d1710](https://github.com/bamr87/scripts/commit/d9d1710a6bead119710165a107df7958af72a793)), closes [#32](https://github.com/bamr87/scripts/issues/32)
* **stashme:** stop set -e aborting on the first repo; smoke-test the --dry-run contracts ([ddcd9f0](https://github.com/bamr87/scripts/commit/ddcd9f0b9ed68ffa1217a1cb1eb054c470537d28))


### Documentation

* add amendments summary line and a pull request template ([dc881d1](https://github.com/bamr87/scripts/commit/dc881d1e757a9a25350026dade0beca135fab102))
* add amendments summary line and a pull request template ([9dc324b](https://github.com/bamr87/scripts/commit/9dc324b0cd70cead21fab101b93d2f909c4ddc6f))
* **constitution:** state the missions in §1 (amendment 0002) ([efe2dd9](https://github.com/bamr87/scripts/commit/efe2dd913de63eac92c81901157d8cbca6a2b7ca))
* **constitution:** state the missions in §1 (amendment 0002) ([7f16fe9](https://github.com/bamr87/scripts/commit/7f16fe97ba4b0450c87e6ef74963c36925bb530d))
* **features:** trace SCRIPTS-001..008 to PRD requirements ([0697fc5](https://github.com/bamr87/scripts/commit/0697fc5b3d151ca155d6745d2a6bb0c122e202c5))
* **features:** trace SCRIPTS-001..008 to PRD requirements ([fa39700](https://github.com/bamr87/scripts/commit/fa39700d976948229cb22b4d3dcf826430d5f543)), closes [#27](https://github.com/bamr87/scripts/issues/27)

## [0.2.1](https://github.com/bamr87/scripts/compare/v0.2.0...v0.2.1) (2026-11-12)


### Documentation

* **features:** fix SCRIPTS-005 docs path ([ddab381](https://github.com/bamr87/scripts/commit/ddab381eab5a6708203648b1397febdeb20e8e66))

## [0.2.0](https://github.com/bamr87/scripts/compare/v0.1.0...v0.2.0) (2026-11-07)


### Added

* Enhance project initialization scripts with improved documentation and functionality ([5a3ce42](https://github.com/bamr87/scripts/commit/5a3ce4291d257263e67e8659b39b8c9d6b0b8aed))
* **forkme:** add interactive batch mode for repo listing and cloning ([c428d63](https://github.com/bamr87/scripts/commit/c428d63370eff0f4b3cf6afe50ec4d58a9a4f30b))
* Introduce IT-Journey Scripts Collection with project initialization and repository management utilities ([71a2a68](https://github.com/bamr87/scripts/commit/71a2a68226df3ead9b9c261b7159c9e27242c5c0))
* **STASHME:** Add multi-repository cloud stash utility ([1acd81d](https://github.com/bamr87/scripts/commit/1acd81dc2b63941767051e44b62958c340f51c54))
* Update ForkMe to version 1.0.1 with critical bug fixes and enhancements ([fecf16b](https://github.com/bamr87/scripts/commit/fecf16b07f6f8a75a8ab52783b6ef7cc062e018c))


### Fixed

* git_init.sh runs where USER is unset ([581b5d4](https://github.com/bamr87/scripts/commit/581b5d4c0906af6d5f410dfdffbb235d765fe3ef))
* git_init.sh runs where USER is unset (containers, cron, some CI runners) ([570d1af](https://github.com/bamr87/scripts/commit/570d1af8d370c66e2c7fbfa4bb5b5491323f721a))
* **project-init:** honor CREATE_GITHUB_REPO and PUSH_TO_GITHUB; make --help side-effect free ([a96288f](https://github.com/bamr87/scripts/commit/a96288f1cc87e58046dde9985d88e505ccd129e0))
* **project-init:** honor CREATE_GITHUB_REPO and PUSH_TO_GITHUB; make --help side-effect free ([bb18108](https://github.com/bamr87/scripts/commit/bb1810843625048442a72f7b71cb2b6943af2875))
* **release:** skip release-please when it has no credential to open the PR ([83a3724](https://github.com/bamr87/scripts/commit/83a3724012fc13311f63f4aad420da1113b48a73))
* **release:** skip release-please when it has no credential to open the PR ([dd90dfa](https://github.com/bamr87/scripts/commit/dd90dfa901b5fd2cf0c48336ce507a25c2dff751))


### Documentation

* add feature catalog, constitution and amendments; link PRD ([#21](https://github.com/bamr87/scripts/issues/21)) ([0d786b9](https://github.com/bamr87/scripts/commit/0d786b9ae583122b074115645bac011e55802f45))
* add PRD.md ([#20](https://github.com/bamr87/scripts/issues/20)) ([14ba95c](https://github.com/bamr87/scripts/commit/14ba95c53d745ae6ede02fdd9e3f338b3bb50c63))
* **changelog:** add CHANGELOG.md in Keep a Changelog format ([#16](https://github.com/bamr87/scripts/issues/16)) ([f4f1f06](https://github.com/bamr87/scripts/commit/f4f1f06aac1fc4f2dfaca4185eea2ab0997593e6))
* fill CLAUDE.md scaffold (utility inventory, shellcheck gate, hub reuse) ([#7](https://github.com/bamr87/scripts/issues/7)) ([cd5cc53](https://github.com/bamr87/scripts/commit/cd5cc53b363535d2196a30ee561f18deb3a5a1a2))
* harmonize documentation to the fleet docs framework ([56777db](https://github.com/bamr87/scripts/commit/56777dbb907653a41203faeefda5ce2fbaa4d949))
* **prd:** plan SCRIPTS-009 install --uninstall and SCRIPTS-010 completions ([02aa8ba](https://github.com/bamr87/scripts/commit/02aa8ba45668610eab430ca28e7e3816095b0fd5))
* **readme:** align README with the portfolio standard ([#15](https://github.com/bamr87/scripts/issues/15)) ([69b7ce2](https://github.com/bamr87/scripts/commit/69b7ce299ee89def1c128d915e9a06cbad95cca3))

## Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased

### Added

- `CHANGELOG.md`, in Keep a Changelog format.

## History

No versions have been tagged yet. The project started on 2025-03-08 and has 24 commits on `main`. The most recent changes:

- 2026-10-17: docs(readme): align README with the portfolio standard ([#15](https://github.com/bamr87/scripts/pull/15))
- 2026-10-14: ci: pin standard-ci to @v2 (needs the v2 tag) ([#14](https://github.com/bamr87/scripts/pull/14))
- 2026-10-06: chore: retire tooling superseded by the hub's fan-out kits ([#9](https://github.com/bamr87/scripts/pull/9))
- 2026-10-06: chore(evolve): weekly AI improvement pass ([#12](https://github.com/bamr87/scripts/pull/12))
- 2026-09-12: style(markdown): one paragraph per line + CI enforcement ([#10](https://github.com/bamr87/scripts/pull/10)) (×2)
- 2026-08-07: chore: adopt standardization baseline (claude) ([#8](https://github.com/bamr87/scripts/pull/8))
- 2026-08-07: docs: fill CLAUDE.md scaffold (utility inventory, shellcheck gate, hub reuse) ([#7](https://github.com/bamr87/scripts/pull/7))
- 2026-08-06: chore: bump GitHub Actions to latest stable versions ([#6](https://github.com/bamr87/scripts/pull/6))
- 2026-08-04: ci: retarget branch triggers and docs from master to main
- 2026-07-16: chore: adopt standardization baseline (editorconfig,ci,agent-context,claude) ([#3](https://github.com/bamr87/scripts/pull/3))
- 2026-07-16: chore: adopt standardization baseline (editorconfig,agent-context) ([#2](https://github.com/bamr87/scripts/pull/2))
- 2026-07-12: chore: adopt standardization baseline (.editorconfig + LICENSE (MIT)) ([#1](https://github.com/bamr87/scripts/pull/1))
- …and 11 earlier changes.

The full record is in the [commit history](https://github.com/bamr87/scripts/commits/main) and the [merged pull requests](https://github.com/bamr87/scripts/pulls?q=is%3Apr+is%3Amerged).
