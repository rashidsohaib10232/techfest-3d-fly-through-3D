# Techfest – Fly Through (3D Interactive Website)

A scroll-driven 3D website made for the Techfest IIT Bombay College Ambassador web-development task ("Build in 3D"). Scrolling flies the camera down a tunnel of interactive 3D objects.

## Features
- **3D scroll animation:** GSAP ScrollTrigger moves the camera along the tunnel as you scroll.
- **Interactive objects:** Three.js raycasting. Hover or tap the event cubes to see their names, and click the icosahedron to spin it and change its colour.
- **Dynamic transitions:** the lighting, background, fog and button colour change smoothly in each section. The mouse also adds a parallax camera sway.
- **Register button:** triggers a camera zoom burst on the core orb.
- Responsive, with fewer particles on small screens, and respects reduced-motion settings.

## Tech
Three.js (r160), GSAP + ScrollTrigger, vanilla JavaScript, all loaded from a CDN. No build step.

## Run
Open `index.html` with a local server, for example VS Code Live Server. An internet connection is needed to load the CDN libraries.

## Note
Event names are placeholders for the design demo.
