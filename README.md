# MiniWorld-ID

A small, dependency-free lookup page for **Mini World (迷你世界)** item & block IDs.
Every entry has just three fields: **ID, name and description**.

> 简体中文说明：[README_CN.md](README_CN.md)

**Live demo:** https://nocmd-dev.github.io/MiniWorld-ID/  
**Version:** v1.0 (2026-12-27)

## Features

- Search across ID, name and description — space-separated keywords are matched with AND
- Exact numeric ID floats to the top; `#id=12005` opens straight to a record
- Filter by description (all / has / none) and by ID range; sort by ID or by name
- Click a record to open its card; one-tap copy for ID or the whole text
- 19,438 records in a single 1.7 MB `data.js`, rendered 80 rows at a time with infinite scroll
- Frosted-glass interface: floating glass sidebar, glass detail pane, glass controls, light / dark mode, responsive
- Works offline straight from `file://`, no build step, no framework, no tracking

## Files

| file | purpose |
| --- | --- |
| `index.html` | the whole app — markup, styles and script in one file |
| `data.js` | `window.MW_LIST = [[id, name, desc], …]` |
| `LICENSE` | MIT |

## Design & assets

- Interface is built from scratch with CSS (`backdrop-filter`, system color tokens, system font stack).
- The background is an **original hand-written SVG** inside `index.html` (`晨光纸面 / 夜雾`), covered by the MIT license. No third-party wallpapers, images or font files are bundled.
- Icons are inline SVG drawn for this project.

## Disclaimer

- This is a personal, non-commercial project made for learning and reference. It is not affiliated with, sponsored by, or endorsed by the game or its publisher.
- IDs, names and descriptions are displayed for indexing and lookup purposes only. All related content, trademarks and other rights remain the property of their respective owners.
- The data is provided "as is", without warranty of any kind; accuracy and completeness are not guaranteed. Use it at your own discretion.
- If a rights holder has concerns about any content, please open an issue in this repository.

## License

Code and original assets: [MIT](LICENSE).
