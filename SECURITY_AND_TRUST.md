# Sysglade — Güvenlik, Şeffaflık & Geri Alınabilirlik Politikası

Sysglade, reklamlı ve kapalı kutu "PC Optimizer" araçlarına alternatif olarak **%100 şeffaf, sıfır telemetrili ve her adımı geri alınabilir** olacak şekilde tamamen Rust ile geliştirilmiştir.

## 1. Ne Yapmaz? (Kesin Kırmızı Çizgiler)
- **Sıfır telemetri ve sıfır reklam:** Arka planda hiçbir sunucuya kullanım verisi, donanım kimliği veya dosya listesi göndermez. Yalnızca siz açıkça "Güncellemeleri Denetle" butonuna bastığınızda GitHub Releases API’sini, "DNS Hızını Ölç" dediğinizde genel DNS sunucularını veya Sürücüler sekmesinde "Güncellemeleri Denetle" dediğinizde Windows Update’i sorgular.
- **Kişisel dosyalarınıza dokunmaz:** `Belgelerim (Documents)`, `Masaüstü`, `Resimler`, şifreler ve tarayıcı oturum dosyaları hiçbir temizlik kuralına dahil edilmez.
- **Depolama temizliği geri alınabilirdir:** Önbellek, geçici dosya ve Eski İndirilenler temizliği dosyaları kalıcı olarak silmek yerine **Windows Geri Dönüşüm Kutusu'na (`SHFileOperationW` + `FOF_ALLOWUNDO`)** taşır ve çıkışta isteğe bağlı inceleme/boşaltma ekranı sunar. *(Yalnızca **Uygulama Kaldırıcı** modülü, açık onayınızın ardından seçtiğiniz uygulama kalıntılarını ve kayıt defteri anahtarlarını kalıcı olarak siler.)*
- **Çekirdek sürücüsü (kernel driver) kurmaz:** Güvenlik riski oluşturan imzasız çekirdek sürücüleri yüklemez; yalnızca standart ve belgelenmiş Windows API'lerini kullanır.
- **Performans modu geçişlerinde fan hızlarınızı bozmaz:** Anakart/BIOS PWM fan eğrilerine müdahale etmez.

## 2. Kullandığı Standart Windows Mekanizmaları
| Özellik | Kullanılan Standart Mekanizma | Geri Alma Yöntemi |
| :--- | :--- | :--- |
| Performans Modları | `HKCU` GameMode / GameDVR / Görsel ayarlar (Güç Planı, voltaj ve fan değiştirilmez) | Otomatik `BackupSnapshot` (tek tıkla geri alma) |
| EcoQoS Arka Plan Kısıtlama | `SetProcessInformation(ProcessPowerThrottling)` | Mod kapandığında veya tek tıkla eski önceliğe dönüş |
| Akıllı DNS & TCP/IP | `netsh`, `IcmpSendEcho`, kayıt defteri | Otomatik `BackupSnapshot` ve tek tıkla DHCP’ye dönüş |
| Başlangıç & Görevler | Windows yerel `StartupApproved` ve `schtasks` | Otomatik `BackupSnapshot` (kayıt silinmez) |
| Büyük Dosya ve Depolama Temizliği | `SHFileOperationW(FOF_ALLOWUNDO)` / `powercfg /h` | Geri Dönüşüm Kutusu ve `storage_hibernate` yedeği |
| Tanılama Raporu Dışa Aktarma | Salt okunur özet ve otomatik PII maskeleme | Kullanıcı adı, PC adı, yerel IP, e-posta ve SID maskelenir |

## 3. Windows SmartScreen ve Dosya Doğrulama (SHA-256)
Bağımsız ve yeni yazılımlarda Authenticode kod imzası (EV/OV sertifikası) alınana kadar Windows SmartScreen uyarı gösterebilir. İndirdiğiniz dosyanın değiştirilmediğini doğrulamak için:

```powershell
Get-FileHash .\Sysglade-v0.1.1-win64-portable.exe -Algorithm SHA256
```

Hesaplanan SHA-256 özetini sürüm sayfasındaki `SHA256SUMS.txt` dosyası ve VirusTotal arama sonucuyla birebir karşılaştırabilirsiniz.

## 4. Tek Komutla Sürüm Paketleme
Geliştiriciler yeni bir dağıtım paketi ve `SHA256SUMS.txt` üretmek için:

```powershell
.\packaging\build-release.ps1
# Kod imzalama sertifikası ile:
.\packaging\build-release.ps1 -SignThumbprint "<CERT_SHA1_THUMBPRINT>"
```

## 5. Sorumluluk Reddi (Disclaimer)
Sysglade, [MIT Lisansı](LICENSE) kapsamında herhangi bir garanti verilmeksizin **"olduğu gibi" (as is)** sunulmaktadır.

Uygulama çekirdek sürücüsü kurmaz ve Windows Güç Planı, CPU/GPU voltajı veya BIOS fan eğrileri gibi kritik donanım/sistem ayarlarına dokunmaz; ayrıca sistem değişikliklerinden önce geri alınabilir otomatik yedek alır. Buna rağmen **yazılımın kullanımı tamamen kullanıcının kendi sorumluluğundadır**:

- Değişiklikleri uygulamadan, Geri Dönüşüm Kutusu'nu boşaltmadan veya **Uygulama Kaldırıcı** içinde kalıcı kalıntı silme işlemini onaylamadan önce seçili öğeleri mutlaka gözden geçirin.
- Önemli kişisel dosyalarınızın düzenli yedeğini alın.
- Yürürlükteki yasaların izin verdiği azami ölçüde, geliştiriciler ve katkıda bulunanlar bu yazılımın kullanımından veya hatalı kullanımından doğabilecek veri kaybı, sistem kararsızlığı veya diğer zararlardan sorumlu tutulamaz.
