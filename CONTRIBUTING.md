# Contributing to ARA 2772 — Wildlife Chronicler · Horses

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for chronicling horses.

## Ground rules
- **Local-first:** the page must work offline from `index.html` with no account, tracking, external fonts or network calls. Chronicle notes belong on the writer's device.
- **i18n parity:** every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning. Update all three languages and the three READMEs together.
- **Honest storytelling:** separate observation from inference, mark uncertain identities provisional, and never invent animal thoughts or stage encounters.
- **Wildlife ethics:** never encourage approaching, feeding, chasing or publishing precise sensitive locations of horses, especially mares with foals.
- **Accessibility:** keep keyboard navigation, visible focus, sufficient contrast and meaningful labels.

## Development
1. Open `index.html` directly in a browser, or serve the folder with any static file server.
2. Make focused changes; keep the single-page structure and avoid build steps or dependencies.
3. Run the test suite before committing:

```bash
node tests/run.mjs
```

4. Confirm tests pass and manually check EN, PT and ES text, `docs/guide.md` and `examples/scenarios.md`.

## Commits and pull requests
- Use clear, imperative commit messages.
- One logical change per commit; update `CHANGELOG.md` for user-visible changes.
- Describe what changed, why, and how you tested it, including the `node tests/run.mjs` result.

## Português
Mantenha o projeto local-first e offline, com paridade EN/PT/ES e crônicas honestas. Rode `node tests/run.mjs` antes de enviar e nunca incentive aproximação, alimentação ou divulgação de locais sensíveis de cavalos.

## Español
Mantén el proyecto local-first y sin conexión, con paridad EN/PT/ES y crónicas honestas. Ejecuta `node tests/run.mjs` antes de enviar y nunca fomentes acercarse, alimentar ni divulgar lugares sensibles de caballos.
