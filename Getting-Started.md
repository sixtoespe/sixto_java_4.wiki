# Getting Started

## Run the game

1. Download the latest zip from the repository (**Code -> Download ZIP**) or clone it:
   ```text
   git clone https://github.com/<your-user>/<your-repo>.git
   ```
2. Open **`index.html`** in a modern browser (Chrome, Edge, Firefox, Safari).
   It works by double-clicking the file: the compiled engine is embedded in `js/engine/wasmData.js`, so no web server is needed.
3. Pick a **hero**, a **weapon** and an **armour**. Your choice appears live in 3D.
4. Press **FIGHT!**

> Tip: after downloading a new version, extract it into a **new, empty folder**. Pasting new files over an old folder can leave old files behind. The footer shows the version number (for example `v9`).

## Requirements

- A browser with WebAssembly and Web Audio (any browser from the last few years).
- Internet is only used for the decorative fonts; the game works without it.
- To **rebuild the engine** (optional) you need Rust: see [Rust Engine](Rust-Engine).

## Folder overview

```text
index.html     the page
css/           styles
js/            game rules, menus, audio, engine bridge
rust/          the 3D engine source
wasm/          the compiled engine
assets/        logo and favicon
```
