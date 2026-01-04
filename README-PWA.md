# 📱 Mobil Uygulama Kurulum Kılavuzu

Bu uygulama artık **Progressive Web App (PWA)** olarak çalışabilir! Telefonunuza yükleyip normal bir uygulama gibi kullanabilirsiniz.

## 🚀 Hızlı Başlangıç

### 1. Icon Dosyalarını Oluşturun

1. `create-icons.html` dosyasını tarayıcıda açın
2. "192x192 İndir" ve "512x512 İndir" butonlarına tıklayın
3. İndirilen dosyaları (`icon-192.png` ve `icon-512.png`) ana dizine kaydedin

**Alternatif:** Kendi logo/ikonunuzu kullanmak isterseniz:
- 192x192 piksel boyutunda PNG dosyası → `icon-192.png`
- 512x512 piksel boyutunda PNG dosyası → `icon-512.png`
- Dosyaları ana dizine kaydedin

### 2. Dosyaları Web Sunucusuna Yükleyin

PWA'nın çalışması için dosyaların bir web sunucusu üzerinden servis edilmesi gerekir. 

**Seçenekler:**

#### A) GitHub Pages (Ücretsiz)
1. GitHub'da bir repository oluşturun
2. Tüm dosyaları yükleyin
3. Settings > Pages bölümünden GitHub Pages'i aktif edin
4. URL'yi not edin

#### B) Netlify / Vercel (Ücretsiz)
1. Netlify.com veya Vercel.com'a kaydolun
2. Dosyaları drag & drop ile yükleyin
3. Otomatik URL alın

#### C) Kendi Sunucunuz
- Apache, Nginx veya herhangi bir web sunucusu kullanabilirsiniz
- HTTPS gereklidir (PWA için zorunlu)

#### D) Localhost (Test için)
```bash
# Python ile basit sunucu
python -m http.server 8000

# Node.js ile
npx http-server -p 8000
```

### 3. Telefona Yükleme

#### Android (Chrome)
1. Chrome tarayıcısında uygulamayı açın
2. Menü (⋮) > "Ana ekrana ekle" veya "Yükle" seçeneğini tıklayın
3. Onaylayın
4. Ana ekranda uygulama ikonu görünecek

#### iOS (Safari)
1. Safari'de uygulamayı açın
2. Paylaş butonuna (□↑) tıklayın
3. "Ana Ekrana Ekle" seçeneğini seçin
4. İsim verin ve "Ekle" butonuna tıklayın

#### Windows (Edge/Chrome)
1. Tarayıcıda uygulamayı açın
2. Adres çubuğundaki yükleme ikonuna tıklayın
3. "Yükle" butonuna tıklayın

## 📋 Dosya Yapısı

```
FATURA_ANALİZ_DASHBOARD_AI/
├── analiz.html          (Ana uygulama dosyası)
├── manifest.json        (PWA manifest - uygulama bilgileri)
├── service-worker.js    (Offline çalışma desteği)
├── icon-192.png        (192x192 icon - gerekli)
├── icon-512.png        (512x512 icon - gerekli)
└── create-icons.html    (Icon oluşturucu - opsiyonel)
```

## ✨ Özellikler

- ✅ **Offline Çalışma**: İnternet bağlantısı olmasa bile temel özellikler çalışır
- ✅ **Ana Ekrana Ekleme**: Uygulama gibi görünür ve çalışır
- ✅ **Tam Ekran Modu**: Tarayıcı çubukları gizlenir
- ✅ **Hızlı Başlatma**: Uygulama hızlı açılır
- ✅ **Mobil Optimize**: Dokunmatik ekranlar için optimize edilmiştir

## 🔧 Sorun Giderme

### Icon'lar görünmüyor
- Icon dosyalarının (`icon-192.png`, `icon-512.png`) ana dizinde olduğundan emin olun
- Dosya isimlerinin doğru olduğundan emin olun (küçük harf, tire ile)

### "Yükle" butonu görünmüyor
- HTTPS bağlantısı kullanıldığından emin olun (localhost hariç)
- `manifest.json` dosyasının doğru yüklendiğini kontrol edin
- Tarayıcı konsolunda hata olup olmadığını kontrol edin

### Service Worker çalışmıyor
- Tarayıcı konsolunda hata mesajlarını kontrol edin
- `service-worker.js` dosyasının ana dizinde olduğundan emin olun
- Tarayıcı cache'ini temizleyip tekrar deneyin

## 📱 Native App'e Dönüştürme (İsteğe Bağlı)

Eğer Google Play Store veya App Store'a yüklemek isterseniz:

### Android (APK)
1. **Capacitor** veya **Cordova** kullanın
2. APK oluşturun
3. Google Play Console'a yükleyin

### iOS
1. **Capacitor** kullanın
2. Xcode ile derleyin
3. App Store'a yükleyin

Detaylı bilgi için: https://capacitorjs.com/

## 📞 Destek

Sorun yaşarsanız:
1. Tarayıcı konsolunu kontrol edin (F12)
2. `manifest.json` ve `service-worker.js` dosyalarının doğru yüklendiğini kontrol edin
3. HTTPS kullandığınızdan emin olun

---

**Not:** PWA özellikleri modern tarayıcılarda çalışır (Chrome, Edge, Safari, Firefox).

