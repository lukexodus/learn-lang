# Languages Vault

Dedicated Obsidian vault for `loom braid` language-learning notes and `spool` spaced-repetition cards.

## Layout

- `he/unit-NN/` (symlinked from `~/projects/loom/apps/braid/outputs/he`):
  - `lesson.md` — Constitutional lesson unit (Advance Organizer, Entry Prequestion, Concreteness Fading, Contrast Set, Exit Production Gate)
  - `unit-NN.cards.md` — `spool` flashcard drafts (`status: draft`, deck `Languages::Hebrew-Modern`, FSRS preset `Languages-90%`)
  - `manifest.md` — Run metadata (profile, provider, conversation URL)
- `zh-TW/unit-NN/` (symlinked from `~/projects/loom/apps/braid/outputs/zh-TW`):
  - `lesson.md` — Constitutional lesson unit for Taiwanese Mandarin (Traditional characters, tone-marked pinyin only, zero Bopomofo)
  - `unit-NN.cards.md` — `spool` flashcard drafts (`status: draft`, deck `Languages::Mandarin-TW`, FSRS preset `Languages-90%`, Kokoro offline neural TTS)
  - `manifest.md` — Run metadata

## Spool Handoff Workflow

1. Review & approve drafts: `anki-triage <lang>/unit-NN/unit-NN.cards.md`
2. Sync approved cards to Anki (with offline TTS + `obsidian://open` backlinks): `anki-sync-md <lang>/unit-NN/unit-NN.cards.md`
