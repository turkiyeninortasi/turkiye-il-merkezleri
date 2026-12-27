# 土耳其区县地理中心

> **基于GADM 4.1多边形质心方法计算的929个土耳其区县地理坐标。**

[![许可证: MIT](https://img.shields.io/badge/许可证-MIT-green.svg)](../LICENSE)
[![区县](https://img.shields.io/badge/区县-929-blue)]()

🌐 **[在线地图](https://turkiyeninortasi.github.io/ilceler.html)** · **[GitHub](https://github.com/turkiyeninortasi/turkiye-il-merkezleri)** · **[Issues](https://github.com/turkiyeninortasi/turkiye-il-merkezleri/issues)**

| 语言 | | 语言 | |
|---|---|---|---|
| 🇹🇷 Türkçe | [tr/](../tr/README.md) | 🇬🇧 English | [en/](../en/README.md) |
| 🇨🇳 **中文** | (本页) | 🇫🇷 Français | [fr/](../fr/README.md) |

---

## 快速开始

```javascript
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_ilceler_gadm.json')
  .then(r => r.json())
  .then(data => {
    const kadikoy = data.ilceler.find(i => i.ilce === 'Kadıköy' && i.il === 'İstanbul');
    console.log(kadikoy.latitude, kadikoy.longitude);
  });
```

## 数据字段

| 字段 | 类型 | 描述 |
|---|---|---|
| `il` | string | 省份名称 |
| `ilce` | string | 区县名称 |
| `latitude` | number | 纬度 (WGS84) |
| `longitude` | number | 经度 (WGS84) |

## 土耳其地理中心

**北纬39.245472°，东经35.487361°** — 埃什雷夫帕沙，约兹加特

## SYL生态系统

使用[Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer)的工具构建。

## 许可证

MIT许可证 — 注明来源后可自由使用。
