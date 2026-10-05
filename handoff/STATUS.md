# STATUS - Noor

Snapshot date: 2026-10-06 (repo state read from disk on this date; last session activity 2026-05-02T14:40 +0000 per transcript; session NOOR, id 331b5641-2b97-4a82-861f-7fadb3211c79).

## At a glance

- What it is: Expo/React Native Quran reader (Android first), IndoPak-style 15-line Mushaf as default reader, local-first, no backend.
- Overall: foundation (Phase 0), data pipeline (1a/1b) and Mushaf reader alpha (Phase 2 alpha) are merged and released as v0.2.0 / v0.3.0. A big visual/accuracy fix (Phase 1c + 2 beta) is in open PR #34, CI green, NOT merged, NOT yet looked at on a device by the user.
- The user's last stated feedback (2026-05-02T14:08): the Mushaf on his Android phone looked "way off", wrong Arabic style, wants it to match a Pakistani printed Mushaf photo, asked for a releasable product and asked whether the Arabic text accuracy was verified. Assistant answered honestly that accuracy was not verified beyond counts. No user reply after the PR was opened.
- Product readiness: NOT releasable to users. Only the Mushaf reader exists (no tabs, no home, no search UI, no bookmarks, no audio, no translation drawer, no settings).
- Stage in the 14-16 week plan: between Phase 2 alpha and Phase 2 beta (v0.4.0 tag name "nav" is Phase 3; release-please versions are driving tags v0.x.0 instead of the plan's named tags).

## Repo / branch state (verified on disk 2026-10-06)

| Item | Value |
|---|---|
| Local path | /Users/badru.siddique/magento/learning/noor |
| Remote | https://github.com/badrusiddique/noor (public), `origin` |
| Current branch | feat/phase-1c-2beta-visual-chrome @ 94931cb, tracking origin/feat/phase-1c-2beta-visual-chrome (in sync) |
| Uncommitted changes | none (`git status` clean; ignored/untracked build outputs only) |
| Unpushed commits | none (`git log origin/main..HEAD` = only 94931cb which is on the remote branch) |
| Stashes | none |
| Worktrees | only the main working copy (temporary noor-icon-fix worktree was removed in session) |
| main | 6369653 (= origin/main) "fix(deps): realign react-native + react-native-screens to SDK 52 matrix (#31)" |
| Tags | v0.2.0, v0.3.0 (GitHub releases both published, v0.3.0 = Latest). v0.1.0 does not exist. |
| Open PRs | #34 (feat/phase-1c-2beta-visual-chrome, CLEAN, Verify+Scan success), #25 release-please "chore(main): release 0.3.1", #36 and #40 dependabot grouped minor/patch (opened May-Jul 2026, stale) |
| Remote branches (verified with `git ls-remote origin` on 2026-10-06; local `git branch -a` shows many STALE remote-tracking refs such as chore/*, ci/*, feat/data-phase-1b, feat/mushaf-reader-alpha, fix/* that no longer exist on the remote) | main, feat/phase-1c-2beta-visual-chrome, release-please--branches--main--components--noor, feat/icon-and-theme-from-logo (merged via PR #19 but NOT deleted on remote), dependabot/npm_and_yarn/dev-minor-patch-b5b7780314, dependabot/npm_and_yarn/production-minor-patch-0102070a77 |
| node_modules | not installed locally on this machine (du: no such file) |
| Main-branch reader caveat | main (v0.3.0) renders `text_indopak` (diacritic-stripped Tanzil simple-clean) and never called `useFonts()`, so the phone showed the system Arabic font; both are fixed ONLY on PR #34 branch. The installed dev-client APK was built from main@6369653 (before PR #34); PR #34 changes no native deps (only adds JS-side `@expo/ngrok` in package.json), so the APK should still work with the branch JS [UNCERTAIN, not tested] |
| Local ignored artifacts present | assets/db/quran.db (15 MB), assets/fonts/{AmiriQuran.ttf 130,184 B, ScheherazadeNew-Regular.ttf 331,504 B}, assets/audio/Alafasy/001001-001007.mp3, data/cache (14 MB), data/manifest.json (44 KB), expo-env.d.ts, .expo/ |

Note: PR #34's branch is ahead of main by exactly 1 commit (17 files, +1095/-209).

## Per-feature status

| Feature / phase | Status | Notes |
|---|---|---|
| Phase 0 bootstrap (scaffold, 11 ADRs, 6 workflows, tooling) | COMPLETE | v0.1.0 tag never cut but history rolled into v0.2.0 |
| Branch protection on main | COMPLETE | required check "Verify", strict, linear history, enforce_admins false, no required reviews |
| Release automation (release-please) | PARTIAL | works (v0.2.0, v0.3.0 shipped); needs manual draft publish; PR #25 pending; Actions-create-PR setting enabled by user |
| Supply-chain workflow | COMPLETE | gitleaks, license scan, cdxgen SBOM; pnpm audit informational; OSV-Scanner removed |
| Dependabot config | COMPLETE | ignore all semver-major, grouped minor/patch |
| Phase 1a SQLite build pipeline | COMPLETE | 114 surahs, 6236 verses, ~77.9k words, 604 pages, 3 translations |
| Phase 1b fonts/audio/transliteration | PARTIAL | Al-Fatihah audio bundled, transliteration done; KFGQPC font unavailable (Plan B); render-assert stub skipped |
| Phase 1c IndoPak font/text + line_no + render-assert | NOT STARTED (partially replaced by Amiri Quran swap in PR #34) | real IndoPak orthography, line_no, integrity hashes all outstanding |
| Per-verse Arabic text integrity verification | NOT STARTED | user explicitly requires it |
| Brand icon set + theme tokens from logo | COMPLETE | merged PR #19; source image ~/Downloads/image.png no longer on disk |
| Phase 2 alpha Mushaf reader (DAL, store, pager, RTL) | COMPLETE (merged, v0.3.0) | paper-tested only; 60fps never measured |
| Dev-client + web-stub + EAS wiring (PR #27, #29, #30, #31) | COMPLETE | Android dev-client APK built on EAS and runs on user's phone |
| Phase 2 beta visual chrome (PageBorder, Cartouche, Basmala, header/footer, Amiri Quran, Uthmani text, font loading) | PARTIAL | PR #34 open; unverified on device; not ornate-art fidelity; RukuMark not placed; true 15-line layout missing |
| EAS cloud release builds with fonts/DB | BLOCKED/UNCERTAIN | gitignored assets absent in cloud builds; eas.json prebuildCommand believed invalid |
| Phase 3 navigation, Home/Resume, Surah index, i18n strings | NOT STARTED | src/i18n has empty en/ur dictionaries only |
| Phase 4 verse sheet, bookmarks, highlights, history, notes, share | NOT STARTED | tables exist in schema.sql only |
| Phase 5 translation drawer | NOT STARTED | data present in DB (3 translations) |
| Phase 6 search UI | NOT STARTED | FTS5 indexes exist and are tested in verify-db |
| Phase 7 audio | NOT STARTED | react-native-track-player installed, not imported |
| Phase 8a Settings/Onboarding/crash log | NOT STARTED | |
| Phase 8b Qibla | NOT STARTED | |
| Phase 9 hardening + Play Store launch | NOT STARTED | $25 Play fee unpaid; keystore not generated by us (EAS-managed planned) |
| Automated tests (unit/E2E/visual/a11y) | NOT STARTED | jest passes with --passWithNoTests; .maestro empty |
| Study mode (verse list) | NOT STARTED | |

## Verification state (what was actually run)

- Last verified by the session on the PR #34 branch: `pnpm typecheck` clean, `pnpm lint` clean. GitHub Actions on PR #34: Verify SUCCESS, Scan SUCCESS (read via gh on 2026-10-06).
- Not run in session for PR #34: format:check/madge explicitly (lint-staged formatted on commit), db:build/db:verify, any device run, expo-doctor.
- Last full pipeline run (Phase 2 alpha agent): typecheck, lint, format:check, test, madge, db:build, db:verify 19/19 PASS, `pnpm start` Metro up, expo-doctor 14/17.
- Not verified at all: render quality on device after PR #34, whether the surah cartouche (height = 1.8 x line band) pushes the page past 15 line bands, PageHeader shows an empty surah name on pages where no surah starts (code returns '' when no line has a surahHeader), Arabic correctness per verse, 15-line invariant, performance budgets.

## BLOCKED / NOT VERIFIED

See OPEN_QUESTIONS.md. Key items: Arabic accuracy unverified; no IndoPak font; line_no placeholder; ~/.claude/plans/fetch-this-design-file-composed-willow.md missing from disk; ~/Downloads/image.png (logo source) missing; eas prebuildCommand uncertain; this machine: nvm default node is v20.17.0 (same as session); Homebrew node v25.6.1 also exists at /opt/homebrew/bin/node (not default in zsh); global pnpm is 10.10.0 but inside the repo directory `pnpm -v` prints 9.14.4 (packageManager pin honored, verified); Python PIL (used once for the icon script) is not installed.
