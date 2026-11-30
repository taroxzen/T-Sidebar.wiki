# Sorun giderme / Troubleshooting

## Site panel içinde açılmıyor

Bazı siteler `X-Frame-Options` veya CSP başlığıyla gömmeyi engeller. Uzantı bu başlıkları kaldırmayı dener, ancak çerçeve kırıcı kullanan siteler yine de reddedebilir. `SEKME` düğmesi siteyi normal sekmede açar.

## Giriş yapamıyorum

Üçüncü taraf çerez kuralları ve `SameSite`, panel içi oturumları bozabilir. `SEKME` ile açıp giriş yap, sonra paneli kullan.

## Mobil görünüm farklı davranıyor

`MOBİL` modu panel genişliğini ve `User-Agent` değerini taklit eder; tam DevTools cihaz emülasyonu değildir. Bot koruması olan siteler farklı davranabilir.

## Panel açılmıyor

- Chrome / Brave 114+, Firefox 115+ gerekir.
- `Alt+Shift+S` kısayolu başka bir uzantı tarafından kullanılıyor olabilir.
- Firefox'ta araç çubuğu simgesini dene; panel tarayıcının sol kenar çubuğunda açılır.

## Ayarlar kayboldu

Ayarlar `chrome.storage.local` içinde tutulur. Profil değiştirirsen veya uzantıyı kaldırıp yeniden yüklersen veriler farklı olabilir. Daha önce JSON dışa aktarma yaptıysan `AYARLAR → İÇE AKTAR` ile geri yükle.
