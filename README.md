# HSD SDÜ Web Sitesi

Huawei Student Developers SDÜ topluluğunun web sitesi. Tasarım Claude Design'da yapıldı ve dışa aktarıldı.

## Dizin yapısı

```
hsd-website/
├── public/                     Yayınlanan site (sunucunun kök dizini)
│   ├── index.html              Anasayfa
│   ├── duyurular.html          Duyurular
│   ├── bulten.html             Bülten
│   ├── ekibimiz.html           Ekibimiz
│   ├── iletisim.html           İletişim
│   ├── projeler.html           Projeler (şimdilik pasif, menüde "Yakında")
│   └── assets/
│       ├── img/                Logolar (hsd-logo.png açık tema, hsd-logo-white.png koyu tema)
│       └── vendor/dc-runtime/  Sayfaları çalıştıran Claude Design çalışma zamanı (React + support.js)
├── design/                     Tasarım kaynakları, yayınlanmaz
│   ├── canvas.json             Claude Design tuvali (artboard konumları)
│   ├── artboards/              Varyant artboard'lar: karanlık/EN, mobil, animasyon panoları
│   ├── brand/                  Orijinal logo dosyaları
│   └── EXPORT-README.md        Claude Design dışa aktarım notu
├── vercel.json                 Yayın ayarları
├── package.json
└── README.md
```

## Yerelde çalıştırma

```bash
npm install
npm run dev        # http://localhost:3000
```

Sayfalar dosyadan (`file://`) açıldığında çalışmaz; tarayıcı betikleri engeller. Her zaman bir sunucu üzerinden açın.

## Notlar

- Tema (açık/koyu) ve dil (TR/EN) sayfadaki düğmelerle değişir; ayrı sayfa gerekmez.
- `design/artboards/` altındaki dosyalar yalnızca tasarım referansıdır. Proje kökünden bir sunucu açılırsa görüntülenebilir.

## Yayın (Vercel)

Canlı adres: https://hsd-sdu.vercel.app (Vercel Hobby, ücretsiz plan)

Site GitHub reposuna bağlıdır: `main` dalına yapılan her push otomatik olarak canlıya çıkar.
Diğer dallara yapılan push'lar ayrı bir önizleme adresi alır, canlı siteyi etkilemez.

- `vercel.json` yalnızca `public/` klasörünü yayınlar ve temiz adresleri açar (`/bulten.html` → `/bulten`).
- `.vercelignore` tasarım kaynaklarının (`design/`) ve yerel dosyaların yüklenmesini engeller.
- Acil durumda elle yayın: `vercel deploy --prod`
