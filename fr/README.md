# Centres Géographiques des Districts de Turquie

> **Coordonnées du centroïde polygonal GADM 4.1 pour 929 districts turcs.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25677768.svg)](https://doi.org/10.5281/zenodo.25677768)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-green.svg)](../LICENSE)
[![Districts](https://img.shields.io/badge/Districts-929-blue)]()

🌐 **[Site en Direct](https://turkiyeninortasi.github.io/ilceler.html)** · **[GitHub](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

| Langue | | Langue | |
|---|---|---|---|
| 🇹🇷 Türkçe | [tr/](../tr/README.md) | 🇬🇧 English | [en/](../en/README.md) |
| 🇪🇸 Español | [es/](../es/README.md) | 🇫🇷 **Français** | (cette page) |

---

## Démarrage Rapide

```javascript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
  .then(r => r.json())
  .then(data => {
    const kadikoy = data.ilceler.find(i => i.ilce === 'Kadıköy' && i.il === 'İstanbul');
    console.log(kadikoy.latitude, kadikoy.longitude);
  });
```

## Champs de Données

| Champ | Type | Description |
|---|---|---|
| `il` | string | Nom de la province |
| `ilce` | string | Nom du district |
| `latitude` | number | Latitude (WGS84) |
| `longitude` | number | Longitude (WGS84) |

## Centre Géographique de Turquie

**39.245472°N, 35.487361°E** — Eşrefpaşa, Yozgat

## Écosystème SYL

Développé avec les outils de [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer).

## Licence

Licence MIT — Utilisation libre avec attribution.
