# Troubleshooting

| Problem | Fix |
|---|---|
| I do not see the new features (menu, new weapon) | You are running an old copy. Extract the new zip into a **new empty folder** and press **Ctrl+Shift+R**. The footer should show the newest version number. |
| "3D engine could not start" | Open the browser console (F12). Use a current browser. The file `js/engine/wasmData.js` must be present. |
| No sound | Browsers allow audio only after a click. Click anywhere, check **Settings** and the **Sound** button, and press `M`. |
| The game is slow | Open **Esc -> Settings -> Graphics quality -> Low**. |
| Too much motion | **Settings -> Reduce motion**. |
| Settings are not saved | The browser may block local storage (private mode). The game still works with defaults. |
| Quit does not close the tab | Browsers only let a page close itself in some cases. The game then goes to a blank page. |
| Fonts look different | The decorative fonts come from Google Fonts. Offline, a standard serif is used. |
