# List Prompt untuk Pertemuan 4  
## Gangguan Sistem Kendali & Spesifikasi Performa (Preview MATLAB)

### Petunjuk Umum (Wajib Dibaca)

Gambar dalam presentasi sistem kendali **bukan dekorasi**. Gambar harus membantu teman Anda memahami:
- **di mana gangguan masuk** (plant atau sensor),
- **apa dampaknya pada output** (offset, osilasi, lambat, tidak stabil),
- **cara membaca respon transien** (rise time, overshoot, settling, steady-state),
- **cara menginterpretasi plot MATLAB** (step response), bukan sekadar menampilkan screenshot.

Prinsipnya: **diagram sederhana lebih baik daripada foto realistis**.

Anda boleh memperoleh gambar dengan dua cara:
- **Membuat sendiri** (PowerPoint / draw.io / Figma) atau **menghasilkan dengan AI**.
- **Mencari manual** (Google Images, YouTube, buku/dokumen) lalu menyusun ulang menjadi slide yang rapi.

Aturan penting:
- Setiap gambar harus bisa Anda jelaskan dengan jelas dalam **10–20 detik**.
- Diagram dengan **panah + label** lebih bernilai daripada foto perangkat.
- Hindari gambar yang “terlalu teknis” (mis. diagram transfer function/Laplace/PID tuning) karena tidak diperlukan di Pertemuan 4.

---

## Gambar 1: Ilustrasi Gangguan pada Sistem

### Tujuan Gambar
Menunjukkan bahwa gangguan membuat **output menyimpang** dari target, dan memperlihatkan **lokasi gangguan** (misalnya `d(t)` masuk ke plant atau `n(t)` masuk ke sensor).

### Ciri-ciri Gambar yang Benar
- Ada diagram blok sederhana: `r(t) → controller → plant → y(t)`
- Ada panah gangguan:
  - `d(t)` masuk ke **plant/proses**
  - `n(t)` (noise) masuk ke **sensor/pengukuran**
- Ada label yang jelas dan konsisten (Indonesia atau campuran, tapi jangan berubah-ubah)
- Tidak ada detail mekanik yang tidak relevan

### Contoh Prompt AI (Opsional)
> Create a clean vector-style control block diagram on a white background. Show r(t) → controller → plant → y(t). Add a disturbance input d(t) entering the plant block, and sensor noise n(t) entering the sensor block on the feedback path. Use arrows and Indonesian labels: “Pengendali”, “Plant/Proses”, “Sensor”, “Output y(t)”, “Referensi r(t)”, “Gangguan d(t)”, “Noise n(t)”. Minimal, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `disturbance input block diagram control system d(t) n(t)`
- `control system with disturbance and noise block diagram`
- `diagram gangguan sistem kendali d(t) n(t) sensor noise`

---

## Gambar 2: Infografik Jenis Gangguan (Beban, Lingkungan, Variasi Parameter)

### Tujuan Gambar
Membantu audiens melihat bahwa “gangguan” tidak hanya satu jenis, dan tiap jenis punya contoh nyata berbeda.

### Ciri-ciri Gambar yang Benar
- Terdiri dari **3 panel** atau 3 kotak:
  1) **Gangguan Beban (Load)**
  2) **Gangguan Lingkungan (Environmental)**
  3) **Variasi Parameter (Parameter Variation)**
- Tiap panel punya:
  - 1 ikon sederhana (misalnya kotak beban, termometer/angin, gear/komponen)
  - 1 contoh nyata singkat (motor, AC, komponen panas)
- Hindari teks panjang; cukup 1–2 kalimat per panel

### Contoh Prompt AI (Opsional)
> Design a simple 3-panel infographic titled “Jenis Gangguan pada Sistem Kendali”. White background, vector style. Panel 1: “Gangguan Beban” with a motor/load icon and a short caption. Panel 2: “Gangguan Lingkungan” with a temperature/wind icon and a short caption. Panel 3: “Variasi Parameter” with a component/gear icon and a short caption. Use Indonesian text, minimal and readable.

### Alternatif Kata Kunci Pencarian Manual
- `types of disturbances in control systems load environmental parameter variation`
- `control disturbance infographic load disturbance environmental disturbance parameter variation`
- `gangguan beban gangguan lingkungan variasi parameter sistem kendali`

---

## Gambar 3: Gejala Output Saat Terganggu (Offset, Osilasi, Lambat, Tidak Stabil)

### Tujuan Gambar
Menunjukkan “bentuk-bentuk masalah” pada output yang sering muncul saat ada gangguan, sehingga audiens punya kosa kata visual.

### Ciri-ciri Gambar yang Benar
- Grafik `y(t)` vs waktu (tidak perlu angka detail), idealnya **4 panel**:
  - Offset (bergeser dari target)
  - Osilasi (naik-turun)
  - Respons lambat (naik pelan)
  - Tidak stabil (amplitudo membesar/menjauh)
- Ada garis target/target line (opsional tetapi membantu)
- Label per panel jelas dan singkat

### Contoh Prompt AI (Opsional)
> Create a 4-panel minimal line-plot infographic (no numbers required) showing y(t) vs time. Panel labels in Indonesian: “Offset”, “Osilasi”, “Respons Lambat”, “Tidak Stabil”. Include a dashed horizontal “Target” line in each panel. Clean, vector style, white background, slide-ready.

### Alternatif Kata Kunci Pencarian Manual
- `control system response offset oscillation slow response unstable sketch`
- `time response types offset oscillation instability diagram`
- `grafik y(t) offset osilasi tidak stabil respon lambat`

---

## Gambar 4: Transien vs Steady-State (Satu Kurva dengan Dua Area)

### Tujuan Gambar
Membantu audiens membedakan bagian **transien** (awal perubahan) dan **steady-state** (kondisi stabil), karena istilah ini muncul terus saat membahas performa.

### Ciri-ciri Gambar yang Benar
- Satu kurva respon sederhana terhadap perubahan (mis. step)
- Area transien diberi highlight/arsir di awal
- Area steady-state diberi highlight/arsir di akhir
- Label “Transien” dan “Steady-state” jelas

### Contoh Prompt AI (Opsional)
> Create a simple step response curve y(t) vs time on a white background. Highlight the early part as “Transien” and the later stable part as “Steady-state”. Add minimal labels and arrows. Use Indonesian labels only. No equations.

### Alternatif Kata Kunci Pencarian Manual
- `transient vs steady state response diagram`
- `step response transient steady state labeled`
- `grafik transien steady state sistem kendali`

---

## Gambar 5: Step Response dengan Spesifikasi Performa (Rise Time, Peak, Settling, y_ss)

### Tujuan Gambar
Membuat audiens langsung paham “apa yang Anda ukur” dari sebuah kurva performa.

### Ciri-ciri Gambar yang Benar
- Satu kurva step response dengan anotasi:
  - **Rise time**
  - **Peak / y_peak**
  - **Settling time**
  - **y_ss** (nilai steady-state)
- Ada garis target atau nilai akhir (opsional)
- Tidak perlu definisi matematis; cukup panah/label

### Contoh Prompt AI (Opsional)
> Create a clean annotated step response diagram (y(t) vs time) with labels: “Rise time”, “Peak (y_peak)”, “Settling time”, and “y_ss (steady-state)”. White background, vector style. Use Indonesian-friendly labels (e.g., “Waktu Naik”, “Puncak”, “Waktu Tunak”, “Nilai Tunak y_ss”). Keep it minimal and readable.

### Alternatif Kata Kunci Pencarian Manual
- `step response rise time peak time settling time diagram`
- `annotated step response yss ypeak`
- `grafik step response waktu naik waktu tunak overshoot`

---

## Gambar 6: Trade-off Cepat vs Overshoot (Dua Kurva Dibandingkan)

### Tujuan Gambar
Menunjukkan bahwa sistem “lebih cepat” tidak selalu “lebih baik”, karena bisa menambah overshoot/osilasi.

### Ciri-ciri Gambar yang Benar
- Dua kurva pada satu grafik atau dua panel:
  - Kurva A: lebih cepat, overshoot lebih besar
  - Kurva B: lebih lambat, overshoot kecil/lebih halus
- Label kurva jelas (mis. “Agresif” vs “Lembut”)
- Tidak memakai rumus; cukup narasi singkat

### Contoh Prompt AI (Opsional)
> Create a comparison plot with two step response curves on a white background. Curve A: fast rise with larger overshoot, labeled “Agresif (cepat, overshoot besar)”. Curve B: slower rise with minimal overshoot, labeled “Lembut (lambat, overshoot kecil)”. Add simple arrows to highlight rise time and overshoot. Indonesian labels only.

### Alternatif Kata Kunci Pencarian Manual
- `fast response overshoot tradeoff diagram`
- `step response tradeoff rise time overshoot`
- `kurva respon cepat overshoot besar vs lambat overshoot kecil`

---

## Gambar 7: Contoh Plot MATLAB `step(sys)` (Untuk Interpretasi)

### Tujuan Gambar
Memberi “contoh nyata” tampilan plot yang akan Anda baca saat memakai MATLAB. Fokusnya bukan tampilan aplikasi, tetapi **kurva + label + interpretasi**.

### Ciri-ciri Gambar yang Benar
- Plot step response (boleh hasil MATLAB asli atau dibuat ulang)
- Minimal ada:
  - judul kecil “Step Response”
  - sumbu waktu (Time) dan output (Amplitude/Output)
- Idealnya ditambahkan anotasi manual (panah) untuk:
  - overshoot
  - settling
  - steady-state

### Contoh Prompt AI (Opsional)
> Create a MATLAB-like step response plot on a white background (vector style). Include axes labeled “Time (s)” and “Output”. Draw a typical step response curve with slight overshoot and settling. Add simple callouts in Indonesian: “Overshoot”, “Waktu Tunak”, “Nilai Tunak”. Make it look like a clean textbook figure, not a photo of a screen.

### Alternatif Kata Kunci Pencarian Manual
- `MATLAB step response plot example`
- `MATLAB step response annotated overshoot settling`
- `grafik step response matlab step(sys)`
- YouTube (untuk screenshot plot yang Anda buat sendiri): `MATLAB step response tf step`

---

## Gambar 8 (Opsional): Checklist “Gangguan → Gejala → Spesifikasi”

### Tujuan Gambar
Membantu Anda menutup presentasi dengan cara berpikir yang rapi: dari sebab ke akibat, lalu ke metrik performa.

### Ciri-ciri Gambar yang Benar
- Tiga kotak berurutan dengan panah:
  1) **Gangguan** (beban/lingkungan/parameter/noise)
  2) **Gejala Output** (offset/osilasi/lambat/tidak stabil)
  3) **Spesifikasi** (rise time/overshoot/settling/steady-state error)
- Tiap kotak berisi 2–4 contoh kata kunci
- Desain bersih, mudah dibaca

### Contoh Prompt AI (Opsional)
> Create a simple flow infographic with three boxes and arrows: “Gangguan” → “Gejala Output” → “Spesifikasi Performa”. Use Indonesian bullet keywords inside each box (load/environment/parameter/noise; offset/osilasi/lambat/tidak stabil; rise time/overshoot/settling/steady-state error). White background, clean vector style.

### Alternatif Kata Kunci Pencarian Manual
- `disturbance symptom performance specification infographic control`
- `control system analysis checklist disturbance to performance`
- `gangguan gejala spesifikasi performa sistem kendali diagram`

---

## Important Notes for Students (Final Section)

Wajib dihindari:
- Jangan memakai gambar yang hanya menunjukkan **perangkat fisik** (foto motor/AC/pompa) tanpa diagram aliran sinyal/loop.
- Jangan mengambil gambar yang penuh rumus (Laplace/transfer function/PID tuning) untuk Pertemuan 4.
- Jangan memakai grafik tanpa label; grafik tanpa label membuat audiens tidak bisa mengikuti cerita Anda.

Disarankan:
- Jika Anda memakai screenshot MATLAB, tambahkan anotasi (panah/lingkaran) di slide: “overshoot”, “settling”, “steady-state”.
- Lebih baik 1–2 diagram kuat dan rapi daripada 8 gambar yang membingungkan.
- Uji diri Anda: “Apakah gambar ini membuat konsep lebih mudah dipahami?” Jika tidak, ganti atau sederhanakan.

