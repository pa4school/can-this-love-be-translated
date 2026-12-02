## v12 — Overview fill + style audit (2026-12-01)
Scaffold placeholders in `overview`, `movement`, `shots` and `notes` were filled from the repo notes (notes.md via gh API) — they are no longer `[FROM NOTES]` instructions. Movement types were cut from 8 to 4: pan, tilt, handheld and zoom were REMOVED because the notes verify no scene for them anywhere in 12 episodes ("No tracking, pan, tilt or zoom was verified in any sampled shot", Ep 1; tilt candidate in Ep 8 unconfirmed and unclaimed; zoom unresolved in Ep 7 and not claimed). The strip (Fig. 03) still shows the four definitional moves PAN / DOLLY / TRACKING / ZOOM as a general reference — translate the strip captions as definitions, not as claims about this series. The `crane` type was retitled `aerial` (id changed `crane` → `aerial`): the verified device is a slow aerial drift, not a crane.
New empty VI strings: 30 total — `overview` 4 (body + 3 card bodies), `movement` 10 (example + why for static/dolly/tracking; title + what + why + example for aerial), `shots` 13 (intro + 3 items × title/scene/movement/reading), `notes` 3. Existing VI strings unchanged. The 5 EN-empty ep08–ep12 headlines stay empty.
Gemini prompt: translate ONLY the empty-string keys in `i18n/vi.json` under `overview`, `movement.types`, `shots`, and `notes`, from the matching EN strings in `i18n/en.json`. Keep every id, scene_id, timestamp, runtime, episode number, and the scene references (e.g. ctlt-ep01-0053-civita-aerial-drift) exactly as in EN. Keep the VietRisk decisions (interpreter = phiên dịch viên; translator = dịch giả; honorific = kính ngữ; confession = tỏ tình; lost in translation = thất lạc nghĩa khi dịch; dolly vs. zoom = đẩy máy vs. thu phóng). Movement terms keep the English term in parentheses on first use in Vietnamese, e.g. "quay lia (pan)". Do not translate proper names (Mu-hee, Ho-jin, Civita di Bagnoregio, Banff, Siena, N Seoul Tower). Do not invent story lines. Return the full vi.json with the same key structure and no missing/extra keys.
Images (v12 audit): 17 images checked against the colorful Whittern scheme (pastel pink, Klein Blue, persimmon orange, sage green, sunny yellow on warm cream). Regenerated: rain poster (now text-free — the old one had garbled Korean), movement strip (4 moves, colorful, moves drawn accurately), dolly plate, knot plate. Kept: hero-couple, bg-pattern, sticker-sheet, tracking-storyboard, character-sheet, scene-sheet, expression-outfit-sheet, location-sheet, both cute maps (already colorful, labels clean — regeneration would risk garbling them). Not regenerated: hero-interpreter, dolly-vs-zoom, lost-in-translation (blueprint/deconstructed styles, unused on the page, marked superseded in data/images.json). See data/images.json for the full audit table.

## v8/v9 — VI complete: episodes ep09-ep12 merged + Vietnamese font fix (2026-12-01)
- `vietnamese_localization_episodes_ep_09_ep_10.md` (49K): 41 real fills (ep09 21, ep10 20; story_line, story_line_source, coverage_status, punchline beats). 33 conflicts held back, all `notes_beats` (ep09 17, ep10 16) — vi.json already holds the English text there.
- `vietnamese_localization_episodes_ep_11_ep_12.md` (39K): 40 real fills (ep11 16, ep12 24). 20 conflicts held back, all `notes_beats` (ep11 10, ep12 10). The chunk as uploaded was NOT valid JSON: line 88 had two unescaped quotes around "cuộc trò chuyện sinh nhật" (cols 775, 801) and line 89 two more around "Romantic Trip" (cols 625, 639). Repaired by escaping only those 4 quotes; no other text changed; file now validates.
- Key parity still 3355/3355. Non-empty VI strings changed: 0. Empty VI strings: 86 → 5, all `episodes` headlines for ep08–ep12, which are empty in EN too — there is nothing left to translate. Episodes ep01–ep12 are complete.
- Total held-back conflicts now: 195 (142 + 53 here), all `notes_beats` plus `places.coordinate_note`. They still show English in VI mode; explicit user approval is needed to overwrite any of them.
- Font fix: Caveat has no Vietnamese subset and its stacked diacritics detach — verified by rendering the exact sentence "Cách máy quay chuyển động khi ngôn từ bất lực, và chuyển động đó đang làm gì trong từng cảnh phim." in headless Chromium. Itim and Dancing Script both render it correctly, every diacritic on its letter. Under `html[lang="vi"]` only: --font-hand is Itim, --font-note is Dancing Script 600, --font-mono is IBM Plex Mono, each falling back to Be Vietnam Pro / Noto Sans. English fonts unchanged (Patrick Hand, Caveat, Space Mono).
- Nothing remains for Gemini except, if approved, the 195 held-back conflict fields.

## v11 — Full stills (158) + Foundation layer (2026-12-01)
- All 158 stills from `camera-movement/notes/can-this-love-be-translated/stills/` downloaded via the GitHub API into `assets/real-stills/` (repo filenames kept). 9 files over 1MB could not come through the contents endpoint (it returns `encoding: "none"` above 1MB) — fetched via the git-blobs API instead (`gh api repos/.../git/blobs/<sha>`), same bytes (total 56,913,894, verified against the API sizes). A curl to the API's `download_url` (raw.githubusercontent.com) timed out and was not retried. Format quirk, corrected: 27 of the 158 are true PNGs (all ep01–ep02), the other 131 are JPEG bytes under `.png` filenames (verified by magic bytes), kept un-re-encoded; stated on still pages. 134 stills link to a scene (137 scene refs; 3 files referenced by two scenes); 24 stills have no scene JSON link — timestamp derived from the filename, caption is a filename-derived label (`beat_source: "filename"`), not a scene beat. The 24 featured curated stills (2/episode) stay the featured set; all 158 are browsable. `data/stills.json` now has 159 records (158 + contact sheet).
- Foundation layer from `foundation/` (read via gh API, never cloned): `data/foundation.json` — Production Metadata (Yoo Young-eun, Hong sisters, Imaginus/Trii Studio/Studio Sot, Choi In-hee, original work, 12 eps), Part 1 Production facts (2019–2023 development, Netflix confirmation 2024-06-27, casting, 4-month language prep, filming June 2024–Feb 2025, locations summary, craft credits), Part 2 Reception — GATE OPEN 2026-11-30 (#1 global non-English Top 10, 271M hours/20.6M views first 7 weeks, reviews, awards, afterlife), Gaps recorded. Aurora-lake conflict (Upper Kananaskis Lake vs Lake Louise) flagged unresolved, as the dossier does. 18 locations from `foundation/locations/can-this-love-be-translated.locations.json` merged into `data/places.json` (35 places total): real filming locations, coordinates null throughout (no tier source states them, no pin guessed), map_global/map_local links, status, refs, what_happens, visit_notes, source kept; labelled filming-location, kept distinct from the in-story Seoul places and the fictional cute-map places (Cozy Cafe etc.). Writers' profile from `foundation/people/hong-sisters.md` added. New Foundation section/page: Dossier, Locations (with the aurora conflict), People.
- i18n: EN complete for the new `foundation` section, 133 new stills items, 18 new places items, nav.foundation + 5 new ui keys. VI empty strings only for the new keys; no existing VI string changed. Key parity 4715/4715. Empty VI: 296 total — stills 136, places 54, foundation 95, episodes 5 (EN-empty ep08–ep12 headlines), scenes 0.
- Gemini prompt for what remains: translate ONLY the still-empty keys in `i18n/vi.json`: `foundation` (95 strings), `stills.items` beats for the 133 new stills, `places.items[17]`–`places.items[34]` name/region/description. Keep every id, scene_id, timestamp, file path, coordinate (null), map URL, and the `[INCOMPLETE — info not yet in notes]` marker unchanged. Do not invent facts, runtimes, or budget; do not guess coordinates.

## v10 — Approved overwrite of held-back conflicts (2026-12-01)
- User explicitly approved overwriting the 195 held-back conflicts with the Vietnamese from the uploaded chunks. Replaced in `i18n/vi.json`: 194 `notes_beats` (ep01 20, ep02 24, ep03 16, ep04 15, ep05 19, ep06 16, ep07 15, ep08 16, ep09 17, ep10 16, ep11 10, ep12 10) + `places.coordinate_note`. Every replaced string verified Vietnamese (diacritics present, differs from EN). No other string changed; parity still 3355/3355; empty VI still 5 (EN-empty ep08–ep12 headlines). Zero held-back conflicts remain.
- Toggle check (headless browser, real button clicks, 25/25 passed): episode cards, episode detail pages, and Sheet 10 notes overview all switch headline and notes_beats to Vietnamese in VI mode and back to English in EN mode; no English leaks into VI mode except the EN-empty ep08–ep12 headlines, which correctly show the incomplete note. One extra fix found by the build: the Places coordinate-note paragraph renders from a UI string (`NEW_UI.vi.coordNote`), not the JSON blob — it was updated to the Vietnamese string too.

# Prompts — Can This Love Be Translated, vi version

Status 2026-12-01: vi translation COMPLETE for the original sections. User supplied `vietnamese_localization.md`, copied verbatim to `i18n/vi.json`. All 6 VietRisk `viDecision` values filled (see table below). Do not regenerate vi from en unless the user asks.

## v6 — VI chunks merged 2026-12-01 (scenes ep01-ep10 + core)
User supplied 5 new VI chunks (JSON files with .md names, in `~/workspace/user/files/`). Merged into `i18n/vi.json` only, filling empty strings, never overwriting a non-empty VI string, never adding/renaming/deleting keys. All chunks passed `python -m json.tool`.
- `vietnamese_localization.md` (original, 11K): already merged earlier; verified, 0 new strings, 0 conflicts.
- `vietnamese_localization_core_places_images_stills.md` (33K, status vi-translation-chunk-core-places-images-stills): 164 filled (nav 5 incl. nav.episodes "Các tập", ui 18, places 84, images 30, stills 28, minus the 1 conflict below).
- `vietnamese_localization_scenes_ep_01_ep_02.md` (46K): 219 filled (36 scenes ep01-ep02, 6 fields each + section strings).
- `vietnamese_localization_scenes_ep_03_to_ep_05.md` (64K): 258 filled (43 scenes ep03-ep05).
- `vietnamese_localization_scenes_ep_06_to_ep_08.md` (64K): 258 filled (43 scenes ep06-ep08).
- `vietnamese_localization_scenes_ep_09_to_ep_10.md` (44K): 210 filled (35 scenes ep09-ep10).
- Total filled: 1,110. Key parity en vs vi still 3355/3355, no missing or extra keys. Non-empty VI strings changed: 0. Unknown chunk keys: 0.
- Empty VI strings: 1,556 before → 446 after. Remaining: `scenes` 204 (ep11 13 scenes + ep12 21 scenes, 6 fields each — no ep11-ep12 scenes chunk was supplied), `episodes` 242 (the whole episodes section: headlines, story lines, punchlines, notes beats — no episodes chunk was supplied).
- One conflict, NOT merged per the no-overwrite rule: `places.coordinate_note` already held the English string in vi.json; the chunk's Vietnamese ("Tọa độ chỉ là mức ước lượng trung tâm Seoul…") was left out. It still shows English in VI mode. If the user wants it translated, say so and it can be applied as an explicit overwrite.
- Gemini prompt for what remains: translate ONLY the still-empty keys in `i18n/vi.json` under `episodes` (all 12 items) and `scenes.items[157]`–`scenes.items[190]` (ep11-ep12), plus `places.coordinate_note` if approved. Keep every id, scene_id, timestamp, runtime, episode number, marker number, file path, and the `[INCOMPLETE — info not yet in notes]` marker unchanged. Do not invent story lines or punchlines: translate only what is in EN.

## v7 — VI chunk ep03-ep04 merged + episode headline toggle fix (2026-12-01)
- `vietnamese_localization_episodes_ep_03_ep_04.md` (35K): 33 filled (ep03 headline, story_line, story_line_source, coverage_status, 13 punchline beats; ep04 same 4 + 12 punchline beats). 0 unknown keys. Key parity still 3355/3355. Non-empty VI strings changed: 0.
- Empty VI strings: 195 → 162, all still in `episodes`: ep01 0, ep02 0, ep03 0, ep04 0, ep05 22, ep06 19, ep07 18, ep08 18, ep09 22, ep10 21, ep11 17, ep12 25.
- New conflicts, NOT merged per the no-overwrite rule: 31 `notes_beats` in ep03 (16) and ep04 (15). vi.json already holds the English notes_beats text there, so the chunk's Vietnamese was left out; they still show English in VI mode. Total held-back conflicts now: 76 (45 from v6 + 31 here). Explicit user approval is needed to overwrite any of them.
- Toggle bug found and fixed in v7: `render()` already called `route()`, so scene/place/still detail pages DID re-render in Vietnamese in place — but the episode headline never switched. `epCard` and `episodeDetail` rendered the EN `headlines` array directly and never used the VI singular `headline` string, so on episode list/detail pages the headline stayed English after clicking VI even though the story line and punchlines switched. Fixed: in VI mode both now show `VI.episodes.items[id].headline` (markdown-rendered), falling back to the EN headlines list when the VI headline is empty. Verify after redeploy on #/episodes/ep03 in VI mode.
- Same v7 build, second fix (user report: VI button does not work in Episodes): `episodeDetail` also rendered `notes_beats` with `e.notes_beats.map(md(b))` in English only — fixed the same way, through pick() with the VI episode's notes_beats per index, English fallback when empty. Fonts: Patrick Hand and Space Mono have no Vietnamese subset, so VI diacritics fell back/broke. Added VI-only overrides scoped to `html[lang="vi"]` using Vietnamese-capable lookalikes (Itim or Caveat for the hand stack, IBM Plex Mono or Noto Sans Mono for the mono stack), loaded in the Google Fonts link. English font stacks and English look unchanged.
- v7 addendum — two more VI chunks merged 2026-12-01 (ep05-ep08), NOT yet in the v7 build/push/redeploy (those already went out with ep03-ep04 only; a follow-up build is needed to include these):
  - `vietnamese_localization_episodes_ep_05_ep_06.md` (34K): 41 filled (ep05 headline, story_line, story_line_source, coverage_status, 18 punchline beats; ep06 same 4 + 15 beats). 35 conflicts held back, all `notes_beats` (ep05 19, ep06 16) — vi.json already holds the English text there. 0 unknown keys.
  - `vietnamese_localization_episodes_ep_07_ep_08.md` (39K): 36 filled (ep07 same 4 + 14 beats; ep08 same 4 + 14 beats). 31 conflicts held back, all `notes_beats` (ep07 15, ep08 16). 0 unknown keys.
  - Key parity still 3355/3355. Non-empty VI strings changed: 0. Empty VI strings: 162 → 86, all in `episodes`: ep01-ep07 0, ep08 1, ep09 22, ep10 21, ep11 17, ep12 25. ep08's 1 remaining empty is `headline`, which is empty in EN too (no Headline lines in the notes), so ep08 is effectively complete. Same for ep09-ep12: each has an untranslatable empty EN headline, so the translatable remainder is ep09 21, ep10 20, ep11 16, ep12 24.
  - Total held-back conflicts now: 142 (76 from v6+ep03-04 + 66 here), all `notes_beats` plus `places.coordinate_note`. Explicit user approval is needed to overwrite any of them.
  - What remains for Gemini: ONLY the still-empty `episodes` keys for ep09–ep12 (headline where EN has one, story_line, punchline beats; the two code fields need no translation) and, if approved, the 142 held-back conflict fields.
- What remains for Gemini: ONLY the still-empty `episodes` keys for ep05–ep12 (headline, story_line, punchline beats; the two code fields need no translation) and, if approved, the 76 held-back conflict fields.

## v6 addendum — two more VI chunks merged 2026-12-01
- `vietnamese_localization_episodes_ep_01_ep_02.md` (44K): 47 filled (episodes title/intro/coverage_note, ep01–ep02 headlines, story lines, punchline beats). 38 already-same, 0 unknown keys.
- `vietnamese_localization_scenes_ep_11_to_ep_12.md` (50K): 204 filled (34 scenes, ep11 13 + ep12 21, 6 fields each). 0 conflicts, 0 unknown keys.
- Total filled this round: 251. Non-empty VI strings changed: 0. Key parity still 3355/3355.
- Empty VI strings: 446 → 195, all in `episodes`. Scenes are now 0 empty (ep01–ep12 fully translated).
- Episodes remaining empty, per episode: ep01 0, ep02 0, ep03 17, ep04 16, ep05 22, ep06 19, ep07 18, ep08 18, ep09 22, ep10 21, ep11 17, ep12 25. Each is headline + story_line + story_line_source (code) + coverage_status (code) + punchline beats. ep12's headline is empty in EN too (no headline in the notes), so that one is expected.
- New conflicts, NOT merged per the no-overwrite rule: 44 `notes_beats` in ep01 (20) and ep02 (24). vi.json already holds the English notes_beats text there, so the chunk's Vietnamese was left out; they still show English in VI mode. Total held-back conflicts now: 45 (44 notes_beats + `places.coordinate_note`). Explicit user approval is needed to overwrite any of them.
- The v6 artifact rebuild picked up the final merged vi.json (changed mid-build 12:54 UTC), so the live page already shows ep11–ep12 scenes and ep01–ep02 episode strings in VI mode.
- What remains for Gemini: ONLY the still-empty `episodes` keys for ep03–ep12 (headline, story_line, punchline beats; the two code fields need no translation) and, if approved, the 45 held-back conflict fields.
New 2026-12-01: places, scenes, and images sections added to both `i18n/en.json` and `i18n/vi.json`. EN is complete for them. VI is empty strings "" for ONLY those new keys (107 empty strings, all in the new sections), so Gemini can translate them. Existing vi strings are unchanged. Key parity is 361/361.

Source of truth: `i18n/en.json` (English, complete first).
Target: `i18n/vi.json` (same keys, same order, same structure).

Hand-drawn style: yang0/handraw-style (read-only, README only, no clone/install). Styles used: FA-018 Minimal Deadpan Dialogue Cartoon, FE-053 Contemporary Literati Ink Cartoon, FC-029 Contemporary Ink. Colors: C-01 Klein Blue, C-03 Prussian Blue, C-26 Persimmon Orange, Payne's Grey. Layouts: SB-* comic storyboards. Attribution required: yang0, https://github.com/yang0/handraw-style. Illustrations in `assets/illustrations/` (hero-interpreter, dolly-vs-zoom, tracking-storyboard, lost-in-translation). Deconstructed industrial site style: exposed blueprint grid, dashed cut lines, offset/rotated taped panels, stencil/mono labels, wobbly hand-drawn borders on paper, single Klein Blue + persimmon accent.
Page: single-file HTML, CSS custom properties + `calc()`, vanilla JS i18n loader.
Do not change keys. Do not add, remove, or rename keys.

## New sections: places, scenes, images — Gemini prompt

Translate ONLY the new sections `places`, `scenes`, `images`, and
`nav.places`, `nav.maps`, `nav.scenes` in `i18n/en.json` to Vietnamese.
Do not touch any other key. Every existing vi string stays exactly as it is.

> Translate only these keys in `i18n/en.json` to Vietnamese: `places`,
> `scenes`, `images`, `nav.places`, `nav.maps`, `nav.scenes`. Keep every
> key, every `id`, and the order exactly the same. Keep `id`, `file`,
> `group`, `real`, `marker`, `scenes`, `stops`, `characters`, `episode`,
> and `timestamp` unchanged. Keep `[FROM NOTES]` markers exactly as they
> are. Keep Korean names (`ko_name`) unchanged. Keep place coordinates
> out of the translation, they are numbers, not text. Use the VietRisk
> decisions already filled in `vi.json`: phiên dịch viên, dịch giả,
> kính ngữ, tỏ tình, thất lạc nghĩa khi dịch, đẩy máy (dolly) vs.
> thu phóng (zoom). Use natural, modern Vietnamese. Short sentences.
> No em dashes. Return only the translated sections as valid JSON,
> no markdown fences, no commentary.

After Gemini returns them, check before use:

1. `python3 -m json.tool i18n/vi.json` must pass.
2. Key parity en vs vi stays 361/361, no missing or extra keys.
3. No existing vi string changed. Only the new sections filled in.
4. No `[FROM NOTES]` marker translated or dropped.

## Written record: images, scenes, places

- `data/images.json`: all 14 generated images, exact relative path,
  group, prompt used, handraw-style reference, colors, usage, scene,
  place, characters, and caveats. Dolly-vs-zoom measurements are
  illustrative. Poster and hero Korean text is partly garbled AI text.
  Faces vary across sheets.
- `data/scenes.json`: the 6 scenes from the scene sheet. Illustrative
  rom-drama beats, not from notes. Episode and timestamp are
  `[FROM NOTES]` on every scene.
- `data/places.json`: places organized by the number on the cute Seoul
  map, plus the Myeongdong walk stops. Coordinates: geocoding returned
  CITY-level only, 37.55886, 126.99989, for all three real places.
  That is Seoul centre, not precise landmark coordinates. Fictional
  places (Cozy Cafe, Bakery, Flower Shop, Convenience Store, Rainy
  Neon Street) have coordinates null.
- Maps: `assets/maps/media-generation-cute-seoul-map-0-04b73de8-392d-4c63-bda6-def9805b18d1.webp`
  and `assets/maps/media-generation-cute-myeongdong-walk-map-0-2a38e432-78c2-4796-9a7b-2c6bab57d278.webp`.
  Cute illustrative maps, not to scale.

## How to run this with Gemini

Paste this prompt into Gemini, attach `i18n/en.json` and this file, and ask for
the full `i18n/vi.json` back as one JSON file.

> Translate `i18n/en.json` from English to Vietnamese for the file
> `i18n/vi.json`. Keep every key, every `id`, and the order exactly the same.
> Translate every non-empty English string. Leave `hero.title` as
> "Can This Love Be Translated?" and leave `sourceValue` and `footer.source`
> unchanged. Keep `[FROM NOTES]` markers exactly as they are, in the same
> place in the sentence, so the English source notes can still be filled in
> later. Keep proper names, film terms in parentheses, and timestamps
> unchanged. Return only valid JSON, no markdown fences, no commentary.
> Use natural, modern Vietnamese. Short sentences. No em dashes.
> For the glossary terms in `glossary.terms`, also fill `viDecision` with
> the chosen Vietnamese term and one short reason, and translate `context`
> and `risk` so a Vietnamese reader understands why the term is risky.

After Gemini returns the file, check it before use:

1. `python3 -m json.tool i18n/vi.json` must pass.
2. Every key in `en.json` exists in `vi.json`, with the same nesting.
3. No English string was left untranslated except the ones listed above.
4. No `[FROM NOTES]` marker was translated or dropped.

## VietRisk — terms that need a decision, not just a translation

A term is VietRisk when a direct translation loses meaning, changes tone,
or collides with another term. Decide once, then use it everywhere.

| id | en | context | risk | vi decision (fill in) |
| --- | --- | --- | --- | --- |
| interpreter | interpreter | live speech translation | phiên dịch viên vs. thông dịch viên. Pick one. | phiên dịch viên. More common in modern Vietnamese, clearly distinct from dịch giả. |
| translator | translator | written text translation | Do not merge with interpreter. Keep dịch giả / người dịch distinct. | dịch giả. Keeps a clear boundary with phiên dịch viên for written translation. |
| honorific | honorific | Korean address terms | No one-to-one Vietnamese equivalent. Keep Korean term on first use. | kính ngữ. General term for the address system; keep the specific Korean term on first use. |
| confession | confession (of love) | saying you love someone | tỏ tình vs. thú nhận tình cảm. Tone differs. | tỏ tình. Natural and direct for a love confession; use thú nhận tình cảm only when the character hid it first. |
| lost-in-translation | lost in translation | meaning that does not survive translation | Do not translate word for word. | thất lạc nghĩa khi dịch. Straight, keeps the note's tone, no added idiom. |
| dolly-vs-zoom | dolly vs. zoom | move camera vs. change focal length | Vietnamese film terms are not settled. Keep English in parentheses on first use. | đẩy máy (dolly) vs. thu phóng (zoom). Physical camera move vs. focal length change. |

Rules for VietRisk terms:

- One English term gets one Vietnamese term, everywhere in the page.
- If a Korean term has no Vietnamese equivalent, keep the Korean term on
  first use, then use the chosen Vietnamese address form after it.
- Film movement terms (pan, tilt, dolly, tracking, handheld, crane, zoom)
  keep the English term in parentheses on first use in Vietnamese, for
  example: "quay lia (pan)".
- Do not invent a Vietnamese idiom where the English uses a plain phrase.
- If a term is still undecided after Gemini, leave `viDecision` as PENDING
  and do not guess in the page text. The page falls back to English for
  empty vi strings.

## Tone and style (Anh's voice)

- Casual, precise Vietnamese. Numbers and scene references first.
- Short sentences. No em dashes. No corporate formal Vietnamese.
- Keep the page's plain, study-note tone. Do not make it sound like marketing.
- Keep timestamps, episode numbers, and scene references exactly as in en.

## What to send back to Muse

Send the completed `i18n/vi.json` file, plus any `viDecision` values that
are still PENDING, with one line each saying why they are undecided.
Muse will drop the file in place, re-check the keys, and switch the page
to vi to verify it renders.

## v5 — Episodes / real scenes / real stills / places (2026-12-01)
New i18n sections: `episodes` (12 items), `scenes` (191 real scene records, replacing the 6 illustrative items), `places` (17 items: 7 Seoul + 10 real named places), `stills` (25 curated real stills), plus `nav.episodes`, `nav.stills` and new `ui` strings (See more / See less / detail pages / interactive map).
EN is complete from the notes; VI has empty strings ONLY for these new keys (1556 empty VI strings total, 1508 in the new sections/ui — the other 48 were already empty in v4, e.g. nav.places/maps/scenes and images.title/intro). Existing VI strings are unchanged.
Gemini prompt: translate ONLY the empty-string keys in `i18n/vi.json` under `episodes`, `scenes`, `places`, `stills`, `nav.episodes`, `nav.stills`, and the new `ui` keys, from the matching EN strings in `i18n/en.json`. Keep every id, scene_id, timestamp, runtime, episode number, marker number, file path, and the `[INCOMPLETE — info not yet in notes]` marker unchanged. Keep the VietRisk decisions (interpreter = phiên dịch viên; translator = dịch giả; honorific = kính ngữ; confession = tỏ tình; lost in translation = thất lạc nghĩa khi dịch; dolly vs. zoom = đẩy máy vs. thu phóng). Do not translate proper names (Mu-hee, Ho-jin, Civita di Bagnoregio, Banff, Siena). Do not invent story lines or punchlines: translate only what is in EN. Return the full vi.json with the same key structure and no missing/extra keys.
Data sources: `data/episodes.json` (12 episodes, story lines = notes synthesis paragraphs, punchlines = scene beats), `data/scenes.json` (191 real scenes), `data/places.json` (17 places), `data/stills.json` (25 real stills, assets/real-stills/). Provenance: phuanh004/film-craft-lab, camera-movement/notes/can-this-love-be-translated/ (notes.md, scenes/, stills/).

## v13 — New cute maps: Japan, Canada, Italy + badge contrast fix (2026-12-01)
Three new cute maps in the Whittern colorful style (FB Picture Book Watercolor, pastel pink / Klein Blue / persimmon / sage / sunny yellow on warm cream), same pattern as the Seoul maps: Fig. 12 Japan (Enoshima 1, Kamakura 2, Tokyo Opera City 3; Enoden railway + level crossing drawn), Fig. 13 Canada (Lougheed House 1, Heritage Park 2, Rotary Park 3, Quarry Lake 4, Banff 5, Horseshoe Canyon 6, Aurora Lake A 7, Aurora Lake B 8 — both aurora candidates flagged UNRESOLVED, dossier conflict kept open), Fig. 14 Italy (Civita 1, Montalcino 2, Siena & Florence 3, Rome 4; Ep 1 castle is a Civita × Montalcino cross-edit). All five maps are schematic, not to scale; positions are illustrative; coordinates null throughout in the source, no pin guessed. Marker numbers assigned in data/places.json (`map.number`) and i18n en/vi.json places items (`marker`, language-neutral numbers only).
Badge contrast fix: round number badges (.mapnum, .marker-btn) now get their text color from a runtime WCAG luminance check — black #000000 on light fills, white #ffffff on dark fills (Klein Blue). Measured light-theme ratios: pink 11.09:1 black, Klein Blue 10.69:1 white, persimmon 6.02:1 black, sage 6.82:1 black, sunny 11.84:1 black — all pass WCAG AA 4.5:1. Fills unchanged.
i18n: no new keys in i18n/vi.json — parity 4700/4700 (up from 4699: the `rome` places item had no `marker` key; it was added as 4 in both files), empty VI still 35. New/changed inline strings in index.html (CHROME + NEW_UI) were translated EN+VI directly by the builder, v12 precedent: japanMapSpec, canadaMapSpec, italyMapSpec, placesIntro (updated for five maps), unresolvedLabel ("UNRESOLVED" / "CHƯA NGÃ NGŨ"). Correct them here if any read wrong; no Gemini round needed for this section.
Gemini prompt: no new vi.json keys in v13 — nothing to translate.
Data sources: data/places.json (35 places, 5 maps in _meta.maps), data/images.json (24 images, 3 new maps), foundation locations file (18 filming locations, coords null).

## Aurora merge — one resolved aurora lake (2026-12-02)
The two aurora candidates merged into ONE resolved Upper Kananaskis Lake entry (Canada marker 7); the conflict flag and 'unverified' status cleared. Lake Louise kept as its own filmed location (marker 8): Banff / Lake Louise unit, filmed 8–9 Oct 2024 — town, Cascade of Time Garden, pedestrian bridge — NOT the aurora. Tally: JoongAng Ilbo + Calgary Herald + Wikipedia + 4filming + kwaveinsider + vntravellive for Upper Kananaskis Lake vs Korea Times (2026-01-30) for Lake Louise; the remaining Lake Louise claims look like fan/travel roundups conflating on-screen setting with filming location, so the Korea Times claim is recorded as superseded, not erased. Honest limit: Wikipedia and 4filming may be derivative of the same JoongAng/Herald reporting, not fully independent corroboration — strengthened case and clear lean, not definitive proof; no primary source (production/Alberta listing/BTS) yet. Place count stays 35 (the merge rewrote the Lake Louise entry instead of deleting it — there was no third, separate Lake Louise entry to keep). Markers 7/8 unchanged. The artifact's embedded i18n copies were re-synced from the workspace source of truth, which also fixed the 14 null markers (items 17–30) as a side effect. i18n: no new keys — parity 4700/4700; 10 changed strings emptied in VI (places 29/30 name+description, foundation aurora title/note/candidate_a/candidate_b, gaps item, locations conflict_note) for the next Gemini round, empty VI 35 → 45. Chrome strings (canadaMapSpec, crossEditNote, auroraTitle) translated EN+VI directly by the builder, v12/v13 precedent. Canada map Fig. 13: workspace map relabelled (7 Upper Kananaskis Lake with aurora, 8 Lake Louise with plain sky; question marks and centre swirl removed); artifact map had its A/B candidate flags removed. The v13 wording above ('both aurora candidates flagged UNRESOLVED' / 'Neither is picked') is superseded by this section.

## v15 — Responsive images + wsrv.nl caching (2026-12-02)
No new images, no re-generation, no content/style change. Every <img> on the site now carries srcset + sizes, served through wsrv.nl (images.weserv.nl, free image CDN + resize proxy); src stays the local file. URL pattern: https://wsrv.nl/?url=<encodeURIComponent('can-this-love-be-translated.netlify.app/<path>')>&w=<width>&q=80&output=webp. Helpers in index.html: wsrvUrl / wsrvSrcset / wsrvFallback (small <head> script so the fallback exists before any image can error) and respImg(path, cls, alt, widths, sizes, extra) for JS-rendered images; static HTML imgs carry literal srcset/sizes/onerror attributes. Width steps (never upscale beyond source): stills 400/800/1200/1920 (thumbs: still-grid sizes 45vw/250px, scene-card sizes 92vw/380px; detail stills 800/1200/1920 at 92vw/1080px); maps 480/800/1200/1920 (92vw/540px, 2-col grid); plates/sheets 800/1200/1920 (92vw/1080px); poster 400/800/1120 (92vw/460px); movement strip 800/1200/1800/2736 (92vw/1080px); hero 960/1920 (92vw/48vw, preload link updated to the same wsrv URLs). Fallback: onerror="wsrvFallback(this)" drops srcset and loads src (local file on the repo-served site; the inlined data URI in the artifact export), so a wsrv.nl outage never leaves a broken image. Export case: the exporter inlines src as data URIs and leaves absolute wsrv.nl srcset URLs alone, so in the exported HTML the browser picks wsrv.nl variants when online and the inlined src is the offline fallback — but the exported HTML still carries the ~26 MB of inlined src bytes, so the full transfer saving on the live site needs the deploy to use the repo's fetch-based index.html (130 KB) instead of the export as index.html; that is a deploy-packaging follow-up, not part of v15. wsrv.nl limits observed: free, no key; first hit per variant is a cache MISS (cold, ~1.3–2.8 s while it fetches from Netlify), repeat hits are Cloudflare HITs (~0.6 s) with Cache-Control public, max-age=31536000; a bad source URL returns 404. i18n: no new keys — parity 4700/4700, empty VI 45, unchanged.
