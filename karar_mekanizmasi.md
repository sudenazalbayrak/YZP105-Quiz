# Görev 3 – Karar Mekanizması Tasarlama

Öğretmenin verdiği spam skorları:

| E-posta | A | B | C | D | E | F |
|---|---:|---:|---:|---:|---:|---:|
| Spam skoru | %98 | %85 | %67 | %52 | %29 | %8 |

Bu çalışmada iki farklı karar sistemi tasarlanmıştır. Aralıklar, sistemlerin amaçlarına göre belirlenmiş önerilen eşiklerdir.

## Sistem 1 – Daha fazla spam mesajı engellemek

- **%50–%100:** Spam
- **%30–%49:** İnsan kontrolü
- **%0–%29:** Normal e-posta

Bu sistem daha düşük spam skorlarında da engelleme kararı vererek daha fazla spam yakalamayı amaçlar.

## Sistem 2 – Normal mesajların yanlışlıkla engellenmesini azaltmak

- **%80–%100:** Spam
- **%50–%79:** İnsan kontrolü
- **%0–%49:** Normal e-posta

Bu sistem yalnızca yüksek spam skorlarında doğrudan spam kararı verir. Orta seviyedeki skorları insan kontrolüne gönderir.

## Karşılaştırmalı sonuç tablosu

| E-posta | Spam skoru | Sistem 1 | Sistem 2 |
|---|---:|---|---|
| A | %98 | Spam | Spam |
| B | %85 | Spam | Spam |
| C | %67 | Spam | İnsan kontrolü |
| D | %52 | Spam | İnsan kontrolü |
| E | %29 | Normal | Normal |
| F | %8 | Normal | Normal |

## Tercihim ve gerekçem

Sistem 2'yi tercih ederim. Çünkü normal e-postaların yanlışlıkla engellenmesini azaltmayı hedefler. Özellikle üniversite ortamında önemli duyuruların kaybolmaması gerekir. Kararsız kalınan e-postaların doğrudan spam olarak işaretlenmesi yerine insan kontrolüne gönderilmesi daha güvenli bir yaklaşımdır.

Sistem 1 daha fazla spamı engellemeye odaklanırken normal e-postaları yanlışlıkla engelleme riskini artırabilir. Sistem 2 ise güvenilirlik ve yanlış pozitifleri azaltma açısından daha dengeli bir yaklaşım sunar.
