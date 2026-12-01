# India Geospatial Mapping

An interactive web GIS prototype for exploring Indian state boundaries using Leaflet.js, OpenStreetMap and GeoJSON, with experimental PHP/MySQL location lookup and authentication components.

![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E)
![PHP](https://img.shields.io/badge/PHP-backend-777BB4)
![License](https://img.shields.io/badge/License-MIT-blue)

## Features

- Interactive India-centered map with OpenStreetMap tiles and zoom controls.
- Multi-select state filtering, select-all and reset controls.
- GeoJSON polygon overlays matched against the selected state names.
- Automatic map bounds adjustment for a matching single-state selection.
- Map image export using Leaflet.BigImage.
- Bootstrap collapsible panels and custom map marker assets.

## Experimental components

The repository also contains marker clustering infrastructure, routing libraries, PDF generation helpers, a commented-out spreadsheet import routine, a PHP sign-in prototype and a MySQL PIN-code lookup endpoint. These are not all connected to the main mapping interface. The state table is present but is not populated by the active filtering code.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Mapping | Leaflet 1.9.4, OpenStreetMap, GeoJSON |
| Frontend | HTML, CSS, JavaScript, jQuery 3.6, Bootstrap 5.3.2 |
| Backend prototype | PHP, MySQL (mysqli) |
| Map plugins | Leaflet.BigImage, MarkerCluster, Routing Machine |
| Export utilities | html2pdf.js, jsPDF |

## Architecture

```mermaid
flowchart LR
    A[State selection] --> B[JavaScript filter]
    C[Local GeoJSON] --> B
    B --> D[Leaflet polygon layer]
    E[OpenStreetMap tiles] --> F[Interactive map]
    D --> F
    F --> G[Map image export]
```

The PHP authentication and database lookup components are separate prototypes rather than required dependencies of the map visualization.

## Getting started

### Map-only demo

Install Git and Python 3, then run:

```bash
git clone https://github.com/yashxag/Web-Mapping.git
cd Web-Mapping
python -m http.server 8000
```

Open [http://localhost:8000/home.html](http://localhost:8000/home.html). Select one or more states and press Submit to display their boundaries. Use Reset to clear the overlays. An internet connection is required for CDN dependencies and map tiles. No npm build is required for the main application.

### PHP prototype

With PHP installed, run the following from the repository root:

```bash
php -S localhost:8000
```

The sign-in page is at `/index.html`. The map can currently be opened directly without signing in. The standalone `main.php` lookup endpoint additionally expects a MySQL database with a `branches` table containing `pin_code`, `latitude` and `longitude` columns. A database schema or seed script is not provided. Configure and secure the backend before using it beyond local experimentation.

## Repository structure

```text
Web-Mapping/
├── index.html                 # Sign-in prototype
├── home.html                  # Main map and state filtering
├── script.js                  # GeoJSON loading and export helpers
├── style.css                  # Application styling
├── login.php                  # Prototype authentication
├── logout.php                 # Prototype logout
├── main.php                   # Experimental PIN-code lookup
├── data/
│   └── data.geojson           # Boundary dataset (~13.6 MB)
├── images/                    # Custom marker and UI assets
├── Leaflet.BigImage-master/   # Map image export plugin
├── leaflet-easyPrint-gh-pages/
├── leaflet-routing-machine-3.2.12/
└── LICENSE
```

## Limitations and security

This is a development prototype, not a production-ready application.

- Authentication uses hardcoded credentials and the static map page is not protected by a server-side session check. Do not reuse the demo credentials.
- The database lookup interpolates user input into SQL. Use prepared statements, validation and environment-based database configuration before deployment.
- The sign-out link does not invoke the logout endpoint.
- The boundary file is relatively large and is fetched on each filter submission. Caching or simplified geometries would improve performance.
- State names and administrative boundaries should be validated against an appropriate current dataset. Single-state selections without a matching feature need defensive handling.
- Routing, spreadsheet imports, marker data and PDF utilities require further integration.
- Verify the provenance and redistribution terms of the bundled geographic dataset and image assets before reuse.

## Potential improvements

- Separate map rendering, filtering and data loading into reusable modules.
- Cache boundary data and render simplified geometries or vector tiles.
- Complete point-of-interest lookup, marker rendering and route visualization.
- Implement secure session-based authentication and database access.
- Add loading states, error handling and automated tests.

## License and attribution

Application code is licensed under the [MIT License](LICENSE). Vendored libraries retain their respective licenses. Map tiles and map data are credited to [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The bundled GeoJSON dataset's provenance is not documented here.
