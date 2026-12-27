# Turkey District Geographic Centers

> **GADM 4.1 Polygon Centroid coordinates for 929 Turkish districts.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25677768.svg)](https://doi.org/10.5281/zenodo.25677768)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![Districts](https://img.shields.io/badge/Districts-929-blue)]()
[![WGS84](https://img.shields.io/badge/Coordinates-WGS84-lightblue)]()

🌐 **[Live Site](https://turkiyeninortasi.github.io/ilceler.html)** · **[GitHub](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

| Language | | Language | |
|---|---|---|---|
| 🇹🇷 Türkçe | [tr/](../tr/README.md) | 🇬🇧 **English** | (this page) |
| 🇪🇸 Español | [es/](../es/README.md) | 🇫🇷 Français | [fr/](../fr/README.md) |
| 🇸🇦 العربية | [ar/](../ar/README.md) | 🇷🇺 Русский | [ru/](../ru/README.md) |

---

## Quick Start

```javascript
// JavaScript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
  .then(r => r.json())
  .then(data => {
    const kadikoy = data.ilceler.find(i => i.ilce === 'Kadıköy' && i.il === 'İstanbul');
    console.log(kadikoy.latitude, kadikoy.longitude);
    // → 40.982148   29.079124
  });
```

```python
# Python
import urllib.request, json

with urllib.request.urlopen('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json') as r:
    data = json.loads(r.read())

# Istanbul districts
istanbul = [i for i in data['ilceler'] if i['il'] == 'İstanbul']
print(len(istanbul), 'Istanbul districts')
# → 39 Istanbul districts
```

## Data Files

| File | Format | Description |
|---|---|---|
| [`data/turkiye_ilceler_gadm.json`](../data/turkiye_ilceler_gadm.json) | JSON | Full dataset |
| [`data/turkiye_ilceler.csv`](../data/turkiye_ilceler.csv) | CSV | Table format |

## Data Fields

| Field | Type | Description |
|---|---|---|
| `il` | string | Province name |
| `ilce` | string | District name |
| `latitude` | number | Latitude (WGS84) |
| `longitude` | number | Longitude (WGS84) |
| `google_maps` | string | Google Maps URL |
| `openstreetmap` | string | OpenStreetMap URL |

## Geographic Center of Turkey

**39.245472°N, 35.487361°E** — Eşrefpaşa, Yozgat

## Method

GADM 4.1 province/district boundary polygons → **Shapely** centroid computation.
Returns the **true geometric center**, not the city center (Nominatim).

## Technical Parameters

| Parameter | Value |
|---|---|
| Data source | GADM 4.1 — UC Davis (gadm.org) |
| Algorithm | Shapely 2.x centroid + representative_point |
| Coordinate system | WGS84 (EPSG:4326) |
| Precision | 6 decimal places (~11 cm) |
| Provinces | 81 |
| Districts | 929 |

## SYL Ecosystem

Built with tools by [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer):
[SYL](https://github.com/mustafa-soylu-full-stack-developer/syl) · [SylAmbar](https://github.com/mustafa-soylu-full-stack-developer/sylambar) · [SylOz](https://github.com/mustafa-soylu-full-stack-developer/syloz)

> *Developed free of charge by Mustafa SOYLU for the benefit of everyone.*

## License

MIT License — Free to use with attribution.
