# Language packs / بسته‌های زبان

Every language is a downloadable pack. Pick your language in the app,
the pack downloads, and the whole app switches instantly — including
right-to-left layout for Persian, Arabic, Hebrew, Urdu and similar.

## Add your language (5 steps)

1. Copy `template.json` to `<tag>.json` using your BCP-47 language tag
   (e.g. `es.json`, `ar.json`, `tr.json`).
2. Fill in `meta` (set `direction` to `rtl` if your language is
   right-to-left) and translate the strings. Leave a string empty if you
   are unsure — the app falls back to English for that string.
3. Keep placeholders exactly as they are: `{minutes}`, `{distance}`,
   `{percent}`. Plain text only — no HTML, no links.
4. Keys starting with `safety.` are safety-critical. Translate them with
   extra care; a second fluent speaker must review them before publishing.
   Until then, users see those warnings in English.
5. Open a pull request. Automated checks validate the file against
   `schema.json`; maintainers review and publish it to the pack registry.

## Files

- `en.json` — source strings (the meaning every pack must preserve)
- `fa.json` — Persian pack (فارسی), first community pack, RTL
- `template.json` — blank starting point for new languages
- `schema.json` — machine-checkable pack format

## Found a mistake?

Open an issue with the **Language pack problem** template: language,
pack version, the string key if you know it, what it says, and what it
should say. Safety-string mistakes are urgent and get reverted to
English first, fixed second.

Full design: [`../docs/13-language-packs.md`](../docs/13-language-packs.md).
Status: DESIGN / VISION ONLY — no working app yet.
