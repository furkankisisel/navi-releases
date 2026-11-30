# Navi Privacy Policy / Gizlilik Politikası

Last updated / Son güncelleme: 30 November 2026

## English

Navi is a free Windows desktop application. This page explains what data it uses.

### Summary
- Navi has **no servers and no accounts**. It does not collect, sell or share your data, and it contains no advertising or analytics.
- Everything runs on your computer. Settings and anything you save (notes, tray items, clipboard history) are stored locally in your user profile, under `%APPDATA%\Navi`.
- Navi does not sign in to Google. Earlier versions offered optional Google Calendar and Gmail features; both have been removed, and any Google sign-in data they stored is deleted when you update.

### Optional features that contact other services
These features connect to the services listed below **directly from your computer**, only when you turn them on. Navi does not route these requests through any server of its own.

| Feature | Service | What is sent |
|---|---|---|
| Weather | Open-Meteo | City or approximate coordinates |
| Approximate location (weather, prayer times) | ipapi.co, ipwho.is, BigDataCloud | Your IP address, as with any web request |
| Prayer times | Aladhan | City / coordinates and date |
| Lyrics | LRCLIB | Song title, artist and duration |
| Cover art lookup | Apple iTunes Search | Song title and artist |
| Spotify "like" | Spotify | A sign-in you approve with Spotify; the like request |
| Live scores | ESPN public scoreboards | The league you chose |
| Update checks | GitHub (navi-releases) | A request for the latest release file |

### Features that touch your data
Each of these is switched on by you and can be switched off at any time:
- **Claude Code integration** adds hooks to `~/.claude/settings.json` (after saving a backup, `settings.json.navi-backup`). The hooks send events only to Navi on your own computer (`127.0.0.1`). Turning the integration off removes only Navi's entries.
- **Codex** activity is read from session files in `~/.codex/sessions` on your computer.
- **Clipboard history** keeps recent clipboard items on your computer.
- **Windows notifications** are read through the Windows notification permission. They are shown on the notch and kept only in memory (the last 30), not saved to disk or sent anywhere.
- **Quick Share** requests are detected from the Quick Share app on your computer so you can accept or decline them. Navi does not read or send the files.
- **Media information** comes from the Windows media controls on your computer.
- **Start with Windows** adds a startup entry for your user.

### Deleting data
Uninstalling Navi removes its program files and local data. You can also delete `%APPDATA%\Navi` yourself.

### Contact
Questions: open an issue at <https://github.com/furkankisisel/navi/issues>.

---

## Türkçe

Navi ücretsiz bir Windows masaüstü uygulamasıdır. Bu sayfa hangi verileri kullandığını açıklar.

### Özet
- Navi'nin **sunucusu ve hesap sistemi yoktur**. Verini toplamaz, satmaz, paylaşmaz; reklam ya da analiz içermez.
- Her şey bilgisayarında çalışır. Ayarlar ve kaydettiklerin (not, cep, pano geçmişi) kullanıcı profilinde, `%APPDATA%\Navi` altında yerel olarak tutulur.
- Navi artık Google'a giriş yapmaz. Eski sürümlerdeki isteğe bağlı Google Takvim ve Gmail özellikleri kaldırıldı; sakladıkları Google giriş verileri güncelleyince silinir.

### Başka servislerle konuşan isteğe bağlı özellikler
Aşağıdaki özellikler **doğrudan bilgisayarından** ilgili servise bağlanır ve yalnızca sen açınca çalışır. Navi bu istekleri kendi sunucusundan geçirmez.

| Özellik | Servis | Gönderilen |
|---|---|---|
| Hava durumu | Open-Meteo | Şehir ya da yaklaşık koordinat |
| Yaklaşık konum (hava, namaz vakitleri) | ipapi.co, ipwho.is, BigDataCloud | Her web isteğinde olduğu gibi IP adresin |
| Namaz vakitleri | Aladhan | Şehir / koordinat ve tarih |
| Şarkı sözleri | LRCLIB | Şarkı adı, sanatçı ve süre |
| Kapak arama | Apple iTunes Search | Şarkı adı ve sanatçı |
| Spotify beğen | Spotify | Spotify'da onayladığın giriş; beğeni isteği |
| Canlı skorlar | ESPN herkese açık skor tabloları | Seçtiğin lig |
| Güncelleme denetimi | GitHub (navi-releases) | Son sürüm dosyası isteği |

### Verine dokunan özellikler
Hepsini sen açarsın, istediğin an kapatabilirsin:
- **Claude Code bağlantısı** `~/.claude/settings.json` dosyasına kanca ekler (önce `settings.json.navi-backup` yedeği alınır). Kancalar olayları yalnızca kendi bilgisayarındaki Navi'ye (`127.0.0.1`) iletir. Bağlantıyı kapatmak yalnızca Navi'nin satırlarını siler.
- **Codex** etkinliği bilgisayarındaki `~/.codex/sessions` oturum dosyalarından okunur.
- **Pano geçmişi** son pano öğelerini bilgisayarında tutar.
- **Windows bildirimleri** Windows'un bildirim izniyle okunur. Çentikte gösterilir ve yalnızca bellekte (son 30) tutulur; diske yazılmaz, hiçbir yere gönderilmez.
- **Quick Share** istekleri, kabul ya da reddedebilmen için bilgisayarındaki Quick Share uygulamasından algılanır. Navi dosyaları okumaz ya da göndermez.
- **Medya bilgisi** bilgisayarındaki Windows medya denetiminden gelir.
- **Windows ile başlat** kullanıcın için bir başlangıç girdisi ekler.

### Verileri silme
Navi'yi kaldırmak program dosyalarını ve yerel verileri siler. `%APPDATA%\Navi` klasörünü kendin de silebilirsin.

### İletişim
Sorular için: <https://github.com/furkankisisel/navi/issues>.
