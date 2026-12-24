# Görev 2 – Yapay Zekânın Hatalarını Bulma

Kullanılan veri seti: Son rakam aralığı 0–2.

## 1. “Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır.”

**Değerlendirme: Yanlış.**

Açıklama: 16 normal e-posta yanlışlıkla spam olarak işaretlenmiştir. Ayrıca 10 gerçek spam e-posta tespit edilememiştir. Dört sınıflandırma sonucunun toplamı 200 olsa da bu, tüm kararların doğru olduğu anlamına gelmez.

Düzeltme: E-postaların tamamı sınıflandırılmış olabilir; ancak bazı sınıflandırmalar hatalıdır.

## 2. “Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır.”

**Değerlendirme: Yanlış.**

Açıklama: Bu iki olasılık farklı soruları cevaplar.

- Gerçek spamın tespit edilme olasılığı: 30 / 40 = **%75**
- Spam işaretlenen e-postanın gerçekten spam olma olasılığı: 30 / 46 ≈ **%65,22**

Düzeltme: Bu olasılıklar farklı paydalara sahip oldukları için her zaman aynı olmak zorunda değildir.

## 3. “Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz.”

**Değerlendirme: Yanlış.**

Açıklama: Güven skoru kesin doğruluk garantisi değildir. Model yüksek bir skor üretse bile yanlış sınıflandırma yapabilir.

Düzeltme: Yüksek güven skoru modelin ilgili sınıfa yönelik güçlü tahminini gösterir; sonucun kesinlikle doğru olduğunu kanıtlamaz.

## 4. “Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir.”

**Değerlendirme: Yanlış.**

Açıklama: Üniversitenin önemli duyuruları, sınav bilgileri veya öğretim elemanlarından gelen mesajlar yanlışlıkla spam klasörüne gönderilebilir. Bu durum bilgi kaybına ve önemli tarihlerin kaçırılmasına neden olabilir. Bizim veri setimizde 16 normal e-posta yanlış işaretlenmiştir.

Düzeltme: Normal e-postaların yanlışlıkla spam olarak işaretlenmesi önemli bir hatadır ve azaltılmalıdır.

## 5. “Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur.”

**Değerlendirme: Yanlış.**

Açıklama: Yapay zekâ her zaman doğru karar veremez. Özellikle belirsiz veya önemli e-postalarda insan kontrolü gereklidir.

Düzeltme: Yapay zekâ ilk değerlendirmeyi yapabilir; şüpheli durumlar insan kontrolüne yönlendirilmelidir.

## Genel değerlendirme

İncelenen beş ifadenin tamamı yanlıştır. Sistem karar verirken hata yapabildiği için sonuçların kontrol edilmesi, özellikle belirsiz e-postaların insan incelemesine gönderilmesi gerekir.
