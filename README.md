# Türkiye İl Coğrafi Merkezleri

> **Türkiye'nin 81 ilinin Alan Ağırlıklı Sentroid yöntemiyle hesaplanmış coğrafi merkez koordinatları.**

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-green.svg)](LICENSE)
[![81 İl](https://img.shields.io/badge/İl_Sayısı-81-blue)]()
[![WGS84](https://img.shields.io/badge/Koordinat-WGS84-orange)]()

---

## Hızlı Başlangıç

```python
import urllib.request, json

url = 'https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_iller.json'
with urllib.request.urlopen(url) as r:
    data = json.loads(r.read())

iller = data['iller']
ankara = next(il for il in iller if il['il'] == 'Ankara')
print(ankara['latitude'], ankara['longitude'])
# → 39.780785  32.609771
```

```javascript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_iller.json')
  .then(r => r.json())
  .then(data => {
    const istanbul = data.iller.find(il => il.il === 'İstanbul');
    console.log(istanbul.latitude, istanbul.longitude);
    // → 41.154395  28.893981
  });
```

## Veri Dosyaları

| Dosya | Format | Açıklama |
|---|---|---|
| [`data/turkiye_iller.json`](data/turkiye_iller.json) | JSON | Tam veri seti |
| [`data/turkiye_iller.csv`](data/turkiye_iller.csv) | CSV | Tablo formatı |

## Veri Alanları

| Alan | Tür | Açıklama |
|---|---|---|
| `il` | string | İl adı |
| `latitude` | number | Coğrafi merkez enlemi, WGS84 |
| `longitude` | number | Coğrafi merkez boylamı, WGS84 |
| `nuts_kodu` | string | NUTS-3 kodu |
| `google_maps` | string | Google Maps linki |
| `openstreetmap` | string | OpenStreetMap linki |

## Türkiye Merkezi

Türkiye'nin ulusal coğrafi merkezi: **39.245472°N, 35.487361°E** (Eşrefpaşa, Yozgat)

## Yöntem

Alan Ağırlıklı Sentroid (AWC) algoritması — GADM 4.1 il sınır verileri — WGS84 elipsoid.
Detay: [cografi-merkez-metodoloji](https://github.com/turkiyeninortasi/cografi-merkez-metodoloji)

## Lisans

MIT Lisansı — [turkiyeninortasi.github.io](https://turkiyeninortasi.github.io)


## SYL Ekosistemi / SYL Ecosystem

Bu proje [SYL Ekosistemi](https://github.com/mustafa-soylu-full-stack-developer) araçlarıyla geliştirilmiştir.
This project is built with the [SYL Ecosystem](https://github.com/mustafa-soylu-full-stack-developer) tools.

| Araç / Tool | Açıklama / Description |
|---|---|
| [SylAmbar](https://github.com/mustafa-soylu-full-stack-developer/sylambar) | JSON belge veritabanı / JSON document store |
| [SYL](https://github.com/mustafa-soylu-full-stack-developer/syl) | İki dilli programlama dili / Bilingual scripting language |
| [SylOz](https://github.com/mustafa-soylu-full-stack-developer/syloz) | Hash & doğrulama motoru / Hash & verification engine |
| [SylGor](https://github.com/mustafa-soylu-full-stack-developer/sylgor) | Static site üretici / Static site generator |

> Developed free of charge by [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer) for the benefit of everyone.
