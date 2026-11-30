<div align="center">

<img src="docs/logo.png" alt="Navi" width="112" height="112">

# Navi

**Windows için bir Dynamic Island.**
Müzik, yapay zekâ kodlama ajanları, sistem durumu, bildirimler ve hızlı araçlar; ekranın üstündeki küçük bir çentikte.

[![Son sürüm](https://img.shields.io/github/v/release/furkankisisel/navi-releases?label=indir&color=7c5cff&style=flat-square)](https://github.com/furkankisisel/navi-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-0b84f3?style=flat-square)](#gereksinimler)
[![Diller](https://img.shields.io/badge/dil-11-2ea44f?style=flat-square)](#diller)
[![Lisans](https://img.shields.io/badge/lisans-ücretsiz%20(tescilli)-lightgrey?style=flat-square)](LICENSE.txt)

[**İndir**](https://github.com/furkankisisel/navi-releases/releases/latest) · [Özellikler](#özellikler) · [Gizlilik](#gizlilik) · [SSS](#sık-sorulan-sorular) · [English](README.md)

<br>

<img src="docs/screenshots/ai-permission.png" alt="Navi, Claude Code izin isteğini gösteriyor" width="860">

</div>

<br>

Navi ekranın üstünde, küçük bir maskotu olan bir çentik olarak durur. Üzerine gelince ya da <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Boşluk</kbd> ile açılır ve küçük bir panele dönüşür. İşin yokken yolundan çekilir; oyunlarda ve tam ekran uygulamalarda tamamen gizlenir.

## Canlı hissettirir

Navi basit bir durum çubuğu değil. Bilgisayarında olanlara küçük animasyonlarla tepki verir; bir bakışta anlaşılır.

<div align="center">

<img src="docs/media/ai.gif" alt="Claude Code ve Codex çalışırken, izin isterken ve bitirirken" width="720">

**Yapay zekâ ajanların, bir bakışta.** Çalışıyor, iznini bekliyor, bitti.

<br>

<img src="docs/media/goal.gif" alt="Konfetili gol kutlaması" width="720">

**Gol!** Bir maçı canlı takip et (isteğe bağlı). Takımın gol atınca çentik skor tabelası ve takım renkleriyle kutlamaya geçer.

<img src="docs/media/goalopp.gif" alt="Rakip golü" width="720">

Rakip mi attı? Daha sessiz, daha mahzun bir hâli var.

<br>

<img src="docs/media/music.gif" alt="Şarkı sözleri ve dalga çizgisiyle müzik" width="720">

**Eşzamanlı şarkı sözleriyle müzik** ve canlı dalga.

<br>

<img src="docs/media/qsdrop.gif" alt="Masaüstünden bir dosyayı çentikteki Quick Share kutusuna sürükleme" width="760">

**Sürükleyerek gönder.** Masaüstünden bir dosyayı çentiğe sürükle. Cep açılır; **Quick Share** kutusuna bırakırsan Google Quick Share'e devredilir, telefonu orada seçersin; cebe bırakırsan sonra kullanmak üzere saklanır.

<br>

<img src="docs/media/quickshare.gif" alt="PIN ile Quick Share isteği, kabul ve alındı bildirimi" width="720">

**Quick Share, doğrudan çentikten.** İstek PIN'iyle gelir, tek tıkla kabul ya da reddedersin; dosyalar gelince çentik haber verir.

<br>

<img src="docs/media/focuspill.gif" alt="Hapta duraklat ve bitir düğmeli odak sayacı" width="720">

**Hapta odak sayacı.** Hiçbir şey açmadan duraklat, devam et ya da bitir; sayaç işlerken çalışmaya devam et.

<br>

<img src="docs/media/focustab.gif" alt="Hazır süreler, mola kipi ve kronometreli odak sekmesi" width="760">

**Odak, mola ve kronometre.** Hazır ya da özel süreler, mola sayacı ve tur kaydeden kronometre; hepsi tek sekmede.

<br>

<img src="docs/media/alerts.gif" alt="Şarj, düşük pil ve yanan bellek" width="720">

**Güç ve bellek uyarıları.** Şarjda, pil bitmek üzere ve "bellek yanıyor": gözlerden alev çıkar.

<br>

<img src="docs/media/forms.gif" alt="Yüzen hap, yapışık çentik, top ve ip" width="720">

**Dört biçim ve bir ip.** Yüzen hap, yapışık çentik, yuvarlak top, yapışık top. İpi çek, Navi saklansın; bir daha çek, geri gelsin.

<br>

<img src="docs/media/eyes.gif" alt="Farklı renklerde dört göz biçimi" width="720">

**Dört göz biçimi, her renk.** Siperlik, yuvarlak, piksel ve kedi.

<br>

<img src="docs/media/extras.gif" alt="Ses, ekran görüntüsü bildirimi, sersemlemiş ve uykulu maskot" width="720">

**Küçük ayrıntılar.** Ses çubuğu, ekran görüntüsü bildirimi, beş kez dürtünce sersemleyen, bir süre bir şey olmazsa uyuklayan Navi.

</div>

## Özellikler

### Claude Code ve Codex, canlı

Yapay zekâ ajanlarının ne yaptığını pencere değiştirmeden izle.

- Hangi dosyanın okunduğunu ya da düzenlendiğini, hangi komutun çalıştığını gör.
- **İzin isteklerini çentikten onayla ya da reddet**; istersen terminale geri gönder. Hiçbir şey yapmazsan soru kendiliğinden terminale döner.
- İş bitince ses ve renk değişimiyle haber al; değişen dosyaları ve cevabın tamamını gör.
- 5 saatlik kullanım limitini bir halkada takip et.
- Oturuma yeni bir mesaj yaz ya da üzerine dosya bırak.

<div align="center">
<img src="docs/screenshots/ai-done.png" alt="Biten Claude Code ve Codex oturumları" width="720">
</div>

### Her oynatıcıyla çalışan müzik

- Spotify, tarayıcılar (YouTube, SoundCloud…), VLC ve Windows medya denetimini kullanan her şey için oynat, duraklat, ileri, geri ve ilerleme çubuğu. Hesap gerekmez.
- Kapak, ilerleme çizgisi ve isteğe bağlı eşzamanlı şarkı sözleri.
- Spotify'da çalan şarkıyı çentikten beğen.

<div align="center">
<img src="docs/screenshots/music.png" alt="Müzik sekmesi" width="720">
</div>

### Kaynaklar ve onları tüketen uygulamalar

- İşlemci, bellek, ekran kartı, disk, ağ ve pil tek bakışta.
- Bir karta tıkla, uygulamalar o kaynağa göre sıralansın; **tek tıkla görevi sonlandır**.
- Windows'un kendi kullanım geçmişinden ölçülen uygulama başına pil etkisi.

<div align="center">
<img src="docs/screenshots/resources.png" alt="Kaynaklar sekmesi" width="720">
</div>

### Ve daha fazlası

| | |
|---|---|
| **Cep** | Dosyaları çentiğe bırakıp sakla, sonra geri sürükle. |
| **Pano geçmişi** | Son kopyalanan metinler ve görüntüler, tek tıkla geri yapıştır. |
| **Hızlı not, odak sayacı, kronometre** | Özel süreler ve mola hatırlatması. |
| **Quick Share** | Gelen Google Quick Share isteklerini PIN ile gör, çentikten kabul et ya da reddet. |
| **Windows bildirimleri** | İsteğe bağlı. Bildirimler çentikte kısa süre görünür; kaçırdıkların zil menüsünde kalır, Rahatsız Etme var. |
| **Ekran görüntüsü** | Tek dokunuşla ekran kırpma. |
| **Cihazlar** | Bluetooth cihaz pilleri, ses ve parlaklık çubukları. |
| **Kısayollar** | Uygulama, dosya, klasör ve web siteleri; gerçek simgeleriyle. |
| **Namaz vakitleri** | İsteğe bağlı günlük vakitler, geri sayım ve kerahat vakitleri. |
| **Hava durumu ve canlı skor** | İsteğe bağlı. |
| **Komut çubuğu** | Uygulama aç, sekme değiştir, web'de ara. |
| **Maskot** | Ruh halleri, kıyafetler ve renkler. Göz kırpar, müzikle dans eder, dürtünce tepki verir. |

### Yolunda durmayacak şekilde tasarlandı

- Altı hap konumu, yuvarlak "top" biçimi ve çentiği gizleyip gösteren bir ip.
- Tam ekran uygulamalarda gizlenir; **Oyun modu** her şeyi gizler.
- Ana sayfayı sürükle-bırak düzenleyiciyle düzenle, görmek istediğin sekmeleri seç, sekme profilleri tut.
- Düşük bellek modu varsayılan açık: uygulamanın tamamı yaklaşık 200 MB çalışır, boştayken hiçbir animasyon işlemciyi uyandırmaz.
- Navi'nin seslerini tepsiden, çentik menüsünden ya da ayarlardan kapat.

## Gereksinimler

- Windows 10 veya 11 (64 bit)
- Claude Code ve Codex özellikleri için bu araçların aynı bilgisayarda kurulu olması gerekir

## Kurulum

1. [Son sürümden](https://github.com/furkankisisel/navi-releases/releases/latest) `Navi-Kurulum-<sürüm>.exe` dosyasını indir.
2. Çalıştır. Yönetici izni gerekmeden, yalnızca bulunduğun kullanıcı için kurulur.
3. Yeni sürüm çıkınca Navi kendini günceller.

> Kurulum dosyası henüz kod imzalı olmadığından **Windows SmartScreen** "Windows bilgisayarınızı korudu" uyarısı gösterebilir. **Ek bilgi → Yine de çalıştır** seçeneğini kullan.

## Gizlilik

Navi'nin sunucusu ve hesap sistemi yoktur. Veri toplamaz, satmaz.

- Her şey bilgisayarında çalışır. İsteğe bağlı özellikler (hava durumu, namaz vakitleri, şarkı sözleri, kapak, Spotify, spor skorları, güncelleme kontrolü) yalnızca sen açınca, doğrudan kendi herkese açık servisleriyle konuşur.
- Verine dokunan özellikler önce sorar: pano geçmişi, Windows bildirimleri, Windows ile başlatma ve Claude Code bağlantısı isteğe bağlıdır. Claude Code bağlantısı, kancaları eklemeden önce `~/.claude/settings.json` dosyasının yedeğini alır; kapatınca yalnızca kendi satırlarını siler.

Tamamı için [Gizlilik Politikası](PRIVACY.md).

## Diller

Türkçe, İngilizce, Almanca, İspanyolca, Fransızca, Rusça, Arapça (sağdan sola ayarlar), Hintçe, Japonca, Çince ve Azerice.

## Klavye kısayolları

| Kısayol | İşlev |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Boşluk</kbd> | Çentiği aç / kapat |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F10</kbd> | Oyun modu (her şeyi gizler) |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F11</kbd> | Ekran kırpma |
| <kbd>Esc</kbd> | Çentiği kapat |

Kısayollar Ayarlar'dan değiştirilebilir.

## Sık sorulan sorular

**Ücretsiz mi?** Evet. Neye izin verildiği için [lisansa](LICENSE.txt) bak.

**Kaynak kodu açık mı?** Hayır. Kurulum dosyaları bu deponun [Releases](https://github.com/furkankisisel/navi-releases/releases) bölümünde yayınlanır; belgeler ve sorun takibi [furkankisisel/navi](https://github.com/furkankisisel/navi) deposundadır.

**Çentik pencerelerimin önüne geçer mi?** İple gizleyebilirsin; tam ekran uygulamalarda kendiliğinden gizlenir. Kapalıyken yolunda durmaz.

**Bilgisayarımı yavaşlatır mı?** Hafif olacak şekilde yapıldı: sistem işlerini Rust ile yazılmış küçük bir yerel yardımcı (yaklaşık 7 MB) yapar, boştayken hiçbir şey animasyon oynatmaz.

**AirDrop çalışır mı?** Hayır, Windows buna izin vermiyor. Google Quick Share isteklerini çentikten kabul edebilirsin.

**Hatayı nereye bildirebilirim?** [Sorun aç](https://github.com/furkankisisel/navi/issues/new/choose).

## Destek

- Hata bildirimi ve fikirler: [Issues](https://github.com/furkankisisel/navi/issues)
- Güvenlik: [SECURITY.md](https://github.com/furkankisisel/navi/blob/main/SECURITY.md)
- Sürüm notları: [CHANGELOG.md](https://github.com/furkankisisel/navi/blob/main/CHANGELOG.md)

## Lisans

Navi ücretsizdir, © 2026 furkankisisel, tüm hakları saklıdır. Bkz. [LICENSE](LICENSE.txt).
