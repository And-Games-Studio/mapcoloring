# Map Coloring website

The public pages of Map Coloring, served by GitHub Pages at https://and-games-studio.github.io/mapcoloring/

- `index.html`: home page.
- `privacy/`: privacy policy (linked from the Play Store listing and the game).
- `terms/`: terms of service.
- `delete/`: how to delete the data the game keeps (the Play Console data safety form links it).

Plain HTML and CSS, no build step, in the game's warm ivory room and leaded glass. The font is the game's, Nunito (SIL Open Font License 1.1, in `fonts/` with its licence), served from here, so the site makes no requests to other servers.

`images/icon.png` (the app icon, 256 px) and `images/windows.png` (the first window of Nature, Flowers and Animals on a sill, as the game's home screen shows them) are drawn from the game by `python Store/art/make_site_art.py site <folder>` in the game's repository (`AndreaEbano/map_coloring`, branch `develop`).

The privacy policy, the terms and the deletion page describe what the Android build does: no ads, no purchases, no accounts, no analytics, and no internet permission at all; progress and settings stay on the phone. When the build changes, they change with it.
