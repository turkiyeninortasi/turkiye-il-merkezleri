# Geographische Zentren der türkischen Bezirke

> **GADM 4.1 Polygon-Schwerpunkt-Koordinaten für 929 türkische Bezirke.**

[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-green.svg)](../LICENSE)
[![Bezirke](https://img.shields.io/badge/Bezirke-929-blue)]()

🌐 **[Live-Site](https://turkiyeninortasi.github.io/ilceler.html)** · **[GitHub](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

| Sprache | | Sprache | |
|---|---|---|---|
| 🇹🇷 Türkçe | [tr/](../tr/README.md) | 🇬🇧 English | [en/](../en/README.md) |
| 🇩🇪 **Deutsch** | (diese Seite) | 🇫🇷 Français | [fr/](../fr/README.md) |

---

## Schnellstart

```javascript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
  .then(r => r.json())
  .then(data => {
    const kadikoy = data.ilceler.find(i => i.ilce === 'Kadıköy' && i.il === 'İstanbul');
    console.log(kadikoy.latitude, kadikoy.longitude);
  });
```

## Datenfelder

| Feld | Typ | Beschreibung |
|---|---|---|
| `il` | string | Provinzname |
| `ilce` | string | Bezirksname |
| `latitude` | number | Breitengrad (WGS84) |
| `longitude` | number | Längengrad (WGS84) |

## Geographischer Mittelpunkt der Türkei

**39.245472°N, 35.487361°O** — Eşrefpaşa, Yozgat

## SYL-Ökosystem

Entwickelt mit Werkzeugen von [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer).

## Lizenz

MIT-Lizenz — Freie Nutzung mit Namensnennung.
