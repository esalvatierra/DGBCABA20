# CLAUDE.md

## Project Overview

This is a **geographic and demographic data repository** for Buenos Aires (Ciudad Autonoma de Buenos Aires - CABA). It contains GeoJSON boundary files and CSV datasets used for data analysis, mapping, and educational exercises related to Buenos Aires neighborhoods and communes.

There is **no application code, build system, or runtime** in this repository — it is purely a curated collection of data files.

## Repository Structure

```
DGBCABA20/
├── CABA_barrios.geojson           # Neighborhood (barrio) polygon boundaries
├── CABA_comunas.geojson           # Commune (comuna) multi-polygon boundaries
├── caba_pob_barrios_2010.csv      # 2010 census population by neighborhood
├── datos_ejercicios.csv           # Sample numeric dataset (1000 rows, 2 variables)
├── farmacias19.csv                # Pharmacy counts by neighborhood (2019)
├── gcba_contactos.csv             # Contact/POI counts by neighborhood
└── mortalidad_infantil_caba_16.csv # 2016 infant mortality rates by commune
```

## Data Files

### GeoJSON (Geographic Boundaries)

| File | Contents | Geometry | Key Properties |
|------|----------|----------|----------------|
| `CABA_barrios.geojson` | 48 Buenos Aires neighborhoods | Polygon | `BARRIO`, `COMUNA`, `PERIMETRO`, `AREA` |
| `CABA_comunas.geojson` | 15 Buenos Aires communes | MultiPolygon | `comunas`, `barrios`, `perimetro`, `area` |

- Coordinate reference system: WGS84 (longitude, latitude)
- Standard RFC 7946 GeoJSON format

### CSV (Tabular Data)

| File | Rows | Schema | Description |
|------|------|--------|-------------|
| `caba_pob_barrios_2010.csv` | 48 | `BARRIO, POBLACION` | 2010 census population per neighborhood |
| `farmacias19.csv` | 48 | `BARRIO, FARMACIAS` | Pharmacy count per neighborhood |
| `gcba_contactos.csv` | 48 | `BARRIO, CONTACTOS` | Contact records per neighborhood |
| `mortalidad_infantil_caba_16.csv` | 15 | `Comuna, Tasa2016` | Infant mortality rate per commune |
| `datos_ejercicios.csv` | 1000 | `V1, V2` | Numeric exercise/sample data |

## Key Conventions

### Naming

- **Neighborhood names** are in UPPERCASE (e.g., `PALERMO`, `ALMAGRO`)
- **File prefix** `CABA_` is used for geographic boundary files
- **Year suffixes** in filenames indicate the data year (e.g., `farmacias19` = 2019, `_16` = 2016)

### Data Quality Notes

- Neighborhood name formatting is inconsistent across CSV files (e.g., `VILLA GRAL. MITRE` vs `VILLAGRAL.MITRE`). When joining datasets, normalize neighborhood names first.
- `gcba_contactos.csv` has character encoding issues (e.g., `NUNEZ` may appear as `NU?EZ`). Handle encoding carefully when reading this file.
- The 48 neighborhoods map to 15 communes. The barrio-to-comuna mapping is available in both GeoJSON files.

### Geographic Hierarchy

Buenos Aires is divided into:
- **15 Communes** (administrative subdivisions) — see `CABA_comunas.geojson` and `mortalidad_infantil_caba_16.csv`
- **48 Neighborhoods (Barrios)** — see `CABA_barrios.geojson` and the neighborhood-level CSV files

## Development Workflow

Since this is a data-only repository, there are no build steps, tests, or CI/CD pipelines.

- **Adding data**: Upload new CSV or GeoJSON files with descriptive filenames following existing conventions
- **Updating data**: Replace existing files and document the data source/year
- **Version control**: Commit messages should describe what data was added or changed

## No Build / Test / Lint Commands

This repository has no:
- Package manager (`package.json`, `requirements.txt`, etc.)
- Build system or compilation step
- Test suite
- Linter or formatter configuration
- CI/CD pipeline
- Dockerfile or deployment configuration
