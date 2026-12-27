# Türkiye İlçe Coğrafi Merkezleri

> **929 ilçenin GADM 4.1 Poligon Centroid yöntemiyle hesaplanmış coğrafi merkez koordinatları.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25677768.svg)](https://doi.org/10.5281/zenodo.25677768)
[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-green.svg)](../LICENSE)
[![İlçe](https://img.shields.io/badge/İlçe-929-blue)]()
[![WGS84](https://img.shields.io/badge/Koordinat-WGS84-lightblue)]()

🌐 **[Canlı Site](https://turkiyeninortasi.github.io/ilceler.html)** · **[GitHub](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

| Dil | | Dil | |
|---|---|---|---|
| 🇹🇷 **Türkçe** | (bu sayfa) | 🇬🇧 English | [en/](../en/README.md) |
| 🇪🇸 Español | [es/](../es/README.md) | 🇫🇷 Français | [fr/](../fr/README.md) |
| 🇸🇦 العربية | [ar/](../ar/README.md) | 🇷🇺 Русский | [ru/](../ru/README.md) |

---

## Hızlı Başlangıç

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

# Ankara ilçeleri
ankara = [i for i in data['ilceler'] if i['il'] == 'Ankara']
print(len(ankara), 'Ankara ilçesi')
# → 24 Ankara ilçesi
```

## Veri Dosyaları

| Dosya | Format | Açıklama |
|---|---|---|
| [`data/turkiye_ilceler_gadm.json`](../data/turkiye_ilceler_gadm.json) | JSON | Tam veri seti |
| [`data/turkiye_ilceler.csv`](../data/turkiye_ilceler.csv) | CSV | Tablo formatı |

## Veri Alanları

| Alan | Tür | Açıklama |
|---|---|---|
| `il` | string | İl adı |
| `ilce` | string | İlçe adı |
| `latitude` | number | Enlem (WGS84) |
| `longitude` | number | Boylam (WGS84) |
| `google_maps` | string | Google Maps linki |
| `openstreetmap` | string | OpenStreetMap linki |

## Türkiye'nin Coğrafi Merkezi

**39.245472°N, 35.487361°E** — Eşrefpaşa, Yozgat

## Yöntem

GADM 4.1 il/ilçe sınır poligonlarından **Shapely** kütüphanesi ile centroid hesaplanmıştır.
Nominatim şehir merkezini değil — **gerçek geometrik merkezi** verir.

## SYL Ekosistemi

[Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer) tarafından geliştirilen araçlarla oluşturulmuştur:
[SYL](https://github.com/mustafa-soylu-full-stack-developer/syl) · [SylAmbar](https://github.com/mustafa-soylu-full-stack-developer/sylambar) · [SylOz](https://github.com/mustafa-soylu-full-stack-developer/syloz)

## Lisans

MIT Lisansı — Kaynak göstererek serbestçe kullanılabilir.
