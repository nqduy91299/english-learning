# English Learning

A small static website for learning English. No build step: every folder is a plain HTML page.

- `index.html` — home page linking to each module
- `grammar/` — the 14-day grammar course and tracker (`data.js` holds the lessons)
- `phrases/` — everyday spoken phrases by situation, with practice and memory cards (`data.js` holds the phrases)

To add a module (e.g. vocabulary), make a new folder like `vocab/index.html` and add a card for it on the home page.

Progress is saved in the browser (localStorage), so it stays on the device you study on.
