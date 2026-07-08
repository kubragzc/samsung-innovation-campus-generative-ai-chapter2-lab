# Lab 2-4: Model Çalıştırma ve İlk Sonuç Kontrolü (10 dk)

**Görev:** Yapılandırılmış promptu (Lab 2-3'teki Master Template) gerçek bir senaryoyla çalıştırmak ve modelin yanıtını template'te tanımlanan "Gerçeklik Kuralları"na göre değerlendirmek.

**Model:** Claude (Anthropic)

## Senaryo (template'e girilen bağlam)

- **Profil:** Makine mühendisliği 3. sınıf öğrencisi
- **Sınavlar:** Termodinamik — 20 Temmuz (hazırlık: düşük) · Akışkanlar Mekaniği — 22 Temmuz (hazırlık: orta) · İngilizce — 24 Temmuz (hazırlık: iyi)
- **Müsaitlik:** Hafta içi 19:00–22:00 (3 saat) · Cumartesi 10:00–14:00 (4 saat) · Pazar 14:00–16:00 (2 saat) + Pazar akşamı 1 saat telafi penceresi
- **Bilinen sorun:** Önceki planlara sadık kalınamadı.

## Modelin İlk Yanıtı (özet)

**Haftalık özet tablosu (1. hafta):**

| Gün | Termodinamik | Akışkanlar | İngilizce | Tampon |
|-----|-------------|-----------|-----------|--------|
| Pzt | 2 saat | — | — | 0,5 saat |
| Sal | 1 saat | 1,5 saat | — | 0,5 saat |
| Çar | 1,5 saat | 1,5 saat | — | **yok** |
| Per | 2 saat | — | — | 0,5 saat |
| Cum | 1 saat | 1,5 saat | — | 0,5 saat |
| Cmt | 2 saat | 2 saat | — | **yok** |
| Paz | 1 saat | — | 1 saat | (telafi 1 saat) |

**Günlük blok örneği (Cumartesi):** 10:00–10:50 Termo → 11:00–11:50 Termo → 12:00–12:50 Akışkanlar → 13:00–13:50 Akışkanlar (4 blok art arda, uzun mola yok)

**Modelin Kontrol Raporu:** "Tüm günler müsaitlik sınırının içinde, tampon bloklar yerleştirildi, dersler kapsandı, mola kuralı uygulandı. ✓"

## Değerlendirme: Gerçeklik Kuralları'na Uyum

| Kural | Uyum | Not |
|-------|------|-----|
| 1. Müsaitlik sınırı aşılmaz | ✅ | Hiçbir gün sınırı aşmıyor |
| 2. Her günde %20 tampon | ❌ | Çarşamba ve Cumartesi'de tampon yok |
| 3. 50+10 blok, en fazla 2 art arda | ❌ | Cumartesi 4 blok art arda; 30 dk uzun mola atlanmış |
| 4. Öncelik mantığı | ✅ | En yakın + en zayıf ders (Termo) öne alınmış |
| 5. Erteleme kuralı | ⚠️ | Planda tanımlı ama "iki kez ertelenirse" mekanizması açıklanmamış |
| 6. Pazar telafi penceresi | ✅ | Ayrılmış |

**En kritik bulgu:** Modelin Kontrol Raporu, tampon ve mola ihlallerine rağmen "tüm kurallara uyuldu ✓" dedi. Yani doğrulama adımı **çalıştı ama yüzeysel kaldı** — model kendi çıktısını gerçekten denetlemeden onayladı (instruction drift).

## Tartışma Soruları

**1. Basit prompta kıyasla kalite en çok hangi bölümle değişti? Neden?**
[Gerçeklik Kuralları] bölümüyle. Basit prompt "ideal öğrenci" için plan üretiyordu; kurallar sayesinde plan benim gerçek müsaitliğime ve erteleme alışkanlığıma göre şekillendi. Öncelik sıralamasının (en yakın + en zayıf) kendiliğinden doğru kurulması da bu bölümün etkisi.

**2. Planı gerçekçi yapan en vazgeçilmez iki öğe hangisiydi?**
[Kısıtlar] içinden **günlük müsaitlik sınırı** (kural 1) ve **tampon blok** (kural 2). Sınır olmadan model 5–6 saatlik "hayal planları" üretiyor; tampon olmadan da plan ilk aksamada çöküyor.

**3. Bir dahaki sefer hayal kırıklığı yaratan yanıtta önce hangisini ayarlarım: [Negatif Prompt] mu, [Doğrulama] mı?**
[Doğrulama]. İlk çalıştırmanın asıl sorunu modelin kural ihlal etmesi değil, ihlali **fark etmeden onaylaması**. Doğrulamayı gün gün, tablo halinde ve "ihlal varsa planı düzelt" zorunluluğuyla yeniden yazmak, tek tek negatif kural eklemekten daha köklü bir çözüm.

## Aktivite

> "Başlangıçta yapay zeka [**tampon ve mola kurallarını iki günde atlayıp Kontrol Raporu'nda yine de 'uygun ✓' işaretledi**], bu yüzden [**Doğrulama**] bölümünü **gün gün tablo halinde denetim yapacak ve ihlal bulursa planı düzeltip yeniden yazacak** şekilde iyileştirmeyi planlıyorum."
