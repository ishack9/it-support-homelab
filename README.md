# Windows Homelab — Active Directory · GLPI · Zabbix

Sıfırdan kurduğum, gerçek bir küçük şirket BT ortamını simüle eden bir homelab projesi.
Sanallaştırma üzerinde Windows Server (Active Directory), bir Windows istemcisi ve bir Linux
sunucusu (Docker ile GLPI + Zabbix) kurup yapılandırdım ve baştan sona belgeledim.

Amaç: Bir IT Support / Sistem Yöneticisinin sahada her gün yaptığı işleri
(kullanıcı & GPO yönetimi, domain, ticketing, izleme) gerçek bir ortamda uygulamak.

Tüm aşamaların ekran görüntüleri `screenshots/` klasöründedir.

*(English summary at the bottom.)*

---

## Mimari

DC01 (Windows Server 2022) → AD · DNS · DHCP · GPO
CLIENT01 (Windows 10) → domain üyesi (domain join)
SRV-LINUX (Ubuntu Server) → Docker: GLPI + Zabbix
Hepsi lab.local domaininde (192.168.10.0/24), VirtualBox üzerinde.

---

## Kullanılan Teknolojiler

| Katman | Teknoloji |
|---|---|
| Sanallaştırma | Oracle VirtualBox |
| Dizin Servisi | Windows Server 2022 · Active Directory · DNS · DHCP |
| Politika | Group Policy (GPO) |
| İstemci | Windows 10 (domain üyesi) |
| Linux | Ubuntu Server · Docker · Docker Compose |
| Help Desk / ITSM | GLPI (ticketing + envanter) |
| İzleme | Zabbix |

---

## Active Directory & DNS

Windows Server 2022 kurdum, sunucuyu domain controller'a yükselttim (lab.local),
DNS'i yapılandırdım. Departman OU'ları (IT, Finance, HR, Sales), kullanıcılar ve
gruplar oluşturdum. Bir GPO ile tüm makinelere giriş ekranı güvenlik uyarısı uyguladım.

İlgili görseller: screenshots/01 – screenshots/05

---

## İstemci & Domain Join

Bir Windows 10 istemcisi (CLIENT01) kurdum, sanal ağı ve DNS'i yapılandırdım,
ping / nslookup ile bağlantıyı doğruladım ve makineyi domain'e kattım.
Ardından DC01'de oluşturduğum domain kullanıcısı (ahmet.yilmaz) ile giriş yaptım.

İlgili görseller: screenshots/06 – screenshots/07

---

## Linux · Docker · GLPI (Ticketing)

Ubuntu Server kurdum, temel Linux yönetimini uyguladım, Docker ve Docker Compose
kurdum. GLPI + veritabanını bir docker-compose.yml ile ayağa kaldırdım, varsayılan
güvenlik hesaplarını kapattım ve gerçek bir ticket'ı baştan sona çözdüm
(açma → atama → çözüm → kapatma). Compose dosyası: docker/glpi/

İlgili görseller: screenshots/08 – screenshots/10

---

## İzleme (Zabbix)

Aynı Linux sunucusuna Docker ile Zabbix (server + web + veritabanı) kurdum.
İzleme host'unu yapılandırdım, sistem durumunu ve metrikleri panodan takip ettim.
Compose dosyası: docker/zabbix/

İlgili görsel: screenshots/11

---

## Bu Projede Gösterdiğim Yetkinlikler

- Sanallaştırma ve VM yönetimi (VirtualBox, snapshot'lar)
- Windows Server 2022 kurulum ve yönetimi
- Active Directory: kullanıcı / grup / OU yönetimi
- Group Policy (GPO) ile merkezi politika uygulama
- DNS / DHCP yapılandırması
- İstemci domain join ve domain kullanıcı yönetimi
- Ağ yapılandırması ve sorun giderme (ping, nslookup, DNS, firewall)
- Linux (Ubuntu Server) komut satırı yönetimi
- Docker & Docker Compose ile servis dağıtımı
- GLPI ile ITSM / help desk ticket yönetimi
- Zabbix ile altyapı izleme
- Dokümantasyon ve sorun giderme yaklaşımı

---

## English Summary

A homelab simulating a small enterprise IT environment, built from scratch and fully
documented on VirtualBox: a Windows Server 2022 Domain Controller (Active Directory, DNS,
DHCP, GPO), a Windows 10 client joined to the domain, and an Ubuntu Server running Docker
with GLPI (ticketing) and Zabbix (monitoring). Skills: virtualization, Active Directory,
Group Policy, DNS/DHCP, domain join, network troubleshooting, Linux, Docker/Compose,
ITSM, and monitoring. Screenshots are in the screenshots/ folder.
