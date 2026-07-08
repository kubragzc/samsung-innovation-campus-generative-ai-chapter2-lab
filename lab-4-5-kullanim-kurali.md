# Lab 4-5: A/B Kullanım Kriterlerini Özetleme ve Kendi Kuralımı Oluşturma (10 dk)

**Görev:** Bulguları sentezleyerek gelecekteki iş akışlarımda "Genel" ve "Adım Adım" promptları tam olarak ne zaman kullanacağımı tanımlamak.

## Kullanım Kriterleri

**Prompt A (Genel) uygun:**
- Düşük riskli, tek aşamalı, basit istekler
- Hızlı beyin fırtınası, taslak ve fikir üretimi
- Formatın ve kesin doğruluğun önemli olmadığı işler
- Sonucu bir bakışta kendimin doğrulayabileceği çıktılar

**Prompt B (Adım Adım) zorunlu:**
- Birden fazla mantık aşaması olan görevler (aşamalar birbirine bağlıysa kesinlikle)
- Matematiksel/sayısal doğruluk gerektiren işler (hesap, dağıtım, optimizasyon)
- Teslim edilecek profesyonel çıktılar (rapor, plan, analiz)
- Sürecin denetlenmesi gereken, "nasıl hesapladın?" sorusunun sorulacağı her durum

## Kendi "Altın Kuralım"

> **"Çıktıyı elle doğrulamak, adımları yazmaktan uzun sürecekse Prompt B kullan."**

Gerekçe: Lab 4-2'de Prompt A'nın hatasını bulmak için tabloyu elle sayıp kuralları tek tek kontrol etmem gerekti — bu, Prompt B'nin adımlarını yazmaktan daha uzun sürdü. Adım adım talimat "fazladan iş" gibi görünüyor ama aslında doğrulama işini üretim aşamasına taşıyarak toplam süreyi kısaltıyor. Mühendislik karşılığı da net: hesabı gösterilmeyen sonuç, kontrol edilmemiş sonuçtur.

Ek kişisel kural: Görevde **zincirleme bağımlılık** görürsem (bir adımın çıktısı diğerinin girdisiyse — Lab 4-1'deki gibi) daha ilk prompttan B tekniğiyle başlıyorum; A'yı deneyip başarısını görmeye zaman harcamıyorum.

## Aktivite

> "Prompt A'yı [**tek aşamalı, düşük riskli ve sonucunu bir bakışta doğrulayabileceğim işlerde (beyin fırtınası, taslak, özet)**], Prompt B'yi ise [**birden fazla mantık aşaması, sayısal hesap veya teslim edilecek profesyonel çıktı olduğunda**] kullanacağım; böylece yapay zeka sonuçlarım her zaman [**doğrulanabilir ve tekrarlanabilir**] olacak."
