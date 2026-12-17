# Yapay Zekâ Çıktılarının Karşılaştırılması ve Doğrulanması

## 1. İlk Prompt vs. İyileştirilmiş Prompt Karşılaştırması (Prompt 1)

| Kriter | İlk Prompt Çıktısı | İyileştirilmiş Prompt Çıktısı |
| :--- | :--- | :--- |
| **Kişiselleştirme** | Genel geçer ("Matematik çalış, Tarih tekrarla") öneriler sundu. | Doğrudan Robotik ve Yapay Zeka derslerimi (Python, MySQL, YZ, CAD) ve KYK yurt saatlerimi kullandı. |
| **Uygulanabilirlik** | Günlük saat sınırı olmadığı için aşırı yoğun ve gerçekçi olmayan bir program verdi. | 19:00–23:00 ve günde en fazla 2 ders kısıtına sadık kaldı. |
| **Biçim ve Okunabilirlik** | Uzun paragraflar hâlinde düz metin üretti. | Tablo formatında, taranabilir ve doğrudan takip edilebilir bir plan sundu. |
| **Detay Seviyesi** | "Kod çalış" gibi soyut ifadeler içerdi. | "MySQL'de JOIN sorguları ve phpMyAdmin pratiği" gibi somut görevler verdi. |

## 2. Araç Karşılaştırması: Gemini vs. ChatGPT (Aynı İyileştirilmiş Prompt 1)

| Karşılaştırma Kriteri | Google Gemini | OpenAI ChatGPT |
| :--- | :--- | :--- |
| **Tablo ve Görsel Düzen** | Hafta içi ve hafta sonu bloklarını net ayıran, molaları açıkça gösteren bir tablo üretti. | Düzenli bir tablo sundu; ek olarak saatlerin altına kısa çalışma ipuçları ekledi. |
| **Kısıtlara Uyum** | "Günde en fazla 2 ders" ve "19:00-23:00" kurallarına tam uydu. | *(Buraya kendi test sonucunu yaz: örn. "Tam uydu" veya "Cumartesi gününe 3 ders koyarak kısıtı 1 kez aştı")* |
| **Teknik Derinlik** | Python ve MySQL için uygulama odaklı görevler önerdi. | Teorik tekrarlara biraz daha fazla ağırlık verdi. |
| **Türkçe Anlatım Doğallığı** | Akıcı, motive edici ve sade bir dil kullandı. | Resmi ve yapılandırılmış bir dil kullandı. |

## 3. Bilginin Doğrulanması (Fact-Checking)
- **Tarih ve Süre Kontrolü:** Araçların önerdiği 1 haftalık çalışma saatleri toplandı; hafta içi 4 saat x 5 gün = 20 saat, hafta sonu 6 saat x 2 gün = 12 saat olmak üzere toplam 32 saatlik planın gerçekte uygulanabilir olduğu doğrulandı.
- **Teknik Terim Kontrolü:** Prompt 2 ve Prompt 5'te üretilen Python ve MySQL kavramları (döngüler, sözlükler, `JOIN` sorguları) ile Yapay Zekâ ders notlarım (Google Classroom / RYP331 materyalleri) karşılaştırılarak müfredat dışı konular elendi.
- **Pedagojik Kontrol:** Önerilen 50/10 ve 25/5 Pomodoro tekniklerinin kodlama ve okuma derslerine uygunluğu kendi çalışma deneyimimle test edildi.
