# GTİP İthalat Maliyet & Fiyatlama Motoru

Çin'den (Alibaba/AliExpress) ithal edilip Türkiye'de e-ticarette (Trendyol vb.) satılan ürünler için
**uçtan uca ithalat maliyeti, gümrük/KDV, kâr marjı, başabaş ve karar** hesaplayan tek dosyalık, bağımsız
bir web aracı. Şahıs mükellef / 2026 mevzuatına göre.

**Canlı araç:** [`hesaplayici.html`](hesaplayici.html) — indirip tarayıcıda aç, ya da
`python3 -m http.server` ile yerelden sun. Hiçbir bağımlılık/sunucu gerektirmez.

## Ne yapar

Az girdiyle (ürün adı + döviz fiyat + adet + navlun + satış fiyatı) çok türetilmiş çıktı verir; her rakam
kaynağından doğrulanmış formüllerden gelir, elle yazılmaz.

- **Otomatik GTİP + vergi:** ürün adından gümrük vergisi / ilave gümrük / KDV oranı ve Trendyol kategori
  komisyonu gömülü tabandan gelir (190+ ürün). USD/EUR/CNY→TL kur alanı.
- **Doğru maliyet zinciri:** CIF (mal + navlun + sigorta) tabanlı gümrük & KDV matrahı, ithalat KDV'si
  (CIF+gümrük+ilave üzerinden), damga, gümrük müşavirliği (2026 asgari tarife), liman THC, KKDF, TSE/TAREKS.
- **Navlun:** Deniz FCL 20GP (hacim + ağırlık kapasitesi, konteyner doluluk %), Deniz LCL (parça, $/m³),
  hava kargo, manuel — LCL↔FCL otomatik "hangisi ucuz" karşılaştırması.
- **Karar:** 🟢 SAT / 🟡 DÜŞÜK MARJ / 🔴 VAZGEÇ + başabaş fiyat/adet, net kâr, marj, önerilen fiyat.
- **Gelir vergisi:** 2026 artan-oranlı ücret dışı tarife (sabit değil; yıllık kümülatif).

## Karar & planlama araçları

- **Kademeli fiyat + optimal sipariş adedi:** Alibaba tier fiyatları → adet arttıkça birim maliyet düşüşünü
  ve en iyi net marjı veren adedi (konteyner doluluğuyla) gösterir.
- **Geri dönüş & nakit döngüsü:** aylık satış tahmininden başabaş süresi, stok devir, yıllık ROI, nakit çizelgesi.
- **Aday karşılaştırma:** birden çok ürünü bağımsız değerlendirip ROI/marj/geri-dönüşe göre sıralar (🏆).
- **Portföy dashboard:** adayların toplu özeti — toplam yatırım, beklenen kâr, portföy ROI, birleşik gelir vergisi.
- **Senaryo & duyarlılık:** kur/navlun/satış/mal şoklarıyla kötü/baz/iyi senaryo + tornado (hangi değişken en çok yakar).
- **Tedarikçi kataloğu:** Guangdong/Zhejiang bölgesinden araştırılmış 236 üretici (şehir/kategori/güven/GTİP/ürün/link ile filtrelenir).
- **CSV içe/dışa aktarma** ve **yazdırılabilir PDF maliyet raporu**.

## Metodoloji

Tüm formüllerin tanımı, gerekçesi, matrah kuralları, 2026 vergi dilimleri ve doğrulama testleri:
[`ITHALAT-MALIYET-METODU.md`](ITHALAT-MALIYET-METODU.md).

Motor bağımsız bir Python implementasyonuyla çapraz doğrulandı (195 metrik × senaryo, 0 uyuşmazlık).

## Notlar

- Gümrük oranlarının bir kısmı **TAHMİN**'dir (arayüzde işaretli) — büyük siparişten önce resmî **TARA**'dan
  doğrulanmalı; komisyon Trendyol satıcı panelinden teyit edilmeli. Navlun/kur/komisyon oynaktır, canlı girilir.
- Tedarikçi kataloğunda firmaların **doğrudan iletişim bilgileri (telefon/e-posta/WeChat) bu public sürümde
  yer almaz**; araç yine tüm firma/kategori/GTİP/ürün/B2B-link verisiyle çalışır.
- Bu bir hesap/planlama aracıdır; resmî belge ya da yatırım/mali danışmanlık değildir.
