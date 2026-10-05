<!-- Recovered verbatim from raw transcript (Write tool call 2026-05-01T19:12:13Z, jsonl line 99); em-dashes replaced with hyphens. Original path ~/.claude/plans/fetch-this-design-file-composed-willow.md is missing on disk. Note: later edits to plan section 6.4 (distribution table) made by the PR #27 subagent are NOT included. -->
# Noor - Implementation Plan (MVP, v1.0.0)

> **Revision 2** - incorporates expert technical review (Production-Readiness Score raised from 6.5/10 → targeting 9/10) and competitive research vs. Quran.com / Tarteel / Bayyinah / Quranly / Muslim Pro / Greentech.

## Context

You shared a Claude Design handoff bundle (`https://api.anthropic.com/v1/design/h/21btVc9NPNR83PcnjCkA7A`) for **Noor**, a South-Asian-first Quran reading app. The bundle contains a clickable HTML/React prototype with 10 finished screens, design tokens, and a QA-audit board flagging 7 still-open issues. The README explicitly tells coding agents: *read the chat transcripts, then `quran/project/index.html`, then ask before assuming.*

Your goals (verbatim):

- Ship one app for **iOS and Android** from a single JS codebase.
- **Zero hosting cost** - no backend you have to pay for.
- **Phased delivery** using GitHub Releases + a CHANGELOG.
- **Brutal, ruthless manual QA** - quality non-negotiable, every workflow airtight.
- **Production-grade**, **never laggy**, **smooth UX**, matches the design pixel-for-pixel.
- Best practices: coding, testing, deployment, observability.
- **GitHub:** `https://github.com/badrusiddique/noor` (public, your account).

What this plan resolves (locked in clarifying questions + reviews):

| Decision | Locked answer |
|---|---|
| Platform | **Expo + React Native** - single TS codebase ships native to iOS+Android. App runs on-device → **$0 hosting forever**. |
| SDK pinning | **Latest stable Expo SDK + RN at Phase 0 kickoff** (captured in ADR-0010). Don't pre-pin in this plan - it'll be stale by Phase 0. |
| Backend | **No backend in MVP**, schema sync-ready for later. Hard accounting in §13. |
| Arabic font | **Free KFGQPC IndoPak Naskh** bundled, with Scheherazade New fallback if licensing gray-area surfaces. |
| Repo | `github.com/badrusiddique/noor`, public, `release-please` automated CHANGELOG + Releases, conventional commits. |
| Distribution cost | $0 through Phase 8 (Expo Go + EAS internal/preview). $25 one-time at MVP launch (Play Store). $99/yr Apple deferred indefinitely; **Android-first launch**. |

The remainder of this document is the recommended approach only. Alternatives I explored and rejected are recorded as ADRs to write in Phase 0 (`docs/decisions/`).

---

## 1. Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Runtime | Expo SDK | Pinned at Phase 0 kickoff to current stable. Captured in ADR-0010. |
| Framework | React Native | Matches Expo SDK. New architecture (Fabric + TurboModules) on. |
| Language | TypeScript | Strict mode + `noUncheckedIndexedAccess` + `exactOptionalPropertyTypes`. |
| **DB** | **`@op-engineering/op-sqlite` (primary), `expo-sqlite` (fallback)** | **Reversed from R1.** op-sqlite's JSI sync API is faster, FTS5 is always compiled in. ADR-0003 documents the day-1 spike. |
| State | `zustand` v5 | Tiny, slice composition, no provider. |
| KV cache | `react-native-mmkv` v3 | Sync, ~30× AsyncStorage. Backs zustand persist. |
| Routing | `expo-router` v4 | File-based, deep-link friendly. |
| Bottom sheet | `@gorhom/bottom-sheet` v5 | Reanimated v3 native; uncontested in 2026. |
| Page turn | `react-native-pager-view` | Wraps native `ViewPager2` / `UIPageViewController`. RTL + a11y for free. |
| Animation/gesture | `react-native-reanimated` v3 + `react-native-gesture-handler` v2 | Required by sheet + pager. |
| Long lists | `@shopify/flash-list` | Study mode + Search results. |
| SVG | `react-native-svg` | Cartouches, ruku marks, qibla compass. |
| **Audio** | **`react-native-track-player`** (NOT `expo-av`) | **Changed from R1.** Proper lock-screen + MediaSession (Android) + Now Playing (iOS) + CarPlay/Android Auto/Bluetooth remote events. `expo-av` is on Expo's legacy track in 2026. ADR-0008 documents the swap. |
| i18n | `i18n-js` + `expo-localization` | UI strings in `en, ur, hi, bn` keyed locale. v1.0 ships `en + ur`. |
| Crash log | `react-native-exception-handler` (local-only default) + `@sentry/react-native` (opt-in) | Reconciles "no backend" honestly - see §8. |
| Test (unit) | `jest` + `jest-expo` + `@testing-library/react-native` | - |
| Test (E2E) | `maestro` | YAML flows; chosen over Detox (hostile on Expo new arch). |
| Test (a11y) | `@axe-core/react-native` | Jest integration; +Maestro flows with VoiceOver/TalkBack on. |
| Test (visual regression) | `react-native-owl` or `jest-image-snapshot` | Mushaf page snapshots - the 15-line invariant deserves pixel proof. |
| Lint/format | `eslint` v9 flat config + `eslint-config-expo` + `prettier` v3 | - |
| Code quality | `knip` (dead code), `madge --circular`, `size-limit` (5% bundle-growth gate) | Run in CI. |

App data: `assets/quran.db` (~25–30 MB), `assets/fonts/KFGQPC-IndoPak.ttf` (~4 MB), Inter (~300 KB), Scheherazade New fallback (~200 KB). **Bundled audio:** Surah Al-Fatihah Alafasy (~200 KB) - first-run audio works fully offline. All other audio streams from CDN with on-device cache.

---

## 2. Repository Layout

Single-app repo at `https://github.com/badrusiddique/noor`. Working directory: `/Users/badru.siddique/magento/learning/noor` (currently empty).

```
noor/
  apps/mobile/
    app/                              # Expo Router file-based routes
      _layout.tsx                     # root: theme, gesture root, sheet provider, DB bootstrap, font + i18n loading
      (tabs)/_layout.tsx              # bottom tabs: Home, Surahs, Bookmarks, Search, Settings
        home.tsx, surahs.tsx, bookmarks.tsx, search.tsx, settings.tsx
      reader/[page].tsx               # Mushaf mode (1..604)
      reader/study/[surah].tsx        # Study mode
      onboarding/_layout.tsx, index.tsx, [step].tsx
      modals/_layout.tsx              # presentation: 'modal'
        verse-actions.tsx, scholar-picker.tsx, note-editor.tsx, share-sheet.tsx
      history.tsx, audio.tsx, qibla.tsx, +not-found.tsx
    src/
      data/db/{client.ts, bootstrap.ts, migrations/001_init.sql}
      data/queries/{page.ts, surah.ts, translations.ts, bookmarks.ts, highlights.ts, history.ts, search.ts, notes.ts}
      data/types.ts
      state/{reader.ts, bookmarks.ts, highlights.ts, history.ts, audio.ts, settings.ts, search.ts, notes.ts, persist.ts}
      features/
        mushaf/{MushafPager.tsx, MushafPage.tsx, MushafLine.tsx, Cartouche.tsx, BasmalaCartouche.tsx, RukuMark.tsx, PageHeader.tsx, PageFooter.tsx, layout.ts, useMushafPage.ts}
        study/{StudyList.tsx, VerseRow.tsx}
        home/, surahs/, bookmarks/, history/, search/, audio/, qibla/, settings/, onboarding/, share/
      components/{BottomSheet.tsx, IconButton.tsx, BottomNav.tsx, TopBar.tsx, ScreenContainer.tsx, Pressable.tsx}
      theme/{tokens.ts, themes.ts, ThemeProvider.tsx, useTheme.ts}
      i18n/{index.ts, en.json, ur.json, hi.json, bn.json}
      lib/{logger.ts, perf.ts, rtl.ts, hash.ts, assert.ts, crashLog.ts, sslPin.ts}
    assets/
      fonts/{KFGQPC-IndoPak.ttf, Inter-{Regular,Medium,SemiBold}.ttf, Scheherazade-New-Regular.ttf}
      db/quran.db                     # generated by scripts/build-db.ts
      audio/Alafasy/001001..001007.mp3  # bundled Al-Fatihah for offline first-run
    app.config.ts, babel.config.js, metro.config.js, tsconfig.json
  scripts/
    build-db.ts                       # Tanzil + QuranEnc → SQLite + render-and-assert line breaks
    bundle-audio.ts                   # downloads + verifies Al-Fatihah Alafasy, copies into assets
  data/
    sources.json                      # pinned URLs + SHA-256 of upstream sources
    cache/                            # gitignored
    manifest.json                     # written by build-db
  db/
    migrations/                       # forward-only schema bumps post-1.0
    schema.sql                        # canonical reference
  docs/
    decisions/                        # ADRs (one per major choice - Phase 0 deliverables)
    QA-MATRIX.md                      # the brutal QA checklist (§7)
    THIRD_PARTY_NOTICES.md            # Tanzil CC-BY-3.0, KFGQPC, Saheeh International, Sentry, all OSS deps
    KEYSTORE.md                       # Android keystore backup procedure (CRITICAL - lose it = can't update app)
    BACKEND-HONESTY.md                # see §13
  .github/
    workflows/{ci.yml, release.yml, eas-build.yml, eas-submit.yml, e2e.yml, supply-chain.yml}
    dependabot.yml
    release-please-config.json
    PULL_REQUEST_TEMPLATE.md
    ISSUE_TEMPLATE/{bug.yml, feature.yml}
    CODEOWNERS
  .maestro/                           # E2E flows
  .gitleaks.toml                      # secret scanning rules
  README.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, LICENSE, SECURITY.md, CHANGELOG.md
```

---

## 3. Phased Roadmap (14 weeks, solo)

**Pacing assumption:** ~12–16 honest hours/week. Halve durations if full-time. **Hard rule:** Mushaf reader is end-to-end working before Phase 3 starts. No parallel feature work.

| Phase | Weeks | Tag | User-shippable? | Deliverables | Stop-Ship QA Gate |
|---|---|---|---|---|---|
| **0 - Bootstrap** | 1 | `v0.1.0-bootstrap` | **Internal only** | Repo at `github.com/badrusiddique/noor`, Expo TS template, ESLint+Prettier+Jest+Husky, CI green on empty PR, ADRs 0001–0010, supply-chain workflow (Dependabot + OSV + gitleaks + license scan), README, CONTRIBUTING, LICENSE (MIT), SECURITY, KEYSTORE backup doc, PR/Issue templates, CODEOWNERS, i18n scaffolding (`en, ur` empty dictionaries) | Empty-app builds and runs on real iPhone + Android via Expo Go. CI is green. Supply-chain workflow runs clean. |
| **1 - Data pipeline** | 2 | `v0.2.0-data` | **Internal only** | `scripts/build-db.ts` ingests Tanzil + QuranEnc → SQLite + FTS5; KFGQPC font bundled; Al-Fatihah Alafasy audio bundled; checksum + golden tests for pages 1, 300, 604; render-and-assert line-break test passes | DB builds reproducibly (same SHA twice on a clean clone). Golden page text byte-identical. DB size <30 MB. Render-and-assert passes ±1px on all 604 pages. |
| **2 - Mushaf reader v1** | 3–6 | `v0.3.0-mushaf-alpha` | **First user release** (APK) | `react-native-pager-view` horizontal pager; 15-line page renderer; cartouches + ruku marks + ayah-end markers; parchment + OLED-true `#000000` night themes; safe-area aware; basic Settings → font-size slider clamped, theme toggle | Side-by-side vs. printed Mushaf: zero line-break differences on pages 1, 50, 255, 400, 604. Page-turn 60fps p99 on Pixel 4a. Visual-regression tests pass for 5 pages × 2 themes. **If any page reflows, do not tag.** |
| **3 - Navigation + Home + Surah index** | 7 | `v0.4.0-nav` | Yes | Bottom tab nav, Home (Resume card + stub stats), Surah index → jump-to-page, last-read persistence, **Urdu UI strings live alongside English** | Force-quit mid-page, relaunch - opens exactly where left. Toggle UI to Urdu - every visible string translates. Surah index lands on correct page first try. |
| **4 - Verse sheet + bookmarks + highlights + history + notes + share** | 8–9 | `v0.5.0-marks` | Yes | Long-press action sheet (Bookmark, Highlight color picker, Note, **Copy text**, **Share text + deep link** `noor://reader/<page>?v=<surah>:<ayah>`, Tafsir link-out, Play); SQLite-backed persistence; history log; notes editor modal; bookmark_collections table created (UI in v1.1) | 50 bookmarks + 50 highlights + 50 notes + 200 history rows: UI snappy, storage <1.5 MB, all survive kill+relaunch. Share → opens WhatsApp with Arabic + translation + deep link, no rendering corruption. |
| **5 - Translation drawer** | 10 | `v0.6.0-translate` | Yes | `@gorhom/bottom-sheet` drawer (closed / peek 38px / expanded 38%); scholar picker modal; **3 translations: Kanzul Iman + Maududi Tafhim + Saheeh International** | Drawer scroll syncs to current ayah. Switch translation 20× in 30s - no crash, no flicker. Pager-vs-sheet gesture deadlock test passes. |
| **6 - Search** | 11 | `v0.7.0-search` | Yes | FTS5 across Arabic (uthmani + indopak, diacritic-insensitive) + 3 translations + transliteration; recent queries; deep-link to page from result | "alhamd" returns Q1:2 in <200ms p95 on Pixel 4a. "rahman" finds Surah Ar-Rahman as top hit. Diacritic-insensitive Arabic search works. |
| **7 - Audio** | 12–13 | `v0.8.0-audio` | Yes | `react-native-track-player`: streaming with multi-CDN fallback (Everyayah → quranicaudio.com), ayah-level highlight via remote events, LRU offline cache, **3 reciters: Alafasy (default), Saad Al-Ghamdi, Abdul Basit Mujawwad**, **Play to end of page**, **Per-ayah repeat-N**, lock-screen controls, background audio | Sync drift <150ms over a full surah. Airplane-mode mid-ayah → graceful failure. CDN-1 down → CDN-2 takes over transparently. Background audio survives screen lock + Bluetooth headset connection. Lock-screen controls (play/pause/skip) work on iOS + Android. |
| **8a - Settings + Onboarding + polish** | 14a | (intermediate) | - | Theme switcher, font-size sliders (clamped to preserve 15-line invariant on Mushaf), settings privacy controls, onboarding flow, **App Store description privacy bullets**, **Send Diagnostics** button (emails local crash log) | All toggles persist. Onboarding screen 1 = privacy positioning ("no ads, no login, no analytics, no tracking - ever"). |
| **8b - Qibla** | 14b | `v0.9.0-rc` | Yes | Qibla compass, magnetometer permission flow, calibration UI | Qibla within 5° of a known compass app on 3 devices. Permission denial path → graceful "tap to enable" pill. |
| **9 - Hardening + MVP launch** | 15–16 | `v1.0.0` | Yes | Real-device QA matrix sweep, accessibility audit (automated + manual), Sentry crash sweep (RC week's opt-in users), store listing assets, public Release. Play Store internal track upload; APK on GitHub Releases | All Stop-Ship rows green on full device matrix. Zero unresolved Sentry crashes from RC. Lighthouse a11y score ≥95 (where applicable). Play Store data-safety questionnaire reviewed and accurate. |

**Total: 14–16 weeks** (R1's "12 weeks" was optimistic - reviewed Phase 2 needed 4 weeks not 2; tags adjusted accordingly).

**GitHub Release notes template** (every tag at `github.com/badrusiddique/noor/releases`):

```md
## Noor v0.X.0 - <phase name>
### What's new
- <bullet from CHANGELOG>
### Known issues
- <honest list>
### Install
- Android (APK): <link>
- iOS: Expo Go - scan QR at <link>
### QA gate
QA matrix run on: <devices>. Stop-Ship: 0 red, 0 yellow.
### Checksums
- quran.db: sha256:<hash>
- APK:      sha256:<hash>
- SBOM:     <link to attached CycloneDX>
```

---

## 4. Data Layer

### 4.1 Sources (pin SHA-256 in `data/sources.json`)

- **Arabic + page map (primary):** Tanzil `quran-uthmani.xml`, `quran-simple.xml` (subcontinent variant), `quran-data.xml` (page/juz/hizb/sajdah). Public-domain CC-BY-3.0; attribution on About.
- **Translations (3, MVP):**
  - **Kanzul Iman** (Aḥmad Raza Khan, d. 1921, PD) - Tanzil `ur.ahmedraza.xml` / QuranEnc `urdu_raza`. **Default Urdu translation.**
  - **Maududi Tafhim-ul-Quran** (Sayyid Abul A'la Maududi, d. 1979) - QuranEnc `urdu_maududi`. Most cross-sectarian Urdu commentary; widely accepted across Pakistani / Indian / Bangladeshi audiences.
  - **Saheeh International** (English, 1997) - Tanzil `en.sahih.xml`. Al-Muntada Al-Islami permits free non-commercial digital distribution with attribution.
  - **Junagarhi** + **Jalandhari** deferred to v1.1 (rights review needed for Jalandhari; schema room kept).
- **Page-map cross-check (build-time only, not shipped):** `https://api.quran.com/api/v4/verses/by_page/{page}?mushaf=2` to validate Tanzil's line numbers.
- **Font:** KFGQPC IndoPak Naskh, mirror at `github.com/quran/quran.com-frontend-pwa` or `fonts.qurancomplex.gov.sa`.

### 4.2 Schema (canonical, in `db/schema.sql`)

Five logical groups:

1. **Static corpus (read-only at runtime, baked into bundled DB):** `surahs`, `verses` (`text_uthmani`, `text_indopak`, `page_no`, `line_no`, juz/hizb/ruku, sajdah_flag, **transliteration**), `words` (for future word-tap; populated even though MVP doesn't use them - avoids migration), `pages`.
2. **Translations (read-only):** `translations`, `verse_translations`.
3. **Search:** `verses_fts` (uthmani + indopak + transliteration, `unicode61 remove_diacritics 2`) and `verse_translations_fts` (FTS5 virtual tables, with INSERT/UPDATE/DELETE triggers from base tables).
4. **User data (read/write at runtime):** `bookmarks`, **`bookmark_collections`** (NEW - UI deferred to v1.1, schema lands now to avoid future migration), `highlights`, `notes`, `history`, `last_read` (singleton `CHECK(id=1)`), `settings` (KV), `recitations` (seeded), `audio_cache`.
5. **Sync-ready columns:** every user-mutable row has `sync_id TEXT UNIQUE` (lazily generated UUID v4 on first sync). **The single most important schema decision** - bolts on Supabase / CRDT post-MVP without `ALTER TABLE`.

`recitations` row gets `base_urls TEXT NOT NULL` (JSON-encoded ordered string array, e.g. `'["https://everyayah.com/data/Alafasy_64kbps/", "https://download.quranicaudio.com/qdc/mishary_al_afasy/murattal/"]'`) - multi-CDN fallback at runtime.

WAL mode at runtime (`PRAGMA journal_mode = WAL`) - crash-safe atomic writes. Indexes on `(verse_id)`, `(updated_at)`, `(page_no, line_no)`, `(juz_no)`, `(opened_at DESC)`.

### 4.3 Build pipeline (`scripts/build-db.ts`)

Pure dev-dependency. CI runs on every PR; output checksum-verified.

1. Read pinned URLs + SHAs from `data/sources.json`.
2. Download with content-addressed cache to `data/cache/<sha>.xml` (skip on cache hit).
3. Parse Tanzil with `xml2js`; fetch QuranEnc via `node-fetch`.
4. `better-sqlite3` writer: schema, bulk-insert in one transaction (~6,236 verses + ~77,430 words + ~18,700 translation rows × 3 + transliteration).
5. Validate ayah counts (total = 6,236; 30 juz / 60 hizb / 558 ruku); Al-Fatihah Basmala = ayah 1; At-Tawbah has no Basmala. **Build fails on any mismatch.**
6. `PRAGMA journal_mode = DELETE; VACUUM; ANALYZE;`.
7. **Render-and-assert:** open KFGQPC font in node-skia (or skia-canvas), render every page off-screen, assert line-break positions match Tanzil's `<line>` markers within ±1px. **Build fails on any divergence** - this is the #1 fidelity bug. Fallback: switch to QCF glyph-coded text from `quran/quran.com-images`.
8. Write `data/manifest.json` with all source URLs + SHAs + output SHAs + sizes.

### 4.4 Audio (multi-CDN)

URL pattern: `<base_url><surah_3digit><ayah_3digit>.mp3`.

MVP reciters seeded into `recitations`:

| code | Reciter | base_urls (ordered fallback) | word_timing |
|---|---|---|---|
| `alafasy_64` | Mishary Rashid Alafasy (default) | `everyayah.com/data/Alafasy_64kbps/`, `download.quranicaudio.com/qdc/mishary_al_afasy/murattal/` | Yes (Quran.com API v4 - earmarked for v2 word-level highlight) |
| `saadalghamdi_64` | Saad Al-Ghamdi (Pakistani household favorite) | `everyayah.com/data/Ghamadi_40kbps/`, `download.quranicaudio.com/qdc/saad_al_ghamdi/murattal/` | Partial |
| `abdulbasit_mujawwad_64` | Abdul Basit Abdul Samad (Mujawwad) | `everyayah.com/data/Abdul_Basit_Mujawwad_64kbps/`, `download.quranicaudio.com/qdc/abdul_basit/mujawwad/` | No |

(**Husary dropped** from MVP - Saad Al-Ghamdi has higher fit for the South Asian audience per competitive research.)

Bundled offline-by-default: Surah Al-Fatihah Alafasy (~200 KB at 64kbps × 7 ayahs) ships in `assets/audio/`. All other audio streams + caches on demand. `audio_cache` LRU evicts to a configurable cap (default 500 MB) on app foreground.

---

## 5. App Architecture

### 5.1 Navigation - Expo Router v4

Translation drawer is **not** a route - it's a `BottomSheetModal` mounted inside reader screens. Verse-action sheet, scholar picker, note editor, share sheet **are** modal routes (`app/modals/...`) - deep-linkable, back-button-friendly.

### 5.2 State (Zustand) - SQLite is the source of truth

Strict rule: **SQLite owns persisted user data.** Zustand stores are UI caches with optimistic updates. Reads hydrate from SQL; writes go to SQL first (or optimistically to cache, then SQL with rollback). Pure-UI ephemeral state (current page, drawer position, search query) lives only in Zustand.

| Slice | Persist (MMKV) | Hydrates from SQLite | Writes to SQLite |
|---|---|---|---|
| `useReaderStore` | `currentPage, currentVerseId, viewMode, script, activeTranslationId` | no (`useMushafPage` hits SQLite) | history queue (debounced 2s) |
| `useBookmarksStore` | none | yes (on app start) | every mutation, optimistic |
| `useHighlightsStore` | none | yes | every mutation, optimistic |
| `useNotesStore` | none | yes | on save |
| `useHistoryStore` | none (ring buffer) | yes (last 50) | append on page open |
| `useAudioStore` | `reciterId, playbackRate, repeatMode, repeatN` | `audio_cache` for `localUri` | `audio_cache` after download |
| `useSettingsStore` | **all fields** + `uiLocale` | n/a | n/a |
| `useSearchStore` | `recentQueries[]` | none (FTS5 on demand) | none |

### 5.3 Mushaf rendering - the linchpin

Component tree per page:

```
<MushafPage page>
  <PageBorder>                       /* SVG double-ruled gold frame */
    <PageHeader surahName juzNumber />
    {block.startsSurah && <Cartouche surah={block.surah} />}
    {block.hasBasmala && <BasmalaCartouche />}
    {block.lines.map(line => <MushafLine line={line} />)}
    {ruku && <RukuMark side={ruku.side} top={ruku.top} />}
    <PageFooter pageNumber />
  </PageBorder>
</MushafPage>
```

**Line rendering:** native `<Text>` (RTL-anchored) with embedded `<Text>` spans per verse for long-press. The raw line string from SQLite already contains the canonical ayah-end glyph (U+06DD with verse number) inline. Native CoreText (iOS) and HarfBuzz-backed TextView (Android) shape KFGQPC correctly - no custom glyph layout.

```ts
const lineStyle = {
  writingDirection: 'rtl',
  textAlign: 'right',
  fontFamily: 'KFGQPC-IndopakNaskh',
  includeFontPadding: false,   // Android: critical
  textAlignVertical: 'center',
};
```

**Line-height math (15-line invariant - sacred):**

```ts
function computePageMetrics(opts) {
  const TOP_CHROME = 56, BOTTOM_CHROME = 36, PAGE_PAD = 16, BORDER = 8;
  const innerH = opts.screenHeight - opts.topInset - opts.bottomInset
               - TOP_CHROME - BOTTOM_CHROME - 2 * (PAGE_PAD + BORDER);
  const lineHeight = innerH / 15;
  const maxFontSize = Math.floor(lineHeight / 2.05);
  const effectiveFontSize = Math.min(opts.fontSize, maxFontSize);
  return { lineHeight, effectiveFontSize, innerH };
}
```

Font-size slider clamped to `[18, maxFontSize]`. **No reflow ever in Mushaf mode** - reflow breaks page numbers, juz markers, hafiz muscle memory. Reflowing belongs in Study mode. **ADR-0004** records this; non-negotiable.

**Page turn: `react-native-pager-view`** (wraps Android `ViewPager2`, iOS `UIPageViewController`):

```tsx
<PagerView
  initialPage={initialIndex}
  orientation="horizontal"
  layoutDirection="rtl"          // page 1 is rightmost
  offscreenPageLimit={1}
  onPageSelected={e => setPage(e.nativeEvent.position + 1)}
>
  {windowedPages.map(p => <MushafPage key={p} page={p} />)}
</PagerView>
```

Sliding window of 5 pages `[n-2..n+2]`, re-keyed on `currentPage`. `MushafPage` wrapped in `React.memo`, reads from LRU page cache (size 16). SQLite hit only on cache miss. Prefetch `n±1` fire-and-forget on `setPage`. Frame budget: 5–10ms parse + 4–6ms layout + ≤8ms paint = 16.6ms.

### 5.4 Translation drawer - `@gorhom/bottom-sheet` v5

Same as R1 - three states (closed / peek 38px / expanded 38%), `BottomSheetFlatList`, sticky credit footer with "Change" → opens scholar-picker modal route (not a sheet, the list is too long).

### 5.5 RTL strategy

**Chrome stays LTR; Arabic content is RTL per-component. Never call `I18nManager.forceRTL(true)`.**

`lib/rtl.ts` exports `arabic` / `urdu` / `ltr` style fragments. The `MushafPager` is the only place that touches `layoutDirection="rtl"`, scoped. Numbers in chrome stay Latin by default; Arabic-Indic numerals are a Settings toggle. **UI locale (en/ur/hi/bn) is independent of content RTL** - Urdu UI = Urdu strings, but the chrome layout (back button, tabs) stays LTR-positioned.

### 5.6 Audio architecture (track-player)

`react-native-track-player` runs as a foreground service on Android and integrates with `MPNowPlayingInfoCenter` on iOS. Single playback queue; ayah = track. Highlight sync via `Event.PlaybackQueueEnded` and `Event.PlaybackTrackChanged`. Lock-screen controls (play/pause/skip/seek) wired automatically. CarPlay + Android Auto + Bluetooth headset remote events handled.

**Multi-CDN fallback:**
```ts
async function resolveTrackUrl(verseId: string, reciter: Recitation): Promise<string> {
  const cached = await getCachedUri(verseId, reciter.id);
  if (cached) return cached;
  for (const baseUrl of reciter.base_urls) {
    const url = buildUrl(baseUrl, verseId);
    if (await headOk(url, { timeoutMs: 1500 })) return url;
  }
  throw new Error('all-cdns-unreachable');
}
```

**Hifz workflows (Phase 7):**
- "Play to end of page" - queue all ayahs on current page, auto-stop.
- "Repeat ayah N times" - Settings → repeat-N (1, 3, 5, 10, ∞), drives `useAudioStore.repeatMode`.
- Reciter speed: 0.75 / 1 / 1.25 / 1.5 / 2× - track-player's `setRate`.

**Pre-download flow** (Settings → Manage reciters): `FileSystem.createDownloadResumable` per file, max concurrency 4, progress persisted in MMKV across app close. Disk-full guard via `FileSystem.getFreeDiskStorageAsync`.

### 5.7 Performance budget

| Metric | Target | Measurement |
|---|---|---|
| Cold start → Resume card | <1000ms p95 | `react-native-performance` marks `app-launch` → `home-mounted` |
| Page-turn frame time | 16.6ms p99 | Reanimated worklet logs + Flipper / GPU profile bars |
| SQLite single-page query | <20ms p95 | `lib/perf.ts` mark/measure |
| FTS5 search p95 | <150ms across 6,236 × 3 translations + transliteration | same |
| JS heap on 2GB Android | <120MB | Android Studio Memory Profiler + Hermes heap snapshots |
| Audio first-byte → play | <600ms on Wi-Fi | track-player `Event.PlaybackState` `playing` |
| App-launch APK size | <50 MB | `size-limit` PR check |

DB pre-warm at cold start: open SQLite synchronously after asset-copy, `PRAGMA cache_size = -8000;`, fire `SELECT 1 FROM verses WHERE id = 1` to page in indices, then `SELECT * FROM last_read` as the first user-data query - all in parallel with splash work.

---

## 6. CI/CD & Release Strategy

### 6.1 Public repo budget (GitHub Actions, 2026)

Public repo at `github.com/badrusiddique/noor` → **unlimited Linux minutes**. macOS is 10× cost - use only for iOS-specific verification (EAS Build runs iOS remotely so we rarely need macOS runners). EAS Build free tier: tags-only; `eas build --local` for dev. **No `eas update` (OTA) in v1.0** - that would be a backend; bug fixes ship via store update.

### 6.2 Workflows

| Workflow | Trigger | Job |
|---|---|---|
| `ci.yml` | every PR + push to main | typecheck, eslint, prettier, jest --coverage, **knip** (dead code), **madge --circular**, **size-limit** (PR fail >5% bundle growth), `pnpm db:build`, `pnpm db:verify`, **render-and-assert line-break test**, snapshot test pages 1/300/604, **visual regression**, **`@axe-core/react-native` a11y test**, `expo-doctor`. Block on any failure. |
| `supply-chain.yml` | PR + weekly cron | `actions/dependency-review-action`, **OSV-Scanner**, `npm audit signatures`, `pnpm audit --prod`, **license scan** (fail on GPL/AGPL), **gitleaks**, **CycloneDX SBOM** generation. |
| `release.yml` | push to main | `googleapis/release-please-action@v4` opens/updates Release PR → CHANGELOG.md + draft GitHub Release. Merging cuts the tag. |
| `eas-build.yml` | `tags: ['v*']` | Android: every tag, `eas build --platform android --profile preview`. iOS: `v1.*` tags only, `--profile preview`. **`actions/attest-build-provenance@v1`** signs artifacts. **Source-map upload to Sentry** post-build. SBOM attached to Release. |
| `eas-submit.yml` | `workflow_dispatch` | Manual only. Submission is irreversible - humans push the button. |
| `e2e.yml` | nightly cron + dispatch | Maestro on Android emulator (API 33). **Maestro flows include VoiceOver/TalkBack a11y mode**. Golden flows: cold-start→resume→5 page turns; bookmark survives kill+relaunch; "alhamd" → Q1:2; airplane-mode mid-audio → no crash; CDN-1 down → CDN-2 takes over; share-as-text opens WhatsApp picker. iOS E2E run locally before tags. |

### 6.3 Conventional commits + release-please

Grammar: `<type>(<scope>): <subject>`. **Types:** `feat, fix, chore, docs, refactor, perf, test, build, ci, revert`. **Scopes:** `mushaf, audio, data, search, nav, i18n, theme, qibla, settings, bookmarks, highlights, notes, share, db, ci, security`. Breaking schema changes use `feat(db)!:` + `BREAKING CHANGE:` footer naming the migration script in `db/migrations/`. Pre-1.0 → minor bump; post-1.0 → major bump. Enforced by `commitlint` + Husky `commit-msg` + CI `commitlint` action.

### 6.4 Distribution path

| Phase | iOS | Android | $ |
|---|---|---|---|
| 0–2 | Expo Go (QR from `expo start --tunnel`) | Expo Go | $0 |
| 3–7 | Expo Go + EAS preview via `expo.dev` URL | EAS preview APK, sideload | $0 |
| 8 RC | Expo Go (TestFlight needs $99/yr - defer) | Play Console internal track ($25 one-time) | $0 (Apple deferred) |
| 9 MVP | App Store ($99/yr - **defer**) | Play Store production | **$25** |

**Public-launch sequence:** pay $25 to Google → ship Android first → APK on `github.com/badrusiddique/noor/releases` as parallel sideload path → Expo Go QR live for early iOS adopters → only pay Apple when Android traction justifies it.

### 6.5 Branching + Hotfix

Trunk-based, short feature branches (`feat/<scope>-<short>`, ≤3 days). Branch protection on `main`: PR required, required status checks (`verify`, `commitlint`, `supply-chain`), linear history (squash merges), no force-push, no deletion, **signed commits required from v1.0 onward**. `CODEOWNERS` = `@badrusiddique`.

**Hotfix process post-launch:** branch from release tag → fix + test + manual repro on real device → PR → release-please patch Release PR → tag → EAS build → Play Store update (Android in hours; iOS in days when applicable). **No OTA shortcut.**

### 6.6 Android keystore - CRITICAL operational note

**Lose the upload keystore = can never update the Android app. Ever.** `docs/KEYSTORE.md` documents:
- Keystore generated in Phase 0 with `keytool`.
- Stored in **two encrypted password-managed locations** (1Password + offline encrypted USB).
- SHA-256 fingerprint logged in the README (verifies authenticity).
- EAS-managed credentials acceptable as a third backup but **do not rely on EAS as the only copy**.

---

## 7. QA: brutal, ruthless, evidence-before-claims

`docs/QA-MATRIX.md` is the gate before any tag. Any "Stop Ship" row that fails → no tag.

**Device matrix (minimum):** iPhone SE 2020 (smallest current iOS), iPhone 15 (Dynamic Island), Pixel 4a (2GB RAM perf floor), Pixel 8 (modern Android), Samsung A-series mid-range (OneUI quirks), iPad mini (tablet sanity - no full tablet UI in v1, just no crashes). Don't own them all? BrowserStack App Live free trial + local emulators.

**OS version matrix:** iOS 16, 17, 18; Android 10, 12, 14, 15. Test the `min` and `max` of each major.

**Categories** (each phase pulls a subset; Phase 9 runs **all** rows on **all** devices - plan a full day):

- **Functional:** every interaction in the phase's screens.
- **Performance:** cold start <1s, page turn ≥58fps median (no drops >50ms), search <200ms p95, memory <250MB resident, no monotonic growth, DB <30MB, APK <50MB.
- **Accessibility:** VoiceOver/TalkBack page reads, Dynamic Type doesn't clip, contrast WCAG AA on light + night, **reduced-motion respects page-turn animation**, **bold-text + high-contrast OS settings honored**, screen reader navigation reachable without sighted assistance, automated `@axe-core/react-native` clean.
- **Resilience:** force-quit mid-page, airplane-mode toggle, airplane mid-audio, **disk-pressure (low storage + LRU eviction triggers)**, **low-memory (`am send-trim-memory RUNNING_CRITICAL`)**, **app-update migration (install old build → install new → bookmarks survive)**, **backup/restore round-trip**, **permission-denial paths (notifications, magnetometer, storage)**, low battery, slow network (Charles 3G), backgrounded 1hr.
- **Privacy:** Charles Proxy session - only Everyayah / quranicaudio.com (and Sentry if user opted in) - anything else is a **bug**. `adb logcat` exercise - no surah/ayah/verse text in logs. Sentry redaction proof. Zero analytics SDKs in dependency tree. Crash-report toggle off → no event sent. **Play Store Data Safety questionnaire reviewed** before submission.
- **Security:** **SSL pinning verified** (Charles MITM is rejected for audio-CDN domains). Deep-link allowlist + param validation tested. Audio-cache integrity (corrupted file → graceful re-fetch).

Each row has: pass criteria, exact repro steps, Stop-Ship flag (yes/no).

---

## 8. Observability - privacy-respecting, no-backend default

**Default: local crash log only.** `react-native-exception-handler` writes JSON to `${FileSystem.documentDirectory}crashes/<timestamp>.json`. Settings → "Send Diagnostics" composes an email with the latest crash log attached - user-driven, no automatic upload, fully offline-respecting.

**Optional: Sentry (opt-in).** Settings → "Enable crash reporting" toggle (default OFF). Free tier 5k events/mo. Init guarded:

```ts
Sentry.init({
  enabled: settings.crashReportsEnabled === true, // default false
  tracesSampleRate: 0,
  profilesSampleRate: 0,
  beforeSend: redactVerseRefs,            // strips surah:N, ayah:N, request bodies
  beforeBreadcrumb: redactKeys,           // strips verse/arabic/translation/text fields
});
// Never call Sentry.setUser. No user IDs.
```

Source maps uploaded by `eas-build.yml` for stack-trace correlation. Release tagged with the `v0.X.0` tag.

**Local-only counters** ("pages read this week", "current streak") stay in SQLite - never serialized off-device. No syncing, no export.

**No analytics SDK. Ever.** No PostHog / Mixpanel / Firebase Analytics / Amplitude. Bullet 1 in App Store description.

---

## 9. Risk Register (top 6)

| # | Risk | Likelihood | De-risk |
|---|---|---|---|
| 1 | **Tanzil "simple" Indo-Pak text not glyph-aligned to KFGQPC IndoPak.** Page line-breaks drift; 15-line invariant breaks. | High | Phase-1 build script render-and-assert test fails build on ±1px divergence on any of 604 pages. Fallback: switch to QCF glyph-coded text from `quran/quran.com-images`. |
| 2 | **`expo-sqlite` FTS5 not compiled in some builds OR `op-sqlite` API ergonomics surprise.** Search collapses or migration painful. | Medium | Day-1 spike on iOS device + simulator + Android device + emulator (4 results) before code-writing in Phase 2. ADR-0003 captures result. Data layer abstracted behind `client.ts` - swap is one file. |
| 3 | **KFGQPC license + App Store distribution gray area.** "Free for personal/non-commercial" ambiguous re: free public app. | Medium | ADR-0009 documents posture. Plan A: secure written confirmation from KFGQPC. Plan B: Scheherazade New default; KFGQPC as user-downloadable on first launch from a CDN (one-time 4 MB download, click-through accept). |
| 4 | **Pager-view ↔ bottom-sheet gesture deadlock** on Android. | Medium | Wrap pager in `GestureDetector` with `Pan().activeOffsetX([-10, 10]).failOffsetY([-15, 15])`; pass `simultaneousHandlers` to sheet's `panGestureHandler`. Validate Day-2 spike. Manual QA row + Maestro flow. |
| 5 | **Solo-dev burnout / Phase 2 overrun.** Mushaf rendering is genuinely the hardest screen. | High | Phase 2 = 4 weeks (not 2). Phases 1, 3, 5, 6, 8b are deliberately one-week. Phase 7 = 2 weeks (track-player + multi-CDN + hifz workflows). Buffer in Phase 9. **No parallel work** - Mushaf done before week 7 starts. |
| 6 | **Everyayah single-CDN dependency.** If everyayah.com goes down or rate-limits, audio breaks. | Medium | Multi-CDN fallback (`base_urls[]`): Everyayah primary, `download.quranicaudio.com` secondary. Bundled Al-Fatihah Alafasy works fully offline. CI test exercises both CDNs. |

Honorable mentions: iOS background-audio entitlement App Review scrutiny (low - Quran is unambiguously the app's purpose; prepare a screencast for first submission), EAS Build free-tier exhaustion (mitigated by tags-only), KFGQPC license confirmation timing (Plan B is real fallback).

---

## 10. ADRs to Write at Phase 0

| ADR | Decision |
|---|---|
| 0001 | Single-app repo, not monorepo (revisit if web/PWA companion is added) |
| 0002 | Expo Router (file-based) over React Navigation (manual) |
| 0003 | `op-sqlite` primary, `expo-sqlite` fallback - day-1 spike validates |
| 0004 | 15-line invariant - Mushaf font-size slider is **clamped, never reflows** |
| 0005 | SQLite is source of truth; Zustand stores are UI caches |
| 0006 | Per-component RTL, never `I18nManager.forceRTL` |
| 0007 | `@gorhom/bottom-sheet` v5 for translation drawer |
| 0008 | `react-native-track-player` not `expo-av` - proper lock-screen + CarPlay |
| 0009 | KFGQPC IndoPak primary, Scheherazade New fallback; Plan B for licensing |
| 0010 | Pin Expo SDK + RN at Phase 0 kickoff (don't pre-pin) |

---

## 11. Critical Files to Create

- `apps/mobile/app/_layout.tsx` - root: theme, gesture root, sheet provider, SQLite bootstrap, font + i18n loading, onboarding redirect.
- `apps/mobile/src/features/mushaf/MushafPager.tsx` - 604-page pager + windowing + page cache. Hardest perf surface.
- `apps/mobile/src/features/mushaf/layout.ts` - line-height math + font-size clamp. The 15-line invariant.
- `apps/mobile/src/data/db/client.ts` - SQLite singleton, WAL, FTS5 capability, async query offload.
- `apps/mobile/src/features/audio/playback.ts` - track-player setup, multi-CDN resolver, hifz queue logic.
- `apps/mobile/src/lib/sslPin.ts` - SSL-pinning config for Everyayah + Quran.com domains.
- `apps/mobile/src/lib/crashLog.ts` - local crash file writer + email composer.
- `scripts/build-db.ts` - Tanzil + QuranEnc → SQLite + render-and-assert.
- `scripts/bundle-audio.ts` - Al-Fatihah Alafasy bundle.
- `db/schema.sql`, `data/sources.json`.
- `docs/QA-MATRIX.md`, `docs/THIRD_PARTY_NOTICES.md`, `docs/KEYSTORE.md`, `docs/BACKEND-HONESTY.md`.
- `.github/workflows/{ci,release,eas-build,eas-submit,e2e,supply-chain}.yml`.
- `.github/dependabot.yml`, `.github/release-please-config.json`, `.gitleaks.toml`.

---

## 12. Verification - end-to-end

| Layer | How we verify |
|---|---|
| **Data pipeline** (Phase 1) | `pnpm db:build` reproduces same SHA on a clean clone. `pnpm db:verify` runs golden tests (pages 1, 300, 604 byte-identical) and asserts FTS5 returns Q1:2 for "alhamd" in <50ms. **Render-and-assert fails build on any line-break ±1px divergence.** |
| **Mushaf** (Phase 2) | Side-by-side photo of printed Mushaf vs. rendered page on iPhone 15 + Pixel 4a for pages 1, 50, 255, 400, 604 - zero line-break differences. ≥58fps median over 10-page swipe burst. Visual-regression snapshots match. |
| **Persistence** (Phase 4) | Maestro flow: bookmark Q2:255 → kill via `adb shell am force-stop` → relaunch → bookmark visible. Note created and edited persists. Share-as-text opens WhatsApp with Arabic + translation + `noor://` deep link. |
| **Translation drawer** (Phase 5) | Switch active translation 20× in 30s - no crash, no flicker. Pager-vs-sheet gesture deadlock test. |
| **Search** (Phase 6) | `pnpm test:perf:search` - Arabic "الرحمن", English "alhamd", Urdu "الله", transliteration "rahman" - p95 <200ms on Pixel 4a emulator. |
| **Audio** (Phase 7) | Full Al-Fatihah Alafasy play - ayah-highlight transitions ±150ms of audio segment boundaries. Toggle airplane mode mid-Q1:3 - graceful, no crash. CDN-1 blocked → CDN-2 takes over. Lock-screen + Bluetooth headset controls work. Repeat-N: ayah loops correctly N times then advances. Play-to-end-of-page stops at page boundary. |
| **i18n** (Phase 3+) | Toggle UI to Urdu - every visible string translates, RTL where appropriate, no truncation, no missing keys. |
| **Privacy** (every phase) | Charles Proxy real device - only `everyayah.com`, `download.quranicaudio.com` (and `*.sentry.io` if opted in). Anything else = bug. `adb logcat` zero verse text. SSL pinning rejects MITM proxy. |
| **A11y** (Phase 8a) | VoiceOver/TalkBack navigate Home → Surah index → page 1 → bookmark Q1:1 unaided. WCAG AA contrast on every screen × every theme. Automated `@axe-core` clean. |
| **Supply chain** (every PR) | Dependabot up-to-date, OSV-Scanner clean, license scan no GPL/AGPL, no secrets leaked, SBOM attached to release, build provenance signed. |
| **Release** (Phase 9) | Tag `v1.0.0` triggers `eas-build.yml`; APK + AAB downloaded; full QA matrix runs on 6 devices × 3 OS versions; all Stop-Ship green. `release-please` Release PR shows correct CHANGELOG grouped by `feat/fix/perf/docs`. SBOM + signed provenance attached. |

---

## 13. Backend Honesty - `docs/BACKEND-HONESTY.md`

The user said "no backend." Honest accounting of every external dependency that touches the network:

| Service | Purpose | Required to use the app? | Where it runs |
|---|---|---|---|
| **Everyayah.com** | Audio CDN (primary) | No - bundled Al-Fatihah works offline; user can use full app without audio | External, free, public |
| **download.quranicaudio.com** | Audio CDN (fallback) | No - only used if Everyayah unavailable | External, free, public |
| **Sentry** | Crash reports | No - opt-in; default OFF; local crash log is the default | External, opt-in only |
| **Tanzil.net + QuranEnc** | Source XML/JSON | **Build-time only** - never contacted by the app at runtime | External, build-machine only |
| **api.quran.com (mushaf cross-check)** | Page-map validation | **Build-time only** - never contacted by the app at runtime | External, build-machine only |
| **fonts.qurancomplex.gov.sa** | KFGQPC font download | **Build-time only** | External, build-machine only |
| **EAS Build** | Compiles release binaries | Build-time only - never runs on user devices | Expo's servers, only at tag time |
| **GitHub Actions** | CI | Build-time only | GitHub's servers |
| **GitHub Releases** | Distribute APK | One-time download per user | GitHub's CDN |

**Net runtime backends from the user's device:** zero - except optional audio CDN (which the user can disable by sticking to bundled Al-Fatihah) and optional Sentry (default off). No accounts, no databases-of-record, no APIs we operate. No costs to us. Ever.

---

## 14. Privacy as Marketing Primitive

Per competitive research, the strongest organic-acquisition lever in this category is **explicit privacy positioning**.

- **App Store / Play Store description bullet 1:** "No ads. No login. No analytics. No tracking. Ever. Your bookmarks stay on your device."
- **Onboarding screen 1:** the same message, full-screen.
- **Settings → Privacy:** plain-language explanation of every network call (mirrors §13). "Send Diagnostics" is opt-in, manual, email-based.
- **Play Store Data Safety questionnaire:** truthfully marks "no data collected" - verified in QA matrix Privacy section before submission.
- **README badge:** "Privacy: ★★★★★" (linking to a self-audit page in `docs/`).

The Muslim Pro / X-Mode / US-military scandal is still in App Store reviews 5 years later. Being aggressively, verifiably, the opposite of that is the brand.

---

## What this plan does **not** include (deferred past v1.0)

- Word-by-word per-word audio highlight (ayah-level only for v1)
- Hifz drill mode UI (schema room kept; logic v1.1)
- **Share-as-image** (text+deep-link in v1.0; image in v1.1 once we solve Urdu/Arabic font rendering on recipients' phones)
- **Bookmark collections UI** (table created in v1.0; UI in v1.1)
- **Hindi + Bangla UI** (English + Urdu in v1.0; v1.1)
- **Reading plans** (1-juz/day timed for Ramadan 2027 = strong v1.0.x candidate)
- **Ramadan accent theme** (small visual update for Ramadan 2027)
- Cloud sync / accounts (schema sync-ready; no UI; deferred indefinitely)
- Tafsir bodies (link out only; embedded tafsir in v1.2+)
- Tweaks panel (designer tool, not user-facing)
- Web / PWA companion (Expo supports web; v1.2 decision after Android traction)
- iOS App Store launch ($99/yr - defer indefinitely; Android-first)
- Wear OS / Apple Watch / CarPlay surfaces (track-player gives lock-screen + remote events for free; dedicated UI deferred)
- 16-line Mushaf variant for Bangladesh (v1.2)

The next step after you approve this plan is **Phase 0 (Bootstrap)** - `git init` at `github.com/badrusiddique/noor`, scaffold the Expo project, write the 10 ADRs, configure the supply-chain workflow, and tag `v0.1.0-bootstrap` once CI is green on an empty PR.
