# Географические центры районов Турции

> **Координаты центроидов полигонов GADM 4.1 для 929 районов Турции.**

[![Лицензия: MIT](https://img.shields.io/badge/Лицензия-MIT-green.svg)](../LICENSE)
[![Районы](https://img.shields.io/badge/Районы-929-blue)]()

🌐 **[Сайт](https://turkiyeninortasi.github.io/ilceler.html)** · **[GitHub](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

| Язык | | Язык | |
|---|---|---|---|
| 🇹🇷 Türkçe | [tr/](../tr/README.md) | 🇬🇧 English | [en/](../en/README.md) |
| 🇷🇺 **Русский** | (эта страница) | 🇫🇷 Français | [fr/](../fr/README.md) |

---

## Быстрый старт

```javascript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
  .then(r => r.json())
  .then(data => {
    const kadikoy = data.ilceler.find(i => i.ilce === 'Kadıköy' && i.il === 'İstanbul');
    console.log(kadikoy.latitude, kadikoy.longitude);
  });
```

## Поля данных

| Поле | Тип | Описание |
|---|---|---|
| `il` | string | Название провинции |
| `ilce` | string | Название района |
| `latitude` | number | Широта (WGS84) |
| `longitude` | number | Долгота (WGS84) |

## Географический центр Турции

**39.245472°с.ш., 35.487361°в.д.** — Эшрефпаша, Йозгат

## Экосистема SYL

Создано с инструментами [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer).

## Лицензия

Лицензия MIT — Свободное использование с указанием авторства.
