# Devir notu — Kavala Facility Security Handbook

Tarih: 11 Aralık 2026

## 1. Şu ana kadar bitenler

### Kitap 1 — Facility Security Handbook (264 sayfa)
- İçinde Cilt I–IV ve Doğrulama Kaydı var.
- Yeni stratejik kapakla birlikte OneDrive'a konuldu.
- OneDrive yeri: `Kavala Facility Security Handbook/Facility_Security_Handbook_Book1_Complete.pdf`

### Kitap 2 — Legislation & Standards (692 sayfa)
- OneDrive'a iki parça halinde konuldu (yükleme sınırı yaklaşık 7,5 MB olduğu için):
  - `Facility_Security_Handbook_Book2_Part1_Legislation_and_D01-D05.pdf`
  - `Facility_Security_Handbook_Book2_Part2_Standards_D06-D12.pdf`

### Diğer dosyalar
- Ayrı ciltler: OneDrive `Separate volumes` klasöründe 6 PDF var.
- Kapak önizlemesi: `Kapak_Stratejik_Onizleme.png`
- Derleme betikleri yedeği: `Build_Scripts_Backup.zip` (Python/Node betikleri ve kaynak HTML'ler)

## 2. Devam eden iş: Book 3 — The Security Manager's Field Manual

- Claude Docs'ta duruyor (bulutta kalıcı, her ortamdan açılır):
  https://claude.ai/artifact/Y2F3Z72qbXMXaq8fuDv8Gd
- Yazılan bölümler:
  - How to use
  - Part C — Çevre güvenliği (çit, temiz alan, kapılar, aydınlatma)
  - Part D — Alarm sensörleri
- Kalan bölümler:
  - A — İlk 100 gün
  - B — Tehdit ve risk
  - E — CCTV
  - F — Geçiş kontrolü
  - G — Kontrol odası
  - H — Nöbet ve devriye
  - I — Dronlara karşı tedbirler (karşı-İHA)
  - J — İçeriden tehdit
  - K — Bilgi güvenliği, ihracat kontrolü, ziyaretçi
  - L — Olay ve kriz
  - M — Test ve denetim
  - N — Kontrol listeleri
  - Ek — ABD kaynak kütüphanesi
- Kural: her sayı ve süre kaynaklı yazılır, örneğin [UFC 4-021-02 §3-5.5]. Yunan veya AB kuralı ABD yönteminin önüne geçer ve Kitap 2'deki metne atıf yapılır.

## 3. Book 3 için indirilen ABD kaynakları (kamuya açık, ücretsiz)

| No | Belge | Adres |
|---|---|---|
| US01 | UFC 4-021-02 Electronic Security Systems (28 Temmuz 2025) | https://www.wbdg.org/FFC/DOD/UFC/ufc_4_021_02_2025.pdf |
| US02 | UFC 4-022-03 Security Fences and Gates (2013) | https://www.wbdg.org/FFC/DOD/UFC/ufc_4_022_03_2013.pdf |
| US03 | FM 3-19.30 Physical Security (ABD Ordusu) | https://www.vdf.virginia.gov/pdf/Training/FM%203-19.30.pdf |
| US05 | IC Tech Spec for ICD/ICS 705 v1.5.1 (güvenli oda / SCIF) | https://www.dni.gov/files/NCSC/documents/Regulations/IC_Technical_Specifications_for_Construction_and_Management_of_Sensitive_Compartmented_Information_Facilities_v151_PDF.pdf |
| US07 | ISC Risk Management Process (2021) | https://www.wbdg.org/FFC/DHS/isc_risk_mgmt_process_2021.pdf |
| US09 | UFC 4-022-02 Vehicle Barriers | https://www.wbdg.org/FFC/DOD/UFC/ufc_4_022_02_2009_c1.pdf |
| US10 | NIST SP 800-116 Rev.1 (kartlı geçiş sistemleri) | https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-116r1.pdf |
| US11 | UFC 4-020-01 Security Engineering Planning | https://www.wbdg.org/FFC/DOD/UFC/ufc_4_020_01_2008.pdf |
| US12 | UFC 4-010-01 Antiterrorism Standards (2018, Change 3) | https://wbdg.org/FFC/DOD/UFC/ufc_4_010_01_2018_c3.pdf |
| US13 | 32 CFR Part 117 (NISPOM, savunma sanayii güvenlik kuralları) | https://www.ecfr.gov/current/title-32/part-117 |
| US18 | DOE Physical Security, Chapter 1 | https://www.energy.gov/sites/prod/files/2019/09/f67/Chapter-1-Physical-Security_9-11-19.pdf |

### Otomatik indirmeyi engelleyen siteler
Bunları tarayıcıdan sen indirip klasöre koyarsan eklerim:
- DoD 5200.08-R Physical Security Program: https://www.esd.whs.mil/Portals/54/Documents/DD/issuances/dodm/520008rm.PDF
- CISA Insider Threat Mitigation Guide: https://www.cisa.gov/resources/insider-threat-mitigation-guide
- DHS SAVER CCTV / Video Security Systems Technology Handbook: https://www.dhs.gov/group/13025/saver/video-security-systems-technology

## 4. Bilgisayar ortamından devam etmek için

1. Yeni oturumda bu notu göster. Book 3'ün bağlantısı yukarıda; kaldığı yerden yazılır.
2. Kaynak PDF'leri yukarıdaki adreslerden yeniden indirmek birkaç dakika sürer.
3. Kitapları yeniden derlemek gerekirse `Build_Scripts_Backup.zip` açılır.
   - Gerekenler: Python3, pypdf, bs4, pdfplumber, Node ve Playwright (Chromium).
   - Yazı tipleri: Noto Serif, Noto Sans, Cormorant Garamond, Oswald, Barlow Condensed (Google Fonts).
4. Bulut oturumunun geçici klasörü silinebilir. Kalıcı olanlar OneDrive'daki dosyalar ve Claude Docs'taki kitaplardır.
