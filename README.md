# kariah_masjid



Berikut adalah tiga dokumen yang diminta:

---

📄 1. README.md – Panduan Cepat Meletakkan URL API


# MasjidEase – Panduan Meletakkan URL API Google Apps Script

Ikuti langkah di bawah untuk menyambungkan frontend `index.html` dengan backend Google Apps Script (GAS).

## Langkah 1: Dapatkan URL Web App GAS
1. Buka projek GAS anda di [script.google.com](https://script.google.com)
2. Klik **Deploy** → **New deployment**
3. Pilih jenis **Web app**
   - Execute as: `Me`
   - Who has access: `Anyone` (atau `Anyone with link` untuk ujian)
4. Klik **Deploy** dan **Authorize** jika perlu
5. **Salin URL** yang terhasil, contoh:  
   `https://script.google.com/macros/s/AKfycby.../exec`

## Langkah 2: Masukkan URL ke dalam `index.html`
1. Buka fail `index.html` dengan mana-mana editor teks
2. Cari baris berikut (sekitar baris 1990-2000):

```javascript
// ========================== API CONFIGURATION ==========================
// GANTIKAN URL INI DENGAN URL DEPLOY GAS ANDA
const GAS_URL = 'YOUR_GAS_WEB_APP_URL';
```

3. Gantikan 'YOUR_GAS_WEB_APP_URL' dengan URL sebenar, contoh:

```javascript
const GAS_URL = 'https://script.google.com/macros/s/AKfycby.../exec';
```

Langkah 3: Uji Sambungan

· Buka index.html dalam pelayar
· Klik menu Tetapan → Integrasi WhatsApp
· Di ruangan URL Google Apps Script, URL sepatutnya sudah diisi
· Klik Uji Sambungan – jika berjaya, akan muncul mesej Sambungan berjaya!

Nota

· Jika GAS menggunakan akses terhad (contoh: Anyone with link), pastikan anda membuka index.html dalam penyemak imbas yang sama dengan akaun Google yang diberi akses.
· Untuk production, tambahkan parameter ?key=... dalam URL dan sahkan di bahagian auth.gs.

Selesai. Sistem anda kini bersambung dengan backend.

```

---

## 📄 2. PRD_MasjidEase.md – Dokumentasi Keperluan Produk

```markdown
# PRD MasjidEase – Sistem Pengurusan Masjid Digital

**Versi:** 1.0  
**Tarikh:** 3 Jun 2025  
**Status:** Sedia untuk pembangunan

## Ringkasan
MasjidEase adalah sistem pengurusan masjid yang **ringan**, **mengikut norma masyarakat Malaysia**, dan **selamat**. Frontend HTML/CSS/JS disambungkan ke backend Google Apps Script (GAS) dengan Google Sheets sebagai pangkalan data. Sistem ini direka untuk memudahkan kerja AJK masjid tanpa memerlukan perubahan drastik pada cara kerja sedia ada.

## Objektif
- Menyediakan penyelesaian digital untuk **Ahli Kariah**, **Derma & Tabung**, **Program & Kehadiran**, **Sukarelawan**, **Booking & Tempahan** (dewan, ustaz), dan **Sewa & Bil**.
- Menggunakan **WhatsApp** sebagai medium notifikasi dan interaksi.
- Memastikan **keselamatan data** dengan hanya menyimpan 4 digit akhir IC, audit log, dan pengesahan dua pihak untuk transaksi besar.
- Mengurangkan persaingan dengan memberi tumpuan kepada masjid kariah bersaiz sederhana (200–1000 keluarga).

## Modul & Keperluan

### Modul A: Ahli Kariah
- **CRUD** (Tambah, Lihat, Kemaskini, Hapus) ahli kariah
- Data: `nama`, `noTelefon`, `alamat`, `ic4` (4 digit akhir), `kategori` (Biasa/Asnaf/AJK/OKU/Sukarelawan), `tarikhDaftar`
- Carian mengikut nama/telefon, penapisan mengikut kategori
- Eksport ke CSV

### Modul B: Derma & Tabung
- Cipta tabung derma (nama, sasaran, penerangan)
- Jana QR kod statik untuk setiap tabung
- Rekod derma tunai/QR/transfer bank
- Hantar resit WhatsApp jika nombor telefon diberikan
- Laporan derma mengikut bulan dan tabung
- Paparan progress (bar) untuk setiap tabung

### Modul C: Program & Kehadiran
- Tambah program (nama, tarikh mula/tamat, masa, lokasi, penceramah)
- Paparan jadual program dalam bentuk senarai
- Rekod kehadiran jemaah melalui QR scan atau manual (admin)
- Ringkasan kehadiran (jumlah, peratusan, kaedah)

### Modul D: Sukarelawan
- Daftar sukarelawan (rujuk ke ID kariah)
- Assign tugasan (tugasan, tarikh, masa)
- Sukarelawan boleh sahkan kehadiran
- Reminder WhatsApp 24 jam sebelum tugasan

### Modul E: Booking & Tempahan
#### E1. Tempahan Dewan
- Senarai dewan/bilik dengan kapasiti & harga sewa
- Tempahan dengan tarikh/mula, nama penyewa, no telefon, tujuan
- Kelulusan tempahan oleh admin (status: Pending → Diluluskan/Ditolak)
- Invois & reminder bayaran

#### E2. Tempahan Ustaz
- Senarai ustaz (nama, bidang, kadar)
- Tempahan untuk majlis (tahlil, doa selamat, ceramah, nikah)
- Admin assign ustaz, ustaz boleh terima/tolak

#### E3. Penyewa Tetap & Bil Utiliti
- Daftar penyewa tetap (nama, unit, kadar sewa bulanan, tarikh mula sewa)
- Input bil elektrik/air, auto kira jumlah sewa
- Rekod bayaran, baki automatik
- Hantar reminder bayaran melalui WhatsApp
- Aduan penyewa (paip bocor, lampu rosak) – admin boleh selesaikan

### Modul F: Laporan & Dashboard
- Statistik ringkas (jumlah kariah, derma bulan ini, program minggu ini, tempahan pending)
- Laporan bulanan komprehensif (derma, sewa, kehadiran) – boleh dieksport sebagai PDF (mock)

### Modul G: Tetapan & Integrasi
- Maklumat masjid (nama, alamat, telefon)
- Integrasi WhatsApp (API Key Twilio/WATI, nombor WhatsApp masjid)
- URL Google Apps Script (untuk ujian sambungan)

## Keperluan Bukan Fungsional
- **Keselamatan:** Simpan 4 digit IC sahaja; audit log untuk tindakan kritikal; dua pengesah untuk transaksi >RM300.
- **Prestasi:** Masa muat halaman <2 saat; sokongan offline minimum (data cache).
- **Kebolehgunaan:** Antara muka yang responsif, menggunakan ikon dan label yang jelas, sokongan bahasa Melayu.
- **Ketersediaan:** Backend GAS boleh diakses 24/7 dengan had penggunaan percuma Google (cukup untuk masjid bersaiz sederhana).

## Siapa Pengguna?
| Peranan | Keperluan |
|---------|------------|
| Imam / Nazir | Laporan bulanan, kelulusan tempahan, pantau aktiviti |
| Bendahari | Rekod derma, jana resit, laporan kewangan |
| AJK Program | Jadual program, rekod kehadiran |
| AJK Sukarelawan | Urus tugasan, reminder |
| AJK Kebajikan | Urus aduan penyewa, sewa & bil |
| Jemaah | Derma online, tempah dewan/ustaz, lihat program |

## Metrik Kejayaan (KPI)
- 10 masjid/surau aktif dalam 3 bulan pertama
- 70% tugasan sukarelawan disahkan hadir
- Tiada kebocoran data dilaporkan
- Purata masa untuk rekod derma <30 saat

## Risiko & Mitigasi
| Risiko | Mitigasi |
|--------|-----------|
| AJK masjid enggan guna sistem | Latihan percuma, sokongan WhatsApp group |
| Data bocor | Encryption, audit log, 2FA untuk admin |
| Kuarantin QR kod palsu | Parameter unik + laporan harian transaksi |
| Had percuma GAS melebihi | Gunakan PropertiesService untuk caching, atau naik taraf ke GAS Workspace |

**Dokumen ini adalah panduan utama untuk pembangunan. Segala perubahan perlu direkodkan di sini.**
```

---

📄 3. schema_google_sheets.md – Skema Lengkap dengan Contoh Data

```markdown
# Skema Google Sheets untuk MasjidEase

Setiap sheet berikut **wajib** mempunyai baris header seperti di bawah. Anda boleh mengisi contoh data untuk memudahkan ujian.

---

## 1. `kariah`
| id | nama | noTelefon | alamat | ic4 | kategori | tarikhDaftar |
|----|------|-----------|--------|-----|----------|---------------|
| 1 | Ahmad Syukri bin Hassan | 0123456789 | No.12, Jalan Maju 3 | 5678 | Biasa | 2025-06-01 |
| 2 | Puan Norlia binti Saad | 0112345678 | No.5, Lorong Murni 2 | 1234 | AJK | 2025-06-02 |

---

## 2. `tabung`
| id | namaTabung | target | bakiTerkumpul | qrCodeId |
|----|------------|--------|---------------|----------|
| 1 | Tabung Masjid Utama | 20000 | 12840 | QR-TBG-001 |
| 2 | Tabung Anak Yatim | 5000 | 4200 | QR-TBG-002 |

---

## 3. `derma`
| id | idTabung | jumlah | namaPemberi | noTelefonPemberi | kaedah | tarikh |
|----|----------|--------|-------------|------------------|--------|--------|
| 1 | 1 | 200 | Encik Razif | 0182345678 | Tunai | 2025-06-03 |
| 2 | 2 | 50 | Tanpa Nama | — | QR / e-Wallet | 2025-06-03 |

---

## 4. `program`
| id | namaProgram | tarikhMula | tarikhTamat | lokasi | penceramah |
|----|-------------|------------|-------------|--------|------------|
| 1 | Kuliah Subuh | 2025-06-03 | 2025-06-03 | Surau Utama | Ustaz Ridhwan |
| 2 | Kelas Al-Quran Remaja | 2025-06-04 | 2025-06-04 | Bilik Kuliah 1 | Ustaz Faisal |

---

## 5. `kehadiran`
| id | idProgram | noTelefonJemaah | waktuCheckin |
|----|-----------|-----------------|--------------|
| 1 | 1 | 0123456789 | 2025-06-03T05:28:00Z |
| 2 | 1 | 0134567890 | 2025-06-03T05:30:00Z |

---

## 6. `sukarelawan`
| id | idKariah | bidang | status |
|----|----------|--------|--------|
| 1 | 4 | Kebersihan | Aktif |
| 2 | 10 | Keamanan | Aktif |

---

## 7. `tugasan`
| id | idSukarelawan | tugasan | tarikh | masa | status |
|----|---------------|---------|--------|------|--------|
| 1 | 1 | Jaga pintu masuk, Solat Jumaat | 2025-06-03 | 11:30 PG | Disahkan |
| 2 | 2 | Kutip kasut jemaah | 2025-06-03 | 11:30 PG | Disahkan |

---

## 8. `dewan`
| id | namaDewan | kapasiti | hargaSewa |
|----|-----------|----------|-----------|
| 1 | Dewan Utama | 400 | 500 |
| 2 | Bilik Kuliah 1 | 80 | 150 |

---

## 9. `tempahan_dewan`
| id | idDewan | tarikhMula | tarikhTamat | namaPenyewa | noTelefonPenyewa | tujuan | status | jumlahBayaran | buktiBayaran |
|----|---------|------------|-------------|-------------|------------------|--------|--------|---------------|--------------|
| 1 | 1 | 2025-06-08 | 2025-06-08 | PIBG SK Maju | 0123456789 | Majlis Haul | Pending | 0 | |

---

## 10. `ustaz`
| id | namaUstaz | bidang | kadar |
|----|-----------|--------|-------|
| 1 | Ustaz Mohd Ridhwan | Ceramah / Tahlil | RM 200 – 500 |
| 2 | Ustaz Faisal Amin | Kelas Al-Quran | RM 100 / sesi |

---

## 11. `tempahan_ustaz`
| id | idUstaz | tarikh | masa | lokasi | namaPemohon | noTelefonPemohon | status |
|----|---------|--------|------|--------|-------------|------------------|--------|
| 1 | 1 | 2025-06-05 | 20:00 | Kampung Maju | Keluarga Shahril | 0112345678 | Diterima |

---

## 12. `penyewa_tetap`
| id | nama | unit | kadarSewa | tarikhMula |
|----|------|------|-----------|------------|
| 1 | Kedai Gunting Rambut Maju | Kedai A1 | 350 | 2024-01-01 |
| 2 | Restoran Nasi Lemak Ibu | Kedai A2 | 420 | 2024-03-15 |

---

## 13. `bil`
| id | idPenyewa | bulan | bilElektrik | bilAir | jumlahSewa | jumlahBayar | baki |
|----|-----------|-------|-------------|--------|------------|-------------|------|
| 1 | 1 | 2025-05 | 80 | 20 | 450 | 450 | 0 |
| 2 | 2 | 2025-05 | 120 | 30 | 570 | 0 | 570 |

---

## 14. `aduan`
| id | idPenyewa | aduan | tarikh | status |
|----|-----------|-------|--------|--------|
| 1 | 2 | Paip bocor di dapur | 2025-06-01 | Selesai |
| 2 | 1 | Lampu koridor rosak | 2025-06-03 | Baru |

---

## Cara Guna Skema Ini

1. Buka Google Sheets → **File** → **New** → **Blank spreadsheet**
2. Untuk setiap sheet, klik `+` di kiri bawah dan namakan mengikut nama di atas
3. Pada baris pertama setiap sheet, **tulis header** persis seperti di atas (huruf besar kecil mesti sama)
4. Isi contoh data (baris 2 dan seterusnya) untuk memudahkan ujian backend
5. Salin **ID spreadsheet** dari URL (contoh: `https://docs.google.com/spreadsheets/d/1ABC123.../edit` – `1ABC123` adalah ID)
6. Letakkan ID tersebut dalam `sheetUtils.gs` (pembolehubah `SPREADSHEET_ID`)

---

## Nota Penting
- Lajur `id` adalah **nombor unik** (boleh guna `new Date().getTime()` atau nombor auto increment)
- Untuk tarikh, gunakan format `YYYY-MM-DD` (contoh: `2025-06-03`) atau `YYYY-MM-DDTHH:MM:SSZ` untuk waktu penuh.
- Data dummy boleh dikekalkan untuk tujuan demonstrasi; backend akan membaca dan mengemas kininya.

**Skema ini mesti disediakan SEBELUM backend GAS di-deploy.**
```

---

Kesimpulan: Anda kini mempunyai tiga dokumen sedia guna. Simpan setiap satu dengan nama fail yang dinyatakan dan letakkan dalam folder projek anda.


