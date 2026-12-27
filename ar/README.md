# المراكز الجغرافية للمناطق التركية

> **إحداثيات مركز المضلع GADM 4.1 لـ929 منطقة تركية.**

[![الترخيص: MIT](https://img.shields.io/badge/الترخيص-MIT-green.svg)](../LICENSE)
[![المناطق](https://img.shields.io/badge/المناطق-929-blue)]()

🌐 **[الموقع المباشر](https://turkiyeninortasi.github.io/ilceler.html)** · **[GitHub](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

| اللغة | | اللغة | |
|---|---|---|---|
| 🇹🇷 Türkçe | [tr/](../tr/README.md) | 🇬🇧 English | [en/](../en/README.md) |
| 🇸🇦 **العربية** | (هذه الصفحة) | 🇫🇷 Français | [fr/](../fr/README.md) |

---

## البدء السريع

```javascript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
  .then(r => r.json())
  .then(data => {
    const kadikoy = data.ilceler.find(i => i.ilce === 'Kadıköy' && i.il === 'İstanbul');
    console.log(kadikoy.latitude, kadikoy.longitude);
  });
```

## حقول البيانات

| الحقل | النوع | الوصف |
|---|---|---|
| `il` | string | اسم المحافظة |
| `ilce` | string | اسم المنطقة |
| `latitude` | number | خط العرض (WGS84) |
| `longitude` | number | خط الطول (WGS84) |

## المركز الجغرافي لتركيا

**39.245472°N, 35.487361°E** — إيشرفباشا، يوزغات

## نظام SYL

تم التطوير باستخدام أدوات [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer).

## الترخيص

رخصة MIT — استخدام حر مع الإسناد.
