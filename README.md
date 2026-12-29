# Tekel Kasa

Tekel bayi ve büfeler için kasa programı. Güncel sürüm: **0.9.6** (29.12.2026)

## [Kurulum dosyasını indir (TekelKasa-Kurulum.zip, 36 MB)](https://github.com/a1mond-dev/tekel-kasa-surum/raw/main/TekelKasa-Kurulum.zip)

Yukarıdaki bağlantı her zaman son sürümü indirir. Listedeki `TekelKasa-0.x.x.zip` dosyaları kurulum için değildir, programın kendi güncellemesi içindir.

## Kurulum
Windows 10 ya da 11 (64 bit) gerekir. Yönetici izni gerekmez.

1. İnen zip dosyasına sağ tıklayın, **Tümünü ayıkla** deyin.
2. Çıkan **TekelKasa** klasörünü **C:** sürücüsüne kopyalayın. `C:\TekelKasa` klasörünü açınca `node.exe` ve `kasa.js` görünmeli. İç içe iki TekelKasa klasörü olmasın.
3. Klavyede **Windows + R**'ye basın, şu satırı yapıştırıp Enter'a basın:

```
C:\TekelKasa\node.exe C:\TekelKasa\kasa.js
```

4. Kasa penceresi açılır. İşletme adını, adınızı ve bir PIN yazın. **PIN'i unutmayın.**
5. Masaüstüne ve Başlat menüsüne **Tekel Kasa** simgesi eklenir. Bundan sonra kasa Windows açılınca arka planda kendiliğinden başlar, simge penceresini açar.

## İlk ayarlar
1. **Ürünler → Excel'den al** ile ürün listenizi aktarın ya da **Sayım / Hızlı giriş** ile barkod okutarak girin.
2. **Ayarlar → Yedek:** İkinci yedek klasörü olarak USB bellek ya da Google Drive klasörü seçin.
3. **Ayarlar → Gün sonu e-postası:** İsterseniz gün sonu özetini e-postayla alın.

## Güncelleme
Program yeni sürümü kendisi bulur. Menüde **Güncelleme var** çıkınca basın; önce yedek alınır, kayıtlarınız korunur. Zip'i yeniden indirmeniz gerekmez.

Düğme çalışmazsa: **Ayarlar → Programı kapat** deyin, kurulum dosyasını yeniden indirip TekelKasa klasörünü eskisinin üstüne kopyalayın ("Değiştir"), sonra 3. adımdaki komutu çalıştırın.

## Sorun olursa
| Sorun | Çözüm |
|---|---|
| Masaüstü simgesi engelleniyor | Başlat menüsündeki **Tekel Kasa** simgesini deneyin. O açılırsa sağ tıklayıp **Dosya konumunu aç** deyin, simgeyi masaüstüne kopyalayın. |
| "Programı kapat" dedikten sonra simge açılmıyor | 3. adımdaki komutu çalıştırın ya da bilgisayarı yeniden başlatın. |
| Windows "dosya bulunamadı" diyor | Klasörün yeri yanlış. `C:\TekelKasa\node.exe` dosyası olmalı. |
| Başka bir hata | Ekranın fotoğrafını programı size veren kişiye gönderin. |

## Kayıtlarınız nerede?
Yalnızca kendi bilgisayarınızda, `%APPDATA%\Tekel Kasa` klasöründe. Bu klasörü silmeyin. `C:\TekelKasa` silinse bile kayıtlar durur.

Sürümlerde neler değişti: [SURUMLER.md](SURUMLER.md)
