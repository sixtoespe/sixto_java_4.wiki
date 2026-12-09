# Rust Engine

The 3D renderer is written from scratch in Rust and compiled to WebAssembly. It is **software rendered**: it draws pixels into a 1024x576 buffer that JavaScript copies onto a `<canvas>`. No WebGL, no libraries.

## What it does

- Builds simple 3D meshes (spheres, cylinders, cones, boxes, rings, tori...) once at start-up.
- A small **matrix stack** (`push`, `pop`, `translate`, `scale`, `rotate`) draws characters from those shapes.
- **Edge-function rasteriser** with a depth buffer and per-pixel lighting.
- **Anti-aliasing** (1x or 2x). Auto mode drops to 1x on a slow computer.
- Glow, beams, lightning, shockwaves and screen shake.
- The canvas background is transparent, so the CSS scenery shows through.

## Source files (`rust/src/`)

| File | Job |
|---|---|
| `lib.rs` | lists the other files |
| `math.rs` | vectors and matrices |
| `mesh.rs` | builds the base meshes |
| `raster.rs` | triangles, depth, lighting, glow |
| `rig.rs` | the 16 characters, 9 weapons and 8 armours as 3D shapes |
| `game.rs` | animation, attacks, camera and events |
| `lang.rs` | tiny language shim for the offline build |

## JavaScript API (exports)

```text
init, width, height, fb_ptr, dirty0, dirty1, set_quality,
set_fighter(slot, character, weapon, armour), set_armour_health, set_visible,
set_mode(0 preview / 1 battle), set_scene, set_seed, shake, set_dead, set_victory,
busy, start_attack(slot, kind, hit, damage), poll_event, head_x, head_y, tick, render
```

## Events

| Code | Event |
|---|---|
| 1 | swing |
| 2 | fire |
| 3 | hit |
| 4 | miss |
| 5 | attack done |
| 6 | dead |
| 7 | thunder |
| 8 | step |
| 9 | victory |
| 10 | clang |
| 11 | weapon returns |

`Engine3D.next([EV.HIT, EV.MISS], slot)` returns a **promise** that resolves when one of those events happens, so the game loop can simply `await` the animation.

## Building

```text
sh rust/build_cargo.sh      # normal build (needs Rust + the wasm32 target)
sh rust/build_sandbox.sh    # offline build without the standard library
```

After building, copy `engine.wasm` to `wasm/` and re-embed it as base64 in `js/engine/wasmData.js` so the game still works from `file://`.
