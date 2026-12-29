# Solar PV PVsyst Simulations

**PVsyst 8.1.2** ortamında hazırlanmış, şebeke bağlantılı (grid-connected) iki adet MW ölçekli güneş enerjisi santrali (GES) simülasyonu, performans raporu, finansal analiz ve tekno-ekonomik değerlendirme çalışması.

> **Gizlilik notu:** Paylaşım öncesinde her iki projeye ait gerçek saha adları, enlem/boylam koordinatları ve rakım bilgileri proje dosyalarından, meteoroloji dosyalarından ve PDF raporlarından anonimleştirilerek sansürlenmiştir (`Site A`, `Site B`, `REDACTED`).

## Klasör Yapısı

```text
solar-pv-pvsyst/
├── 01-fixed-tilt-1mw-ges/
│   ├── pvsyst/
│   │   ├── 01_Fixed_Tilt_1MW_GES_Project.PRJ
│   │   ├── Site_A_MN90.SIT
│   │   └── Site_A_MN90_SYN.MET
│   └── reports/
│       └── 01-fixed-tilt-1mw-pvsyst-report.pdf
├── 02-tracker-1.1mw-ges/
│   ├── pvsyst/
│   │   ├── 02_Tracker_1.1MW_GES_Project.PRJ
│   │   ├── 02_Tracker_1.1MW_GES_Project.VC0
│   │   ├── Site_B_MN90.SIT
│   │   └── Site_B_MN90_SYN.MET
│   └── reports/
│       ├── 02-tracker-1.1mw-pvsyst-report.pdf
│       └── 02-tracker-1.1mw-techno-economic-report.pdf
├── .gitignore
└── README.md
```

## Proje Karşılaştırma Özeti

| Özellik | Proje 1 — Sabit Eğimli 1 MW GES | Proje 2 — Tek Eksenli İzleyici 1.1 MW GES |
| --- | --- | --- |
| **Konum** | `Site A` (Türkiye, anonim) | `Site B` (Türkiye, anonim) |
| **Meteoroloji Verisi** | Meteonorm 9.0 dll (Sat=%100, Sentetik) | Meteonorm 9.0 dll (Sat=%100, Sentetik) |
| **Montaj Tipi** | Sabit düzlem (`30°` eğim / `0°` azimut) | Yatay K-G tek eksenli izleyici (`±60°`) |
| **PV Modül** | 1494 × `LR7-72HVH-670M` (670 Wp) | 1500 × `JKM-66HL5-BDV-735` (735 Wp) |
| **Dizi Yapısı** | 83 string × 18 seri | 60 string × 25 seri |
| **Toplam DC Güç** | **1001 kWp** | **1103 kWp** |
| **İnvertör** | 8 × `SUN2000-115KTL-M2` (920 kWac) | 4 × `LUNA2000-213KTL-H0` (852 kWac) |
| **DC / AC Oranı** | `1.09` | `1.29` |
| **Yıllık Enerji (`E_Grid`)** | **1,691,159 kWh/yıl** | **1,294,349 kWh/yıl** |
| **Spesifik Üretim** | **1,690 kWh/kWp/yıl** | **1,174 kWh/kWp/yıl** |
| **Performans Oranı (PR)** | **%88.31** | **%41.95** (revizyon gerekir) |
| **Toplam Yatırım** | 635,000 EUR (`0.63 EUR/Wp`) | 351,000 USD (`0.32 USD/Wp`) |
| **Geri Ödeme Süresi** | 3.7 yıl | 2.5 yıl |
| **LCOE** | 0.0057 EUR/kWh | 0.0143 USD/kWh |
| **NPV** | 2,796,123 EUR (27 yıl) | 3,096,355 USD (25 yıl) |
| **Net CO₂ Tasarrufu (30 yıl)** | 19,760.5 tCO₂ | 14,341.1 tCO₂ |

## 01 — Sabit Eğimli 1 MW GES (`01-fixed-tilt-1mw-ges/`)

Şebeke bağlantılı, serbest ufuk çizgisine sahip, yakın gölgelendirme tanımlanmamış 1 MWp sabit açılı referans tasarım.

| Dosya | Açıklama |
| --- | --- |
| [`01-fixed-tilt-1mw-pvsyst-report.pdf`](01-fixed-tilt-1mw-ges/reports/01-fixed-tilt-1mw-pvsyst-report.pdf) | 12 sayfalık PVsyst V8.1.2 simülasyon, kayıp diyagramı, tek hat şeması, finansal ve CO₂ raporu (anonimleştirilmiş) |
| [`01_Fixed_Tilt_1MW_GES_Project.PRJ`](01-fixed-tilt-1mw-ges/pvsyst/01_Fixed_Tilt_1MW_GES_Project.PRJ) | PVsyst proje dosyası (koordinat ve saha adı anonim) |
| [`Site_A_MN90.SIT`](01-fixed-tilt-1mw-ges/pvsyst/Site_A_MN90.SIT) | Aylık meteorolojik özet / saha dosyası (anonim) |
| [`Site_A_MN90_SYN.MET`](01-fixed-tilt-1mw-ges/pvsyst/Site_A_MN90_SYN.MET) | Meteonorm 9.0 saatlik sentetik ışınım ve sıcaklık verisi (anonim) |

**Öne çıkan teknik ve finansal değerler:**
- Yatay toplam ışınım (`GlobHor`): **1,679.6 kWh/m²/yıl**, kollektör düzleminde (`GlobInc`): **1,913.2 kWh/m²/yıl** (`+%13.9`), efektif (`GlobEff`): **1,862.0 kWh/m²/yıl**.
- Modül alanı: `4,036 m²` (hücre alanı `3,563 m²`); `50°C` çalışma noktasında `Pmpp = 937 kWp`, `Umpp = 756 V`, `Impp = 1,239 A`.
- Başlıca kayıplar: Sıcaklık `-%5.08`, IAM `-%2.68`, mismatch `-%2.00`, invertör çalışma `-%1.60`, omik kablo `-%1.04`, nominal güç kırpma `-%0.06`.
- Finansal varsayımlar: 27 yıl ömür (2027 başlangıç), `%2.00` enflasyon, `%7.00` iskonto oranı, `0.12000 EUR/kWh` satış tarifesi (20 yıl garanti, `+%2.0/yıl` artış), `10,472.39 EUR/yıl` enflasyonlu işletme maliyeti, **ROI `%440.3`**.

## 02 — Tek Eksenli İzleyici 1.1 MW GES (`02-tracker-1.1mw-ges/`)

Yatay Kuzey-Güney eksenli (`±60°`) güneş izleme sistemine sahip 1.1 MWp şebeke bağlantılı tasarım ve buna ait tekno-ekonomik bileşen analiz raporu.

| Dosya | Açıklama |
| --- | --- |
| [`02-tracker-1.1mw-pvsyst-report.pdf`](02-tracker-1.1mw-ges/reports/02-tracker-1.1mw-pvsyst-report.pdf) | 12 sayfalık PVsyst V8.1.2 simülasyon, kayıp diyagramı, tek hat şeması, finansal ve CO₂ raporu (anonimleştirilmiş) |
| [`02-tracker-1.1mw-techno-economic-report.pdf`](02-tracker-1.1mw-ges/reports/02-tracker-1.1mw-techno-economic-report.pdf) | 3 sayfalık Türkçe tekno-ekonomik ve bileşen analiz raporu (anonimleştirilmiş) |
| [`02_Tracker_1.1MW_GES_Project.PRJ`](02-tracker-1.1mw-ges/pvsyst/02_Tracker_1.1MW_GES_Project.PRJ) | PVsyst proje dosyası (koordinat ve saha adı anonim) |
| [`02_Tracker_1.1MW_GES_Project.VC0`](02-tracker-1.1mw-ges/pvsyst/02_Tracker_1.1MW_GES_Project.VC0) | PVsyst simülasyon varyantı (anonim) |
| [`Site_B_MN90.SIT`](02-tracker-1.1mw-ges/pvsyst/Site_B_MN90.SIT) | Aylık meteorolojik özet / saha dosyası (anonim) |
| [`Site_B_MN90_SYN.MET`](02-tracker-1.1mw-ges/pvsyst/Site_B_MN90_SYN.MET) | Meteonorm 9.0 saatlik sentetik ışınım ve sıcaklık verisi (anonim) |

**Öne çıkan teknik ve finansal değerler:**
- Yatay toplam ışınım (`GlobHor`): **1,926.6 kWh/m²/yıl**, izleyici düzleminde (`GlobInc`): **2,798.6 kWh/m²/yıl** (`+%45.3`), efektif (`GlobEff`): **2,776.6 kWh/m²/yıl**.
- Modül alanı: `4,660 m²` (hücre alanı `4,366 m²`); `50°C` çalışma noktasında `Pmpp = 1,022 kWp`, `Umpp = 947 V`, `Impp = 1,080 A`.
- Finansal varsayımlar: 25 yıl ömür (2027 başlangıç), `%2.00` enflasyon, `%0.00` iskonto oranı, `0.11000 USD/kWh` satış tarifesi (20 yıl garanti), `4,484.24 USD/yıl` enflasyonlu işletme maliyeti, **IRR `%39.51`**, **ROI `%882.2`**.

> **Mühendislik notu (PR = %41.95):** Tek eksenli izleyici tasarımında PR değeri standart GES aralığının (`%75–%85`) oldukça altında hesaplanmıştır. PVsyst kayıp diyagramı bu düşüşün iki ana nedenini göstermektedir:
> 1. **İnvertör nominal güç aşımı (clipping): `-%36.69`**
> 2. **İnvertör gerilim eşiği kaybı: `-%26.93`** — 25 seri modüllü dizinin `50°C` çalışma gerilimi (`Umpp = 947 V`), seçilen `LUNA2000-213KTL-H0` invertörünün `1100–1500 V` MPPT çalışma penceresinin altında kalmaktadır (yaz aylarında PR `0.14–0.15` seviyesine düşmektedir).
>
> Bu durum tekno-ekonomik raporda da revizyon uyarısı olarak not edilmiş olup bir sonraki iterasyonda dizi uzunluğu ve invertör eşleştirmesinin yeniden optimize edilmesi gerekir.

## Notlar ve Uyumluluk

- **PVsyst sürümü:** Tüm proje, saha ve meteoroloji dosyaları **PVsyst V8.1.2** ile oluşturulmuştur. PDF raporları PVsyst değerlendirme (evaluation/trial) modunda dışa aktarılmıştır.
- **Anonimleştirilmiş dosyaları yeniden çalıştırma:** Gizlilik amacıyla `.PRJ`, `.VC0`, `.SIT` ve `.MET` dosyalarındaki `Latitude`, `Longitude` ve `Altitude` alanları `[REDACTED]` olarak değiştirilmiştir. PVsyst içinde simülasyonu yeniden çalıştırmak isterseniz saha tanımını (Geographical Site) kendi konumunuza göre yeniden atamanız yeterlidir.
- **İlgili depo:** Güç elektroniği devre simülasyonları (doğrultucular, DC-DC dönüştürücüler, invertörler, `dq`/`PQ` kontrol ve PLL) için [power-electronics-psim](https://github.com/Cluod01/power-electronics-psim) deposuna göz atabilirsiniz.
