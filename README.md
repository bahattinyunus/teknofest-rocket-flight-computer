> *“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”*  
> — **Bediüzzaman Said Nursî**

<!-- TEKNOFEST-README-HEADER: v1 -->
<a id="ust"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/banner-light.svg" />
  <img alt="Teknofest Flight Software banner" src="./docs/assets/banner-dark.svg" width="100%" />
</picture>

<h1>Teknofest Flight Software</h1>

<p><strong>TEKNOFEST 2026 için geliştirilen açık mühendislik projesi.</strong></p>

<p>
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-E30A17?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/README-TECHNICAL-0B192C?style=for-the-badge" alt="Technical README" />
  <a href="https://github.com/bahattinyunus/teknofest-rocket-flight-computer/commits/master"><img src="https://img.shields.io/github/last-commit/bahattinyunus/teknofest-rocket-flight-computer?style=for-the-badge&color=06B6D4&label=SON%20COMMIT" alt="Son commit" /></a>
</p>

<p>
  <a href="#proje-ozeti"><strong>Özet</strong></a> •
  <a href="#mimari-ve-teknik-kapsam"><strong>Mimari</strong></a> •
  <a href="#dogrulama-ve-metrikler"><strong>Metrikler</strong></a> •
  <a href="#kurulum-ve-calistirma"><strong>Kurulum</strong></a> •
  <a href="#guvenli-kullanim"><strong>Güvenlik</strong></a>
</p>

</div>

---

<a id="proje-ozeti"></a>
## Proje Özeti

> [!IMPORTANT]
> **Yarışma bağlamı:** TEKNOFEST 2026
> **Depo:** [`bahattinyunus/teknofest-rocket-flight-computer`](https://github.com/bahattinyunus/teknofest-rocket-flight-computer)
> **Kapsam:** Bu README, teknik hakemin ilk incelemesinde projenin amacı, çalıştırılabilirliği ve doğrulama durumunu hızlıca değerlendirebilmesi için standardize edilmiştir.

Bu proje, **Teknofest Roket Yarışması** için geliştirilen yerli uçuş bilgisayarı yazılımıdır. Sistem, roketin otonom kontrolünü sağlamak, sensör verilerini işlemek ve yer istasyonu ile haberleşmek üzere tasarlanmıştır.

> **Kaynak içerik:** Aşağıdaki özgün dokümantasyon, proje ayrıntılarının asıl kaynağıdır. Bu üst bölüm yalnızca ortak TEKNOFEST sunum standardını sağlar; proje metrikleri ve iddiaları mevcut içerikteki kanıtlarla birlikte değerlendirilmelidir.

<a id="mimari-ve-teknik-kapsam"></a>
## Mimari ve Teknik Kapsam

Bu depodaki modüller, çalışma akışları ve sistem sınırları için aşağıdaki özgün README bölümlerine bakın. Yeni teknik iddialar eklenmemiş; proje sahibinin mevcut dokümantasyonu korunmuştur.

```mermaid
flowchart LR
    A[Veri / Sensör / Girdi] --> B[İşleme ve Karar Katmanı]
    B --> C[Çıktı / Kontrol / Görselleştirme]
    C --> D[Loglama ve Doğrulama]
    D -. geri besleme .-> B
    classDef input fill:#0B192C,stroke:#06B6D4,color:#F8FAFC
    classDef core fill:#1E293B,stroke:#E30A17,color:#F8FAFC
    classDef output fill:#0F172A,stroke:#10B981,color:#F8FAFC
    class A input
    class B core
    class C,D output
```

<a id="dogrulama-ve-metrikler"></a>
## Doğrulama ve Metrikler

> [!NOTE]
> Metrik değerleri, test koşulları veya saha sonuçları bu otomatik üst bölümde uydurulmamıştır. Projeye özgü ölçümler aşağıdaki özgün dokümantasyonda mevcutsa oradan alınmalıdır; yoksa gerçek test sonuçlarıyla güncellenmelidir.

| Kontrol alanı | Beklenen kanıt | Durum |
| :--- | :--- | :---: |
| Kurulum | Bağımlılıklar ve çalıştırma komutu | README aşağıda |
| Test / simülasyon | Tekrarlanabilir test veya demo adımı | Projeye göre |
| Performans | Donanım, veri seti ve ölçüm yöntemiyle birlikte metrik | Projeye göre |
| Güvenilirlik | Hata senaryosu, log ve geri kazanım davranışı | Projeye göre |

<a id="kurulum-ve-calistirma"></a>
## Kurulum ve Çalıştırma

Projenin gerçek kurulum, kullanım ve test komutları özgün README içeriğinde aşağıda korunmuştur. Donanım veya hareketli aktüatör içeren projelerde ilk denemeleri simülasyon, kuru çalışma veya güvenli test düzeneğinde yapın.

<a id="guvenli-kullanim"></a>
## Güvenli Kullanım

> [!WARNING]
> Uçuş, roket, sualtı, otonom araç, yüksek gerilim, tıbbi veya siber güvenlik bağlamındaki bileşenleri yalnızca yetkili ekip, uygun test ortamı ve ilgili mevzuata uygun prosedürlerle çalıştırın. Gerçek sistemde denemeden önce simülasyon/kuru çalışma ve geri dönüş planı kullanın.

---

<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-roket-ucus-yazilimi`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->




# Teknofest Flight Software

![Teknofest Flight Software Banner](assets/banner.png)

![Platform](https://img.shields.io/badge/Platform-STM32%20%7C%20Arduino-blue)
![Language](https://img.shields.io/badge/Language-C%2B%2B%20%2F%20Arduino-org)
![Competition](https://img.shields.io/badge/Context-Teknofest%20Rocket-red)
![License](https://img.shields.io/badge/License-LGPL_3.0-green)

## 📌 Proje Hakkında
Bu proje, **Teknofest Roket Yarışması** için geliştirilen yerli uçuş bilgisayarı yazılımıdır. Sistem, roketin otonom kontrolünü sağlamak, sensör verilerini işlemek ve yer istasyonu ile haberleşmek üzere tasarlanmıştır.

Yazılım, ana uçuş bilgisayarı olarak **STM32F103 (Blue Pill)** ve yedek sistem olarak **Arduino Uno** üzerinde çalışmaktadır. İki kademeli kurtarma sistemini (paraşüt açma) yönetir ve anlık telemetri verisi sağlar.

## 🚀 Özellikler
- **Sensör Füzyonu**: MPU9250 verilerini Madgwick Filtresi ile işleyerek hassas yönelim (oryantasyon) tespiti.
- **PID Kontrol**: Roket stabilizasyonu için aktif fin kontrol algoritması (Quaternion tabanlı).
- **GPS Takibi**: Neo 6M GPS modülü ile konum ve irtifa verisi işleme.
- **Güvenli Çift Kademeli Kurtarma (`RecoverySystem`)**: Non-blocking zamanlı ateşleme, güvenli başlangıç (LOW), arming kilidi, apogee sürüklenme paraşütü ve 600 m ana paraşüt kontrolü.
- **Sayısal Kararlılık & Güvenlik**: 3g kalkış eşiği (`TAKEOFF_ACCELERATION_SQ = 9.0`), `QuaternionPID` ve `asin()` NaN koruması, servo mekanik açı sınırlaması (`45°–135°`).
- **Çift İşlemci**: Yedekli (Redundant) mimari.

## 🛠 Donanım Mimarisi

| Bileşen | Model | Görev |
| :--- | :--- | :--- |
| **Ana İşlemci** | STM32F103C8T6 (Blue Pill) | Sensör okuma, füzyon, PID hesaplama |
| **Yedek İşlemci** | Arduino Uno | Kurtarma sistemi yedeği |
| **IMU** | MPU9250 | 9 Eksen Jiro, İvmeölçer, Manyetometre |
| **GPS** | Neo 6M | Konum ve Hız verisi |
| **Servo Motorlar** | MG995 (x4) | Fin kontrolü |

## 🔌 Bağlantı Şeması (Pinout)

**STM32F103 (Blue Pill) Bağlantıları:**

| Kaynak Pin | Hedef | Açıklama |
| :--- | :--- | :--- |
| **GND** | Ortak GND | Sistem toprak hattı |
| **3.3V** | Sensör VCC | MPU9250 ve GPS Beslemesi |
| **PA7** | MPU9250 MOSI | SPI Veri Hattı |
| **PA6** | MPU9250 MISO | SPI Veri Hattı |
| **PA5** | MPU9250 CLK | SPI Saat Hattı |
| **PA4** | MPU9250 CS | Chip Select |
| **PA2** | Neo 6M RX | UART Haberleşme |
| **PA3** | Neo 6M TX | UART Haberleşme |
| **PB10 / PB11** | Arduino Uno | İki işlemci arası haberleşme |
| **PA6, PA7, PB0, PB1** | MG995 PWM | Servo Motor Sinyalleri |
| **PB12 / PB13** | Piroteknik Sürücü | Sürüklenme (Drogue) & Ana Paraşüt Ateşleme |

## 📥 Kurulum ve Derleme

1. **Repoyu Klonlayın**:
   ```bash
   git clone https://github.com/bahattinyunus/teknofest-roket-ucus-yazilimi.git
   ```
2. **Gerekli Kütüphaneler**: Proje `MadgwickAHRS.h` ve `Neo6MGPS.h` gibi özel başlık dosyalarını içermektedir. Harici bir kütüphane kurulumuna ihtiyacınız olmayabilir, ancak Arduino IDE kullanıyorsanız STM32 eklentisinin (STM32duino) kurulu olduğundan emin olun.
3. **Derleme**:
   - Arduino IDE'yi açın.
   - Kart olarak **"Generic STM32F1 series"** -> **"BluePill F103C8"** seçin.
   - `teknofest-roket-ucus-yazilimi.ino` dosyasını açıp derleyin (Verify).

## 🤝 Katkıda Bulunma
Katkılarınızı bekliyoruz! Lütfen `CONTRIBUTING.md` dosyasını inceleyin.

## 📄 Lisans
Bu proje **LGPL-3.0** lisansı altındadır. Detaylar için `LICENSE` dosyasına bakınız.




<h3 align="center">TEKNOFEST Projesi</h3>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">
<img src="./assets/teknofest-project-footer.svg" width="100%" alt="teknofest-roket-ucus-yazilimi — TEKNOFEST Arat Dynamics" />
<br/>
<sub><a href="https://www.teknofest.org/"><strong>TEKNOFEST</strong></a> · <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a> · <a href="#readme">↑ Başa Dön</a></sub>
</div>
<!-- /ARAT-DYNAMICS-BRAND -->

---

<p align="center">
  <em>“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”</em><br>
  <sub>— Bediüzzaman Said Nursî</sub>
</p>
