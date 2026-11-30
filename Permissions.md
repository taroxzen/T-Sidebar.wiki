# İzinler / Permissions

| İzin | Neden kullanılır |
| --- | --- |
| `sidePanel` | Chrome / Brave yan paneli. |
| `contextMenus` | Sağ tık ile sayfa veya bağlantı ekleme. |
| `storage` | Siteler, klasörler, dil ve görünüm tercihleri. |
| `tabs` | Açık sekmeyi ekleme, `SEKME` ile yeni sekme açma. |
| `webNavigation` | Panel içindeki bağlantı tıklamalarını izleme. |
| `declarativeNetRequestWithHostAccess` + `<all_urls>` | Panelde gömülen sitelerin çerçeve başlıklarını kaldırma ve site başına mobil `User-Agent` ayarı. |

Firefox'ta panel `sidebar_action` ile açılır; `chrome.sidePanel` kullanılmaz.

## Veri işleme

- Site listesi, klasörler ve tercihler yalnızca `chrome.storage.local` içinde tutulur.
- Favicon'lar Google favicon servisinden, fontlar Google Fonts'tan gelir.
- Uzantı başka bir sunucuya kullanıcı verisi göndermez.
- JSON dışa aktarma yalnızca kullanıcı istediğinde çalışır.

Detaylı güvenlik notları: [Security](Security) ve depodaki `SECURITY.md`.
