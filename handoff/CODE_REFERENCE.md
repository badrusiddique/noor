# CODE_REFERENCE - Noor

Key code, specs, prompts and schemas. Code that exists in the repo is excerpted or pointed to by path (authoritative = repo at feat/phase-1c-2beta-visual-chrome @ 94931cb). Specs that were only discussed are captured as intent. Full recovered plan (Revision 2) is in ~/.cursor/projects/noor/recovered/fetch-this-design-file-composed-willow.R2.md (45 KB); section numbers below refer to it.

---

## A. User's original brief (verbatim essentials, 2026-05-01 18:33Z)
Design handoff URL: https://api.anthropic.com/v1/design/h/21btVc9NPNR83PcnjCkA7A?open_file=index.html (bundle: quran/README.md, quran/chats/ one transcript, quran/project/index.html; WebFetch fails >10 MB, use curl in a subagent; README tells coding agents to read the chat transcript first and ask before assuming).
Screens in the prototype: 15-line Indo-Pak Mushaf reader (primary), verse-list Study mode, Surah index, Home with Resume card, Bookmarks/Library, Reading history, Search, Audio, Qibla, Settings, Onboarding; translation drawer with named scholars (Kanzul Iman, Junagarhi, Jalandhari, Saheeh); long-press verse action sheet (bookmark, highlight, copy, share, tafsir, play).
Design tokens given by the user (copy verbatim from design): --bg #f7f3ec (parchment); --mushaf-bg #fdf6e3; --mushaf-ink #2a2018; --ink #1a1f1d; --accent #1f5d52 (deep teal); --gold #b58a2b; --night-bg #0e1311; --night-accent #6dbcae. Type: Fraunces (display), Inter (UI), Arabic mushaf = licensed Indo-Pak font -> fallback Scheherazade New, Arabic study/ornamental = Amiri Quran, Urdu = Noto Nastaliq Urdu.
NOTE: the repo's src/theme/tokens.ts uses DIFFERENT values than the brief (ink #1a1410, primaryTeal #1f6b6b, gold #b48a3a, mushafBg #f5ecd6, nightBg #000000); the scaffold subagent chose them and the logo palette adjusted some. The brief says "tokens to copy verbatim" [UNCERTAIN whether the mismatch was intentional; the design bundle's actual CSS was never re-checked].
Definition of done (MVP): cold launch -> Resume card -> mushaf page <1s; all pages correct 15-line breaks for chosen page map; translation drawer for Kanzul Iman + 1 English; bookmark + 1 highlight colour persist across restart; search finds Arabic root + English + Urdu; works offline after first launch (data + at least one reciter cached); night mode genuinely OLED black; no crash on 5-year-old 2GB Android.
Things to NOT build: ads, rate-us prompts, sister-app promos, default daily push notifications, public streaks, login walls, animated splash, pull-to-refresh on the mushaf.
Design notes from the brief: a11y - screen readers butcher Arabic, use labels with transliteration, test with VoiceOver in Arabic locale; RTL on Android needs supportsRtl and per-screen layout direction; the translation drawer is bottom-anchored (not edge).

## B. Reference photo (not on disk)
The user attached (message at 2026-05-02T14:08Z) a photo/screenshot of a classic Pakistani-style printed 15-line Mushaf page. Only the assistant's description survives: ornate gold double-rule border around the page; decorated surah cartouche (surah name + verse count + ruku count); basmala in an ornamented frame; verse numbers as styled circles; unmistakable IndoPak Naskh script (kashida stretching, specific ka/ya/alif shapes), full tashkeel. Ask the user to resend it; save it outside git (e.g. docs/reference/ if he agrees to commit it, mind copyright).

## C. Layout math (src/features/mushaf/layout.ts - exists)
```ts
const TOP_CHROME = 56, BOTTOM_CHROME = 36, PAGE_PAD = 16, BORDER = 8;
const LINE_HEIGHT_RATIO = 2.05, MIN_FONT_SIZE = 14;
export function computePageMetrics(opts: {screenHeight; topInset; bottomInset; fontSizePref}) {
  const innerH = opts.screenHeight - opts.topInset - opts.bottomInset
    - TOP_CHROME - BOTTOM_CHROME - 2 * (PAGE_PAD + BORDER);
  const safeInnerH = Math.max(innerH, 15 * MIN_FONT_SIZE * LINE_HEIGHT_RATIO);
  const lineHeight = safeInnerH / 15;
  const maxFontSize = Math.max(MIN_FONT_SIZE, Math.floor(lineHeight / LINE_HEIGHT_RATIO));
  const effectiveFontSize = Math.min(opts.fontSizePref, maxFontSize);
  return { lineHeight, effectiveFontSize, innerH: safeInnerH };
}
```
Plan 5.3 line style: writingDirection 'rtl', textAlign 'right', fontFamily <mushafFont>, includeFontPadding false, textAlignVertical 'center'; Text props allowFontScaling={false}, textBreakStrategy="simple", android_hyphenationFrequency="none".
Pager (plan 5.3): `<PagerView initialPage orientation="horizontal" layoutDirection="rtl" offscreenPageLimit={1} onPageSelected=...>` with sliding window [n-2..n+2] re-keyed on currentPage; page cache LRU size 16; prefetch n+-1.
Perf budget (plan 5.7): cold start -> Resume card <1000 ms p95; page turn 16.6 ms p99; single-page query <20 ms p95; FTS5 search <150 ms p95 (<200 ms gate); JS heap <120 MB on 2 GB Android; audio first byte <600 ms; APK <50 MB. DB pre-warm: open synchronously after asset copy, `PRAGMA cache_size = -8000;`, `SELECT 1 FROM verses WHERE id = 1`, then `SELECT * FROM last_read`.

## D. Reader store (src/state/reader.ts - exists)
```ts
export type ViewMode = 'mushaf' | 'study'; export type Script = 'indopak' | 'uthmani';
export type DrawerState = 'closed' | 'peek' | 'expanded';
// state: currentPage(1), viewMode('mushaf'), script('indopak'), fontSizePref(26), drawerState('closed')
// actions: setPage(p) (ignores non-integers and outside 1..604), setFontSizePref(n) (clamp 14..72),
//          toggleScript(), setDrawerState(s)
// persist: name 'noor.reader', storage createJSONStorage(() => mmkvStorage), version 1,
//          partialize -> currentPage, viewMode, script, fontSizePref (drawerState excluded)
```
Planned slices (plan 5.2, not built): useBookmarksStore, useHighlightsStore, useNotesStore, useHistoryStore (ring buffer, last 50), useAudioStore (reciterId, playbackRate, repeatMode, repeatN persisted), useSettingsStore (all fields + uiLocale), useSearchStore (recentQueries). Rule: SQLite owns persisted user data; Zustand is UI cache with optimistic writes; history writes debounced 2 s.

## E. Page DTO and query (src/data/queries/page.ts - exists)
```ts
export type LineSpan = { verseId: string /* "2:255" */; surahNo: number; ayahNo: number; text: string };
export type SurahHeader = { surahNo; nameAr; nameTranslit; revelationPlace: 'makkah'|'madinah'; ayahCount; rukuCount };
export type PageLine = { lineNo: number; spans: LineSpan[]; surahHeader?: SurahHeader; basmalaHeader?: boolean };
export type PageDTO = { pageNo; juzNo; hizbNo; surahStartsOnPage: number[]; rukusOnPage: number[]; lines: PageLine[] };
// getPage(pageNo): 1) SELECT id, surah_no, ayah_no, page_no, line_no, juz_no, hizb_no, text_uthmani FROM verses WHERE page_no=? ORDER BY id
//  2) page row (juz, hizb, surah_starts_on_page JSON, rukus_on_page JSON)
//  3) surahs with first ayah on page: SELECT s.number, s.name_ar, s.name_translit, s.revelation_place, s.ayah_count,
//       COUNT(DISTINCT v.ruku_no) AS ruku_count FROM surahs s LEFT JOIN verses v ON v.surah_no = s.number WHERE s.number IN (...) GROUP BY s.number
// basmalaHeader = true for surahs other than 1 (basmala is verse 1) and 9 (no basmala)
```
Known defect: line_no is sequential per page, so lines are one verse each. On main the SELECT uses text_indopak.

## F. Schema highlights (db/schema.sql - exists; PRAGMA user_version = 1)
Static: surahs(number, name_ar, name_en, name_translit, revelation_place IN makkah/madinah, ayah_count, juz_start, page_start); verses(id, surah_no, ayah_no, page_no, line_no, juz_no, hizb_no, ruku_no, manzil_no, sajdah_flag, text_uthmani, text_indopak, transliteration, UNIQUE(surah_no, ayah_no)) with indexes (page_no,line_no), juz_no, (surah_no,ayah_no), ruku_no; words(verse_id, position, text, transliteration) WITHOUT ROWID; pages(page_no, juz_no, hizb_no, surah_starts_on_page TEXT JSON, rukus_on_page TEXT JSON). Translations: translations(id, code UNIQUE, scholar_name, scholar_name_ar, language, license_note), verse_translations(verse_id, translation_id, text) WITHOUT ROWID. FTS: verses_fts(text_uthmani, text_indopak, transliteration; content='verses', unicode61 remove_diacritics 2) + triggers verses_ai/verses_ad/verses_au; verse_translations_fts(text; content='verse_translations') populated explicitly. User data (all with sync_id TEXT UNIQUE): bookmark_collections, bookmarks(verse_id, collection_id, color default 'default', note), highlights(verse_id, color), notes(verse_id, body), history(page_no, surah_no, ayah_no, opened_at, duration_seconds), last_read (singleton id=1, seeded 1:1 page 1), settings(key,value). Audio: recitations(id, code, reciter_name, reciter_name_ar, base_urls JSON array, supports_word_timing) seeded with alafasy_64, saadalghamdi_40, abdulbasit_mujawwad_64; audio_cache(verse_id, recitation_id, local_path, file_size, downloaded_at).
Seeded base_urls: alafasy -> https://everyayah.com/data/Alafasy_64kbps/ then https://download.quranicaudio.com/qdc/mishary_al_afasy/murattal/; Al-Ghamdi -> https://everyayah.com/data/Ghamadi_40kbps/ then .../saad_al_ghamdi/murattal/; Abdul Basit Mujawwad -> https://everyayah.com/data/Abdul_Basit_Mujawwad_64kbps/ then .../abdul_basit/mujawwad/. URL pattern `<base><surah3><ayah3>.mp3` (e.g. 001001.mp3).
Multi-CDN resolver (plan 5.6, intent): for each base_url, HEAD with 1500 ms timeout; first OK wins; else throw 'all-cdns-unreachable'; cached local file wins first.

## G. Data pipeline contracts
- `pnpm db:build` (tsx scripts/build-db.ts): outputs assets/db/quran.db + data/manifest.json (MERGE-owned: build-db owns outputs.db, sources, notes; fetch-fonts owns outputs.fonts; bundle-audio owns outputs.audio; render-assert owns outputs.render_assert). Counts asserted: 6236 verses, max page 604, juz 30, hizb 60, ruku 558, surahs 114.
- Source URLs (data/sources.json): Tanzil uthmani `https://tanzil.net/pub/download/index.php?quranType=uthmani&outType=txt-2&zipped=no`; simple-clean same with quranType=simple-clean; chapters `https://api.quran.com/api/v4/chapters?language=en`; per-verse `https://api.quran.com/api/v4/verses/by_chapter/{N}?per_page=300&fields=page_number,juz_number,hizb_number,ruku_number,manzil_number,sajdah_number,verse_key`; translations `https://tanzil.net/trans/ur.kanzuliman`, `.../ur.maududi`, `.../en.sahih`, transliteration `.../en.transliteration`.
- verify-db (scripts/verify-db.ts `check(label, ok, detail)`; 19 assertions per the last agent run, all PASS + 2 WARN): PRAGMA user_version == 1; verses == 6236; MAX(page_no) 604, MAX(juz_no) 30, MAX(hizb_no) 60; surahs == 114; (a translations-count check, EXPECTED_TRANSLATIONS 3); verse_translations >= 18,500; Q1:1 text_uthmani starts with the basmala; FTS5 search for الحمد returns >= 1 row including (1, 2); DB size < 35,000,000 bytes; manifest exists and DB sha256 matches; FTS5 transliteration search 'alhamdu' returns Q1:2; Scheherazade New bundled and sha matches manifest; KFGQPC status recorded (warn when unavailable); audio bundle present and each file matches manifest sha256 (7 verses); render-assert outcome recorded (warn when skipped). The exact list of 19 was not re-counted on disk; the ruku total 558 is asserted in build-db (per plan) not necessarily in verify-db [UNCERTAIN].
- Transliteration cleanup: `stripTanzilTransliterationMarkup()` strips `<u>`, `<b>` tags.
- Font fetch rule: `looksLikeFont(buf)` accepts magic 0x00010000, 'true', 'OTTO'. Amiri Quran URL discovered via `curl "https://fonts.googleapis.com/css2?family=Amiri+Quran"` -> `https://fonts.gstatic.com/s/amiriquran/v19/_Xmo-Hk0rD6DbUL4_vH8Zq5t.ttf` (version in path may change; re-discover the same way).
- render-assert contract (intent): render every page off-screen at 390x844, bundled font, detect wraps, compare with page map, update `verses.line_no`; manifest `outputs.render_assert.status` in {skipped-no-kfgqpc, pending-renderer, ...}.

## H. Config excerpts that matter
app/_layout.tsx (PR34):
```tsx
const [fontsLoaded, fontError] = useFonts({
  AmiriQuran: require('../assets/fonts/AmiriQuran.ttf'),
  ScheherazadeNew: require('../assets/fonts/ScheherazadeNew-Regular.ttf'),
});
const ready = i18nReady && (fontsLoaded || fontError !== null);
```
Adding KFGQPC later: put `KFGQPC-IndopakNaskh: require('../assets/fonts/KFGQPC-IndoPak.ttf')` in that object and set `mushafFont = typography.kfgqpcIndoPak` in src/theme/tokens.ts.
tokens (src/theme/tokens.ts): colors parchment #f7f3ec, parchmentDeep #efe7d8, ink #1a1410, inkSecondary #5a5147, border #d4c8b4, primaryTeal #1f6b6b, gold #b48a3a, goldLight #d4a85a, mushafBg #f5ecd6, mushafInk #1a1410, brandNavy #131f2a, brandNavyDeep #0a1525, nightBg #000000, nightSurface #131f2a, nightInk #e8e3d8, nightAccent #3aa39a; spacing xxs2 xs4 sm8 md12 lg16 xl24 xxl32 xxxl48; fontSize caption11 small13 body15 bodyLarge17 title20 display28 hero40; typography names Inter, Fraunces, KFGQPC-IndopakNaskh, AmiriQuran, ScheherazadeNew, NotoNastaliqUrdu; `export const mushafFont = typography.amiriQuran`.
Branch protection payload (PUT /repos/badrusiddique/noor/branches/main/protection, JSON via stdin): {"required_status_checks":{"strict":true,"contexts":["Verify"]},"enforce_admins":false,"required_pull_request_reviews":null,"required_linear_history":true,"allow_force_pushes":false,"allow_deletions":false,"restrictions":null}.
Dependabot rule: `ignore: [{dependency-name: '*', update-types: ['version-update:semver-major']}]` + groups production-minor-patch, dev-minor-patch (npm), actions-minor-patch; schedule weekly Monday 06:00 Asia/Kolkata; PR limits 5/3.
release-please: .github/release-please-config.json (node, include-v-in-tag, bump-minor-pre-major, draft true) + manifest .github/.release-please-manifest.json ("." : "0.3.0"). Publish: `gh release edit vX.Y.Z --draft=false --target main`.
EAS: projectId a57d0dd9-ca31-4d18-af11-ce5389a6274d (public id), owner badrusiddique; android package/iOS bundle id `app.noor.quran`; scheme `noor`.
Supply chain: `npx --yes @cyclonedx/cdxgen@^11 -t pnpm -o sbom.json` (FETCH_LICENSE=true); license-checker `--failOn "GPL-2.0;GPL-3.0;AGPL-3.0;AGPL-1.0"`.

## I. Visual chrome spec as implemented in PR #34 (geometry)
- PageBorder: Svg width x height of the page; outer Rect inset o=3 stroke gold 1.5; inner Rect inset i=8 stroke 0.75; 4 corner tick pairs length 18 in `rgba(180,138,58,0.4)` (night: `rgba(212,168,90,0.4)`, gold = goldLight in night).
- Cartouche: container width = min(pageWidth - 2*24, 340), height = band*1.8; outer rect inset 2 (stroke 1.5, rx 3), inner rect inset 6 (stroke 0.75, rx 2); mid-top/bottom notches width 20 and mid-left/right notches (stroke 2); circles r=3 at 20% and 80% width; content: row (ruku count + "ع" | Makkiyah/Madaniyah label | "آيات" + verse count, Arabic-Indic digits), name `سُورَة {nameAr}` (fontSize title+2), transliteration below. Label strings مَكِّيَّة / مَدَنِيَّة.
- BasmalaCartouche: ellipse rx = 0.38 width, ry = 0.42 height + inner ellipse (-4, opacity 0.5) + flanking dashes 14 px; text fontSize floor(height*0.38) with the full-diacritic string `بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ`.
- PageHeader: left "الجُزْء {juz}  الحِزْب {hizb}" in gold, right surah name; 1 px gold divider. PageFooter: divider + page number (Arabic-Indic) between two 20 px dashes.
Intended (NOT done): ornate corner art, vertical margin scrollwork (PageOrnament.tsx), lozenge cartouche path, ruku-mark circle with ع in the right margin, verse-end circles / U+06DD markers.

## J. Intended-but-unbuilt specs worth keeping (from plan R2)
- Verse sheet actions: Bookmark, Highlight (colour picker), Note, Copy text, Share text + deep link `noor://reader/<page>?v=<surah>:<ayah>`, Tafsir link-out, Play.
- Observability: default local crash log JSON at `${documentDirectory}crashes/<ts>.json`; Settings "Send Diagnostics" composes an email; Sentry `enabled: settings.crashReportsEnabled === true` (default false), tracesSampleRate 0, `beforeSend: redactVerseRefs`, `beforeBreadcrumb: redactKeys`, never `Sentry.setUser`.
- QA categories (plan 7): functional, performance, accessibility (VoiceOver/TalkBack, reduced motion, contrast AA, axe-core), resilience (force-quit, airplane, low storage/memory, update migration, backup/restore, permission denial), privacy (Charles: only everyayah/quranicaudio/Sentry-if-opted; logcat has no verse text; no analytics SDKs), security (SSL pinning, deep-link validation, audio cache integrity). Device matrix: iPhone SE 2020, iPhone 15, Pixel 4a (2GB floor), Pixel 8, Samsung A-series, iPad mini; OS iOS 16-18, Android 10/12/14/15.
- Risk register (plan 9) top items: (1) Tanzil text not glyph-aligned to KFGQPC -> render-and-assert; fallback QCF glyph-coded text from quran/quran.com-images; (2) FTS5 in expo-sqlite uncertain -> op-sqlite; (3) KFGQPC licence gray area -> Plan B; (4) pager vs bottom-sheet gesture deadlock; (5) solo-dev burnout / Phase 2 overrun; (6) single CDN dependency.
- Phase roadmap table: see recovered plan section 3 and README "14-Week Phased Roadmap" (tags planned v0.1.0-bootstrap ... v1.0.0; actual tags are release-please v0.2.0, v0.3.0).

## K. The unrun "Phase 1c + 2 beta" subagent brief (intent, captured verbatim in substance)
This is the scope the user's feedback asked for; the agent that received it stalled and wrote nothing. Reuse as the work breakdown (split it into 5-6 small agents). Original text follows.

You are implementing **Phase 1c + Phase 2 beta** for Noor - the IndoPak text + font + visual fidelity work that takes the Mushaf reader from "alpha placeholder" to "release-quality." Working dir: `/Users/badru.siddique/magento/learning/noor/`. Current main is at `6369653` (Phase 2 alpha + dev-client config + SDK 52 alignment).

The user is rendering Phase 2 alpha on a real Android device via the EAS dev client. Their feedback: the visual style is way off versus what they want. They sent a reference screenshot of a Pakistani-style printed Mushaf (15-line layout, ornate gold double-rule border, surah cartouche with surah name + verse count + ruku count, basmala in ornamented frame, verse numbers in styled circles, classic IndoPak Naskh script). Their core requirements:

1. **Match the IndoPak Naskh look** - not Scheherazade, not Egyptian Naskh. The Pakistani 15-line Mushaf style (Tajul Quran / Saudi Mushaf for Pakistan).
2. **Arabic text accuracy is non-negotiable** - every single word matters. They want verification that what's rendered matches an authoritative reference.
3. **Get to something release-able**.

## Read first

1. `/Users/badru.siddique/.claude/plans/fetch-this-design-file-composed-willow.md` - focus on §4 Data Layer, §5.3 Mushaf rendering, §9 Risk #1 (Tanzil + KFGQPC alignment).
2. `/Users/badru.siddique/magento/learning/noor/db/schema.sql`
3. `/Users/badru.siddique/magento/learning/noor/scripts/build-db.ts`
4. `/Users/badru.siddique/magento/learning/noor/scripts/verify-db.ts`
5. `/Users/badru.siddique/magento/learning/noor/scripts/fetch-fonts.ts`
6. `/Users/badru.siddique/magento/learning/noor/data/sources.json`
7. `/Users/badru.siddique/magento/learning/noor/data/manifest.json`
8. `/Users/badru.siddique/magento/learning/noor/src/features/mushaf/MushafLine.tsx`
9. `/Users/badru.siddique/magento/learning/noor/src/features/mushaf/Cartouche.tsx`
10. `/Users/badru.siddique/magento/learning/noor/src/features/mushaf/MushafPage.tsx`
11. `/Users/badru.siddique/magento/learning/noor/docs/decisions/0009-kfgqpc-indopak-with-scheherazade-fallback.md`

## Scope (in priority order)

### A. Source paired IndoPak font + text - the foundation

The previous Phase 1b agent searched ~15 mirrors and concluded KFGQPC IndoPak Naskh is unfetchable. It's worth ONE more sweep, with these specific paths that I have higher confidence in:

- **`https://github.com/quran/quran.com-images/tree/master/fonts`** - directory listing (note: previous agent tried specific filenames; try the directory + recursive `git clone --depth 1` if it works)
- **`https://github.com/Quranic-Code-Project/quran-fonts`** (look for IndoPak variants)
- **`https://github.com/zekat/QCF-fonts`** (Quran Complex Foundation mirror)
- **`https://github.com/quran/quran.com-frontend-pwa/tree/main/src/fonts`**
- **`https://github.com/0xrushi/quran-data/tree/main/fonts`**
- The **Quran.com API** at `https://api.quran.com/api/v4/resources/recitations` exposes mushaf IDs; mushaf_id 2 = IndoPak. Quran.com's frontend uses it. Their CDN serves the matching font per page.
- **PakData.com** - `pakdata.com/fonts` may host PDMS Saleem.

If KFGQPC IndoPak still cannot be found, try these alternatives in order:

- **PDMS Saleem QuranFont** - search `pdms-fonts`, `pdms-saleem-quran` GitHub topics. Sometimes mirrored.
- **Mehr Nastaliq** (commercial but has free trials)
- **`quran.com`'s glyph-coded approach** - instead of a Unicode Arabic font, use Quran.com's per-page rendered font where each page has its own Private Use Area glyphs. Their `mushaf_id=2` (IndoPak) data is paired to a font they host. Repo: `quran/quran.com-images` or similar. This is what the actual Quran.com app uses for IndoPak mode.
- **AlQalam Taj** (commercial; do NOT pirate; document if blocked)
- **As a last fallback**: keep Scheherazade but document that a real IndoPak font requires licensing.

For text orthography (paired with the chosen font):
- **If we get glyph-coded Quran.com font**: use their `text_imlaei_glyphs` (or whichever the IndoPak font expects) from `https://api.quran.com/api/v4/verses/by_chapter/{N}?mushaf=2&fields=text_imlaei_simple,text_imlaei`. The font + text are designed together.
- **If we get a Unicode IndoPak font (KFGQPC, PDMS, etc.)**: source IndoPak Unicode text from `https://api.quran.com/api/v4/verses/by_chapter/{N}?mushaf=2&fields=text_imlaei` (their indo-pak Unicode rendering). Or stay on Tanzil's `quran-simple.txt` if it actually IS subcontinent (verify - previous agent claimed simple-clean is diacritic-stripped Egyptian).

Document your choice in an updated `docs/decisions/0009-...` ADR. **Be brutally honest** about what's available vs paid vs missing.

### B. Update the build pipeline

- `scripts/build-db.ts`: re-fetch the IndoPak text source. Replace `text_indopak` (currently simple-clean placeholder) with the real IndoPak orthography.
- `scripts/fetch-fonts.ts`: if a real IndoPak font is sourced, fetch + verify + bundle it. Update `outputs.fonts` in manifest.
- Bump DB schema version (`PRAGMA user_version = 2`) and add a migration note.

### C. Verify text accuracy - the user's headline requirement

This is the most important part. Implement `scripts/verify-text-integrity.ts`:

- Compute SHA-256 per verse for `text_uthmani` and `text_indopak`.
- Compare against TWO independent published references (cross-check):
  - **Reference 1**: Tanzil's `quran-uthmani.txt` SHA - already pinned in manifest.
  - **Reference 2**: Quran.com API `verses/by_chapter/{N}?fields=text_uthmani`. Hash each verse, compare verse-by-verse.
- Flag any divergence loudly. Build fails on any mismatch.
- For IndoPak text, hash against Quran.com's IndoPak source as well.
- Output a `data/text-integrity.json` report: per-verse hashes from both sources, total match rate.

This is the **release-readiness gate**. If text-integrity is <100%, we are NOT release-ready.

Add as `pnpm db:verify-text` and as a step in `pnpm db:build`.

### D. Render-and-assert the 15-line invariant - finally implement it

`scripts/render-assert.ts` is currently a stub. Time to wire it up:

- Install `@napi-rs/canvas` (~50–80 MB native binary - acceptable, dev-only).
- Render every page off-screen at 390x844 px (iPhone 11 viewport).
- Use the bundled IndoPak font.
- Detect line-break positions (where text wraps) and compare against the page-map data we have.
- **Update `verses.line_no`** in the DB to reflect what the renderer actually produces.
- Tolerance: ±2 px on line-end positions.
- Build fails on >5 page mismatches (lenient initially because line-break fidelity depends on the font being exactly right).

If `@napi-rs/canvas` install is hostile (M1/Apple Silicon arch issues), document and fall back to skipping render-assert for this PR - but DO populate `line_no` from a different source (e.g., Quran.com's `text_indopak` API which embeds line markers). Better than the sequential 1..N placeholder.

### E. Visual fidelity - match the Pakistani-style printed Mushaf

Read carefully:
- Reference image shows: ornate gold double-rule border around the entire page; corners with floral/geometric ornaments; vertical decorative elements on left/right margins (small scrollwork); surah header cartouche bottom of page (when surah ends mid-page - surah name + verse count + ruku count); basmala cartouche with diamond/lozenge shape; verse numbers as styled circles (gold or black depending on theme).

Update these components:
- `src/features/mushaf/MushafPage.tsx`: add `<PageBorder>` SVG (gold double-rule, 4px outer + 1px inner with 8px gap, corner ornaments). Re-target the `_layout.tsx` to use the brand parchment.
- `src/features/mushaf/Cartouche.tsx`: replace the placeholder rectangle with a proper SVG path - diamond/octagon outline, surah name in larger font, verse count + ruku count in subscript, ayah-marker pattern at top.
- `src/features/mushaf/BasmalaCartouche.tsx`: lozenge frame, basmala centered, kashida-extended.
- `src/features/mushaf/RukuMark.tsx`: gold-bordered circle with `ع` glyph centered.
- New `src/features/mushaf/PageOrnament.tsx`: vertical scrollwork SVG for left/right margins.

For verse-number markers: if the IndoPak font ships with U+06DD (Arabic End of Ayah glyph), we use it inline. Otherwise, render each verse number in a 1.2em circle with the number inside.

### F. Manual QA checklist

Add `docs/QA-PHASE-2-BETA.md` with:
- 15 specific pages to visually compare against the reference (e.g., Al-Fatihah page 1, Al-Baqarah Ayat-ul-Kursi page 41, As-Saffat 446, etc.)
- Per-page: line-break positions match? Cartouche visible where expected? Verse numbers align?
- Text-integrity verification result attached.
- Three-device matrix: Pixel 4a, iPhone SE (if available), modern Android.

## Constraints

- **Branch**: `feat/phase-1c-and-2-beta-indopak` from current main.
- **Multiple logical commits**: one per scope item (font, text, integrity check, render-assert, visual chrome). Conventional grammar.
- **Strict TS** + `noUncheckedIndexedAccess` + `exactOptionalPropertyTypes`.
- **Branch protection on main** requires `Verify` to pass - don't merge, just push and open the PR. Parent agent will handle the merge.
- **No emojis** anywhere.
- **No new dependencies in production app** beyond what's strictly needed. `@napi-rs/canvas` is acceptable as a `devDependency` (build-time only).
- **Verify text accuracy is the paramount item** - if any compromise has to happen, it's on visual chrome (which can land in a follow-up), not on text correctness.
- The user is on a real device watching this build - try to get visible visual progress as fast as possible. **Land deliverables in commit order: text accuracy → font → visual chrome.** Don't gate the whole PR on perfection.

## Reporting

Return a focused report (~800–1500 words):
- A/B/C/D/E/F: did each land or fall back to next-best? What's the artifact?
- The exact font you ended up with (filename, sha256, license, fallback path).
- The exact IndoPak text source.
- Text-integrity verification result: did 6,236 verses match across two reference sources? Any divergences?
- Final DB size + golden-test count.
- The PR URL.
- Honest assessment: would YOU release this app to users? What's the gap to release?
- Ranked list of what's still needed for release (separate session).