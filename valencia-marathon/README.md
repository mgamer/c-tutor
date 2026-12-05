# Valencia Marathon 2026: route proximity map

A single-page web app (`index.html`). It shows the marathon course on an OpenStreetMap map with your live GPS position. It also shows how far you are from the course, which km of the course is nearest, and which direction to walk to reach it.

## Use it on your phone
Geolocation only works over **https** (or `localhost`), so host the folder somewhere static:
- **GitHub Pages**: Settings → Pages → deploy from this branch. Then open `https://<user>.github.io/c-tutor/valencia-marathon/`.
- Or drag the folder onto Netlify Drop, or run `python3 -m http.server` and open `http://localhost:8000` on a laptop.

## The route
The app ships with the **official 2026 course** from the organiser's Google My Maps map ("2026 - 42K VALENCIA INFO RUNNER"), embedded on valenciaciudaddelrunning.com. It includes:
- the race line (42.18 km)
- official km markers
- drink stations
- spectator crossing points. Points 1–3 near the start are open 06:30 until 08:00–08:45 only; points 4–7 are in the centre.

The panel also names the nearest crossing point. You can still load your own GPX, KML or GeoJSON file; tap **Use official course** to switch back.

## Controls
- The map opens full-screen; tap the distance pill to show the panel.
- Twist with two fingers to rotate the map; tap the compass to reset to north.

## Status colours
- Green: on the course (within 30 m, or within the GPS accuracy if that is larger)
- Amber: within 300 m
- Red: further away
