<p align="center"><img src="media/icon.png" width="80" alt="Whisp"></p>
<h1 align="center">Whisp</h1>
<p align="center">Toplantıyı kendi dilinde takip et. İngilizce ne söyleyeceğine sen karar ver.</p>
<p align="center"><a href="https://github.com/kadrab/whisp-releases/releases/latest"><strong>Son sürümü indir</strong></a> · <a href="README.en.md">English</a> · <a href="https://github.com/kadrab/whisp-releases/releases">Tüm sürümler</a></p>

Whisp, konuşmayı bilgisayarında yazıya çevirir. İstersen toplantı öncesinde bir Markdown notu ekleyebilirsin. Toplantı sırasında seçtiğin asistan, konuşulanlara göre Türkçe bir fikir ve İngilizce bir ifade önerir. Whisp senin yerine konuşmaz ve toplantı sohbetine mesaj göndermez.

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

## İlk toplantın

1. **Ayarlar → Modeller** bölümünden cihazına uygun bir Whisper modeli indir. Türkçe ve İngilizce için çok dilli bir model seç. Model dosyaları kurulum paketine dahil değildir.
2. **Asistanını seç.** İlk seçenek Codex CLI. Claude CLI, yerel Ollama veya doğrudan API bağlantısı da kullanabilirsin. CLI kullanacaksan ilgili aracı ayrıca kurup kendi hesabınla oturum aç.
3. **Başlat** ile dinlemeye geç. Karşı tarafı da yazıya çevirmek için sistem sesini aç. Diğer uygulamaların sesi de alınabilir. Kayıt ve paylaşım için gereken izinleri önceden al.
4. **Not ekle** ile isteğe bağlı bir Markdown dosyası seç. Otomatik fikirler her toplantıda kapalı başlar. İstersen toplantıya özel olarak etkinleştir.

<p align="center"><img src="media/whisp-panel.png" width="500" alt="Örnek bir görüşmenin canlı dökümü, İngilizce öneri ve Türkçe açıklama"></p>

## Gizlilik ve kaynak kodu

Ses tanıma yerel Whisper ile çalışır. Toplantı ve sohbet geçmişi bu bilgisayarda tutulur. Çevrimiçi bir asistan kullanırsan etkinleştirdiğin özelliğe bağlı olarak metin, toplantı notu veya ekran görüntüsü seçtiğin sağlayıcıya gönderilebilir. Whisp model dosyalarını indirirken internete bağlanır. Ekran paylaşımı korumasını kullanmadan önce toplantı uygulamanla dene.

Whisp [GPL-3.0-or-later](LICENSE) lisanslıdır. [0.3.0 uygulama kaynak kodu ve derleme talimatları](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-source.zip) · [Lisans bildirimleri](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-licenses.zip)

GitHub’ın otomatik oluşturduğu **Source code** bağlantıları bu indirme sayfasının dosyalarını içerir. Uygulamayı derlemek için **Whisp-0.3.0-source.zip** dosyasını kullan.
