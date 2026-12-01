# Prompts — Can This Love Be Translated, vi version

Status 2026-12-01: vi translation COMPLETE for the original sections. User supplied `vietnamese_localization.md`, copied verbatim to `i18n/vi.json`. All 6 VietRisk `viDecision` values filled (see table below). Do not regenerate vi from en unless the user asks.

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
