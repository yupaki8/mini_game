# Earth texture assets

These images are NASA Blue Marble-derived public domain Earth imagery,
originally redistributed via the open-source `three-globe` project
(https://github.com/vasturiano/three-globe). They are used here as static
equirectangular textures draped on a 3D globe for the game's
"find it on the globe" phase.

- `earth-blue-marble.jpg` — day-lit color Earth texture
- `earth-topology.png` — bump/elevation map
- `earth-water.jpg` — ocean mask (for specular highlight)
- `night-sky.jpg` — starfield background

`borders.js` — land border lines converted from `world-atlas` 2.0.2
(`countries-50m.json`, ISC License, (c) Michael Bostock), which is built from
Natural Earth public domain data. Coordinates are rounded to 0.01 degree. The
Somaliland, Northern Cyprus and Crimea lines were removed.
