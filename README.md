# Neon Dive

Yan görünüşlü, neon temalı aksiyon-nişancı oyunu. Tek dosya (`index.html`), tarayıcıda çalışır.

## APK nasıl indirilir
1. GitHub'da bu depoda **Actions** sekmesine gir.
2. Soldan **Build APK** iş akışını seç, **Run workflow** düğmesine bas (dosya yükleyince de kendiliğinden çalışır).
3. Bittiğinde (yaklaşık 5-10 dk) çalıştırmanın sayfasında **Artifacts** altından `neon-dive-apk` dosyasını indir.
4. Zip'ten çıkan `app-debug.apk` dosyasını telefona kur (Android "bilinmeyen kaynaklardan kuruluma izin ver" ister).

## Dosyalar
- `index.html` : oyunun kendisi (tüm kod ve ses burada)
- `package.json`, `capacitor.config.json` : oyunu Android uygulamasına çeviren ayarlar
- `.github/workflows/build-apk.yml` : APK'yı otomatik derleyen iş akışı

## Notlar
- Bu APK test içindir (debug). Google Play için imzalı bir `.aab` paketi gerekecek, o adımı sonra yaparız.
- Google Play'e yüklemeden önce `capacitor.config.json` içindeki `appId` değerini kendine özel yap (ör. `com.seninadin.neondive`).
