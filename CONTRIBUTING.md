# Contributing to ARA 2921 · Organizer · Furniture

Thanks for helping improve this local-first, trilingual (EN/PT/ES) organizer for storage furniture: wardrobes, shelves, drawers, sideboards and benches.

## Ground rules
- **Local-first, always.** No accounts, tracking, analytics, remote fonts or network calls. The page must work offline from a plain `index.html` file, and inventories of people's homes must never leave the device.
- **i18n parity.** Every user-facing string exists in English, Português (pt-BR) and Español with the same meaning. New organizing tips land in all three languages, and `README.md`, `README.pt-BR.md` and `README.es.md` stay in step.
- **Use what people own.** Prefer dividers, hooks and relabelling over buying new furniture. Always flag anchoring tall pieces and weight limits on shelves.
- **Accessibility.** Keyboard navigation, visible focus, contrast and readable type in every change.

## Before you commit
Run the tests with Node 20 or newer:

```sh
node tests/run.mjs
```

All checks must pass; CI (`.github/workflows/ci.yml`) runs the same command on push and pull requests.

## Making changes
1. Small, descriptive commits (for example, `Add entryway shoe-cabinet workflow in EN/PT/ES`).
2. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behaviour changes.
3. Add a `CHANGELOG.md` entry under Unreleased.
4. Never commit personal data: no real inventories, addresses or photos of private homes.

## Reporting issues
Name the furniture piece, the room, the language selected, and expected versus actual behaviour. Counts of shelves, drawers and categories help more than photos.
