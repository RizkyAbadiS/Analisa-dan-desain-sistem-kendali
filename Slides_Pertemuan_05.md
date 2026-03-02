# Analisa dan Desain Sistem Kendali (S1 Teknik Elektro)
# Pertemuan 5 — Membaca Step Response Secara Sistematis

---

## Slide 1 — Pengantar & Tujuan Pertemuan 5

**Teks Slide (ditampilkan):**
- Setelah pertemuan ini, Anda akan mampu:
  - **membaca** kurva step response dengan prosedur yang konsisten,
  - **menentukan** metrik performa langsung dari grafik (`t_r`, `t_p`, `%OS`, `t_s`, `y_ss`, `e_ss`),
  - **mengenali** karakter sistem dari bentuk kurvanya (orde 1 vs orde 2),
  - **menuliskan** interpretasi plot dalam format yang rapi dan terukur.

**Placeholder gambar/diagram (ditampilkan):**
- Satu contoh kurva step response dengan garis target (setpoint) — belum dianotasi, sebagai "teaser" yang akan dibedah sepanjang pertemuan.

**Penekanan Konseptual (ditampilkan):**
- Pertemuan ini tentang **keterampilan membaca kurva**, bukan menghafal definisi.

**Catatan Penting (tidak ditampilkan di slide)**
Hubungkan dengan Pert. 4: "Pada pertemuan sebelumnya, kita sudah mengenal istilah-istilah performa (rise time, overshoot, settling, dst.) dan melihat preview MATLAB. Hari ini, kita akan belajar *bagaimana* menentukan metrik itu langsung dari kurva, langkah per langkah." Ini penting agar audiens tidak merasa materi diulang.

**Informasi Tambahan (Tidak Ditampilkan):**
Jika ini pertama kalinya Anda belajar analisis kurva, jangan khawatir. Bayangkan Anda sedang belajar "membaca" grafik seperti membaca peta — ada simbol-simbol tertentu yang harus Anda kenali (puncak, garis datar, dll). Skill ini universal dan akan berguna di banyak mata kuliah lain (elektronika, sinyal, pemrosesan data). Fokus pada "apa yang terlihat di kurva" terlebih dahulu, baru ke "angka pastinya" — seperti belajar mengenali wajah seseorang sebelum mengingat detailnya.

---

## Slide 2 — Transisi dari Pertemuan 4: Dari Istilah ke Prosedur Baca

**Teks Slide (ditampilkan):**
- **Pertemuan 4:** Anda belajar *nama-nama* metrik performa dan *mengapa* metrik itu penting.
- **Pertemuan 5:** Anda belajar *bagaimana* menemukan metrik itu dari kurva, dengan urutan langkah yang tetap.
- Perbedaan utama:
  - Pert. 4: "Apa itu rise time?" → definisi verbal.
  - Pert. 5: "Di mana rise time terlihat di grafik, dan bagaimana Anda mengukurnya?" → prosedur membaca.

**Placeholder gambar/diagram (ditampilkan):**
- Dua panel sederhana: (kiri) "Istilah" dengan daftar kata, (kanan) "Prosedur Baca" dengan kurva beranotasi.

**Penekanan Konseptual (ditampilkan):**
- Bukan menghafal definisi, tapi bisa **menunjuk bagian kurva** yang membuktikan setiap metrik.

**Catatan Penting (tidak ditampilkan di slide)**
Analogi yang membantu: Pertemuan 4 seperti belajar nama-nama nada (do, re, mi). Pertemuan 5 seperti belajar membaca not balok — Anda sudah tahu namanya, sekarang Anda belajar menemukan nada itu di partitur. Jika audiens merasa "ini sudah pernah dibahas", tekankan bahwa fokusnya berbeda: dulu *apa*, sekarang *bagaimana*.

**Informasi Tambahan (Tidak Ditampilkan):**
Perbedaan "tahu nama" vs "bisa melakukan" sangat penting. Analogi sederhana: Anda tahu apa itu "gol" dalam sepak bola (nama/istilah), tapi bisa mencetak gol butuh latihan (prosedur/skill). Di pertemuan ini, kami latih Anda untuk "mencetak gol" — bukan hanya tahu teorinya. Jangan terburu-buru; ikuti setiap langkah dengan sabar. Skill membaca kurva ini seperti belajar naik sepeda — awalnya terasa rumit dengan banyak hal yang harus diingat sekaligus, tapi setelah 3-5 kali latihan, akan menjadi otomatis.

---

## Slide 3 — Input Standar: Step Input (Fokus Utama)

**Teks Slide (ditampilkan):**
- **Step input** = input yang berubah mendadak dari satu nilai ke nilai baru (misalnya 0 → 1).
- Step input mewakili banyak kejadian nyata:
  - setpoint suhu AC diubah dari 26°C ke 24°C,
  - target kecepatan motor diubah dari 800 rpm ke 1000 rpm,
  - sistem dinyalakan dari keadaan diam.
- Dari **step response** (reaksi output terhadap step input), Anda bisa menilai semua metrik performa utama.

**Contoh Nyata (ditampilkan):**
- AC: Anda menurunkan suhu target → AC mulai bekerja → suhu ruangan turun (kadang kelewatan dingin) → akhirnya stabil.
- Motor: target kecepatan berubah → motor berakselerasi → mungkin melampaui sebentar → akhirnya stabil di kecepatan baru.

**Mekanisme Kerja (ditampilkan):**
1. Input/target berubah mendadak.
2. Output bergerak menuju nilai baru (fase transien).
3. Output akhirnya stabil pada nilai akhir (steady-state).

**Penekanan Konseptual (ditampilkan):**
- Fokus analisa pertemuan ini adalah **step response** karena paling kaya informasi performa.

**Catatan Penting (tidak ditampilkan di slide)**
Audiens mungkin bertanya: "Apakah step input realistis? Bukankah di dunia nyata perubahan tidak pernah benar-benar mendadak?" Jawaban singkatnya: step input adalah *standar pengujian*, bukan klaim bahwa dunia nyata selalu mendadak. Seperti uji tarik material — Anda menarik sampel dengan cara standar agar hasilnya bisa dibandingkan. Step input memungkinkan Anda membandingkan sistem secara konsisten.

**Informasi Tambahan (Tidak Ditampilkan):**
Kenapa step input "mendadak" penting untuk dipelajari? Karena ini adalah uji stress paling sederhana — seperti menguji apakah seseorang bisa lari cepat dengan memberinya aba-aba mendadak "LARI!" Jika sistem bisa handle perubahan mendadak dengan baik, biasanya dia juga bisa handle perubahan bertahap dengan lebih baik. Dalam hidup sehari-hari, step input seperti: (1) lampu traffic berubah hijau-merah mendadak, (2) alarm bunyi tiba-tiba pagi hari, (3) pintu terbuka tiba-tiba → udara dingin masuk. Perubahan mendadak ini "memaksa" sistem menunjukkan karakter aslinya — cepat/lambat, halus/berlebihan, akurat/meleset.

---

## Slide 4 — Input Standar Lain: Impulse & Ramp (Sekilas)

**Teks Slide (ditampilkan):**
- Selain step, ada dua jenis input standar lain:
  - **Impulse input:** dorongan sangat singkat (seperti "ketukan cepat" pada sistem).
    - Berguna untuk melihat reaksi terhadap gangguan sesaat.
  - **Ramp input:** input naik perlahan dan kontinu (target bergerak bertahap).
    - Berguna untuk melihat kemampuan mengikuti target yang berubah.
- Pada pertemuan ini: cukup kenali bentuk dan idenya. Evaluasi performa utama tetap lewat **step response**.

**Contoh Nyata (ditampilkan):**
- Impulse: beban tersangkut di konveyor sebentar lalu lepas → motor terganggu sesaat.
- Ramp: kecepatan konveyor dinaikkan perlahan untuk menghindari hentakan.

**Placeholder gambar/diagram (ditampilkan):**
- Tiga panel mini: bentuk step / impulse / ramp + respon `y(t)` masing-masing.

**Penekanan Konseptual (ditampilkan):**
- Step = fokus utama; impulse dan ramp = pelengkap yang cukup Anda kenal bentuknya.

**Catatan Penting (tidak ditampilkan di slide)**
Audiens mungkin bertanya "kapan impulse dan ramp dipakai?" Impulse sering muncul dalam pengujian sensor atau analisa noise. Ramp relevan saat target memang berubah bertahap, misalnya robot yang harus mengikuti jalur bergerak. Penjelasan ini opsional — yang penting audiens tidak merasa materi impulse/ramp sia-sia, tapi Anda juga tidak perlu menghabiskan banyak waktu di sini.

**Informasi Tambahan (Tidak Ditampilkan):**
Analogi untuk memahami ketiga input ini: Step = sprint (lari cepat tiba-tiba), Impulse = push (dorongan singkat lalu lepas), Ramp = jogging (naik kecepatan bertahap). Masing-masing menguji aspek berbeda. Untuk Mahasiswa, fokus pada step saja sudah cukup — impulse dan ramp akan dibahas lebih detail di mata kuliah lanjutan (Sistem Kendali 2 atau Analisis Sinyal). Yang penting sekarang: Anda tahu bahwa ada jenis input lain, tapi untuk tugas dan ujian kita pakai step.

---

## Slide 5 — Rise Time (`t_r`): Seberapa Cepat Sistem Mengejar Target

**Teks Slide (ditampilkan):**
- **Rise time (`t_r`)** = waktu yang dibutuhkan output untuk bergerak dari "baru mulai naik" hingga "hampir sampai" di nilai akhir.
- Definisi praktis yang umum dipakai:
  - dari **10%** hingga **90%** dari perubahan total (bukan dari nol, tapi dari selisih nilai awal ke nilai akhir).

**Makna Fisik (ditampilkan):**
- Seberapa **responsif** sistem saat mengejar target baru.

**Mengapa Penting (ditampilkan):**
- Terlalu lambat → proses tidak efektif (motor lama mencapai kecepatan kerja, AC lama mendinginkan ruangan).
- Terlalu cepat tanpa kontrol yang baik → bisa memicu overshoot atau osilasi.

**Cara Membaca di Grafik (ditampilkan):**
1. Tentukan nilai awal output dan nilai akhir (`y_ss`).
2. Hitung perubahan total: `Δy = y_ss − y_awal`.
3. Tandai level 10% (`y_awal + 0.1 × Δy`) dan 90% (`y_awal + 0.9 × Δy`).
4. Ukur selisih waktu saat kurva melewati kedua level itu → itulah `t_r`.

**Placeholder gambar/diagram (ditampilkan):**
- Step response dengan dua garis horizontal (10% dan 90%) dan panah menunjukkan `t_r`.

**Penekanan Konseptual (ditampilkan):**
- Rise time adalah indikator "kecepatan mengejar target", bukan indikator "seberapa halus perjalanannya".

**Catatan Penting (tidak ditampilkan di slide)**
Kesalahan yang sering terjadi: bingung "10% dari apa?" Banyak yang mengira 10% dari nilai y_ss secara absolut (misalnya 10% dari 1 = 0.1). Padahal yang benar adalah 10% dari *perubahan*. Jika output naik dari 0 ke 1, kebetulan sama (0.1). Tapi jika output naik dari 2 ke 5, maka perubahan = 3, dan level 10% = 2 + 0.3 = 2.3, bukan 0.5. Jelaskan ini jika ada pertanyaan dari audiens. Selain itu, tidak semua referensi memakai 10%→90% — ada yang 0%→100% atau 5%→95%. Yang penting: konsisten dan sebutkan definisi yang Anda pakai.

**Informasi Tambahan (Tidak Ditampilkan):**
Bayangkan Anda menyuruh adik Anda mengambil bola dari kotak: (1) dia berjalan lambat = rise time besar (tidak responsif), (2) dia berlari = rise time kecil (responsif). Kenapa tidak pakai 0%→100%? Karena di awal (0-10%) dan akhir (90-100%), kurva biasanya sangat pelan (seperti mobil baru start dan mau berhenti). Bagian "inti" perjalanan ada di tengah (10-90%) — ini yang lebih representatif untuk kecepatan sistem. Kesalahan umum (Tidak Ditampilkan): langsung cari titik 10% tanpa cek dulu "10% dari mana?" Ingat rumus: **10% = y_awal + 0.1 × (y_ss - y_awal)**. Tuliskan ini di kertas saat latihan PR.

---

## Slide 6 — Contoh Perhitungan Rise Time Langkah-demi-Langkah

**Teks Slide (ditampilkan):**
- **Contoh:** Diberikan kurva step response dengan data berikut:
  - Nilai awal output: `y_awal = 0`
  - Nilai akhir stabil: `y_ss = 1.0`
  - Kurva melewati y = 0.1 pada t = 0.2 detik
  - Kurva melewati y = 0.9 pada t = 1.0 detik

**Langkah Perhitungan (ditampilkan):**
1. **Hitung perubahan total:**
   - `Δy = y_ss − y_awal = 1.0 − 0 = 1.0`

2. **Tentukan level 10% dan 90%:**
   - Level 10%: `y_awal + 0.1 × Δy = 0 + 0.1 × 1.0 = 0.1`
   - Level 90%: `y_awal + 0.9 × Δy = 0 + 0.9 × 1.0 = 0.9`

3. **Baca waktu dari grafik:**
   - Kurva mencapai y = 0.1 pada **t₁ = 0.2 detik**
   - Kurva mencapai y = 0.9 pada **t₂ = 1.0 detik**

4. **Hitung rise time:**
   - `t_r = t₂ − t₁ = 1.0 − 0.2 = **0.8 detik**`

**Placeholder gambar/diagram (ditampilkan):**
- Kurva dengan anotasi: garis horizontal di y=0.1 dan y=0.9, titik persimpangan dengan kurva, dan panah t_r.

**Penekanan Konseptual (ditampilkan):**
- Prosedur ini bisa diulang untuk kurva apa pun — cukup ikuti 4 langkah di atas.

**Catatan Penting (tidak ditampilkan di slide)**
Contoh ini sengaja menggunakan angka bulat sederhana (0→1) agar mahasiswa fokus pada prosedur, bukan perhitungan rumit. Pada latihan berikutnya, berikan contoh dengan y_awal ≠ 0 (misalnya 2→5) untuk melatih pemahaman "10% dari perubahan, bukan dari nilai akhir." Jika audiens bertanya "bagaimana kalau grafiknya tidak tepat melewati 0.1?" — jawab: "baca sedekat mungkin, atau interpolasi visual. Yang dinilai bukan angka persis, tapi prosedur Anda benar."

**Informasi Tambahan (Tidak Ditampilkan):**
Ini seperti menghitung "berapa lama Anda naik tangga dari lantai 1 ke lantai 5, tapi kita hitung mulai dari 10% jalan (sekitar tangga ke-5) sampai 90% jalan (tangga ke-45, anggap 50 anak tangga total)." Kenapa? Karena di awal Anda masih "start dari diam," di akhir Anda "melambat mau berhenti" — kedua bagian itu tidak representatif untuk "kecepatan naik tangga" Anda. Yang representatif adalah bagian tengah. Tips praktis: Saat membaca grafik dari kertas/layar, gunakan penggaris untuk menarik garis horizontal di y=0.1 dan y=0.9, lalu turunkan garis vertikal ke sumbu waktu. Ini mengurangi error baca.

---

## Slide 7 — Peak Time (`t_p`): Kapan Puncak Terjadi

**Teks Slide (ditampilkan):**
- **Peak time (`t_p`)** = waktu ketika output mencapai **puncak tertinggi** setelah perubahan input.
- `t_p` hanya relevan jika ada **overshoot** (output melewati nilai akhir).

**Makna Fisik (ditampilkan):**
- Kapan sistem mencapai kondisi "paling ekstrem" setelah target berubah.

**Mengapa Penting (ditampilkan):**
- Puncak yang terlalu tinggi atau terlalu cepat bisa:
  - mengganggu kenyamanan (AC terlalu dingin sesaat),
  - membebani komponen (motor/driver bekerja berlebihan),
  - memicu batas keselamatan (over-temperature, over-speed).

**Cara Membaca di Grafik (ditampilkan):**
1. Temukan titik puncak tertinggi kurva (`y_peak`).
2. Baca waktu pada sumbu horizontal di titik puncak tersebut → itulah `t_p`.

**Placeholder gambar/diagram (ditampilkan):**
- Step response dengan titik puncak ditandai dan garis vertikal ke sumbu waktu.

**Penekanan Konseptual (ditampilkan):**
- Peak time relevan terutama pada respon yang memiliki overshoot. Jika kurva naik monoton tanpa melewati nilai akhir, `t_p` tidak perlu dicari.

**Catatan Penting (tidak ditampilkan di slide)**
Kesalahan yang sering terjadi: memaksakan mencari "puncak" pada kurva orde 1 yang naik monoton. Jika kurva tidak pernah melewati nilai akhir, tidak ada puncak transien — cukup katakan "tidak ada overshoot, sehingga t_p tidak relevan untuk sistem ini". Ini menunjukkan pemahaman, bukan kekosongan jawaban.

**Informasi Tambahan (Tidak Ditampilkan):**
Peak time itu "kapan puncaknya terjadi," bukan "seberapa tinggi puncaknya" (itu overshoot). Analogi: Anda loncat tinggi, peak time adalah "detik ke berapa Anda sampai di titik tertinggi lompatan," bukan "berapa meter Anda loncat." Jika kurva tidak overshoot (tidak ada puncak yang melewati target), berarti tidak ada t_p — sama seperti kalau Anda tidak loncat, tidak ada "titik tertinggi lompatan." Kesalahan umum mahasiswa: mencari puncak di kurva monoton. Jika kurva naik halus tanpa melewati garis target (y_ss), cukup tulis "t_p tidak relevan (no overshoot)." Ini bukan jawaban kosong — ini jawaban yang menunjukkan Anda paham konsep.

---

## Slide 8 — Maximum Overshoot (`%OS`): Seberapa Berlebihan Koreksi Sistem

**Teks Slide (ditampilkan):**
- **Maximum overshoot** = seberapa jauh output **melewati** nilai akhir saat fase transien.
- Overshoot besar biasanya menandakan respon yang lebih "agresif".

**Makna Fisik (ditampilkan):**
- Seberapa "berlebihan" koreksi sistem sebelum akhirnya kembali mendekati nilai akhir.

**Mengapa Penting (ditampilkan):**
- Overshoot besar bisa:
  - tidak nyaman (suhu terlalu dingin sesaat),
  - mengganggu kualitas proses (tegangan melonjak merusak komponen),
  - berbahaya (kecepatan/tekanan/suhu berlebih melewati batas aman),
  - mempercepat keausan komponen (bekerja di luar batas wajar).

**Cara Membaca di Grafik (ditampilkan):**
1. Tentukan nilai akhir stabil (`y_ss`) dari kurva.
2. Temukan puncak tertinggi kurva (`y_peak`).
3. Hitung selisihnya: overshoot = `y_peak − y_ss`.
4. Untuk persen: `%OS = ((y_peak − y_ss) / y_ss) × 100%` *(formula ini sudah diperkenalkan di Pertemuan 4)*.
5. Atau cukup sebutkan secara kualitatif: "overshoot besar/kecil/tidak ada".

**Placeholder gambar/diagram (ditampilkan):**
- Garis `y_ss`, titik `y_peak`, dan panah menunjukkan jarak overshoot.

**Penekanan Konseptual (ditampilkan):**
- Overshoot adalah metrik kenyamanan dan keselamatan, bukan sekadar "estetika kurva".

**Catatan Penting (tidak ditampilkan di slide)**
Analogi yang membantu: bayangkan Anda mengendarai mobil dan harus berhenti tepat di garis stop. Overshoot = mobil melewati garis lalu mundur sedikit. Semakin jauh melewati garis, semakin "berlebihan" pengereman Anda. Dalam konteks kendali, overshoot menunjukkan bahwa koreksi sistem terlalu kuat sesaat sebelum akhirnya "tenang". Jika Anda memakai screenshot MATLAB, tambahkan panah atau lingkaran pada titik puncak agar audiens langsung tahu bagian mana yang dimaksud.

**Informasi Tambahan (Tidak Ditampilkan):**
Overshoot = "lewat target." Bayangkan Anda mau isi air ke gelas sampai penuh (target), tapi airnya meluber sedikit (overshoot), baru Anda kurangi sampai pas. Rumus %OS = (selisih lewat / target) × 100%. Contoh: target 1.0, puncak 1.2, berarti lewat 0.2 → %OS = 0.2/1.0 × 100% = 20%. Kesalahan umum: lupa bagi dengan y_ss. Misalnya: y_ss=1, y_peak=1.3, mahasiswa sering tulis %OS=0.3 (salah, itu nilai absolut). Yang benar: %OS = 0.3/1 × 100% = 30%. Selalu ingat: persen berarti "per seratus," jadi harus dibagi dulu dengan nilai acuan (y_ss). Tips: Jika tidak diminta angka persis, cukup bilang "overshoot moderate (~30%)" lebih baik daripada salah hitung.

---

## Slide 9 — Contoh Perhitungan Overshoot Langkah-demi-Langkah

**Teks Slide (ditampilkan):**
- **Contoh:** Diberikan kurva step response dengan data berikut:
  - Nilai akhir stabil: `y_ss = 1.0`
  - Puncak tertinggi: `y_peak = 1.25`
  - Waktu puncak: `t_p = 0.8 detik` (tidak dipakai untuk hitung %OS, tapi untuk kelengkapan)

**Langkah Perhitungan (ditampilkan):**
1. **Identifikasi y_ss dan y_peak dari grafik:**
   - `y_ss = 1.0` (garis horizontal tempat kurva akhirnya stabil)
   - `y_peak = 1.25` (titik tertinggi kurva)

2. **Hitung overshoot absolut:**
   - Overshoot = `y_peak − y_ss = 1.25 − 1.0 = 0.25`

3. **Hitung overshoot persen:**
   - `%OS = (overshoot / y_ss) × 100%`
   - `%OS = (0.25 / 1.0) × 100% = **25%**`

4. **Interpretasi:**
   - Output melewati target sebesar 25% dari nilai target → tergolong overshoot sedang.

**Placeholder gambar/diagram (ditampilkan):**
- Kurva dengan anotasi: garis y_ss, titik y_peak, dan panah vertikal menunjukkan jarak 0.25.

**Penekanan Konseptual (ditampilkan):**
- Overshoot persen membuat perbandingan antar sistem lebih mudah — "25%" lebih informatif daripada "0.25" absolut.

**Catatan Penting (tidak ditampilkan di slide)**
Contoh ini menunjukkan bahwa perhitungan %OS sangat langsung: cukup 3 langkah (baca y_ss, baca y_peak, hitung selisih relatif). Pada ujian/PR, mahasiswa sering lupa step 3 (bagi dengan y_ss). Tekankan bahwa persen (%OS) berbeda dengan nilai absolut (overshoot). Jika audiens bertanya "kenapa pakai persen?" — jawab: "agar bisa dibandingkan. Overshoot 0.2 pada sistem dengan y_ss=1 itu 20%, tapi pada sistem dengan y_ss=10 itu cuma 2% — persen membuat perbandingan fair."

**Informasi Tambahan (Tidak Ditampilkan):**
Mari kita pakai analogi uang. Target Anda punya uang Rp 100.000, tapi tiba-tiba dapat bonus jadi Rp 125.000 (lewat target), lalu stabil di Rp 100.000 lagi. Overshoot absolut = Rp 25.000 (selisih lewat). Overshoot persen = 25.000/100.000 × 100% = 25% (berapa persen lewat dari target). Kenapa pakai persen? Karena "lewat Rp 25.000" artinya beda kalau target awalnya Rp 100.000 vs Rp 1.000.000. Persen membuat fair. Formula penting (hafalkan!): **%OS = [(y_peak - y_ss) / y_ss] × 100%**. Jangan lupa kurung dan urutan operasi: kurang dulu, baru bagi, baru kali 100%. Kesalahan umum: (y_peak / y_ss - 1) × 100% → ini juga benar secara aljabar, tapi lebih mudah salah tulis. Pakai formula standar saja.

---

## Slide 10 — Settling Time (`t_s`): Kapan Sistem Benar-Benar Tenang

**Teks Slide (ditampilkan):**
- **Settling time (`t_s`)** = waktu sampai output masuk ke **pita toleransi** di sekitar nilai akhir dan **tidak keluar lagi**.
- Pita toleransi yang umum: **±2%** atau **±5%** dari `y_ss`.

**Makna Fisik (ditampilkan):**
- Kapan sistem bisa dianggap "selesai bereaksi" dan siap digunakan secara stabil.

**Mengapa Penting (ditampilkan):**
- Settling terlalu lama berarti:
  - proses lama mencapai kualitas yang diinginkan,
  - gangguan terasa lebih lama sebelum sistem pulih,
  - efisiensi operasi menurun.

**Cara Membaca di Grafik (ditampilkan):**
1. Tentukan `y_ss` (nilai akhir output yang stabil).
2. Gambar pita toleransi: garis atas = `y_ss × 1.02` dan garis bawah = `y_ss × 0.98` (untuk ±2%).
3. Cari waktu ketika kurva **masuk ke dalam pita dan tidak pernah keluar lagi** → itulah `t_s`.

**Placeholder gambar/diagram (ditampilkan):**
- Kurva step response dengan pita toleransi ±2% dan titik "masuk permanen" ditandai.

**Penekanan Konseptual (ditampilkan):**
- Settling time menilai "kapan output benar-benar tenang", bukan sekadar "sudah mendekati nilai akhir".

**Catatan Penting (tidak ditampilkan di slide)**
Kesalahan yang sering terjadi: menganggap sistem sudah "settling" begitu kurva pertama kali menyentuh pita toleransi. Padahal jika kurva masuk lalu keluar lagi (karena osilasi), settling belum tercapai. Yang dihitung adalah waktu saat kurva masuk **dan tidak keluar lagi**. Analogi: Anda baru bisa bilang "air kolam sudah tenang" ketika riak terakhir sudah hilang, bukan saat riak pertama kali mengecil.

**Informasi Tambahan (Tidak Ditampilkan):**
Settling time = "kapan sistem berhenti 'berisik' dan jadi tenang." Bayangkan Anda loncat di trampolin: Anda naik-turun beberapa kali (osilasi), lalu akhirnya berhenti bergerak (settling). Settling time adalah waktu dari Anda mulai loncat sampai Anda benar-benar diam (tidak goyang lagi). Pita ±2% itu seperti toleransi "goyang kecil masih boleh." Kalau goyang Anda masih dalam ±2cm dari posisi diam, dianggap sudah "settling." Kesalahan umum mahasiswa: kurva masuk pita sebentar di t=2s, lalu keluar lagi di t=2.5s (karena osilasi), tapi mahasiswa tulis t_s=2s (salah!). Yang benar: tunggu sampai kurva **masuk dan tidak keluar lagi**. Misalnya masuk permanen di t=4s → t_s=4s. Tips: Trace kurva dari kanan ke kiri (dari akhir waktu), cari "kapan terakhir kali kurva keluar dari pita" → sedikit setelah itu adalah t_s.

---

## Slide 11 — Steady-State Error (`e_ss`): Seberapa Akurat Nilai Akhir

**Teks Slide (ditampilkan):**
- **Steady-state error (`e_ss`)** = selisih antara **target** dengan **output saat sudah stabil**.
- Untuk target konstan (step):
  - **`e_ss = r − y_ss`**
  - `r` = nilai target, `y_ss` = nilai akhir output.

**Makna Fisik (ditampilkan):**
- Seberapa akurat sistem mencapai target yang diminta.

**Mengapa Penting (ditampilkan):**
- Sistem bisa cepat dan stabil, tetapi jika `e_ss` besar:
  - tetap tidak memenuhi spesifikasi (suhu stabil di 25°C padahal target 24°C),
  - tetap "salah nilai akhir" meskipun perilaku transiennya bagus.

**Cara Membaca di Grafik (ditampilkan):**
1. Tentukan garis target `r` (biasanya garis horizontal putus-putus).
2. Baca nilai output stabil `y_ss` (bagian kurva yang sudah "datar").
3. Selisihnya adalah `e_ss`. Jika `y_ss = r`, maka `e_ss = 0` (akurasi sempurna).

**Placeholder gambar/diagram (ditampilkan):**
- Garis target `r` dan garis `y_ss` (dua garis horizontal), dengan panah menunjukkan `e_ss`.

**Penekanan Konseptual (ditampilkan):**
- `e_ss` adalah metrik **akurasi**; overshoot adalah metrik **transien**; keduanya harus dibedakan karena menjawab pertanyaan yang berbeda.

**Catatan Penting (tidak ditampilkan di slide)**
Analogi yang membantu: bayangkan kulkas yang Anda set di 4°C. Setelah beberapa jam, suhu stabil di 6°C. Kulkas sudah stabil (tidak naik-turun lagi), tapi **tidak akurat** — ada steady-state error 2°C. Poin kunci yang sering membingungkan: "stabil" tidak sama dengan "tepat". Sistem bisa sangat stabil (settling cepat, tidak osilasi) tapi tetap punya error di nilai akhir. Sebaliknya, sistem bisa sangat akurat (e_ss = 0) tapi transiennya buruk (overshoot besar, lama settling).

**Informasi Tambahan (Tidak Ditampilkan):**
Steady-state error = "meleset dari target setelah sistem tenang." Bayangkan Anda memanah: target di angka 10 (bullseye), panah Anda akhirnya nancep di angka 9 → e_ss = 10 - 9 = 1 (meleset 1 poin). Meskipun panah sudah "stabil" (tidak goyang lagi), tapi masih meleset dari target. Formula sederhana: **e_ss = target - output_akhir**. Jika e_ss = 0, artinya tepat sasaran (perfect accuracy). Jika e_ss > 0, artinya output kurang dari target. Jika e_ss < 0, artinya output lebih dari target. Kesalahan konseptual umum (Tidak Ditampilkan): mengira "settling = akurat." Padahal settling hanya berarti "sudah tenang," belum tentu "tepat sasaran." Contoh nyata: AC Anda set 24°C, setelah 10 menit suhu stabil di 26°C → sudah settling (tenang), tapi e_ss = 24 - 26 = -2°C (tidak akurat). Bedakan: settling ≠ akurasi!

---

## Slide 12 — Checklist Membaca Step Response (Urutan Tetap)

**Teks Slide (ditampilkan):**
- Setiap kali Anda melihat plot step response, gunakan urutan ini:

| Langkah | Apa yang dicari | Metrik yang didapat |
|---------|----------------|-------------------|
| 1 | Tentukan **target** `r` (garis referensi/setpoint) | — |
| 2 | Baca **nilai akhir** `y_ss` (bagian kurva yang sudah datar) | `e_ss = r − y_ss` |
| 3 | Cari **puncak** (jika ada) | `t_p` dan `%OS` |
| 4 | Tandai level **10% dan 90%** dari perubahan | `t_r` |
| 5 | Tentukan kapan kurva **masuk pita ±2%** dan tidak keluar | `t_s` |

- Jika Anda selalu mengikuti urutan ini, hasil bacaan Anda konsisten dan tidak ada metrik yang terlewat.

**Placeholder gambar/diagram (ditampilkan):**
- Kurva step response dengan anotasi langkah 1–5 (nomor di samping bagian kurva yang relevan).

**Penekanan Konseptual (ditampilkan):**
- Checklist ini adalah "alat kerja" yang bisa Anda pakai untuk PR, presentasi, dan ujian. Hafalkan urutannya, bukan definisinya.

**Catatan Penting (tidak ditampilkan di slide)**
Tips penting: **selalu mulai dari `y_ss`** (langkah 2). Hampir semua metrik lain bergantung pada nilai ini — %OS dihitung relatif terhadap `y_ss`, pita toleransi settling dibuat di sekitar `y_ss`, dan `e_ss` adalah selisih target terhadap `y_ss`. Kesalahan yang sering terjadi: langsung mencari rise time tanpa menentukan `y_ss` dulu, sehingga level 10% dan 90% yang ditandai salah. Mulai dari "akhir" kurva justru membuat proses membaca lebih mudah dan akurat.

**Informasi Tambahan (Tidak Ditampilkan):**
Checklist ini seperti SOP (Standard Operating Procedure) di pabrik — harus diikuti urut agar tidak ada yang terlewat. Kenapa mulai dari y_ss (langkah 2) bukan dari awal? Karena hampir semua perhitungan butuh y_ss sebagai acuan. Analogi: Sebelum Anda bisa bilang "saya kurang 10cm dari target tinggi badan," Anda harus tahu dulu "berapa target tinggi badan saya" (y_ss). Tips praktis (Tidak Ditampilkan): **Cetak checklist ini dan tempel di meja belajar Anda.** Setiap kali latihan baca kurva (dari PR, slide, atau internet), ikuti 5 langkah ini secara urut. Setelah 5-10 kurva, urutan ini akan jadi otomatis di kepala Anda — seperti hafal urutan cuci tangan (basahi, sabun, gosok, bilas, keringkan). Jangan skip langkah!

---

## Slide 13 — Demonstrasi Lengkap: Membaca Satu Kurva Pakai Checklist

**Teks Slide (ditampilkan):**
- **Contoh Kurva:** Step response dengan karakteristik:
  - Target (r) = 1.0
  - Output stabil (y_ss) = 0.95
  - Puncak (y_peak) = 1.10 pada waktu t_p = 0.6 detik
  - Kurva melewati y=0.095 pada t=0.1 detik, melewati y=0.855 pada t=0.4 detik
  - Kurva masuk pita ±2% (0.931 ≤ y ≤ 0.969) dan tidak keluar lagi setelah t=2.5 detik

**Demonstrasi Checklist (ditampilkan):**
| Langkah | Proses | Hasil |
|---------|--------|-------|
| 1 | Tentukan target | r = 1.0 |
| 2 | Baca y_ss | y_ss = 0.95 → **e_ss = 1.0 − 0.95 = 0.05 (5%)** |
| 3 | Cari puncak | y_peak = 1.10 → **t_p = 0.6 s**, **%OS = (1.10−0.95)/0.95 × 100% ≈ 15.8%** |
| 4 | Level 10%-90% | Δy = 0.95−0 = 0.95; 10% = 0.095, 90% = 0.855 → **t_r = 0.4 − 0.1 = 0.3 s** |
| 5 | Pita ±2% | Pita: 0.931–0.969; kurva masuk permanen di **t_s = 2.5 s** |

**Interpretasi Format 4 Kalimat (ditampilkan):**
1. Rise time ≈ 0.3s — sistem **cepat** merespons.
2. Overshoot ≈ 16% pada t_p = 0.6s — ada **lonjakan moderat**.
3. Settling time ≈ 2.5s — sistem butuh waktu cukup lama untuk **stabil**.
4. e_ss ≈ 5% — **akurasi kurang** (output 95% dari target).

**Penekanan Konseptual (ditampilkan):**
- Satu kurva, satu checklist, semua metrik didapat dengan sistematis.

**Catatan Penting (tidak ditampilkan di slide)**
Demonstrasi ini menunjukkan **complete workflow** dari kurva mentah → checklist → metrik → interpretasi. Ini adalah contoh yang bisa mahasiswa tiru persis saat mengerjakan PR. Jika audiens masih bingung di bagian mana pun, ini saat yang tepat untuk bertanya. Tekankan bahwa angka dalam contoh ini (0.3s, 16%, 2.5s, 5%) adalah **hasil dari prosedur**, bukan angka yang Anda hafal.

**Informasi Tambahan (Tidak Ditampilkan):**
Ini adalah "contoh soal terlengkap" yang menggabungkan semua slide sebelumnya. Mari kita telusuri step-by-step dengan analogi sederhana: Bayangkan kurva ini adalah grafik kecepatan mobil Anda saat akselerasi dari 0 km/jam ke 95 km/jam (target 100 km/jam, tapi cuma sampai 95 — ada error 5%). (1) Langkah 1-2: Target 100, akhirnya 95 → meleset 5 km/jam. (2) Langkah 3: Kecepatan sempat melonjak ke 110 km/jam (overshoot 16%) di detik ke-0.6, lalu turun lagi. (3) Langkah 4: Dari mulai jalan (0) sampai hampir full speed (90% dari 95) butuh 0.3 detik (rise time). (4) Langkah 5: Kecepatan baru benar-benar stabil (tidak naik-turun lagi) di detik ke-2.5 (settling time). Hasil akhir: mobil cepat (rise 0.3s), tapi sempat overshoot 16%, lama settling (2.5s), dan meleset dari target (error 5%). **Tips krusial:** Saat latihan di rumah, **tulis ulang tabel ini di kertas dengan angka dari kurva yang berbeda**. Ini melatih muscle memory — seperti latihan soal matematika, semakin banyak diulang, semakin cepat dan akurat Anda.

---

## Slide 14 — Respon Sistem Orde 1 (Konseptual)

**Teks Slide (ditampilkan):**
- Ciri umum respon **orde 1**:
  - naik **monoton** menuju nilai akhir (tidak pernah melewati),
  - biasanya **tanpa overshoot**,
  - bentuknya terlihat "smooth" dan sederhana.
- Banyak proses termal (pemanas, pendingin sederhana) secara kasar mendekati perilaku orde 1.

**Apa yang Anda Lihat di Grafik (ditampilkan):**
- Kurva naik dari bawah ke atas tanpa pernah melewati garis `y_ss`.
- Tidak ada puncak → `t_p` dan `%OS` **tidak relevan**.
- Metrik utama yang Anda baca: `t_r`, `t_s`, dan `e_ss`.

**Placeholder gambar/diagram (ditampilkan):**
- Kurva orde 1: mendekat ke `y_ss` tanpa melewati, dengan anotasi `t_r` dan `t_s`.

**Penekanan Konseptual (ditampilkan):**
- Respon orde 1 membangun intuisi dasar sebelum membahas respon yang lebih kompleks (berosilasi).

**Catatan Penting (tidak ditampilkan di slide)**
"Orde 1" di sini dipakai sebagai pengenal bentuk respon, bukan meminta audiens memahami persamaan diferensial orde 1. Yang penting audiens bisa mengenali: jika kurva naik tanpa melewati target, fokuskan analisa pada `t_r` dan `t_s` saja — tidak perlu memaksakan mencari puncak atau overshoot. Contoh dunia nyata: jika Anda menuang air panas ke gelas, suhu gelas naik bertahap mendekati suhu air tanpa pernah "melewati" — itu perilaku orde 1 secara kasar.

**Informasi Tambahan (Tidak Ditampilkan):**
Orde 1 = "kurva naik halus tanpa drama." Bayangkan Anda mengisi balon dengan pompa pelan — balon mengembang bertahap sampai penuh, tidak ada "meledak sesaat lalu kempes" (itu overshoot). Contoh sistem orde 1 di kehidupan sehari-hari: (1) Memanaskan air di kompor (suhu naik pelan mendekati suhu api), (2) Mengisi tangki air (level naik sampai penuh tanpa gelombang), (3) Charge baterai HP (persentase naik halus 0% → 100%). Kenapa tidak overshoot? Karena sistem ini punya "inersia" yang membuat mereka tidak bisa "melompat melewati target" — seperti mobil yang ngerem pelan, pasti berhenti sebelum garis, tidak pernah lewat lalu mundur. **Tips identifikasi:** Jika kurva **TIDAK pernah melewati garis y_ss**, itu orde 1 (atau orde 2 overdamped, tapi untuk sekarang anggap orde 1). Jangan buang waktu cari t_p atau %OS — tulis "N/A (no overshoot)" dan lanjut ke metrik lain.

---

## Slide 15 — Respon Sistem Orde 2 (Konseptual)

**Teks Slide (ditampilkan):**
- Ciri umum respon **orde 2** (sering ditemui di sistem mekanik dan elektrik):
  - bisa ada **overshoot** (output melewati nilai akhir),
  - bisa **berosilasi** sebelum akhirnya stabil,
  - bisa lebih cepat daripada orde 1, tetapi lebih sensitif terhadap desain.
- Analogi populer: sistem massa–pegas–peredam — massa bergerak, melewati titik seimbang, bergetar, lalu berhenti.

**Apa yang Anda Lihat di Grafik (ditampilkan):**
- Ada puncak (`y_peak`) yang melewati `y_ss`.
- Mungkin ada beberapa gelombang (osilasi) yang makin mengecil.
- Semua 5 metrik (`t_r`, `t_p`, `%OS`, `t_s`, `e_ss`) biasanya relevan.

**Placeholder gambar/diagram (ditampilkan):**
- Kurva orde 2 underdamped: melewati `y_ss`, berosilasi mereda, akhirnya stabil.

**Penekanan Konseptual (ditampilkan):**
- Pada respon orde 2, semua metrik transien (`t_p`, `%OS`) menjadi relevan karena ada "gejolak" sebelum stabil.

**Catatan Penting (tidak ditampilkan di slide)**
Tidak semua orde 2 pasti overshoot — ada yang "overdamped" (naik pelan, mirip orde 1). Namun pada tahap ini, yang penting Anda dan audiens bisa membedakan: "kurva melewati target" vs "kurva tidak melewati target". Analogi massa-pegas: bayangkan Anda menekan pegas lalu melepaskannya — benda bergerak melewati titik seimbang (overshoot), berbalik (undershoot), bergetar makin kecil, lalu berhenti. Peredam menentukan seberapa cepat getaran mereda. Ini membantu audiens "merasakan" kenapa overshoot dan osilasi terjadi.

**Informasi Tambahan (Tidak Ditampilkan):**
Orde 2 = "kurva dengan drama (overshoot & osilasi)." Bayangkan Anda loncat di trampolin: Anda naik (melewati posisi datar trampolin = overshoot), turun (undershoot), naik lagi (lebih rendah), turun lagi, begitu seterusnya sampai akhirnya diam (settling). Sistem orde 2 punya "momentum" yang membuat mereka melewati target, lalu balik, bergetar, baru tenang. Contoh di kehidupan nyata: (1) Mobil dengan shockbreaker jelek → melewati lubang, body mobil naik-turun beberapa kali (osilasi), (2) Ayunan playground → Anda dorong, dia swing melewati titik tengah, balik, swing lagi, pelan-pelan berhenti, (3) Timbangan jadul dengan jarum → Anda taruh beban, jarum loncat melewati angka, balik, goyang-goyang, baru diam. **Poin kunci:** Jika kurva **MELEWATI garis y_ss** (walau sebentar), itu kemungkinan besar orde 2. Semua metrik relevan — jangan skip t_p atau %OS seperti di orde 1. Tips: Hitung semua 5 metrik, lalu baru analisis "mana yang bagus/buruk."

---

## Slide 16 — Cara Mengenali Orde dari Bentuk Kurva

**Teks Slide (ditampilkan):**
- Petunjuk cepat dari bentuk kurva:
  - **Monoton (tanpa melewati `y_ss`)** → kemungkinan besar orde 1 atau orde 2 overdamped.
    - Fokus analisa: `t_r`, `t_s`, `e_ss`.
  - **Melewati `y_ss` + osilasi mereda** → kemungkinan besar orde 2 underdamped.
    - Fokus analisa: semua metrik (`t_r`, `t_p`, `%OS`, `t_s`, `e_ss`).
- Mengapa perlu dikenali:
  - membantu Anda **memilih metrik yang tepat** untuk dibahas,
  - membantu Anda **menjelaskan** mengapa kurva bentuknya seperti itu.

**Mekanisme (cara membaca) (ditampilkan):**
1. Lihat: apakah ada puncak yang **melewati** nilai akhir?
2. Lihat: apakah ada **osilasi** (gelombang naik-turun)?
3. Jika ya → orde 2 underdamped → analisa lengkap (semua metrik).
4. Jika tidak → orde 1 / orde 2 overdamped → fokus pada `t_r`, `t_s`, `e_ss`.

**Placeholder gambar/diagram (ditampilkan):**
- Dua kurva berdampingan: (kiri) monoton, (kanan) overshoot + osilasi.

**Penekanan Konseptual (ditampilkan):**
- Bentuk kurva adalah petunjuk cepat tentang karakter sistem, bahkan tanpa perlu matematika lanjut.

**Catatan Penting (tidak ditampilkan di slide)**
Tips presentasi: saat menjelaskan, hindari langsung menyebut "orde 1" atau "orde 2" — audiens mungkin belum familiar. Mulai dengan deskripsi visual: "kurva tipe A naik halus tanpa melewati target" vs "kurva tipe B melewati target lalu bergetar sebelum stabil". Setelah audiens mengangguk, barulah sebut: "tipe A sering diasosiasikan dengan orde 1, tipe B dengan orde 2". Pendekatan ini membuat konsep "orde" terasa alami, bukan sekadar label asing.

**Informasi Tambahan (Tidak Ditampilkan):**
"Orde" itu label untuk kategori bentuk kurva — seperti "manga" vs "komik barat" (kategori komik berdasarkan gaya gambar). Untuk Mahasiswa, Anda tidak perlu tahu matematika di balik orde — cukup bisa **mengenali visual**: (1) Kurva halus tanpa lewat target = orde 1, (2) Kurva lewat target + goyang = orde 2. Decision tree sederhana: **Apakah kurva melewati y_ss?** → YA = orde 2 (hitung semua metrik), TIDAK = orde 1 (skip t_p & %OS). Analogi: Anda tidak perlu tahu sejarah sepakbola untuk tahu "ini gol" vs "ini offside" — cukup lihat visualnya (bola masuk gawang = gol). Sama dengan kurva: cukup lihat visualnya (lewat garis = orde 2). Kesalahan umum mahasiswa: terlalu fokus hafal definisi "orde 1 = satu pole di denominator transfer function" (itu materi Pert. 6 nanti). Untuk sekarang, fokus pada **visual recognition** saja.

---

## Slide 17 — Format Interpretasi Plot: 4 Kalimat yang Konsisten

**Teks Slide (ditampilkan):**
- Setiap kali Anda diminta menjelaskan satu plot step response, gunakan format ini:

| No | Metrik | Contoh kalimat |
|----|--------|---------------|
| 1 | Rise time (`t_r`) | "Rise time sekitar 0.5 detik — sistem merespons **cukup cepat**." |
| 2 | Overshoot (`%OS`, `t_p`) | "Overshoot sekitar 15% pada t_p ≈ 0.8 detik — **ada lonjakan** tapi tidak ekstrem." |
| 3 | Settling time (`t_s`) | "Settling time sekitar 2 detik (±2%) — sistem **cukup cepat tenang**." |
| 4 | Steady-state error (`e_ss`) | "Output stabil di ≈ 0.98, target 1.0, e_ss ≈ 0.02 — **akurasi cukup baik**." |

- Jika tidak ada overshoot, kalimat ke-2 menjadi: "Tidak ada overshoot — respon **monoton dan halus**."

**Placeholder gambar/diagram (ditampilkan):**
- Satu plot step response di samping tabel 4 kalimat (menunjukkan keterkaitan kurva ↔ interpretasi).

**Penekanan Konseptual (ditampilkan):**
- Format ini membuat jawaban Anda konsisten, mudah dinilai, dan terlihat profesional.

**Catatan Penting (tidak ditampilkan di slide)**
Perbandingan contoh buruk vs baik agar Anda tahu standar yang diharapkan:
- **Buruk:** "Kurva terlihat bagus dan cepat stabil." → tidak ada metrik, tidak terukur, tidak bisa diverifikasi.
- **Baik:** "Rise time ≈ 0.5s (cepat), overshoot ≈ 15% (cukup terkendali), settling ≈ 2s (wajar), e_ss ≈ 0.02 (akurat)." → setiap klaim didukung angka/pengamatan dari kurva.
Format 4 kalimat ini juga berguna saat Anda mengerjakan PR dan saat presentasi. Jika Anda konsisten memakainya, audiens akan lebih mudah mengikuti dan dosen lebih mudah menilai.

**Informasi Tambahan (Tidak Ditampilkan):**
Format 4 kalimat ini seperti "template essay" yang Anda pelajari di bahasa Indonesia: pendahuluan, isi paragraf 1, isi paragraf 2, kesimpulan. Setiap paragraf punya peran jelas. Di sini juga sama: kalimat 1 = kecepatan, kalimat 2 = overshoot, kalimat 3 = settling, kalimat 4 = akurasi. **Mengapa format ini penting?** Karena dosen/penguji bisa langsung scan jawaban Anda: "Oh, dia bahas semua metrik, terstruktur, enak dibaca." Bandingkan dengan jawaban acak: "Kurvanya bagus, cepat, ada overshoot dikit, lumayan akurat." → dosen bingung mau kasih nilai berapa. Tips untuk Mahasiswa: **Buat template 4 kalimat di MS Word, lalu tinggal isi angka dari kurva yang berbeda.** Contoh template:
```
1. Rise time sekitar [angka] detik — sistem merespons [cepat/sedang/lambat].
2. Overshoot sekitar [angka]% pada t_p ≈ [angka] detik — [lonjakan besar/sedang/kecil].
3. Settling time sekitar [angka] detik (±2%) — sistem [cepat/lambat] tenang.
4. Output stabil di ≈ [angka], target [angka], e_ss ≈ [angka] — akurasi [bagus/cukup/buruk].
```
Copy-paste template ini untuk setiap kurva di PR, tinggal ganti angka → Anda sudah dapat nilai bagus untuk interpretasi!

---

## Slide 18 — Ringkasan Pertemuan 5

**Teks Slide (ditampilkan):**
- Anda sekarang memiliki **prosedur membaca step response** yang konsisten:
  - Mulai dari `y_ss` → cari metrik lain secara berurutan.
- **5 metrik utama** yang bisa Anda tentukan dari kurva:
  - `t_r`, `t_p`, `%OS`, `t_s`, `e_ss`.
- Anda bisa **mengenali karakter sistem** dari bentuk kurva:
  - monoton (orde 1) vs overshoot/osilasi (orde 2).
- Anda memiliki **format 4 kalimat** untuk menuliskan interpretasi secara rapi.

**Placeholder gambar/diagram (ditampilkan):**
- Satu kurva step response beranotasi lengkap (sebagai "peta" ringkasan visual).

**Penekanan Konseptual (ditampilkan):**
- Anda sekarang punya bahasa dan prosedur untuk menilai kualitas sistem langsung dari kurva — tanpa perlu matematika berat.

**Catatan Penting (tidak ditampilkan di slide)**
Kalimat penutup yang bisa dipakai saat presentasi: "Sebelum pertemuan ini, Anda mungkin hanya bisa bilang 'kurva ini bagus' atau 'kurva ini jelek'. Sekarang Anda bisa bilang *apa* yang bagus atau jelek, *di mana* terlihat di kurva, dan *seberapa* besar nilainya." Ini menunjukkan progresi pemahaman yang konkret dari Pert. 4 ke Pert. 5.

**Informasi Tambahan (Tidak Ditampilkan):**
Ringkasan ini adalah "checkpoint" — cek apakah Anda sudah bisa semua skill berikut: (1) Baca y_ss dari kurva? ✓ (2) Hitung e_ss? ✓ (3) Cari puncak & hitung %OS? ✓ (4) Tandai 10%-90% & hitung t_r? ✓ (5) Tentukan t_s dengan pita ±2%? ✓ (6) Bedakan orde 1 vs orde 2? ✓ (7) Tulis interpretasi 4 kalimat? ✓ Jika ada yang belum centang, **review slide yang relevan sebelum PR.** Skill ini seperti "basic literacy" di sistem kendali — seperti Anda harus bisa baca-tulis sebelum belajar sastra. Tanpa skill membaca kurva, pertemuan berikutnya (model, transfer function, controller) akan terasa asing. Investasi waktu Anda sekarang (latihan 5-10 kurva sampai lancar) akan menghemat puluhan jam kebingungan nanti. **Challenge (Tidak Ditampilkan):** Cari 3 kurva step response di Google Images (cari: "step response graph"), lalu latihan pakai checklist 5 langkah → tulis interpretasi 4 kalimat. Jika Anda bisa kerjakan 3 kurva dalam 30 menit tanpa lihat catatan, Anda sudah siap untuk PR dan ujian!

---

## Slide 19 — Mengapa Kita Perlu Model Matematis?

**Teks Slide (ditampilkan):**
- Anda sudah bisa **membaca** kurva dan menilai performa → ini keterampilan observasi.
- Pertanyaan berikutnya: bagaimana **memprediksi** bentuk kurva sebelum sistem dibangun?
- Pertemuan 6 memperkenalkan:
  - **model input–output** yang lebih formal,
  - **fungsi alih (transfer function)** sebagai alat analisa dan prediksi.
- Tujuan model: menghubungkan "bentuk kurva" dengan "karakter sistem" secara matematis, sehingga Anda bisa membandingkan dan mendesain tanpa harus selalu melakukan eksperimen fisik.

**Penekanan Konseptual (ditampilkan):**
- Model membantu Anda memprediksi dan membandingkan respon secara sistematis — dari "membaca" menjadi "merancang".

**Catatan Penting (tidak ditampilkan di slide)**
Beberapa audiens mungkin merasa cemas mendengar "model matematis". Tekankan bahwa tujuannya sama: memahami dan menilai kualitas kurva. Model hanya alat yang lebih rapi daripada harus selalu menjalankan simulasi. Di Pert. 6, fokusnya adalah memahami *peran* model (untuk apa dan bagaimana hubungannya ke kurva), bukan langsung menghitung atau menurunkan rumus.

**Informasi Tambahan (Tidak Ditampilkan):**
Bayangkan Anda seorang arsitek. Pertemuan 5 = Anda belajar "baca blueprint rumah yang sudah jadi" (membaca kurva eksisting). Pertemuan 6 = Anda belajar "bikin blueprint sebelum rumah dibangun" (prediksi kurva dari model). Kenapa perlu prediksi? Karena di dunia nyata, Anda tidak bisa "coba-coba bangun sistem fisik, lihat kurvanya, kalau jelek hapus dan bangun lagi" — itu buang waktu dan uang. Lebih baik: bikin model matematis → simulasi di komputer → lihat kurva prediksi → perbaiki model → baru bangun sistem fisik. Model itu seperti "prototype virtual" — murah, cepat, bisa diubah-ubah tanpa rugi. **Jangan takut dengan kata "model matematis"** — untuk Pert. 6, Anda tidak perlu jadi ahli matematika. Yang Anda perlu tahu: "model itu representasi sistem dalam bentuk rumus sederhana, dan dari rumus itu kita bisa tahu bentuk kurva tanpa perlu eksperimen." Analogi: resep masakan adalah "model" dari masakan — dari resep, Anda bisa prediksi rasanya tanpa perlu masak dulu. Sama konsepnya!
