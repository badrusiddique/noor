# TRANSFER - Noor (machine transfer checklist)

Verified on the old machine on 2026-10-06 (macOS, Darwin 25.6.0, zsh). Read-only; nothing in the repo was modified by this handoff.

## BLOCKED / NOT VERIFIED (transfer-relevant)
- EAS: could not verify the Expo login, the existence or validity of past EAS builds / the APK download URL (`eas` CLI is not installed globally; not logged in on the verifying shell; no secrets read).
- ~/.claude/plans/fetch-this-design-file-composed-willow.md (+ two reviewer reports) are MISSING on disk; plan R2 recovered from the raw transcript into ~/.cursor/projects/noor/recovered/. The two reviewer reports (agent-a2061c30fabf40daa, agent-a76eee496c2f2a0c0) are only available inside the subagent jsonl files.
- ~/Downloads/image.png (the logo source) and the user's Mushaf reference photo do not exist on disk; ask the user for them.
- Native toolchain (Xcode, Android SDK, Java) is absent on the old machine, so nothing native was built or tested locally; EAS cloud only.
- node_modules is not installed on the old machine, so typecheck/lint/db:verify were NOT re-run during this handoff; CI status was read via gh instead.

---

## REPOS
| Item | Value |
|---|---|
| Repo | https://github.com/badrusiddique/noor (public, default branch main, squash merge allowed, delete-branch-on-merge setting false) |
| Local path (old machine) | /Users/badru.siddique/magento/learning/noor (the user's convention: Hudl repos live at magento/work/hudl/repos, but this is a personal project under magento/learning) |
| Branch to continue | feat/phase-1c-2beta-visual-chrome (PR #34), HEAD 94931cb, tracking origin/feat/phase-1c-2beta-visual-chrome, IN SYNC |
| Uncommitted changes | none (`git status` clean; only ignored build artifacts: .expo/, .husky/_/, assets/audio/Alafasy/, assets/db/quran.db, assets/fonts/AmiriQuran.ttf, assets/fonts/ScheherazadeNew-Regular.ttf, data/cache/, data/manifest.json, expo-env.d.ts) |
| Unpushed commits | none (`git log origin/main..HEAD` = only 94931cb which is on the remote branch) |
| Stashes / worktrees | none / only the main working copy |
| main | 6369653 = origin/main; tags v0.2.0 and v0.3.0 (releases published; v0.3.0 Latest) |
| Open PRs | #34 (this branch, CLEAN, Verify + Scan success), #25 release-please 0.3.1 (BLOCKED: no checks; close+reopen to trigger), #36 and #40 dependabot (stale) |
| Remote branches (ls-remote) | main, feat/phase-1c-2beta-visual-chrome, release-please--branches--main--components--noor, feat/icon-and-theme-from-logo (stale, merged), dependabot/npm_and_yarn/dev-minor-patch-b5b7780314, dependabot/npm_and_yarn/production-minor-patch-0102070a77 |
| Repo-local git config (NOT transferred by clone) | user.name "Badrudduza Siddique", user.email badru.siddique@hudl.com (set in .git/config on the old machine). Re-set on the new machine if the same identity is wanted. |

Nothing needs to be pushed before transfer. Everything of value is on GitHub (PR #34 branch) except the ignored artifacts, which are reproducible. One consideration: the handoff files in ~/.cursor/projects/noor/ are NOT in the repo.

Ready-to-run clone commands:
```
mkdir -p ~/magento/learning && cd ~/magento/learning
git clone https://github.com/badrusiddique/noor.git
cd noor
git checkout feat/phase-1c-2beta-visual-chrome
git config user.name "Badrudduza Siddique" && git config user.email "badru.siddique@hudl.com"   # optional, same identity as before
cp ~/.cursor/projects/noor/.cursorrules .cursorrules      # Cursor rules; keep untracked: echo .cursorrules >> .git/info/exclude
```

## ENVIRONMENT SETUP
| Tool | Version used | Install | Post-install |
|---|---|---|---|
| Node.js | v20.17.0 (nvm default alias "20"); CI uses Node 20; package engines >=20. Another Node on the old machine: Homebrew v25.6.1 (NOT used by the session; do not use) | `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh \| bash` then `nvm install 20.17.0 && nvm alias default 20` (old machine nvm 0.40.1) | - |
| pnpm | repo pins `packageManager: pnpm@9.14.4`; session ran 9.14.4; old machine global pnpm is 10.10.0 but switches to 9.14.4 inside the repo (verified) | `corepack enable && corepack prepare pnpm@9.14.4 --activate` (or `npm i -g pnpm@9.14.4`) | `pnpm -v` inside the repo must print 9.14.4; `.npmrc` public-hoist-pattern entries are required (npm warns about them - cosmetic) |
| Git | 2.50.1 (Apple Git-155) | Xcode CLT / brew | husky hooks installed by `pnpm install` (prepare script) |
| GitHub CLI | 2.58.0 (/opt/homebrew/bin/gh) | `brew install gh` | `gh auth login` (account badrusiddique; old machine used keyring auth); needed for PR/merge/release commands |
| unzip | /usr/bin/unzip (macOS Info-ZIP 6.00) | preinstalled | required by scripts/fetch-fonts.ts (Scheherazade zip) |
| EAS CLI | version not recorded; eas.json requires `>= 11.0.0`; run via `pnpm dlx eas-cli ...` (not installed globally) | no install | `pnpm dlx eas-cli login` (Expo account that owns project a57d0dd9-ca31-4d18-af11-ce5389a6274d, owner badrusiddique) |
| Expo CLI | via project dependency `expo ~52.0.0` (`pnpm exec expo ...`); `expo-doctor ^1.12.5` | `pnpm install` | `@expo/ngrok ^4.1.0` is a project dependency for `--tunnel` |
| Python 3 + Pillow | session used Python 3 with Pillow 12.2.0 only for a one-off icon script (script deleted); NOT needed for the project | optional | - |
| Java / Android SDK / adb / Xcode | none on the old machine | optional: Android Studio (for `expo run:android`) or full Xcode (for `expo run:ios --simulator` + `brew install cocoapods`) | without them use EAS cloud builds |
| Homebrew | 7.0.1 | - | - |
Project dependency versions are in package.json and pnpm-lock.yaml (committed): Expo ~52.0.0 (resolved 52.0.49), react-native 0.76.9, react 18.3.1, expo-router ~4.0.9, zustand ^5.0.2, react-native-mmkv ^3.2.0, @op-engineering/op-sqlite ^11.0.0, react-native-pager-view 6.5.1, react-native-svg 15.8.0, react-native-screens ~4.4.0, react-native-reanimated ~3.16.1, TypeScript ^5.6.3, ESLint ^9.14.0, Jest ^29.7.0.

## ENVIRONMENT VARIABLES AND CONFIG (names only)
| Name | Where | Needed for | Manual setup? |
|---|---|---|---|
| EXPO_TOKEN | GitHub Actions secret (referenced by eas-build.yml and eas-submit.yml) | CI EAS builds/submits | NOT set (`gh secret list` is empty, verified). Create an Expo access token and add with `gh secret set EXPO_TOKEN` only when enabling v1.* tag builds. Do not paste the value into files. |
| SENTRY_AUTH_TOKEN | optional Actions secret (comment in eas-build.yml) | source-map upload | NOT set; not needed until Sentry is wired (Phase 8). |
| GITHUB_TOKEN | automatic in Actions | CI, release-please, gitleaks | automatic |
| FETCH_LICENSE | literal env in supply-chain.yml (not a secret) | cdxgen SBOM licenses | none |
| PNPM_HOME | shell profile (~/.zshrc lines "# pnpm") | global pnpm bin | set by pnpm installer |
| .env files | none exist; .gitignore ignores .env, .env.local, .env.*.local | - | none |
App config constants (public, in repo): EAS projectId a57d0dd9-ca31-4d18-af11-ce5389a6274d, owner badrusiddique, bundle/package id app.noor.quran, scheme noor.
Repo settings that live outside git and must exist on GitHub (already set; verify if the repo is recreated): branch protection on main (Verify required, strict, linear history, enforce_admins false, no force-push/delete); Settings > Actions > General > "Allow GitHub Actions to create and approve pull requests" ON (needed by release-please; the assistant was NOT allowed to change it, the user did it manually).

## LOCAL FILES TO TRANSFER
| Full path | Purpose | How |
|---|---|---|
| /Users/badru.siddique/.cursor/projects/noor/ (this folder: .cursorrules, STATUS, ITERATIONS, IMPLEMENTATION, NEXT_STEPS, DECISIONS, CODE_REFERENCE, OPEN_QUESTIONS, TRANSFER, recovered/) | handoff docs + recovered plan R2 | copy the folder |
| /Users/badru.siddique/.cursor/projects/_raw/noor/331b5641-2b97-4a82-861f-7fadb3211c79.jsonl (6,465,948 bytes; byte-identical to the original at ~/.claude/projects/-Users-badru-siddique-magento-learning-noor/331b5641-....jsonl, verified with cmp) | raw session transcript | copy |
| /Users/badru.siddique/.claude/projects/-Users-badru-siddique-magento-learning-noor/331b5641-2b97-4a82-861f-7fadb3211c79/subagents/ (24 files, ~3.1 MB: agent-*.jsonl + agent-*.meta.json) | full subagent transcripts (Explore design fetch, 3 Plan agents, reviewer a2061c30fabf40daa, competitive research a76eee496c2f2a0c0, Phase 0 scaffold a9bfe837764984768, Phase 1a a2701a632ea119517, Phase 1b aadb33fd230c4379b, Phase 2 alpha a8a5538e72ffd8d3f, dev-client a55f1a3d91c7dcad8, failed Phase 1c aa3641cb734bca8a5) NOT copied to _raw by the digest step | `cp -R` to the new machine or into ~/.cursor/projects/_raw/noor/subagents/ |
| /Users/badru.siddique/.cursor/projects/_work/cond/noor_331b5641.md (490 KB condensed transcript) | readable transcript | copy if wanted |
| Ignored build artifacts in the repo (assets/db/quran.db 15.6 MB, assets/fonts/*.ttf, assets/audio/Alafasy/*.mp3, data/cache 14 MB, data/manifest.json) | reproducible | DO NOT transfer; regenerate with `pnpm fonts:fetch`, `pnpm audio:bundle`, `pnpm db:build` |
| ~/Downloads/image.png (logo original 1250x768) | source of the committed icon set | MISSING on old machine; the committed assets/images/{icon,adaptive-icon,splash,favicon}.png are the only surviving copies; ask the user for the original |
| User's Pakistani Mushaf reference photo | target look | never saved to disk; ask the user |
| ~/.expo/ (state.json, ngrok.yml, caches) | Expo CLI login/ngrok state | do NOT copy (may contain credentials); log in again |
| ~/.claude/plans/*.md (7 other unrelated plan files exist there) | other projects' plans | not Noor; ignore |
| Claude memory | /Users/badru.siddique/.claude/projects/-Users-badru-siddique--claude/memory/MEMORY.md has NO Noor entry | optionally add a project memory pointing to ~/.cursor/projects/noor/ |

## CURSOR SPECIFIC
- `.cursorrules` (this folder) is auto-loaded by Cursor when copied to the repo root. It is under 2000 lines (71). It contains no secrets (only the public EAS project id, repo URL, token names). Keep it out of the public repo unless the user wants it: `echo .cursorrules >> .git/info/exclude`.
- Optional: convert to `.cursor/rules/noor.mdc` (newer Cursor format) with `alwaysApply: true`; not done.
- Open the repo folder as the workspace; Cursor's terminal needs Node 20 (`nvm use`); there is no `.nvmrc` in the repo (could add `20`).
- No Cursor-specific files existed in the repo or session (no .cursor folder in the repo).

## CLAUDE CODE SPECIFIC
- Session: id 331b5641-2b97-4a82-861f-7fadb3211c79, cwd ~/magento/learning/noor, 2026-05-01 18:33Z to 2026-05-02 14:40Z, models switched between claude-sonnet-4-6 and claude-opus-4-7 via /model.
- Raw transcript copies: see LOCAL FILES TO TRANSFER (main jsonl under /Users/badru.siddique/.cursor/projects/_raw/noor/; subagents NOT copied).
- MCP servers: none were used for Noor (only a session-management tool call `mark_chapter`). WebFetch was used (design URL; failed on size), AskUserQuestion, ExitPlanMode, TodoWrite, Monitor, background Bash polling with `gh pr checks`.
- Skills/plugins used: superpowers:brainstorming (superpowers plugin 5.0.7) at the start. The user's global instruction prefers enggenie skills for SDLC work in other sessions; none were used for Noor. Subagent types used: Explore, Plan, code-reviewer, general-purpose.
- Permission-gated actions seen: the harness refused (1) changing repo Actions workflow permissions via API, (2) pushing to main with admin bypass. Re-run needs explicit user approval.
- Standing user instructions (caps in the transcript): always use subagents to save context; quality never compromised; ask clarifying questions; brutal manual QA.

## ACCOUNTS AND ACCESS (names only)
| Service | Account / auth | Tokens to regenerate on new machine |
|---|---|---|
| GitHub | personal account badrusiddique (not Hudl SSO); gh keyring auth on old machine | `gh auth login` (repo + workflow scopes needed for PRs/releases; the old token is not transferable) |
| Expo / EAS | free account; project owner badrusiddique, project id a57d0dd9-ca31-4d18-af11-ce5389a6274d, slug noor; free tier ~30 Android builds/month (assistant's statement) | `pnpm dlx eas-cli login`; for CI create EXPO_TOKEN. Note: an earlier login attempt with username "admin" failed - use the real Expo account |
| Google Play Console | none yet ($25 one-time, unpaid) | user action |
| Apple Developer | none (deferred, ADR-0011) | - |
| Sentry | none (opt-in, not wired) | SENTRY_AUTH_TOKEN later |
| ngrok | via @expo/ngrok for `expo start --tunnel` | may prompt on first run; ~/.expo/ngrok.yml on old machine not copied |
| Public data sources | tanzil.net, api.quran.com (no keys), fonts.gstatic.com, software.sil.org, everyayah.com, download.quranicaudio.com | none; require internet (not VPN-gated as far as known) |
| Work email | badru.siddique@hudl.com used as git author and in SECURITY.md / CODE_OF_CONDUCT.md | see OPEN_QUESTIONS Q7 |

## FIRST THING TO DO ON NEW MACHINE (zero to running reader)
1. Install Node 20.17.0 via nvm; `nvm alias default 20`.
2. `corepack enable && corepack prepare pnpm@9.14.4 --activate`; `brew install gh`; `gh auth login`.
3. Clone and check out as in REPOS (branch feat/phase-1c-2beta-visual-chrome).
4. `pnpm install` (watch for the husky "prepare" step; peer-dependency warnings about React 19 RC and eslint-config-expo are expected).
5. `pnpm fonts:fetch` -> expect AmiriQuran.ttf and ScheherazadeNew-Regular.ttf, KFGQPC "unavailable" warning is normal.
6. `pnpm audio:bundle` (optional, Al-Fatihah audio; not used by the UI yet).
7. `pnpm db:build` (needs internet; first run ~30-90 s; produces assets/db/quran.db about 15 MB and data/manifest.json). Then `pnpm db:verify` -> expect 19 PASS, 2 WARN.
8. `pnpm typecheck && pnpm lint && pnpm format:check && pnpm madge` -> all clean (these passed in CI for 94931cb).
9. `pnpm start --tunnel --clear`; on the Android phone open the installed "Noor" dev-client app (or rebuild: `pnpm dlx eas-cli login`, then `pnpm dlx eas-cli build --profile development --platform android`), scan QR, tap "Open Mushaf".
10. Read ~/.cursor/projects/noor/NEXT_STEPS.md and OPEN_QUESTIONS.md, then continue with NEXT_STEPS Step 1 feedback.

## VERIFY TRANSFER COMPLETE
- `git -C ~/magento/learning/noor rev-parse HEAD` prints 94931cbbe881009edab6ff6c7d585a903e153504 and `git status` is clean.
- `git log --oneline | head -3` starts with "feat(mushaf): Phase 1c + 2 beta" then "fix(deps): realign react-native ... (#31)".
- `pnpm -v` (inside repo) = 9.14.4; `node -v` = v20.17.0.
- `ls assets/fonts` shows AmiriQuran.ttf (130,184 bytes) and ScheherazadeNew-Regular.ttf (331,504 bytes); `ls -l assets/db/quran.db` is about 15.5 MB; manifest `outputs.db.sha256` printed by `python3 -c "import json;print(json.load(open('data/manifest.json'))['outputs']['db']['sha256'])"` - on the old machine it was a776ea22db4f7f7e01865c5379060ff9184b7034a330a3400a0f02f7c2c83377 (may differ on rebuild if upstream sources changed; compare source sha256 entries too).
- `gh pr view 34 --json state,mergeStateStatus` = OPEN / CLEAN; `gh release list` shows v0.3.0 Latest and v0.2.0.
- `gh api repos/badrusiddique/noor/branches/main/protection --jq .required_status_checks.contexts` = ["Verify"].
- `ls ~/.cursor/projects/noor` shows the 9 handoff files plus recovered/; `.cursorrules` copied to the repo root.
- `ls -l ~/.cursor/projects/_raw/noor/331b5641-2b97-4a82-861f-7fadb3211c79.jsonl` = 6,465,948 bytes; subagents folder present if copied (24 files).
- Metro starts (`pnpm start`) and the dev-client connects; the Mushaf screen shows Arabic with diacritics in the Amiri Quran face with a gold double border (this last check is a first on-device verification and is itself NEXT_STEPS Step 1).
