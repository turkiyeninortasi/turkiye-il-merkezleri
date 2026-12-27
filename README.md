# Türkiye İlçe Coğrafi Merkezleri

> **929 ilçenin GADM 4.1 Poligon Centroid yöntemiyle hesaplanmış coğrafi merkez koordinatları.**

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-green.svg)](LICENSE)
[![İlçe](https://img.shields.io/badge/İlçe-929-blue)]()
[![İl](https://img.shields.io/badge/İl-81-orange)]()
[![Koordinat](https://img.shields.io/badge/Koordinat-WGS84-lightblue)]()
[![SYL](https://img.shields.io/badge/SYL-Ecosystem-yellow)](https://github.com/mustafa-soylu-full-stack-developer/syl)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25677768.svg)](https://doi.org/10.5281/zenodo.25677768)

🌐 **[Canlı Site / Live Site](https://turkiyeninortasi.github.io/ilceler.html)** · **[Ana Proje / Main Project](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

---

## 🌍 Dil Seçin / Choose Language

| Dil / Language | README |
|---|---|
| 🇹🇷 Türkçe | [tr/README.md](tr/README.md) |
| 🇬🇧 English | [en/README.md](en/README.md) |
| 🇪🇸 Español | [es/README.md](es/README.md) |
| 🇫🇷 Français | [fr/README.md](fr/README.md) |
| 🇸🇦 العربية | [ar/README.md](ar/README.md) |
| 🇷🇺 Русский | [ru/README.md](ru/README.md) |
| 🇩🇪 Deutsch | [de/README.md](de/README.md) |
| 🇨🇳 中文 | [zh/README.md](zh/README.md) |

---

## Hızlı Başlangıç / Quick Start

### JavaScript
```javascript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
  .then(r => r.json())
  .then(d => {
    const kadikoy = d.ilceler.find(i => i.ilce === 'Kadıköy' && i.il === 'İstanbul');
    console.log(kadikoy.latitude, kadikoy.longitude);
    // → 40.982148   29.079124
  });
```

### Python
```python
import urllib.request, json

url = 'https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json'
with urllib.request.urlopen(url) as r:
    data = json.loads(r.read())

# Ankara ilçeleri
ankara = [i for i in data['ilceler'] if i['il'] == 'Ankara']
print(len(ankara), 'Ankara ilçesi')
# → 24 Ankara ilçesi

# Belirli ilçe
kangal = next(i for i in data['ilceler'] if i['ilce'] == 'Kangal')
print(kangal['latitude'], kangal['longitude'])
# → 39.214358   37.413033
```

### R
```r
library(jsonlite)
data <- fromJSON('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
ilceler <- data$ilceler
head(ilceler[ilceler$il == "İstanbul", c("ilce","latitude","longitude")])
```

---

## Veri Dosyaları / Data Files

| Dosya / File | Format | Açıklama / Description |
|---|---|---|
| [`data/turkiye_ilceler_gadm.json`](data/turkiye_ilceler_gadm.json) | JSON | Tam veri seti / Full dataset |
| [`data/turkiye_ilceler.csv`](data/turkiye_ilceler.csv) | CSV | Tablo formatı / Table format |

## API Endpoint'leri / API Endpoints

```
GET https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json
```

## Veri Alanları / Data Fields

| Alan / Field | Tür / Type | Açıklama / Description |
|---|---|---|
| `il` | string | İl adı / Province name |
| `ilce` | string | İlçe adı / District name |
| `latitude` | number | Enlem, WGS84 / Latitude, WGS84 |
| `longitude` | number | Boylam, WGS84 / Longitude, WGS84 |
| `google_maps` | string | Google Maps linki / Google Maps URL |
| `openstreetmap` | string | OpenStreetMap linki / OSM URL |
| `kaynak` | string | Veri kaynağı / Data source |

## Yöntem / Method

**GADM 4.1 Poligon Centroid** — Nominatim'in şehir merkezini değil, **il/ilçe sınır poligonunun gerçek geometrik merkezini** verir.

```python
from shapely.geometry import shape

geom = shape(feature["geometry"])
c = geom.centroid
if not geom.contains(c):
    c = geom.representative_point()

latitude  = round(c.y, 6)
longitude = round(c.x, 6)
```

## Türkiye'nin Coğrafi Merkezi / Geographic Center of Turkey

**39.245472°N, 35.487361°E** — Eşrefpaşa, Yozgat

## İlgili Projeler / Related Projects

| Proje / Project | Açıklama / Description |
|---|---|
| [Türkiye'nin Ortası](https://turkiyeninortasi.github.io) | Ana site, interaktif harita |
| [turkiye-il-merkezleri](https://github.com/turkiyeninortasi/turkiye-il-merkezleri) | 81 il koordinatları |
| [cografi-merkez-metodoloji](https://github.com/turkiyeninortasi/cografi-merkez-metodoloji) | Hesaplama metodolojisi |
| [Middle of Countries](https://middleofcountries.github.io) | Tüm ülkeler merkez koordinatları |

## Teknik Parametreler / Technical Parameters

| Parametre | Değer |
|---|---|
| Veri kaynağı | GADM 4.1 — UC Davis (gadm.org) |
| Algoritma | Shapely 2.x centroid + representative_point |
| Koordinat sistemi | WGS84 (EPSG:4326) |
| Hassasiyet | 6 ondalık basamak (~11 cm) |
| İl sayısı | 81 |
| İlçe sayısı | 929 |

## SYL Ekosistemi / SYL Ecosystem

Bu proje [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer) tarafından geliştirilen SYL ekosistemi ile oluşturulmuştur.

| Araç | Açıklama |
|---|---|
| [SYL](https://github.com/mustafa-soylu-full-stack-developer/syl) | İki dilli programlama dili |
| [SylAmbar](https://github.com/mustafa-soylu-full-stack-developer/sylambar) | JSON belge veritabanı |
| [SylOz](https://github.com/mustafa-soylu-full-stack-developer/syloz) | Hash & doğrulama motoru |

> *Mustafa SOYLU tarafından insanlık adına ücretsiz geliştirilmiştir.*
> *Developed free of charge by Mustafa SOYLU for the benefit of everyone.*

## Atıf / Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25677768.svg)](https://doi.org/10.5281/zenodo.25677768)

**Türkçe:**
> Türkiye'nin Ortası Araştırma Projesi. (2026). *Türkiye İl ve İlçe Coğrafi Merkezleri — GADM 4.1 Poligon Centroid Koordinatları*. Zenodo. https://doi.org/10.5281/zenodo.25677768

**English:**
> Türkiye'nin Ortası Research Project. (2026). *Geographic Centers of Turkey: Province and District Centroids (GADM 4.1)*. Zenodo. https://doi.org/10.5281/zenodo.25677768

```bibtex
@dataset{turkiyeninortasi2026,
  author    = {Türkiye'nin Ortası Araştırma Projesi},
  title     = {Geographic Centers of Turkey: Province and District Centroids (GADM 4.1)},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25677768},
  url       = {https://doi.org/10.5281/zenodo.25677768}
}
```

## Lisans / License

MIT Lisansı — Kaynak göstererek serbestçe kullanılabilir.
MIT License — Free to use with attribution.
