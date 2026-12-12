# Selectable languages and a small language detector

## Goal

The user chooses which languages ChatReader reads (pt, en, es, fr, it to start). The release zip stops
shipping the 75-language `lingua` detector, which is 166 MB of the 220 MB zip, and ships a ~1 MB detector.

## Non-goals

- An installer or a pick-at-install screen. Language choice is a setting (settings page and the
  first-run checklist).
- Japanese, Chinese, Hindi: they need different text handling and the maintainer cannot verify the output.
- Any extra download: the Kokoro voice file and the bundled espeak data already cover these languages.

## Design

### Language table (`src/chatreader/languages.py`, new)

One dataclass per language, one dict `LANGUAGES` keyed by ISO code:

| field | meaning |
|---|---|
| `name` | label in the UI (own language: "Português") |
| `kokoro` | Kokoro/espeak language code (`pt-br`, `en-us`, `es`, `fr-fr`, `it`) |
| `voice_prefix` | first letters of Kokoro voice ids (`p`, `a`+`b`, `e`, `f`, `i`) |
| `default_voice` | `pf_dora`, `af_heart`, `ef_dora`, `ff_siwis`, `if_sara` |
| `says` | "disse", "says", "dijo", "dit", "ha detto" |
| `laugh` | "há há", "ha ha", "ja ja", "ha ha", "ah ah" |
| `events` | the sub / bits / raid / gift / superchat / member phrases now in `announce.py` |

`tts.LANG_CODE`, the voice-prefix map in `KokoroTTS.voices`, `lang.spoken_text`, `emotes._LAUGH` and
`announce.py` read this table instead of hard-coded pt/en branches.

### Config

- New `languages: list[str] = ["pt", "en"]` (validated: non-empty, subset of `LANGUAGES`).
- New `voice_es`, `voice_fr`, `voice_it` next to the existing `voice_pt`, `voice_en`
  (same `VOICE_NAME_RE` validation). Existing `config.toml` files load unchanged.
- `default_lang` must be one of `languages`.
- A config with unknown language codes in `languages` is treated like any invalid config (moved to `.bad`).

### Detection (`lang.py`)

- Replace `lingua` with `fasttext-predict` (wheel ~0.2 MB) and the `lid.176.ftz` model (938 KB),
  committed at `src/chatreader/data/lid.176.ftz` (CC BY-SA 3.0, added to `THIRD_PARTY_NOTICES.txt`).
- `detect_lang(text, enabled, default)`: one enabled language returns it with no model call; otherwise
  score the text, keep only the enabled languages, return the best if its share of the enabled languages'
  total probability is at least 0.7, else `default`. Texts under 12 characters return `default`, as today.
- The model loads lazily on first use (not at import), so `--check` and tests stay fast.

### TTS (`tts.py`)

- `voices()` and `voices_ok` are keyed by the enabled languages. `reload` validates one voice per enabled
  language. `synth` uses `LANGUAGES[lang].kokoro`.

### Settings page

- A "Languages" section with one checkbox per language (at least one must stay on).
- The two hard-coded voice rows become one row per enabled language (voice picker and preview button),
  built by `settings.js` from the table the server sends in `/api/config` (`languages_available`).
- The default-language buttons list only enabled languages.
- First-run checklist: a "Languages" item, done once the user has saved the settings once.

### Packaging and docs

- `chatreader.spec`: drop `lingua` from `collect_all`; add `fasttext` and the data file.
- Version `0.2.0` (`pyproject.toml`, `docs/STATUS.md`, `README.md` status line), `docs/CONFIGURATION.md`,
  `docs/GUIDE.md`, `THIRD_PARTY_NOTICES.txt`, `docs/LICENSES.md`.
- `selfcheck.language_step` keeps its English sentence check on the new detector.

## Testing

- Table-driven tests: each language produces a valid Kokoro code, a voice prefix, phrases for every event kind.
- Detection: fixed sample lines per language (pt, en, es, fr, it), including short and mixed chat lines;
  one enabled language skips the model; a language not enabled is never returned.
- Before `lingua` is removed, a one-off comparison script runs both detectors over the same pt/en lines
  and the differences are reviewed. The script is not shipped.
- Config: old `config.toml` (only `voice_pt`, `voice_en`) loads; bad `languages` values are rejected.
- Settings server test: `/api/config` round-trips `languages` and `voice_<code>`.
- Build: `ChatReader.exe --check` passes and the zip no longer contains `lingua`.

## Risks

- The new detector may misjudge short or mixed Portuguese/English chat lines. Mitigation: the comparison above
  and the unchanged "short text uses `default_lang`" rule.
- Event phrases and laugh text in es, fr and it are written by the assistant and not proofread. Decision
  (maintainer): they ship marked "beta" in the UI (a `beta: bool` field in the language table, shown as a
  "beta" tag next to the language name).
- A larger settings page. Mitigation: the voice rows are generated from one table, not hand-written per language.
