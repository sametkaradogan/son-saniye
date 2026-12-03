# Son Saniye

Tek parmakla oynanan, mobil tarayıcılar için hazırlanmış refleks oyunu. Kurulum veya harici kütüphane gerekmez.

## Oyna

- GitHub Pages: https://sametkaradogan.github.io/son-saniye/
- Yerelde `index.html` dosyasını tarayıcıda aç.

## Kontroller

Oyuna başladıktan sonra oyun alanının herhangi bir yerine dokun/tıkla. Klavyede `Space` veya `Enter`. Gösterge hedef bölgedeyken dokun. 3 canın var; yanlış dokunuş can götürür.

## Bölümler

Her 5 başarılı dokunuşta yeni bölüm açılır. İlk beş bölümün her birinin kendi görünümü ve mekaniği vardır:

1. **Isınma:** Tek, geniş yeşil hedef; temel zamanlama.
2. **Yanma Odası:** Rastgele yanma uyarısı belirir; uyarı sırasında dokunmamak gerekir. Hedef daralır.
3. **Ters Dünya:** Gösterge bazı turlarda kısa süre ters yönde hareket eder.
4. **Sahte Hedef:** Kırmızı tuzak bölgesi eklenir; yeşile dokun, kırmızıdan kaçın.
5. **Çift Kapı:** İki farklı yeşil hedef alanından biri isabet için yeterlidir.

Beşinci bölümden sonra bu mekanikler hız ve hedef genişliği artan Ustalık modunda sürer.

## Gelir modeli

Bu web prototipi reklam veya uygulama içi satın alma içermez. Önce oyun döngüsünü test ediyoruz; mağaza dağıtımı ve gelir entegrasyonu için ayrıca platform uyumlu reklam/IAP, gizlilik bildirimi ve kullanıcı testi gerekir.

## Lisans

MIT
