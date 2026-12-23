<div align="center">

<img src="assets/busplay-banner.png" alt="BusPlay — Smart navigation for the bus simulation world" width="100%">

# 🚌 BusPlay

### Smart navigation for the bus simulation world.

**Otobüs simülasyonu için geliştirilen akıllı yolculuk ve araç içi deneyim platformu.**

[![Latest Release](https://img.shields.io/github/v/release/Selimssz/Busplay?style=for-the-badge&color=ff7a1a)](https://github.com/Selimssz/Busplay/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Selimssz/Busplay/total?style=for-the-badge&color=171717)](https://github.com/Selimssz/Busplay/releases)
[![License](https://img.shields.io/badge/license-Proprietary-orange?style=for-the-badge)](LICENSE.txt)

[**⬇️ Download BusPlay**](https://github.com/Selimssz/Busplay/releases/latest) ·
[**🌐 Official Website**](https://busplay.fun/) ·
[**📦 All Releases**](https://github.com/Selimssz/Busplay/releases)

</div>

---

## 🇬🇧 English

BusPlay is a bus-focused navigation and in-cabin experience for the simulation community. It brings together simulator telemetry, GPS navigation, a dedicated map interface and connected in-cabin features in one experience.

## ✨ Experience BusPlay

### Navigation inside the cab
See the route in a dedicated in-cabin display while driving.

<img src="assets/in-cab-navigation.webp" alt="BusPlay navigation displayed inside a coach cab" width="100%">

### A dedicated dashboard
A clean home screen brings journey information and supported in-cabin apps together.

<img src="assets/busplay-home.webp" alt="BusPlay home screen" width="100%">

### Journey information at a glance
Weather, journey status, vehicle information and media controls are presented in a dashboard layout.

<img src="assets/busplay-dashboard.webp" alt="BusPlay dashboard widgets" width="100%">

### 3D GPS instrument display
BusPlay's GPS experience can also be shown in the vehicle's instrument cluster.

<img src="assets/volvo-dashboard-gps.webp" alt="3D GPS on the Volvo instrument cluster" width="100%">

### Phone connectivity
A dedicated phone interface includes calling, contacts, recent calls, keypad and Bluetooth audio controls.

<img src="assets/phone-integration.webp" alt="BusPlay phone and Bluetooth interface" width="100%">

### In-cabin media
Use supported media experiences from the in-cabin screen.

<img src="assets/in-cab-media.webp" alt="Media interface displayed inside the coach cab" width="100%">

## 🧭 Navigation & technology

BusPlay's navigation stack is developed around live simulator data and map-aware route visualization. Its evolving systems include:

- **GPS Engine 2.0** — position processing, map matching and navigation tracking.
- **AI Navigator 4.0** — intelligent navigation analysis and road-awareness features.
- **Road & Navigation Rendering Engine** — 3D route geometry and road-surface alignment.
- **3D Environment Engine** — 3D map and environment visualization.
- **ETS2 telemetry integration** — vehicle data used to synchronize the experience with the simulator.

Feature availability can evolve between releases. Check the release notes for the exact changes included in each version.

## 🚀 Latest release — v1.1.4

**Anti-Teleportation GPS · Road Rendering Engine 3.5 · Volvo 9700 60 FPS**

- Anti-Teleportation Engine 1.0 improvements to separate raw telemetry, rendered position and map-matching layers.
- Improved 3D route alignment with road surfaces.
- Refinements for junctions, curved bridges and ramps.
- Speed-responsive GPU direction arrows, including reverse movement.
- Volvo 9700 display performance improvements.
- 3D elevation alignment and European road-marking refinements.

[Read the full v1.1.4 release notes](https://github.com/Selimssz/Busplay/releases/tag/v1.1.4).

## ⬇️ Download & installation

1. Visit the [latest release page](https://github.com/Selimssz/Busplay/releases/latest).
2. Download `BusPlaySetup.exe` from the release assets.
3. Run the installer and follow its setup instructions.
4. Launch BusPlay and configure the simulator integration as prompted.

**Direct installer:** [BusPlaySetup.exe](https://github.com/Selimssz/Busplay/releases/latest/download/BusPlaySetup.exe)

### Verify the v1.1.4 installer

Published SHA-256:

```text
5C663F0EC50F17E686A92502D95C1970DEC6CB4265106F960A055285CCC10E27
```

PowerShell verification:

```powershell
Get-FileHash .\BusPlaySetup.exe -Algorithm SHA256
```

Compare the output with the hash in the matching release notes.

## 🖥️ Compatibility

- Windows desktop application.
- Euro Truck Simulator 2 is required for simulator telemetry features.
- Follow the setup and compatibility notes provided with each release.

## 🔗 Links

- Website: https://busplay.fun/
- GitHub repository: https://github.com/Selimssz/Busplay
- Downloads: https://github.com/Selimssz/Busplay/releases
- Latest release: https://github.com/Selimssz/Busplay/releases/latest

## 📜 License

BusPlay is proprietary, closed-source software. Use and redistribution are governed by the [BusPlay End User License Agreement](LICENSE.txt). Euro Truck Simulator 2 and related marks belong to their respective owners. BusPlay is an independent project and does not claim official affiliation with SCS Software.

---

## 🇹🇷 Türkçe

BusPlay, otobüs simülasyonu topluluğu için geliştirilen navigasyon ve araç içi deneyim platformudur. Simülatör telemetrisi, GPS navigasyonu, özel harita arayüzü ve araç içi özellikleri tek bir deneyimde bir araya getirir.

### Öne çıkan deneyimler

- **Kabin içi navigasyon:** Sürüş sırasında rotayı araç içindeki ekranda takip etme.
- **Akıllı gösterge paneli:** Yolculuk bilgileri ve desteklenen araç içi uygulamalar.
- **3D GPS:** Navigasyonun araç gösterge ekranında görüntülenmesi.
- **Telefon bağlantısı:** Arama, kişiler, son aramalar, tuş takımı ve Bluetooth ses kontrolleri.
- **Medya deneyimi:** Desteklenen medya arayüzlerini kabin ekranından kullanma.

### Navigasyon teknolojileri

- **GPS Engine 2.0:** Konum işleme, harita eşleştirme ve navigasyon takibi.
- **AI Navigator 4.0:** Akıllı navigasyon analizi ve yol farkındalığı özellikleri.
- **Road & Navigation Rendering Engine:** 3D rota geometrisi ve yol yüzeyine hizalama.
- **3D Environment Engine:** 3D harita ve çevre görselleştirmesi.
- **ETS2 Telemetry Integration:** Simülatör verileriyle araç deneyiminin senkronizasyonu.

### v1.1.4 güncellemesi

- Anti-Teleportation Engine 1.0 iyileştirmeleri.
- Yol yüzeyine daha iyi oturan 3D rota çizimi.
- Kavşak, köprü ve rampa geometrisi düzeltmeleri.
- İleri ve geri harekette hıza duyarlı GPU yön okları.
- Volvo 9700 gösterge ekranında performans iyileştirmeleri.
- 3D yükseklik hizalaması ve Avrupa yol çizgilerinde geliştirmeler.

[**v1.1.4 sürüm notlarını incele**](https://github.com/Selimssz/Busplay/releases/tag/v1.1.4)

### İndir

[**BusPlay'i indir**](https://github.com/Selimssz/Busplay/releases/latest)

[**Resmî web sitesi**](https://busplay.fun/)

### Lisans

BusPlay kapalı kaynaklı, mülkiyetli bir yazılımdır. Kullanım ve dağıtım koşulları için [LICENSE.txt](LICENSE.txt) dosyasını inceleyin.

---

<div align="center">

**BUSPLAY — The road, reimagined.**

*Yolculuğun yeni deneyimi. 🚌*

</div>
