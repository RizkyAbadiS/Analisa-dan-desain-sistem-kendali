# Analisa dan Desain Sistem Kendali (S1 Teknik Elektro)
# Pertemuan 4 — Gangguan Sistem Kendali & Spesifikasi Performa (Preview MATLAB)

## Slide 1 — Pengantar Sistem Kendali & Gangguan

**Teks Slide (ditampilkan):**
- Setelah mempelajari konfigurasi loop (direct, single-loop, cascade), Anda perlu memahami mengapa sistem nyata sering "tidak ideal".
- Penyebab utamanya adalah **gangguan (disturbance)** dan **ketidakpastian**.
- Target pertemuan ini:
  - mengenali jenis gangguan,
  - melihat dampaknya pada output,
  - memahami spesifikasi performa waktu (rise time, overshoot, settling, dll.),
  - preview membaca respon lewat MATLAB.

**Placeholder gambar/diagram (ditampilkan):**
- Diagram blok: `r(t) → controller → plant → y(t)`
  Tambahkan `d(t)` masuk ke plant dan `n(t)` masuk ke sensor (noise).

**Penekanan Konseptual (ditampilkan):**
- Gangguan = alasan utama mengapa output menyimpang dari target dan mengapa performa perlu diukur.

**Catatan Penting (tidak ditampilkan di slide)**
Jika presentasi Anda hanya berisi definisi, audiens akan cepat lupa. Gunakan 1 diagram blok dan 1 contoh nyata di awal (motor/AC/power supply) untuk menunjukkan "gangguan itu nyata" dan langsung terasa pada output.

**Informasi Tambahan (Tidak Ditampilkan):**
Gangguan itu seperti "hambatan di jalan" saat Anda pergi ke kampus — target Anda adalah sampai tepat waktu, tapi ada macet (gangguan lingkungan), motor mogok (gangguan plant), atau salah jalan karena GPS error (gangguan sensor). Masing-masing gangguan membuat Anda terlambat (output meleset dari target). Di sistem kendali, konsepnya sama: sistem punya target (setpoint), tapi ada gangguan yang bikin output menyimpang. **Poin penting:** Gangguan TIDAK BISA dihilangkan 100% — yang bisa kita lakukan adalah **mendesain sistem agar tahan gangguan** (robust). Analogi: Anda tidak bisa hilangkan semua macet di jalan, tapi Anda bisa berangkat lebih pagi (antisipasi) atau pakai jalur alternatif (feedback correction). (Tidak Ditampilkan) yang baru belajar, fokus dulu pada **mengenali jenis gangguan dan dampaknya** — nanti di pertemuan lanjutan baru belajar cara mengatasi gangguan dengan desain controller.

---

## Slide 2 — Apa Itu Gangguan? (Definisi Sistematis)

**Teks Slide (ditampilkan):**
- **Gangguan (disturbance)** adalah pengaruh dari luar/ketidakpastian yang membuat **output** menjauh dari target.
- Gangguan bisa muncul pada:
  - plant/proses (misalnya beban berubah),
  - lingkungan (misalnya suhu sekitar),
  - pengukuran (noise pada sensor),
  - parameter internal (nilai komponen berubah).

**Formula ringan (ditampilkan):**
- **e(t) = r(t) − y(t)**
  - `r(t)` = referensi/target
  - `y(t)` = output aktual
  - `e(t)` = error (selisih konseptual)

**Penekanan Konseptual (ditampilkan):**
- Gangguan cenderung membuat `y(t)` berubah → `e(t)` membesar → sistem perlu koreksi (jika closed-loop).

**Catatan Penting (tidak ditampilkan di slide)**
Anda tidak diminta menghitung `e(t)` secara numerik. Tujuan rumus ini hanya untuk "mengikat" istilah: target (`r`), output (`y`), dan error (`e`) dalam satu kalimat yang mudah diingat.

**Informasi Tambahan (Tidak Ditampilkan):**
Formula **e(t) = r(t) - y(t)** adalah rumus paling fundamental di sistem kendali — hafalkan! Ini seperti "a² + b² = c²" di Pythagoras. Artinya sederhana: error = selisih antara "yang kita mau" (r) dan "yang terjadi" (y). Contoh nyata: Anda set AC di 24°C (r = 24), tapi suhu ruangan 26°C (y = 26), error = 24 - 26 = -2°C (ruangan terlalu panas 2 derajat). **Kesalahan umum (Tidak Ditampilkan):** mengira error selalu positif. Padahal error bisa **negatif** (output lebih tinggi dari target) atau **positif** (output lebih rendah). Tanda error menunjukkan arah penyimpangan. 

---

## Slide 3 — Gangguan Itu "Masuk" dari Mana? (d(t) vs n(t))

**Teks Slide (ditampilkan):**
- Di diagram blok, gangguan sering digambar sebagai sinyal tambahan:
  - **d(t)** masuk ke **plant/proses** (mengubah perilaku proses),
  - **n(t)** (noise) masuk ke **sensor** (mengotori pengukuran).
- Lokasi gangguan menentukan respon yang masuk akal:
  - noise dominan → fokus pada sensor & kualitas pengukuran,
  - beban/plant dominan → fokus pada aktuator & loop koreksi.

**Placeholder gambar/diagram (ditampilkan):**
- Diagram blok dengan dua "panah gangguan": `d(t)` ke plant dan `n(t)` ke sensor.

**Penekanan Konseptual (ditampilkan):**
- Jangan menyebut semua masalah sebagai "gangguan" tanpa menyebut *lokasinya* (plant atau sensor).

**Catatan Penting (tidak ditampilkan di slide)**
Saat presentasi, biasakan menyebut: "ini gangguan pada plant" atau "ini noise pada sensor". Ini membuat analisis Anda terlihat sistematis dan tidak sekadar opini.

**Informasi Tambahan (Tidak Ditampilkan):**
Bayangkan Anda lagi masak air untuk bikin kopi: (1) **d(t) = gangguan plant** → kompor tiba-tiba apinya kecil (beban/proses berubah), air jadi lama mendidih. (2) **n(t) = gangguan sensor** → termometer Anda rusak/kotor, bacanya 80°C padahal air sudah 100°C (pengukuran salah). **Bedanya sangat penting:** Gangguan d(t) adalah masalah **real** (air memang tidak mendidih), tapi gangguan n(t) adalah masalah **persepsi** (air sudah mendidih tapi kita tidak tahu). Di sistem kendali, kita perlu identifikasi "mana yang real problem, mana yang measurement problem" untuk tahu cara mengatasi. **Tips praktis:** Saat lihat diagram blok, cari dua panah gangguan — satu masuk ke kotak "plant", satu masuk ke kotak "sensor/measurement". Jangan sampai tertukar! Kesalahan umum (Tidak Ditampilkan): mengira semua gangguan masuk ke plant saja. Padahal sensor juga bisa kena noise (misalnya sensor suhu yang basah, sensor kecepatan yang penuh debu).

---

## Slide 4 — Jenis Gangguan 1: Gangguan Beban (Load Disturbance)

**Teks Slide (ditampilkan):**
- **Gangguan beban** terjadi saat "beban kerja" plant berubah ketika sistem berjalan.
- Ciri umum:
  - setpoint tetap,
  - output tiba-tiba turun/naik karena beban berubah.

**Contoh Nyata (ditampilkan):**
- Motor conveyor: barang bertambah → beban naik → kecepatan turun.
- Power supply: arus beban naik → tegangan output drop.

**Mekanisme Kerja (ditampilkan):**
1. Beban berubah.
2. Output terdorong menjauh dari target (error naik).
3. Closed-loop menambah/mengurangi aksi (daya/torsi/arus) untuk mengoreksi.

**Penekanan Konseptual (ditampilkan):**
- Load disturbance sering langsung "terasa" pada output karena kebutuhan energi/torsi/arus berubah.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda menambahkan gambar, gunakan diagram blok (bukan foto motor). Foto boleh sebagai pelengkap, tetapi diagram loop tetap harus ada agar logika kendali terlihat.

**Informasi Tambahan (Tidak Ditampilkan):**
Load disturbance adalah gangguan paling umum di kehidupan sehari-hari. Contoh yang sangat relatable: (1) **Charger HP:** Saat Anda charge HP, charger kasih tegangan stabil 5V. Tapi kalau Anda sambil main game berat (beban naik), baterai lebih cepat panas dan charge jadi lambat — ini load disturbance. (2) **Motor kipas angin:** Kipas berputar stabil 1200 RPM. Tapi kalau Anda tempel kertas di depannya (beban angin naik), putaran kipas turun jadi 1100 RPM — ini juga load disturbance. **Prinsip sederhana:** Beban naik → sistem harus kerja lebih keras → jika sistem tidak bisa "nambah tenaga" (open-loop), output turun. Tapi jika sistem punya feedback (closed-loop), controller akan deteksi error dan nambah tenaga otomatis. **Kesalahan konseptual umum:** mengira "beban" hanya berarti "berat fisik." Padahal beban bisa berupa: (1) beban listrik (arus yang ditarik), (2) beban termal (kalor yang harus dibuang), (3) beban mekanik (gaya/momen yang harus dilawan). Untuk Mahasiswa, cukup paham: **beban naik → output cenderung turun → controller harus koreksi.**

---

## Slide 5 — Jenis Gangguan 2: Gangguan Lingkungan (Environmental Disturbance)

**Teks Slide (ditampilkan):**
- **Gangguan lingkungan** berasal dari kondisi sekitar sistem.
- Bisa berubah pelan atau mendadak, dan sering sulit diprediksi.

**Contoh Nyata (ditampilkan):**
- Kontrol suhu ruangan: pintu dibuka → udara panas masuk → suhu naik.
- Pengukuran di pabrik: getaran/kelembapan tinggi → pembacaan sensor lebih noisy.

**Mekanisme Kerja (ditampilkan):**
1. Lingkungan berubah (suhu/angin/kelembapan/getaran).
2. Plant/sensor terdampak → output/pengukuran berubah.
3. Closed-loop mengoreksi agar output kembali mendekati target.

**Penekanan Konseptual (ditampilkan):**
- Gangguan lingkungan sering "menyerang jalur yang tidak Anda kendalikan langsung", sehingga peletakan sensor & perangkat penting.

**Catatan Penting (tidak ditampilkan di slide)**
Untuk contoh AC, tekankan lokasi sensor: sensor yang bias (kena hembusan langsung) dapat membuat sistem salah mengoreksi meski kontrolnya closed-loop.

**Informasi Tambahan (Tidak Ditampilkan):**
Environmental disturbance itu seperti "cuaca buruk" — Anda tidak bisa kontrol, tapi bisa antisipasi. Contoh dari kehidupan mahasiswa: (1) **Belajar di kamar:** Anda set AC 24°C untuk belajar nyaman. Tapi tiba-tiba hujan + angin kencang → suhu turun sendiri jadi 22°C tanpa Anda ubah setpoint. Ini gangguan lingkungan (suhu luar berubah). (2) **Lab elektronika:** Anda ukur tegangan circuit pakai oscilloscope. Tapi karena AC gedung hidup-mati terus (motor AC menghasilkan noise listrik), layar oscilloscope jadi bergetar/noisy → ini gangguan lingkungan pada pengukuran. **Poin penting:** Gangguan lingkungan sering **unpredictable** (tidak bisa diprediksi kapan muncul), berbeda dengan load disturbance yang biasanya ada pola (misal: beban naik setiap shift siang). **Tips praktis untuk mahasiswa:** Saat install sensor atau sistem di lab/rumah, pikir: "Apakah lokasi ini kena angin langsung? Kena sinar matahari? Kena getaran mesin?" Jika ya, sensor akan kena environmental disturbance → hasil jadi tidak akurat. Solusi: letakkan sensor di tempat yang "tenang" (stabil). Contoh: sensor suhu ruangan jangan ditaruh di dekat pintu atau AC — taruh di tengah ruangan.

---

## Slide 6 — Jenis Gangguan 3: Variasi Parameter (Parameter Variation)

**Teks Slide (ditampilkan):**
- **Variasi parameter** = sifat internal sistem berubah seiring waktu.
- Sumber umum:
  - toleransi komponen,
  - penuaan (aging),
  - perubahan temperatur,
  - gesekan/keausan.

**Contoh Nyata (ditampilkan):**
- Motor: gesekan meningkat → untuk perintah yang sama, kecepatan cenderung turun.
- Rangkaian elektronik: nilai komponen berubah saat panas → respon ikut berubah.

**Mekanisme Kerja (ditampilkan):**
1. Parameter berubah pelan.
2. Respons plant menjadi lebih lambat/lebih lemah/berbeda dari kondisi awal.
3. Closed-loop "bekerja lebih keras" untuk mempertahankan output.

**Penekanan Konseptual (ditampilkan):**
- Variasi parameter menguji **robustness**: seberapa tahan sistem saat kondisi berubah dari model ideal.

**Catatan Penting (tidak ditampilkan di slide)**
Saat Anda mendengar "robust", pikirkan: "Apakah sistem masih layak dipakai walau komponen menua dan lingkungan berubah?" Analogi sederhana: kipas angin baru berputar stabil, tapi setelah setahun bearing-nya aus dan putarannya jadi lambat atau berisik — itulah variasi parameter. Sistem kendali yang "robust" mampu mengoreksi meskipun kondisi plant sudah tidak sama seperti baru.

**Informasi Tambahan (Tidak Ditampilkan):**
Parameter variation adalah gangguan yang paling "slow and sneaky" — berubah pelan-pelan sampai Anda tidak sadar sistem sudah beda. Analogi sangat relatable: **Laptop yang aging:** (1) Baru beli: baterai tahan 8 jam, charge full dalam 2 jam. (2) Setelah 2 tahun: baterai cuma tahan 4 jam (parameter kapasitas berubah), charge full butuh 3 jam (parameter charging rate berubah). Laptop masih bisa dipakai, tapi performanya turun — ini parameter variation. Sama dengan motor, resistor, sensor — semua komponen fisik mengalami aging. **Perbedaan dengan load disturbance:** Load = beban berubah (eksternal), Parameter variation = komponen internal berubah. Contoh: (1) Motor berputar lambat karena **beban naik** (ada barang berat) = load disturbance. (2) Motor berputar lambat karena **bearing aus** (komponen internal rusak) = parameter variation. **Konsep "robust":** Sistem disebut robust kalau tetap kerja baik walau parameter berubah ±10-20%. Analogi: Mahasiswa yang robust = tetap bisa belajar walau tidur kurang, hujan, atau sakit ringan. Mahasiswa yang tidak robust = langsung drop kalau ada sedikit gangguan. **Tips (Tidak Ditampilkan):** Kalau Anda buat project (robot, alat elektronik), test performanya setelah 1 bulan pemakaian intensif — apakah masih sama bagusnya? Jika ya, project Anda robust. Jika tidak, berarti design-nya terlalu "sensitif" terhadap aging.

---

## Slide 7 — Dampak Gangguan terhadap Output: Gejala yang Umum

**Teks Slide (ditampilkan):**
- Gejala yang sering Anda lihat saat ada gangguan:
  - **offset** (output bergeser dari target),
  - **fluktuasi/osilasi** (naik-turun berulang),
  - **respons lambat** (lama kembali mendekati target),
  - **tidak stabil** (penyimpangan makin besar, tidak mereda).

**Placeholder gambar/diagram (ditampilkan):**
- Sketsa `y(t)` vs waktu: empat panel kecil (offset, osilasi, lambat, tidak stabil).

**Penekanan Konseptual (ditampilkan):**
- Gejala → petunjuk sumber masalah (beban/lingkungan/parameter/noise).

**Catatan Penting (tidak ditampilkan di slide)**
Saat diskusi, jangan berhenti di kata "tidak stabil". Jelaskan tanda-tandanya: apakah amplitudo membesar, apakah osilasi tidak mereda, atau apakah output bergerak menjauh dari target.

**Informasi Tambahan (Tidak Ditampilkan):**
Gejala gangguan itu seperti "gejala sakit" — dokter lihat gejala untuk diagnosa penyakit. Di sistem kendali, engineer lihat gejala output untuk diagnosa jenis gangguan. **Mari kita breakdown 4 gejala dengan analogi sehari-hari:**

**(1) Offset = Output bergeser konstan:**
- Analogi: Jam dinding Anda telat 5 menit terus (bukan kadang telat kadang tidak, tapi konsisten telat 5 menit) → ini offset.
- Di sistem kendali: AC set 24°C tapi stabil di 26°C terus → offset 2°C.


**(2) Fluktuasi/Osilasi = Naik-turun terus:**
- Analogi: Anda mandi, putar keran air panas-dingin bergantian karena tidak bisa dapat suhu pas → naik-turun terus.
- Di sistem kendali: Suhu ruangan 24°C → 26°C → 23°C → 25°C → naik-turun terus tidak stabil.
- Penyebab umum: controller terlalu "agresif" atau ada delay di sistem.

**(3) Respons Lambat = Lama pulih dari gangguan:**
- Analogi: HP Anda lemot, buka app butuh 10 detik → ini respons lambat.
- Di sistem kendali: Pintu ruangan dibuka (gangguan), suhu naik 2°C, AC butuh 10 menit untuk balikkan suhu ke 24°C lagi → ini respons lambat.
- Penyebab umum: controller lemah, atau plant-nya memang "berat" (inersia besar).

**(4) Tidak Stabil = Makin lama makin parah:**
- Analogi: Anda naik sepeda, goyang kecil → makin lama makin besar sampai jatuh → tidak stabil.
- Di sistem kendali: Error awalnya 1°C, lama-lama jadi 5°C, 10°C, terus membesar → sistem crash.

**Tips diagnosis (Tidak Ditampilkan):** Jika Anda lihat output yang "aneh", tanya diri Anda: "Ini masuk kategori gejala yang mana? Offset, osilasi, lambat, atau tidak stabil?" Diagnosa gejala dulu, baru cari solusi. Jangan langsung otak-atik controller kalau belum tahu gejala yang mana.

---

## Slide 8 — Bahasa Respon Waktu: Istilah yang Anda Pakai Saat Menjelaskan Performa

**Teks Slide (ditampilkan):**
- **Overshoot:** output melewati target sebelum kembali mendekat.
- **Undershoot:** output turun di bawah target sebelum kembali.
- **Osilasi:** output naik-turun beberapa kali sebelum stabil.
- **Stabil (verbal):** output akhirnya "tenang" (penyimpangan mengecil).

**Contoh Nyata (ditampilkan):**
- AC terlalu agresif: suhu turun melewati target (terlalu dingin) lalu naik lagi → terasa tidak nyaman.

**Penekanan Konseptual (ditampilkan):**
- Istilah respon waktu membuat penjelasan Anda terukur, walau tanpa teori lanjut.

**Catatan Penting (tidak ditampilkan di slide)**
Saat membuat slide, cukup 1 kalimat definisi + 1 ilustrasi kecil. Jangan menumpuk istilah tanpa contoh; audiens akan bingung. Istilah-istilah ini (overshoot, undershoot, osilasi, stabil) adalah "kosakata dasar" yang akan Anda pakai terus-menerus sepanjang mata kuliah ini. Pastikan Anda bisa menjelaskan masing-masing dengan satu contoh nyata tanpa melihat catatan.

**Informasi Tambahan (Tidak Ditampilkan):**
Ini adalah "kosakata wajib" sistem kendali — seperti "verb, noun, adjective" di bahasa Inggris. **Mari kita breakdown dengan analogi yang mudah diingat:**

**(1) Overshoot = "Kebablasan" melewati target:**
- Analogi: Anda parkir mobil, targetnya 1 meter dari tembok. Tapi karena gas terlalu kencang, mobil sampai 50cm dari tembok (lewat target), baru mundur dikit → ini overshoot.
- Kapan terjadi: Sistem terlalu cepat/agresif.
- Bahaya: Bisa rusak (misal: motor terlalu cepat → gear rusak), atau tidak nyaman (AC terlalu dingin).

**(2) Undershoot = "Kurang tenaga" tidak sampai target:**
- Analogi: Anda lempar bola ke ring basket, targetnya masuk ring. Tapi lemparannya kurang kuat, bola jatuh di bawah ring → ini undershoot.
- Kapan terjadi: Sistem terlalu lemah atau ada beban berat.
- Bahaya: Target tidak tercapai (misal: oven tidak cukup panas, makanan tidak matang).

**(3) Osilasi = "Goyang-goyang" naik-turun berulang:**
- Analogi: Anda duduk di kursi goyang, dorong sedikit → kursi goyang maju-mundur beberapa kali baru diam → ini osilasi.
- Kapan terjadi: Sistem punya "momentum" atau feedback terlalu kuat.
- Bahaya: Tidak nyaman, boros energi (sistem kerja bolak-balik).

**(4) Stabil = "Akhirnya diam/tenang":**
- Analogi: Gelombang air di kolam setelah Anda loncat masuk → awalnya goyang besar, lama-lama mengecil, akhirnya diam → ini stabil.
- Kapan terjadi: Sistem well-designed (controller bagus).
- Kriteria: Amplitudo mengecil, tidak membesar terus.

**Tips menghafal (Tidak Ditampilkan):** Buat flashcard dengan 1 kata di depan (Overshoot) dan 1 analogi sederhana di belakang (Parkir mobil kebablasan). Review 5 menit sebelum tidur selama 3 hari → Anda akan hafal permanen. **Kesalahan umum:** Mengira "stabil = sempurna." Padahal sistem bisa stabil tapi tetap ada error (misal: stabil di 26°C padahal target 24°C → ini stabil tapi ada offset). Stabil hanya berarti "tidak membesar terus," bukan "tepat sasaran."

---

## Slide 9 — Transien vs Keadaan Tunak (Steady-State)

**Teks Slide (ditampilkan):**
- **Transien:** bagian awal setelah perubahan (setpoint berubah atau gangguan muncul).
- **Steady-state:** kondisi setelah cukup lama, output tidak berubah banyak lagi.

**Contoh Nyata (ditampilkan):**
- Water heater: keran air dingin dibuka → suhu turun (transien) → pemanas bekerja → suhu stabil lagi (steady-state).

**Penekanan Konseptual (ditampilkan):**
- Banyak spesifikasi performa menjawab: "seberapa cepat transien selesai" dan "seberapa dekat steady-state ke target".

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda menambahkan gambar, gunakan kurva satu saja dan beri highlight area transien dan steady-state. Visual sederhana lebih mudah dipahami. Analogi yang membantu: transien seperti saat Anda duduk di kursi — ada goyangan sebelum akhirnya diam. Steady-state seperti setelah Anda sudah duduk tenang. Pertanyaan performa selalu berputar di dua hal ini: "seberapa 'goyah' prosesnya" (transien) dan "di posisi mana akhirnya stabil" (steady-state).

**Informasi Tambahan (Tidak Ditampilkan):**
**Transien vs Steady-State** adalah konsep paling fundamental di analisis sistem dinamik. Mari kita breakdown dengan analogi super sederhana:

**Analogi "Mobil Start-Stop":**
- **Transien:** Anda injak gas, mobil mulai bergerak dari 0 km/jam → akselerasi → sampai kecepatan cruise 60 km/jam. Fase ini penuh "aksi" — gas ditambah, mesin berisik, body mobil bergetar.
- **Steady-state:** Mobil sudah jalan stabil 60 km/jam di tol, gas dilepas dikit, mesin tenang, tidak ada perubahan besar. Fase ini "boring" tapi yang kita inginkan.

**Kenapa penting bedakan keduanya?**
- **Performa transien:** Seberapa smooth akselerasi? Ada hentakan? Cepat atau lambat sampai 60 km/jam? → ini yang menentukan "kenyamanan" sistem.
- **Performa steady-state:** Apakah mobil bisa maintain 60 km/jam pas? Atau turun jadi 55 km/jam? → ini yang menentukan "akurasi" sistem.

**Poin krusial (Tidak Ditampilkan):**
1. **Transien = temporary (sementara).** Tidak boleh terlalu lama, tidak boleh terlalu "brutal" (overshoot besar).
2. **Steady-state = final condition (kondisi akhir).** Harus dekat ke target, tidak boleh ada offset besar.

**Kesalahan konseptual umum:**
- ❌ Mengira "transien = buruk." Padahal transien itu wajar — semua sistem pasti ada transien saat start/stop. Yang buruk adalah transien yang **terlalu lama** atau **terlalu brutal** (overshoot 50%).
- ❌ Mengira "steady-state = tidak berubah sama sekali." Padahal steady-state boleh ada variasi kecil (±2%) — yang penting tidak membesar.

**Tips praktis:** Saat lihat kurva, bagi jadi dua zona dengan garis vertikal: (1) **Zona transien:** dari t=0 sampai kurva "mulai tenang" (biasanya 2-5× settling time). (2) **Zona steady-state:** Setelah itu sampai akhir waktu simulasi. Dengan begitu, Anda tahu mana bagian yang dinilai "kecepatan" (transien) dan mana yang dinilai "akurasi" (steady-state).

---

## Slide 10 — Spesifikasi Performa Waktu: Apa yang Biasanya Dinilai?

**Teks Slide (ditampilkan):**
- **Rise time:** seberapa cepat output bergerak menuju target.
- **Peak/peak value:** puncak output saat transien.
- **Settling time:** waktu sampai output "cukup dekat" dan tidak keluar lagi.
- **Steady-state error:** selisih output stabil terhadap target.

**Placeholder gambar/diagram (ditampilkan):**
- Kurva step response dengan label rise time, peak, settling time, dan `y_ss`.

**Penekanan Konseptual (ditampilkan):**
- Spesifikasi ini adalah "bahasa standar" saat membaca grafik respon (termasuk plot MATLAB).

**Catatan Penting (tidak ditampilkan di slide)**
Pada presentasi, jelaskan definisi secara verbal (tanpa rumus). Rumus boleh muncul hanya untuk satu metrik yang sederhana (contoh: %OS). Pada tahap ini, audiens cukup *mengenal nama dan makna umum* masing-masing metrik — cara detail membaca metrik dari grafik (langkah per langkah, termasuk cara menandai level 10%/90% untuk rise time, pita toleransi untuk settling, dll.) akan dibahas lebih rinci di Pertemuan 5.

**Informasi Tambahan (Tidak Ditampilkan):**
Ini adalah "4 Metrik Emas" yang WAJIB Anda hafal — seperti "4 operasi dasar matematika" (tambah, kurang, kali, bagi). **Mari kita breakdown dengan analogi "Lari Sprint 100 meter":**

**(1) Rise Time = Seberapa cepat Anda akselerasi dari start sampai mendekati top speed:**
- Analogi: Dari pistol start (0 m/detik) sampai hampir top speed (9 m/detik) butuh berapa detik? → itu rise time Anda.
- Di sistem kendali: Motor dari 0 RPM sampai hampir 1000 RPM butuh berapa detik?
- **Penting karena:** Menentukan "responsiveness" sistem. Rise time besar = sistem lambat, tidak cocok untuk aplikasi yang butuh reaksi cepat.

**(2) Peak/Peak Time = Titik tertinggi yang Anda capai (bisa lebih dari top speed target):**
- Analogi: Target Anda lari 10 m/detik, tapi karena semangat berlebihan, Anda sprint sampai 11 m/detik (overspeed) di detik ke-3, baru turun lagi → peak speed 11 m/detik, peak time 3 detik.
- Di sistem kendali: Motor target 1000 RPM, tapi karena controller agresif, sempat nyentuh 1100 RPM → peak value 1100 RPM.
- **Penting karena:** Peak yang terlalu tinggi bisa merusak komponen (motor overspeed → gear rusak).

**(3) Settling Time = Kapan Anda benar-benar stabil di top speed (tidak goyang-goyang lagi):**
- Analogi: Dari start sampai kecepatan Anda benar-benar stabil 10 m/detik (tidak naik-turun lagi) butuh berapa detik? → itu settling time.
- Di sistem kendali: Motor sampai stabil di 1000 RPM ±20 RPM (tidak goyang lagi) butuh berapa detik?
- **Penting karena:** Menentukan "seberapa cepat sistem siap dipakai." Settling time 10 detik = Anda harus tunggu 10 detik sebelum sistem "usable."

**(4) Steady-State Error = Seberapa jauh kecepatan final Anda dari target:**
- Analogi: Target lari 10 m/detik, tapi setelah stabil, kecepatan Anda cuma 9.5 m/detik → error 0.5 m/detik (5% meleset).
- Di sistem kendali: Motor target 1000 RPM, tapi stabil di 950 RPM → error 50 RPM (5% meleset).
- **Penting karena:** Menentukan "akurasi" sistem. Error besar = sistem tidak presisi.

**Tips menghafal (Tidak Ditampilkan):**
1. **Buat tabel sendiri** dengan 4 kolom: Metrik | Analogi | Rumus (kalau ada) | Kenapa Penting.
2. **Practice with real data:** Cari 1 kurva step response di Google Images, coba identifikasi ke-4 metrik ini (cukup kira-kira, tidak perlu angka pasti).
3. **Relate to your life:** Setiap kali Anda nunggu loading (HP, website, dll), pikir: "Ini rise time-nya berapa detik? Ada overshoot (crash lalu restart)? Kapan settling (benar-benar usable)?"

**Kesalahan umum (Tidak Ditampilkan):**
- ❌ Mengira "rise time = settling time." Padahal rise time lebih cepat (sampai 90% target), settling time lebih lama (sampai benar-benar stabil).
- ❌ Bingung "peak value vs peak time." Peak value = berapa tinggi, peak time = kapan tercapai. Keduanya beda!

**Note penting:** Pertemuan 5 akan mengajarkan **cara mengukur** metrik ini dari kurva (step-by-step dengan ruler/software). Sekarang cukup hafal **nama dan maknanya** saja.

---

## Slide 11 — Trade-off Performa (Konsep): Cepat vs Overshoot

**Teks Slide (ditampilkan):**
- Sistem yang "agresif" sering:
  - rise time kecil (cepat),
  - tetapi overshoot lebih besar.
- Sistem yang "lembut" sering:
  - overshoot kecil,
  - tetapi butuh waktu lebih lama untuk mencapai target.

**Placeholder gambar/diagram (ditampilkan):**
- Dua kurva: (A) cepat + overshoot, (B) lambat + halus.

**Penekanan Konseptual (ditampilkan):**
- Tidak ada desain yang "paling baik" untuk semua kasus; Anda memilih berdasarkan kebutuhan (kenyamanan, safety, biaya).

**Catatan Penting (tidak ditampilkan di slide)**
Saat diminta menyimpulkan grafik, sebutkan minimal dua metrik: "lebih cepat, tetapi overshoot lebih besar" atau "lebih lambat, tetapi stabil lebih halus".

**Informasi Tambahan (Tidak Ditampilkan):**
**Trade-off** adalah konsep paling penting di engineering — tidak ada solusi sempurna, selalu ada yang dikorbankan. **Analogi sangat relatable: Naik motor ke kampus:**

**Pilihan A: Ngebut (Agresif):**
- ✅ Pro: Sampai kampus cepat (rise time kecil).
- ❌ Con: Rem mendadak di lampu merah → badan terhempas ke depan (overshoot besar), bensin boros, berbahaya.

**Pilihan B: Santai (Lembut):**
- ✅ Pro: Nyaman, aman, bensin irit (overshoot kecil).
- ❌ Con: Sampai kampus lama (rise time besar), bisa telat.

**Anda pilih yang mana?** Tergantung situasi:
- Kalau ada ujian 5 menit lagi → pilih A (cepat, toleransi overshoot).
- Kalau ada waktu 1 jam → pilih B (nyaman, tidak perlu ngebut).

**Di sistem kendali, sama persis:**
- **Aplikasi butuh cepat** (robot industri, control motor di CNC machine) → pilih controller agresif, toleransi overshoot kecil (5-10%).
- **Aplikasi butuh nyaman** (AC rumah, cruise control mobil) → pilih controller lembut, overshoot hampir nol, tidak masalah kalau sedikit lambat.

**Prinsip fundamental trade-off:**
- **Fast response ⇄ Large overshoot** (berbanding lurus).
- **Smooth response ⇄ Slow response** (berbanding lurus).


**Kesalahan konseptual umum (Tidak Ditampilkan):**
- ❌ Mengira "selalu pilih yang cepat." Padahal cepat bukan selalu bagus — AC yang terlalu cepat bikin ruangan naik-turun suhu (tidak nyaman).
- ❌ Mengira "trade-off = kekurangan desain." Padahal trade-off itu **alamiah** — seperti "tidak bisa kaya, pintar, dan tampan sekaligus tanpa effort besar." Harus pilih prioritas.

**Tips praktis (Tidak Ditampilkan):**
Setiap kali dosen/soal tanya "desain mana yang lebih baik?", jangan langsung jawab "A" atau "B." **Jawab dengan trade-off:** "A lebih cepat tapi overshoot besar, B lebih lambat tapi halus. Jika prioritas kecepatan, pilih A. Jika prioritas kenyamanan, pilih B." Ini jawaban engineer yang mature — tidak asal pilih, tapi justified dengan reasoning.

---

## Slide 12 — Steady-state Error & Percent Overshoot (Formula Ringan)

**Teks Slide (ditampilkan):**
- **Steady-state error:** selisih output stabil terhadap target.
  Contoh: target 100, output stabil 95 → error steady-state = 5 (konsep).

**Formula ringan (ditampilkan):**
- **%OS = ((y_peak − y_ss) / y_ss) × 100%** *(jika `y_ss > 0`)*
  - `y_peak` = puncak output
  - `y_ss` = nilai stabil (steady-state)

**Penekanan Konseptual (ditampilkan):**
- %OS menyatakan "seberapa jauh output sempat melewati nilai stabilnya" dalam persen.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda belum punya angka persis, Anda tetap bisa menyebut "overshoot besar/kecil" berdasarkan bentuk kurva. Angka %OS dipakai ketika Anda bisa membaca `y_peak` dan `y_ss` dari plot.

**Informasi Tambahan (Tidak Ditampilkan):**
Formula **%OS = [(y_peak - y_ss) / y_ss] × 100%** adalah formula WAJIB HAFAL kedua (setelah e = r - y). **Mari kita breakdown step-by-step dengan contoh konkret:**

**Contoh Soal:**
- Target kecepatan motor: 1000 RPM (setpoint).
- Saat start, motor sempat overshoot sampai 1200 RPM (peak), lalu turun dan stabil di 1000 RPM (steady-state).
- **Pertanyaan:** Berapa persen overshoot?

**Langkah Perhitungan:**
1. **Identifikasi variabel:**
   - y_peak = 1200 RPM (puncak yang terlewati)
   - y_ss = 1000 RPM (nilai stabil akhir)

2. **Hitung selisih lewat:**
   - Overshoot absolut = y_peak - y_ss = 1200 - 1000 = 200 RPM

3. **Hitung persen relatif terhadap steady-state:**
   - %OS = (200 / 1000) × 100% = **20%**

4. **Interpretasi:**
   - Motor sempat "kebablasan" 20% dari kecepatan steady-state → overshoot moderate.

**Kenapa dibagi y_ss, bukan dibagi target (r)?**
- Karena kita mau tahu "seberapa jauh lewat dari nilai stabil" (y_ss), bukan dari target awal. Ini lebih meaningful untuk analisis dinamika sistem.
- **Note:** Di beberapa referensi, ada yang pakai target (r) sebagai pembagi, tapi yang lebih umum di buku control system adalah y_ss. Ikuti definisi yang dosen Anda pakai.

**Kesalahan umum (Tidak Ditampilkan):**
1. ❌ **Lupa bagi dengan y_ss:**
   - Salah: %OS = 200 (ini cuma nilai absolut, bukan persen!)
   - Benar: %OS = (200/1000) × 100% = 20%

2. ❌ **Lupa kali 100%:**
   - Salah: %OS = 200/1000 = 0.2 (ini desimal, bukan persen!)
   - Benar: %OS = 0.2 × 100% = 20%

3. ❌ **Pakai y_peak langsung tanpa kurangi y_ss:**
   - Salah: %OS = (1200/1000) × 100% = 120% (ini salah total!)
   - Benar: %OS = [(1200-1000)/1000] × 100% = 20%

**Tips menghafal formula:**
- Ingat struktur: **%OS = (selisih lewat / acuan) × 100%**
- Analogi: Kalau Anda beli baju budget Rp 100.000 (acuan), tapi kepaksa bayar Rp 120.000 (overshoot), berapa persen lebih bayar? = [(120.000-100.000)/100.000] × 100% = 20%. Sama kan?

**Range typical %OS:**
- %OS < 5% = Sangat baik (smooth)
- %OS 5-20% = Acceptable untuk kebanyakan aplikasi
- %OS > 30% = Terlalu besar (sistem terlalu agresif)

**Practice challenge:** Cari 1 kurva step response di internet (search: "step response overshoot"), identifikasi y_peak dan y_ss dari plot, hitung %OS-nya. Kerjakan 3 kurva beda → Anda akan jago!

---

## Slide 13 — Preview MATLAB: Mengapa Step Response Itu Berguna?

**Teks Slide (ditampilkan):**
- MATLAB membantu Anda **melihat respon waktu** tanpa merakit perangkat terlebih dahulu.
- Dengan **step response**, Anda bisa:
  - melihat transien dan steady-state,
  - memperkirakan rise time, overshoot, settling time (secara visual),
  - membandingkan dua model/parameter secara cepat.

**Placeholder gambar/diagram (ditampilkan):**
- Plot step response (contoh kurva naik dan stabil).

**Penekanan Konseptual (ditampilkan):**
- MATLAB dipakai sebagai alat bantu **interpretasi grafik**, bukan ujian coding.

**Catatan Penting (tidak ditampilkan di slide)**
Untuk presentasi, satu screenshot plot step response + anotasi manual (panah "overshoot", "settling") biasanya sudah cukup.

**Informasi Tambahan (Tidak Ditampilkan):**
**MATLAB adalah "simulator terbang" untuk engineer** — seperti pilot latihan di simulator sebelum terbang beneran. **Kenapa step response begitu penting?**

**Analogi "Nyobain Mobil Sebelum Beli":**
- Dulu jaman belum ada simulator: Anda harus rakit sistem fisik (motor, sensor, controller) → test → kalau jelek, buang dan rakit ulang → buang waktu & uang.
- Sekarang pakai MATLAB: Anda bikin model matematis → simulasi step response → lihat performanya di layar → kalau jelek, tinggal ubah angka di code → simulasi lagi → cepat & gratis!

**Benefit step response simulation:**
1. **Cepat:** Simulasi 10 detik step response cuma butuh 1-2 detik running time.
2. **Aman:** Kalau model Anda jelek (overshoot 100%), sistem di MATLAB tidak meledak — cuma kurva di layar yang jelek. Kalau di dunia nyata, motor bisa rusak.
3. **Murah:** Tidak perlu beli komponen fisik untuk eksperimen.
4. **Fleksibel:** Bisa coba 100 variasi parameter dalam 10 menit — di dunia nyata butuh berhari-hari.

**Kesalahan mindset (Tidak Ditampilkan):**
- ❌ Mengira "MATLAB hanya untuk programmer." Padahal MATLAB untuk **semua engineer** — fokusnya bukan coding, tapi **interpretasi hasil**.
- ❌ Takut "harus jago coding dulu baru bisa pakai MATLAB." Padahal untuk step response, cukup 2 baris code: `sys = tf(...); step(sys);` → sisanya adalah **baca kurva** (skill yang sudah Anda pelajari di slide sebelumnya).

**Tips (Tidak Ditampilkan) yang "buta MATLAB":**
1. **Jangan fokus di syntax dulu.** Fokus di: "apa input saya? (model), apa output saya? (plot kurva)."
2. **Pakai template.** Copy-paste code dari slide/dosen, tinggal ubah angka numerator dan denominator → jalan!
3. **Practice with trial-error.** Ubah angka random, lihat efeknya di kurva. Setelah 5-10 kali coba, Anda akan "ngerti pola" (angka ini pengaruh apa ke kurva).

**Challenge untuk mahasiswa:** Install MATLAB (atau Octave kalau gratis) → coba run step response untuk `sys = tf([1], [1, 1])` → screenshot kurva → coba identifikasi "orde 1 atau orde 2? Ada overshoot tidak?" → kalau bisa, Anda sudah siap untuk PR!

---

## Slide 14 — Preview MATLAB: Konsep `sys` dan `tf()` (Tanpa Derivasi)

**Teks Slide (ditampilkan):**
- Di MATLAB, model sering disimpan sebagai variabel, misalnya **`sys`**.
- Salah satu cara membuat model adalah:
  - `sys = tf(num, den)`
- Pada tahap ini:
  - anggap `tf(num, den)` sebagai "cara menuliskan model yang sudah diberikan parameternya",
  - Anda **tidak** diminta menurunkan modelnya.

**Penekanan Konseptual (ditampilkan):**
- Fokus Anda: jalankan model → lihat plot → jelaskan artinya.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda belum familiar, cukup ingat: `tf()` membentuk objek model, dan `step()` memplot respon langkah dari objek tersebut.

**Informasi Tambahan (Tidak Ditampilkan):**
**`sys = tf(num, den)` adalah "resep kue" sistem Anda.** Mari kita breakdown tanpa jargon teknis:

**Analogi "Resep Kue":**
- **`sys`** = nama kue yang Anda buat (misal: "Brownies Coklat").
- **`tf(num, den)`** = resep kue (bahan-bahan dan takaran).
- **`num`** (numerator) = bahan atas (misal: gula, coklat).
- **`den`** (denominator) = bahan bawah (misal: tepung, telur).
- **`step(sys)`** = panggang kue dan lihat hasilnya.

**Contoh Konkret:**
```matlab
sys = tf([1], [1, 1]);
step(sys);
```

**Penjelasan untuk orang awam:**
- **`[1]`** = numerator (atas) → cuma angka 1.
- **`[1, 1]`** = denominator (bawah) → polinomial `1×s + 1` (ini matematika transfer function, tapi Anda TIDAK perlu derivasi sekarang).
- **`sys`** = model yang sudah jadi, siap disimulasikan.
- **`step(sys)`** = jalankan simulasi step response dan tampilkan kurva.

**Apa yang HARUS Anda tahu (tanpa teori berat):**
1. **num dan den adalah array angka.** Contoh: `[2, 3]` atau `[1, 5, 6]`.
2. **Panjang array menentukan "orde" sistem** (topik Pert. 6 — skip dulu untuk sekarang).
3. **Angka dalam array menentukan "karakteristik" sistem** (cepat/lambat, overshoot/halus).
4. **Anda tidak perlu bisa derivasi num dan den dari scratch** — biasanya dosen kasih, atau Anda copy dari buku/datasheet.

**Kesalahan umum (Tidak Ditampilkan):**
1. ❌ **Lupa bracket [ ]:**
   - Salah: `sys = tf(1, 1, 1);` → error!
   - Benar: `sys = tf([1], [1, 1]);` → jalan!

2. ❌ **Tukar num dan den:**
   - Salah: `sys = tf([1, 1], [1]);` → ini bakal kasih kurva terbalik (weird).
   - Benar: `sys = tf([1], [1, 1]);` → ikuti order yang dosen kasih.

3. ❌ **Panik kalau lihat error MATLAB:**
   - MATLAB error message itu "panjang dan menakutkan," tapi biasanya cuma typo atau bracket kurang.
   - Tips: Copy-paste error message ke Google → 90% ada solusinya di StackOverflow/MathWorks forum.

**Tips praktis untuk mahasiswa yang "takut MATLAB":**
1. **Buat template file `step_response.m`:**
   ```matlab
   % Template Step Response
   num = [1];          % Ubah angka ini
   den = [1, 1];       % Ubah angka ini
   sys = tf(num, den);
   step(sys);
   grid on;
   title('Step Response');
   ```
2. **Save template ini.** Setiap kali dapat soal baru, tinggal ubah angka di `num` dan `den` → run → done!

3. **Jangan baca manual MATLAB (ribuan halaman).** Cukup tahu 3 perintah: `tf()`, `step()`, `grid on` → sudah cukup untuk Pert. 4-7.

**Challenge:** Coba run code di atas → lihat kurva yang muncul → screenshot → identifikasi "ada overshoot tidak?" → kalau bisa, Anda sudah paham 70% materi MATLAB untuk Pert. 4!

---

## Slide 15 — Preview MATLAB: `step(sys)` dan Apa yang Harus Anda Cari di Plot

**Teks Slide (ditampilkan):**
- Perintah inti:
  - `step(sys)` → menampilkan **respon langkah** dari model `sys`.
- Saat melihat plot, cari:
  - ada/tidaknya overshoot,
  - seberapa cepat naik (rise time),
  - kapan stabil (settling time),
  - ada/tidaknya steady-state error.

**Bantuan pencarian video (opsional, ditampilkan):**
- YouTube keywords:
  - `MATLAB step response tf step tutorial`
  - `MATLAB step response stepinfo tutorial`
  - `MATLAB respon langkah sistem kendali step`

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda memakai video, pilih yang menekankan interpretasi plot, bukan yang langsung masuk ke teori transfer function yang berat.

**Informasi Tambahan (Tidak Ditampilkan):**
**`step(sys)` adalah tombol "Play" untuk simulasi Anda.** Setelah Anda define model (`sys = tf(...)`), langkah berikutnya adalah **lihat performanya** dengan `step(sys)`. **Apa yang muncul di layar setelah run `step(sys)`?**

1. **Window MATLAB Figure:** Sebuah jendela baru terbuka dengan grafik.
2. **Sumbu X (horizontal):** Waktu (dalam detik). Biasanya MATLAB auto-scale (0 sampai waktu yang cukup untuk sistem stabil).
3. **Sumbu Y (vertikal):** Output sistem (bisa berupa kecepatan, suhu, tegangan, tergantung konteks — tapi untuk abstrak, cuma "amplitude").
4. **Kurva:** Garis yang menunjukkan "bagaimana output berubah terhadap waktu setelah dikasih step input."

**Checklist "Apa yang Harus Dicari" (step-by-step untuk pemula):**

**□ Step 1: Apakah kurva naik dari bawah ke atas?**
- ✅ Ya → Normal (sistem stabil).
- ❌ Tidak (kurva turun terus atau tidak berubah) → ada masalah di model (cek num/den).

**□ Step 2: Apakah kurva melewati garis horizontal di akhir (overshoot)?**
- ✅ Ya → Ada overshoot → sistem agresif.
- ❌ Tidak → Tidak ada overshoot → sistem halus (orde 1 atau overdamped).

**□ Step 3: Berapa lama kurva naik dari 0 sampai hampir stabil?**
- Lihat sumbu X: kalau dari t=0 sampai t=2 detik kurva sudah hampir datar → rise time sekitar 2 detik.

**□ Step 4: Apakah kurva akhirnya datar (stabil) atau naik-turun terus (osilasi tak berhenti)?**
- Datar → stabil (bagus).
- Naik-turun terus → tidak stabil (design buruk).

**□ Step 5: Apakah kurva stabil di nilai yang kita inginkan (biasanya 1.0)?**
- Kurva stabil di 1.0 → tidak ada steady-state error (perfect).
- Kurva stabil di 0.95 → ada error 5% (cukup baik).
- Kurva stabil di 0.5 → error 50% (buruk!).

**Tips membaca plot (Tidak Ditampilkan):**
1. **Zoom in kalau perlu:** Klik tombol "zoom" di toolbar MATLAB figure, zoom ke bagian yang mau Anda lihat detail (misal: area overshoot).
2. **Pakai Data Cursor:** Klik tombol "Data Cursor" (icon salib + kotak), klik titik puncak kurva → MATLAB akan tampilkan koordinat (x=waktu, y=nilai) → ini cara paling akurat untuk baca y_peak dan t_peak.
3. **Pakai `grid on`:** Tambahkan baris `grid on;` setelah `step(sys);` → akan muncul grid lines yang memudahkan baca nilai di sumbu.

**Bonus perintah untuk analisis otomatis:**
```matlab
sys = tf([1], [1, 1]);
stepinfo(sys)
```
**Output:**
```
        RiseTime: 2.1972
    SettlingTime: 3.9120
     SettlingMin: 0.9003
     SettlingMax: 1.0000
       Overshoot: 0
      Undershoot: 0
            Peak: 1.0000
        PeakTime: 6.6429
```

MATLAB langsung hitung semua metrik otomatis! **Tapi jangan jadi malas** — untuk UTS/ujian, Anda tetap harus bisa baca manual dari kurva (tanpa `stepinfo`), karena dosen mau test skill interpretasi Anda, bukan skill MATLAB Anda.

**Challenge:** Run code ini, compare hasil `stepinfo` dengan bacaan manual Anda dari kurva → kalau selisihnya < 10%, berarti Anda sudah jago baca kurva!

---

## Slide 16 — Contoh MATLAB Ringkas (Pola Minimal)

**Teks Slide (ditampilkan):**
- Pola kode minimal:
```
sys = tf([numerator], [denominator]);
step(sys)
```
- Hasilnya: MATLAB memplot **grafik step response** dari `sys`.

**Placeholder gambar/diagram (ditampilkan):**
- Plot hasil `step(sys)` (cukup 1 gambar).

**Penekanan Konseptual (ditampilkan):**
- Plot = "bahan bacaan performa": Anda menjelaskan kurvanya, bukan menghafal perintahnya.

**Catatan Penting (tidak ditampilkan di slide)**
Saat memasukkan plot ke slide, pastikan judul, label sumbu, dan skala waktunya terlihat jelas agar audiens bisa mengikuti cerita Anda.

**Informasi Tambahan (Tidak Ditampilkan):**
**Ini adalah "Hello World" MATLAB untuk sistem kendali** — 2 baris paling penting yang harus Anda hafal! **Mari kita breakdown ultra-detailed untuk pemula total:**

**Baris 1: `sys = tf([numerator], [denominator]);`**
- **`sys`** = nama variabel (Anda bisa ganti `sys` jadi `model`, `G`, `plant`, terserah — tapi konvensi pakai `sys`).
- **`tf(...)`** = fungsi MATLAB untuk buat transfer function.
- **`[numerator]`** = array angka di atas (misal: `[1]`, `[2, 3]`, `[5]`).
- **`[denominator]`** = array angka di bawah (misal: `[1, 1]`, `[1, 5, 6]`).
- **Semicolon `;`** di akhir = suppress output (kalau tidak pakai `;`, MATLAB akan print info model ke command window — tidak wajib, tapi lebih rapi pakai `;`).

**Contoh Variasi:**
```matlab
% Contoh 1: Model sederhana
sys1 = tf([1], [1, 1]);

% Contoh 2: Model dengan gain lebih besar
sys2 = tf([5], [1, 1]);

% Contoh 3: Model orde 2
sys3 = tf([1], [1, 2, 1]);
```

**Baris 2: `step(sys)`**
- **`step`** = fungsi MATLAB untuk simulasi step response.
- **`sys`** = variabel model yang sudah Anda buat di baris 1.
- **Tidak pakai semicolon** di akhir = MATLAB akan langsung tampilkan plot di figure window.

**Flow lengkap:**
1. Anda tulis `sys = tf([1], [1, 1]);` → MATLAB create model, simpan di variabel `sys`.
2. Anda tulis `step(sys)` → MATLAB ambil model dari `sys`, simulasi step input (0→1), hitung output sepanjang waktu, plot kurva.
3. Kurva muncul di layar → Anda screenshot → Anda interpretasi (rise time, overshoot, dll.) → done!

**Kesalahan syntax umum (Tidak Ditampilkan):**
1. ❌ **Typo nama variabel:**
   ```matlab
   sys = tf([1], [1, 1]);
   step(system);  % Error! Variabel namanya 'sys', bukan 'system'
   ```
   **Fix:** Nama variabel harus sama persis (case-sensitive di beberapa version MATLAB).

2. ❌ **Lupa bracket array:**
   ```matlab
   sys = tf(1, 1, 1);  % Error! num dan den harus dalam [ ]
   ```
   **Fix:**
   ```matlab
   sys = tf([1], [1, 1]);  % Correct
   ```

3. ❌ **Salah order num dan den:**
   ```matlab
   sys = tf([1, 1], [1]);  % Ini jalan, tapi hasilnya aneh (beda sistem)
   ```
   **Fix:** Pastikan num di depan, den di belakang. Ikuti definisi yang dosen berikan.

**Tips optimasi untuk laporan/presentasi:**
```matlab
% Pola lengkap dengan label dan grid
sys = tf([1], [1, 1]);
step(sys);
grid on;                    % Tampilkan grid
title('Step Response');     % Judul plot
xlabel('Time (seconds)');   % Label sumbu X
ylabel('Output');           % Label sumbu Y
```

**Hasil plot akan lebih professional** dengan judul dan label → cocok untuk screenshot ke laporan PR.

**Challenge level up:** Coba run 3 model berbeda (`sys1`, `sys2`, `sys3` seperti di atas) → screenshot ke-3 kurva → bandingkan: mana yang paling cepat? Mana yang punya overshoot? → tulis 2-3 kalimat perbandingan → kalau bisa, Anda sudah siap 100% untuk PR Pertemuan 4!

---

## Slide 17 — Dampak Perubahan Parameter (Kualitatif): "Aksi Lebih Kuat"

**Teks Slide (ditampilkan):**
- Jika "kekuatan aksi" meningkat (misalnya gain efektif meningkat), sering terlihat:
  - output bergerak lebih cepat menuju target,
  - overshoot/gelombang bisa meningkat (tergantung sistem).

**Cara membaca di MATLAB (ditampilkan):**
- Kurva lebih curam di awal → indikasi lebih cepat.
- Kurva melampaui lebih jauh → indikasi overshoot meningkat.

**Penekanan Konseptual (ditampilkan):**
- Ini intuisi awal untuk membaca plot; bukan aturan mutlak untuk semua sistem.

**Catatan Penting (tidak ditampilkan di slide)**
Jika dua plot berbeda, jangan hanya bilang "yang ini lebih bagus". Sebutkan metriknya: "rise time lebih kecil, tetapi overshoot lebih besar".

**Informasi Tambahan (Tidak Ditampilkan):**
**"Aksi lebih kuat" = "gain lebih besar" = sistem lebih agresif.** Mari kita breakdown dengan analogi yang gampang diingat:

**Analogi "Volume Musik":**
- **Gain kecil** (volume 1/10) = Musik pelan → bass dan treble juga pelan → respon "lembut."
- **Gain besar** (volume 10/10) = Musik kencang → bass dan treble juga kencang → respon "agresif."

**Di sistem kendali:**
- **Gain kecil:** Controller kasih "dorongan kecil" ke plant → output naik pelan → rise time besar, overshoot kecil.
- **Gain besar:** Controller kasih "dorongan kuat" ke plant → output naik cepat → rise time kecil, tapi overshoot bisa besar (kebablasan).

**Contoh Konkret (Kasus Motor):**
```matlab
% Gain kecil (aksi lemah)
sys1 = tf([1], [1, 1]);    % Gain = 1
step(sys1); hold on;

% Gain besar (aksi kuat)
sys2 = tf([5], [1, 1]);    % Gain = 5
step(sys2);
legend('Gain=1', 'Gain=5');
```

**Hasil yang Anda lihat:**
- **Kurva Gain=1:** Naik pelan, smooth, tidak overshoot (atau overshoot kecil).
- **Kurva Gain=5:** Naik cepat, curam, overshoot lebih besar.

**Visual Pattern Recognition (skill penting untuk UTS):**
- **Kurva curam di awal** (slope besar) → aksi kuat → rise time kecil.
- **Kurva landai di awal** (slope kecil) → aksi lemah → rise time besar.
- **Puncak tinggi (melewati y_ss)** → overshoot besar → aksi terlalu kuat (perlu diredam).

**Kesalahan interpretasi umum (Tidak Ditampilkan):**
- ❌ Mengira "gain besar selalu lebih baik." Padahal gain terlalu besar = overshoot besar = tidak nyaman/berbahaya.
- ❌ Mengira "gain kecil selalu buruk." Padahal untuk aplikasi yang butuh smooth (AC, cruise control), gain kecil justru ideal.

**Tips analisis untuk mahasiswa:**
Saat compare dua kurva (misal: gain berbeda), gunakan tabel comparison:

| Parameter | Gain Kecil | Gain Besar |
|-----------|------------|------------|
| Rise Time | Besar (lambat) | Kecil (cepat) |
| Overshoot | Kecil (smooth) | Besar (agresif) |
| Settling | Sedang | Bisa lebih lambat (karena overshoot) |
| Aplikasi Cocok | AC, comfort | Robot, speed-critical |

**Challenge:** Coba variasikan gain dari 1, 3, 5, 10 → plot semua dalam 1 figure pakai `hold on` → screenshot → buat tabel comparison seperti di atas → kalau bisa, Anda sudah paham konsep gain effect!

---

## Slide 18 — Dampak Perubahan Parameter (Kualitatif): Sistem Lebih "Lambat"

**Teks Slide (ditampilkan):**
- Jika sistem menjadi lebih lambat (konsep konstanta waktu membesar), biasanya:
  - rise time membesar,
  - settling time membesar,
  - output terlihat "berat" untuk mencapai target.

**Cara membaca di MATLAB (ditampilkan):**
- Kemiringan awal lebih kecil → naiknya lambat.
- Butuh waktu lebih panjang untuk "tenang" → settling lebih lama.

**Penekanan Konseptual (ditampilkan):**
- Parameter memengaruhi bentuk kurva; bentuk kurva adalah "bahasa" performa.

**Catatan Penting (tidak ditampilkan di slide)**
Saat membandingkan dua kurva, gunakan panah/lingkaran pada slide untuk menandai bagian yang berbeda (awal, puncak, dan saat stabil).

**Informasi Tambahan (Tidak Ditampilkan):**
**"Sistem lambat" biasanya karena konstanta waktu (τ, dibaca "tau") besar.** Konstanta waktu itu seperti "inersia" atau "kemalasan" sistem. **Analogi "Berat Badan Motor":**
- **Motor ringan (τ kecil):** Mudah digas, langsung ngebut → rise time kecil.
- **Motor berat (τ besar):** Berat digas, lambat akselerasi → rise time besar.

**Di sistem kendali:**
- **τ kecil:** Sistem "ringan," cepat respon.
- **τ besar:** Sistem "berat," lambat respon.

**Contoh Konkret (Kasus Orde 1):**
```matlab
% Sistem cepat (tau kecil)
sys_fast = tf([1], [0.5, 1]);   % tau = 0.5
step(sys_fast); hold on;

% Sistem lambat (tau besar)
sys_slow = tf([1], [5, 1]);     % tau = 5
step(sys_slow);
legend('Fast (tau=0.5)', 'Slow (tau=5)');
```

**Hasil yang Anda lihat:**
- **Kurva Fast:** Naik cepat, settling cepat (< 2 detik).
- **Kurva Slow:** Naik lambat, settling lambat (bisa > 20 detik).

**Visual Pattern Recognition:**
- **Kurva mencapai 63% dari final value dalam waktu singkat** → tau kecil (sistem cepat).
- **Kurva butuh waktu lama mencapai 63%** → tau besar (sistem lambat).

**Note:** 63% itu magic number untuk orde 1 — di waktu t=τ, output mencapai ~63% dari nilai final. Ini bukan formula yang perlu dihafalkan untuk UTS, tapi useful untuk quick check.

**Penyebab umum "sistem lambat" di dunia nyata:**
1. **Kapasitas besar:** Tank air besar → butuh waktu lama untuk isi (inersia termal/massa).
2. **Resistansi tinggi:** Filter udara kotor → aliran udara lambat.
3. **Gesekan besar:** Bearing motor aus → putaran lambat naik.

**Kesalahan interpretasi umum (Tidak Ditampilkan):**
- ❌ Mengira "lambat = buruk." Padahal untuk aplikasi tertentu (misal: pemanas air), lambat itu wajar dan acceptable (tidak perlu super cepat).
- ❌ Mengira "bisa dipercepat dengan naikkan gain saja." Padahal kalau plant-nya memang "berat" (τ besar karena kapasitas besar), naikkan gain cuma bikin overshoot, tidak signifikan percepat settling.

**Tips praktis:**
Kalau Anda lihat kurva yang "lambat banget" (butuh 50 detik baru stabil), jangan panik. **Cek konteks:**
- Kalau plant-nya memang besar (tank 1000 liter, ruangan 100m²), wajar lambat.
- Kalau plant-nya kecil tapi lambat → ada masalah (mungkin controller terlalu lemah, atau parameter salah).

**Challenge:** Coba bandingkan 3 sistem dengan tau berbeda (0.5, 2, 10) → plot dalam 1 figure → screenshot → tulis interpretasi "mana paling cepat, mana paling lambat, kenapa?" → kalau bisa, Anda paham konsep time constant!

---

## Slide 19 — Menghubungkan Gangguan & Spesifikasi: Cara Membaca Plot dengan Tujuan

**Teks Slide (ditampilkan):**
- Saat output terganggu atau saat melihat plot, tanyakan:
  - gangguan apa yang masuk akal? (beban/lingkungan/parameter/noise)
  - spesifikasi mana yang terdampak? (rise time/overshoot/settling/steady-state error)
  - konsekuensi praktisnya apa? (kenyamanan, safety, keausan, kualitas)

**Placeholder gambar/diagram (ditampilkan):**
- Checklist 3 kotak: `gangguan → gejala → spesifikasi`.

**Penekanan Konseptual (ditampilkan):**
- Presentasi yang baik selalu menghubungkan "sebab" (gangguan/parameter) dengan "akibat" (performa).

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda hanya menampilkan plot tanpa cerita, audiens tidak belajar apa-apa. Minimal satu kalimat sebab–akibat harus selalu ada di bawah plot.

**Informasi Tambahan (Tidak Ditampilkan):**
**Ini adalah "big picture thinking" — skill paling penting untuk jadi engineer, bukan sekedar operator.** (Tidak Ditampilkan) sering fokus di "gimana run MATLAB," tapi lupa **WHY we care** tentang metrik ini. **Mari kita hubungkan semuanya dengan framework 3-langkah:**

**Framework "Gangguan → Gejala → Spesifikasi → Konsekuensi":**

**Contoh Kasus: AC Ruangan**
1. **Gangguan:** Pintu dibuka → udara panas masuk (environmental disturbance).
2. **Gejala:** Suhu ruangan naik dari 24°C ke 27°C.
3. **Spesifikasi terdampak:**
   - **Steady-state error naik** (dari 0°C jadi 3°C error).
   - **Settling time:** Butuh waktu 10 menit untuk balik ke 24°C (lambat).
4. **Konsekuensi praktis:**
   - **Kenyamanan turun** → orang di ruangan gerah 10 menit.
   - **Boros energi** → AC harus kerja full power 10 menit.

**Contoh Kasus: Motor Conveyor**
1. **Gangguan:** Barang di conveyor bertambah → beban naik (load disturbance).
2. **Gejala:** Kecepatan motor turun dari 1000 RPM ke 900 RPM.
3. **Spesifikasi terdampak:**
   - **Steady-state error:** 100 RPM (10% error).
   - **Rise time (recovery):** Butuh 5 detik untuk balik ke 1000 RPM.
4. **Konsekuensi praktis:**
   - **Produksi melambat** → throughput turun 10%.
   - **Kualitas produk turun** → barang tidak terproses dengan waktu yang konsisten.

**Template Analisis untuk Mahasiswa:**
Setiap kali Anda lihat plot yang "aneh" atau dapat soal gangguan, gunakan template ini:

```
□ Identifikasi gangguan: _____ (load/environment/parameter/noise)
□ Gejala yang terlihat: _____ (offset/osilasi/lambat/tidak stabil)
□ Metrik yang terdampak: _____ (rise time/overshoot/settling/e_ss)
□ Konsekuensi praktis: _____ (kenyamanan/safety/biaya/kualitas)
□ Solusi yang mungkin: _____ (naikkan gain/tambah feedback/ganti sensor)
```

**Kesalahan thinking umum (Tidak Ditampilkan):**
- ❌ **Analisis terputus:** "Ada gangguan" (berhenti di situ, tidak lanjut ke metrik & konsekuensi).
- ❌ **Fokus di angka, lupa konteks:** "Overshoot 20%" (berhenti di situ, tidak tanya "apakah 20% acceptable atau tidak untuk aplikasi ini?").
- ❌ **Tidak connect ke real world:** "Settling time 10 detik" (tidak tanya "apakah 10 detik itu lama atau cepat untuk aplikasi ini?").

**Big Picture (Tidak Ditampilkan):**
Sistem kendali BUKAN hanya tentang **matematika** atau **MATLAB**. Itu hanya **tools**. Yang paling penting adalah:
1. **Understand the problem:** Gangguan apa yang sistem Anda hadapi?
2. **Analyze the impact:** Metrik mana yang terdampak? Seberapa parah?
3. **Evaluate the consequence:** Apakah ini acceptable atau perlu diperbaiki?
4. **Propose solution:** Controller apa atau parameter apa yang perlu diubah?

**Challenge level expert:** Ambil 1 sistem di kehidupan Anda (AC, motor kipas, charger HP, dll.) → identifikasi 1 gangguan yang sering terjadi → analisis pakai framework 4-langkah di atas → tulis 1 paragraf → kalau bisa, thinking Anda sudah level engineer!

---

## Slide 20 — Catatan Penting tentang MATLAB (Ekspektasi yang Jelas)

**Teks Slide (ditampilkan):**
- Anda **tidak** dinilai sebagai programmer MATLAB.
- Anda dinilai pada kemampuan:
  - menjalankan simulasi sederhana (pola `tf` + `step`),
  - membaca grafik,
  - menjelaskan hubungan gangguan ↔ performa.
- Jika MATLAB sulit dijalankan, Anda tetap bisa latihan dari screenshot plot dan menjelaskan maknanya.

**Penekanan Konseptual (ditampilkan):**
- Fokus: interpretasi dan komunikasi teknis yang jelas.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda memakai Octave atau platform lain, prinsipnya sama: yang penting adalah kurva respon dan interpretasinya, bukan aplikasinya.

**Informasi Tambahan (Tidak Ditampilkan):**
**Ini adalah slide "anxiety relief" — dosen paham (Tidak Ditampilkan) sering takut sama MATLAB.** Mari kita clear up semua kekhawatiran dengan **FAQ (Tidak Ditampilkan):**

**Q1: "Saya belum pernah coding, apakah saya akan gagal mata kuliah ini?"**
- **A:** TIDAK! Sistem kendali bukan mata kuliah programming. MATLAB hanya **tool**, bukan fokus utama. Yang dinilai adalah **interpretasi kurva** dan **reasoning engineering**, bukan skill coding.

**Q2: "Laptop saya tidak bisa install MATLAB (terlalu berat), gimana?"**
- **A:** Gunakan **Octave** (gratis, ringan, syntax 95% sama dengan MATLAB), atau gunakan **MATLAB Online** (browser-based, tidak perlu install), atau **minta screenshot plot dari teman** dan Anda interpretasi kurva dari screenshot. Yang penting adalah **interpretasi**, bukan siapa yang run code-nya.

**Q3: "Saya run code tapi error terus, apa yang salah?"**
- **A:** 90% error (Tidak Ditampilkan) adalah **typo** atau **bracket kurang**. Copy-paste code dari slide dosen → run → kalau error, compare character-by-character dengan template. Jangan panik!

**Q4: "Kalau UTS/ujian tidak boleh bawa laptop, gimana kita dikasih MATLAB?"**
- **A:** Dosen biasanya kasih **screenshot plot** di soal, bukan minta Anda run MATLAB di ujian. Anda cukup **baca kurva dari gambar** → identifikasi metrik → tulis interpretasi. Skill ini yang dilatih sekarang!

**Q5: "Apakah saya harus hafal syntax MATLAB?"**
- **A:** TIDAK perlu hafal! Cukup tahu **pola template:**
  ```matlab
  sys = tf([num], [den]);
  step(sys);
  ```
  Copy-paste template ini setiap kali butuh. Sisanya adalah **ubah angka** di num dan den sesuai soal.

**Tips Mengatasi "MATLAB Anxiety":**
1. **Start small:** Run 1 contoh sederhana (`sys = tf([1], [1,1]); step(sys);`) → kalau jalan, Anda sudah 50% siap!
2. **Practice with friends:** Kerja bareng teman yang jago MATLAB → dia run code, Anda interpretasi plot → eventually Anda bisa run sendiri.
3. **Use online resources:** MATLAB punya dokumentasi lengkap (mathworks.com) dan banyak tutorial YouTube (pilih yang basic/beginner).
4. **Ask for help early:** Jangan tunggu sampai deadline PR untuk minta bantuan — tanya dosen/asisten dari sekarang kalau ada kesulitan teknis.

**Mindset yang Benar:**
- ❌ "Saya harus jago MATLAB dulu baru bisa paham sistem kendali."
- ✅ "Saya belajar sistem kendali (konsep, interpretasi, reasoning), MATLAB hanya tool bantu untuk visualisasi."

**Challenge final untuk build confidence:** Download MATLAB/Octave → run code paling sederhana (`sys=tf([1],[1,1]); step(sys);`) → screenshot kurva → identifikasi "orde 1 atau orde 2?" → kalau berhasil, celebrate! Anda sudah melewati barrier psikologis terbesar (Tidak Ditampilkan)! 🎉

---

## Slide 21 — Ringkasan: Inti Pertemuan 4

**Teks Slide (ditampilkan):**
- Gangguan membuat output menyimpang dari target.
- Tiga jenis gangguan utama:
  - **beban**, **lingkungan**, **variasi parameter**.
- Performa respon waktu dinilai lewat istilah:
  - rise time, peak, settling time, steady-state error, overshoot.
- MATLAB dipakai untuk melihat dan membaca respon (preview).

**Penekanan Konseptual (ditampilkan):**
- Anda bisa menjelaskan performa sistem tanpa derivasi berat, cukup dengan membaca kurva dan menyebut metriknya.

**Catatan Penting (tidak ditampilkan di slide)**
Untuk presentasi, usahakan selalu menyertakan 1 gambar kurva respon yang dianotasi. Ini membuat kesimpulan Anda terlihat berbasis data (meski data dari simulasi).

**Informasi Tambahan (Tidak Ditampilkan):**
**Ini adalah "checkpoint" — cek apakah Anda sudah bisa semua yang diajarkan di Pertemuan 4.** Gunakan checklist ini untuk self-assessment:

**□ Checklist Konsep ((Tidak Ditampilkan) WAJIB bisa semua ini):**
1. ☐ **Bisa sebutkan 3 jenis gangguan** (load, environment, parameter) + 1 contoh masing-masing.
2. ☐ **Bisa bedakan d(t) vs n(t)** (gangguan plant vs gangguan sensor).
3. ☐ **Bisa sebutkan 4 gejala gangguan** (offset, osilasi, lambat, tidak stabil).
4. ☐ **Hafal formula e = r - y** dan **%OS = [(y_peak - y_ss) / y_ss] × 100%**.
5. ☐ **Bisa bedakan transien vs steady-state** (fase awal vs fase akhir).
6. ☐ **Hafal 4 metrik emas** (rise time, peak, settling time, steady-state error) + makna masing-masing.
7. ☐ **Paham trade-off cepat vs overshoot** (fast = overshoot besar, slow = smooth).
8. ☐ **Bisa run code MATLAB sederhana** (`sys = tf([...], [...]); step(sys);`) atau minimal tahu cara copy-paste.
9. ☐ **Bisa identifikasi metrik dari plot** (secara visual, tidak perlu angka persis).
10. ☐ **Bisa tulis interpretasi 3-5 kalimat** dari 1 plot step response.

**□ Checklist Skill (Yang harus Anda practice sebelum PR):**
1. ☐ **Lihat 1 plot step response → identifikasi "ada overshoot atau tidak?"**
2. ☐ **Lihat 1 plot step response → kira-kira rise time-nya berapa detik? (rough estimate OK)**
3. ☐ **Compare 2 plot → mana yang lebih cepat? Mana yang lebih smooth?**
4. ☐ **Diberikan soal gangguan → bisa jelaskan "metrik mana yang terdampak?"**
5. ☐ **Diberikan screenshot MATLAB plot → bisa tulis interpretasi 1 paragraf**

**Tips Self-Study (Tidak Ditampilkan):**
1. **Review Slides Pertemuan 4** → highlight 10 poin checklist konsep di atas → pastikan Anda bisa jelaskan masing-masing tanpa lihat slide (test diri sendiri).
2. **Practice dengan Real Data:** Google search "step response matlab" → ambil 3 gambar kurva random → coba identifikasi metrik dari ke-3 kurva → compare dengan teman → diskusikan jika beda interpretasi.
3. **Prepare for Pertemuan 5:** Pertemuan 4 adalah "pengenalan istilah," Pertemuan 5 adalah "prosedur detail membaca kurva." Kalau Anda sudah bisa checklist di atas, Anda akan sangat siap untuk Pert. 5!

**Motivasi Penutup (Tidak Ditampilkan):**
Pertemuan 4 ini mungkin terasa **overwhelming** (banyak istilah baru, MATLAB pertama kali, formula baru). Tapi percayalah: **Ini adalah fondasi paling penting di sistem kendali.** Kalau Anda invest waktu sekarang untuk:
- Hafal 4 metrik emas,
- Practice baca 5-10 plot,
- Paham konsep gangguan & trade-off,

...maka **Pertemuan 5-15 akan jadi jauh lebih mudah**, karena semua materi berikutnya adalah **building on top** dari fondasi Pert. 4 ini.

**Analogi:** Pertemuan 4 = Belajar "ABC" dan "123" di TK. Terdengar sederhana, tapi ini adalah building block untuk baca-tulis dan matematika di masa depan. Sama dengan sistem kendali — metrik performa ini adalah "ABC" Anda. Master sekarang, benefit selamanya! 💪

---

## Slide 22 — PR (MATLAB Project) — Gangguan & Spesifikasi Performa

**Teks Slide (ditampilkan):**
- Tujuan PR: mengaitkan **gangguan/parameter** dengan perubahan **performa respon waktu**.

**Instruksi (ditampilkan):**
1. Gunakan model `sys` yang diberikan (numerator/denominator disediakan).
2. Plot baseline: `step(sys)`.
3. Catat (dari plot):
  - rise time,
  - overshoot,
  - settling time,
  - steady-state error.
4. Buat 1–2 variasi parameter/model sesuai arahan (misalnya nilai sedikit berbeda).
5. Tulis kesimpulan sebab–akibat: "perubahan apa menyebabkan apa".

**Keluaran (ditampilkan):**
- 1-2 halaman ringkas (PDF atau Word):
  - screenshot plot baseline + variasi,
  - penjelasan singkat perubahan spesifikasi (verbal + angka jika ada),
  - 3–5 poin kesimpulan.

**Batasan (ditampilkan):**
- Tidak perlu Laplace/transfer function/tuning.
- Fokus pada interpretasi grafik dan logika sebab–akibat.

**Penekanan Konseptual (ditampilkan):**
- PR ini melatih **skill interpretasi kurva** dan **reasoning sebab-akibat** — fondasi untuk perancangan controller nanti.

**Catatan Penting (tidak ditampilkan di slide)**
Gunakan format yang rapi: satu gambar plot = satu paragraf interpretasi. Hindari menempel banyak plot tanpa penjelasan; lebih baik sedikit tetapi jelas. Tips: PR ini sengaja meminta Anda mengubah parameter dan melihat dampaknya. Ini melatih logika *sebab–akibat* — "saya mengubah X, dan hasilnya Y berubah menjadi Z". Kemampuan ini akan sangat berguna saat Anda mulai merancang pengendali di pertemuan-pertemuan selanjutnya.

**Informasi Tambahan (Tidak Ditampilkan):**
**Ini adalah PR pertama Anda yang "hands-on" dengan MATLAB dan interpretasi kurva.** Jangan panik — ikuti SOP di bawah ini step-by-step:

**SOP Mengerjakan PR ((Tidak Ditampilkan)):**

**□ Step 1: Setup Environment (5-10 menit)**
1. Download/install MATLAB atau Octave (atau pakai MATLAB Online).
2. Buat folder khusus PR (misal: "PR_Pertemuan4").
3. Buat file baru `pr4.m` di folder tersebut.

**□ Step 2: Run Baseline (10 menit)**
1. Copy-paste code baseline yang dosen berikan ke `pr4.m`. Contoh:
   ```matlab
   % Baseline System
   sys_baseline = tf([1], [1, 1]);
   step(sys_baseline);
   grid on;
   title('Baseline Step Response');
   xlabel('Time (s)');
   ylabel('Output');
   ```
2. Run code (tekan F5 atau klik "Run").
3. Screenshot plot yang muncul → save sebagai `baseline.png`.

**□ Step 3: Identifikasi Metrik dari Plot Baseline (15 menit)**
1. Buka plot `baseline.png` → zoom in kalau perlu.
2. Identifikasi (rough estimate OK):
   - Rise time: ____ detik (dari grafik, kira-kira waktu naik dari bawah sampai hampir stabil)
   - Overshoot: Ada/Tidak? Kalau ada, kira-kira ____% (lihat seberapa tinggi melewati garis stabil)
   - Settling time: ____ detik (kapan kurva benar-benar datar)
   - Steady-state error: ____ (kurva stabil di nilai berapa? Bandingkan dengan target 1.0)
3. Tulis dalam tabel:
   | Metrik | Nilai |
   |--------|-------|
   | Rise Time | ~ 2 detik |
   | Overshoot | Tidak ada (orde 1) |
   | Settling Time | ~ 4 detik |
   | Steady-state Error | ~ 0 (stabil di 1.0) |

**□ Step 4: Buat Variasi (20 menit)**
1. Copy code baseline → paste di bawahnya → ubah parameter sesuai instruksi dosen. Contoh:
   ```matlab
   % Variasi 1: Gain lebih besar
   sys_var1 = tf([5], [1, 1]);    % Ubah gain dari 1 jadi 5
   figure;                         % Buat figure baru
   step(sys_var1);
   grid on;
   title('Variasi 1: Gain = 5');
   ```
2. Run code → screenshot → save sebagai `variasi1.png`.
3. Identifikasi metrik variasi 1 → tulis dalam tabel (sama seperti step 3).
4. Repeat untuk variasi 2 (jika ada instruksi variasi kedua dari dosen).

**□ Step 5: Compare & Analyze (15 menit)**
1. Buat tabel comparison:
   | Metrik | Baseline | Variasi 1 | Variasi 2 |
   |--------|----------|-----------|-----------|
   | Rise Time | 2s | 0.5s | ... |
   | Overshoot | 0% | 10% | ... |
   | Settling | 4s | 3s | ... |
   | e_ss | 0 | 0 | ... |
2. Identifikasi pola: "Parameter apa yang berubah? Metrik mana yang terpengaruh? Arahnya naik atau turun?"

**□ Step 6: Tulis Kesimpulan Sebab-Akibat (10 menit)**
Format template:
```
Kesimpulan:
1. Perubahan gain dari 1 ke 5 menyebabkan rise time turun dari 2s jadi 0.5s (sistem lebih cepat).
2. Namun, overshoot naik dari 0% jadi 10% (trade-off kecepatan vs smoothness).
3. Settling time relatif sama (4s vs 3s) — tidak signifikan berbeda.
4. Steady-state error tetap nol untuk semua variasi (karena ... [alasan]).
5. Rekomendasi: Jika prioritas kecepatan, pakai gain 5. Jika prioritas smoothness, pakai gain 1.
```

**□ Step 7: Format Laporan (15 menit)**
Format laporan 1-2 halaman:
```
Judul: PR Pertemuan 4 — Analisis Gangguan & Spesifikasi Performa
Nama: _____
NIM: _____

1. Baseline System
   - Model: sys = tf([1], [1, 1])
   - Screenshot: [paste baseline.png]
   - Metrik: [tabel metrik baseline]

2. Variasi 1: [Deskripsi perubahan]
   - Model: sys = tf([5], [1, 1])
   - Screenshot: [paste variasi1.png]
   - Metrik: [tabel metrik variasi 1]

3. Comparison & Analysis
   - [tabel comparison 3 kolom]

4. Kesimpulan Sebab-Akibat
   1. ...
   2. ...
   3. ...
   4. ...
   5. ...
```

**□ Step 8: Self-Check Before Submit (5 menit)**
Checklist kualitas laporan:
- ☐ Semua screenshot jelas (tidak blur, ada grid, ada label)?
- ☐ Semua metrik terisi (tidak ada yang kosong)?
- ☐ Kesimpulan ada reasoning ("karena...," "sehingga..."), bukan cuma statement?
- ☐ Tidak ada typo di nama/NIM?
- ☐ Format rapih (aligned, tidak berantakan)?

**Kesalahan Umum (Tidak Ditampilkan) yang HARUS Dihindari:**
1. ❌ **Submit banyak plot tanpa interpretasi** → Dosen tidak tahu Anda paham apa.
   - ✅ **Fix:** Setiap plot harus punya minimal 2-3 kalimat penjelasan.

2. ❌ **Tabel metrik kosong atau "N/A" semua** → Menunjukkan Anda tidak baca kurva.
   - ✅ **Fix:** Kalau angka sulit dibaca persis, tulis "~2 detik" (tilde = approximately) — lebih baik rough estimate daripada kosong.

3. ❌ **Kesimpulan cuma copy-paste definisi dari slide** → Dosen mau lihat reasoning Anda, bukan copas teori.
   - ✅ **Fix:** Tulis dengan bahasa sendiri + hubungkan dengan plot spesifik Anda.

4. ❌ **Tidak ada comparison** → PR minta Anda bandingkan baseline vs variasi, tapi Anda cuma tampilkan dua plot terpisah tanpa analisis perbedaan.
   - ✅ **Fix:** Buat tabel comparison atau minimal 1 paragraf "Plot A lebih cepat dari Plot B karena...".

5. ❌ **Laporan terlalu panjang (> 3 halaman)** → Dosen tidak punya waktu baca essay 10 halaman.
   - ✅ **Fix:** Stick to 1-2 halaman. Fokus di **what changed** dan **why it matters**, bukan cerita panjang lebar.

**Tips Bonus untuk Nilai Maksimal:**
1. **Tambahkan anotasi di screenshot:** Pakai PowerPoint/Paint untuk tambah panah + text "Overshoot 10%" di plot → lebih professional.
2. **Bandingkan dengan literatur:** Misal: "Overshoot 10% tergolong acceptable menurut standar industri (< 20%)."
3. **Relate to real application:** Misal: "Sistem dengan rise time 0.5s cocok untuk robot industri yang butuh respon cepat."

**Estimasi Waktu Total:** 1.5 - 2 jam ((Tidak Ditampilkan) yang pertama kali). Setelah PR ini, PR berikutnya akan lebih cepat karena Anda sudah punya template!
