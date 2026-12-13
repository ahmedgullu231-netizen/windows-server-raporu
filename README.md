
# Windows Server Temelleri Proje Raporu

## 1. Proje Amacı
Bu çalışmada Windows Server işletim sisteminin temel mimarisi, lisanslı veya değerlendirme (Evaluation) ortamlarında kurulum ve yönetim süreçleri, temel sunucu rolleri ile ağ/dizin hizmetlerinin yapılandırılması incelenmiştir.

## 2. Lisanslı ve Değerlendirme (Evaluation) Ortamı İncelemesi
Windows Server yönetim süreçleri hem tam lisanslı kurumsal ortamlarda hem de Microsoft tarafından sunulan 180 günlük ücretsiz **Değerlendirme (Evaluation)** sürümlerinde aynı temel yönetim araçları üzerinden yürütülür:
- **Ortam Özellikleri:** Değerlendirme sürümü, test ve eğitim amaçlı olarak Standard veya Datacenter sürümlerinin tüm yönetim rollerini kısıtlama olmadan deneyimlemeye imkân tanır. Lisanslı ortamda ise ürün anahtarı etkinleştirilerek kesintisiz üretim ortamı sağlanır.
- **Server Manager (Sunucu Yöneticisi):** Sunucuya yeni rol ve özellik (Role & Feature) ekleme, kaldırma, servis durumlarını izleme ve yerel ya da uzak sunucuları merkezi olarak yönetme işlemlerinde kullanılan ana grafik arayüzdür.
- **Windows Admin Center ve PowerShell:** Komut satırı otomasyonu için PowerShell modülleri (`Install-WindowsFeature`, `Get-Service` vb.), tarayıcı tabanlı merkezi yönetim için ise Windows Admin Center kullanılır.

## 3. Temel Sunucu Rolleri ve Ağ Hizmetleri
Lisanslı veya değerlendirme ortamında yapılandırılan temel yönetim rolleri şunlardır:
- **Active Directory Domain Services (AD DS):** Etki alanı (Domain) yapısını oluşturur; kullanıcı, grup ve bilgisayar hesaplarının merkezi kimlik doğrulama ve yetkilendirme (GPO - Grup İlkesi) süreçlerini yönetir.
- **DNS (Domain Name System):** Ağ içindeki cihazların ve servislerin alan adlarını IP adreslerine, IP adreslerini alan adlarına çözümleyerek Active Directory ve ağ iletişimini ayakta tutar.
- **DHCP (Dynamic Host Configuration Protocol):** İstemci bilgisayarlara otomatik olarak IP adresi, alt ağ maskesi, varsayılan ağ geçidi ve DNS sunucu bilgilerini atayarak ağ yönetimini kolaylaştırır.
- **Dosya ve Depolama Hizmetleri (File and Storage Services):** Paylaşılan klasörler, NTFS izinleri ve disk kotaları üzerinden kullanıcıların merkezi veri erişimini düzenler.

## 4. Yönetim, İzleme ve Güvenlik Yaklaşımları
- **Olay Görüntüleyici (Event Viewer):** Sistem, güvenlik ve uygulama günlükleri incelenerek olası hatalar ve yetkisiz erişim denemeleri tespit edilir.
- **Yetkilendirme ve En Az Ayrıcalık İlkesi:** Kullanıcılara ve yöneticilere yalnızca görevleri için gerekli olan izinler tanımlanır.
- **Güncelleştirme ve Yedekleme:** Windows Server Update Services (WSUS) veya yerel güncelleme politikaları ile sistem güncel tutulur; Windows Server Backup ile kritik rollerin yedekliliği sağlanır.

## 5. Sonuç
Lisanslı veya değerlendirme ortamında temel Windows Server rollerinin (AD DS, DNS, DHCP, Dosya Hizmetleri) doğru yapılandırılması ve Server Manager / PowerShell araçlarıyla düzenli izlenmesi, kurumsal ağ altyapısının güvenli, kararlı ve yönetilebilir çalışmasını sağlar.
 



