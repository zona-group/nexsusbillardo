# Nexsus Billardo

Tarayıcıda çalışan 3D bilardo (8 top / blackball) oyunu. Loş bir bar salonunda, aynı cihazda iki oyuncu.

## Özellikler
- three.js ile 3D masa, ıstakanın arkasından kamera, üstten görünüm
- Kayma ve yuvarlanma fiziği (beyaz top çarpınca dönüşüyle devam eder)
- 8 top kuralları: renk seçimi, faul, siyah 8; açılışta beyaz çizginin üstü/gerisi
- Gerçek kayıtlı top sesleri (`sounds/`)
- Mixamo karakteri (`models/c1.js`, GLB base64 olarak gömülü)
- Sanal jeton (gerçek para yok)

## Çalıştırma
Statik bir sayfa: herhangi bir web sunucusundan `index.html` açılır.

```
npx serve .
```

GitHub Pages ile yayınlamak için: Settings → Pages → Branch: `main` / root.

## Kontroller
- Nişan: parmağını sağa-sola kaydır (ya da masaya dokun)
- Vuruş: ıstakayı aşağı çek, bırak
- 🎥 üstten görünüm, 🔊 ses
