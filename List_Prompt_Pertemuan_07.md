# List Prompt untuk Pertemuan 7
## Pemilihan Controller & Verifikasi Hasil

### Petunjuk Umum (Wajib Dibaca)

Gambar/diagram dalam presentasi Pertemuan 7 membantu audiens memahami:
- **jenis-jenis controller** (on-off, P, PI, PD, PID) secara konseptual,
- **cara kerja masing-masing controller** (aksi terhadap error),
- **prosedur verifikasi** (cek metrik dari kurva),
- **proses iterasi** (ubah parameter → simulasi → cek lagi).

Prinsip utama:
- **Diagram konseptual** (blok controller + plant) lebih baik daripada screenshot Simulink kompleks.
- **Kurva perbandingan** (sebelum vs sesudah controller, atau iterasi 1 vs iterasi 2) sangat membantu.
- Setiap gambar harus bisa Anda jelaskan dalam **10–20 detik**.

Anda boleh mendapatkan gambar dengan:
- **Membuat sendiri** (PowerPoint / draw.io / Figma) atau **menghasilkan dengan AI**.
- **Mencari manual** (Google Images) lalu merapikan ulang menjadi slide yang bersih.

---

## Gambar 1: Diagram Alur (G_plant → Controller → Simulasi & Verifikasi)

### Tujuan Gambar
Menunjukkan transisi dari "model plant" (Pert. 6) ke "desain controller" (Pert. 7) hingga verifikasi hasil.

### Ciri-ciri Gambar yang Benar
- Tiga kotak berurutan:
  - **Kotak 1:** "G_plant (Pert. 6)" dengan simbol G_p(s)
  - **Kotak 2:** "Pilih Controller (Pert. 7)" dengan simbol G_c(s)
  - **Kotak 3:** "Simulasi & Verifikasi" dengan ikon kurva + checklist
- Panah menghubungkan ketiga kotak dari kiri ke kanan
- Opsional: kotak keempat "Hasil Memenuhi Spesifikasi" dengan ikon centang

### Contoh Prompt AI (Opsional)
> Create a three-box flow diagram on white background. Box 1: "G_plant (Pert. 6)" with "G_p(s)" symbol. Box 2: "Pilih Controller (Pert. 7)" with "G_c(s)" symbol. Box 3: "Simulasi & Verifikasi" with step response curve icon and checkmark. Connect with arrows left to right. Minimal vector style, Indonesian labels.

### Alternatif Kata Kunci Pencarian Manual
- `control system design workflow plant to controller`
- `controller design verification process diagram`
- `diagram alur desain controller sistem kendali`

---

## Gambar 2: Flowchart 5 Langkah dengan Highlight Langkah 3-5

### Tujuan Gambar
Mengingatkan audiens tentang prosedur 5 langkah (dari Pert. 6), dengan penekanan pada langkah 3-5 yang dibahas di Pert. 7.

### Ciri-ciri Gambar yang Benar
- Flowchart vertikal 5 kotak (sama seperti Pert. 6)
- Kotak 1-2 dengan warna netral atau abu-abu (sudah dibahas di Pert. 6)
- **Kotak 3-5 dengan warna highlight** (hijau/biru) untuk menunjukkan fokus Pert. 7:
  - Kotak 3: "Pilih Controller & Tentukan G_c(s)"
  - Kotak 4: "Simulasi Step Response"
  - Kotak 5: "Cek Spesifikasi → Iterasi jika perlu"
- Panah iterasi dari kotak 5 kembali ke kotak 3

### Contoh Prompt AI (Opsional)
> Create a vertical flowchart on white background with 5 numbered boxes. Boxes 1-2 in gray: "1. Pilih Konfigurasi", "2. Tentukan G_plant(s)". Boxes 3-5 in highlighted color (green or blue): "3. Pilih Controller & Tentukan G_c(s)", "4. Simulasi Step Response", "5. Cek Spesifikasi → Iterasi jika perlu". Add downward arrows connecting boxes. Add loop arrow from box 5 back to box 3 labeled "Iterasi". Minimal vector style, Indonesian labels.

### Alternatif Kata Kunci Pencarian Manual
- `5 step control system design flowchart highlighted`
- `iterative design process diagram controller`
- `flowchart prosedur perancangan controller dengan iterasi`

---

## Gambar 3: Jenis-jenis Controller (Tabel/Diagram Perbandingan)

### Tujuan Gambar
Memberikan ringkasan visual jenis controller (on-off, P, PI, PD, PID) dengan kelebihan dan kekurangannya.

### Ciri-ciri Gambar yang Benar
- Tabel atau diagram dengan 5 kolom:
  - **Kolom 1:** Jenis (On-off, P, PI, PD, PID)
  - **Kolom 2:** Rumus/simbol (G_c(s))
  - **Kolom 3:** Kelebihan (singkat, 1-2 kata)
  - **Kolom 4:** Kekurangan (singkat, 1-2 kata)
  - **Kolom 5:** Cocok untuk (aplikasi/kebutuhan)
- Desain bersih, tidak penuh teks panjang

### Contoh Prompt AI (Opsional)
> Create a clean comparison table on white background with 5 rows (On-off, P, PI, PD, PID) and 4 columns: "Jenis", "Kelebihan", "Kekurangan", "Cocok untuk". Fill with brief text in Indonesian: On-off (sederhana / osilasi / toleransi besar), P (cepat / ada e_ss / respon cepat), PI (hilangkan e_ss / lambat/overshoot / akurasi tinggi), PD (kurangi overshoot / sensitif noise / jarang sendiri), PID (fleksibel / perlu tuning / standar industri). Minimal table design, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `control types comparison table on-off P PI PD PID`
- `controller comparison advantages disadvantages`
- `tabel perbandingan jenis pengendali on-off P PI PD PID`

---

## Gambar 4: Diagram Blok P Controller + Plant

### Tujuan Gambar
Menunjukkan struktur closed-loop dengan P controller secara visual.

### Ciri-ciri Gambar yang Benar
- Diagram blok sederhana:
  - `r(t)` → comparator `⊕` → `G_c(s) = K_p` → `G_p(s)` → `y(t)`
  - Feedback dari `y(t)` kembali ke comparator
- Label jelas untuk K_p (parameter yang bisa diubah)
- Tidak ada detail Simulink

### Contoh Prompt AI (Opsional)
> Create a simple closed-loop control block diagram on white background. Show: r(t) → ⊕ (comparator) → box "G_c(s) = K_p" (P controller) → box "G_p(s)" (plant) → y(t). Feedback arrow from y(t) to comparator with negative sign. Highlight K_p as adjustable parameter. Indonesian labels, minimal vector style.

### Alternatif Kata Kunci Pencarian Manual
- `proportional controller block diagram simple`
- `P controller closed loop diagram with plant`
- `diagram blok P controller plant closed loop`

---

## Gambar 5: Diagram Blok PI Controller + Plant

### Tujuan Gambar
Menunjukkan struktur closed-loop dengan PI controller, dengan penekanan pada dua parameter (K_p dan K_i).

### Ciri-ciri Gambar yang Benar
- Diagram blok:
  - `r(t)` → comparator → `G_c(s) = K_p + K_i/s` → `G_p(s)` → `y(t)`
  - Feedback dari `y(t)` kembali ke comparator
- Label K_p dan K_i sebagai parameter yang bisa diubah
- Opsional: callout singkat "I hilangkan e_ss"

### Contoh Prompt AI (Opsional)
> Create a simple closed-loop control block diagram on white background. Show: r(t) → ⊕ → box "G_c(s) = K_p + K_i/s" (PI controller) → box "G_p(s)" → y(t). Feedback arrow from y(t) to comparator. Highlight K_p and K_i as adjustable parameters. Optional callout: "Komponen I hilangkan e_ss". Indonesian labels, minimal vector style.

### Alternatif Kata Kunci Pencarian Manual
- `PI controller block diagram proportional integral`
- `PI controller closed loop diagram with plant`
- `diagram blok PI controller plant`

---

## Gambar 6: Diagram Blok PID Controller + Plant

### Tujuan Gambar
Menunjukkan struktur closed-loop dengan PID controller (kombinasi P+I+D).

### Ciri-ciri Gambar yang Benar
- Diagram blok:
  - `r(t)` → comparator → `G_c(s) = K_p + K_i/s + K_d·s` → `G_p(s)` → `y(t)`
  - Feedback dari `y(t)` kembali ke comparator
- Label K_p, K_i, K_d sebagai tiga parameter yang bisa diubah
- Opsional: callout singkat untuk setiap komponen (P: cepat, I: hilangkan e_ss, D: redam overshoot)

### Contoh Prompt AI (Opsional)
> Create a closed-loop control block diagram on white background. Show: r(t) → ⊕ → box "G_c(s) = K_p + K_i/s + K_d·s" (PID controller) → box "G_p(s)" → y(t). Feedback arrow. Highlight K_p, K_i, K_d. Optional callouts: "P: respon cepat", "I: hilangkan e_ss", "D: redam overshoot". Indonesian labels, minimal vector style.

### Alternatif Kata Kunci Pencarian Manual
- `PID controller block diagram three components`
- `PID controller closed loop plant diagram`
- `diagram blok PID controller plant`

---

## Gambar 7: Perbandingan Kurva dengan Parameter Berbeda (K_p = 1, 5, 10)

### Tujuan Gambar
Menunjukkan efek perubahan parameter K_p terhadap bentuk step response.

### Ciri-ciri Gambar yang Benar
- Plot tiga kurva step response pada sumbu yang sama:
  - Kurva 1: K_p = 1 (lambat, tidak overshoot)
  - Kurva 2: K_p = 5 (sedang)
  - Kurva 3: K_p = 10 (cepat, mungkin sedikit overshoot)
- Sumbu: "Time (s)" dan "Output"
- Legend jelas: "K_p=1", "K_p=5", "K_p=10"
- Anotasi singkat untuk menunjukkan trade-off (rise time vs overshoot)

### Contoh Prompt AI (Opsional)
> Create a MATLAB-like plot on white background showing three step response curves for different K_p values. Curve 1 (K_p=1): slow rise, no overshoot. Curve 2 (K_p=5): medium rise. Curve 3 (K_p=10): fast rise, slight overshoot. Label axes: "Time (s)" and "Output". Add legend: "K_p=1", "K_p=5", "K_p=10". Minimal annotations showing trade-off. Clean vector style, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `step response multiple K_p values comparison`
- `proportional gain effect on step response`
- `plot perbandingan K_p berbeda step response`

---

## Gambar 8: Checklist Verifikasi (4 Metrik)

### Tujuan Gambar
Memberikan panduan visual untuk verifikasi hasil simulasi — cek 4 metrik utama.

### Ciri-ciri Gambar yang Benar
- Checklist dengan 4 kotak centang:
  1. ☐ **Rise time (t_r):** Cukup cepat?
  2. ☐ **Overshoot (%OS):** Dalam batas?
  3. ☐ **Settling time (t_s):** Cukup cepat stabil?
  4. ☐ **Steady-state error (e_ss):** Akurasi memenuhi?
- Di samping, kurva step response dengan panah menunjuk ke bagian relevan untuk tiap metrik
- Desain bersih, mudah dibaca

### Contoh Prompt AI (Opsional)
> Create a verification checklist on white background with 4 checkbox items in Indonesian: "1. Rise time (t_r): Cukup cepat?", "2. Overshoot (%OS): Dalam batas?", "3. Settling time (t_s): Cukup cepat stabil?", "4. Steady-state error (e_ss): Akurasi memenuhi?". Next to checklist, add small step response curve with arrows pointing to relevant parts for each metric. Minimal design, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `step response verification checklist metrics`
- `control system performance metrics checklist`
- `checklist verifikasi metrik performa step response`

---

## Gambar 9: Diagram Iterasi (Loop Design → Simulate → Check)

### Tujuan Gambar
Menunjukkan proses iterasi desain secara visual — bukan linear, tapi loop.

### Ciri-ciri Gambar yang Benar
- Diagram loop dengan 3 kotak:
  1. "Desain (pilih controller, set parameter)"
  2. "Simulasi (plot step response)"
  3. "Cek (metrik memenuhi spesifikasi?)"
- Panah dari kotak 3 kembali ke kotak 1 dengan label "Tidak memenuhi → Iterasi"
- Panah keluar dari kotak 3 dengan label "Memenuhi → Selesai"
- Desain minimal, mudah dipahami

### Contoh Prompt AI (Opsional)
> Create a circular iteration diagram on white background with 3 boxes: "1. Desain (pilih controller, set parameter)", "2. Simulasi (plot step response)", "3. Cek (metrik memenuhi?)". Connect boxes in clockwise direction. Add arrow from box 3 back to box 1 labeled "Tidak memenuhi → Iterasi". Add exit arrow from box 3 labeled "Memenuhi → Selesai". Minimal vector style, Indonesian labels.

### Alternatif Kata Kunci Pencarian Manual
- `iterative design process loop diagram`
- `design simulate check iteration diagram`
- `diagram loop iterasi desain simulasi cek`

---

## Gambar 10: Contoh Plot Iterasi (Sebelum vs Sesudah)

### Tujuan Gambar
Memberikan contoh visual hasil iterasi — kurva iterasi 1 (tidak memenuhi) vs iterasi 2 (memenuhi).

### Ciri-ciri Gambar yang Benar
- Dua panel berdampingan atau dua kurva pada plot yang sama:
  - **Iterasi 1:** Overshoot besar (~20%), label "Iterasi 1: K_p=1, K_i=0.5 (tidak memenuhi)"
  - **Iterasi 2:** Overshoot kecil (~8%), label "Iterasi 2: K_p=0.5, K_i=1 (memenuhi)"
- Garis horizontal menunjukkan spesifikasi overshoot (misalnya 10%)
- Anotasi jelas untuk menunjukkan perbaikan

### Contoh Prompt AI (Opsional)
> Create a MATLAB-like comparison plot on white background showing two step response curves. Curve 1 (blue): large overshoot (~20%), labeled "Iterasi 1: K_p=1, K_i=0.5 (tidak memenuhi)". Curve 2 (green): small overshoot (~8%), labeled "Iterasi 2: K_p=0.5, K_i=1 (memenuhi)". Add horizontal line at overshoot spec (10%). Label axes: "Time (s)" and "Output". Clean vector style, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `iteration comparison before after tuning step response`
- `controller parameter tuning iteration plot`
- `plot perbandingan iterasi sebelum sesudah tuning`

---

## Gambar 11: Spesifikasi Realistis (Tabel Contoh)

### Tujuan Gambar
Memberikan contoh spesifikasi performa yang realistis untuk membantu audiens memahami target desain.

### Ciri-ciri Gambar yang Benar
- Tabel dengan 2-3 kolom:
  - **Kolom 1:** Metrik (Rise time, Overshoot, Settling time, Steady-state error)
  - **Kolom 2:** Spesifikasi (misal: < 2 detik, < 15%, < 5 detik, < 5%)
  - **Kolom 3 (opsional):** Keterangan (mengapa penting)
- Desain bersih, mudah dibaca

### Contoh Prompt AI (Opsional)
> Create a clean specification table on white background with 2 columns: "Metrik" and "Spesifikasi". Rows: "Rise time: < 2 detik", "Overshoot: < 15%", "Settling time: < 5 detik", "Steady-state error: < 5%". Optional third column with brief notes in Indonesian. Minimal table design, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `control system performance specifications table`
- `realistic control specifications example`
- `tabel spesifikasi performa sistem kendali`

---

## Important Notes for Students (Final Section)

Wajib dihindari:
- Diagram blok yang terlalu kompleks dengan banyak controller paralel — fokus pada satu controller per contoh.
- Plot MATLAB tanpa legend atau anotasi — audiens tidak tahu kurva mana untuk parameter berapa.
- Gambar yang menunjukkan tuning formal (Ziegler-Nichols, root locus) — materi lanjutan, bukan untuk Pert. 7.

Disarankan:
- Gunakan **Gambar 3 (Tabel Perbandingan Controller)** sebagai referensi cepat saat menjelaskan jenis controller.
- **Gambar 7 (Perbandingan K_p Berbeda)** dan **Gambar 10 (Iterasi Sebelum/Sesudah)** sangat penting — menunjukkan efek parameter secara visual.
- **Gambar 9 (Diagram Iterasi)** membantu audiens memahami bahwa desain adalah proses, bukan hasil instan.
- Uji diri Anda: "Apakah gambar ini membuat proses desain controller lebih mudah dipahami?" Jika tidak, sederhanakan atau fokuskan pada satu aspek.
