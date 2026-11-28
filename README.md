# Solar System

A real-time 3D model of the solar system that runs in the browser. It is a single HTML page built on three.js, with real NASA maps, physically based atmospheres and a ship you can fly between the planets.

**Live demo:** https://1robert12002.github.io/Solar-system/ (once GitHub Pages is enabled)

## Features

- **The whole system on the real clock:** the Sun, all eight planets, Ceres, Pluto and Charon, ten major moons, the main asteroid belt, Jupiter's Trojans, the Kuiper belt and Comet Encke with particle tails. Pause, reverse or speed up time, or jump back to today.
- **Two scales:** a readable default view, and a *Scientific scale* toggle with true sizes and distances.
- **Earth:** NASA Blue Marble surface that changes with the season, physically based ocean with waves, foam and sun glitter, city lights, a cloud layer plus volumetric clouds up close, and aurorae.
- **Atmospheres:** Bruneton precomputed scattering for every planet with an atmosphere, so sunsets, limbs and haze come out right.
- **Planets up close:** maps are baked on the GPU and re-baked at 4K when you approach, on level-of-detail spheres with terrain displacement and ambient occlusion. Real maps for the Moon and Mars.
- **The Sun:** live surface with active regions, coronal loops and flares, plus bloom and lens flare.
- **Shadows:** eclipse shadows from moons and planets, and soft ring and cloud shadows.
- **A real sky:** Gaia Milky Way, the 9,000 stars of the Yale Bright Star Catalogue and NASA nebula images.
- **Flyable ship:** a 3D cockpit, autopilot to any target, orbit hold, and speed that scales with altitude so you can creep over Phobos and still cross the system in seconds.
- **Post effects:** ACES tone mapping, bloom, FXAA, sharpening and film grain. Phones get a lighter version automatically.

## Controls

| Action | Input |
| --- | --- |
| Orbit, zoom | Drag, scroll or pinch |
| Select a body | Click it or its label |
| Pause or play time | Space |
| Fly the ship | *Fly ship* button, then W and S for throttle, A D or the left and right arrows to turn, up and down arrows to pitch, Q and E to roll, Shift to boost |
| Cycle autopilot target | T (Shift+T goes back) |
| Leave the cockpit or clear selection | Esc |

## Running it locally

The page loads its textures with `fetch`, so open it through a local web server rather than by double-clicking the file:

```sh
git clone https://github.com/1Robert12002/Solar-system.git
cd Solar-system
python3 -m http.server 8000
```

Then open http://localhost:8000. A desktop GPU with WebGL 2 gives the best result. three.js r128 and the fonts load from public CDNs, so an internet connection is needed.

## Credits

- **Earth:** NASA Visible Earth Blue Marble (December and July), NASA cloud mosaic and Black Marble city lights. Public domain.
- **Moon:** NASA/Clementine mosaic. **Mars:** NASA Viking mosaic. Both via the Celestia project. Public domain.
- **Relief maps:** derived from NASA/USGS elevation data via the three-globe and threex.planets projects.
- **Milky Way:** Gaia EDR3 all-sky map by Kevin M. Loch, built from ESA/Gaia/DPAC data, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Stars:** Yale Bright Star Catalogue, 5th edition (Hoffleit and Warren).
- **Nebulae:** NASA/ESA Hubble and Spitzer images. Public domain.
- **Atmosphere model:** after Eric Bruneton and Fabrice Neyret, *Precomputed Atmospheric Scattering* (2008).
- **Rendering:** [three.js](https://threejs.org) r128 (MIT).
