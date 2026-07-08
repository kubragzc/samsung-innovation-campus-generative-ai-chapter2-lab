# Lab 2-1: Adım Adım Prompt Öğeleri Pratiği (10 dk)

**Görev:** Belirsiz bir isteği, öğeleri tek tek ekleyerek yüksek kaliteli ve uygulanabilir bir yanıta dönüştüren "Profesyonel Sağlık Koçu" promptu kurmak.

Her adımda önceki prompta **tek bir öğe** eklendi ve çıktıdaki değişim gözlemlendi.

## Adımlar

### Adım 0 — Temel (belirsiz istek)
> Sağlıklı olmak istiyorum, ne yapmalıyım?

**Gözlem:** Model herkes için geçerli, genel bir liste verdi (su iç, spor yap, düzenli uyu). Kişiselleştirme ve uygulanabilir bir plan yok.

### Adım 1 — + ROL
> **Sen 10 yıllık deneyime sahip profesyonel bir sağlık ve wellness koçusun.**

**Gözlem:** Dil profesyonelleşti, yanıt koç üslubuna geçti; ama içerik hâlâ genel tavsiye düzeyinde.

### Adım 2 — + BAĞLAM
> **Ben 24 yaşında, günde 9 saat masa başında çalışan bir makine mühendisiyim; düzenli spor geçmişim yok ve akşamları yaklaşık 1 saat boş vaktim var.**

**Gözlem:** En büyük kalite sıçraması burada oldu. Öneriler masa başı çalışana özel hale geldi (duruş molaları, akşam rutini, başlangıç seviyesi egzersizler).

### Adım 3 — + HEDEF / GÖREV
> **Bana kademeli olarak zorlaşan 4 haftalık bir başlangıç planı hazırla.**

**Gözlem:** Yanıt "tavsiye listesi" olmaktan çıkıp somut, takip edilebilir bir plana dönüştü.

### Adım 4 — + KISITLAR
> **Günde en fazla 30 dakika ayırabilirim, evde spor ekipmanım yok ve kahve içmeye devam etmek istiyorum.**

**Gözlem:** Plan gerçekçileşti: ekipmansız egzersizler, 30 dakikaya sığan bloklar; kahveyi yasaklamak yerine zamanlamasını öneren esnek yaklaşım.

### Adım 5 — + STİL / FORMAT
> **Planı hafta hafta tablo halinde ver, her haftanın sonuna tek cümlelik bir motivasyon notu ekle ve teknik jargon kullanma.**

**Gözlem:** İçerik aynı kalsa da okunabilirlik ve takip kolaylığı belirgin arttı; tablo formatı planı "kullanılabilir" yaptı.

### Adım 6 — + DOĞRULAMA / NEGATİF PROMPT
> **Tıbbi teşhis veya tedavi önerisi verme. Planı bitirince tüm günlerin 30 dakikayı aşmadığını kontrol ettiğini tek satırla belirt.**

**Gözlem:** Model güvenlik sınırına uydu ve sonunda öz denetim satırı ekledi; kısıt ihlali kalmadı.

## Nihai Prompt (birleşik)

```text
Sen 10 yıllık deneyime sahip profesyonel bir sağlık ve wellness koçusun.
Ben 24 yaşında, günde 9 saat masa başında çalışan bir makine mühendisiyim;
düzenli spor geçmişim yok ve akşamları yaklaşık 1 saat boş vaktim var.
Bana kademeli olarak zorlaşan 4 haftalık bir başlangıç planı hazırla.
Kısıtlar: günde en fazla 30 dakika ayırabilirim, evde spor ekipmanım yok
ve kahve içmeye devam etmek istiyorum.
Planı hafta hafta tablo halinde ver, her haftanın sonuna tek cümlelik bir
motivasyon notu ekle ve teknik jargon kullanma.
Tıbbi teşhis veya tedavi önerisi verme. Planı bitirince tüm günlerin
30 dakikayı aşmadığını kontrol ettiğini tek satırla belirt.
```

## Tartışma Soruları

**1. Kalite en çok hangi adımda değişti? Neden?**
Adım 2'de (Bağlam). Rol eklemek üslubu değiştirdi ama içerik ancak model *bana dair* bilgi alınca değişti: genel tavsiyeden kişiye özel plana geçiş bu adımda oldu.

**2. Günlük işler için en vazgeçilmez iki öğe hangisi?**
**Bağlam** ve **Kısıtlar**. Bağlam yanıtı bana özgü yapıyor; kısıtlar ise yanıtı gerçek hayatımda uygulanabilir yapıyor. Bu ikisi olmadan format ve rol yalnızca ambalaj.

**3. Yapay zeka hayal kırıklığı yaratan bir yanıt verirse önce hangi öğeyi ayarlarım?**
Kısıtları. Deneyimim şu: kötü yanıtların çoğu modelin bilmediği kısıtlardan kaynaklanıyor; kısıtı açıkça yazmak, aynı promptu tekrar denemekten daha çok kazandırıyor.

## Aktivite

> "En büyük 'kalite sıçramasını' Adım [**2**]'de hissettim, çünkü **bağlam eklenince model genel geçer tavsiye vermeyi bırakıp bana özel bir plan kurmaya başladı**. En sık kullanacağım öğe [**Kısıtlar**], çünkü **yanıtı gerçek hayatımda uygulanabilir kılan şey, modelin sınırlarımı bilmesi**."
