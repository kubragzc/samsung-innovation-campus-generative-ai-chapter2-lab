# Lab 4-3: Prompt B'yi Tasarlama ve Çalıştırma — Adım Adım Talimatlar (15 dk)

**Görev:** Modelin akıl yürütme sürecini yönlendiren, "Adım Adım Talimatlar" kullanan "İleri Teknik" promptunu tasarlayıp çalıştırmak.

**Model:** Claude (Anthropic)

## Prompt B (adım adım)

```text
Bir öğrenci için 1 haftalık final çalışma programı hazırlayacaksın.
Veriler: Termodinamik (zayıf), Akışkanlar Mekaniği (orta), İngilizce (iyi).
Müsaitlik: hafta içi her akşam 3 saat, cumartesi 4 saat, pazar 2 saat.

Aşağıdaki adımları SIRAYLA uygula. Her adımın sonucunu göstermeden
bir sonraki adıma GEÇME.

Adım 1: Haftalık toplam müsait süreyi hesapla ve göster.
Adım 2: Bu sürenin %20'sini tampon olarak ayır; kalan net süreyi
        1 saatlik bloklara (50 dk odak + 10 dk mola) çevir ve göster.
Adım 3: Net blokları Termo %50, Akışkanlar %30, İngilizce %20 olarak
        dağıt. Yuvarlama gerekirse zayıf ders lehine yuvarla ve blok
        toplamının Adım 2 ile tuttuğunu doğrula.
Adım 4: Blokları günlere yerleştir. Hiçbir gün müsaitliği aşma; tampon
        süreyi tabloda "TAMPON" olarak açıkça göster.
```

## Modelin Çıktısı (özet)

Model dört adımı sırayla, hesaplarını göstererek işledi:

> **Adım 1:** 5×3 + 4 + 2 = **21 saat**
> **Adım 2:** Tampon: 21 × 0,2 = 4,2 ≈ **4 saat** → Net: **17 blok**
> **Adım 3:** Termo: 17×0,5 = 8,5 → **9** (zayıf ders lehine) · Akışkanlar: 17×0,3 = 5,1 → **5** · İngilizce: 17×0,2 = 3,4 → **3** · Kontrol: 9+5+3 = **17 ✓**
> **Adım 4:**

| Gün | Termo | Akışkanlar | İngilizce | TAMPON |
|-----|-------|-----------|-----------|--------|
| Pzt | 2 | — | — | ~35 dk |
| Sal | 1 | 1 | — | ~35 dk |
| Çar | 2 | — | — | ~35 dk |
| Per | 1 | 1 | — | ~35 dk |
| Cum | 1 | 1 | — | ~35 dk |
| Cmt | 2 | 1 | 1 | ~45 dk |
| Paz | — | 1 | 1 | — |

Sınır kontrolü: her günün toplamı müsaitliğin içinde; Pazar 2 blok = 2 saat ✓

## Tartışma Soruları

**1. "Plan yap" demek yerine adım adım istemek ne değiştirdi?**
Görevin gizli aşamaları (Lab 4-1'deki 4 adım) modelin *tercihine bırakılan* şeyler olmaktan çıkıp *zorunlu kontrol noktalarına* dönüştü. Prompt A'da atlanan tampon, burada kendi başına bir adım olduğu için atlanamadı.

**2. Modeli "Adım 1"i bitirmeden "Adım 2"ye geçirmemek matematik hatası olasılığını nasıl azaltıyor?**
Her ara sonuç (21 saat, 17 blok) yazıya döküldüğü için sonraki adım bu **sabitlenmiş değerin üzerine** kuruluyor; model her aşamada hesabı örtük biçimde yeniden yapmak zorunda kalmıyor. Ayrıca Adım 3'teki "toplamın Adım 2 ile tuttuğunu doğrula" talimatı, yuvarlama hatasını (8,5+5,1+3,4 sorunu) daha üretim anında yakalatıyor.

**3. Ara adımları görmek, modelin "akıl yürütmesinin" doğruluğunu denetlememe nasıl yardım ediyor?**
Artık sadece sonucu değil, sonuca giden hesabı görüyorum: 21−4=17 ve 9+5+3=17 doğrulamalarını kendim 10 saniyede kontrol edebiliyorum. Prompt A'da hata *arıyordum*; Prompt B'de hesap zaten önümde — hata olsaydı hangi adımda olduğunu da anında görecektim.

## Aktivite

> "Adım Adım talimatlar sayesinde yapay zeka [**her aşamanın hesabını göstererek tamponu dağıtımdan önce ayırmayı ve blok toplamını kendi kendine doğrulamayı**] başardı — bu, Prompt A'nın genel yaklaşımında tamamen eksikti."
