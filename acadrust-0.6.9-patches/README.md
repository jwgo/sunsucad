# acadrust 0.6.9 as used in 순수CAD (Sunsu CAD)

순수CAD reads and writes DWG files with acadrust, which is licensed under the Mozilla Public
License 2.0 (MPL-2.0). The app uses a modified copy. This folder is the source of those changes,
offered under the MPL-2.0 to everyone who receives the app.

- Original source: https://github.com/storytold/acadrust at commit
  468b9d8e317755209020d5d3f2f1c8a76210c47f (acadrust 0.6.9 with the fork's fixes; forked from
  https://github.com/hakanaktt/acadrust).
- Changes: the `*.patch` files here, applied in name order with `git apply` (or `patch -p1`) in a
  checkout of that commit. Each patch says what it changes and which files.
- Licence: `LICENSE` (MPL-2.0, the original's licence text). The patched files stay under the
  MPL-2.0. The rest of 순수CAD is not covered by it.

The patch set matches the app version named in the commit that last changed this folder.
Questions: supasoft@naver.com
