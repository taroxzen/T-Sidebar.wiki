# Güvenlik / Security

## Destek

- **1.0.x**: desteklenir.
- **1.0 öncesi**: desteklenmez.

## Bildirim

Güvenlik açığını herkese açık `Issue` olarak paylaşma. Depo **Security → Report a vulnerability** üzerinden özel bildirim gönder.

Açıklamada etkilenen sürüm, tarayıcı, yeniden üretme adımları ve olası etkiyi yaz. İlk yanıt hedefi 7 gündür. Doğrulanmış açıklar için düzeltme sürümü yayınlanır.

Tam metin: https://github.com/taroxzen/T-Sidebar/blob/main/SECURITY.md

## Güvenlik modeli

- Veriler cihazda, `chrome.storage.local` içinde kalır.
- Uzantı sayfaları `script-src 'self'` CSP'si kullanır.
- `<all_urls>` yalnızca başlık düzenleme ve mobil `User-Agent` için kullanılır.
- Kullanıcı verisi ek sunucuya gönderilmez.

## Kapsam dışı

- `X-Frame-Options` / CSP başlıklarını kaldırma, panel içi gömme için tasarım gereğidir.
- Gömmeyi reddeden siteler ve üçüncü taraf çerez kısıtları bilinen tarayıcı sınırlarıdır.
