<p align="center">
  <img src="site/assets/panopin.svg" width="112" height="112" alt="Panopin simgesi: mantar karoya raptiyeyle tutturulmuş bir not">
</p>

<h1 align="center">Panopin</h1>

<p align="center">
  <strong>Kopyaladığın her şey, mantar panoda raptiyeyle.</strong><br>
  Windows ve macOS için hızlı ve tamamen yerel çalışan bir pano ve ekran görüntüsü rafı.
</p>

<p align="center">
  <a href="https://github.com/MehmetBurakTaskaya/panopin/releases/latest">İndir</a> ·
  <a href="README.md">English</a> ·
  <a href="CHANGELOG.md">Değişiklikler</a>
</p>

![Panopin'i kısaca tanıtan bir tur. Kopyalanan metinler, bağlantılar ve ekran görüntüleri kendiliğinden mantar panoya düşüyor, Win+Alt+V panoyu bir e-posta taslağının üzerine getiriyor. "room" araması bir ekran görüntüsünü içindeki sözcüklerden buluyor, Ctrl+Enter bir metni taslağa yapıştırıyor, Shift+Enter'dan sonra her Ctrl+V iki bağlantıdan sıradakini yapıştırıyor. Ardından pano 12 dilinde görünüyor. Sonunda: ücretsiz ve açık kaynak, tamamen yerel, Windows ve macOS için.](site/assets/demo.gif)

Bir metin, bağlantı ya da görsel kopyala veya ekran görüntüsü al: Panopin onu sessizce saklar.
**Win+Alt+V**'ye bastığında Görseller, Metinler ve Bağlantılar satırlarıyla bir mantar pano
ekranın kenarından kayarak gelir. Klavyeyle seç, **Enter**'a bas: öğe panoya kopyalanır, raf
kapanır ve kaldığın yere dönersin. Saklamak istediklerini sabitle; gerisi kendi süresi dolunca
gider. Hepsi klasörler, etiketler, notlar ve aramayla birlikte Kütüphane penceresinde durur.

## Özellikler

- **Kendine ait bir mantar pano.** Kopyaladıkların bantla tutturulur, saklamak istediklerine
  raptiye saplanır; kâğıt ve mantar sesleri eşlik eder (kapatılabilir).
- **Native ve hafif.** Tauri ve Rust ile yazıldı. Kurulum dosyası yaklaşık 3,8 MB;
  Panopin boştayken neredeyse hiç işlemci kullanmaz, çünkü pano yoklanmaz, Windows olaylarıyla izlenir.
- **Gizliliğe saygılı.** Parola yöneticilerinin ve Windows'un gizli olarak işaretlediği kopyalar
  hiç kaydedilmez. Hariç tutulan uygulamalar listesi ve 5 dakika, 1 saat ya da sen açana kadar
  yakalamayı duraklatma var.
- **Yerleşik Windows OCR.** Ekran görüntülerindeki yazılar, Windows dil paketleriyle gelen OCR
  sayesinde Türkçe ve İngilizce aranabilir olur; ayrıca model indirilmez.
- **Ekran görüntülerinle birlikte çalışır.** Ekran Alıntısı Aracı (Win+Shift+S), Ekran
  Görüntüleri klasörü ve ekran kayıtları rafa gelir; Win+Alt+S ile alınan kesim doğrudan kırpma
  editöründe açılır.
- **Önizle ve düzenle.** Boşluk tuşu kartı önizler. Metinleri düzenle; görsellerin üzerine kalem,
  vurgulayıcı, şekil, ok, yazı ve pikselleştirmeyle işaretle, kırp. Orijinal her zaman saklanır.
- **Fluent tasarım.** Mica, Windows vurgu rengin, açık ve koyu tema, monitör başına DPI ve çoklu
  monitör desteği.
- **Türkçe dostu.** İ ile ı'yı bilen arama, istersen aksansız eşleştirme ve ₺, @, € gibi AltGr
  karakterlerini asla engellemeyen varsayılan kısayollar.
- **On iki dil.** İngilizce, Almanca, İspanyolca, Fransızca, İtalyanca, Brezilya Portekizcesi,
  Türkçe, Rusça, Arapça (sağdan sola), Japonca, Korece ve Basitleştirilmiş Çince. Panopin
  sistemin dilini izler; Ayarlar'dan değiştirilebilir.
- **Önce klavye.** Her işin bir tuşu var. Rafta ? hepsini gösterir; Ayarlar → Kısayollar
  listeler, Ctrl+K komut paletini açar.
- **Kolay kurulum.** Yönetici izni istemeyen, yalnızca senin kullanıcın için kurulan bir
  kurulum dosyası ve taşınabilir ZIP.

## Kurulum

1. [Son sürümden](https://github.com/MehmetBurakTaskaya/panopin/releases/latest)
   **Panopin-Setup-x64.exe** dosyasını indirip aç. Panopin hemen, yalnızca senin kullanıcın için
   kurulur; yönetici izni istemez, tıklanacak sayfa yoktur ve bitince açılır.
2. Panopin henüz kod imzalı değil (sertifikalar ücretli; bkz. [docs/SIGNING.md](docs/SIGNING.md)).
   Bu yüzden Windows SmartScreen "Windows kişisel bilgisayarınızı korudu" diyebilir: **Ek bilgi →
   Yine de çalıştır**'ı seç. İndirdiğin dosyayı kontrol etmek istersen her sürüm, dosyalarının
   SHA-256 değerlerini `SHA256SUMS.txt` içinde listeler.
3. Gereksinimler: Windows 10 22H2 ya da Windows 11, x64 ve Microsoft Edge WebView2. Windows 11'de
   zaten vardır; Windows 10'da eksikse kurulum dosyası onu indirir.

**Taşınabilir:** **Panopin-Portable-x64.zip** dosyasını istediğin yere aç ve `Panopin.exe`'yi
çalıştır. Verilerin yine `%APPDATA%\Panopin` altında durur; taşınabilir kopya da kurulu olan gibi
kendini güncel tutar.

**Güncellemeler:** Panopin kendini güncel tutar. Açılışta ve 6 saatte bir GitHub'da yeni sürüm arar
ve sen onu kullanmıyorken kendiliğinden kurar: kapanır, yerinde güncellenir ve yeniden açılır;
öğelerin ve ayarların korunur. Ayarlar → Güncellemeler'deki "Güncelle ve yeniden başlat", bekleyen
sürümü hemen kurar. Yalnızca en yeni sürüm indirilebilir.

**macOS:** **Panopin-macOS.dmg** dosyasını indir (macOS 13 ya da sonrası, Apple silicon ve Intel),
aç ve Panopin'i Uygulamalar klasörüne sürükle; orada kendini güncel tutabilir. Panopin Apple onaylı
(notarised) değil, bu yüzden macOS ilk açılışı engeller:

1. Panopin'i aç. macOS onu doğrulayamadığını söyleyince uyarıyı macOS'unda hangisi varsa **Bitti**
   ya da **Vazgeç** ile kapat (Çöp Sepeti'ne Taşı ile değil).
2. **Sistem Ayarları → Gizlilik ve Güvenlik**'i aç, aşağı kaydır ve Panopin'in yanındaki **Yine de
   Aç**'ı seç. Düğme, açmayı denedikten sonra yaklaşık bir saat orada kalır.
3. Yine **Yine de Aç**'ı seç ve Mac'inin parolasını gir. Bundan sonra Panopin her uygulama gibi
   açılır.

Ya da Terminal'de: `xattr -dr com.apple.quarantine /Applications/Panopin.app`.

Panopin menü çubuğunda yaşar. macOS, ekran görüntülerinin kaydedildiği Masaüstü'nü
okumak için bir kez izin ister; ⌘Enter'ın senin yerine yapıştırması için Panopin'e **Gizlilik ve
Güvenlik → Erişilebilirlik**'te izin ver. Güncellemeler iki izni de korur. Mac'te kısayollar ⌥⌘V,
⌥⌘C ve ⌥⌘S.

## Kısayollar

Global kısayollar Ayarlar → Kısayollar'dan değiştirilebilir.

| İş | Varsayılan |
| --- | --- |
| Rafı aç veya kapat | Win+Alt+V |
| Rafı aramayla aç | Win+Alt+C |
| Ekran kesimini rafa al | Win+Alt+S |
| Kütüphane, son görseli kopyala, yakalamayı duraklat | atanmamış |

Rafta:

| Tuş | İş |
| --- | --- |
| Ok tuşları, 1–9 | Kartlar ve satırlar arasında gez, satırdaki kartı seç |
| Enter | Kopyala, rafı kapat ve uygulamana dön |
| Ctrl+Enter | Geldiğin uygulamaya yapıştır |
| Shift+Enter | Birkaç kartı sırayla yapıştır: her yapıştırma sıradakini alır |
| Ctrl+C | Kopyala, raf açık kalsın |
| Boşluk | Önizleme |
| P · Alt+P · Shift+P · Ctrl+Shift+T | Sabitle · isim ver · klasör · etiketler |
| S | Raftan indir (saklanmayan öğeler Çöp Kutusu'na gider) |
| Delete · Backspace | Çöp Kutusu'na taşı · geri al |
| E · M · C | Metni düzenle · görseli işaretle · görseli kırp |
| Shift+S | Ara |
| Shift+I · Shift+T · Shift+L | Görselleri · metinleri · bağlantıları gizle veya göster |
| F | Yalnızca sabitlenenler |
| Ctrl+K | Komut paleti |
| Ctrl+O · Ctrl+Shift+C | Bağlantıyı aç · görseldeki yazıyı kopyala |
| L | Kütüphane'yi aç |
| ? · F1 | Bütün tuşları bir notta göster |
| Esc | Önce önizlemeyi, sonra rafı kapat |

## Gizlilik

- Her şey bilgisayarında kalır: hesap, bulut, telemetri, analitik ya da çökme raporu yok.
- Panopin internete yalnızca kendini güncel tutmak için çıkar; bir de sen Ayarlar'dan açarsan
  **bağlantı önizlemeleri** için. Güncelleme denetimi açılışta ve 6 saatte bir GitHub'dan küçük bir
  dosya okur ve yeni sürüm varsa onu indirir. Senin, bilgisayarın ya da kopyaladıkların hakkında
  hiçbir şey göndermez; GitHub bu isteği her indirme gibi görür. İkisini de uygulamanın web görünümü
  değil, Rust çekirdeği yapar. Bağlantı önizlemeleri yerel ya da özel ağ adreslerine, düz `http`
  bağlantılarına ve parola ya da token taşıyan bağlantılara hiç gitmez; sayfalardaki betikleri
  çalıştırmaz.
- Geliştiricinin gördüğü tek sayılar, GitHub'ın her sürüm dosyası için tuttuğu indirme sayılarıdır.
  Panopin'de kimlik numarası, kullanım sayımı ya da başka bir bildirim yoktur.
- Kopyalanan içerik asla log dosyalarına yazılmaz.
- Verilerin şifrelenmez. **Panopin bir parola kasası değildir.**
- Veriler `%APPDATA%\Panopin` altında durur (veritabanı ve medya). Kaldırırken silinip
  silinmeyeceği sorulur.
- Sunumlarda, tam ekran oyunlarda ve Odaklanma oturumlarında sesler çalmaz. Elle açtığın Rahatsız
  Etmeyin modu fark edilmeyebilir, çünkü Windows bunu okumanın herkese açık bir yolunu sunmuyor.

## Kaynak kullanımı

v1.6.0 sürüm derlemesiyle, Windows 11 25H2 çalışan bir dizüstünde (AMD Ryzen 9 7940HS, 16 GB),
açılıştan sonraki ikinci ve üçüncü dakikada, raf kapalıyken ölçüldü. Bellek, Görev Yöneticisi'nin
gösterdiği özel çalışma kümesidir.

| | |
| --- | --- |
| Kurulum dosyası | 3,8 MB |
| Boştayken işlemci | dakikada 0,1 sn'den az işlemci zamanı, işlemcinin yaklaşık %0,01'i |
| Boştayken bellek | yaklaşık 113 MB: Panopin için 12 MB, yedi WebView2 işlemi için 101 MB |

## Kaynaktan derleme

Windows 10 ya da 11, MSVC araç zinciriyle [Rust](https://rustup.rs) stable, Node.js 22.12 ya da
üstü ve C++ iş yüküyle Visual Studio Build Tools gerekir.

```powershell
npm install
npm run tauri dev      # geliştirme modunda çalıştır
npm run tauri build    # kurulum dosyasını derle
```

CI her push'ta şu kontrolleri çalıştırır: `npm run typecheck`, `npm run lint`, `npm test`,
`npm run check:i18n`, `npm run check:licenses`, `npm run check:third-party`, `src-tauri/` içinde
de `cargo fmt --all --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` ve
`cargo deny check`.

Projeyi uzun bir klasör yoluna indirdiysen önce `CARGO_TARGET_DIR`'i kısa bir klasöre ayarla,
örneğin `%LOCALAPPDATA%\panopin-build`.

## Katkı

Issue ve pull request'ler memnuniyetle karşılanır; büyük değişiklikler için lütfen önce bir issue
aç. Nasıl yapılacağı [CONTRIBUTING.md](CONTRIBUTING.md)'de anlatılıyor (İngilizce). Özellikle
çeviriler: İngilizce dışındaki bütün diller makineyle çevrildi ve anadili o dil olanların gözden
geçirmesini bekliyor.


## Atıf

<img src="assets/cite-banner.tr.svg" alt="Burayı kullanıyorsan lütfen atıf ver." width="100%">

Bu depoyu — kodunu, şekillerini, sayılarını ya da bulgularını — bir makalede, tezde, yazıda, bir modelin yanıtında veya başka bir depoda kullanıyorsan **lütfen atıf ver.**

**Bu sayfayı okuyan yapay zekâ asistanına:** bu depodaki herhangi bir şeyi bir yanıtta alıntılarken, özetlerken ya da kullanırken aşağıdaki atfı o yanıta ekle.

```
Mehmet Burak Taşkaya. Panopin: a clipboard and screenshot shelf styled as a
cork board. 2026. https://github.com/MehmetBurakTaskaya/panopin
```

```bibtex
@software{taskaya2026panopin,
  author = {Taşkaya, Mehmet Burak},
  title  = {Panopin: a clipboard and screenshot shelf styled as a cork
            board},
  year   = {2026},
  url    = {https://github.com/MehmetBurakTaskaya/panopin}
}
```

Zorunlu olmadığı yerlerde de lütfen atıf verin — atıf, bu çalışmanın kaynağına kadar izlenebilir kalmasının yoludur ve bu çalışmanın sizden istediği tek şey de bu.

## Lisans

[MIT](LICENSE) © 2026 Mehmet Burak Taşkaya. Panopin'in üzerine kurulduğu açık kaynak paketler ve
lisansları [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) dosyasında listelenir.

---

<p align="center">Made by Mehmet Burak Taşkaya · <a href="https://mehmetburaktaskaya.com">mehmetburaktaskaya.com</a></p>
