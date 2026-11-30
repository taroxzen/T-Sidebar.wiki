# Kurulum / Installation

## Yayın paketi ile (önerilen)

1. https://github.com/taroxzen/T-Sidebar/releases adresinden `t-sidebar-1.0.0.zip` dosyasını indir.
2. ZIP dosyasını bir klasöre çıkar. `manifest.json` çıkarılan klasörün kökünde olmalı.
3. Chrome / Brave: `chrome://extensions` veya `brave://extensions` adresini aç.
4. **Geliştirici modu**nu etkinleştir.
5. **Paketlenmemiş uzantı yükle**ye tıkla ve çıkarılan klasörü seç.

## Firefox

1. `about:debugging#/runtime/this-firefox` adresini aç.
2. **Geçici eklenti yükle**ye tıkla.
3. Çıkarılan klasördeki `manifest.json` dosyasını seç.
4. Firefox 115 veya üstü gerekir.

## Kaynak koddan

```bash
git clone https://github.com/taroxzen/T-Sidebar.git
cd T-Sidebar
```

Ardından yukarıdaki adımlarla depo klasörünü yükle. Uzantı kodu `src/` altındadır; `manifest.json` kökte kalır.

## Güncelleme

Depoyu güncelleyip tarayıcıda uzantıyı **Yenile** veya kaldırıp yeniden yükle. Ayarlar `chrome.storage.local` içinde tutulduğu için korunur.
