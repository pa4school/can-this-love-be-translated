# Can This Love Be Translated?

Camera-movement study site for *Can This Love Be Translated?* (이 사랑 통역 되나요?, Netflix 2026, 12 episodes), in English and Vietnamese.

A hand-drawn, deconstructed-industrial study site: camera movements, episodes with story lines and punchlines, scenes, places and interactive maps, characters and scene sheets, and a VietRisk glossary for the hard translation terms (interpreter vs translator, honorifics, confession, lost in translation, dolly vs zoom).

## What's in here

- `index.html` — the exported single-file site (v5, multi-page with See more detail pages per episode, place and scene)
- `i18n/en.json`, `i18n/vi.json` — EN source and VI translation, same keys; empty VI strings are the keys still to translate
- `prompts.md` — the Gemini prompt for translating only the new keys, plus the VietRisk decisions
- `data/episodes.json` — 12 episodes: headline, story line, punchlines, scenes, stills, coverage status
- `data/scenes.json` — scene records from the study notes (timestamp, beat, setup, camera move, transition)
- `data/stills.json` — the real stills in `assets/real-stills/`, with provenance
- `data/places.json` — places organized by map, Seoul and the international places in the notes
- `data/images.json` — written record of every generated image: prompt, style, colors, usage, caveats
- `assets/illustrations/`, `assets/colorful/`, `assets/sheets/`, `assets/maps/` — generated art, stickers, character/scene sheets, cute Seoul and Myeongdong maps
- `assets/real-stills/` — real frames from the show, curated from the private study notes in `phuanh004/film-craft-lab` (`camera-movement/notes/can-this-love-be-translated/stills/`), used here for study

## Status

- 191 scene records across episodes 1–12; stills in the repo notes total 158, curated here to 25 frames (2 per episode + contact sheet). Full info for all episodes is not yet complete — incomplete episodes are marked `[INCOMPLETE — info not yet in notes]` in the data, never filled in by invention.
- Coordinates are Seoul-centre only where stated; fictional places (Cozy Cafe, Bakery, Flower Shop, Convenience Store, Rainy Neon Street) have no coordinates.
- The Vietnamese version is complete for the original sections; new episode/place/scene keys are empty in `vi.json` and ready for Gemini via `prompts.md`.

## View it

Open `index.html` in a browser, or serve the repo root. EN first, toggle to VI in the page.

## Source

Study notes: `phuanh004/film-craft-lab`, `camera-movement/notes/can-this-love-be-translated/` (private). Hand-drawn style reference: https://github.com/yang0/handraw-style (free to use with attribution).
