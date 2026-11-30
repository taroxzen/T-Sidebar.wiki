# Kurulum / Installation

## Chrome / Brave / Edge

1. Depoyu klonla veya `T-Sidebar-v1.0.0-Chrome.zip` dosyasını indirip çıkar.
2. `chrome://extensions` veya `brave://extensions` adresini aç.
3. **Geliştirici modu**nu etkinleştir.
4. **Paketlenmemiş uzantı yükle**ye tıkla.
   - Depoyu klonladıysan `Chrome-Unpacked` klasörünü seç.
   - ZIP indirdiysen çıkarılan klasörü seç.
5. Araç çubuğu simgesine tıkla veya `Alt+Shift+S` ile paneli aç.

## Firefox (geçici)

1. `T-Sidebar-v1.0.0-Firefox.xpi` dosyasını indir.
2. `about:debugging#/runtime/this-firefox` adresini aç.
3. **Geçici eklenti yükle**ye tıkla ve `.xpi` dosyasını seç.
4. Firefox 115 veya üstü gerekir. Panel, tarayıcının sol kenar çubuğunda açılır.

Kaynak koddan yüklemek istersen `Chrome-Unpacked/manifest.json` dosyasını da seçebilirsin. Tek manifest Chrome ve Firefox için kullanılır.

## Hazır paketler

- `T-Sidebar-v1.0.0-Chrome.zip`
- `T-Sidebar-v1.0.0-Firefox.xpi`
- `T-Sidebar-v1.0.0-Firefox.zip`
- `T-Sidebar-v1.0.0-Source.zip`

Dosyalar depodaki `release/` klasöründe ve GitHub Releases sayfasında durur.

## Güncelleme

Depoyu güncelleyip tarayıcıda uzantıyı **Yenile** veya kaldırıp yeniden yükle. Ayarlar `chrome.storage.local` içinde tutulduğu için korunur.
