# List Prompt untuk Pertemuan 5
## Membaca Step Response Secara Sistematis

### Petunjuk Umum (Wajib Dibaca)

Gambar/diagram dalam presentasi sistem kendali **bukan dekorasi**. Di Pertemuan 5, gambar dipakai untuk membantu audiens memahami:
- **bentuk kurva respon waktu** (bagaimana `y(t)` berubah terhadap waktu),
- **cara membaca metrik performa** (rise time, peak time, overshoot, settling time, steady-state error),
- **perbedaan karakter sistem** (orde 1 vs orde 2),
- dan contoh **plot MATLAB** (untuk interpretasi kurva, bukan untuk coding).

Prinsip utama:
- **Diagram sederhana lebih baik daripada foto realistis.**
- Setiap gambar harus bisa Anda jelaskan dalam **10–20 detik**.
- Jika berupa grafik, wajib ada **sumbu waktu** dan label `y(t)`/output (minimal).
- Hindari gambar yang sudah masuk materi lanjut (Simulink, tuning, root locus, Nyquist, Routh).

Anda boleh mendapatkan gambar dengan:
- **Membuat sendiri** (PowerPoint / draw.io / Figma) atau **menghasilkan dengan AI**.
- **Mencari manual** (Google Images/YouTube) lalu merapikan ulang menjadi slide yang bersih.

---

## Gambar 1: Step Input dan Step Response (Konsep Dasar)

### Tujuan Gambar
Menunjukkan bahwa **step input** adalah perubahan mendadak pada input/target, dan **step response** adalah bentuk output `y(t)` yang mengejar nilai baru.

### Ciri-ciri Gambar yang Benar
- Dua panel (atau dua grafik kecil):
  - Panel A: **Step input** (0 → 1, atau nilai awal → nilai baru)
  - Panel B: **Step response** (kurva `y(t)` mendekat ke nilai akhir)
- Sumbu waktu jelas ("Time/Waktu")
- Label `r(t)` (input/target) dan `y(t)` (output) bila memungkinkan
- Tidak perlu angka detail; fokus pada bentuk kurva

### Contoh Prompt AI (Opsional)
> Create a clean two-panel vector diagram on a white background. Panel 1: "Step Input r(t)" showing a step from 0 to 1 on a time axis. Panel 2: "Step Response y(t)" showing an output curve rising toward 1 and settling. Use Indonesian labels for axes: "Waktu" and "Output/Amplitudo". Minimal and slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `step input vs step response diagram`
- `unit step response curve labeled`
- `grafik step input dan step response y(t)`

---

## Gambar 2: Impulse & Ramp Input (Sekilas)

### Tujuan Gambar
Membantu audiens mengenali **impulse input** (dorongan singkat) dan **ramp input** (target naik bertahap) serta responnya. Cukup satu gambar gabungan karena keduanya dibahas sekilas.

### Ciri-ciri Gambar yang Benar
- Tiga panel mini dalam satu gambar:
  - Panel 1: Step input + respon (sebagai acuan)
  - Panel 2: Impulse input (spike sempit) + respon (terguncang → kembali)
  - Panel 3: Ramp input (garis naik) + respon (mengikuti dengan lag)
- Label ringkas, tidak banyak teks
- Tidak perlu penjelasan matematika (delta function, integral, dll.)

### Contoh Prompt AI (Opsional)
> Create a three-panel vector diagram on white background showing: Panel 1: "Step" (input step + output curve), Panel 2: "Impulse" (narrow spike input + brief output deviation then return), Panel 3: "Ramp" (linear increasing input + output following with lag). Use Indonesian axis labels "Waktu" and "Output". Minimal, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `step impulse ramp input comparison diagram`
- `three standard test inputs control system`
- `grafik perbandingan step impulse ramp input output`

---

## Gambar 3: Transien vs Steady-State (Satu Kurva, Dua Area)

### Tujuan Gambar
Membantu audiens membedakan **di mana** bagian transien dan steady-state terlihat pada kurva — sebagai konteks untuk membaca metrik (bukan definisi ulang dari Pertemuan 4).

### Ciri-ciri Gambar yang Benar
- Satu kurva step response
- Bagian awal diberi highlight/warna "Transien" (area overshoot/osilasi)
- Bagian akhir diberi highlight/warna "Steady-state" (area datar)
- Label jelas, tidak banyak kalimat

### Contoh Prompt AI (Opsional)
> Create a step response curve y(t) vs time. Highlight the early region as "Transien" and the later stable region as "Steady-state". Use Indonesian labels only. White background, minimal callouts.

### Alternatif Kata Kunci Pencarian Manual
- `transient steady state step response labeled`
- `transient vs steady state response diagram`
- `grafik transien steady state step response`

---

## Gambar 4: "Peta Metrik" pada Step Response (Rise, Peak, Overshoot, Settling, y_ss, e_ss)

### Tujuan Gambar
Menjadi **satu gambar utama (anchor)** yang menunjukkan **di mana** setiap metrik performa dibaca pada kurva step response. Ini adalah gambar terpenting untuk Pertemuan 5.

### Ciri-ciri Gambar yang Benar
- Satu kurva step response dengan anotasi lengkap:
  - **Rise time (`t_r`)** — dua garis horizontal di level 10% dan 90% dari perubahan
  - **Peak time (`t_p`)** — titik puncak + garis vertikal ke sumbu waktu
  - **Maximum overshoot (%OS)** — jarak dari `y_ss` ke `y_peak`
  - **Settling time (`t_s`)** — pita toleransi ±2%/±5% dan titik "masuk permanen"
  - **`y_ss`** — garis horizontal di nilai akhir output
  - **Target `r`** — garis referensi (opsional, jika berbeda dari `y_ss`)
  - **`e_ss`** — jarak antara target `r` dan `y_ss`
- Sumbu waktu jelas
- Label ringkas (panah + kata pendek lebih baik daripada kalimat panjang)

### Contoh Prompt AI (Opsional)
> Create a clean annotated step response diagram (y(t) vs time) on a white background. Add callouts in Indonesian for: "Rise time t_r (10%–90%)", "Peak time t_p", "y_peak", "y_ss", "Overshoot (%OS)", "Settling time t_s (±2%)", and "Steady-state error e_ss (r − y_ss)". Use arrows and dashed reference lines. Minimal and slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `annotated step response rise time peak time overshoot settling time yss`
- `step response metrics diagram tr tp ts overshoot`
- `grafik step response anotasi waktu naik waktu tunak overshoot error tunak`

---

## Gambar 5: Orde 1 vs Orde 2 (Bentuk Kurva Monoton vs Overshoot/Osilasi)

### Tujuan Gambar
Membantu audiens mengenali dua bentuk umum respon:
- **Orde 1** (monoton, tanpa overshoot), dan
- **Orde 2** (bisa overshoot dan osilasi mereda).

### Ciri-ciri Gambar yang Benar
- Dua kurva berdampingan:
  - Orde 1: naik mendekat ke `y_ss` tanpa melewati
  - Orde 2: melewati `y_ss` lalu kembali (opsional: osilasi mereda)
- Label "Orde 1 (monoton)" dan "Orde 2 (overshoot)" jelas
- Tidak ada persamaan diferensial
- Sumbu waktu dan output yang sama untuk kedua kurva (agar perbandingan adil)

### Contoh Prompt AI (Opsional)
> Create a two-panel vector diagram. Left: "Respon Orde 1 (monoton)" showing a curve approaching y_ss without overshoot. Right: "Respon Orde 2 (overshoot)" showing a curve overshooting y_ss and then settling with small decaying oscillations. White background, Indonesian labels, minimal.

### Alternatif Kata Kunci Pencarian Manual
- `first order vs second order step response diagram`
- `overdamped underdamped step response sketch`
- `respon orde 1 dan orde 2 step response grafik`

---

## Gambar 6: Contoh Plot MATLAB `step(sys)` yang Dianotasi (Untuk Interpretasi)

### Tujuan Gambar
Memberi contoh plot yang mirip output MATLAB untuk melatih **membaca kurva**, bukan sekadar menampilkan screenshot tanpa konteks.

### Ciri-ciri Gambar yang Benar
- Plot step response (boleh dari MATLAB asli atau versi "vector" yang dibuat ulang)
- Ada sumbu:
  - "Time/Waktu" dan "Output/Amplitude"
- Ada anotasi minimal:
  - overshoot,
  - settling,
  - y_ss,
  - (opsional) rise time.
- Plot harus bersih: judul, label sumbu, dan skala waktu terlihat

### Contoh Prompt AI (Opsional)
> Create a MATLAB-like step response plot in vector style (not a photo). Include axes labeled "Waktu (s)" and "Output". Draw a curve with slight overshoot and settling. Add Indonesian callouts: "Overshoot", "Waktu Tunak (Settling)", "Nilai Tunak y_ss". White background, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `MATLAB step response plot example`
- `MATLAB step response annotated overshoot settling`
- `grafik step response matlab step(sys)`

---

## Gambar 7: Template Interpretasi Kurva (Format 4 Kalimat)

### Tujuan Gambar
Membantu Anda menyimpulkan satu plot secara rapi dengan format yang konsisten. Bisa ditaruh di slide ringkasan atau di slide PR.

### Ciri-ciri Gambar yang Benar
- Kotak/template berisi 4 baris (tanpa rumus):
  1) Rise time: cepat/lambat
  2) Overshoot (%OS): besar/kecil/tidak ada
  3) Settling time: cepat stabil/lama
  4) Steady-state error: ada/tidak, besar/kecil
- Desain bersih, bisa di-copy ke slide langsung
- Opsional: satu kolom "contoh kalimat" di samping setiap baris

### Contoh Prompt AI (Opsional)
> Create a clean slide template box titled "Format Interpretasi Plot (4 Kalimat)". Include four numbered rows in Indonesian: "1. Rise time: …", "2. Overshoot (%OS): …", "3. Settling time: …", "4. Steady-state error: …". Add example sentences in a lighter color. Minimal design, white background.

### Alternatif Kata Kunci Pencarian Manual
- `step response interpretation template rise time overshoot settling steady state error`
- `control system step response summary checklist`

---

## Gambar 8: Checklist Membaca Step Response (Urutan Langkah)

### Tujuan Gambar
Menunjukkan **urutan langkah** membaca step response secara visual — sebagai pendamping Slide 10 (Checklist).

### Ciri-ciri Gambar yang Benar
- Bisa berupa flowchart vertikal atau tabel langkah:
  1) Tentukan target `r`
  2) Baca `y_ss` → hitung `e_ss`
  3) Cari puncak → `t_p` dan `%OS`
  4) Tandai 10%/90% → `t_r`
  5) Pita toleransi ±2% → `t_s`
- Di samping setiap langkah, ada mini-kurva atau panah ke bagian kurva yang relevan
- Desain sederhana, tidak penuh warna

### Contoh Prompt AI (Opsional)
> Create a vertical flowchart titled "Checklist Membaca Step Response" with 5 numbered steps in Indonesian: "1. Tentukan target r", "2. Baca y_ss, hitung e_ss", "3. Cari puncak → t_p, %OS", "4. Tandai 10%–90% → t_r", "5. Pita ±2% → t_s". Add small curve snippets next to each step showing which part of the curve is being read. White background, minimal.

### Alternatif Kata Kunci Pencarian Manual
- `step response reading procedure checklist`
- `how to read step response metrics step by step`
- `prosedur membaca step response langkah`

---

## Important Notes for Students (Final Section)

Wajib dihindari:
- Grafik tanpa sumbu/label (membuat audiens tidak bisa memverifikasi cerita Anda).
- Gambar yang penuh teori lanjut (Laplace, transfer function, tuning, Simulink) untuk Pertemuan 5.
- Terlalu banyak gambar "mirip-mirip" tanpa alasan (lebih baik sedikit tapi kuat).

Disarankan:
- Gunakan **Gambar 4 (Peta Metrik)** sebagai "anchor" utama presentasi — ini gambar terpenting.
- Gunakan **Gambar 8 (Checklist)** sebagai panduan urutan saat Anda menjelaskan cara membaca plot.
- Jika memakai screenshot MATLAB, tambahkan anotasi panah/lingkaran: "overshoot", "settling", "y_ss".
- Uji diri Anda: "Apakah gambar ini membuat metrik respon waktu lebih mudah dipahami?" Jika tidak, sederhanakan atau ganti.
