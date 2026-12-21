# Contributing to ARA 2843 — Time Chronicler · Pyramids

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent. Chronology corrections, calendar expertise, translations and accessibility fixes are welcome.

## Ground rules

- **Local-first:** opening `index.html` must keep working with no account, server, build step or network call. No trackers or remote assets.
- **i18n parity:** every string, date, range and caveat in English, Portuguese and Spanish in the same change. A date that differs by language is a bug.
- **Ranges, not false precision:** give dating ranges with their method (king lists, radiocarbon, Long Count, ceramics, astronomy) and name the calendar system.
- **Ethics:** present Egyptian, Nubian and Maya timekeeping as sophisticated heritage; correct apocalyptic misreadings respectfully; never present fringe redating as equal to scholarly chronology.
- **Small, focused commits** with clear messages.

## Development

1. Open `index.html` in a browser.
2. Edit EN/PT/ES together.
3. Run tests before committing:

   ```bash
   node tests/run.mjs
   ```

   They check required files, banner path, trilingual README parity, role and theme, and enough sourced facts.
4. Keep `docs/guide.md` and `examples/scenarios.md` language sections in step.
5. CI runs `node tests/run.mjs`; GitHub Pages deploys `main`.

## Pull requests

Describe the change, the dating evidence behind it, and confirm tests pass. Flag uncertain translations instead of guessing.

## Reporting problems

Open an issue with file, language, expected and actual behaviour, and the source behind any disputed date.
