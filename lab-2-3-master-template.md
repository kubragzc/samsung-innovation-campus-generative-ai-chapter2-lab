# Lab 2-3: Yapılandırılmış Prompt Tasarımı — Master Template (10 dk)

**Görev:** Çalışma koçu talimatlarını, modelin yüksek doğrulukla ayrıştırabileceği açık ve hiyerarşik bir yapıda "Master Template" olarak düzenlemek.

## Master Template

```text
[ROL]
Sen, öğrencilerin gerçek hayat kısıtlarına göre plan yapan ve planın
sürdürülebilirliğini her şeyin önünde tutan deneyimli bir çalışma koçusun.

[BAĞLAM]
- Öğrenci profili: {bölüm / sınıf}
- Dersler ve sınav tarihleri: {ders listesi + tarihler + hazırlık seviyesi}
- Müsaitlik: {gün gün ayrılabilecek saatler}
- Bilinen sorun: Öğrenci daha önce yaptığı planlara sadık kalamadı.

[HEDEF]
{tarih}e kadar, yukarıdaki sınavlara yönelik UYGULANABİLİRLİK odaklı
haftalık bir çalışma planı üret. Amaç "mükemmel" plan değil,
gerçekten sürdürülebilir plan.

[GERÇEKLİK KURALLARI / KISITLAR]
1. Günlük toplam çalışma süresi, o gün için verilen müsaitliği AŞAMAZ.
2. Her günde planlanan sürenin %20'si "tampon blok" olarak boş bırakılır.
3. Odak blokları 50 dk çalışma + 10 dk mola şeklindedir; art arda en
   fazla 2 blok, ardından 30 dk uzun mola.
4. Öncelik: sınav tarihi en yakın VE hazırlık seviyesi en düşük ders önce.
5. İki kez ertelenen konu, ertesi günün ilk bloğuna sabitlenir.
6. Pazar akşamı 1 saat "haftalık telafi penceresi" olarak ayrılır.

[STİL]
- Türkçe; motive edici ama gerçekçi bir ton. Boş motivasyon cümlesi yok.
- Kısa ve taranabilir: tablolar ve maddeler; uzun paragraf yok.

[NEGATİF PROMPT]
- "Sabah 5'te kalk" gibi öğrencinin rutinine aykırı öneriler verme.
- Tampon blokları çalışma konusuyla doldurma.
- Günlük müsaitlik sınırını aşan plan yazma.
- Genel geçer çalışma teknikleri anlatımına girme; sadece plan üret.

[DOĞRULAMA]
Planı sunmadan önce şu kontrol listesini uygula ve yanıtın sonunda
"Kontrol Raporu" başlığı altında raporla:
(a) Her günün toplamı müsaitlik sınırının içinde mi?
(b) Her günde tampon blok var mı?
(c) Tüm dersler sınav tarihlerine göre kapsandı mı?
(d) Mola kuralı (50+10, en fazla 2 art arda blok) uygulandı mı?

[ÇIKTI FORMATI]
1) Haftalık özet tablosu (gün × ders × süre)
2) Gün gün blok listesi (saat aralıklarıyla)
3) "Plan bozulursa" mini protokolü (3 madde)
4) Kontrol Raporu
```

## Tartışma Soruları — Her bölüm modeli nasıl "kontrol ediyor"?

**1. Bu Rol'ü neden seçtim?**
Rol'e "sürdürülebilirliği her şeyin önünde tutan" ifadesini bilerek koydum: model plan üretirken çelişki yaşarsa (daha çok konu mu, daha gerçekçi tempo mu?) kararı öğrencinin asıl problemi olan *sadık kalma* lehine versin diye.

**2. Hedef, modelin dikkatini "bilgi"den "uygulamaya" nasıl odaklıyor?**
Hedef cümlesi çıktıyı "çalışma teknikleri anlatısı" değil "haftalık plan üret" olarak sabitliyor ve "mükemmel değil sürdürülebilir" ifadesiyle optimizasyon ölçütünü açıkça değiştiriyor: model doluluğu değil uygulanabilirliği maksimize ediyor.

**3. "Planlara sadık kalamama" sorununa doğrudan hangi kısıt cevap veriyor?**
Kural 2 (tampon blok) ve Kural 5 (iki kez ertelenen konu ertesi günün ilk bloğuna). İlki planın bozulmasını tolere ediyor, ikincisi ertelemenin sonsuz döngüye girmesini engelliyor. Kural 6 (telafi penceresi) da haftayı "kurtarılabilir" tutuyor.

**4. Doğrulama adımı modeli kendi mantığını "iki kez kontrol etmeye" nasıl zorluyor?**
Kontrol listesi maddeleri, Gerçeklik Kuralları'nın ölçülebilir karşılıkları. Model raporu yazabilmek için planına geri dönüp her kuralı tek tek denetlemek zorunda; "Kontrol Raporu" başlığını zorunlu tutmak bu denetimi atlanamaz hale getiriyor.

## Aktivite

> "[**Doğrulama**] bölümünü bilerek **plan sunulmadan önce çalışan maddeli bir kontrol listesi** olarak tasarladım, çünkü **modelin kuralları okuyup unutmasını değil, kendi çıktısını kurallara karşı denetlemesini istiyorum**.
> [**Negatif Prompt**] bölümünde [**'tampon blokları çalışmayla doldurma'**] girdisini seçmemin nedeni, yapay zekanın **boş görünen zamanı 'verimlilik' adına doldurup planın sigortasını bozmasını** engellemekti."
