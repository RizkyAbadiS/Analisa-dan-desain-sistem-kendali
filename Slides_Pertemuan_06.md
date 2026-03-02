# Analisa dan Desain Sistem Kendali (S1 Teknik Elektro)
# Pertemuan 6 — Model Matematis & Transfer Function (Konseptual)

---

## Slide 1 — Pengantar & Tujuan Pertemuan 6

**Teks Slide (ditampilkan):**
- Setelah pertemuan ini, Anda akan mampu:
  - memahami **mengapa** model matematis dibutuhkan dalam perancangan sistem kendali,
  - mengenal **apa itu transfer function** secara konseptual (tanpa derivasi Laplace),
  - membaca **bentuk dan parameter** dari transfer function sederhana,
  - memprediksi **bentuk step response** dari transfer function yang diberikan,
  - memahami **prosedur perancangan** sistem kendali secara umum (5 langkah),
  - membandingkan **dua sistem** berdasarkan transfer function-nya.

**Placeholder gambar/diagram (ditampilkan):**
- Diagram alur: "Kurva step response (Pert. 5)" → "Model matematis (Pert. 6)" → "Desain controller (Pert. 7)"

**Penekanan Konseptual (ditampilkan):**
- Pertemuan ini adalah jembatan dari **"membaca kurva"** (Pert. 5) menuju **"merancang sistem"** (Pert. 7).

**Catatan Penting (tidak ditampilkan di slide)**
Bridge dari Pert. 5 sangat penting. Hubungkan dengan kalimat pembuka seperti: "Pada Pertemuan 5, kita belajar membaca kurva step response yang sudah ada — menentukan rise time, overshoot, settling, dan steady-state error. Sekarang pertanyaannya: bagaimana kita tahu kurva akan seperti apa *sebelum* sistem dibangun? Jawabannya: kita memerlukan **model matematis**." Transisi ini membuat audiens paham bahwa Pert. 6 bukan topik baru yang terpisah, tapi kelanjutan alami dari Pert. 5.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Bayangkan Anda ingin membeli motor baru. Di Pertemuan 5, Anda belajar "test drive" — naik motor yang sudah jadi, rasakan akselerasinya, ukur kecepatannya. Sekarang pertanyaannya: bagaimana kalau Anda ingin tahu performa motor **sebelum** membeli atau merakit? Anda perlu **spesifikasi teknis** (cc mesin, torsi, berat) — ini seperti "model matematis". Dari spesifikasi itu, Anda bisa **prediksi** "motor ini akselerasinya sekitar 5 detik dari 0-100 km/jam" tanpa perlu test drive dulu. Di sistem kendali, **transfer function G(s)** adalah "spesifikasi teknis" sistem yang membantu kita prediksi kurva step response.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Bingung kenapa perlu "model" kalau bisa langsung eksperimen** → Jawab: eksperimen mahal dan lama. Bayangkan harus rakit 50 variasi controller untuk coba satu-satu — habis berapa bulan? Dengan model, simulasi 50 variasi hanya butuh 10 menit di MATLAB.
2. **Takut dengan istilah "transfer function" dan "Laplace"** → Tenang! Anda TIDAK perlu tahu teori Laplace atau cara menurunkan G(s). Cukup tahu: G(s) adalah "rumus" yang menghubungkan input ke output, dan MATLAB bisa ubah G(s) jadi kurva. Seperti Anda tidak perlu tahu cara kerja GPS untuk bisa pakai navigasi.
3. **Mengira Pertemuan 6 terpisah dari Pertemuan 5** → Tidak! Pert. 5 = membaca kurva yang sudah ada. Pert. 6 = memprediksi kurva sebelum ada. Keduanya saling melengkapi.

---

## Slide 2 — Recap: Dari Kurva ke Kebutuhan Model

**Teks Slide (ditampilkan):**
- **Pertemuan 5:** Anda belajar membaca kurva step response yang sudah ada.
  - Diberikan kurva → tentukan metrik (t_r, %OS, t_s, e_ss).
- **Pertanyaan baru:**
  - Bagaimana tahu kurva akan seperti apa **sebelum eksperimen**?
  - Bagaimana **membandingkan** dua desain tanpa merakit fisik keduanya?
  - Bagaimana **komunikasi teknis** antar engineer tentang sistem yang sama?
- Jawabannya: kita memerlukan **representasi matematis** dari sistem.

**Placeholder gambar/diagram (ditampilkan):**
- Dua panel: (kiri) "Kurva dari eksperimen" dengan gambar osiloskop/plot, (kanan) "Kurva dari model" dengan simbol G(s) → MATLAB → plot.

**Penekanan Konseptual (ditampilkan):**
- Model memungkinkan **prediksi** dan **perbandingan** sebelum implementasi fisik.

**Catatan Penting (tidak ditampilkan di slide)**
Analogi yang membantu: model matematis seperti blueprint sebelum membangun rumah. Anda tidak langsung menuang semen dan memasang batu bata — Anda membuat gambar teknis dulu, menghitung struktur, memprediksi biaya, dan membandingkan beberapa desain. Baru setelah yakin, Anda mulai konstruksi fisik. Di sistem kendali, model matematis adalah "blueprint" yang membantu kita memprediksi perilaku sistem sebelum merakit komponen fisiknya.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi dari Kehidupan Sehari-hari:**
- **Sebelum:** Anda beli smartphone — coba dulu di toko, rasakan kecepatannya, ukur battery life → ini seperti **eksperimen** (baca kurva dari sistem yang sudah ada).
- **Sekarang:** Anda ingin tahu performa smartphone **sebelum** beli — lihat spesifikasi (RAM 8GB, prosesor Snapdragon 888, battery 5000 mAh) dan **prediksi** "smartphone ini kencang, battery tahan 2 hari" → ini seperti **model matematis** (prediksi dari G(s)).
- **Manfaatnya:** Anda bisa bandingkan 10 smartphone dari spesifikasi tanpa harus beli semuanya. Hemat waktu dan uang!

**Tiga Pertanyaan Kunci yang Dijawab Model:**
1. **Bagaimana tahu kurva sebelum eksperimen?** → Model matematis G(s) bisa diprediksi kurva step response-nya via MATLAB.
2. **Bagaimana bandingkan dua desain?** → Bandingkan G₁(s) vs G₂(s), plot keduanya, pilih yang lebih baik.
3. **Bagaimana komunikasi teknis?** → Daripada kirim 10 halaman kurva, cukup kirim "G(s) = 5/(2s+1)" — engineer lain langsung paham.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Mengira kurva dari eksperimen dan kurva dari model "berbeda"** → Tidak! Kalau model bagus, kedua kurva harusnya **sangat mirip**. Kurva dari model = prediksi, kurva dari eksperimen = verifikasi.
2. **Bingung "kurva dari model" itu apa** → Kurva dari model = hasil MATLAB `step(sys)` ketika Anda input G(s). Kurva dari eksperimen = hasil osiloskop/sensor ketika Anda beri step input ke sistem fisik.
3. **Lupa bahwa Pert. 5 sudah bahas "kurva dari eksperimen"** → Ingat! Di Pert. 5 Anda baca kurva yang sudah ada (seolah hasil eksperimen). Sekarang Anda belajar **prediksi** kurva itu sebelum eksperimen — via model G(s).

**Tips Praktis:**
- **Buat tabel perbandingan di catatan Anda:**
  | Aspek | Pertemuan 5 | Pertemuan 6 |
  |-------|-------------|-------------|
  | Input | Kurva step response (sudah ada) | Transfer function G(s) |
  | Proses | Baca metrik (t_r, %OS, t_s, e_ss) | Prediksi kurva dari G(s) |
  | Output | Nilai metrik | Kurva step response (prediksi) |
  | Analogi | Test drive motor | Lihat spesifikasi motor |

- **Latihan transisi:** Setiap kali Anda lihat kurva di Pert. 5, tanyakan "kalau saya diberi G(s), bisakah saya prediksi kurva ini sebelum melihat grafiknya?" — ini melatih mindset Pert. 6.

**Contoh Konkret:**
- **Pert. 5:** Anda diberi kurva step response motor, baca dari kurva: "rise time 2 detik, overshoot 15%, settling 8 detik".
- **Pert. 6:** Anda diberi G(s) = 10/(s²+2s+10), dari G(s) ini Anda **prediksi** "kurva akan overshoot, karena orde 2 dan ζ < 1" → plot MATLAB → verifikasi prediksi Anda benar.

**Hubungan Pert. 5 ↔ Pert. 6:**
- Pert. 5 = **backward** (kurva → metrik)
- Pert. 6 = **forward** (G(s) → kurva → metrik)
- Keduanya melengkapi: engineer terampil bisa maju-mundur antara G(s) dan kurva dengan lancar.

---

## Slide 3 — Mengapa Model Matematis Dibutuhkan?

**Teks Slide (ditampilkan):**
- Alasan utama menggunakan model matematis:
  1. **Prediksi:** Memprediksi step response sebelum sistem dibangun.
  2. **Perbandingan:** Membandingkan beberapa desain secara cepat (tanpa rakit fisik).
  3. **Komunikasi:** Bahasa standar antar engineer ("sistemku punya G(s) ini").
  4. **Efisiensi:** Simulasi jauh lebih murah dan cepat daripada eksperimen fisik berulang.
  5. **Desain sistematis:** Membantu memilih controller dan parameter dengan logika yang jelas.

**Contoh Nyata (ditampilkan):**
- Perusahaan otomotif tidak merakit 100 prototipe mobil untuk menguji suspensi — mereka simulasi model matematisnya dulu, pilih desain terbaik, baru rakit 1-2 prototipe untuk verifikasi akhir.

**Penekanan Konseptual (ditampilkan):**
- Model = alat untuk **memprediksi** dan **merancang**, bukan sekadar teori abstrak.

**Catatan Penting (tidak ditampilkan di slide)**
Jika audiens bertanya "apakah model selalu akurat?", jawab dengan jujur: tidak selalu. Model adalah **penyederhanaan** realitas — kita abaikan detail yang tidak penting (gesekan kecil, noise kecil, dll.) agar bisa fokus pada perilaku utama. Seperti peta: peta bukan wilayah sebenarnya, tapi peta yang baik cukup akurat untuk navigasi. Model yang baik cukup akurat untuk prediksi performa sistem kendali.

**Informasi Tambahan (Tidak Ditampilkan):**

**5 Alasan Menggunakan Model (Hafalkan Ini!):**
1. **Prediksi** — Tahu kurva sebelum rakit sistem
2. **Perbandingan** — Bandingkan 10 desain dalam 10 menit
3. **Komunikasi** — Bahasa universal engineer ("G(s) saya ini...")
4. **Efisiensi** — Simulasi gratis, eksperimen mahal
5. **Desain sistematis** — Pilih controller dengan logika, bukan coba-coba

**Analogi Mudah untuk Tiap Alasan:**
1. **Prediksi:** Seperti ramalan cuaca — Anda tahu besok hujan sebelum keluar rumah. Kalau tahu sistem akan overshoot 50% dari G(s), Anda bisa desain ulang sebelum rakit.
2. **Perbandingan:** Seperti bandingkan harga laptop online (10 toko dalam 5 menit) vs keliling mall (10 toko dalam 3 jam). Model = "online", eksperimen = "keliling mall".
3. **Komunikasi:** Seperti kirim "koordinat GPS" vs "jelasin arah belok kiri-kanan". G(s) = koordinat GPS — presisi, standar, semua engineer paham.
4. **Efisiensi:** Contoh nyata dari slide: perusahaan mobil simulasi 1000 desain suspensi di komputer (1 minggu), pilih 3 terbaik, baru rakit prototipe (1 bulan). Total 5 minggu. Tanpa simulasi? Rakit 1000 prototipe = 1000 bulan = 83 tahun!
5. **Desain sistematis:** Dengan model, Anda bisa bilang "saya butuh ζ = 0.7 untuk overshoot < 10%, jadi saya pilih controller PI dengan K_p = 5, K_i = 2". Tanpa model? Coba-coba K_p = 1, 2, 3, ... sampai beruntung dapat yang pas.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Berpikir "model = teori abstrak yang tidak berguna"** → SALAH BESAR! Model adalah alat paling praktis engineer. Semua produk teknologi (mobil, pesawat, smartphone, AC) didesain dengan simulasi model dulu sebelum produksi.
2. **Bertanya "apakah model selalu 100% akurat?"** → Tidak! Model adalah **penyederhanaan**. Seperti peta: peta bukan wilayah asli, tapi peta yang baik cukup untuk navigasi. Model yang baik akurasi 90-95% — cukup untuk desain.
3. **Takut karena banyak istilah baru** → Tenang! Slide ini cuma "motivasi". Detail G(s) akan dibahas bertahap di slide berikutnya. Fokus dulu: pahami "mengapa" model penting.

---

## Slide 4 — Apa Itu "Model" dalam Sistem Kendali?

**Teks Slide (ditampilkan):**
- **Model** = representasi matematis hubungan **input → output** dari suatu sistem.
- Model **bukan** foto atau gambar fisik sistem.
- Model adalah **peta** perilaku: "jika saya beri input ini, output akan seperti apa?"

**Perbedaan Model vs Sistem Fisik (ditampilkan):**
- **Sistem fisik:** Motor DC dengan inersia tertentu, gesekan bearing, hambatan kumparan.
- **Model:** Persamaan yang menghubungkan tegangan input `V(t)` ke kecepatan output `ω(t)`.

**Mekanisme Kerja (ditampilkan):**
1. Identifikasi variabel input (yang kita kendalikan).
2. Identifikasi variabel output (yang kita ingin jaga).
3. Buat representasi matematis hubungan keduanya.

**Penekanan Konseptual (ditampilkan):**
- Model fokus pada **hubungan fungsional**, bukan detail konstruksi fisik.

**Catatan Penting (tidak ditampilkan di slide)**
Perbedaan "model" vs "sistem fisik" sering membingungkan. Tekankan: sistem fisik = benda nyata yang bisa Anda sentuh (motor, pemanas, tangki air). Model = persamaan/rumus yang mendeskripsikan perilaku benda itu. Satu sistem fisik bisa punya banyak model — tergantung apa yang ingin kita prediksi. Contoh: motor DC bisa dimodelkan untuk prediksi kecepatan (ω), atau untuk prediksi posisi (θ), atau untuk prediksi arus (i). Semuanya model dari sistem fisik yang sama, tapi fokusnya berbeda.

**Informasi Tambahan (Tidak Ditampilkan):**

**Perbedaan Sistem Fisik vs Model (Analogi Sederhana):**
- **Sistem fisik** = motor listrik yang ada di lab (benda nyata, bisa disentuh, ada berat, ada harga)
- **Model** = rumus `G(s) = K/(τs+1)` yang mendeskripsikan "kalau saya kasih tegangan V volt, motor akan mencapai kecepatan ω rpm dalam waktu τ detik"

Analogi lain:
- **Sistem fisik** = teman Anda (manusia nyata)
- **Model** = profil Instagram teman Anda (representasi — menunjukkan karakteristik utama, tapi bukan orangnya sendiri)

**Formula Kunci untuk Diingat:**
**Model = representasi matematis hubungan input → output**
- **Input** = variabel yang Anda **kendalikan** (misalnya tegangan motor, laju aliran air)
- **Output** = variabel yang Anda **ingin jaga** (misalnya kecepatan motor, level tangki)
- **Model** = persamaan yang hubungkan keduanya

**Contoh Konkret (Tidak Ditampilkan):**
1. **Motor DC:**
   - Sistem fisik: Motor di lab dengan inersia J, hambatan R, induktansi L
   - Model: `G(s) = K_t / (Js + b)` → menghubungkan tegangan V(t) ke kecepatan ω(t)
   - Input yang Anda kendalikan: V(t) (tegangan)
   - Output yang Anda ukur: ω(t) (kecepatan)

2. **Pemanas Ruangan:**
   - Sistem fisik: Heater listrik 500W dengan kapasitas termal tertentu
   - Model: `G(s) = 1 / (20s + 1)` → menghubungkan daya input P(t) ke suhu T(t)
   - Input: P(t) (daya heater)
   - Output: T(t) (suhu ruangan)

3. **Tangki Air:**
   - Sistem fisik: Tangki silinder diameter 1 meter, tinggi 2 meter
   - Model: `G(s) = 1 / (As)` → menghubungkan laju aliran masuk q_in(t) ke level h(t)
   - Input: q_in(t) (laju aliran)
   - Output: h(t) (ketinggian air)

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Mengira model = foto sistem fisik** → BUKAN! Model bukan gambar/foto, tapi **rumus matematis** yang mendeskripsikan **perilaku** (input → output).
2. **Bingung "satu sistem, banyak model"** → YA! Contoh: motor DC bisa punya 3 model berbeda:
   - Model 1: V(t) → ω(t) (tegangan ke kecepatan)
   - Model 2: V(t) → θ(t) (tegangan ke posisi)
   - Model 3: V(t) → i(t) (tegangan ke arus)
   Semua model dari motor fisik yang sama, tapi fokus output berbeda.
3. **Takut dengan "representasi matematis"** → Jangan takut! "Matematis" di sini artinya "ada rumus", bukan berarti Anda harus jago kalkulus. Anda cukup bisa **baca** rumus G(s) yang sudah jadi, tidak perlu **turunkan** dari nol.

**Tips Praktis:**
- **Fokus pada "hubungan fungsional":** Setiap kali lihat sistem, tanyakan 2 hal:
  1. Apa yang saya **kendalikan** (input)?
  2. Apa yang saya **ingin jaga** (output)?
  Jawaban 2 pertanyaan ini = awal dari model.

- **Jangan terjebak detail konstruksi:** Model tidak peduli "motor pakai magnet permanen atau elektromagnet", "tangki bahan besi atau plastik". Model cuma peduli **perilaku** (input → output). Ini yang dimaksud "fokus hubungan fungsional, bukan detail konstruksi".

**3 Langkah Membuat Model (Konseptual — Tidak Diminta Praktek Sekarang):**
Ini cuma untuk pemahaman. Di soal/PR, G(s) biasanya sudah diberikan.
1. **Identifikasi input** → "Saya kendalikan apa?" (misalnya: tegangan motor)
2. **Identifikasi output** → "Saya ingin jaga apa?" (misalnya: kecepatan motor)
3. **Buat representasi matematis** → "Bagaimana hubungan input → output?" (misalnya: G(s) = K/(τs+1))

---

## Slide 5 — Jenis Model: Diagram Blok vs Transfer Function

**Teks Slide (ditampilkan):**
- Dua representasi umum dalam sistem kendali:
  1. **Diagram blok:** Representasi visual (untuk komunikasi dan pemahaman struktur).
  2. **Transfer function (fungsi alih):** Representasi matematis (untuk simulasi dan analisa).

**Mengapa Perlu Dua Representasi? (ditampilkan):**
- Diagram blok membantu **memahami struktur** (di mana plant, controller, feedback).
- Transfer function membantu **menghitung** dan **simulasi** (prediksi kurva).
- Keduanya **melengkapi** — engineer terampil pakai keduanya sesuai kebutuhan.

**Placeholder gambar/diagram (ditampilkan):**
- Dua panel: (kiri) diagram blok closed-loop sederhana, (kanan) rumus G(s) = Y(s)/U(s).

**Penekanan Konseptual (ditampilkan):**
- Diagram blok = peta visual struktur; Transfer function = rumus matematis untuk simulasi.

**Catatan Penting (tidak ditampilkan di slide)**
Analogi: diagram blok seperti peta jalan (Anda lihat rute dari A ke B lewat mana), transfer function seperti perhitungan jarak dan waktu tempuh (Anda hitung berapa lama perjalanan). Keduanya penting — peta tanpa perhitungan waktu tidak membantu perencanaan, perhitungan tanpa peta membuat Anda bingung arah.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi "Peta vs Perhitungan Waktu" (Ingat Ini!):**
Bayangkan Anda mau jalan dari Jambi ke Palembang:
1. **Diagram blok** = Peta jalan → Anda lihat **struktur** rute: lewat jalan mana, ada berapa simpang, di mana rest area. Visualnya jelas, mudah dipahami.
2. **Transfer function G(s)** = Perhitungan jarak & waktu → "Jarak 150 km, kecepatan rata-rata 60 km/jam → waktu tempuh 2.5 jam". Ini **angka matematis** untuk prediksi.

**Mengapa perlu keduanya?**
- Peta tanpa perhitungan waktu → Anda tahu rute tapi tidak tahu "sampai jam berapa?" — tidak bisa planning.
- Perhitungan tanpa peta → Anda tahu "2.5 jam" tapi tidak tahu "lewat mana?" — Anda bingung arah.
- **Keduanya melengkapi:** Peta (diagram blok) bantu Anda pahami struktur, perhitungan (G(s)) bantu Anda simulasi/prediksi.

**Tabel Perbandingan Diagram Blok vs Transfer Function:**
| Aspek | Diagram Blok | Transfer Function G(s) |
|-------|--------------|------------------------|
| **Bentuk** | Visual (kotak, panah, lingkaran) | Matematis (rumus pecahan) |
| **Fungsi utama** | Menunjukkan **struktur** (di mana plant, controller, feedback) | Menunjukkan **hubungan matematis** input → output |
| **Dipakai untuk** | Komunikasi konsep, presentasi, pemahaman arsitektur | Simulasi MATLAB, perhitungan, analisa kuantitatif |
| **Kelebihan** | Mudah dipahami audiens non-teknis | Presisi, bisa dihitung dengan MATLAB |
| **Contoh** | [Gambar] Kotak "Controller" → Kotak "Plant" → feedback | G(s) = 5/(2s+1) |

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Mengira harus pilih salah satu** → SALAH! Engineer terampil pakai **keduanya**. Diagram blok untuk presentasi/komunikasi, G(s) untuk simulasi/perhitungan.
2. **Takut dengan G(s) karena "rumus"** → Tenang! G(s) bukan untuk Anda hitung manual. G(s) untuk **input ke MATLAB**, biar MATLAB yang hitung. Anda cukup tahu "ini G(s) motor saya" → input ke MATLAB → dapat kurva.
3. **Bingung "kapan pakai diagram blok, kapan pakai G(s)"** → Aturan praktis:
   - **Diagram blok:** Saat Anda ingin **jelasin struktur** ke orang lain ("sistem saya closed-loop, ada controller PI, ada sensor kecepatan")
   - **G(s):** Saat Anda ingin **simulasi/prediksi** kurva ("G(s) = 10/(s+2) → plot step response")

**Tips Praktis:**
- **Belajar baca keduanya:** Di Pert. 6-7, Anda akan sering lihat soal yang kasih diagram blok **dan** G(s). Contoh: "Sistem pada Gambar 1 memiliki G_plant(s) = 5/(s+1). Rancanglah controller PI..."
- **Diagram blok → G(s):** Dari diagram blok, Anda bisa identifikasi G_plant(s) dan G_controller(s). Dari G(s), Anda bisa simulasi.
- **Jangan reduksi blok dulu:** Di Pert. 6, Anda cukup **baca** diagram blok (tahu di mana plant, controller, feedback). Reduksi blok (aljabar kompleks) adalah materi lanjutan — tidak di UTS.

**Contoh Penggunaan di Dunia Nyata:**
- **Presentasi proposal proyek:** Anda tunjukkan **diagram blok** sistem kendali AC Anda ke dosen/klien → mereka langsung paham struktur (sensor suhu di mana, controller apa, actuator apa).
- **Simulasi sebelum implementasi:** Anda input **G_plant(s)** dan **G_controller(s)** ke MATLAB → plot step response → verifikasi overshoot < 10%.
- **Laporan teknis:** Anda sertakan **keduanya** — diagram blok untuk jelaskan arsitektur, G(s) untuk tunjukkan hasil simulasi.

**Kapan Anda Akan Pakai Diagram Blok:**
- Pert. 6 Slide 6: Cara membaca diagram blok closed-loop
- Pert. 7: Desain controller (Anda lihat di mana controller ditempatkan di diagram blok)
- PR/Ujian: Soal sering kasih diagram blok → Anda harus bisa identifikasi G_plant, G_controller dari diagram

**Kapan Anda Akan Pakai Transfer Function G(s):**
- Pert. 6 Slide 7-16: Cara baca G(s), prediksi kurva dari G(s)
- Pert. 7: Simulasi closed-loop dengan `sys = feedback(G_c*G_p, 1)` di MATLAB
- PR: Input G(s) ke MATLAB, plot step response, baca metrik

---

## Slide 6 — Cara Membaca Diagram Blok Closed-Loop

**Teks Slide (ditampilkan):**
- Diagram blok menunjukkan **struktur** sistem: di mana plant, controller, sensor, dan jalur feedback.
- **Elemen utama diagram blok closed-loop:**
  - `r(t)` = referensi/target (input yang diinginkan)
  - `⊕` atau `⊖` = comparator (pembanding) yang menghitung error
  - `G_c(s)` = transfer function controller
  - `G_p(s)` = transfer function plant
  - `y(t)` = output aktual
  - Panah feedback dari `y(t)` kembali ke comparator (biasanya negative feedback)

**Cara Membaca (ditampilkan):**
1. Mulai dari `r(t)` (target) → masuk ke comparator.
2. Comparator bandingkan `r(t)` dengan `y(t)` (feedback) → hasilkan error `e(t)`.
3. Error masuk ke controller `G_c(s)` → hasilkan sinyal kontrol `u(t)`.
4. Sinyal kontrol masuk ke plant `G_p(s)` → hasilkan output `y(t)`.
5. Output `y(t)` di-feedback kembali ke comparator (loop tertutup).

**Placeholder gambar/diagram (ditampilkan):**
- Diagram blok closed-loop dengan label jelas untuk setiap elemen dan arah aliran sinyal.

**Penekanan Konseptual (ditampilkan):**
- Anda cukup bisa **membaca** diagram blok — tidak perlu reduksi blok (aljabar kompleks).

**Catatan Penting (tidak ditampilkan di slide)**
Pada tahap ini, mahasiswa cukup bisa **membaca** diagram blok — tahu di mana G_plant, di mana G_controller, dan arah aliran sinyal. Mereka TIDAK diminta melakukan **reduksi blok** (aljabar untuk menyederhanakan diagram kompleks jadi satu G(s) ekuivalen) — itu materi lanjutan. Cukup paham: "diagram blok membantu saya melihat struktur sistem, dan dari struktur itu saya bisa tahu mana plant, mana controller, mana feedback."

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi "Peta Listrik Rumah":**
Diagram blok closed-loop seperti **diagram listrik rumah** yang tunjukkan:
- Di mana **sumber listrik** (r = referensi/target)
- Di mana **meteran** (comparator = pembanding)
- Di mana **stabilizer** (G_c = controller)
- Di mana **beban** (G_p = plant/proses)
- Di mana **sensor** (feedback, ukur output)
- **Jalur kabel** (panah, tunjukkan aliran sinyal)

Anda tidak perlu tahu cara **menghitung tegangan total** di setiap titik (itu reduksi blok), cukup tahu **struktur** — "listrik dari mana, lewat apa, ke mana".

**6 Elemen Diagram Blok Closed-Loop (Hafalkan!):**
1. **r(t)** = referensi/target/setpoint (apa yang Anda **inginkan**)
   - Contoh: "Saya ingin suhu 25°C"
2. **⊕ atau ⊖** = comparator (pembanding, hitung error)
   - Formula: e(t) = r(t) - y(t)
3. **e(t)** = error (selisih target vs aktual)
4. **G_c(s)** = transfer function controller (P, PI, PID, dll.)
5. **G_p(s)** = transfer function plant/proses (motor, heater, tangki, dll.)
6. **y(t)** = output aktual (hasil yang **terukur**)
7. **Panah feedback** = jalur dari y(t) kembali ke comparator (negative feedback)

**5 Langkah Membaca Diagram Blok Closed-Loop:**
1. **Mulai dari r(t)** (target) → panah masuk ke lingkaran ⊕⊖
2. **Di lingkaran ⊕⊖:** r(t) dikurangi y(t) → hasilkan e(t) = r(t) - y(t)
3. **e(t) masuk ke G_c(s)** → controller proses error → hasilkan u(t) (sinyal kontrol)
4. **u(t) masuk ke G_p(s)** → plant proses sinyal kontrol → hasilkan y(t) (output)
5. **y(t) di-feedback** → panah balik ke lingkaran ⊕⊖ (loop tertutup, terus berulang)

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Bingung "r(t) itu apa"** → r(t) = target yang Anda set. Contoh: Anda set AC 25°C → r(t) = 25. Anda set kecepatan motor 100 rpm → r(t) = 100.
2. **Lupa arah panah feedback** → Feedback biasanya **negative** (dikurangi) → simbol ⊖. Artinya: kalau y(t) naik melebihi r(t), error jadi negatif → controller kurangi aksi.
3. **Mengira harus bisa reduksi blok** → TIDAK di Pertemuan 6! Anda cukup **baca** struktur. Reduksi blok (aljabar G_closed = G_c·G_p / (1 + G_c·G_p)) adalah materi lanjutan.
4. **Bingung bedanya G_c vs G_p** → G_c = yang Anda **rancang** (controller). G_p = yang sudah **ada** (plant/sistem fisik).

**Tips Praktis:**
- **Trace aliran sinyal dengan jari:** Setiap kali lihat diagram blok, trace dengan jari Anda: r → ⊖ → e → G_c → u → G_p → y → (feedback) → ⊖ (loop). Ini melatih pemahaman.
- **Beri label di diagram:** Kalau diagram blok di soal tidak jelas labelnya, Anda tulis sendiri: "ini r(t)", "ini e(t)", "ini G_c", dst. Ini bantu Anda tidak ketukar.
- **Fokus pada "di mana" bukan "berapa":** Di Pert. 6, fokus pada **struktur** (di mana plant, di mana controller). Perhitungan G_closed-loop akan pakai MATLAB, bukan manual.

**Contoh Diagram Blok Sederhana (Dalam Kata-kata):**
"Sistem closed-loop dengan:
- Input referensi r(t) masuk ke comparator
- Comparator bandingkan r(t) dengan feedback y(t) → hasilkan error e(t)
- Error masuk controller PI: G_c(s) = K_p + K_i/s
- Output controller u(t) masuk plant motor: G_p(s) = 10/(s+2)
- Output plant y(t) (kecepatan motor) di-feedback negatif ke comparator"

Dari deskripsi ini, Anda bisa gambar diagram bloknya.

**Kapan Kemampuan Ini Dipakai:**
- **PR Pert. 6:** "Berdasarkan diagram blok pada Gambar 1, tentukan G_p(s) dan simulasikan step response"
- **Ujian:** "Jelaskan aliran sinyal pada sistem berikut..." (Anda trace r → ⊖ → G_c → G_p → y → feedback)
- **Pert. 7:** Saat desain controller, Anda perlu tahu "controller saya masuk di mana di diagram blok?"

**Apa yang TIDAK Perlu Anda Lakukan:**
- ❌ Reduksi blok (aljabar G_total = ...)
- ❌ Hitung G_closed-loop manual
- ❌ Analisa stabilitas dari diagram blok (itu materi lanjutan)

**Apa yang HARUS Anda Bisa:**
- ✅ Identifikasi elemen (r, e, G_c, G_p, y, feedback)
- ✅ Trace aliran sinyal (dari r sampai y dan feedback)
- ✅ Tahu "ini negative feedback atau positive feedback" (lihat simbol ⊖ atau ⊕)
- ✅ Dari diagram, identifikasi "G_p(s) berapa?" untuk input ke MATLAB

---

## Slide 7 — Transfer Function: Definisi Konseptual

**Teks Slide (ditampilkan):**
- **Transfer function (fungsi alih), dinotasikan G(s):**
  - Representasi matematis hubungan input → output dalam **domain Laplace**.
  - Anggap sebagai **"resep matematis"** yang menentukan bagaimana output bereaksi terhadap input.
- Anda **tidak** diminta menurunkan G(s) dari persamaan diferensial (itu materi lanjut).
- Pada pertemuan ini: G(s) diberikan, Anda belajar **membacanya** dan **memakainya** untuk prediksi.

**Formula ringan (ditampilkan):**
- **G(s) = Y(s) / U(s)**
  - `Y(s)` = output dalam domain Laplace
  - `U(s)` = input dalam domain Laplace
  - `s` = variabel kompleks Laplace (jangan khawatir tentang arti fisiknya — cukup tahu ini "variabel matematis")

**Penekanan Konseptual (ditampilkan):**
- Transfer function adalah **alat prediksi** — MATLAB bisa mengubah G(s) menjadi kurva step response.

**Catatan Penting (tidak ditampilkan di slide)**
Hindari detail teori Laplace. Jika audiens bertanya "apa itu s?", jawab singkat: "s adalah variabel matematis dalam transformasi Laplace — cara mengubah persamaan diferensial (yang sulit) jadi persamaan aljabar (yang lebih mudah). Anda tidak perlu tahu cara transformasi itu bekerja; cukup tahu bahwa G(s) adalah hasil akhirnya, dan MATLAB bisa mengubah G(s) jadi kurva." Analogi: Anda tidak perlu tahu cara mesin mobil bekerja untuk bisa menyetir — cukup tahu cara pakai pedal gas, rem, dan setir. Di sini, Anda cukup tahu cara pakai G(s) lewat MATLAB.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi "Resep Masakan":**
Transfer function G(s) seperti **resep masakan**:
- **Input U(s)** = bahan mentah (telur, tepung, gula)
- **G(s)** = resep (cara masak, suhu, waktu)
- **Output Y(s)** = hasil masakan (kue)

G(s) adalah **"resep matematis"** yang tunjukkan "kalau saya kasih input ini, output akan seperti apa". Anda tidak perlu tahu **kenapa** resep ini bekerja (teori kimia baking) — cukup tahu **cara pakai** resep untuk prediksi hasil.

**Formula Kunci (Jangan Takut!):**
**G(s) = Y(s) / U(s)**
- **Y(s)** = output dalam domain Laplace (hasil akhir)
- **U(s)** = input dalam domain Laplace (yang Anda berikan)
- **s** = variabel matematis (anggap sebagai "simbol" saja, seperti x dalam aljabar)

**Artinya:** G(s) = perbandingan output terhadap input. Kalau G(s) = 5, artinya "output 5 kali lebih besar dari input".

**3 Hal yang HARUS Anda Tahu tentang G(s):**
1. **G(s) diberikan, bukan diturunkan** → Dalam soal/PR, G(s) biasanya sudah diberikan. Contoh: "Sistem memiliki G(s) = 10/(s+2)..."
2. **G(s) untuk prediksi** → MATLAB bisa ubah G(s) jadi kurva step response. Ini inti kegunaan G(s).
3. **Fokus pada parameter, bukan teori Laplace** → Anda cukup bisa **baca** parameter dari G(s) (K, τ, ζ, dll.), tidak perlu tahu derivasi Laplace.

**Apa Itu "Domain Laplace"? (Penjelasan Simpel untuk Mahasiswa):**
- **Domain waktu t:** Kurva step response yang Anda lihat di Pert. 5 (sumbu x = waktu, sumbu y = output)
- **Domain Laplace s:** Representasi matematis yang lebih mudah untuk analisa (sumbu s = variabel kompleks)

**Analogi GPS:**
- Domain waktu t = "lihat peta visual" (Anda lihat jalan, gedung, lokasi)
- Domain Laplace s = "koordinat GPS angka" (latitude, longitude — angka matematis yang presisi)
- Keduanya representasi lokasi yang sama, tapi bentuk berbeda. G(s) = koordinat GPS, kurva y(t) = peta visual.

**Mengapa Pakai s, Bukan t?**
Karena dalam domain s, persamaan diferensial (yang sulit) jadi persamaan aljabar (yang lebih mudah). Tapi Anda TIDAK perlu tahu cara transformasinya — cukup tahu G(s) hasil akhirnya.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Panik lihat simbol s** → Tenang! s cuma variabel seperti x dalam aljabar. Anda tidak perlu tahu arti fisik s (itu teori lanjut).
2. **Mengira harus bisa menurunkan G(s) dari persamaan diferensial** → TIDAK! Di Pert. 6-7 dan UTS, G(s) selalu diberikan. Anda cukup **pakai** G(s) yang sudah jadi.
3. **Bertanya "apa beda Y(s) dengan y(t)"** → Keduanya output yang sama, tapi:
   - y(t) = output dalam waktu (kurva yang Anda lihat di plot)
   - Y(s) = output dalam domain Laplace (representasi matematis)
   MATLAB otomatis ubah Y(s) jadi y(t) saat Anda `step(sys)`.

**Tips Praktis:**
- **Anggap G(s) sebagai "kode produk":** Seperti smartphone punya kode "Snapdragon 888, 8GB RAM" yang tunjukkan spesifikasi, sistem kendali punya G(s) = "5/(2s+1)" yang tunjukkan karakteristik.
- **Fokus pada "cara pakai", bukan "asal-usul":** Seperti Anda pakai smartphone tanpa tahu cara bikin chip-nya, Anda bisa pakai G(s) tanpa tahu cara turunkan dari diferensial.
- **Hubungkan dengan MATLAB Pert. 4:** Ingat di Pert. 4 Anda sudah coba `sys = tf([5], [2, 1]); step(sys);`? Itu G(s) = 5/(2s+1). Sekarang Anda tahu **artinya**.

**Kapan G(s) Dipakai:**
- **Simulasi MATLAB:** `sys = tf(num, den); step(sys);` → prediksi kurva
- **Analisa orde:** Dari penyebut G(s), tentukan orde sistem
- **Prediksi overshoot:** Dari parameter ζ di G(s), prediksi ada overshoot atau tidak
- **Desain controller (Pert. 7):** Pilih G_c(s) agar G_closed-loop memenuhi spesifikasi

**Apa yang TIDAK Perlu Anda Lakukan:**
- ❌ Menurunkan G(s) dari persamaan diferensial
- ❌ Transformasi Laplace manual (dari y(t) ke Y(s))
- ❌ Inverse Laplace manual (dari Y(s) ke y(t))
- ❌ Hafal rumus Laplace (tabel transformasi, dll.)

**Apa yang HARUS Anda Bisa:**
- ✅ Baca G(s) yang diberikan (contoh: G(s) = 10/(s+2))
- ✅ Input G(s) ke MATLAB: `tf([10], [1, 2])`
- ✅ Plot step response: `step(sys)`
- ✅ Interpretasi parameter (Slide 8-11 akan bahas ini)

---

## Slide 8 — Bentuk Umum Transfer Function

**Teks Slide (ditampilkan):**
- Bentuk umum transfer function:
  ```
  G(s) = num(s) / den(s)
  ```
  - `num(s)` = numerator (pembilang) = polinomial dalam s
  - `den(s)` = denominator (penyebut) = polinomial dalam s

**Contoh Transfer Function Sederhana (ditampilkan):**
1. **Orde 1:**
   ```
   G(s) = K / (τs + 1)
   ```
   - `K` = gain (penguatan)
   - `τ` (tau) = time constant (konstanta waktu)

2. **Orde 2:**
   ```
   G(s) = ω_n² / (s² + 2ζω_n·s + ω_n²)
   ```
   - `ω_n` (omega_n) = natural frequency (frekuensi natural)
   - `ζ` (zeta) = damping ratio (rasio redaman)

**Penekanan Konseptual (ditampilkan):**
- Bentuk G(s) menentukan **karakter sistem** — orde, kecepatan, dan kecenderungan overshoot.

**Catatan Penting (tidak ditampilkan di slide)**
Jangan terjebak dalam simbol-simbol Greek (τ, ζ, ω_n). Yang penting audiens tahu: "ada parameter-parameter di G(s), dan parameter itu menentukan bentuk kurva." Contoh sederhana: K (gain) besar → respon kuat (kurva cepat naik); τ besar → respon lambat (kurva pelan naik). Anda akan bahas makna fisik parameter ini di slide berikutnya dengan contoh konkret.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Bayangkan G(s) seperti **resep masakan**. Di resep ada bahan-bahan (parameter: K, τ, ζ, ω_n) dan cara memasak (bentuk persamaan). Jika Anda tahu resepnya, Anda bisa prediksi "hasilnya akan pedas atau manis" tanpa harus masak dulu. Sama seperti itu, dari G(s) Anda bisa prediksi "kurva akan cepat atau lambat, overshoot atau tidak" tanpa harus eksperimen fisik.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Menghafalkan bentuk G(s) tanpa paham makna parameter** → Salah! Yang penting bukan hafal rumus, tapi paham "parameter K untuk apa, τ untuk apa". Fokus pada interpretasi, bukan hafalan.
2. **Bingung "kenapa ada K/(τs+1) dan ada ω_n²/(s²+...)"** → Itu karena **orde berbeda**. Orde 1 punya 2 parameter (K, τ), orde 2 punya 3 parameter (K, ζ, ω_n). Seperti resep nasi goreng (3 bahan) vs resep rendang (10 bahan) — berbeda kompleksitas.
3. **Takut dengan simbol Greek (τ, ζ, ω_n)** → Jangan takut! Ini cuma **nama variabel**. Seperti x, y, z di aljabar. Yang penting makna fisiknya: τ = "seberapa lambat", ζ = "seberapa banyak overshoot", ω_n = "seberapa cepat osilasi".

**Contoh Konkret (Tidak Ditampilkan):**
- **Orde 1:** G(s) = 10/(5s+1) → K=10, τ=5
  - Arti: Sistem ini punya gain 10 (output 10× lebih besar dari input jika steady-state), dan time constant 5 detik (butuh sekitar 5 detik untuk mencapai 63% nilai akhir).
- **Orde 2:** G(s) = 25/(s²+2s+25) → ω_n=5 rad/s, ζ=0.2
  - Arti: Sistem ini underdamped (ζ<1) → akan overshoot. Natural frequency 5 rad/s → osilasi cukup cepat.

---

## Slide 9 — Orde Sistem dari Transfer Function

**Teks Slide (ditampilkan):**
- **Orde sistem** = pangkat tertinggi `s` di **denominator** (penyebut).

**Cara Menentukan Orde (ditampilkan):**
- Contoh 1: `G(s) = 5 / (2s + 1)` → denominator: `2s + 1` → pangkat tertinggi s = **1** → **orde 1**
- Contoh 2: `G(s) = 10 / (s² + 3s + 2)` → denominator: `s² + 3s + 2` → pangkat tertinggi s² = **2** → **orde 2**
- Contoh 3: `G(s) = 1 / (s³ + 4s² + 5s + 2)` → pangkat tertinggi s³ = **3** → **orde 3**

**Hubungan Orde → Bentuk Kurva (ditampilkan):**
- **Orde 1:** Kurva step response naik **monoton** (tidak pernah melewati nilai akhir) → tidak ada overshoot.
- **Orde 2:** Kurva step response **bisa** overshoot dan berosilasi (tergantung parameter ζ).
- **Orde 3+:** Perilaku lebih kompleks, tapi prinsip sama — orde lebih tinggi bisa lebih banyak osilasi.

**Penekanan Konseptual (ditampilkan):**
- Orde sistem langsung memberi petunjuk **bentuk kurva** yang akan Anda lihat di plot step response.

**Catatan Penting (tidak ditampilkan di slide)**
Hubungkan kembali ke Pertemuan 5: "Ingat di Pert. 5 kita belajar mengenali orde dari bentuk kurva — monoton vs overshoot. Sekarang Anda bisa menentukan orde dari G(s) *sebelum* melihat kurva. Ini berguna untuk prediksi: jika Anda lihat G(s) orde 1, Anda sudah tahu kurva tidak akan overshoot. Jika orde 2, Anda tahu ada kemungkinan overshoot." Ini mengikat materi Pert. 5 dengan Pert. 6.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Orde sistem seperti **tingkat kesulitan game**. Orde 1 = level mudah (kurva sederhana, naik monoton, tidak ada kejutan). Orde 2 = level medium (bisa ada overshoot, ada sedikit osilasi). Orde 3+ = level sulit (osilasi banyak, perilaku kompleks). Semakin tinggi orde, semakin "banyak hal yang bisa terjadi" di kurva.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Menghitung orde dari numerator (pembilang)** → SALAH! Orde dihitung dari **denominator** (penyebut). Contoh: G(s) = s/(s²+1) → orde = 2 (dari s² di denominator), bukan 1 (dari s di numerator).
2. **Mengira "orde tinggi = lebih baik"** → Tidak selalu! Orde tinggi lebih kompleks dan sulit di-tune. Untuk banyak aplikasi, orde 1-2 sudah cukup.
3. **Lupa hubungan orde → bentuk kurva** → Ini kunci! Orde 1 PASTI monoton (tidak overshoot). Orde 2 BISA overshoot (tergantung ζ). Hafal ini karena sering muncul di ujian.

**Contoh Konkret (Tidak Ditampilkan):**
- Soal: "Diberikan G(s) = 3/(s+2). Prediksi: apakah step response akan overshoot?"
  - Jawab: Orde = 1 (s¹ di denominator) → **tidak akan overshoot** (pasti monoton).
- Soal: "Diberikan G(s) = 10/(s²+4s+10). Apakah bisa overshoot?"
  - Jawab: Orde = 2 → **bisa overshoot** (tergantung nilai ζ, yang perlu dihitung dari koefisien).

---

## Slide 10 — Cara Membaca Transfer Function Orde 1

**Teks Slide (ditampilkan):**
- Contoh: `G(s) = 5 / (2s + 1)`
- Cara membaca:
  1. Tulis ulang dalam bentuk standar:
     ```
     G(s) = K / (τs + 1)  dengan K = 5, τ = 2
     ```
  2. Interpretasi parameter:
     - **K (gain) = 5:** Output akhir akan 5 kali input (jika input step dari 0 ke 1, output akhir mendekati 5).
     - **τ (time constant) = 2:** Sistem butuh waktu ~2 detik untuk mencapai ~63% dari nilai akhir (rule of thumb orde 1).

**Makna Fisik Parameter (ditampilkan):**
- **Gain (K) besar** → respon kuat (output lebih besar).
- **Time constant (τ) besar** → respon lambat (butuh waktu lama untuk naik).
- **Time constant (τ) kecil** → respon cepat.

**Penekanan Konseptual (ditampilkan):**
- Jangan hafal rumus — pahami **hubungan parameter ke perilaku kurva**.

**Catatan Penting (tidak ditampilkan di slide)**
Rule of thumb "63%" untuk orde 1 adalah fakta matematis, tapi tidak perlu dibuktikan. Cukup tahu: "τ besar = lambat, τ kecil = cepat." Jika audiens penasaran kenapa 63%, jelaskan singkat: "itu hasil dari matematika eksponensial — setelah waktu = τ, kurva sudah naik 63% dari nilai akhir. Setelah waktu = 3τ, kurva sudah ~95% mendekati nilai akhir. Ini rule of thumb yang sering dipakai engineer." Tidak perlu derivasi e^(-t/τ).

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Parameter K seperti **volume speaker** (semakin besar K, semakin "kuat" output). Parameter τ seperti **kecepatan mobil** (τ besar = mobil lambat, butuh waktu lama sampai tujuan; τ kecil = mobil cepat, cepat sampai). Jadi G(s) = 10/(5s+1) artinya: output kuat (K=10) tapi lambat (τ=5).

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Mengira K dan τ punya satuan sama** → Salah! K adalah gain (tanpa satuan atau rasio), τ punya satuan waktu (detik, menit, dsb.).
2. **Bingung "kenapa 63%, bukan 50% atau 100%?"** → Ini hasil matematika eksponensial. Rule of thumb: setelah t=τ → 63%, setelah t=3τ → 95%, setelah t=5τ → 99%. Tidak perlu hafal rumus, cukup ingat τ = "waktu karakteristik sistem".
3. **Lupa ubah ke bentuk standar** → Contoh: G(s) = 5/(2s+1). Jangan langsung bilang K=5, τ=2! Harus ubah dulu ke bentuk K/(τs+1) → bagi pembilang dan penyebut dengan 2 → G(s) = 2.5/(s+0.5) → K=2.5, τ=1.

**Contoh Konkret (Tidak Ditampilkan):**
- G(s) = 10/(4s+1) → Ubah dulu: bagi pembilang/penyebut dengan 4 → G(s) = 2.5/(s+0.25) → K=2.5, τ=0.25 detik.
  - Arti: Output akan mencapai 2.5× input, dan cepat (τ kecil → butuh hanya 0.25 detik untuk 63%).
- G(s) = 3/(10s+1) → Sudah bentuk standar → K=3, τ=10 detik.
  - Arti: Output 3× input, tapi lambat (butuh 10 detik untuk 63%).

---

## Slide 11 — Cara Membaca Transfer Function Orde 2

**Teks Slide (ditampilkan):**
- Contoh: `G(s) = 25 / (s² + 2s + 25)`
- Cara membaca:
  1. Bandingkan dengan bentuk standar:
     ```
     G(s) = ω_n² / (s² + 2ζω_n·s + ω_n²)
     ```
  2. Dari `ω_n² = 25` → `ω_n = 5 rad/s`
  3. Dari `2ζω_n = 2` dan `ω_n = 5` → `ζ = 2/(2×5) = 0.2`

**Interpretasi Parameter (ditampilkan):**
- **ζ (damping ratio) = 0.2:** Ini underdamped (ζ < 1) → **akan overshoot**.
  - ζ < 0.5 → overshoot besar (>15%)
  - 0.5 ≤ ζ < 1 → overshoot sedang (~5-15%)
  - ζ ≥ 1 → tidak overshoot (monoton)
- **ω_n (natural frequency) = 5 rad/s:** Menentukan kecepatan osilasi (jika ada).

**Penekanan Konseptual (ditampilkan):**
- Parameter ζ adalah kunci untuk prediksi overshoot pada orde 2.

**Catatan Penting (tidak ditampilkan di slide)**
Parameter ζ (zeta) adalah yang paling penting untuk orde 2. Rule of thumb sederhana: ζ < 0.5 → overshoot besar (>15%), ζ ≈ 0.7 → overshoot sedang (~5%), ζ ≥ 1 → tidak overshoot. Ini cukup untuk prediksi kasar. Jika audiens bertanya "bagaimana hitung ζ dari G(s)?", tunjukkan cara compare koefisien: dari G(s) = ω_n²/(s² + 2ζω_n·s + ω_n²), bandingkan dengan G(s) yang diberikan untuk dapatkan ω_n dan ζ. Tapi ini bukan fokus utama — fokusnya adalah "dari ζ, prediksi bentuk kurva."

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Parameter ζ (damping ratio) seperti **shock absorber mobil**. ζ kecil (misalnya 0.1) = shock absorber rusak → mobil "memantul-mantul" setelah lewat polisi tidur (overshoot besar). ζ sedang (0.5-0.7) = shock absorber bagus → sedikit mantul tapi cepat stabil. ζ besar (≥1) = shock absorber sangat kaku → tidak mantul sama sekali (monoton, tapi lambat).

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Salah hitung ζ karena lupa faktor 2 di "2ζω_n"** → Harus hati-hati! Dari s² + 2s + 25, koefisien s adalah 2, jadi 2ζω_n = 2. Kalau ω_n=5, maka 2ζ(5)=2 → ζ=0.2, bukan ζ=1.
2. **Mengira ζ>1 artinya "lebih baik"** → Tidak selalu! ζ>1 (overdamped) memang tidak overshoot, tapi responnya **lambat**. ζ≈0.7 (slightly underdamped) sering lebih baik karena cepat DAN overshoot kecil (~5%).
3. **Bingung "underdamped, overdamped, critically damped"** → Rule sederhana: ζ<1 = underdamped (overshoot), ζ=1 = critically damped (batas, tidak overshoot), ζ>1 = overdamped (sangat lambat, tidak overshoot).

**Contoh Konkret (Tidak Ditampilkan):**
- G(s) = 100/(s²+20s+100) → ω_n²=100 → ω_n=10; 2ζω_n=20 → 2ζ(10)=20 → ζ=1
  - Arti: Critically damped (ζ=1) → tidak overshoot, tapi juga tidak terlalu cepat.
- G(s) = 9/(s²+2s+9) → ω_n²=9 → ω_n=3; 2ζω_n=2 → 2ζ(3)=2 → ζ=0.33
  - Arti: Underdamped (ζ<1) → akan overshoot. Karena ζ<0.5, overshoot akan besar (>15%).

---

## Slide 12 — Hubungan Transfer Function ↔ Step Response

**Teks Slide (ditampilkan):**
- Transfer function G(s) menentukan **bagaimana** output bereaksi terhadap step input.
- MATLAB bisa mengubah G(s) menjadi kurva step response secara otomatis.

**Prosedur di MATLAB (ditampilkan):**
1. Buat model transfer function:
   ```matlab
   sys = tf(num, den);
   ```
   - `num` = koefisien numerator (array)
   - `den` = koefisien denominator (array)

2. Plot step response:
   ```matlab
   step(sys);
   ```

**Contoh (ditampilkan):**
```matlab
% G(s) = 5 / (2s + 1)
num = [5];
den = [2, 1];
sys = tf(num, den);
step(sys);
title('Step Response: G(s) = 5/(2s+1)');
```

**Penekanan Konseptual (ditampilkan):**
- G(s) → MATLAB → kurva. Ini yang kita lakukan di Pert. 4, sekarang Anda tahu **dari mana** G(s) ini dan **apa artinya**.

**Catatan Penting (tidak ditampilkan di slide)**
Recall Pertemuan 4: "Ingat di Pert. 4 kita sudah preview MATLAB dengan perintah tf() dan step(). Waktu itu, G(s) seakan-akan 'turun dari langit' — kita tidak tahu dari mana. Sekarang Anda tahu: G(s) adalah model matematis dari plant/sistem, dan parameter di dalamnya (K, τ, dll.) menentukan bentuk kurva." Ini membuat Pert. 4 terasa tidak terpisah dari Pert. 6.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
MATLAB seperti **kalkulator canggih untuk G(s)**. Anda input "resep" (G(s)), MATLAB "masak" (simulasi), dan kasih Anda "hasil masakan" (kurva step response). Tanpa MATLAB, Anda harus hitung manual dengan persamaan diferensial — butuh berjam-jam. Dengan MATLAB, cuma 3 baris code → selesai dalam 5 detik.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Salah urutan koefisien di num dan den** → MATLAB butuh koefisien dari pangkat tertinggi ke terendah. Contoh: G(s) = 5/(2s+1) → den = [2, 1] (koefisien s¹ dulu, baru s⁰), BUKAN [1, 2].
2. **Lupa kurung siku [ ]** → num dan den harus array (pakai [ ]). Salah: num = 5 → Benar: num = [5].
3. **Mengira MATLAB hanya untuk plot** → Salah! MATLAB juga bisa extract metrik (rise time, overshoot, dll.) dengan perintah `stepinfo(sys)`. Ini akan berguna untuk PR.

**Contoh Konkret (Tidak Ditampilkan):**
- G(s) = 3/(s+2):
  ```matlab
  num = [3];        % Koefisien pembilang
  den = [1, 2];     % Koefisien penyebut: s¹ → 1, s⁰ → 2
  sys = tf(num, den);
  step(sys);
  ```
- G(s) = 10/(s²+3s+10):
  ```matlab
  num = [10];
  den = [1, 3, 10]; % s² → 1, s¹ → 3, s⁰ → 10
  sys = tf(num, den);
  step(sys);
  stepinfo(sys);    % Bonus: lihat metrik (rise time, overshoot, dll.)
  ```

---

## Slide 13 — Contoh 1: Orde 1 (G(s) → Prediksi → Verifikasi)

**Teks Slide (ditampilkan):**
- **G(s) = 3 / (s + 1)**  → K=3, τ=1

**Prediksi (sebelum plot MATLAB):**
- Orde: **1** (dari denominator `s + 1`)
- Bentuk kurva: **monoton**, tidak overshoot
- Nilai akhir `y_ss`: ≈ **3** (dari gain K=3)
- Kecepatan: sedang (τ=1 → tidak terlalu cepat, tidak terlalu lambat)

**MATLAB Code (ditampilkan):**
```matlab
num = [3];
den = [1, 1];
sys = tf(num, den);
step(sys);
title('Orde 1: K=3, τ=1');
```

**Placeholder gambar/diagram (ditampilkan):**
- Plot step response: kurva naik monoton dari 0 mendekati 3, tanpa overshoot.

**Verifikasi (setelah plot):**
- ✓ Monoton (sesuai prediksi)
- ✓ y_ss ≈ 3 (sesuai prediksi)
- ✓ Rise time ~2 detik (sesuai τ=1)

**Penekanan Konseptual (ditampilkan):**
- Alur: **Prediksi** → **Plot** → **Verifikasi** — ini melatih intuisi hubungan G(s) ↔ kurva.

**Catatan Penting (tidak ditampilkan di slide)**
Jelas tunjukkan alur: (1) Lihat G(s) → (2) Tentukan orde (orde 1) → (3) Prediksi: "kurva akan monoton, tidak overshoot, y_ss ≈ 3" → (4) Plot di MATLAB → (5) Verifikasi: "benar, kurva monoton dan stabil di 3." Alur ini melatih kemampuan prediksi — inti dari Pert. 6. Jangan langsung plot tanpa prediksi dulu, karena itu tidak melatih pemahaman.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Prediksi → Verifikasi seperti **menebak rasa makanan dari resep, baru cicip**. Kalau resep bilang "pakai 5 sendok gula" → Anda prediksi "pasti manis" → setelah cicip, benar manis. Sama seperti itu: G(s) = resep → prediksi kurva → plot MATLAB → verifikasi "benar sesuai prediksi".

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Langsung plot tanpa prediksi** → Ini tidak melatih pemahaman! Harus biasakan: lihat G(s) → prediksi dulu → baru plot → bandingkan.
2. **Salah prediksi nilai akhir y_ss** → Untuk step input 0→1, nilai akhir = K (gain). Jadi G(s) = 3/(s+1) → y_ss = 3. Jangan lupa ini!
3. **Bingung "kenapa rise time ~2 detik kalau τ=1?"** → Karena rise time (10% ke 90%) ≈ 2.2τ untuk orde 1. Jadi τ=1 → rise time ≈ 2.2 detik.

**Contoh Konkret (Tidak Ditampilkan):**
- G(s) = 5/(2s+1) → Ubah dulu: K=2.5, τ=2
  - Prediksi: Orde 1 → monoton, y_ss=2.5, rise time ≈ 2.2×2 = 4.4 detik (cukup lambat).
  - Verifikasi: Plot MATLAB → benar, kurva monoton, stabil di 2.5, rise time ~4.4 detik.

---

## Slide 14 — Contoh 2: Orde 2 Underdamped (G(s) → Prediksi → Verifikasi)

**Teks Slide (ditampilkan):**
- **G(s) = 25 / (s² + 2s + 25)**  → ω_n=5, ζ=0.2

**Prediksi (sebelum plot MATLAB):**
- Orde: **2** (dari denominator `s² + 2s + 25`)
- ζ = 0.2 < 1 → **underdamped** → akan overshoot dan osilasi
- Prediksi overshoot: besar (~40-50%, karena ζ sangat kecil)
- Nilai akhir `y_ss`: ≈ **1** (untuk step input 0→1)

**MATLAB Code (ditampilkan):**
```matlab
num = [25];
den = [1, 2, 25];
sys = tf(num, den);
step(sys);
title('Orde 2 Underdamped: ζ=0.2');
```

**Placeholder gambar/diagram (ditampilkan):**
- Plot step response: kurva overshoot ~50%, osilasi mereda, stabil di 1.

**Verifikasi (setelah plot):**
- ✓ Overshoot besar (~50%, sesuai prediksi ζ kecil)
- ✓ Osilasi mereda (underdamped)
- ✓ y_ss ≈ 1 (sesuai prediksi)

**Penekanan Konseptual (ditampilkan):**
- Dari ζ, Anda bisa **prediksi** karakter overshoot sebelum lihat kurva.

**Catatan Penting (tidak ditampilkan di slide)**
Contoh ini menunjukkan power prediksi dari parameter ζ. Jika ζ sangat kecil (0.2), Anda sudah tahu overshoot akan besar. Ini berguna saat desain controller nanti (Pert. 7): jika spesifikasi minta "overshoot < 10%", Anda tahu sistem dengan ζ=0.2 tidak akan memenuhi — perlu controller yang menambah damping.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Sistem dengan ζ=0.2 seperti **bola basket yang dipantulkan keras** → memantul tinggi berulang kali sebelum diam (overshoot besar, osilasi banyak). Kalau ζ=0.7, seperti bola tenis → sedikit mantul, cepat diam. Kalau ζ>1, seperti bola bowling → tidak mantul sama sekali.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Mengira overshoot 50% artinya kurva naik sampai 1.5** → Benar! Kalau y_ss=1, overshoot 50% artinya peak ≈ 1.5 (naik 50% di atas nilai akhir).
2. **Bingung "kenapa nilai akhir 1, bukan 25?"** → Karena untuk **step input 0→1**, nilai akhir = DC gain = num(0)/den(0) = 25/25 = 1. Jika input step 0→2, baru nilai akhir = 2.
3. **Salah prediksi: "ζ=0.2 berarti overshoot 20%"** → SALAH! ζ=0.2 artinya underdamped kuat → overshoot ~50%. Rumus overshoot: %OS ≈ 100×exp(-ζπ/√(1-ζ²)). Tapi tidak perlu hafal, cukup tahu: ζ kecil → overshoot besar.

**Contoh Konkret (Tidak Ditampilkan):**
- G(s) = 16/(s²+8s+16) → ω_n=4, 2ζ(4)=8 → ζ=1
  - Prediksi: Critically damped → tidak overshoot, tapi juga tidak terlalu cepat.
  - Verifikasi: Plot → kurva monoton (seperti orde 1).

---

## Slide 15 — Contoh 3: Membandingkan Dua Sistem (Efek Parameter τ)

**Teks Slide (ditampilkan):**
- **Sistem A:** `G_A(s) = 1 / (s + 1)`  → τ=1
- **Sistem B:** `G_B(s) = 1 / (4s + 1)`  → τ=4

**Prediksi Perbandingan:**
- Keduanya orde 1 → monoton, tidak overshoot
- **Sistem A** (τ=1): lebih cepat
- **Sistem B** (τ=4): lebih lambat

**MATLAB Code (ditampilkan):**
```matlab
GA = tf([1], [1, 1]);
GB = tf([1], [4, 1]);
step(GA); hold on;
step(GB);
legend('Sistem A (τ=1)', 'Sistem B (τ=4)');
```

**Placeholder gambar/diagram (ditampilkan):**
- Dua kurva: Sistem A naik cepat, Sistem B naik lambat (4x lebih lambat).

**Kesimpulan (ditampilkan):**
- τ besar → respon lambat (butuh waktu 4× lebih lama untuk mencapai nilai akhir)

**Penekanan Konseptual (ditampilkan):**
- Membandingkan G(s) membantu **pilih desain** tanpa harus rakit keduanya.

**Catatan Penting (tidak ditampilkan di slide)**
Ini contoh praktis kenapa model penting: Anda bisa bandingkan dua sistem (atau dua controller) hanya dengan melihat G(s) dan plot MATLAB — tidak perlu rakit dua prototipe fisik. Ini menghemat waktu dan biaya. Di industri, engineer sering buat 10-20 variasi desain di simulasi, pilih 2-3 terbaik, baru rakit prototipe untuk testing final.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Membandingkan dua G(s) seperti **membandingkan dua resep kue** sebelum baking. Resep A pakai 1 sendok baking powder → kue naik cepat. Resep B pakai 4 sendok → kue naik lambat. Dari resep saja, Anda sudah tahu mana yang lebih cepat — tidak perlu baking keduanya.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Salah hitung τ dari G_B(s) = 1/(4s+1)** → Harus ubah ke bentuk standar dulu: bagi pembilang dan penyebut dengan 4 → G_B = 0.25/(s+0.25) → τ=1/0.25=4 (bukan τ=1).
2. **Mengira "lebih lambat = lebih buruk"** → Tidak selalu! Kadang respon lambat lebih stabil dan smooth — tergantung aplikasi. Untuk cruise control mobil, lambat lebih nyaman (tidak ngegas tiba-tiba).
3. **Lupa pakai 'hold on' di MATLAB** → Tanpa `hold on`, plot pertama akan hilang saat plot kedua. Harus: `step(GA); hold on; step(GB);` untuk overlay dua kurva.

**Contoh Konkret (Tidak Ditampilkan):**
- Sistem A: τ=1 → rise time ≈ 2.2 detik
- Sistem B: τ=4 → rise time ≈ 8.8 detik (4× lebih lambat)
- Aplikasi: Jika butuh respon cepat (robot lengan), pilih A. Jika butuh smooth (kontrol suhu oven), pilih B.

---

## Slide 16 — Contoh 4: Membandingkan Dua Sistem (Efek Parameter ζ)

**Teks Slide (ditampilkan):**
- **Sistem C:** `G_C(s) = 25 / (s² + 2s + 25)`  → ζ=0.2 (underdamped)
- **Sistem D:** `G_D(s) = 25 / (s² + 10s + 25)`  → ζ=1 (critically damped)

**Prediksi Perbandingan:**
- **Sistem C** (ζ=0.2): overshoot besar, osilasi
- **Sistem D** (ζ=1): tidak overshoot, monoton, cepat

**MATLAB Code (ditampilkan):**
```matlab
GC = tf([25], [1, 2, 25]);
GD = tf([25], [1, 10, 25]);
step(GC); hold on;
step(GD);
legend('Sistem C (ζ=0.2)', 'Sistem D (ζ=1)');
```

**Placeholder gambar/diagram (ditampilkan):**
- Dua kurva: Sistem C overshoot besar, Sistem D naik cepat tanpa overshoot.

**Kesimpulan (ditampilkan):**
- ζ ≈ 1 (critically damped) sering **optimal** untuk banyak aplikasi: cepat tanpa overshoot.

**Penekanan Konseptual (ditampilkan):**
- ζ adalah "knob" desain untuk trade-off cepat vs overshoot.

**Catatan Penting (tidak ditampilkan di slide)**
Critically damped (ζ=1) sering disebut "sweet spot" karena naik secepat mungkin tanpa overshoot. Tapi dalam praktik, mencapai ζ=1 persis sulit — biasanya desain di rentang ζ=0.7-1.0 sudah cukup bagus. Ini akan jadi pertimbangan saat tuning controller di Pert. 7.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
ζ seperti **kekencangan seatbelt**. ζ kecil (0.2) = seatbelt longgar → badan bergoyang-goyang saat mobil ngerem (overshoot). ζ sedang (0.7) = pas → sedikit goyang, cepat stabil. ζ besar (>1) = terlalu kencang → tidak goyang, tapi tidak nyaman dan lambat bereaksi.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Salah hitung ζ dari G_D(s)** → G_D = 25/(s²+10s+25): ω_n²=25 → ω_n=5; 2ζω_n=10 → 2ζ(5)=10 → ζ=1. Jangan salah!
2. **Mengira critically damped (ζ=1) paling lambat** → Salah! Overdamped (ζ>1) lebih lambat. Critically damped (ζ=1) adalah **tercepat tanpa overshoot**.
3. **Bingung "kok bisa kedua sistem punya ω_n sama (5 rad/s) tapi ζ beda?"** → Karena ω_n dan ζ adalah **dua parameter independen**. ω_n dari koefisien s⁰ (25), ζ dari koefisien s¹ (2 vs 10).

**Contoh Konkret (Tidak Ditampilkan):**
- Aplikasi robotik: Overshoot berbahaya (bisa tabrak obstacle) → pilih ζ≥0.7 atau ζ=1.
- Aplikasi audio (speaker): Overshoot sedikit OK asalkan cepat → bisa pakai ζ=0.5-0.7.
- Perbandingan: Sistem C (ζ=0.2) peak ≈ 1.5 (overshoot 50%), Sistem D (ζ=1) peak = 1 (no overshoot).

---

## Slide 17 — Prosedur Perancangan: Gambaran Umum (5 Langkah)

**Teks Slide (ditampilkan):**
- **Prosedur perancangan sistem kendali** (berlaku umum):
  1. **Pilih konfigurasi sistem** (direct, single-loop, cascade).
  2. **Tentukan fungsi alih plant** `G_plant(s)` (dari datasheet, identifikasi, atau simplifikasi).
  3. **Pilih jenis controller** dan tentukan `G_controller(s)`.
  4. **Simulasi step response** dari sistem closed-loop.
  5. **Cek spesifikasi** (rise time, overshoot, settling, e_ss). Jika tidak memenuhi → iterasi (ubah parameter/controller).

**Mekanisme Kerja (ditampilkan):**
- Langkah 1-2: **Definisikan masalah** (apa plant-nya, konfigurasi apa).
- Langkah 3: **Desain solusi** (controller apa, parameter berapa).
- Langkah 4-5: **Verifikasi** (apakah memenuhi spesifikasi).

**Penekanan Konseptual (ditampilkan):**
- Ini "peta jalan" perancangan — Pert. 6 bahas langkah 1-2, Pert. 7 bahas langkah 3-5.

**Catatan Penting (tidak ditampilkan di slide)**
Lima langkah ini adalah framework umum yang akan dipakai terus sepanjang mata kuliah. Mahasiswa tidak perlu hafal urutan angkanya, tapi harus paham logikanya: (1) tahu sistemnya apa, (2) tahu model plant-nya, (3) desain controller, (4) simulasi, (5) cek hasilnya. Ini iteratif — jarang sekali desain pertama langsung sempurna. Analogi: seperti menulis essay — draft pertama jarang bagus, perlu revisi berulang sampai memenuhi standar.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
5 langkah perancangan seperti **proses bikin baju custom**:
1. Pilih model baju (konfigurasi: direct/single-loop/cascade)
2. Ukur badan pelanggan (G_plant: karakteristik sistem)
3. Pilih kain dan pola (controller: P/PI/PID)
4. Jahit baju dan coba pakai (simulasi step response)
5. Cek pas atau tidak (verifikasi spesifikasi) → kalau tidak pas, revisi (iterasi)

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Mengira prosedur ini linear (langkah 1→2→3→4→5 selesai)** → SALAH! Prosedur ini **iteratif** (loop). Sering langkah 5 gagal → kembali ke langkah 3 (ganti controller) atau langkah 4 (ubah parameter).
2. **Melewatkan langkah 1 (konfigurasi)** → Banyak mahasiswa langsung lompat ke "desain PID". Padahal harus tahu dulu: "sistem ini pakai single-loop atau cascade?" Konfigurasi menentukan kompleksitas dan performa.
3. **Tidak jelas apa yang dimaksud 'memenuhi spesifikasi'** → Spesifikasi = target yang diberikan soal, misalnya: "overshoot < 10%, settling time < 5 detik, e_ss = 0". Kalau hasil simulasi tidak memenuhi salah satu, desain belum selesai.

**Contoh Konkret (Tidak Ditampilkan):**
Soal: "Desain controller untuk plant G(s)=1/(s+1) dengan spesifikasi: overshoot<5%, e_ss=0."
1. Konfigurasi: Single-loop (sederhana, plant orde 1)
2. G_plant = 1/(s+1) (sudah diberikan)
3. Pilih controller: PI (untuk e_ss=0, karena ada integral)
4. Simulasi dengan K_p=2, K_i=1 → plot step response
5. Cek: overshoot=3% (✓), e_ss=0 (✓) → SELESAI. Kalau gagal → kembali ke langkah 3/4.

---

## Slide 18 — Langkah 1: Pemilihan Konfigurasi Sistem

**Teks Slide (ditampilkan):**
- **Konfigurasi sistem** = struktur loop kendali (direct, single-loop, cascade).
- Pilihan konfigurasi bergantung pada:
  - **Kompleksitas plant:** Plant sederhana → direct/single-loop cukup. Plant kompleks/lambat → cascade mungkin perlu.
  - **Kebutuhan performa:** Akurasi tinggi, rejection gangguan cepat → closed-loop. Toleransi besar → direct bisa cukup.
  - **Biaya dan kompleksitas:** Cascade butuh sensor tambahan → lebih mahal.

**Contoh Keputusan (ditampilkan):**
- **Direct control (on-off):** Termostat sederhana (toleransi ±2°C).
- **Single-loop:** Motor kecepatan (akurasi sedang, satu sensor kecepatan).
- **Cascade:** Kontrol suhu reaktor kimia (loop dalam: suhu jacket, loop luar: suhu reaktor).

**Penekanan Konseptual (ditampilkan):**
- Konfigurasi menentukan **struktur dasar** sistem — pilihan ini memengaruhi semua langkah berikutnya.

**Catatan Penting (tidak ditampilkan di slide)**
Recall Pertemuan 3: "Ingat di Pert. 3 kita sudah bahas perbedaan direct, single-loop, dan cascade. Sekarang Anda pakai pengetahuan itu untuk memilih konfigurasi saat merancang sistem baru." Keputusan ini sering bergantung pada trade-off: cascade lebih baik untuk rejection gangguan, tapi lebih mahal dan kompleks. Dalam PR atau ujian, jika diminta "pilih konfigurasi", sebutkan alasan berdasarkan kebutuhan performa dan batasan biaya/kompleksitas.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Memilih konfigurasi seperti **memilih jenis kendaraan untuk perjalanan**:
- Direct (on-off): Sepeda → sederhana, murah, tapi tidak presisi (untuk jarak dekat, toleransi besar).
- Single-loop: Motor → akurasi sedang, cukup untuk kebanyakan kebutuhan (kontrol kecepatan, posisi).
- Cascade: Mobil mewah dengan cruise control + traction control → kompleks, akurat, tapi mahal (untuk sistem kritis yang butuh performa tinggi).

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Selalu pilih cascade karena "lebih baik"** → Salah! Cascade lebih kompleks dan mahal. Untuk sistem sederhana (misalnya lampu otomatis), single-loop atau direct sudah cukup.
2. **Tidak jelas bedanya single-loop dan cascade** → Single-loop = satu controller, satu sensor. Cascade = dua controller (inner + outer loop), dua sensor. Cascade untuk sistem dengan gangguan besar atau dinamika cepat.
3. **Bingung kapan pakai direct (on-off)** → On-off untuk aplikasi dengan toleransi besar dan tidak butuh presisi tinggi (termostat rumah, pompa air, lampu). Jangan pakai on-off untuk robot atau motor kecepatan tinggi.

**Contoh Konkret (Tidak Ditampilkan):**
- Soal: "Sistem: kontrol suhu ruangan (toleransi ±2°C). Pilih konfigurasi!"
  - Jawab: **Direct (on-off)** → karena toleransi besar (±2°C), tidak butuh akurasi tinggi. On-off lebih murah dan sederhana.
- Soal: "Sistem: kontrol posisi robot lengan (akurasi ±0.1 mm)."
  - Jawab: **Single-loop** (minimal) atau **Cascade** (jika ada gangguan besar) → butuh akurasi tinggi, on-off tidak cocok.

---

## Slide 19 — Langkah 2: Penentuan Fungsi Alih Plant

**Teks Slide (ditampilkan):**
- **G_plant(s)** = transfer function dari plant/proses yang akan dikendalikan.
- Cara mendapatkan G_plant(s):
  1. **Dari datasheet:** Produsen sering sediakan model (misalnya motor DC: K_t, J, b).
  2. **Dari identifikasi sistem:** Eksperimen (beri input, ukur output, fit model).
  3. **Dari penyederhanaan:** Sistem kompleks disederhanakan jadi orde rendah.
- **Pada tahap ini:** G_plant(s) biasanya **diberikan** atau sudah diketahui. Anda **tidak diminta** menurunkan dari persamaan diferensial.

**Contoh (ditampilkan):**
- Soal: "Plant memiliki G_plant(s) = 10/(s+2). Rancanglah controller..."
- Anda terima G_plant(s) sebagai *given*, fokus pada desain controller (langkah 3).

**Penekanan Konseptual (ditampilkan):**
- Fokus perancangan Anda: menerima G_plant(s), lalu **desain controller** yang membuat sistem memenuhi spesifikasi.

**Catatan Penting (tidak ditampilkan di slide)**
Mahasiswa sering khawatir: "bagaimana saya tahu G_plant(s) jika tidak diberikan?" Jawab: dalam praktik, ada tiga cara (datasheet, identifikasi, penyederhanaan). Dalam mata kuliah ini, G_plant(s) hampir selalu *diberikan* di soal/PR. Identifikasi sistem adalah topik tersendiri (biasanya mata kuliah lanjutan). Yang penting sekarang: Anda bisa *memakai* G_plant(s) yang sudah ada untuk merancang controller — itu sudah cukup.

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
G_plant(s) seperti **spesifikasi mesin mobil** (tenaga, torsi, berat). Anda tidak perlu tahu cara *desain* mesin dari nol — cukup baca spesifikasi (datasheet), lalu desain sistem kontrol (cruise control, traction control) yang cocok untuk mesin itu.

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Panik karena "saya tidak bisa turunkan G_plant(s) dari persamaan fisik"** → Tenang! Anda TIDAK perlu bisa itu di Pert. 6-7. G_plant(s) selalu diberikan atau bisa diambil dari datasheet.
2. **Mengira G_plant(s) harus selalu orde rendah (1 atau 2)** → Tidak! Plant bisa orde 3, 4, atau lebih. Tapi untuk simplifikasi, sering disederhanakan jadi orde 1-2 (karena lebih mudah di-tune).
3. **Bingung "kalau G_plant(s) kompleks, bagaimana?"** → Untuk mata kuliah ini, fokus pada plant orde 1-2. Plant orde tinggi atau kompleks biasanya disederhanakan atau dibahas di mata kuliah lanjutan.

**Contoh Konkret (Tidak Ditampilkan):**
- Soal: "Motor DC memiliki G_plant(s) = 50/(s(s+10)). Rancanglah controller PI agar e_ss=0 dan overshoot<20%."
  - Anda terima G_plant(s) = 50/(s(s+10)) sebagai *given* → fokus desain PI → simulasi → verifikasi.
- Real-world: Datasheet motor DC merk XYZ tertulis: "Transfer function (speed/voltage) = 100/(0.5s+1)."
  - Anda langsung pakai G_plant(s) = 100/(0.5s+1) untuk desain controller → tidak perlu eksperimen atau identifikasi lagi.

---

## Slide 20 — Ringkasan Pertemuan 6

**Teks Slide (ditampilkan):**
- **Apa yang sudah Anda pelajari:**
  - Model matematis = alat **prediksi** step response sebelum sistem dibangun.
  - Transfer function G(s) = representasi matematis hubungan input-output.
  - Orde sistem (dari denominator G(s)) menentukan bentuk kurva (monoton vs overshoot).
  - Parameter (K, τ, ζ, ω_n) menentukan karakteristik respon (cepat/lambat, overshoot besar/kecil).
  - Prosedur perancangan 5 langkah: konfigurasi → G_plant → controller → simulasi → verifikasi.
  - Membandingkan sistem dari G(s) → efisiensi desain.

**Placeholder gambar/diagram (ditampilkan):**
- Diagram alur: G(s) → MATLAB `step()` → kurva step response → baca metrik (Pert. 5).

**Penekanan Konseptual (ditampilkan):**
- Pert. 6 adalah jembatan dari "membaca" (Pert. 5) ke "merancang" (Pert. 7).

**Catatan Penting (tidak ditampilkan di slide)**
Kalimat penutup yang mengikat: "Sebelum Pert. 6, Anda hanya bisa membaca kurva yang sudah ada. Sekarang Anda bisa memprediksi kurva dari G(s). Di Pertemuan 7, Anda akan belajar *merancang controller* untuk membuat kurva memenuhi spesifikasi yang diinginkan — misalnya, 'saya ingin overshoot < 10% dan e_ss < 5%'. Itulah inti perancangan sistem kendali."

**Informasi Tambahan (Tidak Ditampilkan):**

**Analogi Sederhana:**
Perjalanan belajar sistem kendali seperti **belajar mengemudi**:
- Pert. 2-3: Tahu bagian-bagian mobil (konfigurasi sistem)
- Pert. 4-5: Bisa baca dashboard (membaca kurva step response)
- **Pert. 6: Paham cara kerja mesin** (G(s) → prediksi performa)
- Pert. 7: Bisa nyetir sendiri dan ubah setingan (desain controller)

**Kesalahan Umum (Tidak Ditampilkan):**
1. **Merasa "sudah selesai" setelah Pert. 6** → Belum! Pert. 6 hanya "membaca dan memprediksi". Pert. 7 adalah "merancang" — yang lebih aplikatif.
2. **Mengira Pert. 6 terpisah dari Pert. 5** → Tidak! Pert. 5 = baca kurva. Pert. 6 = prediksi kurva dari G(s). Pert. 7 = buat kurva memenuhi spesifikasi. Ketiganya saling terkait.
3. **Bingung "apa yang harus dikuasai?"** → Dari Pert. 6: (1) Tentukan orde dari G(s), (2) Identifikasi parameter (K, τ, ζ, ωₙ), (3) Prediksi bentuk kurva (monoton/overshoot), (4) Input G(s) ke MATLAB.

**Contoh Konkret (Tidak Ditampilkan):**
- Checkpoint Pert. 6: "Jika diberi G(s) = 10/(s²+4s+10), Anda harus bisa:"
  1. Tentukan orde → 2
  2. Hitung ω_n=√10≈3.16, ζ=4/(2×3.16)≈0.63
  3. Prediksi → underdamped (ζ<1), overshoot sedang (~10%)
  4. Plot di MATLAB → verifikasi prediksi
- Jika Anda bisa 4 langkah ini tanpa kesulitan → Anda siap Pert. 7!

---
