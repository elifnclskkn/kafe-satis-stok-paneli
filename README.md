[README (1).md](https://github.com/user-attachments/files/35924483/README.1.md)
# Mola Kahve · Satış ve Stok Defteri

Küçük bir kafenin satışlarını, kârını ve stoklarını tek ekranda takip etmek için yaptığım bir web uygulaması. Tek bir `index.html` dosyası, hiçbir kütüphane ya da kurulum yok; tarayıcıda açınca çalışıyor.

<!-- Burayı kendi cümlelerinle yaz: projeye neden başladın, neden kafe seçtin? -->
Yönetim Bilişim Sistemleri 1. sınıf öğrencisiyim. Bir işletmenin ham satış kayıtlarından karar verirken işe yarayan bilgiler (hangi ürün kâr getiriyor, ne zaman sipariş vermeli) nasıl çıkarılır, bunu kendim kurarak görmek istedim.

![Ekran görüntüsü](screenshot.png)

**Canlı demo:** https://elifnclskkn.github.io/kafe-satis-stok-paneli/

## Neler yapabiliyor?

- **Satış kaydı:** Ürün ve adet seçiliyor; tutar, kâr ve kalan stok önceden görünüyor. Stok yetmiyorsa satış yapılamıyor. Yanlış girilen satış, bildirimdeki "Geri al" ile iptal edilebiliyor.
- **Stok girişi ve yeni ürün:** Tedarikçiden gelen ürünler stoğa ekleniyor. Yeni ürün eklerken maliyet de giriliyor ve kâr marjı anında hesaplanıyor.
- **Özet kartlar:** Ciro, brüt kâr (marjıyla birlikte), satılan ürün ve kritik stok. Her kartta önceki döneme göre değişim yüzdesi var.
- **Dönem ve kategori filtresi:** Bugün / 7 gün / 30 gün ve kategori seçimi tüm rakamları birlikte değiştiriyor.
- **Grafikler:** Günlük (bugün seçiliyse saatlik) ciro grafiği ve kategori ya da ürün bazında ciro / kâr / adet dağılımı.
- **Ürün tablosu:** Arama, sıralama ve "sadece kritik stok" filtresi.
- **Otomatik not:** Sağ üstteki not kâğıdı verilere bakıp en çok satanı, en kârlı kategoriyi ve yakında bitecek ürünü kendisi yazıyor.
- **CSV:** Seçili dönemin satışları Excel'de düzgün açılan bir CSV olarak indirilebiliyor.
- Gece modu var, telefonda da çalışıyor, veriler tarayıcıda (`localStorage`) saklanıyor.

## Üzerinde en çok düşündüğüm kısımlar

**ABC analizi.** Ürünleri son 30 günün cirosuna göre sıralayıp kümülatif paya bakıyorum: cironun ilk %80'ini getirenler A, sonraki %15'i B, kalanı C. Stok yönetiminde hangi ürüne daha çok dikkat etmek gerektiğini gösteriyor.

**Stok kaç gün yeter + sipariş önerisi.** Her ürünün son 14 gündeki ortalama günlük satışını hesaplayıp mevcut stoğu buna bölüyorum. 5 günden az yetecek ya da stoğu 5'in altına düşen ürünler sipariş listesine giriyor. Önerilen miktar stoğu 14 günlük seviyeye tamamlıyor. Liste tek tıkla panoya kopyalanabiliyor.

**Adil karşılaştırma.** "Bugün"ü dünün tamamıyla değil, dünün aynı saatine kadar olan kısmıyla karşılaştırıyorum. Yoksa sabah saatlerinde her gün "düşüş" görünüyordu.

**Satışları tek tek kayıt olarak tutmak.** Her satış o anki fiyat ve maliyetle saklanıyor. Ciro, kâr ve grafikler bu kayıtlardan hesaplanıyor, böylece bir ürünün fiyatı sonradan değişse de geçmiş raporlar bozulmuyor. Aynı sebeple silinen ürünleri gerçekten silmiyorum, arşivliyorum.

**Gerçekçi örnek veri.** 60 günlük örnek satış geçmişini kod üretiyor: hafta sonları daha kalabalık, öğleden sonra yoğun, bazı ürünler daha popüler. Tohumlu (seeded) bir rastgele sayı üreteci kullandığım için her yüklemede benzer bir geçmiş oluşuyor.

## Nasıl çalıştırılır?

`index.html` dosyasını indirip tarayıcıda açman yeterli. "Örnek verileri yükle" butonu her şeyi başlangıç haline döndürüyor.

## Kodun yapısı

Kod `index.html` içinde bölümlere ayrılmış durumda:

```
AYARLAR        → kritik stok sınırı, sipariş günü gibi sabitler
ÖRNEK VERİ     → ürünler ve 60 günlük satış geçmişi üretimi
VERİ           → localStorage'dan okuma / kaydetme
HESAPLAMALAR   → ciro, kâr, satış hızı, ABC sınıfları, sipariş listesi
EKRANA ÇİZME   → kartlar, SVG grafik, tablo, fiş
İŞLEMLER       → satış, geri alma, stok girişi, ürün ekleme, CSV
OLAYLAR        → butonlar, formlar, filtreler
```

Her işlemden sonra veri güncelleniyor, kaydediliyor ve `render()` ekranı baştan çiziyor. Grafikleri hazır bir kütüphane kullanmadan SVG ile kendim çiziyorum.

Veri modeli:

```js
// ürün
{ id: 6, name: 'Brownie', category: 'Tatlı', price: 135, cost: 45, stock: 18, archived: false }

// satış
{ id: 1897, productId: 6, qty: 2, price: 135, cost: 45, date: 1765000000000 }
```

## Neler öğrendim?

<!-- Burayı mutlaka kendin doldur. Örneğin: ilk zorlandığın şey neydi, nasıl çözdün,
     hangi kısmı yaparken en çok keyif aldın? Mülakatta en çok buradan soru gelir. -->

- ...
- ...

## Sırada ne var?

- [ ] Aynı anda birden fazla ürün satılabilen sepet ve fiş yazdırma
- [ ] Ürün fiyatı / maliyeti düzenleme
- [ ] Verileri bir veritabanına (ör. Firebase) taşıyıp birden fazla cihazdan kullanma

## Not

Ürünler, fiyatlar ve satış geçmişi örnek amaçlı ve kurgusal.

---

[Adın Soyadın] · [LinkedIn](https://linkedin.com/in/KULLANICI-ADIN) · MIT Lisansı
