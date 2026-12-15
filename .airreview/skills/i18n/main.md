---
name: i18n
description: no hard-coded user-visible text, dictionaries stay in sync
applyTo: "apps/web/**/*.html, apps/web/**/*.ts, apps/web/src/assets/i18n/*.json"
---
# Translations

Dictionaries live in `apps/web/src/assets/i18n/{en,fr,de}.json`, nested by feature.
`en.json` is the source of truth.

## Rules

- No user-visible string is hard-coded in a template or a component. Use the `translate` pipe
  with a key: `{{ 'orders.list.empty' | translate }}`. This covers text nodes, `placeholder`,
  `title`, `aria-label` and notification messages.
- A new key is added to the three files in the same change. A key not yet translated is copied
  verbatim from English, never left out.
- Interpolation uses `{{name}}`, with the parameters passed as an object to the pipe.
- Check whether a key already exists before suggesting a new one. If it does, name it.

## How to check a change

Read each template line in the diff. A sentence in plain text next to lines that use the
`translate` pipe is a hard-coded string. Technical identifiers, CSS classes and enum values are
not user-visible text.

Severity: hard-coded text MAJOR. A key missing in one language MAJOR. Different key order only
NITPICK.
