# LifeOS paket deposu

Bu depoda kod yoktur. LifeOS Linux'un kendi uygulamalarının imzalı pacman paketleri
[**depo**](https://github.com/07erkanoz/lifeos-depo/releases/tag/depo) sürümündeki dosyalardır; 08.11.2026'dan beri
aynı dosyalar `https://paket.lifeos.com.tr/paket` adresinde (Cloudflare R2) de durur.
Paketler LifeOS'un iş akışı tarafından derlenir ve LifeOS paket anahtarıyla imzalanır. Her paketin en yeni üç
sürümü depoda kalır. ISO da bu depodaki iş akışıyla derlenir (`iso-…` sürümleri).

LifeOS'ta hazır gelir. Elle eklemek için `/etc/pacman.conf`:

```ini
[lifeos]
SigLevel = Required DatabaseRequired
Server = https://paket.lifeos.com.tr/paket
Server = https://github.com/07erkanoz/lifeos-depo/releases/download/depo
```

Anahtar `lifeos-keyring` paketiyle gelir. İmzasız ya da başka anahtarla imzalanmış hiçbir paket kurulmaz.

## Paketler

LifeOSLinux'taki `packaging/` klasöründeki her paket, sürümü yükseltilince "Otomatik yayın" ile buraya gelir (08.12.2026: 62 paket klasörünün hepsi "depo" sürümünde). Tek istisna
`epson-inkjet-printer-escpr2`: lisansı dağıtıma izin vermediği için LifeOS Mağaza onu bilgisayarda üreticinin
dosyasından derler.

**Altyapı**

| Paket | Ne |
|---|---|
| `lifeos` | `lifeos` komutu, MCP sunucusu, yetkili servis, Mağaza altyapısı |
| `lifeos-keyring` | Paket imza anahtarı |
| `lifeos-temel` | Kurulu bir LifeOS'un gerektirdiği paketler, kurulum görüntüsüyle aynı |
| `lifeos-sunucu` | LifeOS Server: masaüstü olmadan komut satırı ve yetkili servis |
| `lifeos-panel` | LifeOS Server web paneli |
| `lifeos-izin` | Yönetici izni penceresi (polkit ajanı) |
| `lifeos-calamares` | Kurulum aracı (Calamares) |
| `linux-lifeos`, `linux-lifeos-headers` | Arch çekirdeği, LifeOS Secure Boot anahtarıyla imzalı |
| `refind-lifeos` | Arch'ın rEFInd'i, LifeOS Secure Boot anahtarıyla imzalı |
| `lifeos-shim` | Microsoft imzalı shim ve MokManager, çekirdeği ve rEFInd'i imzalayan kanca |
| `lifeos-zsh` | zsh, bütün mesajları Türkçe |
| `hunspell-tr` | Türkçe yazım denetimi sözlüğü |

**Masaüstü ve görünüm**

| Paket | Ne |
|---|---|
| `lifeos-temalar` | Masaüstü temaları, duvar kâğıtları, simgeler, giriş teması |
| `lifeos-acilis` | Plymouth açılış ekranı ve rEFInd teması |
| `lifeos-paneller` | Başlat menüsü, bildirim merkezi, hızlı ayarlar |
| `lifeos-masaustu` | Masaüstünün sağ tık menüsü |
| `lifeos-cerceve` | Pencere çerçevesi |
| `lifeos-ada` | Ekranın üstündeki ada: saat, bildirimler, medya, hızlı ayarlar |
| `lifeos-karsilama` | İlk açılış |
| `orchis-kde-theme` | Orchis Plasma teması |
| `lifeos-win11-icon-theme` | Win11 simge teması |

**Sistem uygulamaları**

| Paket | Ne |
|---|---|
| `lifeos-magaza` | LifeOS Mağaza |
| `lifeos-yonetim` | LifeOS Yönetim (denetim masası) |
| `lifeos-sistem` | LifeOS Sistem (görev yöneticisi) |
| `lifeos-konsol` | LifeOS Konsol (terminal, sunucular) |
| `lifeos-dosyalar` | Dosya yöneticisi |
| `lifeos-suruculer` | Donanım Merkezi: sürücüler, aygıt yazılımı, tanılama |
| `lifeos-usb` | USB Oluşturucu |
| `lifeos-destek-ekibi` | Uzaktan destek ekibinin uygulaması |
| `lifeos-afanda` | AFANDA AF-1600 POS ekranı düzeltmesi |
| `lifeos-adalet-gtk` | Adalet e-İmza tepsi simgesi girişte çökmesin diye GTK hazırlığı |

**Uygulamalar**

| Paket | Ne |
|---|---|
| `lifeos-folio` | LifeOS Folio: dosyalar, dilekçeler, UDF, e-imza, UYAP |
| `lifeos-ofis` | LifeOS Ofis: UDF, Word, ODT, RTF, PDF |
| `lifeos-gate` | SSH ve SFTP istemcisi |
| `lifeos-anywhere` | Yerel ağda cihazlar arası dosya paylaşımı |
| `lifeos-ileti` | Eşli cihazlarla şifreli sohbet ve dosya |
| `lifeos-telefon` | Android telefonun aramaları ve SMS'leri bilgisayardan |
| `lifeos-whatsapp` | WhatsApp masaüstü istemcisi |
| `lifeos-ajanda` | Takvim: Google Takvim, Folio, kendi kayıtlar |
| `lifeos-hesap` | Hesap makinesi: TCMB kurları, faiz, kira artışı |
| `lifeos-kira-takip` | Kira Takip |
| `lifeos-player` | Video ve IPTV oynatıcı |
| `lifeos-tv` | IPTV (Xtream Codes, M3U) |
| `lifeos-muzik` | Müzik ve YouTube Music |
| `lifeos-yayin` | Ekranı Chromecast'li televizyona yansıtma |
| `lifeos-gosterge` | Kasa LCD ekranı için sayfa ve widget paneli |
| `lifeos-android` | Android uygulamaları (Waydroid), APK kurulumu |
| `lifeos-asistan` | Yapay zekâ sohbeti, proje kurucu, MCP sunucusu |
| `lifeos-yanki` | Sesli yapay zekâ ajanı |
| `lifeos-ekip` | Claude'un yönettiği yapay zekâ ekibi |
| `lifeos-atolye` | Atölye: Claude Code ve Codex ajanlarını yönetme |
| `lifeos-sacmalik` | Saçmalık Odası: Claude, Codex ve Antigravity'yle sohbet odası |
| `lifeos-kupler` | Küpler oyunu |
| `naps2` | Belge tarama |
| `openwebstart` | Java Web Start (.jnlp) |
| `pardus-idevice-mounter` | iPhone/iPad dosyalarına klasör olarak erişim (Pardus) |

**Yazıcı sürücüleri**

| Paket | Ne |
|---|---|
| `brlaser` | Brother lazer yazıcılar |
| `splix` | Samsung SPL yazıcılar |
| `foo2zjs` | foo2zjs ailesi lazer yazıcılar |
| `epson-inkjet-printer-escpr` | Epson mürekkep püskürtmeli (ESC/P-R) |
| `epson-tm-series-printer-thermal-receipt` | Epson TM fiş yazıcıları |
| `star-cups-driver` | Star Micronics fiş yazıcıları |
