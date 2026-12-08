# UniNav — Campus Explorer

A redesigned campus wayfinding prototype for Lovely Professional University, based on the original [CampusNav](https://github.com/CampusNavProject/CampusNav) project.

## Features
- Responsive emerald dashboard with persistent light/dark themes
- Leaflet street and satellite maps, browser GPS and draggable markers
- Explicit destination search via Nominatim and walking routes via FOSSGIS OSRM
- Filterable block directory and original campus reference map (remote image)

## Run locally
Use VS Code Live Server or `python3 -m http.server 8000`, then open http://localhost:8000. GPS requires localhost or HTTPS. Internet access is required.

## GitHub Pages
Create a repository named UniNav. Upload the contents of this folder to its root, then go to Settings → Pages → Deploy from a branch → main → / (root). No build step or API key is needed.

## Attribution and limitations
Original project: CampusNavProject/CampusNav. The original repository does not visibly include a license file; obtain the owner's permission for redistribution and retain attribution. The reference map is linked from the original website and may be subject to separate rights. Map data © OpenStreetMap contributors; satellite imagery © Esri. This is not an official university navigation service. Block coordinates are not verified. External services have usage limits and availability constraints; use a suitable provider for production. Live API and browser behavior were not tested in the creation environment.
