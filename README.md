# Portföy Sitesi

Kişisel proje portföyüm. GitHub Pages üzerinde statik olarak yayınlanmak üzere hazırlanmıştır.

## Yapı

- `index.html` - Ana sayfa
- `projects.html` - Projeler listesi
- `projects/vision-qc.html` - Vision-QC proje detay sayfası
- `assets/css/style.css` - Stil dosyası
- `assets/js/main.js` - Mobil menü davranışı
- `assets/projects/` - Proje görselleri ve videoları

## GitHub Pages ile Yayınlama

1. Bu klasörü bir GitHub reposuna gönderin.
2. GitHub repo ayarlarından **Settings > Pages** bölümüne gidin.
3. **Source** olarak `Deploy from a branch` seçin.
4. Branch olarak `main`, klasör olarak `/ (root)` seçip kaydedin.
5. Birkaç dakika sonra site GitHub Pages URL'nizde yayında olur.

## Yerelde Önizleme

Basit bir statik sunucu ile açabilirsiniz:

```bash
python -m http.server 8000
```

Sonra tarayıcıda `http://localhost:8000` adresini açın.
