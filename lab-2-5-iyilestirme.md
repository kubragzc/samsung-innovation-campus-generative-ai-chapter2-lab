# Lab 2-5: Prompt'un İlk Ayarı ve Yeniden Çalıştırma (20 dk)

**Görev:** Lab 2-4'teki değerlendirmeye dayanarak template'i iyileştirmek ve çalışma planında en yüksek uygulanabilirlik/gerçekçilik düzeyine ulaşmak.

## Tespit Edilen "Boşluk" (tasarım niyeti ↔ model davranışı)

Tasarım niyetim, Doğrulama bölümünün bir güvenlik ağı gibi çalışmasıydı. Gerçekte model kontrol listesini **planı denetlemek için değil, sonuna onay damgası basmak için** kullandı. Talimat oradaydı ama *nasıl* uygulanacağı (tek tek, gün gün, ihlalde ne yapılacağı) tanımlı olmadığı için model en düşük eforlu yorumu seçti.

## Template'te Yapılan Değişiklikler

**1. [DOĞRULAMA] yeniden yazıldı (en önemli değişiklik):**

```text
[DOĞRULAMA]
Planı sunmadan önce HER GÜN için aşağıdaki tabloyu doldur:
| Gün | Toplam süre ≤ müsaitlik? | Tampon blok var mı? | Mola kuralı? |
Herhangi bir hücre "Hayır" ise planı sunma: önce planı düzelt,
sonra tabloyu yeniden doldur. Kontrol Raporu bu tablonun kendisidir;
"tüm kurallara uyuldu" gibi özet onay cümlesi YAZMA.
```

**2. [NEGATİF PROMPT]'a iki madde eklendi:**

```text
- Kontrol Raporu'nda ihlal varken "uygun/✓" işaretlemek yasaktır.
- Tampon bloğu olmayan bir gün, planın tamamını geçersiz kılar.
```

**3. [ÇIKTI FORMATI]'na netlik eklendi:** Günlük blok listesinde her satır `(50 dk odak + 10 dk mola)` gösterimiyle yazılacak; tampon bloklar tabloda açıkça **TAMPON** etiketiyle yer alacak; art arda 2 bloktan sonra **30 dk uzun mola** satır olarak gösterilecek.

## Yeniden Çalıştırma — Modelin İkinci Yanıtı (özet)

**Haftalık özet tablosu (1. hafta):**

| Gün | Termodinamik | Akışkanlar | İngilizce | TAMPON |
|-----|-------------|-----------|-----------|--------|
| Pzt | 2 blok (100 dk) | — | — | 35 dk |
| Sal | 1 blok | 1 blok | — | 35 dk |
| Çar | 1 blok | 1 blok | — | 35 dk |
| Per | 2 blok | — | — | 35 dk |
| Cum | 1 blok | 1 blok | — | 35 dk |
| Cmt | 2 blok | *30 dk uzun mola* | 1 blok + 1 blok Akışkanlar | 45 dk |
| Paz | 1 blok | — | 1 blok | (telafi 1 saat) |

**Cumartesi blok listesi:** 10:00–10:50 Termo (50+10) → 11:00–11:50 Termo (50+10) → **12:00–12:30 uzun mola** → 12:30–13:20 Akışkanlar (50+10) → 13:30–14:20 İngilizce → 14:20–15:05 TAMPON

**Modelin Kontrol Raporu (tablo olarak geldi):**

| Gün | Süre ≤ müsaitlik? | Tampon var mı? | Mola kuralı? |
|-----|------------------|----------------|--------------|
| Pzt–Cum | Evet | Evet | Evet |
| Cmt | Evet | Evet | Evet (2 blok + 30 dk uzun mola) |
| Paz | Evet | Telafi penceresi | Evet |

İkinci çalıştırmada altı kuralın tamamı sağlandı; model ilk taslağında Cumartesi tamponunu unuttuğunu tabloyu doldururken fark edip **planı kendisi düzelterek** sundu. Doğrulama artık onay damgası değil, gerçek bir öz denetim mekanizması.

## Tartışma Soruları

**1. Model en çok hangi talimatta zorlandı, bu "talimat kaymasının" (instruction drift) nedeni neydi?**
Tampon blok kuralında. Nedeni bence şu: modelin varsayılan eğilimi mevcut zamanı "verimli" doldurmak; "boş alan bırak" talimatı bu eğilimle çelişiyor ve açıkça denetlenmediği sürece verimlilik eğilimi kazanıyor. Talimatı denetlenebilir (tabloda TAMPON etiketi zorunlu) yapınca kayma durdu.

**2. Sık yapılan bir hatayı önlemek için bir [Negatif Prompt] daha ekleseydim ne olurdu?**
"**Sınavdan önceki geceye yeni konu başlangıcı koyma; son gece yalnızca tekrar ve soru çözümü olabilir.**" Çünkü modeller kapsamayı tamamlamak için kalan konuları son geceye sıkıştırma eğiliminde — bu da gerçek hayatta uygulanmayan bir plan demek.

**3. [Doğrulama] adımı ilk çalıştırmada hataları yakalamada nasıl başarısız oldu, ne işe yaradı?**
İlk sürümde başarısız oldu çünkü kontrol "sonda bir kez, serbest biçimde" isteniyordu; model bunu denetim yapmadan doldurulan bir onay cümlesine indirgedi. Denetimi gün gün tabloya bağlayıp "ihlal varsa planı düzeltmeden sunma" kuralı ekleyince aynı adım, ikinci çalıştırmada modelin kendi hatasını yakalayıp düzeltmesini sağladı. Ders: doğrulama ancak **biçimi ve sonucu tanımlıysa** çalışıyor.

## Aktivite

> "[**Doğrulama**] bölümünü ayarlayarak [**modelin kendi kural ihlallerini fark etmeden planı onaylaması**] problemini çözdüm; sonuçta [**her günü tek tek denetlenmiş, tampon ve molaları görünür, gerçekten sürdürülebilir**] bir plan elde ettim."
