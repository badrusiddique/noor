# NEXT_STEPS - Noor

Where to pick up: the repo is on branch feat/phase-1c-2beta-visual-chrome (PR #34, open, CI green, never run on a device). The next action is to run it on the user's Android phone and get his reaction, then close the accuracy and fidelity gaps. Everything below is ordered. Commands assume macOS, repo at ~/magento/learning/noor (adjust path on the new machine), Node 20, pnpm 9.14.4. Machine setup is in TRANSFER.md (do that first on a new machine).

Process rules while doing any of this (from the session, see .cursorrules section 8): never push to main; branch -> PR -> `gh pr checks N` until `Verify` and `Scan` pass -> `gh pr merge N --squash --delete-branch`; conventional commits with an allowed scope (mushaf, audio, data, search, nav, i18n, theme, qibla, settings, bookmarks, highlights, notes, share, db, ci, security, deps, docs, release); user memory says small commits, no AI co-author tag, human-sounding messages, hyphens not em-dashes. Use subagents for big pieces but give them SMALL scopes (the one big Phase 1c+2beta agent stalled for 600s and produced nothing); never let a background agent share the working tree and move HEAD (use `git worktree add` or `isolation: worktree`).

---

## Step 1 - Run PR #34 on the phone (the immediate next step)
Goal: let the user judge the visuals against his Pakistani-Mushaf reference photo (the photo is NOT in the repo or on disk; ask the user to resend it).
```
cd ~/magento/learning/noor
git fetch origin && git checkout feat/phase-1c-2beta-visual-chrome
pnpm install                 # husky prepare hook installs git hooks
pnpm fonts:fetch             # AmiriQuran.ttf (fonts.gstatic.com v19) + ScheherazadeNew
pnpm db:build                # ~15 MB assets/db/quran.db; needs network (tanzil.net, api.quran.com); cold ~30-90s
pnpm db:verify               # expect 19 PASS and 2 WARN (KFGQPC unavailable, render-assert skipped)
pnpm start --tunnel --clear  # first run may prompt to install @expo/ngrok (already a dependency)
```
On the phone: open the already-installed "Noor" dev-client APK (built by EAS from main@6369653, profile `development`), scan the QR or enter the exp+noor:// URL printed by Metro, tap "Open Mushaf", swipe through pages 1, 2, 3, 50, 255, 300, 604.
If the APK is gone/incompatible (native deps unchanged by PR #34 so it should work [UNCERTAIN]) rebuild: `pnpm dlx eas-cli login` (Expo account badrusiddique) then `pnpm dlx eas-cli build --profile development --platform android` (free tier; ~10 min); install the APK from the URL EAS prints.
Collect: does Arabic now show diacritics and the Amiri Quran face; is anything clipped or overflowing; do cartouche pages break the 15-line fit; header text empty on non-surah-start pages; page border position; night theme. Record the answers in OPEN_QUESTIONS.md (items Q1-Q4).
Do not merge PR #34 until the user confirms it is an improvement (it is strictly better than main in two ways: fonts load and diacritics render, so merging as an interim improvement is reasonable - ask the user).

## Step 2 - Fix known defects in PR #34 (small commits on the same branch)
2a. MushafPage.tsx `headerSurahName`: currently '' on pages with no surah start. Fix: derive from the page's verses (first or last verse's surah) - requires page.ts to return the surah name of the first verse on the page (add a column to the first query or a join). Verify on pages 2, 3, 50.
2b. Cartouche/basmala height vs 15-line invariant: Cartouche container is `height * 1.8` and BasmalaCartouche is `height`, rendered ABOVE the line band, so surah-start pages have more than 15 bands of vertical content. Decide: make the cartouche/basmala REPLACE line slots (as in the printed Mushaf where the surah header takes line positions) once real line_no exists (Step 5), or reduce band heights. Test on pages 1, 2, 3, 50, 255, 604 (lots of short surahs: 78-114 on pages 582-604).
2c. app/_layout.tsx hard-coded `#f7f3ec` and `StatusBar style="dark"`: make them follow `useTheme()`; test night theme (nightBg #000000).
2d. Wire `useReaderStore.script` so toggling Uthmani/IndoPak chooses the text column (after real IndoPak text exists, Step 4); until then remove/hide the toggle semantics to avoid a lie.
2e. eas.json `prebuildCommand`: replace with the supported mechanism for fetching gitignored assets in cloud builds (npm script `eas-build-post-install` in package.json running `pnpm fonts:fetch && pnpm db:build`, or commit the font and DB to an EAS-uploaded asset) and TEST with `eas build --profile preview --platform android` [UNCERTAIN: never tested]. Remember dev-client builds read JS/assets from Metro so they do not need this; only preview/production APK/AAB do.
2f. Run before pushing: `pnpm typecheck && pnpm lint && pnpm format:check && pnpm madge && pnpm db:build && pnpm db:verify`.

## Step 3 - Arabic text integrity verification (USER'S HEADLINE REQUIREMENT; nothing exists yet)
Create `scripts/verify-text-integrity.ts`, add `"db:verify-text": "tsx scripts/verify-text-integrity.ts"`, call it from `pnpm db:build` and CI (make it blocking, not continue-on-error):
1. For each of 6,236 verses compute SHA-256 of `text_uthmani` (and of `text_indopak` once real).
2. Reference 1: the pinned Tanzil file already in data/manifest.json (this only proves DB == download, weak).
3. Reference 2 (independent): api.quran.com v4 `verses/by_chapter/{N}?fields=text_uthmani` (and `mushaf=2` / `text_imlaei` for IndoPak per the failed agent's brief); normalise (same Unicode form, strip only documented markers) and compare verse by verse. Flag every divergence; build fails on any mismatch.
4. Write `data/text-integrity.json` (per-verse hashes from both sources + match rate) and print the match rate; consider committing a small hash file (not the text) for regression.
5. Also have the user (or a hafiz) spot-check on device vs a printed Mushaf on a fixed list of pages (the QA list in Step 7).
Acceptance: 6,236/6,236 match against an independent source, or every difference explained and approved by the user. If < 100% the app is NOT release-ready.
Caveat to settle first: Tanzil Uthmani and Quran.com Uthmani use different orthography conventions in places (e.g. small high marks), so a naive hash compare may show benign differences. Decide the normalization rules explicitly and document them in an ADR [UNCERTAIN].

## Step 4 - Source a real IndoPak font and matching text (blocked on availability)
Context: KFGQPC IndoPak Naskh is not downloadable from ~15 public mirrors (404/TLS timeout) as of 2026-05; Amiri Quran is NOT IndoPak style. Try in this order (list from the failed agent's brief; none of these was actually tried in that attempt - the agent never ran):
1. Ask the user whether he can obtain the KFGQPC "Indopak Naskh" TTF from fonts.qurancomplex.gov.sa manually (browser, maybe VPN) or has a copy; drop at assets/fonts/KFGQPC-IndoPak.ttf, add to `useFonts()` in app/_layout.tsx (token `typography.kfgqpcIndoPak = 'KFGQPC-IndopakNaskh'` exists), set `mushafFont` accordingly, update scripts/fetch-fonts.ts and ADR-0009. Check the license text before bundling (plan risk #3: "free for non-commercial" ambiguity; Plan B was user-downloadable on first launch).
2. Directory sweeps listed in the brief: github.com/quran/quran.com-images/tree/master/fonts (git clone --depth 1), Quranic-Code-Project/quran-fonts, zekat/QCF-fonts, quran/quran.com-frontend-pwa src/fonts, 0xrushi/quran-data fonts, pakdata.com/fonts (PDMS Saleem).
3. Quran.com `mushaf=2` (IndoPak) endpoint: `https://api.quran.com/api/v4/verses/by_chapter/{N}?mushaf=2&fields=text_imlaei_simple,text_imlaei` and the glyph-coded (QCF page-font) approach (per-page fonts with Private Use Area glyphs) - this also gives exact line breaks; license/size unverified [UNCERTAIN].
4. PDMS Saleem QuranFont, Mehr Nastaliq, AlQalam Taj are commercial/licence-gated - do NOT use pirated copies; ask user.
5. Fallback: keep Amiri Quran/Scheherazade and tell the user honestly it is not IndoPak.
When a font is chosen: re-fetch matching IndoPak text in scripts/build-db.ts, set `PRAGMA user_version = 2` in db/schema.sql and add db/migrations note, update `text_indopak` source in data/sources.json and verify-db assertions, bump ADR-0009.

## Step 5 - Real 15-line layout (`verses.line_no`) and render-and-assert
Today line_no is sequential per page, so each verse is its own line (NOT a 15-line page). Options (pick with the user): (a) get true line data (Quran.com glyph-coded mushaf data / a published IndoPak 15-line layout dataset) [source not identified]; (b) implement scripts/render-assert.ts with `@napi-rs/canvas` (devDependency; ~50-80 MB native binary; check Apple Silicon): render each page at 390x844 with the bundled font, measure wraps, write line_no with an `UPDATE verses SET line_no = ?` loop before VACUUM (the TODO in scripts/build-db.ts), tolerance +-2 px, fail on >5 page mismatches (brief) while plan said +-1 px on all 604 pages (stop-ship). Note a pure line-break measurement only reproduces the printed Mushaf if the font/text pair matches the print (hence Step 4 first).
After line_no is real: MushafPage should render exactly 15 line slots, with surah cartouche and basmala occupying slots like the printed page (see 2b).

## Step 6 - Finish visual chrome to match the reference photo
Remaining from scope E of the failed brief: ornate corner art in PageBorder; vertical margin scrollwork `PageOrnament.tsx` (not created); proper lozenge/diamond Cartouche path; BasmalaCartouche lozenge with kashida; `RukuMark.tsx` gold-bordered circle with `ع` and actually place it (right margin at ruku start; page DTO has rukusOnPage); verse-end markers (U+06DD inline if the font has it, else a 1.2em circle with the verse number in Arabic-Indic digits); tune `LINE_HEIGHT_RATIO` (layout.ts, currently 2.05) for the chosen font. The design bundle (Claude Design handoff URL, see CODE_REFERENCE) contains the intended cartouche/ornament art - re-fetch it with curl (WebFetch fails above 10 MB) and port the SVGs rather than inventing them [UNCERTAIN whether the bundle's ornaments are usable].

## Step 7 - Manual QA doc and device pass
Create docs/QA-PHASE-2-BETA.md: 15 pages to compare against the printed reference (e.g. 1 Al-Fatihah, Ayat-ul-Kursi page, As-Saffat, last pages), per page: line breaks, cartouche present, verse markers aligned; attach text-integrity result; device matrix (Pixel 4a floor, modern Android, iPhone SE if available). Measure page-turn fps (plan: 58+ fps median, 16.6 ms p99 on Pixel 4a) and cold start to reader <1s with `src/lib/perf.ts` / react-native-performance.

## Step 8 - Merge and housekeeping (can be done in parallel with Steps 1-2 by a fresh agent)
- Merge PR #34 when the user agrees: `gh pr checks 34 && gh pr merge 34 --squash --delete-branch`. release-please will then update PR #25 (0.3.1 -> a minor bump since a feat commit lands; whatever it proposes) - close+reopen the release PR if CI does not start, merge, then `gh release edit vX.Y.Z --draft=false --target main`.
- Open dependabot PRs #36 (production-minor-patch, 25 updates) and #40 (dev-minor-patch, 8 updates): stale (opened May-Jul 2026); review, rebase (`gh pr update-branch`) or close; any `expo`-matrix packages must stay in SDK 52 ranges (`pnpm dlx expo install --fix` after).
- Delete the leftover remote branch: `git push origin --delete feat/icon-and-theme-from-logo` (needs user OK).
- Fix app.config.ts `version: '0.1.0'` vs package.json 0.3.0 (consider `version: require('./package.json').version`).
- No local Xcode/Android SDK on the old Mac (CommandLineTools only): native builds go through EAS cloud (free tier limits). If the new machine has them, `pnpm exec expo run:android` / `run:ios --simulator` become possible.
- Add @sentry/react-native to plugins only when Phase 8 settings toggle exists.

## Step 9 - Remaining roadmap (from approved plan R2; each phase = one PR series + release-please tag; keep Mushaf done before moving on)
Phase 3 (v0.4.0-nav): bottom tabs (Home, Surahs, Bookmarks, Search, Settings), Home with Resume card, Surah index -> jump to page, last-read persistence (use `last_read` table), real en + ur UI strings. Gate: force-quit mid-page reopens at same place; UI toggles to Urdu fully.
Phase 4 (v0.5.0-marks): long-press verse sheet (bookmark, highlight colour picker, note, copy text, share text + deep link `noor://reader/<page>?v=<surah>:<ayah>`, tafsir link-out, play), SQLite-backed bookmarks/highlights/notes/history, bookmark_collections table already exists. Deep links must validate params (allowlist). Gate: 50 bookmarks/highlights/notes + 200 history rows snappy, survive restart; share to WhatsApp has no rendering corruption.
Phase 5 (v0.6.0-translate): `@gorhom/bottom-sheet` v5 drawer (closed / peek 38 px / expanded 38%), scholar picker modal route, 3 translations in DB (Kanzul Iman default, Maududi, Saheeh). Test pager-vs-sheet gesture conflict (plan risk #4: `Pan().activeOffsetX([-10,10]).failOffsetY([-15,15])`).
Phase 6 (v0.7.0-search): FTS5 over Arabic (diacritic-insensitive), 3 translations, transliteration; indexes already in DB; gate "alhamd" -> Q1:2 <200 ms p95 on Pixel 4a.
Phase 7 (v0.8.0-audio): react-native-track-player setup (service registration, playback service file), multi-CDN fallback via `recitations.base_urls`, 3 reciters (Alafasy default, Saad Al-Ghamdi, Abdul Basit Mujawwad), play-to-end-of-page, repeat-N, lock-screen controls, LRU audio cache (default cap 500 MB), SSL pinning for everyayah.com and download.quranicaudio.com. Open expo-doctor warning: track-player new-arch.
Phase 8a: settings (theme, font-size sliders clamped to preserve 15 lines, privacy toggles, Sentry opt-in default OFF, local crash log via react-native-exception-handler, "Send Diagnostics" email), onboarding (screen 1 = privacy positioning). Phase 8b (v0.9.0-rc): Qibla compass (magnetometer, calibration, permission-denied pill).
Phase 9 (v1.0.0): full QA-MATRIX sweep on device matrix, a11y audit (axe-core/react-native, VoiceOver/TalkBack), Play Console ($25 one-time - NOT paid yet), EAS production AAB, keystore handling per docs/KEYSTORE.md (EAS-managed planned; back it up), flip eas-build.yml gate if an earlier APK release is desired (`v1.` -> `v0.3.`/other), set repo secret EXPO_TOKEN first. iOS App Store explicitly deferred (ADR-0011).
Also not started anywhere: Study mode (verse list), unit tests (computePageMetrics, page DAL), visual regression for Mushaf pages, Maestro flows.
