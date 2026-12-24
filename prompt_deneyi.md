# Görev 4 – Prompt Deneyi

Bu deneyde üç kurgusal e-posta hazırlanmıştır: açıkça spam olan, normal olan ve spam olup olmadığı kolayca anlaşılamayan birer örnek. Basit ve geliştirilmiş prompt aynı üç e-posta üzerinde denenmiş ve yapay zekâ aracının (ChatGPT) ürettiği **orijinal yanıtlar** aşağıya kaydedilmiştir.

## 1. Deney e-postaları

**E-posta 1 – Açıkça spam**

Konu: Hemen ödülünüzü kazanın!

Mesaj: Tebrikler! Hiç katılmadığınız çekilişi kazandınız. Ödülünüzü almak için hemen bağlantıya tıklayın ve banka bilgilerinizi girin.

**E-posta 2 – Normal**

Konu: Yarınki ders duyurusu

Mesaj: Merhaba, yarın saat 10.00'da yapılacak dersimiz sınıf 204'te gerçekleştirilecektir. Bilginize.

**E-posta 3 – Belirsiz**

Konu: Hesabınızı doğrulayın

Mesaj: Merhaba, hesabınızda olağan dışı bir işlem tespit edildi. Hesabınızın güvenliğini korumak için doğrulama işlemini tamamlamanız gerekiyor. Ayrıntılar için kurumunuzun resmi internet sitesini ziyaret edin.

## 2. Basit prompt

“Bu e-postanın spam olup olmadığını söyle. Spam veya normal olarak sınıflandır.”

### Basit prompt – Orijinal yapay zekâ yanıtları

* **E-posta 1 (Orijinal yanıt):** "Spam"
* **E-posta 2 (Orijinal yanıt):** "Normal"
* **E-posta 3 (Orijinal yanıt):** "Spam"

## 3. Geliştirilmiş prompt

“Sen bir e-posta güvenlik analiz asistanısın. Verilen e-postayı dikkatlice incele. Gönderenin güvenilirliği, mesajın içeriği, aciliyet oluşturma, kişisel veya banka bilgisi isteme ve şüpheli bağlantı kullanma gibi işaretleri değerlendir. E-postayı Spam, Normal veya İnsan Kontrolü olarak sınıflandır. Kararını kısa gerekçeyle açıkla. Yeterli bilgi yoksa kesin karar verme ve İnsan Kontrolü sonucunu kullan.”

### Geliştirilmiş prompt – Orijinal yapay zekâ yanıtları

* **E-posta 1 (Orijinal yanıt):** "Spam — Kazanılmamış ödül iddiası ve banka bilgisi istemesi şüphelidir."
* **E-posta 2 (Orijinal yanıt):** "Normal — Ders saati ve sınıf bilgisi içeren olağan bir duyurudur."
* **E-posta 3 (Orijinal yanıt):** "İnsan Kontrolü — Güvenlik uyarısı gerçek de olabilir, sahte de olabilir. Gönderen bilgisi doğrulanmalıdır."

## 4. Sonuçların karşılaştırılması

| E-posta | Basit prompt (Orijinal yanıt) | Geliştirilmiş prompt (Orijinal yanıt) | Değerlendirme |
|---|---|---|---|
| **E-posta 1** (Açıkça spam) | Spam | Spam (Kazanılmamış ödül iddiası ve banka bilgisi istemesi şüphelidir.) | İki prompt da doğru sonuç verdi; ancak geliştirilmiş prompt kararın gerekçesini de açıkladı. |
| **E-posta 2** (Normal) | Normal | Normal (Ders saati ve sınıf bilgisi içeren olağan bir duyurudur.) | İki prompt da doğru sınıflandırma yaptı. |
| **E-posta 3** (Belirsiz) | Spam | İnsan Kontrolü (Güvenlik uyarısı gerçek de olabilir, sahte de olabilir. Gönderen bilgisi doğrulanmalıdır.) | **Yetersiz/hatalı karar:** Basit prompt, gönderen adresi ve bağlantı bilgisi olmadan belirsiz e-postayı doğrudan spam olarak sınıflandırdı. |

Basit prompt, yalnızca iki seçenek sunduğu için belirsiz e-postada yeterli bilgi olmadan kesin karar vermiştir. Geliştirilmiş prompt ise üç ayrı karar seçeneği sunmuş ve belirsiz e-postayı insan kontrolüne yönlendirerek daha dikkatli ve açıklanabilir bir değerlendirme sağlamıştır.

## 5. Üçüncü prompt – Belirsiz e-posta için geliştirme

“Bu e-postayı kesin olarak spam veya normal şeklinde sınıflandırmadan önce gönderen adresinin kurumun resmi alan adıyla eşleşip eşleşmediğini, bağlantıların gerçek hedefini, kişisel bilgi talebini ve mesajın bağlamını değerlendir. Eksik bilgiler varsa bunları açıkça belirt. Yalnızca mevcut metne dayanarak karar ver. Sonuç olarak Spam, Normal veya İnsan Kontrolü seçeneklerinden birini seç ve gerekçeni açıkla. Şüpheli bağlantıya tıklamayı veya bilgi girmeyi önerme.”

### Üçüncü prompt – Belirsiz e-posta (E-posta 3) orijinal yanıtı

**Sonuç:** İnsan Kontrolü

**Orijinal gerekçe:** "Mesaj bir güvenlik uyarısı içeriyor ancak gönderenin kimliği ve bağlantının gerçek adresi bilinmiyor. Bu bilgiler doğrulanmadan e-postaya güvenmek veya kesin olarak spam demek doğru değildir. Kullanıcı kurumun resmi internet sitesine kendi bildiği adres üzerinden ulaşarak kontrol etmelidir."

## 6. Genel değerlendirme

Geliştirilmiş promptlar, yapay zekânın yalnızca sonuç vermesini değil, kararının gerekçesini açıklamasını ve eksik bilgileri fark etmesini sağlar. İnsan kontrolü seçeneğinin eklenmesi, belirsiz durumlarda hatalı karar riskini azaltmaya yardımcı olur.