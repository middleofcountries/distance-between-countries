# Distance Between Countries

> **Interactive calculator for great-circle distances between geographic centers of any two countries.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/Demo-Live-brightgreen)](https://middleofcountries.github.io/distance-between-countries/)
[![Countries](https://img.shields.io/badge/Countries-196-blue.svg)]()
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25569462.svg)](https://doi.org/10.5281/zenodo.25569462)

**[🌐 Live Calculator](https://middleofcountries.github.io/distance-between-countries/)** · **[GitHub](https://github.com/middleofcountries/distance-between-countries)** · **[Issues](https://github.com/middleofcountries/distance-between-countries/issues)**

---

## What does this do?

Select any two countries, instantly get:
- **Great-circle distance** (shortest path on Earth's surface) in km and miles
- **Approximate flight time** at 900 km/h
- **Google Maps route link** between the two centers
- Both countries' geographic centers on an interactive map

## How it works

Uses the **Haversine formula** with Earth radius = 6,371 km:

```
a = sin²(Δlat/2) + cos(lat1) · cos(lat2) · sin²(Δlon/2)
c = 2 · atan2(√a, √(1−a))
d = R · c
```

Country center coordinates from [Middle of Countries](https://middleofcountries.github.io) dataset — area-weighted centroids on WGS84 ellipsoid.

## Data Source

All coordinates from: [https://middleofcountries.github.io](https://middleofcountries.github.io)

## Related Projects

| Project | Description |
|---------|-------------|
| [Middle of Countries](https://middleofcountries.github.io) | Interactive map of all country centers |
| [World Centroids API](https://middleofcountries.github.io/world-centroids-api/) | Download dataset as JSON/GeoJSON/CSV/SQL |
| [Pole of Inaccessibility](https://middleofcountries.github.io/pole-of-inaccessibility/) | Farthest inland points |


## Academic Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25569462.svg)](https://doi.org/10.5281/zenodo.25569462)

> **Middle of Countries.** (2026). Middle of Countries: Geographic Centers (Centroids) of All Countries [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25569462

```
Middle of Countries. (2026). Middle of Countries: Geographic Centers
(Centroids) of All Countries [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.25569462
```

## License

MIT License — free to use, fork, and embed.

## Contact

[GitHub Issues](https://github.com/middleofcountries/distance-between-countries/issues)
