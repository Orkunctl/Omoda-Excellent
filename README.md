# Omoda Excellent PWA

Türkçe, koyu temalı, iPhone uyumlu araç yakıt ve gider takip uygulaması.

## Özellikler
- Yakıt dolumu, kilometre, litre, litre fiyatı ve toplam tutar kaydı
- Tam depo kayıtları arasında ortalama tüketim hesabı
- Yakıt kilometre maliyeti ve aylık yakıt grafiği
- Bakım, lastik, sigorta, kasko, MTV, muayene, yıkama ve diğer giderler
- JSON yedek alma ve geri yükleme
- Çevrimdışı açılma için service worker

## iPhone'a kurulum
PWA'nın iPhone'da ana ekrana kurulabilmesi için HTTPS üzerinden yayınlanması gerekir.
Dosyaları HTTPS destekleyen bir statik web barındırma servisine (ör. GitHub Pages veya Netlify) yükleyin.
Ardından iPhone Safari'de sitenin adresini açın:
1. Paylaş düğmesine dokunun.
2. "Ana Ekrana Ekle" seçin.
3. Ekle'ye dokunun.

## Veri saklama
Kayıtlar cihazdaki tarayıcı localStorage alanında tutulur. Tarayıcı/site verilerini silmeden önce uygulama içinden "Yedek indir" seçeneğini kullanın. Bu sürümde otomatik bulut eşitleme yoktur.

## Önemli tüketim hesabı
Tüketim, artan kilometre sırasına göre tam depo kayıtları arasındaki mesafede yapılan yakıt alımlarını toplar. İlk tam depo kaydı başlangıç noktasıdır. İlk dolumda mevcut kilometreyi doğru girin.
