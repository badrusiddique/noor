# OPEN_QUESTIONS - Noor

Everything unresolved. IDs are stable; reference them from other files. Types: Q = question needing the user; U = unverified fact; B = blocker; R = risk.

## Needs the user (decisions or inputs)
Q1. Does PR #34 look right on his phone? Never run on device. Needed: screenshots/feedback for pages 1, 2, 3, 50, 255, 300, 604, plus night theme. Decides whether to merge PR #34 as an interim improvement (fonts load, diacritics shown) or hold.
Q2. Send the reference photo again (Pakistani-style printed Mushaf, attached 2026-05-02T14:08Z): it is not saved on disk. Which printed edition is it exactly (publisher, number of pages, 15 lines or 16)? Needed for Q6 and Step 5.
Q3. Can he obtain the KFGQPC IndoPak Naskh TTF (or another IndoPak-style font he is licensed to use) manually? Public mirrors have all failed (see B1). Is he willing to accept "KFGQPC as first-launch download" (ADR-0009 Plan B) or buy a commercial font (PDMS Saleem, Mehr Nastaliq, AlQalam Taj)?
Q4. Release bar: he asked "can we work until we have something which I can release to users". Is an interim Android APK (e.g. v0.3.x with only the Mushaf reader, no tabs/search/bookmarks) acceptable, or is the target v1.0.0 with all features? Session notes say the app is NOT releasable now (only the Mushaf screen exists). If an interim APK release is wanted: flip the Android gate in .github/workflows/eas-build.yml from `v1.` to the target tag prefix and set repo secret EXPO_TOKEN (name only).
Q5. Accuracy sign-off: who verifies the Arabic text (user himself? a hafiz)? Which independent reference counts as authoritative for the integrity check? Tanzil vs Quran.com differ in orthography conventions in places.
Q6. Page map: Is the reference Mushaf the 604-page Madani layout or a Pakistani IndoPak edition (commonly 610/611 pages in a different pagination)? The DB uses api.quran.com `page_number` (604) [from outside knowledge it follows the Madani Mushaf - U-level uncertainty]. If the edition differs, page boundaries, juz/hizb page positions and "page N" references all change; the Phase 1 gate "zero line-break differences on pages 1, 50, 255, 400, 604" only makes sense against a specific printed edition.
Q7. Work email in a public repo: SECURITY.md and CODE_OF_CONDUCT.md name badru.siddique@hudl.com as contact; git author email is the same. Keep, or switch to a personal address (and rewrite? history already public)?
Q8. The plan reviewer wrote that SDK 52 / RN 0.76 is "two majors stale by mid-2026": is it acceptable to ship v1.0 on SDK 52/RN 0.76, or plan an SDK bump before launch? Also whether EAS will keep building SDK 52 [U].
Q9. Which of Hindi/Bangla UI, hifz drill, share-as-image remain after v1.0 (deferred per plan); no action now.
Q10. The Apple Developer ($99/yr) and Play Console ($25) fees are unpaid; Play account creation is the user's action (Prohibited for an agent). When?

## Blockers
B1. KFGQPC IndoPak font unobtainable: ~15 mirrors tried by the Phase 1b agent (github.com/quran/quran.com-images paths, community repos, fonts.qurancomplex.gov.sa TLS timeout, cdn.alquran.cloud, pakdata.com, fontlibrary.org, npm @quranjs/quran-font), plus 4-5 more candidates in the Phase 1c direct attempt (jsdelivr/raw GitHub/quranapp). Directory sweeps and the Quran.com `mushaf=2` / QCF approach were suggested but never tried (the agent that was to try them stalled).
B2. Real IndoPak orthography text has no source yet; `text_indopak` is the Tanzil simple-clean placeholder and is currently not even rendered on the PR #34 branch.
B3. Real `verses.line_no` has no source; render-assert needs both the right font and `@napi-rs/canvas` (not installed; Apple Silicon compatibility unchecked).
B4. No local native toolchain on the old Mac (no Xcode, no Android SDK/adb, no Java). Native builds only via EAS cloud (free tier ~30 builds/month, queue time ~10 min). Check the new machine.
B5. Per-verse text-integrity verification (headline requirement) not implemented.
B6. EAS cloud release builds (preview/production) likely lack the gitignored fonts and DB; `prebuildCommand` fix unverified (U3).

## Unverified facts / uncertainties (U)
U1. On-device behaviour of everything in PR #34 (fonts actually applied, diacritics visible, cartouche layout, header content, border placement, night theme, performance). The only verification is typecheck, lint and GitHub Actions on a clean runner.
U2. PageHeader shows an empty surah name on any page where no surah starts (code returns '' unless a line has `surahHeader`) - observed by reading code in the transcript and repo; not tested.
U3. `eas.json` `prebuildCommand: "pnpm fonts:fetch && pnpm db:build"` (preview, production) is believed to be the wrong mechanism; the supported route is an npm script named `eas-build-post-install` (or similar hook). Never tested.
U4. Cartouche height = 1.8 x line band and basmala = 1 band are added above the line band, so surah-start pages likely exceed 15 bands of vertical space; layout code does not subtract them. Not measured.
U5. The installed dev-client APK was built from main@6369653 (before PR #34). PR #34 adds only JS-side changes (and @expo/ngrok), so it should still run, but this was not tested; if red-screen mentions a missing native module, rebuild the dev client.
U6. Hizb label: DB hizb_no is 1..60 and the header prints it as "الحزب N" (Arabic-Indic). Printed Pakistani Mushafs usually mark quarter/half/hizb of a juz ("ربع/نصف/ثلاثة أرباع/الحزب" with 8 hizb-quarter marks per juz); whether the 1..60 label is what the user expects is unknown.
U7. Tanzil `simple-clean`: the session called it diacritic-stripped Egyptian-style; the original plan called it "subcontinent variant". Which is true was not checked against the file.
U8. Licences: Tanzil CC-BY-3.0 (attribution required in the app About screen - not built); Kanzul Iman PD; Maududi "free non-commercial digital distribution"; Saheeh International "free non-commercial with attribution" - both of the latter two sit uneasily with a public store release and were not reviewed [UNCERTAIN]. Amiri Quran / Scheherazade are SIL OFL 1.1. KFGQPC licence gray area (ADR-0009).
U9. ADR-0003's planned day-1 spike (FTS5 availability, iOS/Android device + emulator) was not actually performed; FTS5 works in the Node build and was verified there only. Runtime FTS5 via op-sqlite on device is unverified; no search UI calls it yet.
U10. Runtime DB design for user data: user tables live in the same bundled DB file that is copied to documentDirectory on first launch; behaviour on app update (new bundled DB vs existing user data) is undesigned [plan QA row "app-update migration"].
U11. Contents of the user's reference screenshot and design bundle ornaments: unknown beyond descriptions. The bundle's own cartouche art was never extracted into the repo.
U12. The plan's token values vs the repo's token values differ (see CODE_REFERENCE A); intentional or not is unknown.
U13. Several user messages in the transcript were truncated in the condensed file (e.g. the ExitPlanMode rejection message after "HAVE YOU CONSIDERED HOW CAN WE", and the backend-roadmap answer). The raw jsonl has full text.
U14. The condensed transcript's tool results are truncated, so exact outputs of some commands (e.g. subagent final file lists) are not available; the raw jsonl and ~/.claude/projects/-Users-badru-siddique-magento-learning-noor/331b5641-.../subagents/*.jsonl hold them.
U15. State of dependabot PRs #26, #28 (appeared during the session) is unknown; open ones today are #36 and #40.
U16. Whether `git branch -a` stale remote-tracking refs on the old machine matter: remote has only main, feat/phase-1c-2beta-visual-chrome, release-please branch, feat/icon-and-theme-from-logo, 2 dependabot branches (via ls-remote).
U17. EAS: whether more than one EAS build exists / whether the APK download link is still valid is unknown (not logged in on the verifying machine; `eas` CLI not installed globally).

## Risks (R)
R1. Quality bar vs reality: user wants "brutal and ruthless" QA and release quality; the build is alpha, with no automated tests at all (jest passes only because of --passWithNoTests) and CI that does not gate on the data pipeline.
R2. Pager vs bottom-sheet gesture conflict on Android (plan risk #4) - untested because the drawer does not exist.
R3. Performance: 5 pages mounted with SVG-heavy chrome + `<Text>` lines on a 2 GB device; 60fps never measured.
R4. Supply chain: pnpm audit shows 14 transitive advisories (xmldom via @expo/plist, 134 paths) that cannot be patched without forking Expo.
R5. Solo-maintainer scope (plan: 14-16 weeks at 12-16 h/week); user's profile (memory notes: needs visible wins and lean scope) - favour small PRs that change what he sees on his phone.
R6. Subagent reliability: one agent died on a content filter (Phase 0 scaffold), one stalled 600 s (Phase 1c). Keep tasks small; verify agent claims in the repo.
R7. Release-please quirks: draft releases, no CI on bot PRs, `release-please` PR #25 BLOCKED with no checks until close/reopen.
R8. The harness blocked: repo Actions-permission changes and admin-bypass pushes. Anything touching repo settings/secrets needs explicit user approval or the user doing it.
