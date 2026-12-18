# Whisp görsel kullanım rehberi

[English](en.md) · **Türkçe** · [Español](es.md) · [Deutsch](de.md) · [Français](fr.md)

[← Ana sayfaya dön](../README.tr.md) · **[PDF olarak indir](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-tr.pdf)** · Whisp 0.3.0

Bir müşteri portalının deneme sürecini konu alan bu örnek toplantıyı on adımda takip et.

> Toplantı, asistan yanıtları ve donanım değerleri örnektir. Bu görüşmede ekip İngilizce konuşuyor. Çeviri dili Türkçe, AI yanıt dili Otomatik seçili.

Başlamadan önce katılımcılardan izin al. **Sistem sesi** karşı tarafın yanı sıra diğer uygulamaların seslerini de alabilir.

## 1. Arayüz dilini seç

Whisp’i ilk açtığında **Türkçe** seçeneğini işaretle. **İleri** ile dokuz adımlık turda paneli kayıt başlatmadan keşfedebilir veya **Atla** ile doğrudan panele geçebilirsin.

<img src="../media/tr/01-tour.png" width="624" alt="Tanıtım turunun ilk adımında dil seçimi ve ayarları gösteren dişli simgesi.">

Turu yeniden açmak için sol üstteki **W** logosuna tıkla. Daha sonra arayüz dilini **Ayarlar → Uygulama dili** bölümünden değiştirebilirsin.

## 2. Ses modelini indir

**Ayarlar → Modeller → Whisper modelleri → Göz at** yolunu izle. **Small** modelinin **Çok dilli** sürümünü seçip **İndir ve kullan** düğmesine bas. Whisp dosyayı doğrular ve modeli etkinleştirir.

<img src="../media/tr/02-whisper.png" width="616" alt="Whisper kütüphanesinde çok dilli Small seçili. İndir ve kullan düğmesi ile etkin model listesi görünüyor.">

Çok dilli modeller konuşulan dili otomatik algılar. Adı .en ile bitenler yalnızca İngilizceyi tanır. **Etkin model** listesinden indirdiğin modellere geçebilirsin.

## 3. Önerileri hangi asistan versin?

Yerel kullanım için önce Ollama’yı kurup bir sohbet modeli indir. **Ayarlar → Modeller** altında **Ollama**’yı aç. İndirdiğin modeli seç ve **Modeli seç** düğmesiyle kaydet.

<img src="../media/tr/03-assistant.png" width="480" alt="Ollama seçili asistan ayarlarında hızlı ve akıllı model alanları ile Modeli seç düğmesi.">

Whisper sesi yazıya çevirir. Önerileri ve özetleri seçtiğin asistan hazırlar. Varsayılan **Codex CLI**’dır. **Claude Code** (CLI) veya bir **API** de seçebilirsin.

## 4. Çeviri ve yanıt dillerini seç

**Ayarlar → Ses → Diller** bölümünde **Çeviri dili** için **Türkçe**, **AI yanıt dili** için **Otomatik** seçip **Bitti**’ye bas. Çeviriyi toplantı sırasında ayrıca açacaksın.

<img src="../media/tr/04-languages.png" width="480" alt="Diller sekmesinde çeviri dili Türkçe, AI yanıt dili Otomatik ve sistem sesi açık.">

İki listede de 100 dil var. Örneğin yanıt dilini İngilizce seçersen çeviriler Türkçe kalır, öneriler ve özetler İngilizce gelir.

## 5. Kimin konuştuğunu takip et

**Ayarlar → Ses → Döküm** altında **Konuşmacı ayrımı · pyannote** seçeneğini aç. Bu örnekte yalnızca **Sistem sesi** işaretli. Böylece toplantının diğer ucundaki konuşmacılar ayrı numaralarla görünür.

<img src="../media/tr/04-audio.png" width="480" alt="Döküm sekmesinde çok dilli Small modeli ve yalnızca sistem sesi için etkinleştirilmiş konuşmacı ayrımı.">

Canlı dökümde bir numaraya tıklayıp isim verebilirsin. Aynı mikrofonu birkaç kişi kullanıyorsa **Mikrofon** seçeneğini de işaretle.

## 6. Toplantı gündemini ekle

Katılımcılardan izin al. Ana panelde **Sistem sesi** açıkken **Başlat**’a bas. **Not dosyası ekle** ile [pilot.md](pilot.md) dosyasını seç. **Etkinleştir** ve ardından **Bu toplantı için aç** ile önerilere izin ver.

<img src="../media/tr/05-brief.png" width="624" alt="Müşteri portalı toplantısına pilot.md eklenmiş. Öneriler için bu toplantıya özel onay isteniyor.">

Her öneri isteğinde seçtiğin asistan dosyanın tamamını alır. En fazla 32 KB boyutunda, UTF-8 kodlu bir Markdown dosyası kullan. Toplantı bitince ek otomatik olarak kaldırılır.

## 7. Canlı çeviriyi aç

Panelde **Çeviri**’ye tıkla. Hedef dili ve asistanı kontrol et. **Bu toplantı için aç** ile onayla. Whisp yalnızca bundan sonra kesinleşen yeni satırları çeviri için asistana gönderir.

<img src="../media/tr/05-consent.png" width="624" alt="Canlı çeviri için Ollama, Türkçe hedef dili ve toplantıya özel onay düğmesi.">

Çeviri izni önerilerden bağımsızdır. **Çeviri**’ye yeniden basarsan çeviriler silinir. Özgün döküm devam eder.

## 8. Söz almadan önce fikir al

İngilizce konuşmaların altında Türkçe çevirilerini takip et. **AI önerileri** bölümünde Whisp, pazartesi destek taleplerini birlikte incelemeyi öneriyor. İngilizce soruyu kendi sözlerine uyarlayabilirsin.

<img src="../media/tr/06-live.png" width="624" alt="İngilizce döküm, her satırın Türkçe çevirisi ve pazartesi günü için önerilen İngilizce soru.">

Farklı bir fikir için **Yeni öneri**’ye bas. Gündem eklediysen ilk konuşmadan önce de öneri alabilirsin. Whisp öneriyi toplantıya sesli olarak iletmez.

## 9. Kararları özetle

**Bitir**’e bas, ardından Whisp’i kapatmadan **Özet**’i seç. Örnekte cuma günü 20 müşteriye davet gönderilecek. Pazartesi destek taleplerini inceleyip sonuçları ekiple paylaşmayı sen üstlendin.

<img src="../media/tr/07-summary.png" width="624" alt="Sohbette cuma günkü davet kararını ve pazartesi yapılacak işi gösteren Türkçe özet.">

**AI yanıt dili** otomatikken özet Türkçe gelir. Özet sohbet geçmişinde kalır. Aynı sohbette “Hangi işlerin sorumlusu henüz belli değil?” diye sorabilirsin.

## 10. Kararın geçtiği cümleyi bul

Saat simgesinden **Toplantılar**’ı aç. Müşteri portalı toplantısını seçip dökümde **Friday** ara. İki sonuçtan ilki öneri, ikincisi karar. İlgili satırı **Sohbete ekle** ile alıntılayabilirsin.

<img src="../media/tr/08-archive.png" width="900" alt="Arşivde Friday sözcüğünün geçtiği iki satır vurgulanmış. Sohbete ekle ve Dışa aktar işlemleri görünüyor.">

Soruyu gönderdiğinde alıntı da asistana gider. **Dışa aktar** ile özgün dökümü .txt dosyasına kaydedebilirsin. Canlı çeviriler bu dosyada yer almaz.

## Diğer ses ayarları

### Döküm geriden geliyorsa

**Ayarlar → Ses → Performans** bölümünde **Otomatik** modu seç. Yük arttığında Whisp önce önizlemeleri, ardından konuşmacı analizini azaltır. İstersen **Gerekirse daha küçük modele geç** seçeneğini açabilirsin.

<img src="../media/tr/performance.png" width="480" alt="Performans sekmesinde otomatik mod, önizleme ve CPU ayarları.">

### Slaytları takip etmek istersen

**Ayarlar → Ses → Slaytlar** altında **Slaytları takip et** seçeneği bulunur. Açarsan değişen ekran görüntüleri ve son konuşma metni asistana gider. İzin almadan açma.

<img src="../media/tr/slides.png" width="480" alt="Slaytlar sekmesinde ekran takibi kapalı ve kontrol aralığı 3000 milisaniye.">

## Sık sorulan sorular

### Toplantı geçmişi nerede tutuluyor?

Whisp son 50 toplantının zaman damgalı metin dökümünü bilgisayarındaki şifresiz whisp-local.sqlite3 veritabanında saklar. Sohbet geçmişi ayrı tutulur. Toplantı arşivinde ses kaydı bulunmaz.

### Toplantı bitince otomatik not alabilir miyim?

**Ayarlar → Modeller → Toplantı notlarını otomatik oluştur** seçeneğini aç. En az dört konuşma parçası olan bir toplantının sonunda asistan kararları, görevleri ve takip adımlarını hazırlar. Yanıt dili **Otomatik** ise bu notlar İngilizce gelir. Belirli bir dil seçersen notlar ve özetler o dilde hazırlanır.

### Eski bir toplantıyı nasıl özetlerim?

**Özet** düğmesi devam eden veya aynı oturumda az önce bitirdiğin toplantıyı kullanır. Daha eskisi için arşivde **Dışa aktar**’ı seç. Metin dosyasının içeriğini sohbete yapıştırıp özet iste. Uzun dökümleri parçalara bölebilirsin.

### Asistan hangi verileri alıyor?

Whisper sesi bilgisayarında işler. Çeviriyi açarsan yeni döküm satırları seçtiğin asistana gider. Yerel bir Ollama modeliyle çevrimdışı çalışabilirsin. Çevrimiçi sağlayıcılar özelliğe göre metin, not dosyası veya ekran görüntüsü alabilir. Özet ve otomatik notlar için dökümün tamamı gönderilebilir.

### macOS izinlerini nasıl kontrol ederim?

Whisp’i Uygulamalar’a taşıyıp oradan aç. Mikrofon ve ekran kaydı izinlerini verdikten sonra Whisp’e geri dön. İzin hâlâ eksik görünüyorsa **Finder’da göster** ile çalışan kopyayı bul ve Sistem Ayarları’nda aynı kopyaya izin verdiğinden emin ol.

### Dinlemeyi nasıl durdururum?

Son sözlerin de işlenmesi için önce **Bitir**’e bas. **Gizle** dinlemeyi sürdürür. Uygulamadan çıkmak için sağ üstteki **×** düğmesini veya **…** menüsündeki **Whisp’ten çık** seçeneğini kullan.

---

[← Ana sayfaya dön](../README.tr.md) · [PDF olarak indir](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-tr.pdf)
