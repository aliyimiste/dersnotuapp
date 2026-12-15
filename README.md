# DersNotu - Yerel Depolamalı Android Ders Notu Uygulaması

Bu paket, doğrudan derlenip `.apk` çıktısı alınabilecek tam Android Studio projesidir.

## APK Nasıl Üretilir?

### Yöntem 1: Android Studio ile (Bilgisayarda)
1. ZIP dosyasını bir klasöre çıkarın.
2. Android Studio'da **File > Open** ile `DersNotuApp` klasörünü açın.
3. Gradle senkronizasyonu tamamlandıktan sonra üst menüden **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçeneğine tıklayın.
4. Hazırlanan APK dosyası `app/build/outputs/apk/debug/app-debug.apk` konumunda oluşur; telefonunuza atıp kurabilirsiniz.

### Yöntem 2: GitHub Actions ile (Android Studio Kurmadan)
1. GitHub'da yeni bir depo (repository) oluşturun ve bu klasördeki tüm dosyaları (`.github/workflows/build-apk.yml` dahil) yükleyin.
2. Depodaki **Actions** sekmesine girin; derleme otomatik başlar (veya **Build Android Debug APK > Run workflow** butonuna basın).
3. İşlem tamamlandığında sayfanın altındaki **Artifacts** bölümünden `DersNotu-debug-apk` dosyasını indirip telefonunuza kurabilirsiniz.
