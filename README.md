# Can This Love Be Translated?

Camera-movement study site for *Can This Love Be Translated?* (이 사랑 통역 되나요?, Netflix 2026, 12 episodes), in English and Vietnamese.

A hand-drawn, deconstructed-industrial study site: camera movements, episodes with story lines and punchlines, scenes, places and interactive maps, characters and scene sheets, and a VietRisk glossary for the hard translation terms (interpreter vs translator, honorifics, confession, lost in translation, dolly vs zoom).

## What's in here

- `index.html` — multi-page study site (Foundation dossier, 12 episodes, 191 scenes, 159 stills, 35 places + interactive maps, lazy-loaded VI i18n)
- `i18n/en.json`, `i18n/vi.json` — EN source and VI translation, same keys; empty VI strings fall back to EN (288 new v9 strings await Gemini translation)
- `prompts.md` — the Gemini prompt for translating only the new keys, plus the VietRisk decisions
- `data/episodes.json` — 12 episodes: headline, story line, punchlines, scenes, stills, coverage status
- `data/scenes.json` — 191 scene records from the study notes (timestamp, beat, setup, camera move, transition)
- `data/stills.json` — 159 still records (158 real stills + contact sheet) in `assets/real-stills/`, with provenance
- `data/places.json` — 35 places (17 story/map places + 18 foundation filming locations)
- `data/foundation.json` — production dossier, reception data, data gaps, aurora lake (resolved to Upper Kananaskis Lake), Hong sisters profile, 18 filming locations
- `data/images.json` — written record of every generated image: prompt, style, colors, usage, caveats
- `assets/illustrations/`, `assets/colorful/`, `assets/sheets/`, `assets/maps/` — generated art, stickers, character/scene sheets, cute Seoul and Myeongdong maps
- `assets/real-stills/` — real frames from the show, curated from the private study notes in `phuanh004/film-craft-lab` (`camera-movement/notes/can-this-love-be-translated/stills/`), used here for study

## Status

- 191 scene records across episodes 1–12; 158 real stills + 1 contact sheet (24 featured + contact sheet on home; all 159 browsable on `#/stills`). Incomplete episodes are marked `[INCOMPLETE — info not yet in notes]` in the data, never filled in by invention.
- Coordinates are Seoul-centre only where stated; fictional places and unverified filming locations have no coordinates.
- Core/episodes/scenes VI translations are complete; 288 new v9 strings (`foundation`, 133 new `stills`, 18 `places`, 6 UI keys) are empty in `vi.json` and ready for Gemini via `prompts.md`.

## View it

Serve the repo root over HTTP (required for `fetch()` of `data/*.json` and `i18n/*.json`), e.g. `python3 -m http.server`, then open `http://localhost:8000/`. EN first, toggle to VI in the page.

## Source

Study notes: `phuanh004/film-craft-lab`, `camera-movement/notes/can-this-love-be-translated/` (private). Hand-drawn style reference: https://github.com/yang0/handraw-style (free to use with attribution).
