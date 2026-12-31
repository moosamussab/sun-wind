# Sun & Wind: data sources and methods

## Data sources

| What | Source | Notes |
|---|---|---|
| Climate (default) | [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api), ERA5 reanalysis (ECMWF / Copernicus) | ~25 km grid. Hourly wind speed and direction at 10 m, global / direct normal / diffuse radiation for the last 5 full years at the site, averaged by month and hour. CC BY 4.0. |
| Climate (optional) | EPW weather file, e.g. [climate.onebuilding.org](https://climate.onebuilding.org) | Typical-year hourly data for one station. |
| Climate (fallback) | Built-in | Clear-sky sun model (air-mass formula) and typical monsoon winds for the Malé area: NE monsoon 60° / 4.5 m/s, SW monsoon 255° / 5.5 m/s, transition 270° / 2.5 m/s. Approximate. |
| Surrounding buildings | [Overture Maps Foundation](https://docs.overturemaps.org/guides/buildings) buildings (OpenStreetMap + Microsoft + Google + Esri footprints), via Overture's public PMTiles | Heights from the data where recorded, else floors × floor height set by the user. © OpenStreetMap contributors (ODbL), Overture Maps Foundation. |
| Surrounding buildings (optional) | OpenStreetMap via the Overpass API | Same height rule. |
| Satellite map | CesiumJS + Esri World Imagery | Optional Bing aerial / Google Photorealistic 3D Tiles via a Cesium ion token. |
| Island presets | Approximate coordinates | Use pasted coordinates or the map for a real site. |
| Demo model | Farnsworth House (Mies van der Rohe, 1951) | Simplified from published dimensions: 77 × 28 ft, floor 5 ft 3 in above ground, 8 columns, glass enclosure, core, terrace. |

## Methods

- **Sun position:** NOAA solar position equations (declination, equation of time, hour angle).
- **Direct sun now (Sun tab):** for the time on the slider, one ray per surface point is cast towards the sun. Points facing away, shaded, or in sun are coloured; sun points are brighter the more head-on the sun hits (cosine of the angle). Glass does not block sun.
- **Sun hours:** (the live build-up option sums the 15-minute steps up to the time on the slider) each surface is split into a grid of points; a ray is cast to the sun for each time step (15 min for a day, hourly on the 15th of each month for seasons/year). Unblocked steps count. Glass does not block sun. BVH ray tests (three-mesh-bvh).
- **Radiation:** direct (DNI × cos incidence, × 0.6 through glass) + diffuse (DHI × sky view factor from 20 cosine-weighted rays, isotropic sky) + reflected (GHI × 0.25 × non-sky view).
- **Wind 3D:** lattice Boltzmann (D3Q15) with Smagorinsky LES on the GPU (WebGL2). Buildings are voxelised by casting rays along the wind, across it and straight down; a wall or slab thinner than a cell still blocks the cell it sits in, and diagonal gaps in angled walls are closed (glass solid, openings open). Inflow u(z) = U10 (z/10 m)^0.22; ground no-slip, top free-slip, periodic sides, open outflow. Season wind = prevailing sector of the climate data. 3D flow lines: the full velocity field is read back from the GPU every 240 steps and particles are moved through it with trilinear interpolation.
- **Wind quick 2D:** D2Q9 on one horizontal slice.
- **Façade wind colours:** orientation to the wind, reduced where sheltered upwind. Rule of thumb, not pressure.

## Limits

- Indicative, for comparing options early in design; not validated against measurements or Ladybug / Radiance / OpenFOAM.
- ERA5 represents a ~25 km area, not an island station.
- Wind cells 0.5–4 m; small openings and narrow lanes can close up; simulated air is more viscous than real air.
- Diffuse light passes through glass unreduced.
