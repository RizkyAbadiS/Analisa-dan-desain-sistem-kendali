# List Prompt untuk Pertemuan 6
## Model Matematis & Transfer Function (Konseptual)

### Petunjuk Umum (Wajib Dibaca)

Gambar/diagram dalam presentasi Pertemuan 6 membantu audiens memahami:
- **transisi dari kurva ke model** (mengapa model dibutuhkan),
- **struktur diagram blok closed-loop** (di mana plant, controller, feedback),
- **hubungan G(s) ke bentuk kurva** (prediksi sebelum plot),
- **prosedur perancangan** (5 langkah sistematis).

Prinsip utama:
- **Diagram blok sederhana** lebih baik daripada screenshot Simulink yang penuh detail.
- **Kurva step response dengan anotasi** parameter (K, τ, ζ) lebih baik daripada kurva kosong.
- Setiap gambar harus bisa Anda jelaskan dalam **10–20 detik**.

Anda boleh mendapatkan gambar dengan:
- **Membuat sendiri** (PowerPoint / draw.io / Figma) atau **menghasilkan dengan AI**.
- **Mencari manual** (Google Images) lalu merapikan ulang menjadi slide yang bersih.

---

## Gambar 1: Diagram Alur (Kurva → Model → Desain)

### Tujuan Gambar
Menunjukkan transisi dari "membaca kurva" (Pert. 5) ke "model matematis" (Pert. 6) ke "desain controller" (Pert. 7).

### Ciri-ciri Gambar yang Benar
- Tiga kotak berurutan:
  - **Kotak 1:** "Membaca Kurva (Pert. 5)" dengan ikon kurva step response
  - **Kotak 2:** "Model Matematis (Pert. 6)" dengan simbol G(s)
  - **Kotak 3:** "Desain Controller (Pert. 7)" dengan simbol G_c(s)
- Panah menghubungkan ketiga kotak dari kiri ke kanan
- Label ringkas, desain minimal

### Contoh Prompt AI (Opsional)
> Create a three-box flow diagram on white background. Box 1: "Membaca Kurva (Pert. 5)" with a simple step response curve icon. Box 2: "Model Matematis (Pert. 6)" with "G(s)" symbol. Box 3: "Desain Controller (Pert. 7)" with "G_c(s)" symbol. Connect with arrows left to right. Minimal vector style, Indonesian labels.

### Alternatif Kata Kunci Pencarian Manual
- `flow diagram control system design process`
- `three step process diagram modeling design`
- `diagram alur proses perancangan sistem kendali`

---

## Gambar 2: Kurva dari Eksperimen vs Kurva dari Model

### Tujuan Gambar
Membantu audiens memahami bahwa model matematis menghasilkan prediksi kurva yang sama dengan eksperimen fisik (jika model akurat).

### Ciri-ciri Gambar yang Benar
- Dua panel berdampingan:
  - **Panel kiri:** "Kurva dari Eksperimen" dengan ilustrasi osiloskop atau plot dengan noise kecil
  - **Panel kanan:** "Kurva dari Model (MATLAB)" dengan plot yang lebih bersih
- Kedua kurva memiliki bentuk yang mirip (sama-sama step response)
- Label sumbu: "Waktu" dan "Output"

### Contoh Prompt AI (Opsional)
> Create a two-panel comparison diagram on white background. Left panel: "Kurva dari Eksperimen" showing a step response with slight noise/imperfection. Right panel: "Kurva dari Model (MATLAB)" showing a clean step response. Both curves should have similar shape (rising to steady state). Indonesian labels, minimal style.

### Alternatif Kata Kunci Pencarian Manual
- `experimental vs simulated step response comparison`
- `model validation experimental data vs simulation`
- `perbandingan kurva eksperimen dan simulasi`

---

## Gambar 3: Diagram Blok Closed-Loop Sederhana

### Tujuan Gambar
Menjadi **referensi utama** untuk menunjukkan struktur closed-loop: di mana plant, controller, feedback, dan comparator.

### Ciri-ciri Gambar yang Benar
- Diagram blok dengan elemen:
  - `r(t)` (referensi/input) →
  - `⊕` atau `⊖` (comparator) →
  - `G_c(s)` (controller) →
  - `G_p(s)` (plant) →
  - `y(t)` (output)
  - Panah feedback dari `y(t)` kembali ke comparator (dengan tanda `-` untuk negative feedback)
- Label jelas untuk setiap blok
- Jalur sinyal dengan panah tebal
- Tidak ada detail Simulink (cukup blok sederhana)

### Contoh Prompt AI (Opsional)
> Create a clean closed-loop control block diagram on white background. Show blocks in sequence: r(t) input → circle with ⊕ (comparator) → rectangular box "G_c(s)" (controller) → rectangular box "G_p(s)" (plant) → y(t) output. Add feedback arrow from y(t) back to comparator with negative sign. Use Indonesian labels: "Referensi r(t)", "Pembanding", "Pengendali G_c(s)", "Plant G_p(s)", "Output y(t)". Vector style, minimal.

### Alternatif Kata Kunci Pencarian Manual
- `closed loop control block diagram simple`
- `feedback control system block diagram with controller plant`
- `diagram blok closed loop sederhana pengendali plant`

---

## Gambar 4: Bentuk Umum Transfer Function (Numerator/Denominator)

### Tujuan Gambar
Menunjukkan struktur matematis G(s) = num(s) / den(s) dengan contoh sederhana.

### Ciri-ciri Gambar yang Benar
- Rumus G(s) ditampilkan dengan jelas:
  ```
  G(s) = num(s) / den(s)
  ```
- Di bawahnya, dua contoh:
  - **Orde 1:** G(s) = K / (τs + 1)
  - **Orde 2:** G(s) = ω_n² / (s² + 2ζω_n·s + ω_n²)
- Parameter dijelaskan dengan panah/callout singkat
- Desain bersih, tidak penuh teks

### Contoh Prompt AI (Opsional)
> Create a clean mathematical diagram on white background showing transfer function structure. Main formula: "G(s) = num(s) / den(s)". Below, two examples with boxes: "Orde 1: G(s) = K/(τs+1)" and "Orde 2: G(s) = ω_n²/(s² + 2ζω_n·s + ω_n²)". Use clear typography, minimal callouts for parameters (K, τ, ζ, ω_n). Slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `transfer function general form numerator denominator`
- `first order second order transfer function examples`
- `rumus transfer function orde 1 orde 2`

---

## Gambar 5: Hubungan Orde → Bentuk Kurva

### Tujuan Gambar
Membantu audiens mengingat kembali (dari Pert. 5) bahwa orde 1 = monoton, orde 2 = bisa overshoot.

### Ciri-ciri Gambar yang Benar
- Dua panel berdampingan:
  - **Panel kiri:** "Orde 1 (Monoton)" dengan kurva naik tanpa melewati y_ss
  - **Panel kanan:** "Orde 2 (Overshoot)" dengan kurva melewati y_ss lalu osilasi mereda
- Di atas masing-masing kurva, tunjukkan G(s) sederhana:
  - Orde 1: G(s) = K/(τs+1)
  - Orde 2: G(s) = ω_n²/(s² + 2ζω_n·s + ω_n²)
- Sumbu waktu dan output jelas

### Contoh Prompt AI (Opsional)
> Create a two-panel diagram on white background. Left: "Orde 1 (Monoton)" with step response curve rising smoothly to steady state without overshoot, and formula "G(s) = K/(τs+1)" above. Right: "Orde 2 (Overshoot)" with step response curve overshooting then settling, and formula "G(s) = ω_n²/(s² + 2ζω_n·s + ω_n²)" above. Indonesian labels, minimal style.

### Alternatif Kata Kunci Pencarian Manual
- `first order vs second order step response`
- `transfer function orde 1 orde 2 step response comparison`
- `perbandingan respon orde 1 orde 2`

---

## Gambar 6: Parameter Transfer Function → Makna Fisik

### Tujuan Gambar
Menunjukkan hubungan parameter (K, τ, ζ) dengan perilaku kurva secara intuitif.

### Ciri-ciri Gambar yang Benar
- Tabel atau diagram visual dengan tiga baris:
  - **Baris 1:** Parameter **K (gain)** → "K besar = output akhir besar"
  - **Baris 2:** Parameter **τ (time constant)** → "τ besar = respon lambat"
  - **Baris 3:** Parameter **ζ (damping ratio)** → "ζ < 1 = overshoot, ζ ≥ 1 = monoton"
- Opsional: mini-kurva di samping setiap baris untuk ilustrasi
- Desain sederhana, tidak penuh rumus

### Contoh Prompt AI (Opsional)
> Create a clean visual table on white background with three rows. Row 1: "K (gain): K besar → output akhir besar" with small curve showing higher final value. Row 2: "τ (time constant): τ besar → respon lambat" with curve rising slowly. Row 3: "ζ (damping): ζ < 1 → overshoot" with curve showing overshoot. Indonesian labels, minimal design.

### Alternatif Kata Kunci Pencarian Manual
- `transfer function parameters physical meaning`
- `gain time constant damping ratio effect on response`
- `parameter transfer function makna fisik`

---

## Gambar 7: Prosedur Perancangan 5 Langkah (Flowchart Vertikal)

### Tujuan Gambar
Menjadi "peta jalan" visual yang menunjukkan urutan langkah perancangan sistem kendali.

### Ciri-ciri Gambar yang Benar
- Flowchart vertikal dengan 5 kotak:
  1. "Pilih Konfigurasi Sistem"
  2. "Tentukan G_plant(s)"
  3. "Pilih Controller & Tentukan G_c(s)"
  4. "Simulasi Step Response"
  5. "Cek Spesifikasi → Iterasi jika perlu"
- Panah menghubungkan dari atas ke bawah
- Panah iterasi dari langkah 5 kembali ke langkah 3 (loop)
- Label ringkas, desain minimal

### Contoh Prompt AI (Opsional)
> Create a vertical flowchart on white background with 5 numbered boxes: "1. Pilih Konfigurasi Sistem", "2. Tentukan G_plant(s)", "3. Pilih Controller & Tentukan G_c(s)", "4. Simulasi Step Response", "5. Cek Spesifikasi → Iterasi jika perlu". Connect with downward arrows. Add a loop arrow from box 5 back to box 3 labeled "Iterasi". Minimal vector style, Indonesian labels.

### Alternatif Kata Kunci Pencarian Manual
- `control system design procedure flowchart`
- `5 step control design process diagram`
- `flowchart prosedur perancangan sistem kendali`

---

## Gambar 8: Contoh Plot MATLAB Orde 1 dengan Anotasi

### Tujuan Gambar
Memberikan contoh plot MATLAB untuk orde 1 yang dianotasi dengan parameter (K, τ) dan metrik (y_ss, rise time).

### Ciri-ciri Gambar yang Benar
- Plot step response orde 1 (kurva monoton)
- Sumbu: "Time (s)" dan "Output"
- Anotasi:
  - "K = 3" (gain)
  - "τ = 1 s" (time constant)
  - Garis horizontal di y_ss dengan label "y_ss ≈ 3"
  - Panah menunjukkan rise time (10%→90%)
- Plot bersih, bukan screenshot mentah

### Contoh Prompt AI (Opsional)
> Create a MATLAB-like step response plot for first-order system on white background. Show smooth curve rising from 0 to 3 without overshoot. Label axes: "Time (s)" and "Output". Add annotations in Indonesian: "K = 3", "τ = 1 s", horizontal line at y=3 labeled "y_ss ≈ 3", arrow showing rise time region. Clean vector style, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `MATLAB first order step response annotated`
- `first order system step response plot with parameters`
- `plot step response orde 1 matlab anotasi`

---

## Gambar 9: Contoh Plot MATLAB Orde 2 dengan Anotasi (Underdamped)

### Tujuan Gambar
Memberikan contoh plot MATLAB untuk orde 2 underdamped (ζ < 1) yang dianotasi dengan parameter dan metrik overshoot.

### Ciri-ciri Gambar yang Benar
- Plot step response orde 2 dengan overshoot
- Sumbu: "Time (s)" dan "Output"
- Anotasi:
  - "ζ = 0.2" (damping ratio)
  - "ω_n = 5 rad/s" (natural frequency)
  - Titik puncak dengan label "Overshoot"
  - Garis horizontal di y_ss dengan label "y_ss = 1"
- Plot bersih, dengan osilasi mereda terlihat jelas

### Contoh Prompt AI (Opsional)
> Create a MATLAB-like step response plot for second-order underdamped system on white background. Show curve with overshoot (~50%), then oscillations settling to 1. Label axes: "Time (s)" and "Output". Add annotations in Indonesian: "ζ = 0.2", "ω_n = 5 rad/s", mark peak point with "Overshoot", horizontal line at y=1 labeled "y_ss = 1". Clean vector style, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `MATLAB second order underdamped step response`
- `underdamped system step response plot overshoot annotated`
- `plot step response orde 2 underdamped matlab anotasi`

---

## Important Notes for Students (Final Section)

Wajib dihindari:
- Diagram blok yang terlalu kompleks (Simulink dengan banyak blok kecil) untuk Pertemuan 6 — fokus pada struktur dasar closed-loop.
- Plot MATLAB tanpa anotasi parameter (K, τ, ζ) — audiens tidak bisa menghubungkan G(s) dengan kurva.
- Gambar yang menunjukkan reduksi blok atau aljabar Laplace — materi lanjutan, bukan untuk Pert. 6.

Disarankan:
- Gunakan **Gambar 3 (Diagram Blok Closed-Loop)** sebagai referensi utama untuk menjelaskan struktur sistem.
- Gunakan **Gambar 7 (Prosedur 5 Langkah)** sebagai peta jalan yang akan dipakai terus di Pert. 6-7.
- **Gambar 8 dan 9** (plot MATLAB beranotasi) sangat penting — bantu audiens menghubungkan parameter G(s) dengan bentuk kurva.
- Uji diri Anda: "Apakah gambar ini membuat transisi dari kurva ke model lebih mudah dipahami?" Jika tidak, sederhanakan.
