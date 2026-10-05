# DECISIONS - Noor

Format per decision: What / Alternatives / Why / Caveats / Status (FINAL = do not revisit, OPEN = needs a call). Source: session 331b5641 (dates UTC) plus repo ADRs docs/decisions/0001-0011. ADR files in the repo are the authoritative long form for ADR-numbered items.

Repo ADR index (all Status Accepted, dated 2026-05-02 in file): 0001 single-app repo not monorepo; 0002 expo-router over react-navigation; 0003 op-sqlite primary, expo-sqlite fallback (+ "Expo Go incompatible" section); 0004 Mushaf font-size clamped, never reflows; 0005 SQLite source of truth, Zustand cache; 0006 per-component RTL, no I18nManager.forceRTL; 0007 @gorhom/bottom-sheet v5; 0008 react-native-track-player not expo-av (+ Expo Go section); 0009 KFGQPC IndoPak primary with Scheherazade fallback (Plan A/B; NOTE: the ADR text still says Scheherazade is the fallback, while the live fallback is now Amiri Quran - ADR not updated, PR #34 did not touch it); 0010 pin Expo SDK at Phase 0 kickoff; 0011 Android first launch, defer iOS store.

---

## Product and platform

D1. Cross-platform stack. FINAL.
- What: one Expo + React Native + TypeScript codebase for iOS and Android; runs on-device so hosting cost is $0.
- Alternatives: PWA/Next.js on Vercel (offered to the user, who said he did not know and wanted whatever works on both platforms at no hosting cost); two native apps.
- Why: user wants JS, both platforms, zero hosting, smooth UX. Honest caveat from the reviewer: no flagship Quran app ships on Expo at scale today (Quran.com, Tarteel are native); Phase 2 stop-ship QA is the protection.
- Caveats: native modules (op-sqlite, mmkv, track-player) mean Expo Go cannot run the app; a dev client is required (see D14).

D2. No backend, no accounts, local-first, sync-ready schema. FINAL.
- What: all data bundled/local; SQLite is the source of truth, Zustand is a cache (ADR-0005); every user-mutable table has `sync_id TEXT UNIQUE` so sync can be bolted on later without ALTER TABLE.
- Alternatives: Supabase/Firebase sync; login.
- Why: user explicitly does not want ads, login, or paid backend; "hold it locally in their app".
- Caveats: the plan's "backend honesty" section lists externals: audio CDNs (everyayah.com, download.quranicaudio.com), Sentry only if user opts in, EAS (build-time), GitHub. OTA updates dropped (D13).

D3. Android-first public launch; iOS App Store deferred. FINAL (ADR-0011).
- Why: $25 one-time Play fee vs $99/yr Apple; user said "LETS go with android first and iOS later" (2026-05-01 19:57Z).
- Caveats: iOS on a real iPhone needs the paid program; free iOS path is the Simulator on a Mac with full Xcode (this Mac only has CommandLineTools). v1.0.0 launch Play-only; APK also on GitHub Releases.

D4. Non-negotiable product principles (from the design brief). FINAL.
- Mushaf page is the default reader; Study (verse list) secondary. Translation lives in a bottom peek drawer, never interleaved, always labelled with scholar name, tap to switch. No account ever; no analytics on verse content (no analytics SDK at all); zero ads, zero "rate us", zero sister-app promos, zero notification permission on launch, no pull-to-refresh on the Mushaf, no animated splash, no public streaks, no login walls. Default script Indo-Pak with Uthmani one-tap toggle (script toggle exists in store but is not wired). Default translation Kanzul Iman (Urdu). Night mode is true OLED black (#000000).

D5. MVP translations and reciters. FINAL (changed from the brief's four scholars).
- Translations: Kanzul Iman (default, Urdu), Maududi Tafhim-ul-Quran (Urdu), Saheeh International (English). Junagarhi/Jalandhari dropped from MVP (rights review for Jalandhari; schema room kept).
- Reciters: Alafasy (default), Saad Al-Ghamdi, Abdul Basit Mujawwad. Husary dropped (competitive research said Al-Ghamdi fits Pakistani households).
- Source change in practice: QuranEnc removed urdu_raza and urdu_maududi, so all three translations are fetched from Tanzil (`/trans/ur.kanzuliman`, `/trans/ur.maududi`, `/trans/en.sahih`). Licence notes per translation are in data/sources.json and the `translations.license_note` column [UNCERTAIN whether Tanzil's copy of Maududi/Kanzul Iman has been licence-reviewed for a public store release].

D6. Urdu UI in v1.0; Hindi/Bangla v1.1. FINAL (from competitive research). Share-as-text with deep link and Notes UI in Phase 4; share-as-image deferred to v1.1. Hifz features (play to end of page, repeat-N) in Phase 7; hifz drill mode stays out of MVP.

## Data and rendering

D7. Data source. FINAL for text/metadata; OPEN for IndoPak orthography.
- What: Tanzil (Uthmani text, translations, transliteration; CC-BY-3.0) + api.quran.com v4 (chapters and per-verse page/juz/hizb/ruku/manzil/sajdah).
- Alternatives: QuranEnc (dropped keys), Quran.com API as only source (stricter terms per brief).
- Caveats: `text_indopak` is Tanzil `simple-clean`, which the session itself determined is diacritic-stripped and NOT IndoPak orthography. The plan's idea of Tanzil `<line>` markers for line numbers did not materialize (Tanzil txt-2 format has none). OPEN: real IndoPak text source (see OPEN_QUESTIONS).

D8. Page map = 604 pages (juz 30, hizb 60, ruku 558 asserted). FINAL by implementation, [UNCERTAIN] by fidelity.
- The user brief asked to choose Madani 604 or Taj 611 ("not interchangeable"). The plan and the DB use 604 (`page_number` from api.quran.com). From my own background knowledge, NOT from the transcript: api.quran.com `page_number` follows the Madani 604-page Mushaf (15-line pages), while a Pakistani IndoPak 15-line Mushaf has a different page count/boundaries (commonly cited as 610 or 611 pages). If the user's reference photo is such a Mushaf, page boundaries will not match at all, not just line breaks. Needs the user to state which printed edition is the reference. See OPEN_QUESTIONS Q6.

D9. 15-line invariant and no reflow. FINAL (ADR-0004).
- Font-size preference is clamped so exactly 15 line bands fit: `maxFont = floor(lineHeight / 2.05)`, `lineHeight = innerH / 15`. Font-size slider range [18, max] in plan; store hard clamp 14..72. Never reflow in Mushaf mode.
- Caveat: current renderer places cartouche/basmala bands IN ADDITION to the 15 bands (open defect), and line_no is a placeholder, so the invariant is not actually met.

D10. Arabic font strategy. OPEN.
- Chain decided in ADR-0009: Plan A KFGQPC IndoPak Naskh (unavailable) -> Plan B Scheherazade New (shipped in Phase 1b) -> in PR #34 Amiri Quran promoted to primary `mushafFont`, Scheherazade kept registered as fallback.
- Why Amiri Quran: dedicated Quran typesetting face (SIL OFL 1.1, v19 from fonts.gstatic.com, full GDEF/GPOS) available when KFGQPC is not; it is Naskh, NOT IndoPak. The user explicitly wanted IndoPak style.
- Alternatives listed for follow-up: PDMS Saleem, Mehr Nastaliq, AlQalam Taj (commercial/licence-gated), Quran.com QCF glyph-coded per-page fonts, KFGQPC as a first-launch user download (Plan B of ADR-0009).
- Rendering text: PR #34 switched from `text_indopak` to `text_uthmani` (full tashkeel) as an interim; main still draws `text_indopak`.

D11. Text integrity approach. OPEN (decided in principle, not built).
- Decided direction: per-verse SHA-256 compare of DB text against TWO independent published references; build fails on mismatch; produce data/text-integrity.json; make it a CI gate and the release-readiness gate. Not yet implemented. The user's rule: every word must be correct.

D12. DB driver and storage. FINAL.
- op-sqlite primary (JSI, FTS5 always compiled in), expo-sqlite NOT installed (fallback on paper only; ADR-0003 day-1 spike on FTS5 was never actually run [UNCERTAIN]). react-native-mmkv backs zustand persist. DB shipped as bundled asset copied to documentDirectory on first launch; WAL at runtime; ~15 MB (budget was <30 MB).
- Audio: react-native-track-player (ADR-0008), multi-CDN `recitations.base_urls` JSON array, Al-Fatihah Alafasy bundled offline (~370 KB).
- Page turn: react-native-pager-view native (ViewPager2/UIPageViewController) with layoutDirection rtl, 5-page window, re-key on current page, LRU cache.
- RTL: per-component, never `I18nManager.forceRTL` (ADR-0006); chrome LTR, Arabic content RTL.
- Routing: expo-router (ADR-0002). Sheets: @gorhom/bottom-sheet v5 (ADR-0007).

## Build, release, process

D13. No OTA, Sentry opt-in, local crash log. FINAL.
- `expo-updates` is installed only because EAS Build requires it; `updates.enabled: false`, updates.url is build-time identity only (BACKEND-HONESTY.md updated). Sentry default OFF, redaction of surah:N/ayah:N; local crash log via react-native-exception-handler + "Send Diagnostics" email (Phase 8a). Neither wired yet.

D14. Expo Go not supported; dev client required. FINAL (PR #27).
- Run paths: Android dev-client APK from EAS cloud (profile `development`); iOS Simulator via `expo run:ios` (needs full Xcode); web only as a design stub. Why: op-sqlite, mmkv, track-player are not in Expo Go.

D15. SDK pinning. FINAL (ADR-0010 + dependabot rules).
- Expo SDK ~52 (resolved expo 52.0.49), RN 0.76.9. The reviewer called SDK 52 "two majors stale by mid-2026" and advised pinning the latest stable at Phase 0; the Phase 0 scaffold subagent nevertheless pinned SDK 52 / RN 0.76 (reason not recorded in the transcript; R1 had listed `~52.0.0`) and ADR-0010 records that pin. Dependabot ignores ALL semver-major bumps (wildcard ignore) so SDK upgrades are deliberate. Use `pnpm dlx expo install --fix` to keep Expo-matrix packages aligned (this fixed the EAS Kotlin failure: react-native-screens 4.1.0 -> 4.4.0).
- Caveat: SDK 52 is old relative to the 2026 date; an SDK bump is a separate future project [UNCERTAIN whether EAS keeps supporting SDK 52 builds].

D16. Git/release workflow. FINAL.
- Public repo https://github.com/badrusiddique/noor; conventional commits (commitlint scopes list); squash merge; linear history; branch protection on main (required check `Verify`, strict, enforce_admins false, no required reviews); one PR per change; NEVER push directly to main (the harness blocked an admin-bypass push and the user's QA stance is brutal/ruthless); release-please v4 with `draft: true` so releases must be published manually (`gh release edit vX --draft=false --target main`); release PRs get no CI until closed and reopened; EAS Build gated to v1.* tags (change to v0.x only when an APK release is wanted and EXPO_TOKEN is set).
- Tag names are release-please numbers (v0.2.0, v0.3.0), not the plan's descriptive tags (v0.3.0-mushaf-alpha); v0.1.0 never existed.
- Allowed Actions permission: user manually enabled "Allow GitHub Actions to create and approve pull requests" after the harness denied the assistant doing it.

D17. CI strictness. FINAL but weak.
- Blocking: typecheck, lint, format:check, test:coverage (no tests), madge. Non-blocking (continue-on-error): knip, size, fonts:fetch, db:build, db:verify, expo-doctor, pnpm audit (14 transitive xmldom advisories via @expo/plist cannot be fixed without forking). Supply chain: gitleaks (fetch-depth 0), license-checker (fails on GPL/AGPL), cdxgen SBOM (not cyclonedx-npm which fails on pnpm). OSV-Scanner removed (action path unresolvable). Consider making db:verify/text-integrity blocking later.

D18. Process rules from the user (standing). FINAL.
- Use subagents to save context (stated twice in caps). Quality is never compromised; brutal manual QA; evidence before claims (do not say "works" without running). Ask clarifying questions. No em-dashes (hyphens) in docs and, per user memory, small human-like commits with no AI co-author tags.

D19. Branding. FINAL. Logo supplied by user (dark navy rounded square, gold circular border, Arabic "نور", book, lamp, star, text "NOOR QURAN APP"); icon set derived from it; brandNavy #131f2a. The source image is not on disk any more; the committed PNGs in assets/images are the only copy.

D20. Plan revision outcomes the user approved (R2) that are not yet implemented, kept as intent: SSL pinning for audio CDNs; deep-link allowlist; a11y automation with @axe-core/react-native; visual regression for Mushaf pages; size-limit 5% growth gate; keystore backup procedure (docs/KEYSTORE.md); Play Data Safety review; "privacy as marketing primitive" (onboarding screen 1 and store bullet 1).
