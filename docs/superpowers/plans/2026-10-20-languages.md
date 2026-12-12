# Selectable Languages Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let the user enable pt, en, es, fr, it (es/fr/it marked beta), and replace the 166 MB `lingua` detector with a ~1 MB fastText detector so the release zip drops from ~220 MB to ~55 MB.

**Architecture:** One table (`languages.py`) holds everything that differs per language. Config, detection, TTS, announcements, emotes and the settings page read it instead of hard-coding pt/en. Detection scores a message with fastText and picks the best of the *enabled* languages.

**Tech Stack:** Python 3.12, `fasttext-predict` (wheel), `lid.176.ftz` model, kokoro-onnx, FastAPI, vanilla JS settings page, PyInstaller, pytest (`uv run pytest -q`).

**Spec:** `docs/superpowers/specs/2026-10-20-languages-design.md`

**Branch:** work on `feat/languages`, created from `feat/emotes`.

## Global Constraints

- Default `languages = ["pt", "en"]`; an existing `config.toml` with only `voice_pt`/`voice_en` loads unchanged.
- Kokoro codes: pt `pt-br`, en `en-us`, es `es`, fr `fr-fr`, it `it`. Default voices: `pf_dora`, `af_heart`, `ef_dora`, `ff_siwis`, `if_sara`. Voice-name prefixes: pt `p`, en `ab`, es `e`, fr `f`, it `i`.
- `says`: pt "disse", en "says", es "dijo", fr "dit", it "ha detto". `laugh`: pt "há há", en "ha ha", es "ja ja", fr "ha ha", it "ah ah".
- es, fr, it are `beta=True`; pt, en are not.
- Detection: texts under 12 characters return `default`; share threshold 0.7 among enabled languages; one enabled language never calls the model.
- No new download at run time; the model file is bundled at `src/chatreader/data/lid.176.ftz`.
- Version becomes `0.2.0`. Do not commit the spec or this plan (the repo dropped planning docs).
- Deviation from the spec: the "first-run checklist languages item" is dropped (it needs a persisted flag and would show forever for users who keep the defaults). The Languages section sits in Settings.

## Review Focus

- Spanish text while only pt/en are enabled: returns the better of pt/en (or `default` below 0.7), never `es`.
- `default_lang` not in `languages`, empty `languages`, unknown code in `languages`: rejected by `validate`.
- Detector model file missing or unreadable: `detect_lang` returns `default` and logs once, never crashes the message path.
- Text with newlines or only digits/punctuation: no exception from fastText.
- A language is disabled while its `voice_<code>` is invalid: no warning and no failure (only enabled languages are validated at TTS reload).
- Per-viewer voices pick from the voice pool of the *detected* language only.

---

### Task 1: Language table

**Files:**
- Create: `src/chatreader/languages.py`
- Test: `tests/test_languages.py`

**Interfaces:**
- Produces:
  - `@dataclass(frozen=True) class Language: code: str; name: str; kokoro: str; voice_prefixes: str; default_voice: str; says: str; laugh: str; events: dict[str, Callable[[str], str]]; beta: bool`
  - `LANGUAGES: dict[str, Language]` (insertion order pt, en, es, fr, it), `DEFAULT_LANGUAGES: list[str] = ["pt", "en"]`
  - `Language.name` is the language's own name: "Português", "English", "Español", "Français", "Italiano".

- [ ] **Step 1: Write failing tests** in `tests/test_languages.py`: `test_every_language_has_every_event_kind` (for each language and each kind in `("bits","subs","gifts","raids","superchat","members")`, `events[kind]("3")` is a non-empty str); `test_values_match_spec` (asserts the Global Constraints values for all five codes, including `beta`); `test_pt_en_phrases_unchanged` (`LANGUAGES["pt"].events["bits"]("1") == "doou 1 bit"`, `["en"].events["raids"]("5") == "is raiding with 5 viewers"`, `["pt"].events["subs"]("") == "se inscreveu"`).
- [ ] **Step 2: Run** `uv run pytest tests/test_languages.py -q`; expect ImportError.
- [ ] **Step 3: Implement** `languages.py`. Move the pt and en phrase lambdas verbatim from `announce.py` (leave `announce.py` for Task 4). Spanish: bits `donó {n} bit`+`s` unless n=="1"; subs `se suscribió` / `renovó su suscripción, {n} meses`; gifts `regaló {n} ` + `suscripción`/`suscripciones` (singular when n=="1"); raids `hizo una raid con {n} personas`; superchat `envió {n}`; members `se hizo miembro`. French: bits `a envoyé {n} bit`+`s` unless "1"; subs `s'est abonné` / `s'est réabonné, {n} mois`; gifts `a offert {n} ` + `abonnement`/`abonnements`; raids `arrive en raid avec {n} personnes`; superchat `a envoyé {n}`; members `est devenu membre`. Italian: bits `ha donato {n} bit`; subs `si è iscritto` / `ha rinnovato l'iscrizione, {n} mesi`; gifts `ha regalato {n} ` + `iscrizione`/`iscrizioni`; raids `fa un raid con {n} persone`; superchat `ha inviato {n}`; members `è diventato membro`. "subs" with empty `n` means the first-time phrase, as in pt/en.
- [ ] **Step 4: Run** the new test file; expect PASS.
- [ ] **Step 5: Commit** `feat: language table`.

### Task 2: Config

**Files:**
- Modify: `src/chatreader/config.py` (fields near `voice_pt`; `validate`)
- Test: `tests/test_config.py`, `tests/test_review_fixes.py` (only if they assert the old messages)

**Interfaces:**
- Consumes: `LANGUAGES`, `DEFAULT_LANGUAGES` from Task 1.
- Produces: `Config.languages: list[str]`, `Config.voice_es/voice_fr/voice_it: str` (defaults from the table), `Config.voices(self) -> dict[str, str]` returning `{code: getattr(self, f"voice_{code}")}` for each code in `self.languages`.

- [ ] **Step 1: Write failing tests** in `tests/test_config.py`: `test_languages_default` (`Config().languages == ["pt","en"]`, `Config().voices() == {"pt":"pf_dora","en":"af_heart"}`); `test_languages_validation` parametrized: `[]`, `["xx"]`, `["pt","pt"]` (duplicates are rejected), `["es"]` with `default_lang="pt"` → error naming `default_lang`; `["es"]` with `default_lang="es"` → no errors; `test_old_config_file_loads` (write a TOML with only `voice_pt="pm_alex"` and `default_lang="en"`; `load_config` returns it with `languages == ["pt","en"]`); `test_voice_names_validated_for_all_languages` (`voice_it="../x"` is an error).
- [ ] **Step 2: Run** them; expect FAIL.
- [ ] **Step 3: Implement.** Add the fields after `voice_en`, add `voices()`, and in `validate` replace the `default_lang not in ("pt","en")` check and the `("voice_pt","voice_en")` loop with checks driven by `LANGUAGES` (validate every `voice_<code>` that exists, enabled or not).
- [ ] **Step 4: Run** `uv run pytest tests/test_config.py tests/test_review_fixes.py tests/test_config_keys.py -q`; expect PASS.
- [ ] **Step 5: Commit** `feat: languages and per-language voices in config`.

### Task 3: fastText detector (replaces lingua)

**Files:**
- Create: `src/chatreader/data/lid.176.ftz` (download from `https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.ftz`, 938013 bytes)
- Modify: `src/chatreader/lang.py`, `src/chatreader/controller.py` (2 call sites), `src/chatreader/selfcheck.py:27`, `pyproject.toml`
- Test: `tests/test_lang.py`

**Interfaces:**
- Consumes: `LANGUAGES` (Task 1), `Config.languages`.
- Produces: `detect_lang(text: str, enabled: list[str], default: str) -> str`; `spoken_text(msg, lang, announce)` now uses `LANGUAGES[lang].says` (event path still calls `announce.event_text` for now).

- [ ] **Step 1: Comparison first (throwaway, in the scratchpad, not committed).** With `lingua` still installed and `fasttext-predict` added via `uv add fasttext-predict`, run both detectors over ~40 pt/en chat lines (include short, slangy, mixed pt+en, and emote-laden lines) and list every line where they disagree. Review the list; if fastText is clearly worse on common chat lines, stop and report to the maintainer before continuing.
- [ ] **Step 2: Write failing tests** in `tests/test_lang.py` (replace the old three detection tests): one sample line per language (pt, en, es, fr, it) detected with `enabled=["pt","en","es","fr","it"]`; `test_only_enabled_languages_returned` (Spanish line with `["pt","en"]` returns `"pt"` or `"en"`, never `"es"`); `test_single_language_skips_model` (monkeypatch the model loader to raise; `detect_lang("anything goes here", ["es"], "es") == "es"`); `test_short_text_uses_default`; `test_newlines_and_symbols_do_not_raise` (`"hola\nque tal amigo"`, `"12345 67890 !!!"`); `test_missing_model_returns_default` (monkeypatch the model path to a missing file; returns `default`). Keep the `spoken_text` tests, add one for `es` ("alice dijo: hola").
- [ ] **Step 3: Run** `uv run pytest tests/test_lang.py -q`; expect FAIL.
- [ ] **Step 4: Implement** `lang.py`: lazy `_model()` that loads `Path(__file__).parent / "data" / "lid.176.ftz"` once (cache; on failure log a warning once and cache `None`); `detect_lang` as in Global Constraints (newlines replaced by spaces; `predict(text, k=-1)`; keep `__label__xx` entries whose code is in `enabled`; best share = prob / sum(enabled probs)). Update the two `detect_lang(...)` calls in `controller.py` to pass `cfg.languages` (`self.cfg.languages` in `speak_test`). Update `selfcheck.language_step` to call `detect_lang(<same English sentence>, ["pt","en"], "pt")`. In `pyproject.toml` replace `lingua-language-detector` with `fasttext-predict`; run `uv lock`.
- [ ] **Step 5: Run** `uv run pytest -q`; expect PASS (fix `test_controller.py fakes if they patch `detect_lang`).
- [ ] **Step 6: Commit** `feat: fastText language detector replaces lingua`.

### Task 4: Announcements and emotes from the table

**Files:**
- Modify: `src/chatreader/announce.py`, `src/chatreader/emotes.py`
- Test: `tests/test_stream_events.py`, `tests/test_emotes.py`

**Interfaces:**
- Consumes: `LANGUAGES`.
- Produces: unchanged signatures `event_text(msg, lang)` and `speak_emotes(text, lang)`, now table-driven for all five languages.

- [ ] **Step 1: Write failing tests:** in `tests/test_emotes.py` parametrize laugh output for all five languages (`speak_emotes("KEKW", code) == LANGUAGES[code].laugh`); in `tests/test_stream_events.py` add `event_text(Msg(..."bits","5"...), "es")` and `"fr"`, `"it"` checks that start with the user name and contain "5".
- [ ] **Step 2: Run;** expect FAIL (KeyError / wrong text).
- [ ] **Step 3: Implement:** `event_text` uses `LANGUAGES[lang].events[msg.kind](msg.detail)`; delete `_PT`/`_EN` from `announce.py`. In `emotes.py` replace `_LAUGH` with `LANGUAGES[lang].laugh`.
- [ ] **Step 4: Run** `uv run pytest -q`; expect PASS.
- [ ] **Step 5: Commit** `feat: announcements and laughs come from the language table`.

### Task 5: TTS and controller for any enabled language

**Files:**
- Modify: `src/chatreader/tts.py`, `src/chatreader/controller.py` (`apply_config` reload condition, `snapshot` fallback)
- Test: `tests/test_tts.py`, `tests/test_controller.py`

**Interfaces:**
- Consumes: `LANGUAGES`, `Config.languages`, `Config.voices()`.
- Produces: `KokoroTTS.voices() -> dict[str, list[dict]]` keyed by **every** language in `LANGUAGES` (so the settings page can offer a voice before the language is saved); `KokoroTTS.voices_ok -> dict[str, bool]` keyed by the *enabled* languages; `synth(text, lang, voice)` uses `LANGUAGES[lang].kokoro`; `tts.LANG_CODE` is removed.

- [ ] **Step 1: Write failing tests** in `tests/test_tts.py`: update the existing expectations at `tests/test_tts.py:100,141,149` to the new key sets; add `test_synth_uses_language_code` (cfg `languages=["es","en"]`, fake Kokoro exposing `ef_dora`, `af_heart`; `synth("hola","es")` records lang `"es"`); `test_disabled_language_voice_not_validated` (cfg `languages=["en"]`, `voice_pt="zz_nope"` → no warning, `voices_ok == {"en": True}`); `test_voices_groups_by_prefix` (fake voices `pf_dora, ef_dora, ff_siwis, if_sara, bm_george` map to pt, es, fr, it, en). In `tests/test_controller.py`: `test_apply_config_reloads_tts_when_languages_change`.
- [ ] **Step 2: Run;** expect FAIL.
- [ ] **Step 3: Implement** in `tts.py`: derive the prefix→language map from `LANGUAGES[*].voice_prefixes`; loop `reload` over `cfg.voices().items()`; `voices()`/`_voices_ok` keyed as above. In `controller.apply_config` reload when `(new.speed, new.voices())` differs from the old or `new.languages != old.languages`; `snapshot()` fallback becomes `{c: False for c in cfg.languages}`. Grep `src/chatreader/web/*.js` for `voices` and fix any hard-coded `pt`/`en` use found there.
- [ ] **Step 4: Run** `uv run pytest -q`; expect PASS.
- [ ] **Step 5: Commit** `feat: speak any enabled language`.

### Task 6: Settings page

**Files:**
- Modify: `src/chatreader/server.py` (new route), `src/chatreader/web/app.html` (Voices card, ~lines 117-145), `src/chatreader/web/settings.js`, `tests/test_server.py:347`
- Test: `tests/test_server.py`

**Interfaces:**
- Consumes: `LANGUAGES`, `/api/voices` (all languages), `Config.languages`.
- Produces: `GET /api/languages` → `[{"code","name","beta"}]` in table order.

- [ ] **Step 1: Write failing tests** in `tests/test_server.py`: `test_languages_endpoint` (5 entries, first is `{"code":"pt","name":"Português","beta":false}`, `es` has `beta` true); `test_config_roundtrips_languages_and_voices` (PUT with `languages=["pt","es"]`, `default_lang="es"`, `voice_es="ef_dora"` returns 200 and GET returns them); `test_put_rejects_default_lang_not_enabled` (422). Update the `_ids` expectation at line 347 to the new element ids below.
- [ ] **Step 2: Run;** expect FAIL.
- [ ] **Step 3: Implement the route** (`@app.get("/api/languages")`, built from `LANGUAGES`, no callback needed).
- [ ] **Step 4: Implement the page.** In `app.html` replace the default-language buttons and the two voice rows with three empty containers: `<div id="lang-checks">` (a "Languages" row), `<div id="default-lang" class="field seg">`, `<div id="voice-rows">`. In `settings.js`, fetch `/api/languages` together with `/api/voices` and `/api/config`; build: one toggle button per language in `#lang-checks` (adds/removes the code in `state.languages`, refuses to remove the last one, drops `default_lang` to the first remaining language if it was removed; label gets a small "beta" tag when `beta`); default-language buttons only for enabled languages; one voice row per enabled language reusing the existing grouped `<select>` + preview button logic (`fillVoices` generalised from the `["pt","en"]` loop; element ids stay `voice_<code>`, wrapper `wrap-voice_<code>`); `SAMPLES` gets one short test sentence per language ("Hola, esta es una prueba de voz." / "Bonjour, ceci est un test de voix." / "Ciao, questa è una prova della voce."); the status-flash text uses the language's name. Rebuild the dynamic parts inside `refresh()` so unsaved checkbox changes show immediately.
- [ ] **Step 5: Run** `uv run pytest -q`; expect PASS. Then start `uv run python -m chatreader --home <scratch dir>` and check in the built-in browser at `http://127.0.0.1:8765/settings`: enabling Español adds a voice row and a "beta" tag, the last language cannot be unchecked, Save persists, a restart keeps the choice, no console errors.
- [ ] **Step 6: Commit** `feat: choose languages in settings`.

### Task 7: Packaging, docs, version, build

**Files:**
- Modify: `packaging/chatreader.spec` (drop `lingua` from `collect_all`; add `collect_all("fasttext")` and the data file `(str(root/"src"/"chatreader"/"data"), "chatreader/data")`), `tests/test_packaging.py:43`, `THIRD_PARTY_NOTICES.txt` (remove lingua, add fasttext-predict MIT and the lid.176 model CC BY-SA 3.0 with the source URL), `docs/LICENSES.md`, `docs/CONFIGURATION.md` (`languages`, `voice_es/fr/it`), `docs/GUIDE.md` and `docs/DEVELOPMENT.md:47` (detector wording), `docs/STATUS.md` (version 0.2.0, test counts, the speed and "kkkk" notes still true), `README.md` status line and feature bullet, `pyproject.toml` version `0.2.0`

**Interfaces:**
- Consumes: everything above.
- Produces: `dist/ChatReader-0.2.0-win64.zip` and its `.sha256`.

- [ ] **Step 1: Update the packaging test** at `tests/test_packaging.py:43` (`"lingua"` → `"fasttext"`), run `uv run pytest tests/test_packaging.py -q`; expect FAIL, then make the spec and notices edits above; expect PASS.
- [ ] **Step 2: Docs and version** edits listed above (only these files; no new docs). `README.md` already has uncommitted edits from the maintainer: stage only your own hunks (`git add -p` is unavailable, so build the staged blob with `git show HEAD:README.md`, apply your edit, and `git update-index --cacheinfo`).
- [ ] **Step 3: Build** `uv run --group build python packaging/build.py`; expect a zip of roughly 55 MB; if larger than 80 MB, list the biggest entries and report before continuing.
- [ ] **Step 4: Verify the build.** `dist/ChatReader/ChatReader.exe --check` exits 0 and `check-result.json` shows every step OK; the zip contains no `lingua` entries and does contain `chatreader/data/lid.176.ftz`; delete the stale `dist/ChatReader-0.1.0-win64.zip*`. Run the exe against a scratch `--home` and confirm `/settings` and `/overlay` return 200.
- [ ] **Step 5: Full suite** `uv run pytest -q` passes.
- [ ] **Step 6: Commit** `chore: release 0.2.0`. Write release notes (features, size drop, es/fr/it beta, unsigned build) to the scratchpad. Publishing to GitHub (tag, release upload) is done only after the maintainer confirms.
