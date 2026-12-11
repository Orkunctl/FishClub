# FishCost · Fish Club

iPhone uyumlu PWA. Toz mavi tema, Fish Club logosu, malzeme kartları, ürün reçeteleri, food cost fiyatlandırması ve çok satırlı sipariş fişi.

## Sipariş fişi
- Birden fazla kayıtlı ürün aynı fişe eklenebilir.
- Her satır için adet ve o anki satış birim fiyatı manuel girilir.
- Ürün maliyeti kayıtlı reçeteden alınır.
- İndirim, komisyon, komisyon KDV'si ve kurye her fişte düzenlenebilir.
- Kalan = Genel toplam - ürün maliyeti - indirim - komisyon - komisyon KDV'si - kurye.
- Komisyon indirim düşüldükten sonraki tutardan, komisyon KDV'si komisyon bedelinden hesaplanır.
- Kurye fiş başına sabit tutardır.

## Yayınlama
ZIP içindeki dosyaları GitHub deposunun kök dizinine yükleyin ve Pages'i main / (root) olarak kullanın.

## Veri
Mevcut `fishcost-v1` yerel kayıt anahtarı korunmuştur. Yine de güncellemeden önce Ayarlar bölümünden JSON yedeği alın. Veriler bu cihaz ve tarayıcıda saklanır; bulut eşitleme yoktur.
