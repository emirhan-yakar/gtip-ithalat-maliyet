# İthalat Maliyet & Fiyatlama — Tam Formül Referansı

> Çin'den (Alibaba/AliExpress) ürün ithal edip Türkiye'de e-ticarette (Trendyol) satan
> **şahıs mükellef** için uçtan uca maliyet, vergi, başabaş ve fiyatlama metodu.
> Buradaki her formül gerçek bir tabloda tespit edilmiş bir hatanın panzehiridir.
> **Ticarette küçük bir hesap hatası batırır** — bu yüzden her adım kaynağıyla ve
> gerekçesiyle yazılıdır. Rakam elle değil, formülden gelir.
>
> **Bu metodun canlı hali:** `assets/hesaplayici.html` — ürün adını yazınca GTİP/komisyon/desi/kg
> otomatik gelen, tüm maliyet zincirini ve kararı anlık hesaplayan tema-duyarlı web arayüzü.
> Motor **195 senaryo + 1.500 fuzz** ile bağımsız olarak doğrulandı (bkz. §25). Sabit veriler
> (2026 vergi/tarife) teyitli; **oynak** olanlar (kur, navlun, komisyon, kargo) kaynağından güncellenir.

---

## İçindekiler

**Temel:** 0 İlkeler · 1 Değişkenler · 2 Maliyet zinciri · 3 Satış & kâr · 4 Gelir vergisi · 5 Kur ·
6 KURALLAR motoru · 7 Hassasiyet
**Derinlik:** 8 İşlenmiş örnek · 9 En sık 7 tuzak · 10 Gözetim · 11 ÖTV/KDV · 12 İade · 13 Nakit akışı/ROI ·
14 Duyarlılık · 15 Yeni ürün checklist · 16 Sözlük
**Kalemler & motor:** 17 Ürün adından oto doldurma · 18 Yerel kargo (desi) · 19 Müşavir tarifesi ·
20 Gelir vergisi teyidi · 21 Uluslararası navlun + 20GP kapasite (hacim+ağırlık) · 22 Gözetim/İade/KKDF ·
23 Gözden kaçanlar · 24 Eklenen kalemler (TSE/ambalaj/reklam/fire…) · 25 Doğruluk testi

## Tüm girdi alanları (arayüz ↔ formül)

| Alan | Yer | Etki / formül | Varsayılan · kaynak |
|---|---|---|---|
| **Ürün adı** | Temel | GTİP + grup + gümrük/ilave/KDV + komisyon + desi + kg **otomatik** | KB (190 ürün) |
| Birim fiyat · para birimi · kur | Temel | mal bedeli `J = adet × (fiyat × kur)` | canlı kur (USD 47) |
| Adet (H) | Temel | tüm hacim/ağırlık/maliyet dağıtımının tabanı | — |
| **Navlun (mod)** | Temel | Manuel ₺ / Deniz FCL 20GP $ / Deniz LCL $/m³ / Hava kg×$/kg → `M`; FCL'de kapasite+doluluk, LCL↔FCL oto karşılaştırma | ~$2.350/20GP · ~$90/m³ LCL · $5,6–6,2/kg |
| Satış fiyatı (AE) | Temel | net kâr, marj, karar | — |
| Gümrük % (K) / İlave % (L) | Gelişmiş | `CIF × K`, `CIF × L` | KURALLAR → TARA |
| İthalat KDV % (P) | Gelişmiş | `(CIF+gümrük+ilave) × P` | genelde %20 |
| Komisyon % (X) | Gelişmiş | başabaş `= maliyet/(1−X)` | Trendyol kategori |
| Kargo firma + Desi | Gelişmiş | yerel kargo (AB), desiden; **desi 20GP hacmini de belirler** | PTT/Aras/Yurtiçi 2026 |
| Kg/adet | Deniz modu | 20GP **ağırlık** limiti `28000/kg` | grup ortalaması |
| Hedef marj % | Gelişmiş | önerilen fiyat + karar eşiği | %25 |
| Paket adedi (F) | Gelişmiş | tekli birim maliyet | 1 |
| Damga / Müşavir taban / Liman→depo | Gelişmiş | sabit giderler | 624,1 · ~4.670 · 2.500 |
| Liman THC ($) | Gelişmiş | `× kur`, sabit | ~150–350$ (deniz) |
| TSE / uygunluk (₺) | Gelişmiş | sabit (sevkiyat) | TAREKS ~1.506 |
| Ambalaj/etiket (₺/adet) | Gelişmiş | `T += ambalaj × H` | 0 |
| Reklam · Trendyol ek kesinti (₺/adet) | Gelişmiş | net kârdan düşülür | 0 |
| Fire/hasar % | Gelişmiş | satılabilir `= H×(1−fire)`; birim maliyet satılan başına | 0 |
| Gözetim ($/adet) | Gelişmiş | vergi matrahı `= MAX(beyan, gözetim)` | 0 |
| İade % | Gelişmiş | `net = (1−r)·net − r·kargo` | 0 |
| KKDF % | Gelişmiş | vadeli ithalat; `matrah × %` | 0 (peşin) |
| Sigorta ‰ | Gelişmiş | `(mal+navlun) × ‰`, **CIF'e ve matraha girer** | ‰3 |
| Diğer yıllık kâr (₺) | Gelişmiş | marjinal gelir vergisi dilimini belirler | 0 |

> **Renk kodu (arayüz):** 🟢 hedef tuttu · 🟡 kârlı ama hedef altı · 🔴 zarar. KPI'daki çubuk net
> marjı hedefe oranlar. `TAHMİN` etiketi = TARA'dan doğrulanmamış oran.

---

## 0. Pazarlık edilemez ilkeler

1. **Komisyon satış fiyatı üzerinden kesilir, maliyet üzerinden değil.** Markup ≠ margin.
2. **Gümrük vergisi ve KDV matrahı CIF'tir** (mal + navlun + sigorta), sadece mal bedeli değil.
3. **İthalat KDV matrahı = CIF + gümrük vergisi + ilave gümrük vergisi** (mal serbest dolaşıma
   girene kadar tahakkuk eden vergiler dahil).
4. **Net kâr gerçekten net olmalı:** satış×(1−komisyon) − kargo − maliyet. "Fiyat − başabaş" bir
   *tampon*tur, kâr değildir.
5. **Gelir vergisi yıllık, kümülatif, artan oranlıdır.** Ürün başına sabit "%X" yanlıştır.
6. **Şahıs mükellef:** ithalatta ödenen KDV *maliyettir* (indirilecek KDV değil). Şirket/KDV
   mükellefi isen bu varsayım değişir — o zaman ithalat KDV'si maliyetten çıkarılır.
7. **Menşe önemlidir.** Oranlar (özellikle ilave gümrük vergisi) menşe ülkeye göre değişir;
   burada varsayılan **Çin**.

---

## 1. Değişkenler (girdi)

| Sembol | Ad | Kaynak |
|---|---|---|
| `H` | Arzulanan adet | girdi |
| `F` | Ürün kaçlı satılıyor (paket adedi) | girdi |
| `fiyat`,`kur` | Döviz birim fiyat, kur | girdi / kur tablosu |
| `I = fiyat×kur` | Birim fiyat (₺) | **türetilir** |
| `M` | Navlun + sigorta (₺, sipariş toplamı) | girdi |
| `K` | Gümrük vergisi oranı | **KURALLAR (GTİP)** |
| `L` | İlave gümrük vergisi oranı | **KURALLAR (GTİP)** |
| `P` | İthalat KDV oranı (genelde %20) | **KURALLAR (GTİP)** |
| `damga,musavir,liman` | Sabit gümrükleme giderleri | girdi (varsayılan 624,1 / 1500 / 2500) |
| `X` | E-ticaret komisyon oranı | girdi |
| `AB` | Müşteriye/satıcıya kargo (₺) | girdi |
| `AE` | Satış fiyatı (₺, KDV dahil) | girdi |
| `m` | Hedef net marj | girdi |

---

## 2. Maliyet zinciri (ürün ülkeye girene kadar)

```
J   = H × I                         # toplam mal bedeli
O   = J + M                         # CIF = gümrük kıymeti (fiili ödenen)
gümrük  = O × K                     # ← CIF üzerinden (mal bedeli değil!)
ilave   = O × L                     # ← CIF üzerinden
KDVmatrah = O + gümrük + ilave      # ← DOĞRU matrah
KDV     = KDVmatrah × P
sabit   = damga + müşavir + liman
T   = O + gümrük + ilave + KDV + sabit     # TOPLAM MALİYET
U   = T / H                                # BİRİM MALİYET
Utek= U / F                                # tekli birim maliyet
```

**Sık hatalar (düzeltildi):**
- ❌ `gümrük = J × K` (navlunu atlar) → ✅ `O × K`
- ❌ `KDV = O × P` (gümrük vergisini matraha katmaz) → ✅ `(O+gümrük+ilave) × P`

> **Not — gözetim kıymeti:** Bazı ürünlerde (tekstil, cam ambalaj vb.) gümrük, beyan edilen CIF
> yerine asgari bir *gözetim kıymetini* matrah alır. Varsa: `Otax = MAX(J, gözetim_birim×H) + M`
> ve vergiler `Otax` üzerinden; ama mal bedeli satırı yine fiili `O` kalır. TARA'dan kontrol et.

---

## 3. Satış ve kâr (ürün ülkeye girdikten sonra)

```
AC  = (U + AB) / (1 − X)            # kargo dahil BAŞABAŞ FİYAT (komisyonlu)
netAdet = AE×(1−X) − AB − U         # GERÇEK birim net kâr   ( = (AE−AC)×(1−X) )
netMarj = netAdet / AE
toplamKâr = H × netAdet
```

**Neden `/(1−X)` ve neden `×(1−X)`:** Komisyon `X`, satış fiyatının tamamından (kargo dahil)
kesilir. Fiyat `P` iken ele geçen `P×(1−X)`. Başabaş için `P×(1−X) = U+AB ⇒ P = (U+AB)/(1−X)`.
Kâr ise `AE×(1−X) − AB − U`. "Kolay" ama yanlış olan `AE − U×(1+X) − AB` her üründe zarar gizler.

### Başabaş adet (yatırımı kaç adet satınca çıkarırsın)
```
netTahsilat = AE×(1−X) − AB         # maliyet öncesi, adet başı net tahsilat
başabaşAdet = TAVAN( T / netTahsilat )     # netTahsilat ≤ 0 ise: hiç çıkmaz
satışYüzde  = başabaşAdet / H
```
`başabaşAdet > H` ⇒ tüm stoğu satsan bile zarardasın (🔴).

### Hedef marja göre önerilen fiyat
```
önerilen = (U + AB) / (1 − X − m)          # (1−X−m) ≤ 0 ise ulaşılamaz
```

### Karar
```
netAdet ≤ 0            → 🔴 VAZGEÇ / FİYAT ARTIR
netMarj < m            → 🟡 DÜŞÜK MARJ (önerilen fiyata çık)
aksi                   → 🟢 SAT
```

---

## 4. Gelir vergisi (2026, ücret dışı / ticari kazanç)

Artan oranlı, **yıllık toplam kâr** üzerinden, kümülatif:

| Matrah dilimi (₺) | Oran |
|---|---|
| 0 – 190.000 | %15 |
| 190.001 – 400.000 | %20 |
| 400.001 – 1.000.000 | %27 |
| 1.000.001 – 5.300.000 | %35 |
| 5.300.000 + | %40 |

```
vergiOn(m): dilimleri sırayla uygula, her dilim kendi oranından.
matrah        = Σ(tüm ürünlerin toplamKârı) − pazarlama − istisna
marjinalVergi = vergiOn(diğerKâr + buÜrününKârı) − vergiOn(diğerKâr)   # tek ürünün payı
efektifOran   = vergi / matrah
```

**Genç girişimci istisnası:** 30 yaş altı + ilk kez mükellef + işi kendin yönetiyorsan, ilk 3 yıl
**yıllık 400.000 ₺** kazanç istisnası (2026). Uygunsan matrahtan düş.

> Dilim sınırları her yıl yeniden değerleme oranıyla güncellenir — yıl başında kontrol et.

---

## 5. Kur

```
I (₺) = orijinalFiyat × kur(paraBirimi)
kur tablosu: USD/EUR/CNY/TRY → ₺   (tek yerde tut, güncelle → tüm ürünler yenilenir)
```
Eski satırları bozmamak için: para birimi = TRY, orijinal = mevcut ₺ değer ⇒ `I = değer×1`.

---

## 6. KURALLAR motoru (GTİP → oran)

Tek doğruluk kaynağı bir tabloda: `GTİP | grup | K | L | P | belgeler | gözetim | menşe | tarih | kaynak`.
Ana tabloda oranlar **XLOOKUP** ile GTİP'ten otomatik gelir:
```
K = IFNA(XLOOKUP(TEXT(GTİP;"000000000000"); KURALLAR!GTİP; KURALLAR!K); "")
```
Yeni ürün = sadece GTİP + fiyat gir; grup/oran/belge otomatik. GTİP tabloda yoksa bir kez ekle.

### Bilinen GTİP oranları (Çin menşe)
| GTİP | Grup | Gümrük | İlave | KDV | Durum |
|---|---|---|---|---|---|
| 3406.00.00.80 | Mumlar/kandiller | %0 | %25 | %20 | doğrulanmış |
| 6307.10.10 | Mikrofiber bez | %12 | %20 | %20 | doğrulanmış |
| 9615.11 | Saç tarakları | %2,7 | %25 | %20 | doğrulanmış |
| 8211.91 | Bıçaklar | %8,5 | %25 | %20 | doğrulanmış |
| 7010.90.91 | Cam ambalaj | %5 | %25 | %20 | doğrulanmış |
| 6110.20.91 | Örme kazak | %12 | %39 | %20 | doğrulanmış |
| 8504.40.60.90 | Güç kaynağı/şarj | %3,3 | %0 | %20 | doğrulanmış |
| 8518.30 | Kulaklık (TWS) | %0 | %0 | %20 | ⚠ TAHMİN |
| 9617.00 | Termos/vakumlu | %5 | %0 | %20 | ⚠ TAHMİN |

### Oranı resmî kaynaktan tazeleme (TARA)
1. `uygulama.gtb.gov.tr/Tara/` → **"GTIP Arama"**
2. 12 haneli GTİP + **güvenlik kodunu sen gir** (CAPTCHA — otomatik geçilemez), SORGULA
3. Gümrük vergisi (Çin/Diğer Ülkeler), KDV, ÖTV, gözetim'i oku
4. KURALLAR satırını güncelle → tüm bağlı ürünler otomatik yenilenir

---

## 7. Hassasiyet / doğrulama notları

- **openpyxl** formül önbelleğini temizler; değerler ancak Excel/LibreOffice açınca hesaplanır.
  Formül mantığı Python/Node simülasyonuyla doğrulanır (bkz. `assets/hesaplayici.html` node testi).
- Referans doğrulama vakası (TWS kulaklık, $10,99×47, H=1000, M=15000, X=%18, AB=59,9, AE=1299):
  `U=642,46 · AC=856,54 · netAdet=362,82 · marj=%27,93 · başabaş=640/1000 · toplamKâr=362.820`.
- Yuvarlama: ara adımlarda yuvarlama YAPMA; yalnızca gösterimde 2 hane.
- Her oran değişince zincir baştan akar; elle ara değer girme.

---

## 8. Uçtan uca işlenmiş örnek (TWS kulaklık)

Girdi: GTİP 8518.30 · fiyat $10,99 · kur 47 · adet 1000 · navlun 15.000 ₺ · komisyon %18 ·
kargo 59,9 ₺ · satış 1.299 ₺ · hedef marj %25.

| Adım | Hesap | Sonuç |
|---|---|---|
| Birim fiyat ₺ | 10,99 × 47 | 516,53 |
| J (mal) | 1000 × 516,53 | 516.530 |
| CIF (O) | 516.530 + 15.000 | 531.530 |
| Gümrük (%0) | 531.530 × 0 | 0 |
| İlave (%0) | 531.530 × 0 | 0 |
| KDV matrahı | 531.530 + 0 + 0 | 531.530 |
| İthalat KDV (%20) | 531.530 × 0,20 | 106.306 |
| Sabit | 624,1 + 1500 + 2500 | 4.624,10 |
| **Toplam maliyet (T)** | 531.530 + 106.306 + 4.624,10 | **642.460,10** |
| **Birim maliyet (U)** | 642.460,10 ÷ 1000 | **642,46** |
| Başabaş fiyat (AC) | (642,46 + 59,9) ÷ 0,82 | 856,54 |
| Net kâr/adet | 1299×0,82 − 59,9 − 642,46 | **362,82** |
| Net marj | 362,82 ÷ 1299 | %27,93 |
| Başabaş adet | 642.460 ÷ (1299×0,82 − 59,9) | 640 / 1000 |
| Önerilen fiyat | (642,46+59,9) ÷ (1−0,18−0,25) | 1.232,21 |
| **Karar** | marj %27,93 ≥ %25 | **🟢 SAT** |

Kritik gözlem: gümrük %0 olduğu için maliyetin büyük kısmı **ithalat KDV'si (106 bin ₺)**. Şahıs
olduğun için bu maliyettir; şirket olsan indirilecek KDV olur ve birim maliyet ~536 ₺'ye düşerdi.

---

## 9. En sık 7 tuzak (hepsi para kaybettirir)

| # | Yanlış | Doğru | Etki |
|---|---|---|---|
| 1 | `min fiyat = maliyet × (1+komisyon)` | `maliyet ÷ (1−komisyon)` | Her satışta gizli zarar |
| 2 | `KDV = CIF × %20` | `(CIF+gümrük+ilave) × %20` | Gümrüklü üründe eksik maliyet |
| 3 | `gümrük = mal × oran` | `CIF × oran` | Navlunlu üründe eksik vergi |
| 4 | `net kâr = fiyat − başabaş` | `fiyat×(1−kom) − kargo − maliyet` | Kârı olduğundan yüksek gösterir |
| 5 | `gelir vergisi = kâr × %20` | Yıllık kümülatif artan oran | Üst dilimde ciddi eksik |
| 6 | Kuru elle çevirip sabitlemek | Tek kur hücresi → oto | Kur oynayınca yanlış maliyet |
| 7 | İthalat KDV'sini şirket gibi düşmek | Şahısta maliyet say | Yanlış kârlılık |

---

## 10. Gözetim kıymeti (kıymet esaslı gözetim)

Bazı ürünlerde (tekstil, ayakkabı, cam, bazı elektronik) Ticaret Bakanlığı **asgari bir birim
kıymet** dayatır. Beyan ettiğin CIF bunun altındaysa vergiler gözetim kıymeti üzerinden alınır.

```
gözetimBirim = TARA / gözetim tebliğinden (USD/kg veya USD/adet)
Otax = MAX(J,  gözetimBirim × kur × adet) + M      # vergi matrahı tavanı
gümrük = Otax × K ;  ilave = Otax × L
KDV    = (Otax + gümrük + ilave) × P
T      = O + gümrük + ilave + KDV + sabit           # mal bedeli satırı yine fiili O
```
Not: Gözetim, malı ucuza beyan etmeni engeller; ürün gerçekten ucuzsa maliyeti yapay yükseltir.
Yüksek gözetimli GTİP'lerde kârlılık ciddi düşebilir — ithalat öncesi mutlaka kontrol et.

---

## 11. ÖTV ve KDV liste sınıflandırması

- **ÖTV:** Sadece ÖTV Kanunu ekli listelerdeki mallarda (akaryakıt, alkol, tütün, bazı elektronik,
  motorlu taşıt, lüks tüketim). Tipik e-ticaret ürünlerinin çoğunda **yok**. Varsa KDV'den önce,
  kendi matrahından hesaplanır ve KDV matrahına eklenir.
- **KDV oranı ürün grubuna bağlı:** çoğu üründe %20, bazı temel/gıda/kitap vb. %10 veya %1.
  KURALLAR'daki `P` her GTİP için ayrı tutulur; TARA sorgusunda görünür.

---

## 12. İade oranı (Trendyol gerçeği)

İade, hem tahsilatı geri alır hem de çift yönlü kargo + yıpranma yükler. Gerçekçi net kâr:

```
r = iade oranı (örn. 0,10)
iadeKargo = iade başına satıcıya dönen kargo yükü (≈ 2×AB)
netKârDüzeltilmiş/adet = (1−r) × netAdet  −  r × iadeKargo
```
Yaklaşık: elektronik/giyimde iade %8–20 arası olabilir; ince marjlı ürünü iade tek başına zarara
çevirebilir. Karar eşiğini iadeli net marja göre koy.

---

## 13. Nakit akışı vs kâr, ROI, sermaye

- **Kâr ≠ nakit.** Malı peşin alır, haftalar sonra satarsın; sermaye stokta bağlı kalır.
- `ROI = toplam net kâr / toplam yatırım (ΣT)` — düşük marjlı ama hızlı dönen ürün, yüksek marjlı
  yavaş üründen iyi olabilir. Devir hızını da düşün.
- **Başabaş adet** = sermayeni geri almadan önceki risk penceresi. `başabaş/stok` düşükse rahatsın.
- Şahıs mükellefte ithalat KDV'si peşin ödenir ve (şirket değilsen) geri gelmez → nakit yükü.

---

## 14. Duyarlılık (neyi oynatınca ne olur)

| Değişken | +%10 olursa net kâra etkisi |
|---|---|
| Kur (USD) | Maliyet artar; ince marjlı ürün zarara geçebilir (bkz. §5 kur senaryosu) |
| Komisyon | Doğrudan tahsilattan; `netAdet` düşer, başabaş fiyat `/(1−X)` ile yükselir |
| Satış fiyatı | En güçlü kaldıraç; `(1−komisyon)` oranında kâra geçer |
| Navlun | CIF'i ve dolayısıyla gümrük+KDV'yi de büyütür (çarpan etkisi) |

Pratik kural: **fiyat > kur > navlun > komisyon** sırasıyla kâra duyarlıdır. Önce fiyatı doğru kur.

---

## 15. Yeni ürün — adım adım kontrol listesi

1. GTİP'i belirle (TARA "Kelimeden Arama" ile bul, 12 haneye tamamla).
2. KURALLAR'da var mı? Yoksa TARA'dan gümrük/ilave/KDV/gözetim çek, satır ekle (kaynağı işaretle).
3. Alım: döviz fiyat + para birimi + kur; adet (MOQ'yu kontrol et).
4. Navlun+sigorta tahminini al (hava/deniz; ağırlık/desi).
5. Satış: komisyon (kategori bazlı), kargo (desi), hedef marj.
6. Hesapla → karar. 🔴/🟡 ise: fiyatı önerilen seviyeye çek veya üründen vazgeç.
7. İade oranını ve gözetimi ayrıca sorgula; ince marjlıysa bunlarla tekrar bak.
8. TAHMİN oranları resmî TARA ile doğrulamadan büyük sipariş verme.

---

## 16. Sözlük

- **GTİP:** Gümrük Tarife İstatistik Pozisyonu (12 hane). İlk 4 = pozisyon (ürün grubu), 2 = fasıl.
- **CIF:** Cost + Insurance + Freight = gümrük kıymeti (mal + navlun + sigorta).
- **İlave gümrük vergisi (İGV):** BKK ile belirli GTİP+menşe için ek koruma vergisi.
- **Gözetim:** İthalatta asgari beyan kıymeti dayatan tebliğ.
- **Damga vergisi:** Gümrük beyannamesi başına sabit tutar (yıllık güncellenir).
- **Başabaş:** Kâr/zarar sıfır noktası — fiyat veya adet cinsinden.
- **Net marj:** Net kâr ÷ satış fiyatı (maliyet üstü markup ile karıştırma).
- **Marjinal vergi:** Bu ürünün kârının, mevcut yıllık matrahın üstüne binen kısmına düşen vergi.

---

## 17. Ürün adından otomatik doldurma (hesaplayıcı bilgi tabanı)

`assets/hesaplayici.html` içindeki `KB` dizisi, ürün adını (serbest metin) → GTİP + gümrük/ilave/KDV
+ Trendyol kategori + komisyona eşler. Kullanıcı "yastık" yazınca yerel eşleşme çalışır (çevrimdışı;
CSP dış ağı engeller — canlı API yok). **Taban şu an ~190 ürün, 22 kategori**, 18 kategoriyi kapsar (mobilya, beyaz eşya/elektrikli ev dahil)
(Elektronik/aksesuar, Ev & Yaşam, Mutfak, Ev Tekstili, Aydınlatma, Giyim, Ayakkabı/Çanta,
Kozmetik/Kişisel Bakım, Takı & Aksesuar, Anne & Bebek, Oyuncak/Hobi, Spor & Outdoor, Otomotiv,
Pet Shop, Kırtasiye) ve niş kalemleri de içerir (diamond painting, LED neon, ring light, araç
kokusu, takma tırnak, örgü/tığ, pet tırmalama vb.). 7 ürün gümrük oranı doğrulanmış (`v:true`),
gerisi TAHMİN. Tabanda olmayan ürün için arayüz "Gelişmiş'ten gir / bana sor" mesajı verir.
Yeni ürün eklemek için `KB`'ye satır ekle:
```js
{n:"Ürün adı", kw:["anahtar","eş anlam"], g:"GTİP12", K:gümrük, L:ilave, P:20, kat:"Trendyol kategori", kom:komisyon, v:true/false}
```
`v:true` = gümrük oranı doğrulanmış; yoksa TAHMİN olarak işaretlenir. `kom` temsili komisyondur.

### Trendyol komisyon bantları (2026, temsili — satıcı panelinden doğrula)
Trendyol tek resmî tablo yayınlamaz; oran alt kategori/marka/satıcı seviyesine göre değişir.

| Kategori | Yaklaşık komisyon |
|---|---|
| Kitap & kırtasiye | %5–8 |
| Elektronik / telefon-bilgisayar aksesuar | %10–15 |
| Ev & yaşam, mutfak, aydınlatma | %15–18 |
| Anne & bebek | %13–16 |
| Ev tekstili (yastık, nevresim, havlu) | %18–20 |
| Giyim, ayakkabı, çanta | %18–22 |
| Kozmetik / kişisel bakım | %15–20 |
| Takı & aksesuar | %20–25 |

Kesin oran: **Trendyol Satıcı Paneli → Anlaşma Bilgileri**. GTİP oranları için: **TARA** (bkz. §6).

---

## 18. Yerel kargo (desi bazlı, 2026 Trendyol anlaşmalı)

Kargo, sabit değil **desi** (hacimsel ağırlık) bazlıdır. Şahıs (KDV mükellefi değil) için kargo
KDV'si de maliyettir → **KDV dahil** kullan (liste fiyatı × 1,20).

| Desi | PTT ₺ (KDV hariç) | Aras ₺ | Yurtiçi ₺ |
|---|---|---|---|
| 1–5 | 77,54 – 100,55 | 83,93 – 111,70 | 112,77 – 142,91 |
| 6–10 | 106,83 – 157,26 | 121,12 – 153,48 | 149,82 – 195,12 |
| 11–15 | 165,01 – 198,22 | 161,77 – 188,82 | 207,75 – 258,72 |
| 16–20 | 206,52 – 239,76 | 199,40 – 235,60 | 266,13 – 307,46 |
| 21–25 | 248,06 – 281,27 | 247,47 – 288,32 | 324,89 – 378,43 |

Hesaplayıcı bu noktalar arasında **doğrusal ara değer** hesaplar, 25 desi üstünü son eğimle uzatır,
sonuca **×1,20 KDV** ekler. Örn. PTT 3 desi ≈ 89,05 × 1,20 = **106,85 ₺**. 300 ₺ altı siparişlerde
Trendyol "barem" (sabit) fiyatı geçerlidir (0–149,99 ₺ → ~34 ₺; 150–299,99 ₺ → ~66 ₺, KDV dahil).
Kesin fiyat: **satıcı panelindeki güncel anlaşmalı liste**. Değer düzenlenebilir.

---

## 19. Gümrük müşavirliği ücreti (2026 asgari ücret tarifesi, resmî)

Kullanıcının sezgisi doğru: **sabit taban (asgari) + belli bir orandan aşan kısma binde 3**.
Resmî 2026 tarifesi (Ek-1, her ithalat beyannamesi; CIF **USD** üzerinden kademeli):

```
taban (asgari zemin) = İTH beyanname ücreti   (deniz yolu İTH-2 = 4.670 ₺; taşımaya göre değişir)
CIF ≤ 15.000 USD                → sadece taban
15.001–225.000 USD arası kısım  → % 0,3  (binde üç)
225.001–2.000.000 USD arası     → % 0,1  (binde bir)
2.000.001–10.000.000 USD arası  → % 0,01 (onbinde bir)
> 10.000.000 USD                → % 0,003
ücret = taban + Σ(dilim payı_USD × oran) × kur      # tabanın altına inemez
```
Küçük e-ticaret ithalatının çoğunda CIF < 15.000 USD → ücret = **taban ~4.670 ₺** (oran devreye
girmez). Eski tablodaki 1.500–2.800 ₺ güncelliğini yitirmiş; 2026 tabanı ~4.670 ₺. Üst sınır:
müşavirlik 15.940 ₺, YGM 332.960 ₺. Kaynak: R.G. 30/12/2025, 33123 — Ek-1.

---

## 20. Gelir vergisi SABİT DEĞİLDİR (teyit)

Hem hesaplayıcı (`taxOn()`) hem Excel PANEL, §4'teki **5 dilimli artan-oranlı** tarifeyi uygular;
tek bir "%X" **yoktur**. Ürünün vergisi, mevcut yıllık kârın üstüne **marjinal** biner:
`vergi = taxOn(diğerKâr + buÜrününKârı) − taxOn(diğerKâr)`. "Yıl içindeki diğer ticari kâr" girdisi
ürünün hangi dilime denk geldiğini belirler; efektif oran kendiliğinden çıkar.

---

## 21. Uluslararası navlun (Çin → Türkiye, 2026 · oynak)

Navlun (M) sabit değildir; ürünün hacmine ve moduna göre değişir. Hesaplayıcıda **4 mod** var
(Manuel / Deniz FCL 20GP / Deniz LCL parça / Hava). Kilit ilke: **FCL fiyatı full konteyner içindir** —
konteyner dolmazsa boş hacmin parası da ödenir, birim navlun artar. Bu yüzden az adette LCL (parça yük),
çok adette FCL ucuzdur; arayüz iki modu otomatik karşılaştırıp ucuz olanı önerir.

**Deniz — FCL 20GP konteyner** (full konteyner en uygunudur):
- Güncel (Haz–Tem 2026, peak): **~$2.350 / 20GP** (Çin→İstanbul; bant $1.400–2.800) (Şanghay/Ningbo/Shenzhen → İstanbul/Mersin). Haftalık oynar.
- **Otomatik kapasite — hacim VE ağırlık limiti birlikte:**
  - Hacim: 20GP pratik **~27 CBM ≈ 9.000 desi** (33 CBM teorik, istifleme/boşlukla 25–28 CBM) →
    `hacim adedi = 9000 / desi`.
  - Ağırlık: 20GP azami yük **~28.000 kg** (~28,2 ton teknik) → `ağırlık adedi = 28000 / kg`.
  - **20GP'ye sığan adet = min(hacim adedi, ağırlık adedi)** → arayüz hangisinin bağladığını yazar
    (*hacim limiti* / *ağırlık limiti*). `konteyner = ⌈H / kapasite⌉` · `M = konteyner × 20GP$ × kur`.
  - **Konteyner doluluk %** = `H / (konteyner × kapasite) × 100` → arayüzde "%X dolu" yazar. FCL fiyatı
    doluluktan bağımsız tam konteyner ücretidir; %X düşükse boş hacmin parasını ödersin (uyarı çıkar).
  - Ürün seçilince **her ürünün kendi desi/kg değeri otomatik** dolar (116 üründe tek tek atanmış;
    tabanda yoksa grup ortalaması `DESI_KAT`/`AGIRLIK_KAT`). Değerler düzenlenebilir. Örn. kulaklık
    ~0,2 desi → ~45.000/20GP; yastık ~10 desi → ~900; çadır ~8 desi → ~1.125. Hafif-hacimli üründe hacim,
    yoğun üründe ağırlık bağlar. Az adet konteyneri doldurmaz → birim navlun yüksek; **full konteyner** düşürür.
  - **LCL karşılaştırması (otomatik):** FCL modundayken sistem LCL maliyetini de hesaplar; LCL FCL'den
    **≥%5 ucuzsa** "⚠ Konteyner tam dolmuyor — LCL ~X ₺ daha ucuz (Y m³). LCL modunu seç." uyarısı çıkar.
- **Not:** Liste **sadece mal taşıma**dır; varış THC/ordino/elleçleme ayrı kalem (THC alanı). Grup
  ortalamaları kaba başlangıçtır; ülke/karayolu ağırlık sınırı (~24–25 t) teknik 28 t'un altında olabilir —
  kritik siparişte forwarder'dan gerçek yükleme planı al.

**Deniz — LCL (parça/konsolide yük)** (az adet · konteyneri doldurmayan hacim):
- Fiyatlama **hacim/ağırlıktan büyüğü** üzerinden: `revenue ton (RT) = max(m³, ton, 1)` — LCL'de
  1 m³ altı bile min 1 RT ücretlenir. `m³ = H × desi × 0,003` · `ton = H × kg / 1000`.
- `M = RT × ($/m³ all-in) × kur`. Varsayılan **~$90/m³** (all-in bant ~$60–120; ordino/THC/masraf dahil kaba).
  Değer düzenlenebilir; forwarder LCL teklifiyle güncellenir.
- **FCL karşılaştırması (otomatik):** LCL modundayken FCL maliyeti de hesaplanır. FCL ≥%5 ucuzsa
  "Hacim büyük — FCL ~X ₺ daha ucuz (N konteyner). FCL'ye geç." uyarısı; LCL ucuzsa "bu hacimde FCL'den
  ucuz"; fark <%5 ise "FCL ile benzer". Ayrıca hacim >40 m³ ise "pratikte FCL/parsiyel tercih edilir" notu
  (LCL çok büyük hacimde mantıksızdır). Doğrulama: kulaklık 500 ad → LCL ~4.230 ₺ (FCL'den çok ucuz);
  yastık 2.000 ad → FCL 3 konteyner %74 dolu, LCL ~253.800 ₺ daha ucuz; yastık 20.000 ad → 600 m³, FCL ile benzer.

**Hava kargo** (küçük/acele/hafif ürün):
- Güncel: **~$5,60–6,20/kg** (normal), **~$12,65/kg** (ekspres). `M = kg × $/kg × kur`.
- 5–7 gün (ekspres 2–4). Ağır/hacimli üründe deniz, hafif/pahalı/hızlıda hava mantıklı.

**Manuel:** M'yi doğrudan ₺ gir. Kur değişince deniz/hava modu M'yi otomatik günceller.
Kaynak: haftalık spot; kesin fiyat için forwarder teklifi alınmalı (Freightos/sino-shipping vb.).

> **Tek kontrol (mükerrerlik yok):** Navlun, arayüzde **tek bir yerdedir** — "4 · Navlun / freight"
> alanındaki mod seçici (Manuel ₺ / Deniz FCL 20GP $ / Deniz LCL $/m³ / Hava kg×$/kg). Mod seçilince yalnız o modun girdileri
> görünür ve `M`'yi hesaplar; ayrı bir Gelişmiş navlun alanı **yoktur**. Böylece çift giriş/çift sayım riski yok.

---

## 22. Gözetim kıymeti · İade oranı · KKDF

**Gözetim (§10'un motoru):** `Otax = MAX(J, gözetim$/adet × adet × kur) + M`. Gümrük, ilave, KDV ve
müşavir **Otax** üzerinden; mal bedeli satırı yine fiili `O`. Beyan gözetimin altındaysa vergi tabanı
gözetime çıkar → maliyet artar. 0 girilirse etkisiz. Yüksek gözetimli GTİP'te kârlılık düşebilir.

**İade oranı (r):** `netEfektif/adet = (1−r)×netAdet − r×kargo`. İade edilen üründe satıcı geri kargoyu
yer; ürün geri gelir (ihtiyatlı olması için yeniden satış geliri sayılmaz). Karar bu düzeltilmiş
marja göre verilir. Elektronik/giyimde iade %8–20 olabilir; ince marjlı ürünü tek başına zarara çevirir.

**KKDF (%6):** Sadece **vadeli** ithalatta (mal bedeli sonradan ödeniyorsa) ithalat matrahı üzerinden
%6 alınır. **Peşin** ödemede (Alibaba'da tipik) **0**. `kkdf = Otax × oran`, T'ye eklenir. Varsayılan 0.

---

## 23. Hâlâ gözden kaçabilecekler (ithalat maliyet checklist)

Hesaplayıcıda modellenmeyen ama gerçek maliyete giren kalemler — ince marjda önemli:

- **Liman THC / ordino (deniz):** ✅ artık **ayrı kalem** — Gelişmiş'te "Liman THC / ordino ($)".
  20GP ithalat DHC/elleçleme ~**$150–350** (`thc = $ × kur`, T'ye eklenir). Hava/manuel modda 0 gir.
  Ordino + doc fee de buraya girer. Kaynak: hat tarifeleri (Maersk/ONE/CMA THC Turkey).
- **Antrepo/depolama & demuraj:** mal beklerse günlük ücret.
- **Uygunluk/denetim:** TSE, CE, TAREKS, gözetim belgesi, laboratuvar — bazı ürün gruplarında zorunlu.
- **Banka/ödeme:** SWIFT/havale masrafı, döviz alış-satış farkı, akreditif ücreti.
- **Ambalaj/etiketleme:** Türkçe etiket, barkod, yeniden paketleme (Trendyol için).
- **Trendyol ek kesintileri:** hizmet/işlem bedeli, kampanya katkı payı, ve **vade** (ödeme ~2 hafta
  sonra gelir → nakit akışı yükü, kâr değil ama sermaye bağlar).
- **Fire/hasar/kayıp:** üretim/nakliye kaynaklı bozuk ürün oranı.
- **Sigorta (nakliyat emtia):** ✅ artık **ayrı kalem ve CIF'in parçası** — Gelişmiş'te "Sigorta (binde ‰)".
  `sigorta = (‰/1000) × (mal+navlun)`, CIF'e eklenir → **vergi matrahına da girer** (gümrük+KDV üstünden).
  Oran **sabit/regüle değil**; kargo tipi + teminat (All Risks / dar) + sigortacıya göre tipik **‰1–5**;
  varsayılan ‰3 makul orta değer. "Navlun / freight" alanı artık sigorta hariçtir (çift sayım yok).
- **Reklam/pazarlama:** Trendyol reklamı/indirim — Excel'de ayrı kolon; net kârdan düşülmeli.

Bunların çoğu ürün/sevkiyata göre değişken; kritik olanı (liman, uygunluk) büyük siparişte forwarder
ve müşavirden net rakam al, "Liman → depo" ve sabit gider alanlarına ekle.

---

## 24. Eklenen kalemler (§23'ün büyük kısmı artık ayrı alan)

Hepsi Gelişmiş'te, varsayılan 0, düzenlenebilir. Yeri (maliyet mi / satış mı) önemli:

| Kalem | Nereye girer | Formül | Kaynak/not |
|---|---|---|---|
| **TSE / uygunluk (₺·sevkiyat)** | landed maliyet (sabit) | `T += tse` | TAREKS ~1.506 ₺/sevkiyat (5 Oca 2026); TSE dosya ~85.886 ₺+KDV; ürüne bağlı |
| **Ambalaj / etiket (₺·adet)** | landed maliyet | `T += ambalaj×H` | Türkçe etiket/barkod/paketleme |
| **Reklam / pazarlama (₺·adet)** | satış gideri | net/adetten düşülür | Trendyol reklam/indirim |
| **Trendyol ek kesinti (₺·adet)** | satış gideri | net/adetten düşülür | komisyon dışı hizmet bedeli+kampanya |
| **Fire / hasar oranı %** | verim kaybı | `sat=H×(1−fire)`; `U=T/sat`; kâr `sat` üzerinden | bozuk/kayıp ürün |

**Revize satış tarafı:** `satışGid = kargo + reklam + trendyolEk`;
`net/adet = AE×(1−komisyon) − satışGid − U`; `başabaş fiyat = (U+satışGid)/(1−komisyon)`;
`önerilen = (U+satışGid)/(1−komisyon−hedef)`. Fire, birim maliyeti **satılan adet** başına dağıtır.

---

## 25. Doğruluk testi (motor — bu sürümde koşuldu)

En ufak hata batırır → motor bağımsız bir Python implementasyonuyla çapraz doğrulandı:
- **195 metrik** (13 senaryo × 15 çıktı), sayfanın **gerçek `compute()`**'u ↔ bağımsız Python:
  **0 uyuşmazlık** (kuruşuna kadar). Senaryolar: varsayılan, gümrüklü, gözetim, iade, fire, KKDF,
  tüm ekstralar, dev CIF (müşavir binde-3 kademesi), ulaşılamaz hedef, ve uç durumlar (H=0, fire=%100,
  komisyon=%100 → bölme sıfır) — hepsi doğru NaN/∞ davranışı.
- **1500 fuzz** vakası (`taxOn`, `musavirUcret`, `kargoUcret`): 1496 tam eşit; 4'ü yalnızca **yarım-kuruş
  yuvarlama yönü** (Python çifte-yuvarlama vs JS yukarı) — ham değerler bit-bit aynı, hesap hatası değil.
- **0 konsol hatası**; açık+koyu tema render doğrulandı.

Bu test **motor/formül** doğruluğunu garanti eder. Girilen **oranların güncelliği** (navlun, kur,
komisyon, kargo, TAHMİN gümrük oranları) doğası gereği canlı — kaynağından (TARA / satıcı paneli /
forwarder) doğrulanmalı; arayüzde işaretli.

## 26. Kademeli fiyat · MOQ · optimal sipariş adedi

Alibaba fiyatı adet arttıkça düşer (tier); ayrıca konteyner doldukça navlun/adet düşer. İkisi birlikte
"kaç adet almalıyım" sorusunu belirler. Arayüzde **"Kademeli fiyat & optimal adet"** paneli (opsiyonel):

- **Kademe girişi:** en çok 4 satır `min adet → $/adet`. Adet (H) değişince birim fiyat, o adede uyan
  kademeye **otomatik** ayarlanır: `tierPrice(H) = { min adet ≤ H olan en yüksek kademenin fiyatı }`.
  Bu fiyat `price` alanına yazılır → tüm CIF/vergi/kâr zinciri o birim fiyattan hesaplanır. (Kademe boşsa
  panel devre dışı; `price` elle girilen değerde kalır — mevcut motor birebir korunur.)
- **MOQ:** minimum sipariş adedi. `H < MOQ` ise kırmızı uyarı; optimal tabloda MOQ altı adaylar elenir.
  Tedarikçi sekmesinden "→ Hesaplayıcıda maliyet çıkar" ile firmanın MOQ'su bu alana **otomatik** taşınır.
- **Optimal adet tablosu:** adaylar = { her kademe eşiği } + { FCL modunda **1 konteyneri tam dolduran adet**
  `min(9000/desi, 28000/kg)` } + { şu anki H }. Her aday için sayfanın **gerçek `compute()`**'u çağrılıp
  (what-if: alanlar geçici set edilip geri alınır) **birim landed maliyet** ve **net marj** bulunur; en
  yüksek net marjlı satır **🎯 en iyi** işaretlenir. Tablo: `Adet · $/adet · Birim maliyet(₺) · Net marj`.
- **Sezgi:** az adet → yüksek navlun/adet + pahalı kademe → düşük/negatif marj; konteyneri dolduran adet
  genelde en iyi marjı verir (birim navlun taban, en ucuz kademe). Tablo bu geçişi rakamla gösterir.

## 27. Geri dönüş süresi · nakit döngüsü · zaman-bazlı ROI

İthalatta para **peşin** çıkar (mal + navlun + vergi = `T`), satış **zamana yayılır**. "Kâr eder mi"nin
yanında "**paramı ne zaman geri alırım, sermayem yılda kaç kez döner**" kritik (özellikle şahıs, sınırlı
nakit). Arayüzde **"Geri dönüş & nakit döngüsü"** paneli (opsiyonel): tek girdi **aylık tahmini satış adedi**.

Formüller (hepsi mevcut `compute()` çıktısından; motor değişmedi, hook sonucu okur):
- **Peşin yatırım** = `T` (toplam landed maliyet, ay 0'da çıkan nakit).
- **Stok erime süresi** = `H / aylık satış` (ay).
- **Başabaş süresi** = `başabaş adet / aylık satış` (ay). `başabaş adet = ⌈T / (AE(1−X)−satış gideri)⌉`
  — birim landed maliyet zaten `T`'de olduğundan, aya çevrilen başabaş budur.
- **Stok devir** = `12 / stok erime süresi` (kez/yıl).
- **Yıllık ROI (sermaye)** = `(toplam kâr / T) × (12 / stok erime süresi)` — dönem getirisini yıla oranlar.
- **Nakit zaman çizelgesi:** `Ay 0: −T` → `~Ay(başabaş): başabaş` → `~Ay(erime): +toplam kâr net`.
- **Uyarılar:** kâr ≤ 0 → "yatırım geri dönmez"; `başabaş adet > H` → "bu parti başabaşa ulaşmıyor".

Doğrulama (kulaklık, H=1000, aylık=200): yatırım 665.044 ₺ · başabaş 3,2 ay (642/200) · erime 5 ay ·
devir 2,4×/yıl · yıllık ROI %134 · zaman çizelgesi tutarlı. Konsol temiz.

## 28. Aday ürün karşılaştırma / sıralama ("hangisini getirmeli")

Depo = ürünleri **birlikte** getirince birleşik lojistik. Karşılaştır = **alternatif** adayları
**tek tek, bağımsız** (her biri kendi konteyneri/navlunu/lojistiğiyle) değerlendirip sıralar.

- **Aday ekle:** mevcut hesabın tüm girdileri (`IDS` + `aylik`) snapshot'lanır (localStorage `gtip_adaylar`).
  Her aday kendi tam girdi setini taşır → farklı ürün/fiyat/adet/navlun kıyaslanabilir.
- **Bağımsız değerlendirme:** `evalC(snap)` = alanları snap'ten set et → `compute()` → geri al (what-if,
  canlı hesabı bozmaz). Metrikler: birim maliyet (U), net marj, net kâr/adet, parti kârı, **yıllık ROI**
  (`(kâr/T)×12/erime`), **geri dönüş süresi** (`başabaş adet/aylık`, yalnız parti kârı>0 ise; zararlıda "—").
- **Sıralama:** net marj / yıllık ROI / net kâr-adet / parti kârı → azalan; geri dönüş → artan. En üst
  satır **🏆** ve yeşil vurgulu. Negatif marj/net kırmızı işaretli.
- Depo'dan bağımsız ayrı depo (`gtip_adaylar`); ikisi bir arada, karışmaz.

Doğrulama (3 aday): kulaklık %30,3 marj / ROI %110 / 4,1 ay 🏆 > powerbank %16,5 / 4,7 ay >
telefon kılıfı −%45,8 (zarar → geri dönüş "—"). Tüm sıralama modları + renk + kalıcılık test edildi, konsol temiz.

## 29. Senaryo & duyarlılık analizi ("en kötü durumda kâr eder miyim")

Oynak girdiler (kur, navlun, satış, mal fiyatı) kârı ne kadar sallar? Panel iki çıktı verir; ikisi de
mevcut `compute()`'u what-if ile çağırır (alan set → compute → geri al; canlı hesap ve motor bozulmaz):

- **Kötü / Baz / İyi senaryo:** ayarlanabilir şok yüzdeleri (varsayılan kur ±%10, navlun ±%20, satış ±%15,
  mal ±%10). **Kötü** = tüm ters yönler birlikte (kur↑, mal↑, satış↓, navlun↑); **İyi** = tersi.
  Her senaryoda net marj + parti kârı. Verdikt: `en kötü marj > 0` → "✓ en kötü senaryoda bile kârlı,
  dayanıklı"; değilse "⚠ en kötü senaryoda zarar — tampon dar".
- **Tornado (duyarlılık):** her değişkeni **tek başına** ±şok kadar oynatıp net marj aralığını (`%low → %high`)
  ve **salınımı** (|Δmarj|) bulur; salınıma göre **azalan** sıralar (en çok oynatan üstte, çubuk uzunluğu ∝
  salınım). "Hangi değişken beni en çok yakar" — genelde **satış fiyatı** en yüksek kaldıraç, düşük
  değerli/ağır olmayan üründe **navlun** cılız.

Doğrulama (kulaklık, H=2000, manuel navlun): kötü %8,2 (parti 182k ₺, "dayanıklı") · baz %30,3 · iyi %45,7.
Tornado: satış ±%15 (%20→%38) > mal ±%10 = kur ±%10 (%25→%35) > navlun ±%20 (%30,1→%30,4). Manuel navlunda
kur ile mal etkisi aynı (ikisi de CIF mal bedelini ölçekler); $ navlunda kur biraz daha ağır. What-if
sonrası alanlar tam geri yüklendi (rate/AE/M değişmedi), konsol temiz.

## 30. CSV içe / dışa aktarma

Toplu çalışma ve dış paylaşım için CSV. Ortak `window.__csv` yardımcıları: `esc` (tırnak/virgül/`;`/newline
kaçışı), `parse` (tırnaklı alan + `,`/`;` ayraç otomatik algılama + BOM temizleme), `download` (UTF-8 BOM'lu
blob → Excel Türkçe uyumlu). Test için `window.__cmp={csv,load}` ve `window.__supCsvBuild` expose edilir.

- **Karşılaştır → CSV indir:** aday listesini **girdi kolonları + hesaplanmış metrikler** (`_birim_maliyet_tl`,
  `_net_marj_%`, `_net_kar_adet_tl`, `_yillik_roi_%`, `_geri_donus_ay`) olarak dışa verir. `_` ile başlayan
  kolonlar salt-çıktıdır, içe aktarmada yok sayılır.
- **Şablon indir:** başlık + 2 örnek satır (kolonların ne olduğunu gösterir).
- **CSV yükle:** her satır bir aday. `urun` → `applyProduct()` ile KB'den oran/GTİP; sonra CSV'deki açık
  kolonlar (`gumruk_%`, `ilave_%`, `kdv_%`, `komisyon_%`, `navlun_tl`, `kargo_tl`, `birim_fiyat_usd`, `kur`,
  `adet`, `satis_fiyati`, `aylik_satis`) üzerine yazar. Boş oran → KB değeri kalır. Türkçe ondalık virgül
  (`"3,5"`) otomatik noktaya çevrilir. Snapshot what-if ile üretilir (canlı hesap bozulmaz).
- **Tedarikçiler → CSV indir:** o an **filtrelenmiş** tedarikçi listesini 23 kolonla (firma…notlar, iletişim
  dahil) dışa verir.

Doğrulama: 3 satır (Türkçe virgül + açık oran + KB-eşleşen ad) içe alındı → sıralama doğru (kulaklık %30,3 >
powerbank %16,5 > yastık −%15,5 açık İGV%25 yüzünden); dışa/round-trip 17 kolon; tedarikçi CSV 236 satır +
gömülü virgül tırnaklı. Konsol temiz. **Gizlilik:** tedarikçi CSV'si gerçek iletişim içerir, paylaşımda dikkat.

> **Önemli düzeltme:** `importText` içe aktarma sonrası `#urun` alanını **orijinaline geri yükler** +
> `applyProduct()` ile canlı formu resync eder. Yoksa alan son satırın adında kalıp isim↔sayı desyncine
> (ve PDF raporunda yanlış ürün adına) yol açıyordu. `IDS` (rate/K/L/P…) zaten what-if ile korunuyordu; `urun` IDS'te değildi.

## 31. Yazdırılabilir PDF rapor · Portföy dashboard

**PDF / yazdırılabilir rapor** — header'daki **🖨 PDF** → `__buildReport()` mevcut hesabı `#printReport`'a
işler, `window.print()` açılır (tarayıcı → PDF olarak kaydet). `@media print` her şeyi gizleyip yalnız
raporu siyah-beyaz gösterir. İçerik: başlık + tarih + ürün, karar rozeti (marj/net/parti kârı), 3 kutu —
Girdi · Satış&kâr · Maliyet zinciri (landed, J→CIF→gümrük→KDV→sabit→T→U). Muhasebeci/forwarder paylaşımı için
föy; "resmî belge değildir" dipnotu. Tema-bağımsız (yazdırmada daima beyaz zemin/siyah metin).

**Portföy dashboard** — Karşılaştır aday listesinin **toplu KPI özeti** (tablo üstünde). Üst sıra: aday
sayısı + kârlı adet, ortalama net marj, en iyi/en kötü ürün+marj. Alt sıra "tümü birlikte getirilirse":
**toplam yatırım (ΣT)**, beklenen net kâr (Σparti kârı), **portföy ROI** (Σkâr/ΣT), **birleşik gelir vergisi**
(`taxOn(Σkâr)` — artan oranlı; ürünler tek tek marjinal bakınca kaçırılan, birlikte üst dilime iten vergi).
`evalC` artık `T`'yi de döndürür. Doğrulama: 3 aday → 2 kârlı, ort %0,3, yatırım 2,20M ₺, beklenen kâr 754k ₺,
portföy ROI %34,2, gelir vergisi 166k ₺. Rapor: kulaklık %28,6 SAT, 3 kutu 21 satır. Konsol temiz.

---

## 32. KDV mükellefiyet modu (gerçeğe en yakınlaştıran yapısal düzeltme)

**Sorun (eski model):** Ticari ithalat yapan şahıs mükellef **zorunlu KDV mükellefidir**. Eski hesap
ithalat KDV'sini *maliyet*, satış fiyatını *KDV dahil gelir* sayıyordu → iki yanlış birbirini kısmen
dengeliyor ama **net kâr, tam olarak "ödenecek net KDV" kadar şişik** çıkıyordu. İnce marjda 🟢 kararı
gerçekte 🔴 olabilir.

**Çözüm — `KDV mükellefiyim` anahtarı (varsayılan AÇIK).** Satış fiyatının hemen altında görünür.

**Model (KDV bir pass-through'tır — kâr tamamen KDV *hariç* tutarlarla hesaplanır):**
```
netGelir   = AE / (1 + s)                 # s = satış KDV oranı (ürün oranı, oto = P)
komNet     = (AE·X) / 1,20                # komisyon KDV'si indirilir
ABn/reklamN/tyEkN = ilgili / 1,20         # yurt içi hizmet KDV'leri indirilir
müşavir/liman/THC/ambalaj = / 1,20        # hepsi KDV hariç maliyete girer
ithalat KDV'si → T'den ÇIKAR              # indirilecek KDV, maliyet değil
netAdet    = netGelir − komNet − (ABn+reklamN+tyEkN) − U
Ödenecek KDV (parti·bilgi) = Σtahsil KDV − Σindirilecek KDV   # kâra NÖTR, sadece nakit
```
Gümrük/ilave/KKDF/damping/bandrol/gözetim/damga: **KDV içermez**, brüt kalır. CIF (mal+navlun+sigorta):
yabancı ödeme, yurt içi KDV yok (onun KDV'si zaten "ithalat KDV'si" olarak indirilmekte).

**Formül birleştirme (kdvM=false → HER formül eski motora birebir iner):**
```
nv(x) = kdvM ? x/1,20 : x                  # kdvM kapalıysa kimlik
coef  = kdvM ? (1/(1+s) − X/1,20) : (1−X)  # başabaş fiyat AE katsayısı
AC    = (satisGidN + U) / coef             # kdvM kapalı → (satisGid+U)/(1−X)  (eski AC) ✓
coefO = kdvM ? ((1−m)/(1+s) − X/1,20) : (1−X−m)
öneri = (satisGidN + U) / coefO            # kdvM kapalı → (1−X−m) (eski öneri) ✓
netMarj = netEfektif / netGelir            # kdvM kapalı → netGelir=AE (eski payda) ✓
```
Bu yüzden **195-senaryo doğrulanmış motor korunur**: `nv()` kdvM=false iken `x` döndürür, `netGelir=AE`,
`coef=1−X`. Node regresyonu (§36) 3 senaryoda (iade/fire/gözetim/ilave GV/çoklu paket dahil) **birebir
eşit** çıktı verdi.

**Doğrulama (default TWS, kur 47, komisyon %13):** mükellef KAPALI→AÇIK: birim maliyet 665,04→554,31 ₺
(ithalat KDV'si çıktı), net kâr/adet 358,24→298,43 ₺, parti kârı 358.236→298.426 ₺. **Kâr farkı 59.810 ₺
= tam olarak ödenecek net KDV** → temiz pass-through kanıtı. Marj ~%27,6'da sabit (gelir ve kâr orantılı
küçülür). Şelalede ithalat KDV'si üstü çizili "indirilir → maliyet değil"; satış dağılımında "− Satış KDV'si
(devlete) → = KDV hariç gelir"; vergi kutusunda "Ödenecek KDV (parti · kâra nötr)" satırı.

**Modelin sınırı (dürüstlük):** kur farkı/banka gibi KDV'siz kalemler ve devreden KDV zamanlaması
modellenmez; ödenecek KDV **parti bazlı anlık** gösterilir (aylık beyan netleşmesi değil). Kâr rakamı
doğru; ödenecek KDV nakit-akışı göstergesidir.

---

## 33. Dampinge karşı vergi + TRT bandrolü (ürün bazında hesabı çökertebilen ikili)

Çin menşeli çok üründe İthalat KDV/İGV'den **ayrı** iki kalem gerçeği vardır; KURALLAR'da kolonu olmayınca
tüm hesap sessizce yanlış çıkar.

**Dampinge karşı vergi (anti-damping):** Çanta (4202), ayakkabı, bisiklet, cam eşya, menteşe, kalem vb.
çok sayıda GTİP'te var; çoğu **$/kg** bazlı, %30–70 etkiye ulaşır. Alan: **Gelişmiş → "Dampinge karşı vergi
($/kg)"**. `damping = $/kg × (adet × birimKg) × kur`, doğrudan T'ye (matraha değil — ek yük). Varsayılan 0.
Oran GTİP'e özgü → Ticaret Bakanlığı tebliğinden ürün bazında doğrulanmalı; KB'ye genel değer gömülmedi.

**TRT bandrolü:** Bluetooth/alıcılı cihazlar (**TWS kulaklık, BT hoparlör, akıllı saat** dahil) ithalatta
**CIF üzerinden** TRT bandrol ücretine tabidir (~%4–16 bandı, cihaza göre). Alan: **"TRT bandrol %"**,
`bandrol = CIF × %`, T'ye. KURALLAR'da BT ürünlerine `band:10` **TAHMİN** olarak gömüldü (`bandEst:true` →
found kutusunda turuncu "~%10 TAHMİN · TRT teyit" uyarısı ve alana oto yazılır). **Referans vakamız TWS
kulaklık kapsamda** — bandrol %10 girildiğinde net marj %27,57→%22,64 (~5 puan) düşüyor. Kesin oran güncel
TRT bandrol tebliğinden doğrulanmalı.

---

## 34. İşletme sabit gideri + Trendyol %1 stopaj (yıl sonu vergi/ROI gerçekçiliği)

**İşletme sabit gideri:** Şahıs mükellefin ürüne bağlı OLMAYAN zorunlu yıllık gideri — **Bağ-Kur (4/b)
primi + mali müşavir ücreti** — hem nakit çıkışıdır hem **gelir vergisi matrahından düşülür**. Alan:
**"Yıllık işletme sabit gideri ₺"**. Vergi matrahı: `matrah = max(0, diğerKâr + buÜrünKârı − işletme)`,
marjinal vergi bu düşülmüş matrah üzerinden (`isletme=0 → eski davranış birebir`). Vergi kutusunda
"− İşletme gideri (matrahtan)" satırı.

**Trendyol %1 stopaj (7524 s.K.):** Platform, satıcıya ödemeden **%1 gelir vergisi stopajı** kesip vergi
dairesine yatırır (2025'ten beri). `stopaj = ciro × %1 = (satılan adet × AE) × 0,01`. Gelir vergisinden
**mahsup** edilir → net etki ~nötr ama nakit ve yıl sonu tahmini için önemli. Vergi kutusu: "− Trendyol %1
stopaj (peşin)" + "Yıl sonu ödenecek vergi = marjinal − stopaj" (negatifse iade/devir). PDF raporda da satır.

---

## 35. Tedarik süresi (A3 geri dönüş — sermaye baştan bağlanır)

Gerçekte para Ay0'da (sipariş/kapora) çıkar; üretim + deniz + gümrük ≈ **ilk satıştan haftalar–aylar önce**.
Eski A3 geri dönüş/ROI'yi varıştan başlattığı için ROI olduğundan yüksekti. Alan: **Geri dönüş kutusu →
"Tedarik süresi (gün)"** (varsayılan 60). Düzeltme:
```
leadAy      = tedarikGün / 30
başabaş süresi = leadAy + başabaşAdet/aylık      # mal hazır olduktan sonra başabaş
elde tutma   = leadAy + H/aylık                   # sermayenin tam bağlı olduğu süre
yıllık ROI   = dönemROI × 12/(elde tutma)         # payda tedarik dahil → daha düşük & gerçekçi
```
Zaman çizelgesi artık "Ay0 sipariş −T · ~Ay(lead) mal hazır · ~başabaş · ~stok bitti +kâr". Başabaş KPI'ında
"+X ay tedarik" alt notu. Not: Karşılaştır modülünün ROI'si göreli sıralama için lead'siz kalır (adaylar
aynı baz).

---

## 36. Küçük gerçek kalemler + motor doğrulama

**Ödeme maliyeti %:** SWIFT/havale + döviz alış-satış makası. `odeme = mal bedeli(J) × %`, T'ye. Varsayılan 0.
**Numune / QC ₺:** aday başına numune+DHL ve parti başına 3. taraf denetim — parti sabit **batık** maliyet.
`numune` doğrudan T'ye. **ÖTV uyarısı:** KURALLAR'da `otv:true` (şimdilik Parfüm) → found kutusunda kırmızı
"⚠ ÖTV'li grup — oranı gümrükten doğrula". Motor alanı açılmadı (ÖTV oranı ürün alt-koduna çok bağlı);
farkındalık uyarısı yeterli. GEKAP/AEEE tutarı önemsiz, checklist'te (§23) kalır.

**Motor doğrulama (node, scratchpad `verify.js`):** Eski compute ile yeni compute yan yana implemente edildi.
- **Regresyon:** kdvM=false, 3 senaryo (default TWS; iade%8+fire%2+gözetim+ilaveGV%30+çoklu paket+THC+KKDF+TSE
  +ambalaj+baseKar; zarar senaryosu) → 11 çıktı metriği (T, U, AC, netAdet, netEfektif, netMarj, toplamKar,
  başabaşAdet, öneri, marjinalVergi, vergiSonrasi) **hepsi birebir eşit** (< 1e-9).
- **KDV tutarlılık:** kâr farkı (mükellef kapalı−açık) = 59.810 = ödenecek net KDV (fark < 1 ₺) → pass-through
  doğru.
- **Bandrol:** %10 → net marj 5 puan düşüyor.

**Alan/IDS senkronu:** Yeni per-ürün alanları (`satKdv, damping, bandrol, odeme, numune, isletme`) hem Depo
hem Karşılaştır IDS snapshot listelerine eklendi → adaylar kendi değerlerini taşır. `kdvM` bilinçli olarak
snapshot DIŞINDA (mükelleflik kullanıcı düzeyinde, tüm adaylara aynı uygulanır). Motor `nv()`/`netGelir`
soyutlamasıyla hook'lar (tier/payback/scenario/compare) alan adları korunduğu için otomatik uyumlu.

**Bu oturumda eklenen 5 grup:** (32) KDV mükellefiyet modu · (33) damping + TRT bandrol · (34) işletme gideri
+ stopaj · (35) tedarik süresi · (36) ödeme%/numune/ÖTV uyarısı. Hepsi kdvM=false/0 varsayılanında motoru
birebir koruyacak şekilde gate'li.

---

## 37. GTİP oran kaynağı: neden CSV tazeleme, canlı API değil

**Karar (2026-07-13):** GTİP oranlarını canlı API yerine **küratörlü KB + CSV içe/dışa aktarma** ile
besliyoruz. Gerekçe:
- **Canlı API yok/uygunsuz:** Türkiye'de resmî ücretsiz public GTİP API'si yok; TARA CAPTCHA'lı, TPS/BİLGE
  iç sistem. Olsa bile client-side tek-dosya HTML'den devlet sitesine `fetch` → **CORS** engeli + offline'ın
  bitmesi. Aracın mimarisine aykırı.
- **Tek Excel yetmez:** Gümrük Giriş Tarife Cetveli (~17.000 satır) yalnız **temel gümrük vergisi**ni verir;
  **ilave GV, damping, TRT bandrol, KDV listeleri AYRI tebliğlerde**. Tek kaynak tam resmi vermez → küratörlü
  tablo + büyük siparişte müşavir teyidi zaten doğru duruş.

**Uygulanan (mimari korunarak, canlı bağlantı yok):**
- **Doğrudan GTİP araması** (`match()` §0 dalı): ürün alanına 6+ rakam yazınca (ör `851830` ya da `8518.30`)
  KB'de GTİP önek eşleşmesiyle bulunur; saf-rakam girişte ada düşmez (yanlış eşleşme yok). Bilinmeyen GTİP →
  "tabanda yok".
- **KURALLAR CSV içe/dışa aktar** (Gelişmiş altı "GTİP oran tablosu" bloğu, `window.__rules`): Kolonlar
  `urun,gtip,gumruk,ilave,kdv,komisyon,bandrol,otv,kategori,desi,kg,anahtar`. Dışa: tüm KB (190 satır).
  İçe: **GTİP'e göre eşleşen satır güncellenir, yeni GTİP eklenir** (ad ile de eşleşir); Türkçe virgül→nokta,
  `anahtar` `|` ayraçlı, `bandrol` boş→sil, `otv` 1/evet/x. Yükleyince datalist yeniden kurulur + render.
  Şablon butonu örnek 2 satır verir. Resmî listelerden (İthalat Rejimi · İlave GV · KDV · damping tebliğleri)
  yılda bir-iki güncelleyip yüklemek için.

**Doğrulama (tarayıcı, localhost):** GTİP `851830`/`8518.30`→Kulaklık, `999999`→tabanda yok; CSV export 190
satır doğru başlık; import 1 güncelleme (kulaklık gümrük 0→5, bandrol 10→12) + 1 yeni ürün (ad **ve** GTİP
`853710` ile bulunur), KB 190→191. Konsol temiz.

---

## 38. Arayüz rafinasyonu (v2 — "en iyi form")

Motor/hook'lara dokunmadan, salt görsel/ergonomi katmanı. Hepsi ID korumalı, kdvM=false davranışı değişmez.
- **Verdict büyük metrik:** Karar banner'ına badge yanında **dev net-marj rakamı** (`#vMetric`, `verdict()`
  doldurur) — SAT/DÜŞÜK/VAZGEÇ kararı ve marj tek bakışta. Zararlıda kırmızı, düşükte sarı, iyide yeşil.
- **Bağımsız kayan kenar çubuğu:** `.inputs` artık `max-height:calc(100vh-100px); overflow-y:auto` + temalı
  ince scrollbar → çok akordeon açıkken alttakilere (KURALLAR CSV vb.) erişim. Mobilde (<900px) sticky kapalı.
- **KDV toggle switch:** Eski düz checkbox (`accent-color:var(--acc)` — bozuk token) yerine gerçek **kaydırmalı
  switch** (teal gradient track, animasyonlu thumb). `#kdvM` id + change listener korundu.
- **Hero KPI üst şeridi:** `.kpi.hero::before` ince teal gradient çizgi (birim maliyet vurgusu).
- **Erişilebilirlik + cila:** `:focus-visible` klavye halkası (fare tıklamasında görünmez), dinamik ürün
  sayısı chip'i (`#chipKB`=KB.length, CSV import'ta güncellenir), PDF butonuna vurgu, verdict `flex-wrap`
  (dar ekranda metrik üste geçer). **Not:** KPI'lara giriş animasyonu bilinçli EKLENMEDİ — `#kpis` her
  render'da innerHTML yenilendiği için her tuş vuruşunda titrer. Doğrulama: tarayıcıda tüm metrik/durum
  renkleri, switch (checked→teal+thumb sağ), scroll, konsol temiz.

---

## 39. Çin tedarikçi & nakliye haritası (ayrı sayfa: `harita.html`)

`emirhan-yakar/etsy-china-sourcing` reposundaki interaktif Çin haritası (`tedarikci_grafigi.html`)
hesaplayıcıya **ayrı sayfa** olarak eklendi. Sekme çubuğunda **🗺 Çin Haritası ↗** (`<a href="harita.html"
target="_blank">`) yeni sekmede açar. Tek dosyayı şişirmemek için ayrı tutuldu (harita ~1,3MB, salt
istendiğinde yüklenir).

**İçerik:** Çin il sınırları (GEO) + Çin→Türkiye nakliye koridoru ülke sınırları (KOR) üzerinde 236 tedarikçi
şehir kümelerine yerleşik (kategori-grubu renkli nokta), sol kenarda 9 kategori grubu + alt-kategoriler
(sayılı), firma/kategoriye tıklayınca aynı kategoridekiler **sinapslarla** bağlanır, sağda detay paneli
(ürünler·GTİP·hedef pazar·Etsy eşleşmesi·tip·MOQ·kapasite·notlar), tekerlek zoom + sürükle-gez. **4 nakliye
rotası** Mersin'e (ANA VARIŞ): Deniz·Süveyş (~28-35g, en ucuz), Deniz·Ümit Burnu (~48-55g), Tren·Orta Koridor
(~15-20g), Hava (~5-8g, en pahalı) — hesaplayıcının navlun modlarıyla tematik bütünlük.

**PII güvenliği (kritik):** Kaynak `tedarikci_grafigi.html` **119 dolu gerçek iletişim** (tel/mail/wechat)
içeriyor ve o repo şu an public. gtip reposu public olduğu için harita `sanitize_harita.py` (scratchpad) ile
arındırıldı: FIRMS dizisinde tel/mail/wechat boşaltıldı + serbest-metin alanlarında telefon **ve e-posta**
regex temizlendi (gtip/moq/web hariç), doğrulama kalıntı=0. Detay paneli iletişimi zaten koşullu render ettiği
için (`row=(k,v)=>v?…:''`) boş alanlar hiç görünmez. Sanitized harita **hem projede hem skill'de** (tam-
iletişimli sürüm yalnız kaynak repoda kalır). `publish.sh` ③ adımına harita.html iletişim taraması eklendi
(kazara tam sürüm push'unu durdurur). Sekme JS'i `.tab[data-view]` ile sınırlandı → anchor `switchView(null)`
tetikleyip görünümü boşaltmıyor. **Doğrulama:** tarayıcıda harita render (236/41 şehir/55 kategori · 4 rota),
firma tıkla→detay açılır **iletişim satırı yok**, konsol temiz; hesaplayıcıdan link yeni sekmede açar,
hesaplayıcı görünümü bozulmaz.

**NOT (kullanıcıya):** Kaynak repo `etsy-china-sourcing` public ve içindeki `tedarikci_grafigi.html` +
`Cin_Tedarikci_Veritabani.xlsx` gerçek tedarikçi iletişimini barındırıyor → istenmiyorsa repo private
yapılmalı ya da bu iki dosya gitignore + `git rm --cached` ile geçmişten çıkarılmalı.
