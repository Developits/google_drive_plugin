# google_drive_plugin

> **Status:** Unreleased Obsidian sample-plugin scaffold. The current source does **not** contain Google Drive authentication, API calls, synchronization, upload, or download functionality.

This repository currently demonstrates basic Obsidian plugin APIs in TypeScript. It should be treated as a starting scaffold, not as a usable Google Drive plugin.

## Current sample behavior

- Adds a dice ribbon icon that displays an Obsidian notice.
- Adds a status-bar item.
- Registers a simple modal command and an editor command that replaces the current selection.
- Registers a conditional command available when a Markdown view is active.
- Provides one persisted text setting.
- Logs document click events and a five-minute interval to the developer console.

## Project layout

- `main.ts` — sample plugin implementation.
- `manifest.json` — still identifies the plugin as `sample-plugin` by `Obsidian`.
- `package.json` — development and build scripts.
- `esbuild.config.mjs` — bundles `main.ts` to `main.js`.
- `version-bump.mjs` and `versions.json` — manifest-version maintenance.
- `styles.css` — placeholder stylesheet.

## Development

Install the declared development dependencies, then use one of the repository scripts:

```sh
npm install
npm run dev
npm run build
```

`npm run dev` starts the esbuild watch process. `npm run build` performs a TypeScript no-emit check and writes a minified CommonJS `main.js` bundle.

## Before implementing or releasing

- Replace the sample manifest ID, name, description, author, and funding metadata.
- Rename the sample classes and commands.
- Design and implement the intended Google Drive authorization, storage, synchronization, and error-handling behavior.
- Add tests and review how credentials and tokens will be stored.
- Produce and verify release artifacts; `main.js` is not tracked in the current repository.

No release or deployment is currently published from this repository.
