# Whisp görsel kullanım rehberi

[English](en.md) · **Türkçe** · [Español](es.md) · [Deutsch](de.md)

[← Ana sayfaya dön](../README.tr.md) · **[PDF olarak indir](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-tr.pdf)** · Whisp 0.3.0

Bir müşteri portalının deneme sürecini konu alan bu örnek toplantıyı sekiz adımda takip et.

> Toplantı, model yanıtları ve donanım değerleri örnektir. Arayüz dilinden bağımsız olarak önerilerde Türkçe açıklama ve İngilizce ifade, özette ise Türkçe metin göreceksin.

Başlamadan önce katılımcılardan izin al. **Sistem sesi** karşı tarafın yanı sıra diğer uygulamaların seslerini de alabilir.

## 1. Arayüz dilini seç

Whisp’i ilk açtığında **Türkçe** seçeneğini işaretle. **İleri** ile dokuz adımlık turda paneli kayıt başlatmadan keşfedebilir veya **Atla** ile doğrudan panele geçebilirsin.

<img src="../media/tr/01-tour.png" width="624" alt="Tanıtım turunun ilk adımında dil seçimi ve ayarları gösteren dişli simgesi.">

Turu yeniden açmak için sol üstteki **W** logosuna tıkla. Toplantıda konuşulan dili **Ayarlar → Ses → Konuşma dili** bölümünden ayrıca seçebilirsin.

## 2. Ses modelini indir

**Ayarlar → Modeller → Whisper modelleri → Göz at** yolunu izle. **Small** modelinin **Çok dilli** sürümünü seçip **İndir ve kullan** düğmesine bas. Whisp dosyayı doğrular ve modeli etkinleştirir.

<img src="../media/tr/02-whisper.png" width="616" alt="Whisper kütüphanesinde çok dilli Small seçili. İndir ve kullan düğmesi ile etkin model listesi görünüyor.">

İlk indirme için internet gerekir. Döküm geriden geliyorsa **Etkin model** listesinden yüklü, daha küçük bir modele geçebilirsin. Dosyayı elle içe aktarman gerekmez.

## 3. Önerileri hangi asistan versin?

Yerel kullanım için önce Ollama’yı kurup bir sohbet modeli indir. **Ayarlar → Modeller** altında **Ollama**’yı aç. İndirdiğin modeli seç ve **Modeli seç** düğmesiyle kaydet.

<img src="../media/tr/03-assistant.png" width="480" alt="Ollama seçili asistan ayarlarında hızlı ve akıllı model alanları ile Modeli seç düğmesi.">

Whisper sesi yazıya çevirir. Önerileri ve özetleri seçtiğin asistan hazırlar. Varsayılan **Codex CLI**’dır. **Claude Code** (CLI) veya bir **API** de seçebilirsin.

## 4. Kimin konuştuğunu takip et

**Ayarlar → Ses** altında **Konuşmacı ayrımı · pyannote** seçeneğini aç. Bu örnekte yalnızca **Sistem sesi** işaretli. Böylece toplantının diğer ucundaki konuşmacılar ayrı numaralarla görünür.

<img src="../media/tr/04-audio.png" width="452" alt="Canlı döküm seçeneklerinde otomatik performans ve yalnızca sistem sesi için konuşmacı ayrımı açık.">

Canlı dökümde bir numaraya tıklayıp isim verebilirsin. Aynı mikrofonu birkaç kişi kullanıyorsa **Mikrofon** seçeneğini de işaretle. **Otomatik** mod işlem yüküne uyum sağlar.

## 5. Toplantı gündemini ekle

Katılımcılardan izin al. Ana panelde **Sistem sesi** açıkken **Başlat**’a bas. **Not dosyası ekle** ile [pilot.md](pilot.md) dosyasını seç. **Etkinleştir** ve ardından **Bu toplantı için aç** ile önerilere izin ver.

<img src="../media/tr/05-brief.png" width="624" alt="Müşteri portalı toplantısına pilot.md eklenmiş. Öneriler için bu toplantıya özel onay isteniyor.">

Her öneri isteğinde seçtiğin asistan dosyanın tamamını alır. En fazla 32 KB boyutunda, UTF-8 kodlu bir Markdown dosyası kullan. Toplantı bitince ek otomatik olarak kaldırılır.

## 6. Söz almadan önce fikir al

Ekip portalı önce 20 müşteriye açmayı konuşuyor. **AI önerileri** bölümünde Whisp, pazartesi destek taleplerini birlikte incelemeyi öneriyor. İngilizce cümleyi kendi sözlerine uyarlayabilirsin.

<img src="../media/tr/06-live.png" width="624" alt="İki konuşmacının ve senin yer aldığın dökümün altında İngilizce bir soru ile Türkçe açıklaması.">

Farklı bir fikir için **Yeni öneri**’ye bas. Gündem eklediysen ilk konuşmadan önce de öneri alabilirsin. Whisp öneriyi toplantıya sesli olarak iletmez.

## 7. Kararları özetle

**Bitir**’e bas, ardından Whisp’i kapatmadan **Özet**’i seç. Örnekte cuma günü 20 müşteriye davet gönderilecek. Pazartesi destek taleplerini inceleyip sonuçları ekiple paylaşmayı sen üstlendin.

<img src="../media/tr/07-summary.png" width="624" alt="Sohbette cuma günkü davet kararını ve pazartesi yapılacak işi gösteren Türkçe özet.">

Türkçe özet sohbet geçmişinde kalır. Aynı sohbette “Hangi işlerin henüz bir sorumlusu yok?” diye sorabilirsin.

## 8. Kararın geçtiği cümleyi bul

Saat simgesinden **Toplantılar**’ı aç. Müşteri portalı toplantısını seçip dökümde **Friday** ara. İki sonuçtan ilki öneri, ikincisi karar. İlgili satırı **Sohbete ekle** ile alıntılayabilirsin.

<img src="../media/tr/08-archive.png" width="900" alt="Arşivde Friday sözcüğünün geçtiği iki satır vurgulanmış. Sohbete ekle ve Dışa aktar işlemleri görünüyor.">

Alıntıyı göndermeden önce kontrol et. Soruyu gönderdiğinde alıntı da asistana gider. **Dışa aktar** ile dökümün tamamını .txt dosyası olarak kaydedebilirsin.

## Sık sorulan sorular

### Toplantı geçmişi nerede tutuluyor?

Whisp son 50 toplantının zaman damgalı metin dökümünü bilgisayarındaki şifresiz whisp-local.sqlite3 veritabanında saklar. Sohbet geçmişi ayrı tutulur. Toplantı arşivinde ses kaydı bulunmaz.

### Toplantı bitince otomatik not alabilir miyim?

**Ayarlar → Modeller → Toplantı notlarını otomatik oluştur** seçeneğini aç. En az dört konuşma parçası olan bir toplantının sonunda asistan kararları, görevleri ve takip adımlarını İngilizce hazırlar. Bu özellik başlangıçta kapalıdır.

### Eski bir toplantıyı nasıl özetlerim?

**Özet** düğmesi devam eden veya aynı oturumda az önce bitirdiğin toplantıyı kullanır. Daha eskisi için arşivde **Dışa aktar**’ı seç. Metin dosyasının içeriğini sohbete yapıştırıp özet iste. Uzun dökümleri parçalara bölebilirsin.

### Asistan hangi verileri alıyor?

Whisper sesi cihazında işler. Modelleri indirdikten sonra yerel bir Ollama modeliyle çevrimdışı çalışabilirsin. Çevrimiçi asistanlar kullandığın özelliğe göre konuşma metni, not dosyası veya ekran görüntüsü alabilir. Özet ve otomatik notlar için dökümün tamamı gönderilebilir. Sistem sesi diğer uygulamaları da kapsayabilir. Kayıt ve paylaşım için önceden izin al.

### macOS izinlerini nasıl kontrol ederim?

Whisp’i Uygulamalar’a taşıyıp oradan aç. Mikrofon ve ekran kaydı izinlerini verdikten sonra Whisp’e geri dön. İzin hâlâ eksik görünüyorsa **Finder’da göster** ile çalışan kopyayı bul ve Sistem Ayarları’nda aynı kopyaya izin verdiğinden emin ol.

### Dinlemeyi nasıl durdururum?

Son sözlerin de işlenmesi için önce **Bitir**’e bas. **Gizle** dinlemeyi sürdürür. Uygulamadan çıkmak için sağ üstteki **×** düğmesini veya **…** menüsündeki **Whisp’ten çık** seçeneğini kullan.

---

[← Ana sayfaya dön](../README.tr.md) · [PDF olarak indir](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-tr.pdf)
