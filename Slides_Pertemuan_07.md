# Analisa dan Desain Sistem Kendali (S1 Teknik Elektro)
# Pertemuan 7 — Pemilihan Controller & Verifikasi Hasil

---

## Slide 1 — Pengantar & Tujuan Pertemuan 7

**Teks Slide (ditampilkan):**
- Setelah pertemuan ini, Anda akan mampu:
  - memahami **jenis-jenis pengendali** (on-off, P, PI, PD, PID) secara konseptual,
  - memilih **jenis controller** yang sesuai berdasarkan kebutuhan sistem,
  - menentukan **parameter controller** secara sederhana (trial-and-error),
  - **verifikasi** hasil rancangan lewat simulasi step response,
  - memahami **iterasi** saat hasil tidak memenuhi spesifikasi.

**Placeholder gambar/diagram (ditampilkan):**
- Diagram alur: "G_plant (Pert. 6)" → "Pilih Controller (Pert. 7)" → "Simulasi & Verifikasi" → "Hasil memenuhi spesifikasi"

**Penekanan Konseptual (ditampilkan):**
- Pertemuan ini melanjutkan **prosedur perancangan** dari Pert. 6: langkah 3-5 (controller, simulasi, verifikasi).

**Catatan Penting (tidak ditampilkan di slide)**
Transisi dari Pert. 6: "Pada Pertemuan 6, kita sudah memilih konfigurasi sistem dan menentukan G_plant(s). Sekarang pertanyaan berikutnya: bagaimana menambahkan controller agar step response memenuhi spesifikasi yang kita inginkan? Misalnya, 'saya ingin overshoot < 10% dan steady-state error < 5%'. Itulah fokus Pertemuan 7." Transisi ini membuat audiens paham bahwa Pert. 7 adalah kelanjutan alami, bukan topik terpisah.

---

## Slide 2 — Recap: Prosedur Perancangan (5 Langkah)

**Teks Slide (ditampilkan):**
- **Prosedur perancangan sistem kendali** (dari Pert. 6):
  1. Pilih konfigurasi sistem (direct, single-loop, cascade).
  2. Tentukan fungsi alih plant `G_plant(s)`.
  3. **Pilih jenis controller** dan tentukan `G_controller(s)`. ← **Pert. 7 fokus di sini**
  4. **Simulasi step response** dari sistem closed-loop.
  5. **Cek spesifikasi** (rise time, overshoot, settling, e_ss). Jika tidak memenuhi → iterasi.

**Placeholder gambar/diagram (ditampilkan):**
- Flowchart 5 langkah (sama seperti Pert. 6), dengan langkah 3-5 di-highlight.

**Penekanan Konseptual (ditampilkan):**
- Pert. 6 bahas langkah 1-2, Pert. 7 bahas **langkah 3-5** (controller + verifikasi).

**Catatan Penting (tidak ditampilkan di slide)**
Pastikan audiens ingat flowchart 5 langkah ini — ini "peta jalan" yang akan dipakai terus. Jika audiens lupa, recap singkat: "Langkah 1-2 sudah selesai di Pert. 6 — kita punya konfigurasi dan G_plant. Sekarang kita masuk langkah 3: desain controller. Lalu langkah 4: simulasi. Langkah 5: cek apakah memenuhi spesifikasi. Jika tidak, kembali ke langkah 3 (iterasi)." Flowchart visual sangat membantu di sini.

---

## Slide 3 — Langkah 3: Pemilihan Jenis Pengendali (Konseptual)

**Teks Slide (ditampilkan):**
- **Jenis-jenis pengendali** yang umum dipakai:
  - **On-off:** Sederhana, cocok untuk toleransi besar.
  - **Proporsional (P):** Aksi sebanding dengan error, cepat tapi sering ada steady-state error.
  - **Proporsional-Integral (PI):** Menghilangkan e_ss, tapi bisa lambat atau overshoot.
  - **Proporsional-Derivative (PD):** Meredam overshoot, tapi sensitif terhadap noise.
  - **PID:** Kombinasi P+I+D, paling fleksibel, tapi perlu tuning hati-hati.

**Cara Memilih (ditampilkan):**
- Pilih berdasarkan **kebutuhan**:
  - Butuh akurasi tinggi (e_ss ≈ 0)? → PI atau PID.
  - Butuh respon cepat tanpa overshoot besar? → PD atau PID.
  - Toleransi besar, kesederhanaan penting? → On-off atau P.

**Penekanan Konseptual (ditampilkan):**
- Tidak ada controller "terbaik" untuk semua kasus — pilih sesuai trade-off kebutuhan vs kompleksitas.

**Catatan Penting (tidak ditampilkan di slide)**
Pada Pert. 7, mahasiswa cukup tahu "kapan pakai yang mana" secara konseptual. Mereka TIDAK diminta menurunkan rumus P/PI/PD/PID — itu akan dibahas detail di Pert. 13-15. Fokus sekarang: "jika saya butuh e_ss = 0, saya pakai PI. Jika saya butuh kurangi overshoot, saya pakai PD." Keputusan pemilihan ini seperti memilih alat dari toolbox — Anda tidak perlu tahu cara membuat palu untuk bisa memakainya.

---

## Slide 4 — Tabel Perbandingan Controller: Kapan Pakai yang Mana?

**Teks Slide (ditampilkan):**
- **Tabel perbandingan** untuk memudahkan pemilihan:

| Controller | Kelebihan Utama | Kekurangan Utama | Cocok Untuk |
|------------|-----------------|------------------|-------------|
| **On-off** | Sangat sederhana, murah | Osilasi di sekitar target | Toleransi besar (termostat) |
| **P** | Cepat, mudah tuning | Ada e_ss | Respon cepat, toleransi e_ss |
| **PI** | Hilangkan e_ss | Bisa lambat/overshoot | Akurasi tinggi (e_ss ≈ 0) |
| **PD** | Kurangi overshoot | Sensitif noise, ada e_ss | Plant cepat, perlu stabilitas |
| **PID** | Fleksibel, lengkap | Perlu tuning 3 parameter | Kebutuhan kompleks |

**Placeholder gambar/diagram (ditampilkan):**
- Diagram decision tree sederhana: "Butuh e_ss ≈ 0?" → Ya: PI/PID, Tidak: P/PD. "Butuh kurangi overshoot?" → Ya: PD/PID, Tidak: P/PI.

**Penekanan Konseptual (ditampilkan):**
- Gunakan tabel ini sebagai **panduan awal** — keputusan akhir tetap berdasarkan simulasi dan verifikasi.

**Catatan Penting (tidak ditampilkan di slide)**
Tabel ini untuk memudahkan audiens mengingat karakteristik tiap controller. Tapi ingatkan bahwa ini **panduan**, bukan aturan kaku. Di praktik, engineer sering mulai dengan controller sederhana (P atau PI) lalu upgrade ke PID jika perlu. Jangan langsung pakai PID di awal kalau belum tahu apakah P/PI sudah cukup — ini prinsip "start simple, add complexity only when needed."

---

## Slide 5 — Jenis Pengendali: On-Off (Sekilas)

**Teks Slide (ditampilkan):**
- **On-off controller:** Aksi hanya dua kondisi — nyala penuh atau mati penuh.
- **Aturan:**
  - Jika error > ambang atas → aksi ON (penuh).
  - Jika error < ambang bawah → aksi OFF.
- **Kelebihan:** Sangat sederhana, murah.
- **Kekurangan:** Output cenderung osilasi di sekitar target (tidak halus).

**Contoh Nyata (ditampilkan):**
- Termostat ruangan: pemanas nyala/mati berdasarkan suhu < 22°C atau > 24°C.

**Penekanan Konseptual (ditampilkan):**
- On-off cocok untuk aplikasi dengan **toleransi besar** — detail akan dibahas di Pert. 9-10.

**Catatan Penting (tidak ditampilkan di slide)**
Ini hanya pengenalan singkat on-off — Pert. 9-10 akan bahas lebih detail. Yang penting audiens tahu: "on-off itu sederhana tapi hasilnya kasar (osilasi)." Jika aplikasi butuh presisi tinggi, on-off tidak cocok. Tapi jika toleransi besar dan butuh kesederhanaan (misalnya pemanas air rumah), on-off sangat efektif.

---

## Slide 6 — Jenis Pengendali: Proporsional (P)

**Teks Slide (ditampilkan):**
- **Proporsional (P) controller:** Aksi sebanding dengan error.
  - **G_c(s) = K_p**
  - `K_p` = konstanta proporsional (gain)

**Cara Kerja (ditampilkan):**
- Error besar → aksi besar.
- Error kecil → aksi kecil.
- Error = 0 → aksi = 0 (ini sebabnya sering ada e_ss).

**Kelebihan (ditampilkan):**
- Sederhana, cepat merespon.

**Kekurangan (ditampilkan):**
- Sering ada **steady-state error** (e_ss ≠ 0) karena saat error kecil, aksi juga kecil.

**Penekanan Konseptual (ditampilkan):**
- P controller: cepat tapi **tidak akurat** (ada e_ss).

**Catatan Penting (tidak ditampilkan di slide)**
Analogi P controller: seperti mengemudi mobil — Anda lihat jarak ke garis (error), lalu putar setir sebanding dengan jarak itu. Jarak besar → putar banyak. Jarak kecil → putar sedikit. Tapi saat jarak sudah kecil, putaran setir juga kecil, jadi mobil tidak pernah benar-benar tepat di garis — selalu ada sedikit offset (steady-state error). Ini kenapa P controller sering punya e_ss.

---

## Slide 7 — Jenis Pengendali: Integral (I) & Proporsional-Integral (PI)

**Teks Slide (ditampilkan):**
- **Integral (I):** Aksi bergantung pada **akumulasi** error sepanjang waktu.
  - **G_c(s) = K_i / s**

- **Proporsional-Integral (PI):** Kombinasi P + I.
  - **G_c(s) = K_p + K_i/s**

**Cara Kerja I (ditampilkan):**
- Selama ada error (walau kecil), akumulasi terus bertambah → aksi terus naik sampai error = 0.

**Kelebihan PI (ditampilkan):**
- **Menghilangkan e_ss** (karena integral terus "dorong" sampai error = 0).

**Kekurangan PI (ditampilkan):**
- Bisa **lambat** atau **overshoot** jika K_i terlalu besar.

**Penekanan Konseptual (ditampilkan):**
- PI controller: **akurat** (e_ss ≈ 0) tapi perlu tuning K_p dan K_i agar tidak lambat/overshoot.

**Catatan Penting (tidak ditampilkan di slide)**
Analogi integral: seperti mengisi tangki air dengan keran. Anda ingin level air tepat 1 meter. Jika Anda hanya pakai proporsional, keran akan hampir tertutup saat mendekati 1 meter, dan air berhenti sedikit di bawah 1 meter (e_ss). Tapi jika Anda pakai integral, selama level masih < 1 meter (ada error), keran tetap terbuka sedikit — walau pelan, air akan terus naik sampai tepat 1 meter. Itulah kenapa PI bisa hilangkan e_ss.

---

## Slide 8 — Jenis Pengendali: Derivative (D) & Proporsional-Derivative (PD)

**Teks Slide (ditampilkan):**
- **Derivative (D):** Aksi bergantung pada **laju perubahan** error (seberapa cepat error berubah).
  - **G_c(s) = K_d · s**

- **Proporsional-Derivative (PD):** Kombinasi P + D.
  - **G_c(s) = K_p + K_d · s**

**Cara Kerja D (ditampilkan):**
- Jika error berubah cepat (output naik terlalu cepat menuju overshoot) → D memberi aksi "rem" untuk meredam.

**Kelebihan PD (ditampilkan):**
- **Mengurangi overshoot** dan **mempercepat settling** (lebih stabil).

**Kekurangan PD (ditampilkan):**
- **Sensitif terhadap noise** (perubahan error kecil/noise bisa dianggap "laju besar").
- **Tidak menghilangkan e_ss** (karena tidak ada komponen I).

**Penekanan Konseptual (ditampilkan):**
- PD controller: bagus untuk **kurangi overshoot**, tapi jarang dipakai sendiri (biasanya gabung jadi PID).

**Catatan Penting (tidak ditampilkan di slide)**
Analogi derivative: seperti rem mobil. Anda lihat mobil mendekati lampu merah (target). Jika kecepatan terlalu tinggi (error berubah cepat), Anda injak rem (derivative action) untuk cegah overshoot (lewat lampu merah). Tapi jika jalan bergelombang (noise), kecepatan sedikit naik-turun → Anda akan terus injak-lepas rem → tidak nyaman. Itulah kenapa D sensitif noise.

---

## Slide 9 — Jenis Pengendali: PID (Gabungan P+I+D)

**Teks Slide (ditampilkan):**
- **PID controller:** Kombinasi Proporsional + Integral + Derivative.
  - **G_c(s) = K_p + K_i/s + K_d·s**

**Cara Kerja (ditampilkan):**
- **P:** Respon cepat terhadap error.
- **I:** Hilangkan e_ss (akumulasi error).
- **D:** Redam overshoot (antisipasi perubahan cepat).

**Kelebihan (ditampilkan):**
- **Paling fleksibel** — bisa mencapai respon cepat, akurat, dan stabil.

**Kekurangan (ditampilkan):**
- **Perlu tuning** tiga parameter (K_p, K_i, K_d) — jika salah tuning, bisa buruk.

**Penekanan Konseptual (ditampilkan):**
- PID adalah controller "standar industri" — detail tuning akan dibahas di Pert. 13-15.

**Catatan Penting (tidak ditampilkan di slide)**
PID seperti "Swiss Army knife" — alat serba guna yang bisa diatur untuk berbagai kebutuhan. Tapi seperti pisau Swiss, jika Anda tidak tahu cara pakai tiap fiturnya, hasilnya tidak maksimal. Tuning PID (menentukan K_p, K_i, K_d yang tepat) adalah skill tersendiri — ada metode formal seperti Ziegler-Nichols (Pert. 15). Untuk Pert. 7, cukup tahu: "PID itu gabungan P+I+D, sangat powerful, tapi perlu tuning hati-hati."

---

## Slide 10 — Efek Parameter Controller terhadap Kurva Step Response

**Teks Slide (ditampilkan):**
- **Apa yang terjadi jika Anda ubah parameter?**

| Parameter | Dinaikkan → Efek terhadap Kurva |
|-----------|---------------------------------|
| **K_p** ↑ | Rise time ↓ (lebih cepat), Overshoot ↑, e_ss ↓ (tapi tidak hilang) |
| **K_i** ↑ | e_ss → 0 (hilang), tapi settling time ↑ (lebih lambat), bisa overshoot besar |
| **K_d** ↑ | Overshoot ↓ (lebih stabil), settling time ↓, tapi sensitif noise ↑ |

**Placeholder gambar/diagram (ditampilkan):**
- Tiga panel kurva: (1) efek K_p (low vs high), (2) efek K_i (0 vs moderate vs high), (3) efek K_d (0 vs moderate vs high).

**Penekanan Konseptual (ditampilkan):**
- Setiap parameter punya **trade-off** — tuning = mencari kombinasi yang seimbang.

**Catatan Penting (tidak ditampilkan di slide)**
Tabel ini sangat penting untuk trial-and-error. Jika audiens tahu "K_p besar → cepat tapi overshoot," mereka bisa putuskan: "kurva saya terlalu lambat, saya naikkan K_p sedikit. Oh, sekarang overshoot terlalu besar, saya tambahkan K_d untuk redam." Ini logika iterasi yang sistematis. Jangan berikan angka pasti (misal "K_p harus 5") — setiap plant beda. Yang penting audiens paham arah pengaruh parameter.

---

## Slide 11 — Langkah 4: Penentuan Parameter Pengendali (Sederhana)

**Teks Slide (ditampilkan):**
- **Cara menentukan parameter** controller (K_p, K_i, K_d):
  1. **Trial-and-error sederhana:** Mulai dari nilai kecil, naikkan bertahap, lihat efeknya di kurva.
  2. **Aturan praktis (rule of thumb):** Misalnya, mulai K_p = 1, lalu naikkan sampai kurva mulai overshoot.
  3. **Tuning formal (Ziegler-Nichols, dll.):** Akan dibahas di Pert. 14-15 — untuk Pert. 7, kita pakai cara sederhana.

**Prosedur Trial-and-Error untuk P Controller (ditampilkan):**
1. Set K_p = 1 (nilai awal kecil).
2. Simulasi step response.
3. Cek: rise time cukup cepat? Overshoot terlalu besar?
4. Jika terlalu lambat → naikkan K_p.
5. Jika overshoot terlalu besar → turunkan K_p atau tambahkan komponen D.

**Penekanan Konseptual (ditampilkan):**
- Tuning sederhana = iterasi coba-coba — tuning formal (Pert. 14-15) lebih sistematis.

**Catatan Penting (tidak ditampilkan di slide)**
Trial-and-error bukan metode "buruk" — bahkan engineer berpengalaman sering mulai dengan coba-coba untuk dapat "feel" sistem dulu, baru pakai metode formal untuk fine-tuning. Yang penting adalah **prosedur yang konsisten**: ubah satu parameter, lihat efeknya, catat, lalu putuskan langkah berikutnya. Jangan ubah banyak parameter sekaligus — Anda tidak akan tahu parameter mana yang punya efek apa.

---

## Slide 12 — Contoh: Desain P Controller untuk Plant Orde 1

**Teks Slide (ditampilkan):**
- **Plant:** `G_plant(s) = 1 / (s + 1)`
- **Controller:** P controller, `G_c(s) = K_p`
- **Tujuan:** Coba K_p = 1, 5, 10 → lihat efek terhadap step response.

**Prosedur MATLAB (ditampilkan):**
```matlab
% Plant
Gp = tf([1], [1, 1]);

% Coba K_p = 1
Gc1 = 1;
sys1 = feedback(Gc1 * Gp, 1);  % Closed-loop
step(sys1); hold on;

% Coba K_p = 5
Gc2 = 5;
sys2 = feedback(Gc2 * Gp, 1);
step(sys2);

% Coba K_p = 10
Gc3 = 10;
sys3 = feedback(Gc3 * Gp, 1);
step(sys3);
legend('K_p=1', 'K_p=5', 'K_p=10');
```

**Placeholder gambar/diagram (ditampilkan):**
- Plot tiga kurva step response dengan K_p berbeda — tunjukkan bahwa K_p besar → rise time kecil (cepat), tapi settling bisa lebih cepat juga.

**Penekanan Konseptual (ditampilkan):**
- Dari contoh ini, Anda lihat **parameter → kurva → metrik** — ini inti iterasi desain.

**Catatan Penting (tidak ditampilkan di slide)**
Perintah `feedback(Gc*Gp, 1)` di MATLAB membuat closed-loop transfer function secara otomatis. Angka `1` di parameter kedua artinya "negative feedback" (yang umum dipakai). Jika audiens bertanya "kenapa pakai feedback()?" — jawab: "karena kita desain closed-loop, bukan open-loop. MATLAB perlu tahu struktur loop-nya." Contoh ini melatih mahasiswa melihat: "saya ubah K_p dari 1 ke 10, rise time berkurang (cepat), tapi overshoot mungkin naik sedikit (trade-off)."

---

## Slide 13 — Analisis Hasil: Apa yang Kita Pelajari dari Perbandingan K_p?

**Teks Slide (ditampilkan):**
- Dari simulasi K_p = 1, 5, 10 (Slide 12), kita amati:

| K_p | Rise Time | Overshoot | Settling Time | e_ss |
|-----|-----------|-----------|---------------|------|
| 1   | Lambat    | Kecil     | Sedang        | ~50% |
| 5   | Cepat     | Sedang    | Cepat         | ~17% |
| 10  | Sangat cepat | Lebih besar | Sangat cepat | ~9% |

**Kesimpulan (ditampilkan):**
- K_p besar → **respon cepat**, tapi **overshoot naik** dan **e_ss masih ada** (walau berkurang).
- Trade-off: kecepatan vs stabilitas.
- Untuk hilangkan e_ss → perlu tambahkan **komponen I** (ganti ke PI).

**Penekanan Konseptual (ditampilkan):**
- Analisis seperti ini membantu Anda **memahami sistem** dan membuat **keputusan tuning** yang lebih baik.

**Catatan Penting (tidak ditampilkan di slide)**
Slide ini melatih audiens untuk tidak hanya "lihat kurva bagus/tidak," tapi **analisis kuantitatif**: "metrik apa yang berubah? Arahnya sesuai teori (Slide 10)? Apakah trade-off ini bisa diterima?" Ini skill penting untuk laporan PR — jangan hanya screenshot kurva, tapi buat tabel dan analisis seperti ini.

---

## Slide 14 — Langkah 5: Pemeriksaan Hasil Rancangan (Verifikasi)

**Teks Slide (ditampilkan):**
- Setelah simulasi closed-loop step response, **cek metrik** berikut:
  1. **Rise time (t_r):** Apakah cukup cepat?
  2. **Overshoot (%OS):** Apakah dalam batas yang bisa diterima?
  3. **Settling time (t_s):** Apakah sistem cepat stabil?
  4. **Steady-state error (e_ss):** Apakah akurasi memenuhi spesifikasi?

**Cara Membaca Metrik (ditampilkan):**
- Gunakan **checklist dari Pert. 5** — urutan: (1) tentukan r, (2) baca y_ss → e_ss, (3) cari puncak → t_p & %OS, (4) tandai 10%-90% → t_r, (5) pita ±2% → t_s.

**Penekanan Konseptual (ditampilkan):**
- Verifikasi = bandingkan hasil simulasi dengan **spesifikasi yang diminta** — bukan sekadar "lihat kurva bagus atau tidak".

**Catatan Penting (tidak ditampilkan di slide)**
Recall Pertemuan 5: checklist 5 langkah membaca step response. Ini mengikat materi — mahasiswa pakai skill Pert. 5 untuk verifikasi desain Pert. 7. Jika hasil simulasi tidak memenuhi spesifikasi, jangan langsung menyerah. Coba analisis: metrik mana yang tidak memenuhi? Jika overshoot terlalu besar → pertimbangkan tambah D atau kurangi K_p. Jika e_ss terlalu besar → pertimbangkan tambah I. Ini proses iteratif.

---

## Slide 15 — Troubleshooting: Masalah Umum & Solusinya

**Teks Slide (ditampilkan):**
- **Masalah umum** saat verifikasi dan cara mengatasinya:

| Masalah | Kemungkinan Penyebab | Solusi |
|---------|----------------------|--------|
| **Rise time terlalu lambat** | K_p terlalu kecil | Naikkan K_p |
| **Overshoot terlalu besar** | K_p terlalu besar, tidak ada D | Turunkan K_p atau tambahkan K_d |
| **e_ss terlalu besar** | Tidak ada komponen I | Ganti ke PI atau PID |
| **Kurva osilasi terus (tidak settling)** | K_i atau K_d terlalu besar | Turunkan K_i atau K_d |
| **Kurva terlalu lambat walau K_p besar** | Plant memang lambat | Pertimbangkan ubah konfigurasi atau plant |

**Penekanan Konseptual (ditampilkan):**
- Gunakan tabel ini sebagai **panduan troubleshooting** — debugging sistematis, bukan coba-coba acak.

**Catatan Penting (tidak ditampilkan di slide)**
Tabel troubleshooting ini sangat membantu mahasiswa yang "stuck" — mereka tahu "saya punya masalah X, saya coba solusi Y." Ini juga melatih debugging skill: identifikasi masalah → hipotesis penyebab → test solusi → verifikasi. Ingatkan bahwa troubleshooting bukan kegagalan — ini bagian normal dari engineering.

---

## Slide 16 — Kriteria Evaluasi: Apakah Desain "Cukup Baik"?

**Teks Slide (ditampilkan):**
- **Tidak ada desain "sempurna"** — selalu ada trade-off.
- Kriteria evaluasi:
  - **Memenuhi spesifikasi?** (rise time, overshoot, settling, e_ss dalam batas yang diminta)
  - **Trade-off masuk akal?** (cepat vs overshoot, akurat vs kompleksitas)
  - **Robust?** (tetap baik walau ada variasi parameter plant atau gangguan kecil — ini topik lanjutan)

**Contoh Spesifikasi Realistis (ditampilkan):**
- Rise time < 2 detik
- Overshoot < 15%
- Settling time < 5 detik
- Steady-state error < 5%

**Penekanan Konseptual (ditampilkan):**
- Desain "cukup baik" = memenuhi spesifikasi dengan controller sesederhana mungkin.

**Catatan Penting (tidak ditampilkan di slide)**
Recall Pertemuan 4: trade-off cepat vs overshoot. Jika spesifikasi minta "rise time < 1s" DAN "overshoot < 5%", ini mungkin sulit dicapai dengan P controller saja — Anda perlu PID dan tuning hati-hati. Tapi jika spesifikasi lebih longgar ("rise time < 5s, overshoot < 20%"), mungkin P controller sederhana sudah cukup. Engineer yang baik tahu kapan "cukup baik" sudah memadai — tidak perlu over-engineer dengan PID kalau P sudah memenuhi kebutuhan.

---

## Slide 17 — Iterasi: Jika Hasil Tidak Memenuhi Spesifikasi

**Teks Slide (ditampilkan):**
- **Jika simulasi menunjukkan hasil tidak memenuhi spesifikasi**, Anda punya beberapa opsi:
  1. **Ubah parameter controller:** Naikkan/turunkan K_p, K_i, K_d.
  2. **Ubah jenis controller:** Misalnya, dari P ke PI (untuk hilangkan e_ss), atau dari PI ke PID (untuk kurangi overshoot).
  3. **Ubah konfigurasi sistem:** Pertimbangkan cascade jika single-loop tidak cukup (jarang perlu di tahap awal).

**Mekanisme Iterasi (ditampilkan):**
- Prosedur perancangan = **loop**, bukan linear:
  - Desain → Simulasi → Cek → Tidak memenuhi? → Kembali ke Desain (ubah parameter/controller) → Simulasi lagi.

**Penekanan Konseptual (ditampilkan):**
- Iterasi adalah **bagian normal** dari perancangan — jarang sekali desain pertama langsung sempurna.

**Catatan Penting (tidak ditampilkan di slide)**
Analogi iterasi: seperti menulis essay. Draft pertama jarang bagus — Anda revisi, tambahkan argumen, hapus yang tidak perlu, rapikan struktur, lalu baca lagi. Kalau masih kurang, revisi lagi. Proses ini normal dan produktif, bukan tanda kegagalan. Di sistem kendali, iterasi sama pentingnya. Bedanya: di essay Anda baca sendiri, di sistem kendali Anda "baca" lewat simulasi step response dan metrik performa.

---

## Slide 18 — Diagram Keputusan Iterasi: Apa yang Harus Dilakukan?

**Teks Slide (ditampilkan):**
- **Decision tree untuk iterasi** (panduan cepat):

```
START: Cek hasil simulasi
│
├─ Overshoot terlalu besar?
│  ├─ Ya → Turunkan K_p atau tambahkan/naikkan K_d → Simulasi lagi
│  └─ Tidak → Lanjut
│
├─ e_ss terlalu besar?
│  ├─ Ya → Tambahkan/naikkan K_i (ganti ke PI/PID) → Simulasi lagi
│  └─ Tidak → Lanjut
│
├─ Rise time terlalu lambat?
│  ├─ Ya → Naikkan K_p → Simulasi lagi
│  └─ Tidak → Lanjut
│
└─ Semua memenuhi? → SELESAI (desain diterima)
```

**Placeholder gambar/diagram (ditampilkan):**
- Flowchart decision tree versi visual dengan ikon untuk tiap kondisi.

**Penekanan Konseptual (ditampilkan):**
- Gunakan decision tree ini sebagai **panduan iterasi sistematis** — tidak perlu menebak.

**Catatan Penting (tidak ditampilkan di slide)**
Decision tree ini sangat praktis untuk mahasiswa yang bingung "harus ubah apa?" Ingatkan bahwa urutan pengecekan penting: prioritas biasanya (1) overshoot (stabilitas), (2) e_ss (akurasi), (3) kecepatan. Tapi jika spesifikasi user berbeda (misalnya kecepatan prioritas utama), urutan bisa diubah. Decision tree bukan aturan kaku — ini template yang bisa disesuaikan.

---

## Slide 19 — Contoh Lengkap: Plant Orde 2 + PI Controller

**Teks Slide (ditampilkan):**
- **Plant:** `G_plant(s) = 25 / (s² + 2s + 25)`  (orde 2, ζ = 0.2, overshoot tanpa controller)
- **Spesifikasi:**
  - Overshoot < 10%
  - Steady-state error < 5%
- **Controller:** PI, `G_c(s) = K_p + K_i/s`

**Prosedur (ditampilkan):**
1. Coba K_p = 1, K_i = 0.5 → simulasi → cek metrik.
2. Hasil: overshoot ≈ 20% (terlalu besar), e_ss ≈ 0 (bagus).
3. Iterasi: turunkan K_p ke 0.5, naikkan K_i ke 1 → simulasi lagi.
4. Hasil: overshoot ≈ 8% (memenuhi), e_ss ≈ 0 (memenuhi) → **desain diterima**.

**Placeholder gambar/diagram (ditampilkan):**
- Dua kurva: (1) iterasi pertama (overshoot 20%), (2) iterasi kedua (overshoot 8%).

**Penekanan Konseptual (ditampilkan):**
- Contoh ini menunjukkan **prosedur lengkap** dari awal sampai verifikasi — ini template untuk PR Anda.

**Catatan Penting (tidak ditampilkan di slide)**
Contoh ini sengaja menunjukkan iterasi — bukan langsung berhasil. Ini penting agar mahasiswa tahu: "iterasi itu normal." Jika di PR mahasiswa langsung berhasil di iterasi pertama, itu bagus (atau mereka beruntung). Tapi jika butuh 2-3 iterasi, itu juga wajar. Yang dinilai adalah **prosedur**: (1) apakah mereka cek metrik dengan benar? (2) apakah keputusan iterasi masuk akal? (3) apakah akhirnya memenuhi spesifikasi?

---

## Slide 20 — Ringkasan Pertemuan 7

**Teks Slide (ditampilkan):**
- **Apa yang sudah Anda pelajari:**
  - Jenis pengendali: on-off, P, PI, PD, PID — masing-masing punya kelebihan dan kekurangan.
  - Pemilihan controller berdasarkan **kebutuhan** (akurasi, kecepatan, overshoot).
  - Efek parameter (K_p, K_i, K_d) terhadap kurva step response.
  - Penentuan parameter dengan **trial-and-error sederhana** (tuning formal di Pert. 14-15).
  - Verifikasi hasil lewat simulasi step response → cek metrik (pakai checklist Pert. 5).
  - **Iterasi** jika hasil tidak memenuhi spesifikasi → ubah parameter/controller.

**Placeholder gambar/diagram (ditampilkan):**
- Diagram alur iterasi: Desain → Simulasi → Cek → Memenuhi? (Ya: selesai, Tidak: kembali ke Desain).

**Penekanan Konseptual (ditampilkan):**
- Perancangan sistem kendali = **proses iteratif** — dari model (Pert. 6) → desain controller (Pert. 7) → verifikasi.

**Catatan Penting (tidak ditampilkan di slide)**
Kalimat penutup yang mengikat: "Sekarang Anda punya toolbox lengkap untuk merancang sistem kendali sederhana: (1) model plant dari Pert. 6, (2) pilihan controller dari Pert. 7, (3) skill membaca kurva dari Pert. 5. Di Pertemuan 8 (UTS), Anda akan diuji kemampuan ini — interpretasi kurva, pilih konfigurasi/controller, dan jelaskan logika desain Anda. Setelah UTS, kita akan bahas detail tiap jenis controller (Pert. 9-15)."

---
