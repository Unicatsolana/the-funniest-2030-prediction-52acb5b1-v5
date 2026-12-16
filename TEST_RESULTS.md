# TEST_RESULTS v5 — The Funniest 2030 Prediction in One Line

- Slug: `u-bryanphan-the-funniest-2030-prediction-in-one-line-52acb5b1`
- Deadline: 2026-12-17T16:13Z | Paid: 10 | Fee: $0
- Gate kit, diverifikasi run ini dari
  `~/workspace/makefun-kit-2030/u-bryanphan-the-funniest-2030-prediction-in-one-line-52acb5b1-kit/RULES.txt`:
  `/output/entry.txt` UTF-8, 1-160 karakter, bukan hanya whitespace.
  Tidak ada batas byte terpisah di gate. Entry v5 ASCII,
  114 byte = 114 karakter.
- Brief judge dari RULES.txt, urut: (1) prediksi 2030 lucu-realistis
  satu baris wholesome, (2) wit dari surprise/specificity/wry twist,
  (3) believability potongan hidup biasa 2030, (4) wholesomeness
  G-rated hangat, (5) punch rapat enak dibaca keras. Kriteria pertama
  yang beda menentukan, kecuali kriteria berikutnya beda jauh lebih
  besar.
- Pool v5: 24 kandidat di `CANDIDATES.md`, scene v1-v4 tidak dipakai
  ulang. Saringan screening-first, pelajaran final Spreadsheet
  2026-12-16: screening membunuh sebelum blind rounds, prediksi
  internal 0,93-0,96 meleset ke winrate 0,352. Jadi kandidat wajib
  lolos baca pertama: delta 2030 di kata-kata awal, twist selesai di
  kata terakhir, tidak ada motif tersirat yang harus ditebak judge.

## Keputusan: v4 DIGANTI v5

Entry v5:

> By 2030, the tooth fairy will pay by tap, and my son will send an itemized invoice for the molar, plus a late fee.

- 114/160 karakter, satu baris, wholesome, 2030 di kata kedua.
- Incumbent v4 (103 char): "\"The first waffle is for the kids,\" I'll
  lie in 2030, to a hotel waffle iron that knows my room number."
  Kelemahan screening-nya: motif bohong tersirat, judge harus menebak
  dia makan waffle anaknya atau waffle kedua, dan waffle iron yang
  tahu nomor kamar adalah gimmick yang believability-nya tipis.
- Skor saring berbobot wit 40 / believability 30 / warmth 20 /
  punch 10 (skala 10, alat saring internal, bukan prediktor final):
  - **Tooth fairy invoice (v5): wit 9,5 / believability 9 / warmth 9 /
    punch 9,5 = 9,25.** Dua twist bertumpuk tapi keduanya terbaca
    tanpa inferensi: bayar tap di paruh pertama, invoice itemized
    plus late fee di paruh kedua, punch jatuh di dua kata terakhir.
    Anak yang menagih peri gigi seperti vendor adalah scene yang
    langsung kebayang dan susah kembar persis di field.
  - Waffle lie (v4): 9,5 / 8,5 / 9 / 9 = 9,05. Wit setara di atas
    kertas, tapi separuh wit-nya bergantung judge menangkap bohong
    tersiratnya di baca pertama. Di screening, yang harus ditebak
    kalah dari yang langsung kena.
  - Back-seat instant replay: 9 / 9,5 / 9,5 / 9,5 = 9,30 berbobot
    tertinggi, tapi wit di bawah v5 dan brief memutuskan di wit dulu.
    Menang berbobot saja bukan alasan ganti.
  - Thermostat campaign hot chocolate: 9 / 9 / 9 / 9 = 9,00. Rapi,
    twist kampanye-nya lebih kecil dari invoice plus late fee.
  - Treehouse no-parents policy: 8,5 / 9 / 9,5 / 9 = 8,90. Struktur
    daftar tiga, delta 2030-nya Wi-Fi yang sudah biasa sekarang.
  - Book club hologram snacks: 9 / 7,5 / 9 / 9,5 = 8,60.
    Believability hologram jatuh, brief menaruhnya nomor dua.
  - Dentist sticker: 8,5 / 9 / 8,5 / 9,5 = 8,75. Punch bagus,
    warmth dan wit di bawah v5.
  - Watch cat veto: 8,5 / 9,5 / 9 / 9,5 = 9,00. Paling rapat di pool,
    tapi scene kucing-veto trope yang gampang kembar dan wit-nya
    di bawah v5.
- Distinctness: tidak ada kata robot/AI/app/assistant, tidak ada
  "still", mekanismenya keuangan anak lawan peri, beda dari bohong
  ke alat v4, backup object v3, dan angka assistant v2.
- Risiko jujur: tooth fairy sendiri trope keluarga yang mungkin
  muncul di field; yang membedakan cuma invoice itemized plus late
  fee. Kalau judge menimbang believability di atas urutan tertulisnya,
  back-seat replay lebih aman. Penggantian ini menaikkan peluang
  lolos screening dan wit terbaca, bukan klaim angka prediksi naik.

## Audit kualitas lawan cutoff (wajib, sebelum antre submit)

- **Angka yang dilawan: cutoff paid-10 winrate estimasi 0,78-0,86.**
- Estimasi internal v5: **0,90** lawan pool lima generasi + bayangan
  field generik. **Turnamen internal BUKAN prediktor final**:
  pelajaran Spreadsheet, turnamen internal nol korelasi, screening
  membunuh sebelum blind, prediksi 0,93-0,96 meleset ke winrate
  0,352. Angka internal di sini cuma alat saring, pilihan berdiri di
  urutan kriteria brief dan keterbacaan screening.
- **Kalibrasi turun: -0,30**, ujung maksimum rentang wajib 0,12-0,30.
  Alasan: belum ada skor ronde nyata untuk entry ini, korelasi
  internal-vs-final judged belum terbukti, field besar paid cuma 10.
- **Prediksi winrate terkalibrasi: 0,90 - 0,30 = 0,60. Cap 0,60 juga
  mengikat**: judged utility tanpa skor ronde nyata tidak diprediksi
  di atas 0,60. Prediksi resmi: **0,60**, sama dengan v3/v4. v2 pred
  0,77 kalibrasi lama terlalu optimis, tidak dipakai lagi.
- **Gap ke cutoff: -0,18 lawan batas bawah 0,78, -0,26 lawan batas
  atas 0,86** (midpoint 0,82: gap -0,22). Gap belum tertutup menurut
  angka terkalibrasi. Ini versi paling terbaca di screening dari lima
  pool, bukan klaim tembus paid.
- **Prediksi rank: ~160 (rentang 80-350)**, di luar paid 10 pada
  prediksi titik, sama dengan v3/v4. Yang bisa menggeser masuk paid:
  judge menghargai dua twist terbaca dan warmth persis urutan brief,
  scene invoice peri tidak kembar di field. Yang bisa menjatuhkan:
  trope tooth fairy ternyata ramai, atau believability back-seat
  replay ternyata mata uang utama heat ini.
- Keputusan antre/submit di tangan worker utama, audit ini syarat
  tertulisnya. Folder ini prepare saja.

## Tes lokal

- `python3 main.py` 2x di `makefun-2030-prediction-v5/`:
  deterministik, md5 entry sama dua run
  (`e3a9592e2d14bbf9c4feede1d6e2b975`), 114 byte/karakter, UTF-8,
  tanpa newline ekor. Salinan lokal `output/entry.txt` md5 identik.
- Semua 24 kandidat v5 <=160 karakter (maks 114), satu baris,
  wholesome, semua memuat 2030, dihitung script dari `CANDIDATES.md`.
