# Sync the fork with the maker's latest version

The fork's main (e98b8f1) has all our features, but misses 19 commits of the maker: tests (`Tests/run.sh`,
golden files), hardening against damaged files, a configurable font size (default 14 pt), his review fixes on
#2 (Markdown) and small fixes on #3 and #4. He merges with merge commits and changed our code, so a plain merge
into the fork's main conflicts heavily.

## Pinned inputs (fetched 2026-12-07)
- upstream/main 5ace817
- origin/upstream-languages-folders 60a523b (#5; contains upstream/main and his updated #2 c065171)
- origin/upstream-folder-previewer 9af68b8 (#11)
- main e98b8f1

Fetch again right before the PR; if any of these moved, retest. If the maker later rejects or rewrites #2, #5
or #11, the fork keeps our version on purpose.

## Decisions
- Build from the maker's side, where everything already fits together.
- This one PR is merged with a merge commit, not squashed (Inge, 2026-12-07), so the fork's history contains
  the maker's commits and the next sync can be a normal merge of upstream/main.
- `install-dev-utis.sh` goes, as upstream: the maker removed it on purpose (README explains), the login agent
  doesn't use it and `~/Applications/DevUTIs.app` doesn't exist.

## Todo
- [x] Branch `chore/sync-upstream` from `origin/upstream-languages-folders`, merge #11, resolve conflicts
- [x] `git merge -s ours main`; restore `CHANGELOG.md` and `tasks/` from main, add the two untracked todo
      files; CHANGELOG entry with the pinned SHAs
- [x] Full comparison with main over ALL files (`git diff --stat main`), not only sources: every difference is
      marked "maker" or "lost fork work" in the Review below. Includes Info.plist/UTI entries for .ini .toml
      .cfg .config. Stop and ask Inge if anything stays unexplained.
- [x] `./build-quicklooks.sh --build-only` and `Tests/run.sh` pass
- [x] Back up the installed app (`~/Applications/DevQuickLook.app`) to the scratchpad, then install
- [x] Inge tests with the space bar in Finder: Markdown (Preview|Source), .py .sql .php .js, a minified .js,
      folders (toggle, copy path), .ini .toml .cfg .config, and that the font size looks right everywhere
- [ ] Fetch again; commit; PR into the fork's main; merge with a merge commit after Inge's OK
- [x] Check `pluginkit` after install (login agent uses the same app path)

## Review
- Conflicts on merging #11 into #5: four, all "both sides add a line" (README table and paragraph, build
  script header and EXTENSIONS); kept both.
- Full comparison with main: every Sources file on main is byte-identical to what we submitted upstream
  (6371b5c or earlier), so every source difference is the maker's. README, build script and samples README
  differences are his rewording, ByteReader moved into SHARED, the install-dev-utis.sh section removed, and
  `org.iso.sql` added; the UTI claims are otherwise identical. Only loss: the README copy-path example reads
  `My\ Files` instead of `Claude\ Projecten`. Nothing unexplained.
- Build passes, Tests/run.sh: 279 checks pass. Installed; 16 extensions registered, all from
  ~/Applications/DevQuickLook.app. Backup of the previous app in the session scratchpad (backup/).
