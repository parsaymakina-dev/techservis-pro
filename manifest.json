# TechServis Pro — Android Uygulama Kurulum Kılavuzu

## PWA Nedir?
Bu uygulama bir **PWA (Progressive Web App)**'tir.
- Gerçek bir Android uygulaması gibi çalışır
- Ana ekrana ikon eklenir, tam ekran açılır
- Play Store'a gerek yok
- iOS (iPhone/iPad) ve Windows'ta da çalışır

---

## Kurulum: GitHub Pages ile (ÜCRETSİZ, önerilen)

### Adım 1 — GitHub hesabı açın
https://github.com adresinde ücretsiz hesap açın.

### Adım 2 — Yeni repository oluşturun
- Sağ üstte **"+"** → **"New repository"**
- Repository name: `techservis-pro`
- **Public** seçili olsun
- **"Create repository"** tıklayın

### Adım 3 — Dosyaları yükleyin
- **"uploading an existing file"** linkine tıklayın
- Bu klasördeki TÜM dosya ve klasörleri sürükleyin:
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - `icons/` klasörü (içindeki 2 PNG ile birlikte)
- **"Commit changes"** tıklayın

### Adım 4 — GitHub Pages'i aktif edin
- Repository sayfasında **Settings** sekmesi
- Sol menüde **Pages**
- **Source**: "Deploy from a branch"
- **Branch**: main, / (root)
- **Save** tıklayın
- 1-2 dakika bekleyin

### Adım 5 — Adresiniz hazır!
Şuna benzer bir adres açılır:
```
https://KULLANICIADINIZ.github.io/techservis-pro/
```
Bu adresi PC'de ve Android'de Chrome ile açın.

---

## Android'e Ana Ekrana Ekleme

1. Telefonda Chrome'da uygulamanın adresini açın
2. Sağ üst köşedeki **3 nokta** menüsüne tıklayın
3. **"Ana ekrana ekle"** seçeneğine tıklayın
4. **"Ekle"** tıklayın

Artık ana ekranınızda TechServis Pro ikonu var! Tam ekran, uygulama gibi açılır.

---

## PC'de de kurulum (isteğe bağlı)
Chrome'da adresi açın → adres çubuğunun sağındaki **⊕ Yükle** ikonuna tıklayın → masaüstü uygulaması gibi kurulur.

---

## Veri Senkronizasyonu (PC + Android)

Uygulamada **⚙️ Bulut Ayarları** butonuna tıklayın ve:
1. jsonbin.io adresinde ücretsiz hesap açın
2. API Key'i alın → programa girin
3. Her iki cihazda aynı API Key + Bin ID → veriler otomatik senkronize olur

---

## Alternatif: Yerel sunucu (internet olmadan)

Eğer GitHub'a yüklemek istemiyorsanız, aynı Wi-Fi'deyken PC'den telefona erişebilirsiniz:

1. PC'de bu klasörde terminali açın
2. Komutu çalıştırın:
   ```
   python -m http.server 8080
   ```
   (Python yoksa: https://www.python.org indirin)
3. PC'nin IP adresini bulun (ipconfig komutu)
4. Telefonda Chrome'da açın: `http://PC_IP_ADRESI:8080`
