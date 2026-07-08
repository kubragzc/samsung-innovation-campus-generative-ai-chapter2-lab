# Lab 4-4: Sonuçları Karşılaştırma ve Özetleme (10 dk)

**Görev:** İki promptun çıktılarını yan yana analiz ederek hangi tekniğin daha yüksek profesyonel doğruluk sağladığını değerlendirmek.

## Yan Yana Karşılaştırma

| Ölçüt | Prompt A (Genel) | Prompt B (Adım Adım) |
|-------|------------------|----------------------|
| %20 tampon kuralı | ❌ Unutuldu (21 blok dağıtıldı) | ✅ Ayrı adımda hesaplandı (4 saat) |
| Günlük müsaitlik sınırı | ❌ Pazar'a 3 blok (sınır 2 saat) | ✅ Tüm günler sınır içinde |
| Ağırlıklı dağıtım (50/30/20) | ⚠️ Yaklaşık; hesap görünmüyor | ✅ 9/5/3, yuvarlama kuralıyla, toplam doğrulanmış |
| Hesap görünürlüğü | ❌ Yok — kara kutu | ✅ Her ara sonuç yazılı |
| İç tutarlılık | ❌ Metin "4 blok" / tablo 5 blok | ✅ Tablo ve hesap birbirini tutuyor |
| Doğrulanabilirlik | Elle sayarak, zahmetli | 10 saniyede kontrol edilebilir |
| Hız / kısalık | ✅ Daha kısa, anında sonuç | ⚠️ Daha uzun çıktı |

**Sonuç:** İçerik üretme hızında A önde; **profesyonel doğrulukta** (kurallara uyum + denetlenebilirlik) B açık ara önde.

## "Kontrol Boşluğu" (Control Gap) Analizi

Tek talimatta kontrol, çıktı üretildikten *sonra* bende başlıyor — model süreç boyunca denetimsiz. Sıralı talimatlarda ise kontrol noktaları sürecin *içine* gömülü: her adım hem modelin kendini denetlediği hem de benim denetleyebildiğim bir ara istasyona dönüşüyor. Boşluk tam olarak bu: A'da süreç görünmez olduğu için hata ancak sonuçta (bazen de hiç) yakalanıyor.

## Tartışma Soruları

**1. Karmaşık kısıtlara hatasız uyan prompt hangisiydi?**
Prompt B. Altı kural ölçütünün altısını da sağladı; Prompt A tampon ve günlük sınır kurallarını ihlal etti, ayrıca iç tutarsızlık üretti.

**2. Modelin iç mantığının gerçekten doğru olup olduğunu hangi sürümde denetlemek daha kolaydı?**
Prompt B'de. Ara hesaplar (21 → 17 → 9/5/3) yazılı olduğu için mantığı satır satır izleyebildim. A'da mantık diye denetleyebileceğim bir şey yoktu; sadece sonucun kendisini ters mühendislikle kontrol edebildim.

**3. İki promptu tekrar çalıştırsam hangisi daha tutarlı ve güvenilir sonuç üretir?**
Prompt B. Çünkü karar noktalarını (yuvarlama yönü, tampon sırası, doğrulama) ben sabitledim; modelin "yorum alanı" dar. A'da her çalıştırmada model öncelikleri yeniden kendisi seçiyor — hangi kuralın atlanacağı bile değişebilir.

## Aktivite

> "En büyük fark [**doğrulanabilirlikti**]. Prompt A [**hızlı ama denetlenemeyen bir kara kutu**] gibi hissettirirken, Prompt B [**denetlenebilir ve kurallara tam uyan**] bir çözüm sundu; çünkü yapay zekayı [**her adımın ara sonucunu gösterip bir sonrakine öyle geçmeye**] zorladı."
