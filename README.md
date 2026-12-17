<p align="center"><img src="media/icon.png" width="80" alt="Whisp"></p>
<h1 align="center">Whisp</h1>
<p align="center">Toplantıda söz alırken doğru kelimeleri bul. Sonrasında alınan kararlara geri dön.</p>
<p align="center"><a href="https://github.com/kadrab/whisp-releases/releases/latest"><strong>Son sürümü indir</strong></a> · <a href="README.en.md">English</a></p>

Whisp, İngilizce toplantıları takip etmene ve konuşmaya katılmana yardımcı olan bir masaüstü uygulaması. Konuşmayı anlık olarak yazıya çevirir. İstersen gündeme uygun bir fikir ve bunu İngilizce nasıl söyleyebileceğine dair bir örnek sunar. Toplantı bittiğinde aynı dökümden Türkçe özet alabilir, daha sonra konuşulanları kendi bilgisayarında arayabilirsin.

**Ses tanıma, öneriler ve özetler cihazında çalışabilir.** Bunun için yerel Whisper ve Ollama modellerini birlikte kullanabilirsin.

## Whisp 0.3.0

| Sistem | İndir |
| --- | --- |
| macOS 13 ve üzeri · Apple Silicon | [Apple çipli Mac için ZIP](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-macOS-arm64.zip) |
| macOS 13 ve üzeri · Intel | [Intel Mac için ZIP](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-macOS-x64.zip) |
| Windows · x64 | [Kurulum dosyası (EXE)](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-Windows-x64-Setup.exe) |
| Linux · x64 | [AppImage](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-Linux-x64.AppImage) |
| Debian ve Ubuntu · amd64 | [DEB paketi](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-Linux-amd64.deb) |

[SHA-256 sağlama toplamları](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/SHA256SUMS.txt) · [Sürüm notları](https://github.com/kadrab/whisp-releases/releases/tag/v0.3.0)

macOS paketleri yerel olarak imzalandı ve Apple noter onayından geçmedi. Windows kurulum dosyası imzasız. İşletim sistemin açılışı engelleyebilir. Windows ve Linux paketleri kendi işletim sistemlerinde çalıştırılarak denenmedi.

## İlk toplantıdan önce

**macOS izinleri.** Whisp’i Uygulamalar klasörüne taşı ve oradan aç. Mikrofon ve ekran kaydı izinlerini verdikten sonra Whisp’e dön. Uygulama izinleri yeniden kontrol eder. İzin açık olduğu hâlde Whisp erişimi doğrulayamıyorsa **Finder’da göster** ile çalışan kopyayı bul. Sistem Ayarları’nda izin verdiğin kopyayla aynı olduğundan emin ol. Gerekirse bu kopyayı kapatıp yeniden aç.

**Dokuz adımlı tanıtım turu.** İlk kartta dilini seç. Ok tuşlarıyla arşivi, ses ayarlarını, önerileri ve toplantı notlarını keşfet. Tur kayıt başlatmaz. **Esc** veya **Atla** ile çıkabilirsin. Turu yeniden izlemek için sol üstteki **whisp.** logosuna tıkla.

**Ayarlar → Uygulama dili** bölümünden Türkçe, İngilizce, İspanyolca veya Almanca seçebilirsin. Whisp ilk açılışta Türkçe gelir. Dil değiştiğinde panel, toplantı arşivi, rehber ve model kütüphanesi hemen güncellenir. Whisp bu seçimi hatırlar.

Toplantının hangi dilde yapıldığını **Ayarlar → Ses → Konuşma dili** bölümünden ayrıca ayarlayabilirsin. Otomatik algılamayı seçebilir veya dört dilden birini belirleyebilirsin. Arayüz dilini değiştirmek kayıtlı dökümleri ve asistana verdiğin yanıt talimatlarını değiştirmez.

## Toplantı sırasında

**Gündemi önceden paylaş.** Diyelim ki ekibinle yeni bir müşteri portalının açılış tarihini konuşacaksın. **Not dosyası ekle** ile hedeflerini, ekip kapasitesini ve sorularını içeren bir Markdown dosyası seç (UTF-8, en fazla 32 KB). Öneriler için izin verdiğinde asistan her öneride dosyanın tamamını ve son konuşmaları kullanır. Toplantı bitince Whisp eki kaldırır. Orijinal dosya bilgisayarında kalır.

**Konuşmayı takip et.** İlk kurulumda **Sistem sesi** açık gelir. Sadece mikrofonunu kullanacaksan bu seçeneği kapat. Whisp, **Başlat** düğmesine bastığında dinlemeye başlar. Zaman damgalı satırlarda **Sen** mikrofonu, **Karşı taraf** sistem sesini gösterir. Aynı ses kanalındaki katılımcılar ayrı ayrı tanınmaz.

**Söze nasıl gireceğine karar ver.** Karşı taraf “Portalı cuma günü tüm müşterilere açabilir miyiz?” diye sorduğunda şöyle bir öneri görebilirsin.

> Önce küçük bir grupla başlayıp destek ihtiyacını ölçmeyi öner.
>
> “Could we start with a smaller group and see how much support people need?”

**Etkinleştir → Bu toplantı için aç** ile önerilere izin ver. Dosya eklemek tek başına önerileri açmaz. Gündem eklediysen **Yeni öneri** ile henüz kimse konuşmadan da fikir alabilirsin. Otomatik öneriler için sistem sesini açık tut. Toplantı bittiğinde veya asistanı değiştirdiğinde izin sıfırlanır. Whisp senin yerine konuşmaz veya toplantı sohbetine mesaj göndermez.

<p align="center"><img src="media/whisp-panel.png" width="500" alt="Örnek bir görüşmenin canlı dökümü, İngilizce öneri ve Türkçe açıklama"></p>

## Toplantıdan sonra

### Türkçe özet ve takip notları

Ana paneldeki **Özet** düğmesi, devam eden veya aynı oturumda az önce bitirdiğin toplantının dökümünü kullanır. Asistan konuşulan konuları, soruları, verilen sözleri ve açık kalan noktaları Türkçe maddeler halinde toparlar. Yanıt sohbet geçmişinde kalır.

Özetin ardından aynı sohbette daha ayrıntılı bir soru da sorabilirsin.

> Cuma gününe kadar kim ne yapacak? Sorumlusu veya tarihi belli olmayan işleri ayrı listele.

**Ayarlar → Modeller → Toplantı notlarını otomatik oluştur** seçeneğini açarsan, en az dört konuşma parçası olan bir toplantıyı bitirdiğinde Whisp seçili asistandan İngilizce notlar ister. Bu notlar kısa bir özet, önemli noktalar, kararlar, görevler ve takip konularını içerir. Whisp notları toplantı kaydıyla birlikte yerel olarak saklar. Bu seçenek başlangıçta kapalıdır. Ollama seçiliyken asistan, sonraki görüşmelerde son üç toplantı özetinden de yararlanabilir.

### Geçmiş bir konuşmayı bulma

Saat simgesinden **Toplantılar** penceresini aç. Whisp **son 50 toplantının zaman damgalı metin dökümünü** bilgisayarında tutar. Arşivde ses dosyası saklamaz. Sohbet geçmişi ayrı tutulur.

- **Ara ve filtrele.** Örneğin “pilot” kelimesini tüm toplantı başlıklarında ve dökümlerinde ara. Seçtiğin görüşmede sadece karşı tarafın söylediklerini gösterebilirsin.
- **Bir söze geri dön.** Bir satırı veya içindeki ifadeyi seçip **Sohbete ekle** düğmesine bas. “Bu cümlede kesin bir tarih verildi mi, yoksa bir öneri mi yapıldı?” diye sor. Alıntı, sorunu gönderdiğinde kullanılır.
- **Eski bir toplantıyı özetle.** Arşivde bir toplantıyı seçmek ana paneldeki **Özet** düğmesinin hedefini değiştirmez. **Dışa aktar** ile dökümü zaman ve konuşmacı bilgileriyle `.txt` olarak kaydet. Özetlemek istediğin metni sohbete yapıştır ve “Bu dökümdeki kararları ve yapılacakları özetle” diye sor. Uzun dökümleri modelin kapasitesine göre bölümlere ayırabilirsin.

## Yerel modeller ve gizlilik

| Seçim | Nerede çalışır? |
| --- | --- |
| **Whisper** | Ses bilgisayarında metne çevrilir. **Ayarlar → Modeller** bölümünden Türkçe ve İngilizce için çok dilli bir model indir. Cihazına göre Base gibi küçük bir modelle başlayabilir veya Large v3 Turbo’yu deneyebilirsin. |
| **Whisper + Ollama** | Bilgisayarında kurulu bir Ollama sohbet modeli seçtiğinde döküm, fikir üretimi, sohbet ve özetleme yerel çalışabilir. Gerekli modelleri önceden indirdiysen bu özellikleri internet olmadan kullanabilirsin. |
| **Codex CLI, Claude CLI veya API** | Ses tanıma yerel kalır. Seçtiğin özelliğe göre ilgili konuşma metni, not, alıntı veya ekran görüntüsü sağlayıcıya gönderilebilir. Özet ve otomatik not istekleri toplantı dökümünün tamamını içerebilir. |

İlk açılışta Codex CLI seçilidir. CLI araçları ve Ollama ayrıca kurulur. Çevrimiçi CLI kullanacaksan ilgili hesapla oturum aç. Whisper modelleri kurulum paketine dahil değildir. İlk indirme için internet gerekir.

**Kayıtların nerede?** Whisp, dökümleri, toplantı notlarını, sohbetleri ve ayarları uygulamanın kullanıcı verisi klasöründeki `whisp-local.sqlite3` dosyasında saklar. Bu veritabanı şifreli değildir. Sistem sesi diğer uygulamaları da içerebilir. Kayıt ve paylaşım için gereken izinleri önceden al. Ekran paylaşımı korumasını toplantı uygulamanla dene.

## Kaynak kodu ve lisans

Whisp [GPL-3.0-or-later](LICENSE) lisanslıdır. [0.3.0 uygulama kaynak kodu ve derleme talimatları](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-source.zip) · [Lisans bildirimleri](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-licenses.zip)

GitHub’ın otomatik oluşturduğu **Source code** bağlantıları bu indirme sayfasının dosyalarını içerir. Uygulamayı derlemek için **Whisp-0.3.0-source.zip** dosyasını kullan.
