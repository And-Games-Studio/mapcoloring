# Map Coloring website

The public pages of Map Coloring, served by GitHub Pages at https://and-games-studio.github.io/mapcoloring/

- `index.html`: home page.
- `privacy/`: privacy policy (linked from the Play Store listing and the game).
- `terms/`: terms of service.
- `delete/`: how to delete the data the game keeps (the Play Console data safety form links it).

Plain HTML and CSS, no build step, in the game's warm ivory room and leaded glass. The font is the game's, Nunito (SIL Open Font License 1.1, in `fonts/` with its licence), served from here, so the site makes no requests to other servers.

`images/icon.png` (the app icon, 256 px) and `images/windows.png` (the first window of Nature, Flowers and Animals on a sill, as the game's home screen shows them) are drawn from the game by `python Store/art/make_site_art.py site <folder>` in the game's repository (`AndreaEbano/map_coloring`, branch `develop`).

The privacy policy, the terms and the deletion page describe what the Android build does: rewarded videos through Google AdMob that the player chooses to watch for a hint once a window's free hints are used up (with Google's consent form in the EEA, the UK and Switzerland, and Privacy choices in the game's settings); no purchases, no accounts, no analytics; progress and settings stay on the phone. When the build changes, they change with it.
