# Our Museum (3D walkable photo museum)

Rooms: **Gallery** (your photos) -> **Cinema** (your film) -> **Words** (your messages).

## Run in VS Code
1. Open this folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` -> **Open with Live Server**.
   (Do not double-click index.html. Browsers block module/image loading from file://)

Alternative: in the VS Code terminal run `npx serve .` and open the URL shown.

## Make it yours
- Photos: copy yours into `photos/`, then edit the list in `js/config.js`
  (any number; walls grow automatically; portrait and landscape both work).
- Film: put an H.264 `.mp4` at `video/film.mp4` (or change the path in config).
  Leave `src: ""` to hide it.
- Words: edit the `words` array in `js/config.js` (up to 5 cards).
- Title/subtitle: top of `js/config.js`.

## Controls
- Desktop: click "Enter", WASD / arrows to walk, mouse to look, Shift to run,
  click a photo to open it, click the screen to play/pause, Esc to pause.
- Phone/tablet: left thumb walks, right thumb looks, tap a photo to open it.

## Notes
- Three.js r160 is bundled in `js/lib/`, so it works offline.
- To share online, upload the folder to Netlify, Vercel or GitHub Pages.
- Multiplayer (4 people in one link) needs a server (WebSockets); this
  version is single-player.
