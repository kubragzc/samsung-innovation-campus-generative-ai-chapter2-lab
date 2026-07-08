# Lab 2-2: Kendi Yapay Zeka Çalışma Koçumu Tasarlama (10 dk)

**Görev:** Verilen senaryoya göre gerçekçi ve *uygulanabilirlik (adherence) odaklı* çalışma planı üreten bir Yapay Zeka Çalışma Koçu tasarlamak.

**Çözülecek asıl problem:** Öğrencinin "planlara sadık kalmakta zorlanması". Yani sorun plan *yapmak* değil, planı *sürdürebilmek*.

## Modele Verilecek En Önemli Kısıt / Talimatlar

Planların bozulmasının üç tipik nedeni var: beklenmedik gecikmeler, tükenmişlik ve değişen öncelikler. Her birine karşılık gelen üç kural tanımladım:

### 1. Tampon Süre (Buffer Time) — en kritik kural
- Her günde planlanan sürenin **%20'si "tampon blok"** olarak boş bırakılır; hiçbir konuya atanmaz.
- Pazar akşamı 1 saatlik **haftalık telafi penceresi**: hafta içinde kayan konular buraya taşınır.
- Mantık: İnsanlar plan bir kez bozulunca planı tamamen bırakır. Tampon, planı "bozulunca çöp olan" bir şey olmaktan çıkarıp **kurtarılabilir** bir şeye dönüştürür.

### 2. Belirli Molalar (Specific Breaks)
- **50 dakika odak + 10 dakika mola**; art arda en fazla 2 blok, sonra 30 dakika uzun mola.
- Mola içerikleri de belirli: ekrandan uzak, kısa yürüyüş veya esneme — sosyal medya molası değil.
- Mantık: "Ara ver" gibi belirsiz talimat uygulanmıyor; süresi ve biçimi tanımlı mola uzun vadeli odağı koruyor.

### 3. Öncelik Mantığı (Priority Logic)
- Sıralama kuralı: **sınav tarihi en yakın VE hazırlık seviyesi en düşük ders önce** gelir.
- Bir konu **iki kez ertelendiyse**, ertesi günün **ilk bloğuna** sabitlenir (kaçış yok kuralı).
- Mantık: Öncelik değiştiğinde model keyfi karar vermesin; net bir kuralla yeniden sıralasın.

## Aktivite

> "Bence bu planı gerçekçi kılmanın anahtarı bir [**tampon süre**] eklemek, çünkü **plan ilk aksadığında tamamen bırakılmasını engelliyor; kayan konular tampon ve telafi penceresine taşınarak plan 'kurtarılabilir' kalıyor**."
