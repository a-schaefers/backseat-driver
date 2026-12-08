---
paths:
  - "plugin/core/license.ts"
  - "plugin/core/licensekey.ts"
  - "plugin/core/update.ts"
  - "kernel/src/Kernel/License.purs"
  - "scripts/release.sh"
  - ".claude-plugin/**"
  - "plugin/.claude-plugin/plugin.json"
  - "plugin/tests/license.test.ts"
  - "plugin/tests/update.test.ts"
---

# Distribution

## License

MIT since 2026-12-07 (owner: no longer sold, free for everyone; `LICENSE`, root and `plugin/`). What follows is the paid-license machinery from when commercial use needed a key. It is still in the code, pending the owner's decision on removing it, and `BUY_URL` still names the store's address, which now redirects to adamschaefers.com's contact page.

- `license.json` (data folder): `use` (`personal | commercial | null`), `isAsked`, `key`, `keySince`, `answer` (`active | revoked | unknown | null`), `answeredAt`, `triedAt`, `install` (this install's anonymous id: 32 hex digits, made at the first check, kept across keys), `seats` (the license's seats from the last answer, which grow when seats are added; 0 unknown, reset with a new key), `isOutgrown` (the last answer's `outgrown`; reset with a new key). Forgetting everything removes it.
- Asked once ever, fresh switch-on, after the language questions (`startLicense` in `engage`, `askLicense`): personal or commercial; commercial asks for the key (free text; "add it later" the option). A key typed into the first question counts as commercial. Dismissing is an answer (`isAsked`). Kit tests that count questions seed `LICENSE_ANSWERED`.
- Not `userConfig`: it outlives reinstalls and install methods, and a change does not reload the mod. `/backseat license [personal | commercial | <key> | clear]`, works while off.
- Key: `BSD1.<payload>.<signature>`; payload JSON in base64url (`v, kid, id, to, seats, iat, exp`); ECDSA P-256 SHA-256 over the payload's base64url text, r‖s, checked in BigInt (`crypto.subtle` is `digest` only). `licensekey.ts` imports nothing, so the server's tests import it. `checkKey`: `malformed`, `forged` (bad signature or unknown `kid`), `unverified` (no public key or no SHA-256), `valid`. `PUBLIC_KEYS` holds `live-1`, the live server's signing key; a key from any other `kid` is forged (an empty list would take a well-formed key on trust).
- Standing (`Kernel.License`): `unchosen`, `personal`, `licensed`, `needs-key`, `bad-key`, `expired`, `withdrawn`, `outgrown` (licensed, and the server's answer of the last 7 days says the license has outgrown its seats), `unchecked` (no server answer for 30 days). A server's `unknown` is no news. Nothing ever stops working: `licenseLine`, one dim line under the update notice, commercial problems only (`license` state key; recomputed after `/clear`).
- `checkLicense` at a fresh switch-on and on a paste, when `nextLicenseCheck` says due (new key at once, 7 days after an answer, 1 day after none): `GET <server>/v1/keys/<id>?install=<install>`; 404 is `unknown`, unreadable is no answer. The answer's `seats` (`parseSeats`; an older server sends none) is the license's: `/backseat license` says it rather than the key's own. Seats are on the honor system (owner, 2026-10-11): the server counts installs, and when a license's installs are more than twice its seats and 5 over for two weeks running, it answers `outgrown: true` (`parseOutgrown`; an older server sends none) and emails its latest buyer, at most every 90 days. Then every install on the license shows one dim line asking for more seats if more people than seats use it, with the store link (`BUY_URL`); the pane never shows the installs. A withdrawn or outgrown answer is asked about again daily (`nextCheckAt`), so the line goes soon after seats are added. `unchecked` shows no line; `/backseat license` mentions it.
- The server is `license-worker/` in the adamschaefers.com repository (there is no copy here), a Cloudflare Worker: `GET /v1/keys/<id>` (status of the whole license, which stands while any key of it does; its seats), `GET /v1/public-keys`, `POST /v1/verify`; it sells through Stripe Checkout, keeps licenses in D1, emails keys through Resend, and revokes a key when its payment is fully refunded or a chargeback is lost. Its tests check its keys with this plugin's `checkKey`. `scripts/release.sh` stops a release whose `PUBLIC_KEYS` lacks any key `/v1/public-keys` lists. The server is multi-product (2026-10-11); the unscoped `/v1/keys/<id>` and `/v1/public-keys` mean Backseat Driver only (another product's id answers `unknown`), other products live under `/v1/products/<p>/…`. Each product signs with its own key, and `live-1` signs only Backseat Driver keys: the signature covers the payload, not the `BSD1` prefix, and shipped copies read no product field, so another product's key in `PUBLIC_KEYS` would let its keys pass relabeled `BSD1.`. Never add one.
- Verified: plugin side tests only (question, `/backseat license`, key check). The live server: a sandbox purchase end to end (2026-10-10), its key `valid` by `checkKey`, a full refund turned it `revoked`.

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
