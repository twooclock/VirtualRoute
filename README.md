# Virtual Route (Virtualna pot)

Ride simulation along a route with gradient, elevation profile and indoor bike connection.

![Virtual Route](og-image.png)

**Virtual Route** is a browser-based route simulator. Enter a start and a destination, pick a speed, and watch a 3D "cockpit view" travel along the real road network — with the current gradient, an elevation profile and street photos. Connect an indoor bike over Bluetooth and the simulation follows your pedalling speed while the bike's resistance follows the climbs.

**Live app:** [https://twooclock.github.io/VirtualRoute/](https://twooclock.github.io/VirtualRoute/)

The whole app is a single static HTML page (plus icons and a PWA manifest). There is no backend, no account and no build step.

## Features

### Route and simulation
- Start and destination by address search or by tapping the map
- Mode of travel: walk, bike (default) or car — each with its own routing profile and speed range
  - walk 2–8 km/h · bike 8–45 km/h · car 20–130 km/h
- Speed slider that can be changed during the ride
- Time-lapse from 1× to 120× real time
- 3D cockpit view on terrain or a top-down view, satellite or vector map
- Camera follows the rider; zoom buttons, pinch and compass still work while riding
- Compass toggles **heading up** / **north up**
- Jump to any point by tapping or dragging on the elevation profile

### Gradient and elevation
- Elevation sampled every 20 m from terrain tiles and smoothed
- Gradient window: 80 m for walking and cycling, 120 m for driving
- Route line and elevation profile coloured by gradient
- **Bridges and tunnels** are detected from OpenStreetMap; elevation there is replaced by a straight line between entrance and exit (hatched on the profile)
- Route summary: length, travel time, climb/descent, highest/lowest point, steepest sections, bridges and tunnels

### Data panel
- Big speed readout with a gradient arrow in a colour-coded square
- Gradient, elevation, distance done/left, elapsed time and time left
- Cadence, power and resistance when a bike is connected
- Draggable anywhere on the map, can be minimised to just gradient colour and speed
- Active riding time in the collapsed header (counts only while moving)

### Indoor bike (Web Bluetooth)
- **FTMS** (Bluetooth Fitness Machine Service) — most smart bikes and trainers
  - with *Indoor Bike Simulation* support the app sends the route gradient and the bike calculates realistic resistance itself
  - adjustable "gradient applied" percentage (e.g. 50 % makes climbs half as steep)
  - devices that only support resistance levels are controlled by level
- **iConsole+** consoles (Microchip "Transparent UART" service, `F0 A0…A6` / `F0 B2` frames)
- Bike speed drives the simulation; resistance follows the gradient 25 m ahead
- Configurable lowest/highest level and levels per 1 % gradient
- "Added resistance" +/− offset on top of the gradient-based value
- Diagnostics panel with a copyable raw log

### Other
- Street photos from Mapillary along the route (free client token required for in-app photos)
- Slovenian and English UI (auto-detected, switchable in *Display settings*)
- Light/dark theme (tap the logo)
- Display settings for slower phones: 3D buildings, terrain shading, sky and fog, camera tilt
- Full-screen mode
- Installable as a PWA with offline app shell

## Requirements

- A modern browser. For the indoor bike you need **Chrome or Edge on Android, Windows, macOS, Linux or ChromeOS** — Web Bluetooth is not available in Firefox or Safari.
- The page must be served over **https** (or `localhost`) for Bluetooth, the service worker and installation.
- An internet connection: maps, routing and elevation are loaded live.

## Getting started

### Use it
Open the live app, enter a start and a destination, press **Calculate route** and then ▶.

To install it on a phone: open the page in Chrome → menu ⋮ → **Install app**.

### Host it yourself
Copy the files to any static web host (GitHub Pages, Netlify, a plain web server):

```
index.html            the whole app
manifest.json         PWA manifest
sw.js                 service worker (network-first; caches only the app shell)
icon.svg, icon-*.png, maskable-512.png, apple-touch-icon.png, favicon-*.png
og-image.png          link preview image (1200×630)
web.config            MIME types for IIS (.webmanifest, .json, .svg)
```

If you host it at a different address, update the absolute URLs in the Open Graph tags at the top of `index.html`.

For local development any static server works, e.g.:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Connecting an indoor bike

1. Select **Bike** as mode of travel.
2. In the *Indoor bike* section tap **connect** and pick your bike (close other apps that may hold the Bluetooth connection, e.g. nRF Connect or the manufacturer's app).
3. Start pedalling — speed, cadence and power appear on the data panel.
4. Calculate a route and press ▶.

If the bike does not appear, use **All devices**. If it connects but shows no data, open **Diagnostics**, copy the log and open an issue.

> **Note:** the iConsole+ protocol is reverse-engineered and the telemetry byte layout is partly inferred. FTMS follows the public Bluetooth SIG specification but has not been tested on every device. Reports from real hardware are very welcome.

## How it works

| Part | Service |
|---|---|
| Map (vector) | [OpenFreeMap](https://openfreemap.org/) / OpenMapTiles, © OpenStreetMap contributors |
| Satellite | Esri World Imagery (Esri, Maxar, Earthstar Geographics) |
| 3D terrain & elevation | AWS Terrain Tiles (Terrarium), fallback Open-Meteo Elevation API |
| Routing | OSRM via FOSSGIS (`routing.openstreetmap.de`) |
| Bridges & tunnels | Valhalla `trace_attributes` via FOSSGIS |
| Geocoding | Nominatim (OpenStreetMap) |
| Street photos | Mapillary Graph API |
| Map rendering | [MapLibre GL JS](https://maplibre.org/) 4.7 |

Please respect the usage policies of these free services (especially Nominatim and the FOSSGIS servers); they are intended for light, non-commercial use.

## Privacy

Everything runs in your browser. Settings, the last route and your Mapillary token are stored only in your browser's local storage. Route endpoints are sent to the routing, geocoding and elevation services listed above to calculate the route; nothing is sent to any server of this project.

## Acknowledgements

- [qdomyos-zwift](https://github.com/cagnulein/qdomyos-zwift) for its reference implementation of the iConsole+ protocol
- OpenStreetMap contributors and the providers of the free services above

## License

Released under the [MIT License](LICENSE).

The map data, imagery and services listed under *How it works* are not covered by this license and remain subject to their own terms and attribution requirements.
