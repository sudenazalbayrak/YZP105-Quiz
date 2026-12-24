# Görev 1 – Veri Analizi ve Olasılık

## 1. Kullanılan veri seti

Öğrenci numarasının son rakam aralığı **0–2** olan veri seti kullanılmıştır.

- Toplam e-posta: 200
- Gerçek spam e-posta: 40
- Spam olarak işaretlenen e-posta: 46
- Tespit edilemeyen gerçek spam: 10

## 2. Sınıflandırma sayılarının hesaplanması

**Doğru tespit edilen spam:**

Gerçek spam sayısından tespit edilemeyen spam sayısı çıkarılır.

40 − 10 = **30**

**Yanlışlıkla spam olarak işaretlenen normal e-posta:**

Spam olarak işaretlenen toplam e-posta sayısından doğru tespit edilen spam sayısı çıkarılır.

46 − 30 = **16**

**Doğru sınıflandırılan normal e-posta:**

Önce normal e-posta sayısı bulunur: 200 − 40 = 160.

Daha sonra yanlışlıkla spam işaretlenenler çıkarılır:

160 − 16 = **144**

## 3. Dört sınıflandırma sonucu

| Sonuç | E-posta sayısı |
|---|---:|
| Doğru tespit edilen spam | 30 |
| Yanlışlıkla spam işaretlenen normal e-posta | 16 |
| Doğru sınıflandırılan normal e-posta | 144 |
| Tespit edilemeyen gerçek spam | 10 |
| **Toplam** | **200** |

Kontrol: 30 + 16 + 144 + 10 = 200.

## 4. Olasılık hesaplamaları

Olasılık formülü:

**Olasılık = İstenen durum sayısı / İlgili toplam durum sayısı**

### A. Bir e-postanın gerçekten spam olma olasılığı

40 / 200 = 0,20 = **%20**

Yorum: Rastgele seçilen bir e-postanın gerçekten spam olma olasılığı %20'dir.

### B. Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı

30 / 40 = 0,75 = **%75**

Yorum: Gerçek spam e-postaların %75'i sistem tarafından tespit edilmiştir.

### C. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

30 / 46 ≈ 0,6522 = **%65,22**

Yorum: Sistem bir e-postayı spam olarak işaretlediğinde, bu e-postanın gerçekten spam olma olasılığı yaklaşık %65,22'dir.

### D. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

Normal e-posta sayısı: 200 − 40 = 160.

16 / 160 = 0,10 = **%10**

Yorum: Normal e-postaların %10'u yanlışlıkla spam olarak işaretlenmiştir.

## 5. Genel sonuç

Sistem gerçek spamların %75'ini yakalamıştır. Bununla birlikte 10 gerçek spamı kaçırmış ve 16 normal e-postayı yanlışlıkla spam olarak işaretlemiştir. Bu nedenle sistemin kararları tamamen hatasız değildir.
