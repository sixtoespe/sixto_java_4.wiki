# Architecture

## Layers

```text
 Player
   |
 HTML + CSS            index.html, css/app.css (numbered regions)
   |
 JavaScript            Battle.js  (rules + flow)
   |                   Printer.js (all text and screens), Art.js (2D art)
   |                   AudioManager.js (WebAudio chiptune), SceneBackground.js
   |                   Settings.js + GameMenu.js (Esc menu)
   |
 Engine3D.js           thin bridge: calls the engine and turns events into promises
   |
 Rust -> WebAssembly   mesh.rs, raster.rs, rig.rs (characters), game.rs (animation)
```

## Rules vs. looks

- **JavaScript decides what happens** (who hits, damage, armour wear, who wins).
- **Rust shows it** (walks, swings, throws, beams, hit reactions, deaths).
- The two talk through a small API and **events** (swing, fire, hit, miss, done, dead...).

## Class structure (from the Java assignments)

```text
Warrior   -> CaptainAmerica, Hulk, SpiderMan, IronMan, Thor, ... (16)
Weapon    -> VibraniumShield, RepulsorGauntlet, Mjolnir, ... (9)
Armour    -> NanoSuit, VibraniumWeave, Hulkbuster, ... (8)
```

Parent classes hold the shared fields; each child class sets its own numbers and overrides one method (`strike()` for weapons, `setArmourEffectiveness()` for armour): classic **polymorphism**.

## Project conventions

- Classes: `PascalCase`, one per file, file name = class name.
- Methods end with a closing comment, for example `} // takeTurn()`.
- CSS: 3-letter hex colours only, one property per line, numbered regions, no variables.
- See the [Style Guide](Style-Guide).

## Folder tree

```text
MarvelWarsim_3D/
  index.html  README.md  STYLE_GUIDE.md
  css/app.css
  js/  Battle.js  utility/  warrior/  weapon/  armour/  engine/  audio/  scene/  menu/
  assets/svg/
  wasm/engine.wasm
  rust/  Cargo.toml  build_cargo.sh  build_sandbox.sh  src/
```
