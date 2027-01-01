# AnındaAktar — GitHub Pages Kurulum Rehberi

Telefondan akıllı tahtaya, tahtadan telefona veya herhangi iki cihaz arasında **orijinal kalitede (sıkıştırmasız)** ve QR kod eşleşmeli dosya transferi yapan PWA destekli web uygulaması.

## Dosyalar
- `index.html` — Uygulamanın tamamı (HTML, CSS ve JavaScript)
- `manifest.json` — PWA yükleme bilgileri
- `sw.js` — Çevrimdışı önbellekleme (Service Worker)
- `icon.svg` — Uygulama simgesi

## GitHub Pages ile Yayınlama (Ücretsiz)
1. GitHub'da yeni bir **Public** depo (repository) oluşturun (örnek: `aninda-aktar`).
2. Bu klasördeki 5 dosyanın tamamını deponun ana dizinine yükleyin (**Add file → Upload files**).
3. Depoda **Settings → Pages** bölümüne gidin.
4. **Source** altında **Deploy from a branch** seçeneğini, dal olarak `main` ve klasör olarak `/ (root)` seçip **Save** deyin.
5. 1–2 dakika içinde siteniz `https://<kullanici-adi>.github.io/aninda-aktar/` adresinde **HTTPS** ve **PWA** destekli olarak yayına girer.

## Kullanım
1. Akıllı tahtada veya ilk cihazda siteyi açın — ekranda 6 haneli bir kod ve büyük bir QR kod oluşur.
2. Diğer cihazın (iPhone/Android) normal kamerasıyla QR kodu okutun. Link açıldığı anda iki cihaz otomatik eşleşir.
3. Fotoğraf, video, PDF, sunum, ZIP veya herhangi bir dosyayı seçip gönderin. Dosyalar ham veri (binary) olarak parça parça gönderildiği için **kalite kaybı yaşanmaz**.

## Kısıtlı Okul Ağları (MEB / Güvenlik Duvarı) İçin İpucu
Uygulama varsayılan olarak açık STUN sunucularıyla doğrudan P2P bağlantı kurar. Kısıtlamalı okul ağlarında iki cihaz doğrudan birbirini göremezse:
1. Sağ üstteki **Ağ / TURN Ayarları** simgesine tıklayın.
2. Ücretsiz bir **Metered.ca Open Relay** veya **Cloudflare TURN** hesabı açıp aldığınız `urls`, `username` ve `credential` bilgilerini buraya girip kaydedin.
3. Özellikle **TCP / 443 (TURNS/TLS)** portu destekleyen bir TURN sunucusu, sıkı güvenlik duvarlarını bile aşarak aktarımı sürdürür.

> Not: Güvenliğiniz için dosyalar hiçbir sunucuda saklanmaz; doğrudan iki cihaz arasında şifreli WebRTC kanalıyla aktarılır.
