# ✅ SimpleClawChecklist

A free, single-file checklist tool. No backend, no database — just one HTML file.

![Screenshot](screenshot.png)

## Features

- **Single HTML file** — no build, no dependencies, no server
- **localStorage** — data persists in your browser
- **Inline editing** — click any cell to edit
- **Dual review columns** — two reviewers can sign off independently
- **Ready status** — green checkmark + left border when done
- **Export/Import JSON** — backup and share checklists
- **Dark theme** — easy on the eyes
- **Clickable names** — items that look like URLs get a ↗ link

## Usage

1. Download `index.html`
2. Open it in your browser
3. That's it

Or host it anywhere — GitHub Pages, Netlify, your own server. It's just one file.

## Self-hosted with PHP backend

Want server-side persistence? The original version at [neoclawlabs.com](https://neoclawlabs.com/__tools/checklist.php) uses a PHP backend with JSON storage. Check the `php/` folder for that variant.

## Customization

The columns are easy to rename — just edit the `<th>` headers and the corresponding field names in the JavaScript. The review columns (`Review 1`, `Review 2`) can be renamed to any reviewer names (e.g., `QA`, `PM`, `Design`).

## License

MIT — do whatever you want with it.

---

Made by [NeoClawLabs](https://neoclawlabs.com)
