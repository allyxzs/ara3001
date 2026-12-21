# Contributing to ARA 3001 — Storyteller

Thanks for helping the Storyteller tell better tales. This is a small, local-first, trilingual (EN/PT/ES) dreams & fantasy agent: one static `index.html`, no build step, no backend, no accounts.

## Ground rules
- **Local-first, always.** Dream fragments, narrators, beats and saved tales must stay in the browser (local storage). Never add analytics, trackers or any network call that carries user content.
- **i18n parity.** Every user-visible string exists in English, Português (Brasil) and Español. Change a prompt, beat label or message in one language and update the other two in the same commit; keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Story, not diagnosis.** The Storyteller is a creative companion. Do not add medical or psychological claims, and keep the gentle disclaimer intact in all three languages.
- **Accessibility.** Keyboard navigation, visible focus, contrast and `aria-label`s must keep working in every language, including for long tale text.

## Making a change
1. Fork and branch from `main`, e.g. `feat/other-ending` or `fix/es-narrator-label`.
2. Edit `index.html` directly and open it in a browser to try your change; there is nothing to install.
3. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   They check page structure, the three language dictionaries, the READMEs, the banner and the workflows. CI runs the same command on push and pull request.
4. Keep commits small and specific, and update `CHANGELOG.md` under Unreleased.
5. Open a pull request explaining what changed and how you tested it; a sample tale in EN/PT/ES is a great way to show a storytelling change.

## Good first contributions
- New opening images, turns or "door left open" endings, translated into all three languages.
- Narrator voices (witness, creature, older self) with matching prompts.
- Export polish that keeps tales on the device.

## Reporting issues
Describe expected vs. actual behaviour, browser and selected language. Never paste a real private dream into an issue — invent a harmless example.
