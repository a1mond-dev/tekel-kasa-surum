# SoftBY Akıllı Kasa ve Stok Programı

Tekel bayi, büfe ve marketler için kasa, stok ve veresiye programı. Güncel sürüm: **0.30.0** (01.01.2027)

## [Kurulum dosyasını indir (TekelKasa-Kurulum.zip, 36 MB)](https://github.com/a1mond-dev/tekel-kasa-surum/raw/main/TekelKasa-Kurulum.zip)

Yukarıdaki bağlantı her zaman son sürümü indirir. Listedeki `TekelKasa-0.x.x.zip` dosyaları kurulum için değildir, programın kendi güncellemesi içindir.

## Kurulum
Windows 10 ya da 11 (64 bit) ve internet gerekir. İki yol vardır, sonuç aynıdır.

### Kolay yol: tek satır
1. Klavyede **Windows + R**'ye basın, şu satırı kopyalayıp yapıştırın, Enter'a basın:

```
cmd /c "md C:\TekelKasa & curl -fLo "%TEMP%\k.zip" https://github.com/a1mond-dev/tekel-kasa-surum/raw/main/TekelKasa-Kurulum.zip && tar -xf "%TEMP%\k.zip" -C C:\TekelKasa --strip-components 1 && C:\TekelKasa\node.exe C:\TekelKasa\kasa.js || pause"
```

2. Siyah pencerede indirme ilerler (yaklaşık 36 MB), bitince kasa kendiliğinden açılır. İşletme adını, adınızı ve bir PIN yazın. **PIN'i unutmayın.** İçeri girince ya ikinci bir yönetici ekleyin (Ayarlar → Kullanıcılar) ya da **Ayarlar → Kurtarma kodu oluştur** deyip kodu evde saklayın; ikisi de yoksa unutulan PIN açılamaz.
3. Masaüstüne ve Başlat menüsüne **SoftBY** simgesi eklenir. Bundan sonra kasa Windows açılınca arka planda kendiliğinden başlar, simge penceresini açar.

Siyah pencerede hata yazıp beklerse ikinci yolu kullanın. Bu satır ilk kurulum içindir; program kuruluysa **Güncelleme** bölümüne bakın.

### İkinci yol: zip dosyasıyla
1. Yukarıdaki kurulum dosyasını indirin. İnen zip dosyasına sağ tıklayın, **Tümünü ayıkla** deyin.
2. Çıkan **TekelKasa** klasörünü **C:** sürücüsüne kopyalayın. `C:\TekelKasa` klasörünü açınca `node.exe` ve `kasa.js` görünmeli. İç içe iki TekelKasa klasörü olmasın.
3. Klavyede **Windows + R**'ye basın, şu satırı yapıştırıp Enter'a basın:

```
C:\TekelKasa\node.exe C:\TekelKasa\kasa.js
```

4. Kasa penceresi açılır. İşletme adını, adınızı ve bir PIN yazın. **PIN'i unutmayın.** İçeri girince ya ikinci bir yönetici ekleyin (Ayarlar → Kullanıcılar) ya da **Ayarlar → Kurtarma kodu oluştur** deyip kodu evde saklayın; ikisi de yoksa unutulan PIN açılamaz.
5. Masaüstüne ve Başlat menüsüne **SoftBY** simgesi eklenir.

Kurulum klasörü ve kayıt klasörü programın ilk adıyla, **Tekel Kasa** olarak kalmıştır; aynı programdır. Eski sürümlerden kalan **Tekel Kasa** simgesinin adı güncellemeyle **SoftBY** olur.

## İlk ayarlar
1. **Ürünler → Diğer işlemler → Excel'den al** ile ürün listenizi aktarın ya da **Sayım / Hızlı giriş** ile barkod okutarak girin.
2. **Ayarlar → Yedek:** İkinci yedek klasörü olarak USB bellek ya da Google Drive klasörü seçin.
3. **Ayarlar → Gün sonu e-postası:** İsterseniz gün sonu özetini e-postayla alın.
4. **Ayarlar → İşletme ve fiş:** "Deneme fişi bas" ile yazıcıyı deneyin.

Ana sayfadaki **İlk kurulum** kartı kalanları gösterir. Kullanım kılavuzu programın içinde, menüdeki **Yardım** düğmesindedir.

## Güncelleme
Program yeni sürümü kendisi bulur. Menüde **Güncelleme var** çıkınca basın; önce yedek alınır, kayıtlarınız korunur. Zip'i yeniden indirmeniz gerekmez.

Düğme çalışmazsa: **Ayarlar → Programı kapat** deyin, kurulum dosyasını yeniden indirip TekelKasa klasörünü eskisinin üstüne kopyalayın ("Değiştir"), sonra Windows + R'ye `C:\TekelKasa\node.exe C:\TekelKasa\kasa.js` yazıp Enter'a basın.

## Yeni bilgisayara taşıma
1. Eski bilgisayarda **Ayarlar → Yedek → Şimdi yedekle** deyin. İkinci yedek klasörünü (USB bellek ya da Google Drive) yeni bilgisayara takın veya açın.
2. Yeni bilgisayara programı yukarıdaki gibi kurun. İlk ekranda ad ve PIN yazmak yerine **Yedeğim var, geri yükle**'ye basın, yedeği seçin.
3. Eski PIN'inizle girin. E-posta şifresini Ayarlar'dan yeniden yazın.

Eski bilgisayar açılmıyorsa ikinci yedek klasöründeki en yeni yedek kullanılır. Bu yüzden ikinci klasörü mutlaka seçin.

## Sorun olursa
| Sorun | Çözüm |
|---|---|
| Güncellemeden sonra masaüstünde eski logo görünüyor | Bilgisayarı yeniden başlatın. Windows simgeyi bir süre eski hâliyle hatırlayabilir; program yine çalışır. |
| Masaüstü simgesi engelleniyor | Başlat menüsündeki **SoftBY** simgesini deneyin. O açılırsa sağ tıklayıp **Dosya konumunu aç** deyin, simgeyi masaüstüne kopyalayın. |
| "Programı kapat" dedikten sonra simge açılmıyor | Windows + R'ye `C:\TekelKasa\node.exe C:\TekelKasa\kasa.js` yazıp Enter'a basın ya da bilgisayarı yeniden başlatın. |
| Windows "dosya bulunamadı" diyor | Klasörün yeri yanlış. `C:\TekelKasa\node.exe` dosyası olmalı. |
| "Kayıt dosyası bulunamadı" ya da "Veritabanı dosyası bozulmuş" ekranı | Hiçbir şeyi silmeyin. Listeden son satışı en güncel olan yedeği seçin. |
| Başka bir hata | Program açılıyorsa **Ayarlar → Yardım ve destek → Destek dosyası indir** deyin. Bu dosyayı ve ekranın fotoğrafını programı size veren kişiye gönderin. |

## Kayıtlarınız nerede?
Yalnızca kendi bilgisayarınızda, `%APPDATA%\Tekel Kasa` klasöründe. Bu klasörü silmeyin. `C:\TekelKasa` silinse bile kayıtlar durur.

Sürümlerde neler değişti: [SURUMLER.md](SURUMLER.md)

Hazır barkod kataloğu [Open Food Facts](https://world.openfoodfacts.org) verisinden türetilmiştir ve [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) lisanslıdır: paketteki `program/katalog.tsv`.
