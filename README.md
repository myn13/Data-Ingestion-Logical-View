# OpenStreetMap Walking Path Ingestor

A Python-based utility to fetch high-fidelity walking path data (sidewalks, footways, and trails) from the OpenStreetMap (OSM) database using the Overpass API.

## 🚀 Features
- **Smart Filtering**: Specifically targets `footway`, `path`, `pedestrian`, and `steps`.
- **Coordinate Extraction**: Uses the `out geom` Overpass command to get full GPS path geometry in a single request.
- **Safety Checks**: Automatically excludes private and restricted access paths.
- **Configurable**: Easily adjust search radius and API mirrors.
