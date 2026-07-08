# Lab 4-1: Görevi ve Senaryoyu Anlama (10 dk)

**Görev:** Birden fazla mantıksal aşama gerektiren bir görev senaryosunu analiz ederek, tek bir talimatın neden başarısız olabileceğini tespit etmek.

## Senaryo

Bir öğrenci için **1 haftalık final çalışma programı** hazırlanacak:

- **Dersler:** Termodinamik (hazırlık: zayıf) · Akışkanlar Mekaniği (orta) · İngilizce (iyi)
- **Müsaitlik:** Pzt–Cum 19:00–22:00 (5×3 = 15 saat) · Cmt 4 saat · Paz 2 saat → **toplam 21 saat**
- **Kurallar:**
  1. Toplam sürenin **%20'si tampon** olarak ayrılır, hiçbir derse atanmaz.
  2. 1 blok = **50 dk odak + 10 dk mola** (1 saatlik döngü).
  3. Kalan bloklar hazırlık seviyesine göre dağıtılır: **Termo %50 · Akışkanlar %30 · İngilizce %20**.
  4. Hiçbir günün planı o günün müsaitliğini aşamaz.
- **İstenen çıktı:** Gün × ders blok tablosu.

## "Gizli Adımlar" — Görevin Mantıksal Aşamaları

Bu görev tek bir istek gibi görünse de dört ayrı hesap/karar aşaması içeriyor:

1. **Toplam müsait süreyi hesapla:** 15 + 4 + 2 = 21 saat.
2. **Tamponu ayır:** 21 × 0,2 = 4,2 ≈ 4 saat tampon → net **17 blok**.
3. **Blokları ağırlıklara göre dağıt:** 17 × 0,5 = 8,5 → 9 (zayıf ders lehine yuvarla) · 17 × 0,3 = 5,1 → 5 · 17 × 0,2 = 3,4 → 3. Toplam 9+5+3 = 17 ✓
4. **Takvime yerleştir:** Blokları günlük müsaitlik sınırlarını aşmadan günlere dağıt, tamponu görünür bırak.

## Tartışma Soruları

**1. Yapay zekanın bu görevi başarıyla tamamlaması için atması gereken 3–4 mantıksal adım nedir?**
Yukarıdaki dört adım: toplam süre → tampon düşme → ağırlıklı dağıtım → takvime yerleştirme. Her adımın çıktısı bir sonrakinin girdisi.

**2. Tüm talimatları tek seferde verirsek model en çok hangi adımda hesap/akıl yürütme hatası yapar?**
Adım 2→3 geçişinde. Tampon bir "içerik" değil, hesabı değiştiren bir **meta kural**; tek paragraf içinde diğer isteklerin arasında kaybolmaya en yakın aday. Model dağıtımı 17 yerine 21 blok üzerinden yapma ve yüzdelerin yuvarlanmasında toplamı tutturamama eğiliminde.

**3. Adım 2, Adım 1'in sonucuna bağlı mı? Bu, prompt tasarımını nasıl etkiler?**
Evet, zincirleme bağlı: tampon ancak toplam süre bilinince hesaplanabilir; dağıtım ancak net blok sayısı bilinince yapılabilir. Bu bağımlılık, talimatların **sonuç göstererek sırayla** işlenmesini gerektiriyor — yani prompt tasarımının kendisi adım adım (B tekniği) olmaya aday.

## Aktivite

> "Bu görevi kusursuz çözmek için yapay zeka önce [**toplam müsait süreyi hesaplamalı (21 saat)**], sonra [**%20 tamponu düşüp kalan 17 bloğu hazırlık ağırlıklarına göre derslere dağıtmalı**], ve en son [**blokları günlük müsaitlik sınırlarını aşmadan takvime yerleştirmeli**]."
