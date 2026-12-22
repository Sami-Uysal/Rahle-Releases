# Rahle Releases

**Rahle** için yayın deposu. Rahle, Şamile kitaplarını okumak ve içlerinde aramak için bir programdır.

Burada kaynak kod yoktur. Depo yalnız derlenmiş programları barındırır; Rahle yeni sürümü buradan öğrenir.

## Yayınlardaki dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `Rahle-Kurulum.exe` | Windows kurulumu. Bilgisayara kurar veya flash belleğe taşınabilir kopya koyar |
| `rahle.exe` | Windows programının kendisi; otomatik güncelleme bunu indirir |
| `Rahle-android.apk` | Android |
| `Rahle-linux-x64.tar.gz` | Linux (x64) |
| `Rahle-macos.zip` | macOS (Apple Silicon ve Intel) |
| `Rahle-ios.ipa` | iPhone (imzasız) |
| `surum.txt` | Son sürümün numarası; otomatik güncelleme bunu okur |

## Otomatik güncelleme

1. Windows'ta Rahle açılırken son yayının numarasına bakar.
2. Yenisi varsa arka planda indirir ve imzasını denetler.
3. Yeni sürüm, program yeniden başlayınca açılır.

Flash bellekteki kopya da böyle güncellenir. Android, Linux, macOS ve iPhone'da yeni sürüm elle kurulur.

## İlk açılış

**Windows:** "Windows bilgisayarınızı korudu" uyarısı çıkarsa "Ek bilgi", sonra "Yine de çalıştır" seçilir.

**macOS:** `Rahle.app` Uygulamalar klasörüne taşındıktan sonra Terminal'de bir kez:

```bash
xattr -dr com.apple.quarantine /Applications/Rahle.app
```
