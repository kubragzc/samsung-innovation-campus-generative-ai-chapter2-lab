# Samsung Innovation Campus — Generative AI / Chapter 2 Lab Ödevleri

Bu depo, Chapter 2 (Prompt Engineering Basics) lab ödevlerinin çözümlerini içerir.

## [Lab2] Designing Specific Tasks with Structured Prompts — Practice

Amaç: prompt öğelerini sistematik biçimde bir araya getirerek prompt mühendisliği döngüsünü (tasarla → çalıştır → değerlendir → iyileştir) uçtan uca deneyimlemek.

| Lab | Konu | Dosya |
|-----|------|-------|
| 2-1 | Adım Adım Prompt Öğeleri Pratiği (Sağlık Koçu) | [lab-2-1-prompt-ogeleri.md](lab-2-1-prompt-ogeleri.md) |
| 2-2 | Kendi Yapay Zeka Çalışma Koçumu Tasarlama | [lab-2-2-calisma-kocu.md](lab-2-2-calisma-kocu.md) |
| 2-3 | Yapılandırılmış Prompt Tasarımı (Master Template) | [lab-2-3-master-template.md](lab-2-3-master-template.md) |
| 2-4 | Model Çalıştırma ve İlk Sonuç Kontrolü | [lab-2-4-calistirma-ve-kontrol.md](lab-2-4-calistirma-ve-kontrol.md) |
| 2-5 | Prompt'un İlk Ayarı ve Yeniden Çalıştırma | [lab-2-5-iyilestirme.md](lab-2-5-iyilestirme.md) |

## [Lab4] General Prompt vs. Step-by-Step Instructions — A/B Comparison Lab

Amaç: aynı çok aşamalı görevi "genel prompt" (A) ve "adım adım talimatlar" (B) ile çözerek mantıksal sıralamanın çıktı kalitesine etkisini deneyimlemek.

| Lab | Konu | Dosya |
|-----|------|-------|
| 4-1 | Görevi ve Senaryoyu Anlama | [lab-4-1-senaryo-analizi.md](lab-4-1-senaryo-analizi.md) |
| 4-2 | Prompt A'yı Tasarlama ve Çalıştırma (Genel) | [lab-4-2-prompt-a.md](lab-4-2-prompt-a.md) |
| 4-3 | Prompt B'yi Tasarlama ve Çalıştırma (Adım Adım) | [lab-4-3-prompt-b.md](lab-4-3-prompt-b.md) |
| 4-4 | Sonuçları Karşılaştırma ve Özetleme | [lab-4-4-karsilastirma.md](lab-4-4-karsilastirma.md) |
| 4-5 | A/B Kullanım Kriterleri ve Kendi Kuralım | [lab-4-5-kullanim-kurali.md](lab-4-5-kullanim-kurali.md) |

## Kullanılan Araç

Lab 2-4 ve 2-5'teki model çıktıları **Claude (Anthropic)** ile üretilmiştir.

## Öğrenilen Ana Fikir

İyi bir prompt tek seferde yazılmaz; **Rol → Bağlam → Hedef → Kısıtlar → Stil → Negatif Prompt → Doğrulama** öğeleri katman katman eklenir ve çıktı, tanımlanan "gerçeklik kurallarına" göre denetlenip prompt iyileştirilir.
