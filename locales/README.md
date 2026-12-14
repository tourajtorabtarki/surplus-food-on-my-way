# Language packs / بسته‌های زبان

> **Tell us your language — we will prepare it for you.**
> زبان‌تان را بگویید — برایتان آماده می‌کنیم.

Every language is a downloadable pack, prepared **on demand**: you request
your language, we build the pack, review it, publish it, and you download
it in the app — the whole app switches instantly, including right-to-left
layout for Persian, Arabic, Hebrew, Urdu and similar. You do not need to
translate anything or upload any file.

## Request your language

Open an issue with the **Language request** template and just name your
language. That is all. Most-requested languages are prepared first, and
we notify you when your pack is ready to download.

## Files

- `en.json` — source strings (the meaning every pack must preserve)
- `fa.json` — Persian pack (فارسی), first pack, RTL
- `template.json` — blank starting point (side door, see below)
- `schema.json` — machine-checkable pack format

## Side door for contributors (optional)

Community contributors may still propose a pack or corrections: copy
`template.json` to `<tag>.json` (BCP-47 tag, e.g. `es.json`), fill in
`meta` and the strings, keep placeholders like `{minutes}` exactly, plain
text only, and open a pull request. Keys starting with `safety.` are
safety-critical and need a second fluent reviewer before publishing;
until then users see those warnings in English. This is a side door,
never the front door — requesting is enough.

## Found a mistake?

Open an issue with the **Language pack problem** template: language,
pack version, the string key if you know it, what it says, and what it
should say. Safety-string mistakes are urgent and get reverted to
English first, fixed second.

Full design: [`../docs/13-language-packs.md`](../docs/13-language-packs.md).
Status: DESIGN / VISION ONLY — no working app yet.
