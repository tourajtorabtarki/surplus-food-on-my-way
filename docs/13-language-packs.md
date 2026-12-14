# Language Packs — هر زبان، بستهٔ خودش

**STATUS: DESIGN / VISION ONLY — NOT IMPLEMENTED, NOT VALIDATED.**
This document specifies the language-pack system. No app exists yet; nothing
here claims a working iOS/Android/web client. Novelty: UNKNOWN.
Patentability: UNKNOWN. Success has NOT been declared.

## The idea (Touraj, 2026-12-14)

The app does not ship with one fixed language and does not embed a translator.
Every language is a separate, downloadable **language pack** — and the model
is **demand-first**, not contributor-upload-first:

> **Tell us your language — we will prepare it for you.**
> زبان‌تان را بگویید — برایتان آماده می‌کنیم.

1. A user requests their language — one tap in-app (future) or the
   **Language request** issue form in this repository today. No file,
   no translation work, no technical skill asked of the user.
2. We build the pack on demand, quickly, from `locales/en.json`.
3. We review it — lightly for ordinary strings, strictly for safety strings
   (see the safety gate below; a requested pack is never rushed past it).
4. The approved pack is published to the pack registry and the requester
   is notified.
5. The user downloads the pack inside the app and the whole app switches to
   that language immediately. Done. Every later speaker of that language
   simply downloads the same pack.

Demand decides the order: the most-requested language is prepared next.
Community contributors may still propose a pack or corrections via pull
request, but that is a side door, never the front door — nobody should
have to build their own language pack to use the app in their language.

Problems found later are reported as issues and fixed in the next pack
version. Build first, listen, repair — but never ship an unreviewed
safety string.

## What a pack is

One UTF-8 JSON file per language, named by BCP-47 language tag:
`locales/en.json` (source of truth), `locales/fa.json` (Persian, first
community pack), `locales/es.json`, `locales/ar.json`, …

```json
{
  "meta": {
    "language": "fa",
    "name_native": "فارسی",
    "name_english": "Persian",
    "direction": "rtl",
    "pack_version": "1.0.0",
    "source_version": "1.0.0",
    "contributors": ["..."],
    "status": "community"
  },
  "strings": {
    "app.name": "در مسیر من",
    "action.accept": "قبول می‌کنم"
  }
}
```

Rules:

- **Keys never change meaning.** A key is a permanent ID. If the English
  wording changes meaning, a new key is created and the old one deprecated.
- **Missing key = fall back to English**, never a blank screen, never a raw
  key shown to a user. The app reports coverage % per pack.
- **Placeholders** use `{name}` syntax and must survive translation exactly:
  `{minutes}`, `{distance}`, `{count}`. A pack that drops or renames a
  placeholder fails automated validation.
- **No HTML, no links, no code** in strings. Plain text only. This is what
  makes community packs safe to download.
- Plural forms: keys may carry `.one` / `.other` suffixes where a language
  needs them; the schema lists which keys support plurals.

## Direction, dates, units — not just words

Switching language switches the whole presentation, instantly, in-app:

- `direction: "rtl"` flips layout (Persian, Arabic, Hebrew, Urdu…);
  `"ltr"` otherwise. No restart, no re-login.
- Numbers, dates and times follow the pack's locale conventions.
- Units follow user preference, defaulted by locale (kg/g vs lb/oz,
  km vs miles). Units are a user setting, not a translation choice.
- Food examples and category names are localized strings like any other;
  the underlying food-safety category IDs never change.

## The safety-string gate (non-negotiable)

Keys beginning with `safety.` are **safety-critical**: allergen warnings,
temperature/time limits, "do not eat", sealed-only rules, handoff checks.
One wrong word here can hurt someone.

- Safety strings are **never auto-published**. Each one needs review by a
  second fluent speaker plus a check against the English source meaning
  before the pack version is published.
- If a safety string is untranslated or under review, the app shows the
  English safety string (with the rest of the UI in the user's language).
  A mixed-language warning is better than a wrong warning.
- Automated checks flag any safety string that differs from the previously
  approved version, so a quiet edit cannot slip through in a large update.
- Ordinary strings (buttons, labels, explanations) use light review:
  automated validation + one maintainer glance. Speed there is a feature.

Language and culture are free. Safety is locked.

## Request → we prepare → review → publish → download

| Stage | What happens | Who |
|---|---|---|
| Request | User names their language via the **Language request** issue form (today) or one tap in-app (future). That is all we ask of them | User |
| Prepare | We build `locales/<tag>.json` on demand from the English source, in request order — most-requested first | Us |
| Automated validation | JSON parses; meta complete; placeholders intact; no HTML/links; coverage % computed; safety strings diffed | CI |
| Review | Ordinary strings: light review. Safety strings: second fluent reviewer required before they replace English | Maintainers + community reviewers |
| Publish | Pack is versioned, added to the pack registry index the app reads, and the requester is notified | Maintainers |
| Download | User picks the language in-app; pack downloads (small JSON, works offline after); UI switches instantly incl. RTL/LTR | User |
| Update | App checks pack version; updates download in background; user can pin/rollback a pack version | App |

Side door (optional): community contributors may still submit a pack or
corrections by pull request using `locales/template.json`. Same validation,
same safety gate. But the front door is the request: tell us your language,
we prepare it for you.

No account is required to download a pack. No pack may contain tracking,
advertising, or sponsored wording; a pack that does is removed from the
registry (old versions stay in git history — history is never rewritten).

## Versioning

- `pack_version` — semantic version of the translation itself
  (fix = patch, new strings = minor, meaning change = major).
- `source_version` — version of `en.json` the pack was translated from.
  If English gains keys, older packs still work via fallback; coverage %
  simply drops until updated.
- The app refuses a pack whose schema major version it does not understand,
  and says so in the user's current language.

## Reporting problems

Users will find mistakes. That is expected and welcome:

- In-app (future): long-press any text → "Report translation problem" →
  pre-filled issue with language, pack version, string key, screenshot
  optional. No personal data attached.
- On GitHub now: use the **Language pack problem** issue template
  (`.github/ISSUE_TEMPLATE/language-pack-problem.md`).
- Safety-string problems are labelled `safety` and treated as urgent:
  the faulty string is reverted to English in the registry first,
  fixed second.

## What this does not solve (honest list)

- A pack can be fluent and still culturally wrong (food names, politeness,
  forms of address). Community review bounds this; it does not eliminate it.
- Rare languages may wait long for a second safety reviewer. Their users
  get English safety strings meanwhile — a real cost, stated openly.
- Machine-translated packs are allowed only if labelled
  `"status": "machine"` in meta and shown as such in-app; safety strings
  in machine packs still require human review before they replace English.
- This is a specification. Until an app and registry exist, packs in
  `locales/` are design artifacts and a starting corpus, not a product.

Reality is the final judge.
