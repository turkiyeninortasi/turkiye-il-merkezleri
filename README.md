# Türkiye İl Merkez Koordinatları

> **81 ilin coğrafi merkez koordinatları** — WGS84, elle doğrulanmış

## Veri Hakkında

- **Kaynak:** TÜİK idari bölünüş + Google Maps doğrulaması  
- **Koordinat sistemi:** WGS84  
- **Format:** JSON  
- **Son güncelleme:** 2026  

## Kullanım

```js
fetch('https://raw.githubusercontent.com/turkiyeninortasi/turkiye-il-merkezleri/main/data/turkiye_iller.json')
  .then(r => r.json())
  .then(data => {
    data.iller.forEach(il => {
      console.log(il.il, il.latitude, il.longitude);
    });
  });
```

## Veri Örneği

| İl | Enlem | Boylam | Google Maps |
|---|---|---|---|
| Ankara | 39.9334 | 32.8597 | [Harita](https://www.google.com/maps?q=39.9334,32.8597) |
| İstanbul | 41.0082 | 28.9784 | [Harita](https://www.google.com/maps?q=41.0082,28.9784) |
| İzmir | 38.4192 | 27.1287 | [Harita](https://www.google.com/maps?q=38.4192,27.1287) |

## Türkiye Coğrafi Merkezi

> **39.245472°N, 35.487361°E** — Eşrefpaşa, Yozgat

## Lisans

MIT — Serbestçe kullanılabilir, kaynak gösterilmesi ricası.

---

Built with [SYL Ecosystem](https://github.com/mustafa-soylu-full-stack-developer)
