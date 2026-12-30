<div align="center">

  <img src="packaging/icons/onair_1024.png" alt="OnAir SDR" width="140">

  # OnAir SDR

  **Tek bir yazılım tanımlı radyoyla TV, radyo, uçak, gemi, uydu, telsiz ve daha fazlası — 412 kip.**  
  **TV, radio, aircraft, ships, satellites, two-way radio and more — 412 modes with one software-defined radio.**

  <img src="https://img.shields.io/github/stars/ptmy53/OnAir?style=flat&label=stars&labelColor=555555&color=dfb317&logo=github&logoColor=white" alt="stars">
  <a href="https://github.com/adswill/OnAir-SDR/releases/latest"><img src="https://img.shields.io/github/v/release/adswill/OnAir-SDR?style=flat&label=latest&labelColor=555555&color=007ec6" alt="latest upstream release"></a>
  <img src="https://img.shields.io/github/forks/ptmy53/OnAir?style=flat&label=forks&labelColor=555555&color=007ec6&logo=github&logoColor=white" alt="forks">
  <img src="https://img.shields.io/badge/licence-GPL--3.0-007ec6?style=flat&labelColor=555555" alt="licence GPL-3.0">
  <img src="https://img.shields.io/badge/platform-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux%20%C2%B7%20Android-2eb851?style=flat&labelColor=555555" alt="platform Windows · macOS · Linux · Android">

  <img src="https://img.shields.io/badge/made%20by-ptmy53-ff69b4?style=flat&labelColor=555555" alt="made by ptmy53">
  <a href="https://github.com/ptmy53"><img src="https://img.shields.io/github/followers/ptmy53?label=Follow%20@ptmy53&style=social" alt="Follow @ptmy53 on GitHub"></a>

  <br>

  <a href="https://github.com/adswill/OnAir-SDR/releases/latest"><b>⬇️ En son sürümü indir (upstream) / Download the latest release (upstream)</b></a>

</div>

---

> **Not / Note:** Bu depo, [adswill/OnAir-SDR](https://github.com/adswill/OnAir-SDR) projesinin **ptmy53 tarafından senkronize edilen çatalıdır (fork)** ve kaynak kodu değiştirilmemiştir. Resmî sürümler, ayrıntılı belgeler ve güncellemeler upstream depoda yayınlanır.  
> This repository is the **ptmy53 fork of [adswill/OnAir-SDR](https://github.com/adswill/OnAir-SDR)**, synced with upstream; the source code is unmodified. Official releases, full documentation and updates are published in the upstream repository.

---

## 🇹🇷 Türkçe

### OnAir SDR nedir?

**OnAir SDR**, tek bir yazılım tanımlı radyo (SDR) cihazıyla yüzlerce farklı telsiz standardını dinleyebilen ücretsiz ve açık kaynak bir alıcıdır. Windows, macOS, Linux ve Android üzerinde çalışır; **36 grupta 412 kip** sunar:

- **TV:** DVB-T/T2, DVB-S/S2/S2X, DVB-C/C2, ATSC 1.0 / 3.0, ISDB-T, DTMB, analog TV, IPTV, FPV video ve daha fazlası
- **Radyo:** DAB / DAB+, FM, DRM, AM, kısa dalga ve dijital ses kipleri
- **Havacılık:** ADS-B uçak haritası, ACARS, VDL2
- **Denizcilik:** AIS gemi takibi
- **Uydu ve konum:** GNSS, meteoroloji uyduları, uydu telemetrisi
- **Amatör telsiz ve dijital ses:** FT8, PSK31, CW, DMR, P25, NXDN, D-STAR ve diğer kipler
- **Spektrum analizörü:** Spektrum ve waterfall görünümü, sinyal analizi
- **Cep telefonu kuleleri** ve daha birçok veri servisi

### Özellikler

- 412 kip ve 36 grup; spectrum, waterfall ve demodülatör görünümleri
- Çoklu platform: Windows, macOS, Linux ve Android
- Geniş SDR donanım desteği: RTL-SDR, HackRF, Airspy, SDRplay, BladeRF, LimeSDR, PlutoSDR, USRP ve daha fazlası
- Uçak haritası (ADS-B), gemi haritası (AIS), DAB ensemble görünümü, GNSS ve uydu alıcıları
- Komut satırı sunucusu, web arayüzü, uzaktan erişim ve kayıt araçları
- GPL-3.0 lisansıyla tamamen açık kaynak

### Ekran görüntüleri

| Spektrum ve DVB-T | ADS-B uçak haritası | DAB+ ensemble |
|---|---|---|
| ![Spektrum](docs/img/main.jpg) | ![ADS-B](docs/img/adsb.jpg) | ![DAB](docs/img/dab.jpg) |
| ![FM](docs/img/fm.jpg) | ![AIS](docs/img/ais.jpg) | ![Dokunmatik arayüz](docs/img/touch.jpg) |
| FM radyo | AIS gemi takibi | Dokunmatik arayüz |

### İndirme

Resmî sürümler ve platform paketleri upstream Releases sayfasındadır:

- **Releases:** https://github.com/adswill/OnAir-SDR/releases/latest
- **Web sitesi:** https://on-air.dev
- **Belgeler:** https://on-air.dev/docs/
- **Mimari:** [ARCHITECTURE.md](ARCHITECTURE.md)

### Derleme

Derleme adımları, bağımlılıklar ve platform notları için upstream [README](https://github.com/adswill/OnAir-SDR#readme) ve [ARCHITECTURE.md](ARCHITECTURE.md) dosyalarına bakın.

### Sürüm notları

Sürüm değişiklikleri upstream **[Releases](https://github.com/adswill/OnAir-SDR/releases)** sayfasında yayınlanır.

### Lisans

GPL-3.0 — ayrıntılar için upstream [LICENSE](https://github.com/adswill/OnAir-SDR/blob/main/LICENSE) dosyasına bakın.

---

## 🇬🇧 English

### What is OnAir SDR?

**OnAir SDR** is a free and open-source receiver that can listen to hundreds of radio standards with a single software-defined radio (SDR) device. It runs on Windows, macOS, Linux and Android and offers **412 modes in 36 groups**:

- **TV:** DVB-T/T2, DVB-S/S2/S2X, DVB-C/C2, ATSC 1.0 / 3.0, ISDB-T, DTMB, analog TV, IPTV, FPV video and more
- **Radio:** DAB / DAB+, FM, DRM, AM, shortwave and digital audio modes
- **Aviation:** ADS-B aircraft map, ACARS, VDL2
- **Marine:** AIS ship tracking
- **Satellites and positioning:** GNSS, weather satellites, satellite telemetry
- **Ham radio and digital voice:** FT8, PSK31, CW, DMR, P25, NXDN, D-STAR and other modes
- **Spectrum analyser:** Spectrum and waterfall views, signal analysis
- **Cell towers** and many more data services

### Features

- 412 modes in 36 groups; spectrum, waterfall and demodulator views
- Cross-platform: Windows, macOS, Linux and Android
- Broad SDR hardware support: RTL-SDR, HackRF, Airspy, SDRplay, BladeRF, LimeSDR, PlutoSDR, USRP and more
- Aircraft map (ADS-B), ship map (AIS), DAB ensemble view, GNSS and satellite receivers
- Command-line server, web interface, remote access and recording tools
- Fully open source under GPL-3.0

### Screenshots

| Spectrum and DVB-T | ADS-B aircraft map | DAB+ ensemble |
|---|---|---|
| ![Spectrum](docs/img/main.jpg) | ![ADS-B](docs/img/adsb.jpg) | ![DAB](docs/img/dab.jpg) |
| ![FM](docs/img/fm.jpg) | ![AIS](docs/img/ais.jpg) | ![Touch UI](docs/img/touch.jpg) |
| FM radio | AIS ship tracking | Touch interface |

### Download

Official releases and platform packages are on the upstream Releases page:

- **Releases:** https://github.com/adswill/OnAir-SDR/releases/latest
- **Website:** https://on-air.dev
- **Docs:** https://on-air.dev/docs/
- **Architecture:** [ARCHITECTURE.md](ARCHITECTURE.md)

### Building

See the upstream [README](https://github.com/adswill/OnAir-SDR#readme) and [ARCHITECTURE.md](ARCHITECTURE.md) for build steps, dependencies and platform notes.

### Release notes

Version changes are published on the upstream **[Releases](https://github.com/adswill/OnAir-SDR/releases)** page.

### License

GPL-3.0 — see the upstream [LICENSE](https://github.com/adswill/OnAir-SDR/blob/main/LICENSE) for details.
