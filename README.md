# FishCost

Fish Club için iPhone uyumlu PWA: malzeme alış fiyatı, gram/ml/adet birim maliyeti, reçete maliyeti, hedef food cost, dükkân fiyatı ve platform fiyatı.

## Yayınlama
Dosyaları GitHub deposunun kök dizinine yükleyin. GitHub Pages: Deploy from a branch, main, /(root).

## iPhone kurulumu
HTTPS adresini Safari'de açın > Paylaş > Ana Ekrana Ekle.

## Hesaplama varsayımı
Dükkân fiyatı = reçete maliyeti / hedef food cost.
Platform fiyatı, indirim sonrası tutardan komisyon ve komisyon KDV'si kesildiği ve sipariş başına kurye giderinin işletmede kaldığı varsayımıyla hedef food cost'a göre geriye doğru hesaplanır. Komisyon, KDV, indirim ve kurye oranlarını Ayarlar bölümünde işletmenizin sözleşmesine göre güncelleyin.

Kayıtlar cihazın tarayıcısında localStorage ile saklanır. Düzenli JSON yedeği alın. Bulut eşitleme bulunmaz.

## Marka görseli
Fish Club logosu `fishclub-logo.jpg` olarak uygulama üst bölümünde ve uygulama simgelerinde kullanılır.
