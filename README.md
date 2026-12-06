<img width="256" height="256" alt="icon" src="https://github.com/user-attachments/assets/db31bf6e-8efc-4fb7-8549-21e3aaf1c08a" />


# Turan — Vektör Çizim Stüdyosu

Windows için SVG tabanlı, profesyonel vektör çizim programlarına alışık kullanıcılar için tasarlanmış bir çizim uygulaması. Arayüz tamamen Türkçedir.

## Özellikler

- **Araçlar:** Seçim, Doğrudan Seçim, Sihirli Değnek, Kement, Kalem ve bağlantı noktası araçları, Eğrilik, Yazı, Çizgi/Yay/Spiral, Dikdörtgen/Yuvarlak Dikdörtgen/Elips/Çokgen/Yıldız, Fırça, Kurşun Kalem, Düzleştirme, Silgi, Makas, Bıçak, Döndür/Yansıt/Ölçekle/Eğ, Genişlik, Serbest Dönüştürme, Şekil Oluşturucu, Canlı Boya, Çalışma Yüzeyi, Ağ, Degrade, Damlalık, Ölçüm, Geçiş, Sütun Grafiği, El, Yakınlaştırma
- **Paneller:** Özellikler, Katmanlar, Kitaplıklar, Renk, Renk Örnekleri, Degrade, Kontur, Saydamlık, Dönüştür, Hizala, Yol Bulucu, Karakter
- **Görüntü İzleme:** Görseli düzenlenebilir vektör yollara çevirir (siyah-beyaz, geometrik logo, renkli ön ayarlar)
- **Yazı tipleri:** Bilgisayardaki tüm yazı tiplerini listeler; .ttf/.otf/.woff dosyası eklenebilir; metni anahatlara dönüştürür
- **Belgeler:** Çoklu sekme, SVG kaydet/aç, PNG/JPG/WebP/PDF dışa aktarma, kılavuzlar, akıllı kılavuzlar, ızgara, sürüm geçmişi, şablonlar

<img width="1535" height="813" alt="image" src="https://github.com/user-attachments/assets/8afc3a32-72c4-47e8-b4a8-da3b6524dc8e" />


## Kullanım

**Hazır sürüm:** `dist/Turan.html` dosyasını Edge veya Chrome ile açabilirsiniz.

**Kaynaktan çalıştırma** (Node.js 18+ gerekir):

```bash
npm install
npm start          # masaüstü uygulaması olarak açar
npm run build      # dist/Turan.html dosyasını yeniden üretir
npm run dist:win   # out/Turan-win32-x64/Turan.exe üretir
```

## Proje yapısı

```
src/         Uygulama kaynağı (index.html + app.js, ui1.js, ui2.js, ui3.js)
electron/    Masaüstü (Windows) kabuğu
assets/      Logo ve simgeler
dist/        Tek dosyalık derlenmiş sürüm
build.js     Kaynakları ve kütüphaneleri tek HTML'de birleştirir
```

## Klavye kısayolları

Uygulama içinde **Düzenle › Klavye Kısayolları** (Alt+Shift+Ctrl+K) menüsünden tamamını görebilirsiniz.

---

Üçüncü taraf kütüphaneler için bkz. [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
