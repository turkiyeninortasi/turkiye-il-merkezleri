# Centros Geográficos de los Distritos de Turquía

> **Coordenadas del centroide poligonal GADM 4.1 para 929 distritos turcos.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25677768.svg)](https://doi.org/10.5281/zenodo.25677768)
[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-green.svg)](../LICENSE)
[![Distritos](https://img.shields.io/badge/Distritos-929-blue)]()

🌐 **[Sitio en Vivo](https://turkiyeninortasi.github.io/ilceler.html)** · **[GitHub](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

| Idioma | | Idioma | |
|---|---|---|---|
| 🇹🇷 Türkçe | [tr/](../tr/README.md) | 🇬🇧 English | [en/](../en/README.md) |
| 🇪🇸 **Español** | (esta página) | 🇫🇷 Français | [fr/](../fr/README.md) |

---

## Inicio Rápido

```javascript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
  .then(r => r.json())
  .then(data => {
    const kadikoy = data.ilceler.find(i => i.ilce === 'Kadıköy' && i.il === 'İstanbul');
    console.log(kadikoy.latitude, kadikoy.longitude);
    // → 40.982148   29.079124
  });
```

## Campos de Datos

| Campo | Tipo | Descripción |
|---|---|---|
| `il` | string | Nombre de la provincia |
| `ilce` | string | Nombre del distrito |
| `latitude` | number | Latitud (WGS84) |
| `longitude` | number | Longitud (WGS84) |
| `google_maps` | string | URL de Google Maps |

## Centro Geográfico de Turquía

**39.245472°N, 35.487361°E** — Eşrefpaşa, Yozgat

## Ecosistema SYL

Construido con herramientas de [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer).

## Licencia

Licencia MIT — Libre uso con atribución.
