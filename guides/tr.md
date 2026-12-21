# Whisp görsel kullanım rehberi

[English](en.md) · **Türkçe**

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

## 6. Toplantıyı hazırla

Katılımcılardan izin al. **Başlat**’a basmadan önce panelde **Bu toplantı için** bölümü görünür. **Not dosyası ekle** satırında **Dosya seç** ile [pilot.md](pilot.md) dosyasını seç. Ardından **Otomatik öneri** anahtarını aç. Anahtarın altındaki metin asistanın ne alacağını yazar. Anahtarı açmak, bu toplantı için verdiğin izindir.

<img src="../media/tr/05-brief.png" width="624" alt="Başlamadan önce ekranı. pilot.md eklenmiş, Otomatik öneri ve Sistem sesi açık.">

Her öneri isteğinde seçtiğin asistan dosyanın tamamını alır. En fazla 32 KB boyutunda, UTF-8 kodlu bir Markdown dosyası kullan. Toplantı bitince ek kaldırılır ve öneriler kapanır.

## 7. Canlı çeviriyi aç

Aynı ekranda **Canlı çeviri** anahtarını aç. Hedef dili ve asistanı kontrol et. **Bu toplantı için aç** ile onayla. Whisp yalnızca bundan sonra kesinleşen yeni satırları çeviri için asistana gönderir.

<img src="../media/tr/05-consent.png" width="624" alt="Canlı çeviri anahtarının altında Ollama, Türkçe hedef dili ve toplantıya özel onay düğmesi.">

Toplantı sırasında üst satırdaki **Çeviri** düğmesi aynı işi görür. Çeviri izni önerilerden bağımsızdır. Çeviriyi kapatırsan çeviriler silinir. Özgün döküm devam eder.

## 8. Söz almadan önce fikir al

**Başlat**’a bas. Döküm panelin büyük kısmını kaplar. İngilizce konuşmaların altında Türkçe çevirileri takip edersin. Alttaki kart en son öneriyi gösterir. Burada Whisp, pazartesi destek taleplerini birlikte incelemeyi öneriyor.

<img src="../media/tr/06-live.png" width="624" alt="İngilizce döküm, her satırın Türkçe çevirisi ve altta pazartesi için önerilen İngilizce soru.">

Farklı bir fikir için **Yeni öneri**’ye bas. Kart her seferinde tek bir çıktı gösterir. Önceki öneri ve cevaplara kartın oklarıyla dönebilirsin. Uzun bir cevapta kart büyür, döküm son satırlarına iner. Gerekirse pencere ekranın altına kadar uzar. **Küçült** kartı iki satıra indirir. Whisp öneriyi toplantıya sesli olarak iletmez.

## 9. Kararları özetle

Toplantı sürerken **Şimdiye kadar özetle** o ana kadar konuşulanları karta getirir. Toplantı bitince **Bitir**’e bas. Saat simgesinden **Toplantılar**’ı aç, **Özet** sekmesinde **Yapay zekâyla oluştur**’u seç. Örnekte cuma günü 20 müşteri davet edilecek. Pazartesi destek taleplerini inceleyip sonuçları paylaşmayı sen üstlendin.

<img src="../media/tr/07-summary.png" width="900" alt="Toplantılar penceresinin Özet sekmesinde özet, önemli noktalar, kararlar ve yapılacaklar.">

**AI yanıt dili** otomatikken özet Türkçe gelir. Özeti hazır olan toplantılar listede **Özet hazır** etiketiyle görünür. Özeti **Dışa aktar** menüsünden PDF olarak kaydedebilirsin.

## 10. Kararın geçtiği cümleyi bul

**Toplantılar** penceresi **Döküm** sekmesiyle açılır. Müşteri portalı toplantısını seçip dökümde **Friday** ara. İki sonuçtan ilki öneri, ikincisi karar. Bir satırın üzerine gelip **Sohbete ekle** ile alıntılayabilirsin.

<img src="../media/tr/08-archive.png" width="900" alt="Döküm sekmesinde Friday sözcüğünün geçtiği iki satır vurgulanmış. Dışa aktar menüsü ve Sohbete ekle görünüyor.">

Soruyu gönderdiğinde alıntı da asistana gider. Yanındaki menüyle yalnızca kendi satırlarını ya da karşı tarafı gösterebilirsin. **Dışa aktar → Tüm döküm** özgün dökümü .txt dosyasına kaydeder. Canlı çeviriler bu dosyada yer almaz. **Ayır**, **Pratik**, **Arşivle** ve **Sil** başlıktaki **…** menüsündedir.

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

**Toplantılar**’da toplantıyı seç. **Özet** sekmesinde **Yapay zekâyla oluştur**’a bas. Asistan dökümün tamamını alabilir. Özet toplantıyla birlikte saklanır, **Yeniden oluştur** ile güncelleyebilirsin. Devam eden toplantı için paneldeki **Şimdiye kadar özetle**’yi kullan.

### Asistan hangi verileri alıyor?

Whisper sesi bilgisayarında işler. Çeviriyi açarsan yeni döküm satırları seçtiğin asistana gider. Yerel bir Ollama modeliyle çevrimdışı çalışabilirsin. Çevrimiçi sağlayıcılar özelliğe göre metin, not dosyası veya ekran görüntüsü alabilir. Özet ve otomatik notlar için dökümün tamamı gönderilebilir.

### macOS izinlerini nasıl kontrol ederim?

Whisp’i Uygulamalar’a taşıyıp oradan aç. Mikrofon ve ekran kaydı izinlerini verdikten sonra Whisp’e geri dön. İzin hâlâ eksik görünüyorsa **Finder’da göster** ile çalışan kopyayı bul ve Sistem Ayarları’nda aynı kopyaya izin verdiğinden emin ol.

### Dinlemeyi nasıl durdururum?

Son sözlerin de işlenmesi için önce **Bitir**’e bas. **Paneli daralt** dinlemeyi sürdürür. Uygulamadan çıkmak için araç çubuğundaki **…** menüsünden **Whisp’ten çık**’ı seç. Odak modu, saydamlık ve not dosyası da bu menüdedir.

---

[← Ana sayfaya dön](../README.tr.md) · [PDF olarak indir](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-tr.pdf)
