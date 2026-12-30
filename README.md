# Sun & Wind

Sun, shadow, solar radiation and wind analysis for building designs, in the browser. No scripting, no Rhino or Grasshopper, no powerful computer needed.

**Live tool:** https://moosamussab.github.io/sun-wind/

## What it does
- **Load a model:** OBJ, GLB, STL, DAE or 3DS (e.g. ArchiCAD 3D window → Save as OBJ). The file stays on your computer.
- **Place it:** pick a preset island, paste coordinates from Google Maps, or click a point on the satellite map. Unlock the model to drag it into position, and drag the orange ring (gumball) to rotate it in 1° steps.
- **Navigate like CAD:** left-drag to orbit, right-drag to pan, scroll to zoom.
- **Dark mode** by default, with a light mode switch.
- **Context:** load surrounding buildings from Overture Maps (OpenStreetMap + Google + Microsoft outlines) or OpenStreetMap only (outlines extruded to their recorded height or a default number of floors); edit heights or delete buildings. They count for shading, radiation and wind.
- **Glass vs openings:** glass (detected from material names or transparency) lets sun in but blocks wind; open openings let both through, so sun and wind are analysed inside the building too. A section cut shows the interior.
- **Sun:** live shadows, sun path diagram, equinox and solstice dates.
- **Sun hours** (in the Sun tab, with the sun path) **and radiation:** per-surface results with self-shading and neighbours, plus averages by façade orientation.
- **Wind (3D):** full 3D flow simulated on the graphics card over the whole neighbourhood, with a wind profile that grows with height; air passes over roofs and through openings on every floor. Live slice-height slider and a vertical section along the wind.
- **Wind (quick 2D):** one horizontal slice, works on phones, with Maldives monsoon presets (Iruvai / Hulhangu) or wind from an EPW file.
- **Export:** titled image with legend and north arrow.

## How it works
Full details of data sources, calculations and limits: [METHODS.md](METHODS.md). The same information is in the tool under section 5.

- Climate: real hourly weather for the site, fetched automatically from Open-Meteo (ERA5 reanalysis, last 5 full years, averaged by month and hour); or an EPW file; or a built-in clear-sky model. Weather data by Open-Meteo.com (CC BY 4.0), Copernicus ERA5.
- Sun position: NOAA solar position equations.
- Sun hours and radiation: BVH-accelerated ray casting (three-mesh-bvh); isotropic sky; clear-sky model or EPW weather data.
- Wind: 3D lattice Boltzmann (D3Q15) or quick 2D (D2Q9), both with a Smagorinsky turbulence model on the GPU (WebGL2); power-law wind profile inflow, free-slip top, no-slip ground. Indicative CFD for comparing design options; not validated against measurements.
- Map: CesiumJS with Esri World Imagery; optional Google Photorealistic 3D Tiles with a Cesium ion token.

Building outlines © OpenStreetMap contributors (ODbL), Overture Maps Foundation.

Built by Mussab Moosa.
