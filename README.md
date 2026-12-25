# SnapshotEdit website

Source for https://tzutalin.github.io/snapshotedit/, the public site for SnapshotEdit, a macOS menu-bar app sold on the Mac App Store.

This repository holds the website only. The app's source code is private and is not here.

## Layout

- `index.html`, `privacy.html`, `support.html`, `404.html`: plain HTML pages.
- `assets/`: one stylesheet and the app icon in several sizes.
- `media/`: screenshots and the demo video. See `media/README.md` for the expected files.
- `.github/ISSUE_TEMPLATE/`: the bug report and feature request forms behind the "Report a bug" link.
- `robots.txt`, `sitemap.xml`: crawler files.

There is no build step and no framework. GitHub Pages serves the files as they are, from the `mainline` branch.

## Preview

    python3 -m http.server 8000

Then open http://localhost:8000/. Links between pages are relative, so the site also works under the `/snapshotedit/` path on GitHub Pages.

## Before launch

- Replace `href="#app-store"` in `index.html` with the Mac App Store URL (search for `APP_STORE_URL`).
- Add the files listed in `media/README.md`.

## Rules for this repo

- Public-safe content only: no source code, scripts, provisioning profiles, certificates or keys.
- Check every screenshot for private desktop content before adding it.

## License

See `LICENSE`. It covers the site content only.
