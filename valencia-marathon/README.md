# Valencia Marathon 2026: route proximity map

A single-page web app (`index.html`). It shows the marathon course on an OpenStreetMap map with your live GPS position. It also shows how far you are from the course, which km of the course is nearest, and which direction to walk to reach it.

## Use it on your phone
Geolocation only works over **https** (or `localhost`), so host the folder somewhere static:
- **GitHub Pages**: Settings → Pages → deploy from this branch. Then open `https://<user>.github.io/c-tutor/valencia-marathon/`.
- Or drag the folder onto Netlify Drop, or run `python3 -m http.server` and open `http://localhost:8000` on a laptop.

## The route
The built-in course is only a **rough sketch** (~25 km) through the main areas. For accurate distances, download the official 2026 GPX on your phone, then tap **Load GPX / KML / GeoJSON**. Good places to look are valenciaciudaddelrunning.com, marathon-map.com, or the Strava route linked from The Running Channel. The loaded route is remembered on that device.

## Status colours
- Green: on the course (within 30 m, or within the GPS accuracy if that is larger)
- Amber: within 300 m
- Red: further away
