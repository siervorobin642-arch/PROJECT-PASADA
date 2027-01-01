# PASADA SIM — Version 0.3

A mobile-first 3D Philippine jeepney simulator prototype.

## New in v0.3
- More detailed jeepney exterior with windshield, side glass, grille, bumper and lamps.
- Basic cockpit pieces: dashboard, steering wheel and seats.
- Rotating wheels and subtle body movement.
- Brake lights illuminate while braking.
- Moving traffic vehicles and a tricycle.
- City and provincial scenery options remain available.
- First-person / third-person camera toggle remains available.

## Publish/update using Android + GitHub
1. Extract `PASADA-SIM-v0.3.zip` on your phone.
2. Open your `pasada-sim` repository on GitHub.
3. Upload and replace `index.html`, `manifest.webmanifest`, `sw.js`, and `README.md`.
4. Commit the changes to the `main` branch.
5. Open your GitHub Pages URL. If an older version is cached, refresh the page or clear the site's browser cache.

## Controls
- ◀ / ▶: steer
- ▲: accelerate
- ■: brake
- CAM: switch first-person / third-person view

## Notes
This is still an early prototype. Vehicle geometry and traffic are procedural placeholder models, not licensed or scanned assets. Three.js is loaded from jsDelivr, so the game needs an internet connection. A full realistic simulator will need further work on collision, traffic rules, detailed routes, performance and mobile testing.
