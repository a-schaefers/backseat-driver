---
paths:
  - "plugin/core/update.ts"
  - "scripts/release.sh"
  - ".claude-plugin/**"
  - "plugin/.claude-plugin/plugin.json"
  - "plugin/tests/update.test.ts"
---

# Distribution

## License

MIT since 2026-12-07 (owner: no longer sold, free for everyone; `LICENSE`, root and `plugin/`). The paid-license code (the personal-or-commercial question, `/backseat license` and its key, the key check against licenses.adamschaefers.com, the pane's license line, `Kernel.License`, `release.sh`'s `PUBLIC_KEYS` check) was removed the same day (owner: "purge the paid aspect of the app"). A `license.json` left in a data folder is never read; `/backseat forget` still erases it. The debug log still leaves out anything shaped like a key sold before (`BSD1.…`).

## Updates and uninstall

- `update.ts` is pure. Effects: `detectInstall`, `checkForUpdate`, `runUpdate`, `removeHome`, `runUninstall` in `register.tsx`.
- Install kind (`<config>` = `CLAUDE_CONFIG_DIR` or `~/.claude`):
  - `clone`: the git top of `$.plugin.root` has `plugin/` as the root and `.claude-plugin/marketplace.json` (both: not a dotfiles repo around `~/.claude`).
  - `synced`: root under `<config>/plugins/synced/` (org or directory installs): self-updating, not in `installed_plugins.json`.
  - `installed`: an entry in `<config>/plugins/installed_plugins.json` whose `installPath` contains the root.
  - Otherwise `unknown` (the owner's live copy, `local/live/plugin`): its check asks the manifest's `repository`.
- Versions and releases:
  - An installed copy is pinned to `plugin.json` `version`; `claude plugin update` does nothing until it changes. A path marketplace copies too, so only `--plugin-dir` tracks the working copy. `marketplace remove` uninstalls its plugins and deletes their `pluginConfigs`; a reinstall at the same path keeps a stale `.orphaned_at`.
  - New installs copy `main` (entry `./plugin`); a release ref (`git-subdir` with `ref`) is the owner's open decision.
  - Tags: `backseat-driver--vX.Y.Z` (`claude plugin tag`); `newestRelease` also accepts `vX.Y.Z`.
  - `scripts/release.sh` refuses a dirty tree, a branch other than main, or being behind origin. It commits the bump on `release/vX.Y.Z`; with `--push` it ships that as a pull request (`scripts/ship.sh`), tags the merge commit and pushes the tag (`main` takes no direct push: `cicd.md`). After a release, `scripts/jack.py sync`, or the live copy announces it to the owner.
- Check: fresh switch-on, when `update.json` is missing or 6 h old.
  - `git ls-remote --tags --refs` against the clone's `origin`, Claude Code's marketplace clone, or the manifest `repository`, via `git(…, isNetwork = true)`: `GIT_TERMINAL_PROMPT=0`, `GIT_SSH_COMMAND=ssh -o BatchMode=yes`. Never prompts.
  - Failure writes nothing, retried next switch-on. A release known from the last check shows before the network is asked.
  - Off with the setting (`update_check`) or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`. Notice in the `update` state key, under the status line.
- `/backseat update`:
  - clone: `git pull --ff-only` if `git status --porcelain --untracked-files=no` is empty; the reload follows, mode survives in state.
  - installed: `claude plugin marketplace update <mp>`, `claude plugin update <id>`, `$.command.run({ command: 'reload-plugins' })`. `$.plugin.root` changes per version (`cache/<mp>/<plugin>/<version>/`, old ones deleted after 14 days).
  - synced: says updates arrive by themselves. Every kind says when nothing was new.
- `/backseat uninstall`: Keep (Enter), uninstall and erase, or uninstall and keep.
  - Erase needs the typed phrase. `removeHome` deletes the folder only if `isOwnFolder` (only the marker and `REMOVABLE` entries).
  - Installed: `claude plugin uninstall <id> --yes`; the last line says how to remove the marketplace and what settings remain. A clone is told how to remove itself.
- Marketplace facts (2.1.289): auto-update is off by default for third-party marketplaces (`/plugin` → Marketplaces → enable). npm's `stable` dist-tag was 2.1.285, below the 2.1.287 mods need.
- Testing the marketplace path without GitHub (`file://` refused, a path never exercises update, plain HTTP fails on the shallow clone): serve a bare clone with `git http-backend` under `python3 -m http.server --cgi` (`cgi-bin/git` exporting `GIT_PROJECT_ROOT`, `GIT_HTTP_EXPORT_ALL`); `claude plugin marketplace add http://127.0.0.1:<port>/cgi-bin/git/<repo>.git --scope local`, then `claude plugin install … --scope local` from a scratch project. Clean up: `/backseat uninstall`, `marketplace remove backseat-driver --scope local`, delete `~/.claude/plugins/cache/backseat-driver`.
- Verified: live against a local git server (clone and installed 0.1.0 → 0.2.0, stayed on; dirty clone not pulled; uninstall with erase). Not seen: an install from GitHub told of a release and updating.
