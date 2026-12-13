# Pey Me Money App Studios

The official website. Static, hosted on GitHub Pages.

- `index.html` — the site (a Claude Design `.dc.html` page, rendered client-side by `support.js`)
- `support.js`, `image-slot.js` — runtime; do not edit by hand
- `assets/` — app screenshots referenced by the `<image-slot src=...>` tags in `index.html`
- `design/` — earlier design versions

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Verification

With Python 3 and uv installed, run `make smoke-setup` once to install the
matching Chromium. `make check` validates HTML and local references.
`make verify` also opens the local support desk, clicks through Glovebox help
and verifies the privacy page URL and heading. The local browser blocks
off-site requests. `make hooks` wires this gate to the shared push guard.

After Pages publishes, `make smoke-live` follows the same links starting at the
rendered public catalog. This also exercises the catalog's CDN-backed runtime.
Inspect changed layouts, accessibility, and privacy wording as appropriate.

## Refreshing screenshots

Each `<image-slot>` in `index.html` has a `src` pointing into `assets/`. Replace the file (keep the name) or point `src` at a new one. Phone shots are full simulator captures (status bar and Dynamic Island included) resized to 414×900 with `sips -Z`; the `.pmm-screen` frame is locked to that ratio. Wide shots are resized to at most 1800 px, and their `.pmm-window` wrapper carries an `aspect-ratio` matching the image, so update it if the new capture has different proportions.

For iOS simulator captures, use the fixtures in each app’s checkout. Confirm that the screen shows sample data before saving the image.

- SpeedStream’s `docs/testing-and-device-loop.md` lists launch routes for the bundled session.
- Glovebox’s `NavigateVerifyTests.swift` shows how to launch a Debug build with an offline sample fleet.
- The “Deterministic navigation” entry in plop’s `README.md` covers demo data and direct navigation.

For ConeCanvas, use the Mac editor. Altrove keeps captures in `docs/verification/screenshots`. AC Autocross Maker uses a matplotlib render of `course.json`.

## Support and privacy

- `/support/` is the small studio help desk, linked from the catalog footer.
- `/support/glovebox/` contains iPhone, family-sharing, and CSV/Numbers guidance.
- `/support/glovebox/privacy/` is Glovebox’s public privacy-policy URL. Policy wording
  matches `glovebox/docs/privacy.md`; update both when data handling changes.
- These are ordinary static HTML pages sharing `support/support.css`; they work
  without JavaScript and use the catalog’s colors, typography and borders.
- Public contact: `peymemoney4apps@gmail.com`. No private review contacts belong here.
- Delivery: branch → reviewed PR → merge into `main`; GitHub Pages publishes `/`.
  Check the live pages after the Pages build, including direct policy navigation.
