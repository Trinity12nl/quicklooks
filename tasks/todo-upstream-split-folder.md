# Split the folder previewer out of upstream PR #5

The maker (y-a-v-a) merged #1, #3 and #4 on 2026-12-06 and pushed review fixes to #2 (Markdown, still open).
On #5 he asks to move the folder previewer into its own PR and to add screenshots of it.

## Decisions
- Screenshots are made by Inge in the real Quick Look panel, of a fresh clone in `/tmp/quicklooks`
  (nothing personal in the path bar): one with hidden files off, one with them on.
- Screenshots go in `docs/` like the maker's `docs/yaml-preview.png`.
- Upstream style: no `tasks/`, no CHANGELOG, no conventional prefix.

## Todo
- [x] Demo clone in `/tmp/quicklooks`
- [x] Inge makes the screenshots (two PNGs and a GIF of the copy-path click)
- [x] #5 branch (commit 60a523b, pushed): sync with origin, one commit that removes the folder previewer (sources, README parts, build line,
      samples README sentence); `--build-only` and `Tests/run.sh` pass; push
- [x] New branch `upstream-folder-previewer` from upstream/main: folder previewer + README staged; build
      and 202 tests pass
- [x] Add screenshots, commit, push; open the PR with the screenshots in the body (#11)
- [x] Short reply on #5 linking the new PR, title and body updated (after Inge's OK)

## Review

- #2 (Markdown) was not merged: the maker pushed review fixes (Codex findings) to it and it is still open.
  #1, #3, #4 were merged on 2026-12-06, #3 and #4 with a small fix of his own.
- #5 now: language colouring + minified JS reflow only. One commit 60a523b removes the folder previewer on top
  of the maker's own merge 0f1a05a; build passes, 279 test checks pass.
- #11: folder previewer on top of upstream/main 5ace817 (latest at the time), with docs/folder-preview.png,
  docs/folder-preview-hidden.png and docs/folder-preview-copy-path.gif, made by Inge in the real panel of a
  clone in /tmp/quicklooks; build passes, 202 test checks pass. PR body links the images by commit SHA.
- Not on the fork's main: the fork has diverged from upstream (the maker merges with merge commits and changed
  code); syncing the fork is a separate step if Inge wants it.
