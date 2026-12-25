# Idea-to-App Forge

A single-file, offline app builder. Describe a small tool in plain English and Forge turns it into a local web app with editable fields, calculations, lists, timers, notes, and other supported tools.

## Try it online

[Open Idea-to-App Forge](https://cpeppers1-ux.github.io/idea-to-app-forge/)

GitHub Pages serves this static file. No server, build process, API key, model, library, or account inside the app is required.

## Run it

Download [index.html](index.html) and open it in a modern browser. It also works directly from GitHub Pages.

## What it can build

Forge uses local language rules to combine supported tools, infer fields, generate simple arithmetic formulas, and create grouped summaries. It includes record lists, checklists, searchable and sortable tables, charts, CSV export, calculators, countdowns, stopwatches, counters, notes, flashcards, and random picks.

You can edit the generated app's fields and formulas in **Customize → Edit tools**. Each project and exported app keeps separate browser storage.

## Limits

Forge does not use an AI model and cannot build arbitrary software. It may misunderstand a request or infer fields incorrectly. Review the generated app and test its calculations before relying on it.

Anything requiring a server or live service, including accounts, online data, messaging, and cross-device sync, is unavailable. Browser storage may be cleared by the browser. Export a copy when you need a portable app.

## Privacy

Prompt interpretation and generated app logic run in your browser. The app includes no external scripts, dependencies, API calls, or backend. GitHub Pages may log visitor IP addresses under GitHub's own service policies.

## License

Released under the [MIT License](LICENSE).
