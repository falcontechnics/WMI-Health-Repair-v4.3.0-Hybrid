# CoreIT WMI Health & Repair

**Sürüm:** 4.3.0 Hybrid  
**Platform:** Windows 10 / Windows 11 istemci  
**Betik:** `CoreIT-WMI-Health-v4.3.ps1`  
**Tarih:** 16.12.2026

## 1. Amaç

CoreIT WMI Health & Repair, Windows Management Instrumentation (WMI) altyapısındaki sorunları tespit eden, kanıta dayalı ve kademeli onarım uygulayan PowerShell aracıdır.

- Sağlıklı cihazlarda gereksiz onarım, repository reset veya servis restart yapmaz.
- Onarım sonrasında işlevsel testleri tekrar çalıştırır ve sonucu exit kodu ile bildirir.
- WMI repository ve performans sayaçları için mümkün olduğunda geri dönüş noktası oluşturur.
- Kurumsal dağıtım araçlarından, kullanıcı etkileşimi gerektirmeden çalıştırılabilir.

**Kapsam sınırı:** Hiçbir genel amaçlı WMI aracı tüm bilinmeyen veya üreticiye özgü provider hatalarını tespit edip onarabileceğini garanti edemez. Exit 0, bu aracın zorunlu kontrollerinin başarıyla tamamlandığını ifade eder.

## 2. Gereksinimler

- Windows 10 veya Windows 11 istemci işletim sistemi.
- Yerel yönetici veya SYSTEM yetkisi.
- Windows PowerShell 5.1; x64 işletim sisteminde x64 PowerShell. PowerShell 7 doğrudan desteklenmez.
- Repository onarımı için en az **1 GB veya repository boyutunun 3 katı** boş alan (hangisi daha büyükse). DISM/SFC aşaması için en az **3 GB**.
- Servis kesintisi yaratabilecek işlemler için uygun bakım penceresi.

Alt PowerShell süreçleri `-NoProfile -NonInteractive -ExecutionPolicy Bypass` ile başlatılır. Kalıcı execution policy, güvenlik ürünü, firewall veya DCOM güvenlik ayarı değiştirilmez.

## 3. Kullanım

### Normal çalıştırma

Yönetici yetkili Windows PowerShell 5.1 içinde:

```powershell
.\CoreIT-WMI-Health-v4.3.ps1
```

Normal kullanımda parametre gerekmez. Betik önce kontrol eder; gerekli görülürse otomatik onarım uygular. Bu bir salt okunur audit modu değildir.

### Kurumsal otomasyon (ör. PDQ Deploy)

Betik dosyasının bulunduğu dizinde, yönetici/SYSTEM olarak native Windows PowerShell ile çalıştırın:

```powershell
& "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe" -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -File ".\CoreIT-WMI-Health-v4.3.ps1"
exit $LASTEXITCODE
```

32 bit dağıtım sürecinden 64 bit Windows PowerShell başlatılacaksa `System32` yerine `Sysnative` kullanılmalıdır. Dosyayı güvenilir kaynaktan temin edin ve dağıtımdan önce bütünlüğünü doğrulayın.

## 4. Kontrol ve onarım akışı

1. **Altyapı kontrolü:** İşletim sistemi, WMI ve RPC servisleri, temel WMI dosyaları, imza, boş alan, registry ve pending işlem durumu.
2. **Repository doğrulama:** `winmgmt /verifyrepository` ile tutarlılık kontrolü.
3. **İşlevsel WMI kontrolleri:** CIM sınıfları, yerel COM/DCOM, işletim sistemi, süreç, servis, disk, registry, güvenlik merkezi, WMI performans verileri ve seçili provider'lar.
4. **Çapraz doğrulama:** WMI sonuçlarının bağımsız SCM, registry, .NET ve native Windows kaynaklarıyla karşılaştırılması.
5. **Kademeli onarım:** Yalnızca ilgili koşullar sağlandığında:
   - Winmgmt başlatma; Disable edilmiş Winmgmt'yi Automatic yapma.
   - Doğrulanmış sorgu zaman aşımında WmiPrvSE provider süreçlerini yeniden oluşturma ve gerekirse kontrollü Winmgmt restart.
   - Repository bozulması doğrulanırsa native salvage.
   - Sınıf/kayıt sorunlarında güvenilir ve ilgili yerel MOF dosyalarının hedefli derlenmesi.
   - Performans sayaçlarına yönelik yedekli onarım.
   - Sistem bileşenlerine ilişkin yeterli kanıt varsa DISM/SFC.
   - Kalıcı, doğrulanmış repository bozulmasında son çare olarak yedekli reset.
6. **Son doğrulama:** İşlevsel testler, olay teslimi, namespace/class/provider envanteri ve bağımlı servis durumları. Otomatik yeniden başlatma (reboot) yapılmaz.

Onarım sırası arızanın niteliğine göre değişebilir; bütün adımlar her cihazda çalışmaz.

## 5. V4.3 değişiklikleri

| Alan | Yeni davranış |
|---|---|
| WmiMonitorID | Sınıf şeması zorunlu; monitör örnek sorgusu ayrı ve donanıma bağlı. Sıfır örnek ve açık `Not Supported` sonucu INFO. |
| Monitör onarımı | Gerçek sınıf/provider kayıt hataları FAIL; gerektiğinde kontrollü Winmgmt restart. Sabit `WmiCore.mof` onarımı kaldırıldı. Yalnızca doğrulanan yerel MOF eşleşmeleri kullanılabilir. |
| AutoRecover | Mevcut korumalı alt yolun üst klasöründe yalnızca `WriteAttributes` bulunması artık tek başına engel değil. MOF dosya ACL'si, reparse point ve eksik yolun oluşturulabilirliği kontrol edilmeye devam eder. |
| Repository salvage | Geçerli yedek alınamamasının kesin native hata ile sonuçlandığı durumda, diğer güvenlik koşulları sağlanırsa yedeksiz salvage denenebilir. |
| Repository reset | Doğrulanmış yedek olmadan hiçbir zaman uygulanmaz. |
| Bağımlı servisler | Sabit ürün adları yerine SCM bağımlılık ağacı kullanılır. Çalışan manuel servisler ve otomatik bağımlılar geri getirilir; önceden durmuş manuel servisler zorla başlatılmaz. |
| Olay günlüğü | XML `EventData` ve `UserData` ayrıştırılır; 5858 sonucu okunamayan kayıtlar ayrı sayılır. |
| Servis çapraz kontrolü | Geçici uyuşmazlık için kısa tekrar sorgusu vardır. Kalıcı uyuşmazlık WARN/eksik doğrulama olarak kalır; tek başına DISM tetiklemez. |

## 6. Repository onarım güvenlik politikası

| Durum | Salvage | Reset |
|---|---|---|
| Bozulma iki kez doğrulandı ve geçerli yedek mevcut | Koşullar sağlanırsa izinli | Yalnızca son çare olarak izinli |
| Native yedekleme kesin hata ile tamamlandı | Diğer güvenlik koşulları sağlanırsa bir istisna olarak izinli | Yasak |
| Yedekleme zaman aşımı, belirsiz durum veya geçersiz/değişmiş yedek | Yasak | Yasak |
| AutoRecover yol güvenliği doğrulanamadı / güvensiz yol var | Yasak | Yasak |
| Yetersiz boş alan veya altyapı doğrulanamadı | Yasak | Yasak |

Native repository yedeği boş olmayan normal bir dosya olmalı; boyut ve SHA-256 ile kontrol edilir. Bu kontroller yedeğin geri yüklenebilir olduğunu kanıtlamaz. Bozuk repository'nin yedeği de bozuk olabilir.

**Önemli:** Yedeksiz salvage istisnasında işlem öncesine geri dönüş garanti edilemez. Bu durum `UNBACKED SALVAGE ATTEMPT` olarak kayda alınır ve varsayılan rollback eski bir yedeğe sessizce geçmez.

## 7. Rollback (geri dönüş)

Son uygun onarım checkpoint'ine dönmek için:

```powershell
.\CoreIT-WMI-Health-v4.3.ps1 -Rollback
```

Belirli bir RunId seçmek için:

```powershell
.\CoreIT-WMI-Health-v4.3.ps1 -Rollback "<RunId>"
```

RunId yerine logda veya yedek klasöründe bulunan gerçek GUID yazılmalıdır. Betik, geri yükleme öncesinde mevcut durum için de yedek almaya çalışır; bu mümkün değilse rollback engellenir.

- Yalnızca aynı cihaz ve OS build/UBR/edition/architecture ile uyumlu, değişiklik işaretlenmiş, bütünlüğü doğrulanmış repository/sayaç checkpoint'leri kullanılabilir.
- **DISM/SFC, servis başlangıç yapılandırması veya üçüncü taraf uygulama değişiklikleri rollback kapsamına girmez.**
- Repository restore aktif WMI istemcilerini ve bağımlı uygulamaları etkileyebilir.
- Yedeksiz salvage öncesi durum bu yöntemle geri getirilemez.
- Rollback sonrası otomatik onarım yapılmaz; doğrulama çalışır. Önceki hata geri gelirse sonuç Exit 0 olmayabilir.

## 8. Exit kodları

| Kod | Anlam | Operasyonel yorum |
|---:|---|---|
| 0 | HEALTHY / REPAIRED | Zorunlu işlevsel kontroller geçti. Geçmiş/opsiyonel uyarılar kalabilir. |
| 1 | WARNING OR INCOMPLETE | Güncel uyarı, tamamlanamayan zorunlu kontrol, süre sınırı veya gerekli reboot. |
| 2 | UNRESOLVED FAILURE | Çözülemeyen aktif hata veya geri getirilemeyen bağımlı servis. |
| 3 | TOOL ERROR | Betik, çalıştırma ortamı veya log/raporlama hatası. |
| 4 | REPAIR BLOCKED | Güvenlik/altyapı/yedek gibi önkoşullar sağlanamadığı için onarım engellendi. |
| 5 | MUTATION UNCERTAIN | Önceki veya mevcut değişiklik işleminin tamamlandığı doğrulanamadı. |
| 6 | ANOTHER INSTANCE | Başka bir CoreIT WMI Health çalışması mevcut. |

PDQ gibi otomasyon araçlarında başarılı sonuç olarak **yalnızca 0** kabul edilmelidir. İşlem exit kodu ve konsoldaki `COREIT_WMI_EXIT=<kod>` satırı esas alınmalıdır.

Exit 0 için bütün geçmiş olayların ortadan kalkması beklenmez. Özellikle WMI Activity geçmişindeki olaylar, opsiyonel monitör sorgusu ve eksik genel envanter tek başına arıza kanıtı değildir.

## 9. Log, yedek ve kalıcı işlem koruması

Ana log:

```text
C:\ProgramData\CoreIT-WMI-v4\wmi_repair.log
```

Her çalıştırmanın başında ayrı RunId üretilir. Loga checkpoint, PASS/WARN/FAIL/UNKNOWN/SKIP/INFO, komut sonucu, zaman aşımı, onarım ve son durum bilgileri yazılır.

- Mevcut loga ekleme yapılır; yeni çalıştırmada 4 MB veya üzerindeyse arşivlenir.
- En fazla son üç arşiv logu korunur; aktif log silinmez.
- Yedekler `C:\ProgramData\CoreIT-WMI-v4\<RunId>\` altındadır.
- Başarılı doğrulama sonrasında son üç geçerli ve değişiklik işaretlenmiş uyumlu checkpoint korunur. Belirsiz/geçersiz veya inceleme gerektiren kayıtlar saklanabilir.
- Genel JSON sağlık raporu oluşturulmaz. İç rollback manifesti ve işlem koruma dosyaları JSON/CLIXML olabilir.

Önemli iç dosyalar:

| Dosya | Amaç |
|---|---|
| `rollback-manifest.json` | Yedek kimliği, boyutu, SHA-256, değişiklik ve uyumluluk bilgileri |
| `repository-1.bak` / `repository-2.bak` | Native WMI repository yedeği |
| `lodctr-System32.txt` / `lodctr-SysWOW64.txt` | Performans sayacı yedekleri, oluşturulmuşsa |
| `dependent-recovery-pending.clixml` | Yarım kalan bağımlı servis kurtarma yükümlülükleri |
| `mutation-pending.json` | Belirsiz değişiklik işlemine karşı kalıcı koruma |

Exit 5 durumunda koruma dosyasını körlemesine silmeyin. Önce işlemin gerçekten tamamlandığını doğrulayın ve logu inceleyin. Yeni bir Windows boot'u öncesine ait olduğu güvenilir biçimde tespit edilen marker sonraki çalıştırmada otomatik temizlenebilir. Tam kapanma ve Fast Startup yerine kontrollü **Yeniden Başlat** tercih edilmelidir.

## 10. Süre sınırları ve servis sürekliliği

| İşlem | Zaman aşımı |
|---|---:|
| Genel probe | Varsayılan 30 saniye |
| Monitör örnek sorgusu worker | 20 saniye |
| Derin envanter | 210 saniye |
| Repository verify | 120 saniye |
| Repository backup | 300 saniye |
| Salvage / reset / repository restore | 600 saniye |
| MOF derleme | 120 saniye |
| Servis kurtarma worker | 240 saniye |
| DISM | 1.800 saniye |
| SFC | 1.200 saniye |
| Toplam alt süreç bütçesi | 5.400 saniye (90 dakika) |

Bazı testlerin kendi süreleri farklıdır. Alt süreç zaman aşımında başlatılan süreç sonlandırılmaya çalışılır; Windows tarafındaki servis, kernel, disk I/O veya servicing işlemlerinin kesin olarak durmuş olduğu garanti edilmez. Belirsiz değişiklik durumunda yeni onarım başlatılmaz.

Winmgmt restart/repository işlemleri WMI bağımlı servislerinde kısa kesintilere neden olabilir. Önceden alınan SCM servis planı kullanılarak aktif/otomatik bağımlı servisler geri getirilir ve bağımsız olarak doğrulanır. Başlatılamayan bağımlı servis sonucu başarısız kabul edilir.

## 11. Kurumsal pilot ve bilinen sınırlar

V4.3 üzerinde statik kod, örnek XML ve politika mantığı kontrolleri yapılmıştır. Gerçek Windows ortamındaki uçtan uca onarım, reset ve rollback testleri tamamlanmış değildir.

Geniş ölçekli dağıtımdan önce aşağıdaki senaryolar kontrollü bir pilotta doğrulanmalıdır:

- [ ] Sağlıklı fiziksel Windows 10/11 cihaz: Exit 0, gereksiz onarım yok.
- [ ] VDI/uzak masaüstü/monitörsüz cihaz: monitör örneğinin desteklenmemesi nedeniyle restart yok.
- [ ] Winmgmt durdurulmuş/Disabled: servis çalışır ve gerekli bağımlılar doğrulanır.
- [ ] Manuel başlangıçlı, durmuş bağımlı servis: gereksiz start yok.
- [ ] Bozuk repository: önce yedek; yedekli salvage; doğrulama.
- [ ] Yedekleme başarısızlığı: yalnızca güvenli koşullardaki salvage istisnası; yedeksiz reset yok.
- [ ] Belirsiz zaman aşımı: Exit 5 ve kalıcı koruma.
- [ ] Uyumlu checkpoint ile rollback: mevcut durumun yedeklenmesi, restore, işlevsel doğrulama.
- [ ] GlobalProtect/OCS ve diğer kurumsal WMI bağımlılarının gerçek SCM durumları.
- [ ] DISM kaynak bulunamadı (0x800F081F) senaryosu; kuruluşun repair-source politikası. Betik, mevcutsa `C:\RepairSource\Windows\WinSxS` üzerinden ek deneme yapabilir.

Üçüncü taraf provider'ların yeniden kurulumu üreticiye özeldir. Toplu DLL kaydı, tüm MOF dosyalarının rastgele derlenmesi, paylaşılan svchost süreçlerinin öldürülmesi ve plan dışı reboot bu aracın kapsamı dışındadır.

## 12. Referanslar

- [Microsoft Winmgmt komutları](https://learn.microsoft.com/windows/win32/wmisdk/winmgmt)
- [Microsoft WMI hata kodları](https://learn.microsoft.com/windows/win32/wmisdk/wmi-error-constants)
- [WmiMonitorID sınıfı](https://learn.microsoft.com/windows/win32/wmicoreprov/wmimonitorid)
- [MOF Compiler (mofcomp)](https://learn.microsoft.com/windows/win32/wmisdk/mofcomp)
- [WMI ADAP](https://learn.microsoft.com/windows/win32/wmisdk/wmiadap)
- [DISM ile Windows imajı onarımı](https://learn.microsoft.com/windows-hardware/manufacture/desktop/repair-a-windows-image)
- [WMI Activity 5858 / ResultCode 0x80041032](https://learn.microsoft.com/troubleshoot/windows-client/system-management-components/wmi-activity-event-5858-logged-with-resultcode-0x80041032)

---

CoreIT • WMI Health & Repair • v4.3.0
