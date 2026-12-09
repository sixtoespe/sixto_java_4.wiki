# Style Guide

The full guide with all code snippets is **STYLE_GUIDE.md** in the repository. The short version:

## Naming

| What | Style | Example |
|---|---|---|
| Class and file | `PascalCase` | `BlackPanther.js` |
| Method, variable | `camelCase` | `takeTurn()` |
| Constant | `UPPER_SNAKE` | `CRIT_DAMAGE` |
| CSS id / class | `camelCase` | `#roundBanner`, `.menuBtn` |
| Rust file / function | `snake_case` | `game.rs`, `draw_fighter` |
| Folder | lowercase | `weapon`, `armour` |
| Asset | `kebab-case` | `logo-mark.svg` |

## Formatting

```js
static async takeTurn(attackChoice) {
    // ...
} // takeTurn()
```

```css
#hud {
  display: flex;
  color: #ec6;
}
```

- Colours: **3-letter hex only**, no variables.
- CSS: **one property per line**, numbered `#region` blocks.
- JavaScript: 4 spaces, closing comment on every method, one class per file.
- Commit messages: `feat: add 8 weapons`, `fix: ...`, `docs: ...`, `style: ...`.
