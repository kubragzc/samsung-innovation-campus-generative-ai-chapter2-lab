# Lab 4-2: Prompt A'yı Tasarlama ve Çalıştırma — Genel Teknik (10 dk)

**Görev:** Tüm talimatları tek ve bütün bir blok halinde veren "Genel Teknik" promptunu tasarlayıp çalıştırmak; modelin taban performansını görmek.

**Model:** Claude (Anthropic)

## Prompt A (tek blok)

```text
Bir öğrenci için 1 haftalık final çalışma programı hazırla. Dersler:
Termodinamik (zayıf), Akışkanlar Mekaniği (orta), İngilizce (iyi).
Müsaitlik hafta içi her akşam 3 saat, cumartesi 4 saat, pazar 2 saat.
Toplam sürenin %20'sini tampon olarak ayır, kalan zamanı 50 dk odak +
10 dk mola bloklarına böl, blokları Termo %50, Akışkanlar %30,
İngilizce %20 olacak şekilde dağıt, hiçbir gün müsaitliği aşma ve
sonucu gün x ders tablosu olarak ver.
```

## Modelin Çıktısı (özet)

Model doğrudan bitmiş bir tablo verdi — ara hesap yok:

| Gün | Plan |
|-----|------|
| Pzt–Cum | Her akşam 3 blok (ağırlıklı Termo) |
| Cmt | 4 blok (2 Termo, 2 Akışkanlar) |
| Paz | 3 blok (İngilizce ağırlıklı) |

Tablonun altında: "Termodinamik'e 11, Akışkanlar'a 6, İngilizce'ye **4** blok ayrılmıştır." (tabloda İngilizce blokları sayılınca **5** çıkıyor)

## Tespit Edilen Sorunlar

1. **Tampon tamamen unutuldu:** 21 saatin tamamı derslere dağıtılmış (11+6+4=21 blok); %20 tampon kuralı hiç uygulanmamış.
2. **Günlük sınır ihlali:** Pazar müsaitliği 2 saat, ama plana 3 blok konmuş.
3. **Hesap görünmüyor:** Yüzdelerin neye göre bloklara çevrildiği belli değil; sonuç kontrol edilemiyor.
4. **İç tutarsızlık:** Metin "İngilizce 4 blok" diyor, tabloda 5 blok var.

## Tartışma Soruları

**1. Birden çok gereksinimi tek paragrafa sıkıştırınca model bunları nasıl önceliklendiriyor?**
Benim belirlediğim mantıksal sıraya göre değil; kendi tahminine göre. Görünen o ki içerik istekleri (dersler, tablo) meta kuralların (tampon, sınır) önüne geçiyor — hangi kuralın "kaybolacağı" da çalıştırmadan çalıştırmaya değişebiliyor, yani öncelik kontrolü bende değil.

**2. Genel promptta model sonucu anında veriyor. Çalışma saatlerini veya molaları nasıl hesapladığını biliyor muyum?**
Hayır. Çıktı bir kara kutu: 21 mi 17 mi blok dağıttığını ancak tabloyu elle sayarak anlayabildim. Ara hesap görünmediği için hata *var mı* sorusunun cevabı bile ek emek istiyor.

**3. Bu tek adımlı yaklaşımda senaryonun en çok "unutulmaya" aday detayı hangisi?**
%20 tampon kuralı — nitekim unutuldu. Çünkü tablo, dersler ve saatler çıktının kendisinde görünen şeyler; tampon ise yalnızca **hesaba etki eden**, çıktıda "yokluğuyla" var olan bir kural. Modelin doğal eğilimi mevcut zamanı doldurmak.

## Aktivite

> "Prompt A, [**hızlı ama güvenilmez**] hissettiren bir sonuç üretti, çünkü yapay zeka [**%20 tampon ve pazar günü 2 saat sınırı**] kısıtlarını [**KAÇIRDI**] ve hesabını göstermediği için hatayı ancak elle sayarak bulabildim."
