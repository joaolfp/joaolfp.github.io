# Repository Guidelines

## Project Structure

This GitHub Pages site serves a single static page. Edit `index.html` for the profile, biography, and social links. Store images in `img/`. Keep stylesheets in their current load order.

- `css/reset.css` normalizes browser defaults.
- `css/styles.css` controls layout, typography, and motion.
- `css/themes/midnight.css` defines the color palette and background.

The directory `tests/snapshots/index.html/` contains the text snapshot and desktop and mobile screenshots for the home page.

## Local Development

No build step is required. Open `index.html` directly in a browser or run `open index.html` on macOS. For an HTTP preview, run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root and visit `http://127.0.0.1:8000/`.

Run `mise install` to install the version of `html-snap` pinned in `mise.toml`.

## Coding Style

Use two spaces for HTML and CSS indentation. Use lowercase, hyphenated names for multiword CSS classes and custom properties. Reuse theme variables such as `var(--orange)`. Preserve visible keyboard focus and respect `prefers-reduced-motion` when adding animations. Run `git diff --check` to catch whitespace errors.

## Snapshot Testing

Run `mise run snap` before submitting changes. If the text snapshot differs, inspect the pending changes with `mise run snap:review`. Run `mise run snap:accept` to regenerate expected snapshots after intentional changes, then rerun `mise run snap`.

Review `page.snap`, `desktop.png`, and `mobile.png` together. Screenshot differences do not fail the text check. If captures are skipped, set `CHROME` to the executable path of a Chromium-based browser and rerun the acceptance command. Check for awkward line breaks and clipped content at both sizes.

## Commits and Pull Requests

Follow the recent history with short, imperative subjects such as `Remove unused CSS rules`. Include intentional snapshot updates with the corresponding source changes. In pull requests, summarize the visible change, report the snapshot test result, and link any related issue. Include desktop and mobile previews for layout changes.
