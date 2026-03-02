# Analisa dan Desain Sistem Kendali (S1 Teknik Elektro)
# Pertemuan 3 — Konfigurasi Sistem Kendali Berdasarkan Letak Kendali & Jenis Pengendali

## Slide 1 — Pengantar Pertemuan 3 dan Rekap Pertemuan 2

**Teks Slide (ditampilkan):**
- Pertemuan 2 membedakan **open-loop** dan **closed-loop**.
- Open-loop: keluaran mengikuti setelan awal; **tidak ada koreksi otomatis**.
- Closed-loop: keluaran diukur; sistem melakukan **koreksi berbasis umpan balik** saat kondisi berubah.
- Pertemuan 3 membantu Anda memahami **letak kendali** dan **cara menyusun loop** (direct, single-loop, cascade).

**Contoh Nyata (ditampilkan):**
- AC ruangan dan kontrol kecepatan motor sama-sama closed-loop, tetapi penempatan sensor dan titik koreksinya bisa berbeda sehingga hasilnya juga berbeda.

**Mekanisme Kerja (ditampilkan):**
1. Tentukan variabel yang ingin Anda jaga (misalnya suhu atau kecepatan).
2. Tentukan titik pengukuran yang representatif (sensor).
3. Tentukan titik aksi koreksi (aktuator) yang efektif memengaruhi proses.
4. Pilih konfigurasi loop yang sesuai (direct, single-loop, atau cascade).
5. Pilih jenis aksi kendali secara konseptual (misalnya on–off atau proporsional).

**Penekanan Konseptual (ditampilkan):**
- Konfigurasi kendali adalah keputusan desain: letak sensor/aktuator dan struktur loop sangat menentukan kualitas pengendalian.

**Catatan Penting (tidak ditampilkan di slide)**
Open-loop dan closed-loop adalah pondasi. Pada konfigurasi apa pun, Anda selalu bisa menelusuri tiga hal: apa yang diukur, apa yang dibandingkan, dan apa yang diubah. Pada pertemuan ini, fokusnya bukan “ada feedback atau tidak” saja, tetapi juga “di mana feedback diambil” dan “bagaimana loop disusun” sehingga respons terhadap gangguan menjadi lebih baik atau justru bermasalah.

## Slide 2 — Apa Itu “Letak Kendali” dalam Sistem Kendali?

**Teks Slide (ditampilkan):**
- **Letak kendali** adalah posisi fungsional “mengukur dan mengoreksi” di sepanjang rantai proses.
- Ini bukan sekadar lokasi fisik; yang penting adalah **posisi dalam alur sinyal/aksi**.
- Letak kendali terkait dua keputusan:
  - variabel apa yang Anda **kendalikan** (target),
  - variabel apa yang Anda **manipulasi** (aksi melalui aktuator).

**Contoh Nyata (ditampilkan):**
- Pompa air: kendali bisa berbasis **level tandon** (pelampung) atau **tekanan pipa** (pressure sensor).

**Mekanisme Kerja (ditampilkan):**
1. Tentukan variabel target (level, suhu, kecepatan, tekanan).
2. Pilih sensor yang mengukur variabel target secara representatif.
3. Pilih aktuator/variabel manipulasi yang paling efektif (daya, tegangan, valve, duty).
4. Pastikan aksi aktuator memang mengubah variabel target secara nyata.

**Penekanan Konseptual (ditampilkan):**
- Letak kendali = “di mana Anda mengukur dan mengoreksi”; keputusan ini memengaruhi kecepatan respons dan ketahanan gangguan.

**Catatan Penting (tidak ditampilkan di slide)**
Saat dua sistem terlihat sama (misalnya sama-sama “mengatur suhu”), performanya bisa berbeda karena variabel yang diukur tidak sama, penempatan sensornya tidak representatif, atau aktuatornya tidak efektif. Karena itu, saat menilai desain, biasakan menanyakan: “sensor mengukur apa?” dan “aktuator mengubah apa?”.

## Slide 3 — Mengapa Letak Kendali Penting bagi Kinerja dan Keamanan?

**Teks Slide (ditampilkan):**
- Proses nyata punya:
  - keterlambatan,
  - sensor tidak ideal,
  - gangguan.
- Sensor “terlalu jauh” dari sumber gangguan → koreksi terlambat.
- Sensor sangat sensitif tetapi noisy → koreksi bisa berlebihan (risiko osilasi).
- Letak kendali juga memengaruhi **keselamatan** (mode kegagalan, batas perangkat).

**Contoh Nyata (ditampilkan):**
- Termostat dekat hembusan AC membaca suhu “lebih dingin” dari area pengguna → AC cepat mati → ruangan terasa tidak nyaman.

**Mekanisme Kerja (ditampilkan):**
1. Gangguan muncul (pintu dibuka, beban motor berubah, suhu input berubah).
2. Sensor membaca perubahan (cepat/lambat/bias).
3. Pengendali membuat keputusan berdasarkan pembacaan sensor.
4. Aktuator memberi aksi koreksi pada proses.
5. Jika informasi tidak representatif, koreksi jadi kurang/lebih → respons lambat, berosilasi, atau berisiko.

**Penekanan Konseptual (ditampilkan):**
- Kinerja kendali dibatasi kualitas informasi dan jalur koreksi; letak sensor/aktuator sering lebih menentukan daripada sekadar “memilih jenis pengendali”.

**Catatan Penting (tidak ditampilkan di slide)**
Jika hasil kendali terasa “aneh”, penyebabnya sering bukan karena teori yang salah, tetapi karena titik ukur dan titik aksi tidak tepat. Ini juga alasan mengapa diagram blok penting: diagram memaksa Anda menuliskan jalur sinyal dan jalur aksi secara eksplisit.

## Slide 4 — Kendali Langsung (Direct Control): Definisi dan Ide Dasar

**Teks Slide (ditampilkan):**
- **Direct control (kendali langsung)**: sensor → keputusan sederhana → aktuator.
- Tidak ada struktur loop bertingkat; sering berbentuk on–off berbasis ambang.
- Cocok bila:
  - toleransi variasi cukup besar,
  - tidak perlu pengaturan halus,
  - biaya/kompleksitas harus rendah.

**Contoh Nyata (ditampilkan):**
- Termostat sederhana yang menyalakan/mematikan pemanas berdasarkan suhu terukur.

**Mekanisme Kerja (ditampilkan):**
1. Sensor membaca variabel target (misalnya suhu).
2. Nilai dibandingkan dengan ambang/setpoint sederhana.
3. Jika di bawah ambang → pemanas menyala; jika di atas ambang → pemanas mati.
4. Saat kondisi berubah, pembacaan berubah dan aksi diulang.

**Penekanan Konseptual (ditampilkan):**
- Direct control menekankan alur “ukur → putuskan → aksi”; sederhana, tetapi mudah berfluktuasi saat kondisi berubah.

**Catatan Penting (tidak ditampilkan di slide)**
Direct control sering “cukup” untuk utilitas (misalnya pengisian tandon, pemanas sederhana), tetapi tidak ideal untuk kebutuhan kenyamanan atau kualitas proses yang ketat. Yang perlu Anda perhatikan adalah konsekuensi switching (nyala/mati) yang bisa sering terjadi.

## Slide 5 — Kendali Langsung: Karakteristik dan “Diagram” dalam Kata-kata

**Teks Slide (ditampilkan):**
- Diagram konseptual (verbal):
  - variabel target (diukur) → pembanding/aturan → perintah → aktuator → proses → keluaran.
- Keputusan sering berbasis ambang: ON/OFF.
- Ambang terlalu sensitif → switching berulang (chattering) → aktuator cepat aus.

**Contoh Nyata (ditampilkan):**
- Level switch (pelampung) pada pompa tandon.

**Mekanisme Kerja (ditampilkan):**
1. Pelampung mengikuti naik-turun level air.
2. Level melewati batas bawah → kontak menutup → pompa menyala.
3. Pompa mengisi tandon → level naik.
4. Level melewati batas atas → kontak membuka → pompa mati.
5. Penggunaan air menurunkan level → siklus berulang.

**Penekanan Konseptual (ditampilkan):**
- Keputusan berbasis ambang membuat keluaran cenderung berayun di sekitar batas.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda melihat sistem on–off yang “sering bunyi klik” atau sering hidup-mati, itu biasanya tanda ambang terlalu sempit atau sensor terlalu noisy. Tanpa rumus pun, Anda bisa menilai masalahnya lewat pola switching dan kondisi gangguan.

## Slide 6 — Direct Control: Kapan Tepat Dipilih dan Batasannya

**Teks Slide (ditampilkan):**
- Direct control tepat bila:
  - tujuan sederhana,
  - fluktuasi kecil dapat diterima,
  - biaya/perawatan harus minimal.
- Batasan utama:
  - kontrol cenderung kasar,
  - switching bisa sering,
  - sulit menghadapi gangguan kompleks.
- Jika butuh respons lebih halus → pertimbangkan single-loop.

**Contoh Nyata (ditampilkan):**
- Kipas pendingin komputer mode on/off → suara mendadak saat ambang tercapai.

**Mekanisme Kerja (ditampilkan):**
1. Sistem membandingkan nilai terukur dengan ambang.
2. Melewati ambang → aktuator masuk mode aksi (sering maksimum).
3. Nilai turun/naik melewati ambang balik → aktuator berhenti.
4. Kondisi cepat berubah → switching berulang → keausan dan gangguan kenyamanan.

**Penekanan Konseptual (ditampilkan):**
- Direct control adalah opsi “cukup baik” untuk banyak sistem, tetapi tidak cocok jika dibutuhkan kestabilan yang halus.

**Catatan Penting (tidak ditampilkan di slide)**
Saat memilih direct control, Anda sebaiknya sudah punya alasan konteks: toleransi output, risiko, dan keterbatasan perangkat. Jika sistem menyangkut keselamatan atau kualitas yang ketat, konfigurasi yang lebih terstruktur biasanya diperlukan.

## Slide 7 — Single-loop Feedback Control: Definisi dan Konfigurasi

**Teks Slide (ditampilkan):**
- **Single-loop feedback**: satu variabel keluaran diukur sebagai umpan balik untuk koreksi.
- Struktur inti:
  - setpoint/referensi,
  - output terukur,
  - error (selisih konseptual),
  - pengendali → aktuator → plant.
- Ini konfigurasi yang sangat umum pada sistem kendali.

**Contoh Nyata (ditampilkan):**
- Kontrol kecepatan motor DC pada conveyor agar stabil meskipun beban berubah.

**Mekanisme Kerja (ditampilkan):**
1. Tetapkan target (referensi) kecepatan.
2. Sensor mengukur kecepatan aktual.
3. Bandingkan target vs aktual → error.
4. Pengendali mengubah perintah ke driver motor untuk menambah/mengurangi torsi.
5. Saat beban berubah, sensor membaca perubahan dan loop mengoreksi kembali.

**Penekanan Konseptual (ditampilkan):**
- Single-loop menutup loop informasi sehingga sistem dapat mengoreksi diri terhadap gangguan (selama sensor dan aktuasi memadai).

**Catatan Penting (tidak ditampilkan di slide)**
Pada single-loop, kualitas kendali sangat bergantung pada sensor (apa yang diukur) dan aktuator (apa yang bisa diubah). Jika sensor lambat atau bias, koreksi juga akan salah atau terlambat.

## Slide 8 — Single-loop vs Direct Control: Apa Bedanya Secara Desain?

**Teks Slide (ditampilkan):**
- Direct control:
  - keputusan berbasis ambang,
  - aksi diskrit (sering on/off),
  - output cenderung berayun.
- Single-loop:
  - keputusan berbasis error,
  - koreksi bisa lebih bertahap (konseptual),
  - output cenderung lebih stabil.
- Konsekuensi single-loop:
  - sensor lebih penting,
  - sistem lebih kompleks,
  - desain buruk bisa memicu osilasi.

**Contoh Nyata (ditampilkan):**
- AC modern dengan kapasitas variabel terasa lebih halus dibanding sistem pendingin on–off.

**Mekanisme Kerja (ditampilkan):**
1. Direct control: menunggu ambang → switching → output berayun.
2. Single-loop: memonitor error → koreksi bertahap → output lebih stabil.
3. Jika loop terlalu agresif atau sensor noisy → bisa muncul osilasi (konseptual).

**Penekanan Konseptual (ditampilkan):**
- Single-loop menaikkan performa, tetapi menambah tuntutan kualitas sensor dan desain.

**Catatan Penting (tidak ditampilkan di slide)**
Jangan berasumsi closed-loop “pasti lebih baik” dalam semua kondisi. Closed-loop bisa bermasalah jika sensor buruk, ada delay besar, atau aksi koreksi tidak sesuai arah perubahan yang terjadi.

## Slide 9 — Contoh Single-loop: Kontrol Kecepatan Motor (Konseptual)

**Teks Slide (ditampilkan):**
- Tujuan: kecepatan mendekati target meski beban berubah.
- Tanpa feedback: beban naik → motor melambat.
- Dengan single-loop: pelambatan terdeteksi → koreksi daya/torsi.
- Faktor kunci:
  - sensor kecepatan representatif,
  - driver/aktuator mampu mengubah torsi.

**Contoh Nyata (ditampilkan):**
- Conveyor lini produksi yang butuh laju konstan agar jarak antar produk stabil.

**Mekanisme Kerja (ditampilkan):**
1. Setpoint kecepatan ditentukan sesuai kebutuhan proses.
2. Encoder membaca putaran poros secara periodik.
3. Aktual < target → perintah daya naik; aktual > target → perintah daya turun.
4. Driver menyesuaikan suplai ke motor.
5. Beban bertambah → kecepatan turun → loop mengembalikan kecepatan.

**Penekanan Konseptual (ditampilkan):**
- Kendali kecepatan efektif bila pengukuran akurat dan aktuasi cukup cepat.

**Catatan Penting (tidak ditampilkan di slide)**
Jika sensor kecepatan tidak benar (misalnya slip atau pemasangan tidak tepat), sistem akan “mengoreksi” berdasarkan data yang salah. Dalam presentasi, pastikan Anda menyebutkan apa yang diukur (kecepatan poros) dan apa yang diubah (daya/tegangan/duty driver).

## Slide 10 — Contoh Single-loop: Kontrol Suhu AC (Thermostat Closed-loop)

**Teks Slide (ditampilkan):**
- Variabel target: suhu ruangan.
- Aksi koreksi: kompresor/kipas/kapasitas pendinginan.
- AC sederhana bisa on–off; AC modern bisa bertahap (inverter), tetapi konsep loop tetap sama.
- Penempatan sensor suhu sangat memengaruhi kualitas kontrol.

**Contoh Nyata (ditampilkan):**
- AC ruang kelas target 24°C; suhu berubah karena pintu dibuka dan jumlah orang berubah.

**Mekanisme Kerja (ditampilkan):**
1. Set suhu target ditetapkan.
2. Sensor membaca suhu ruangan (atau area sensor).
3. Error konseptual terbentuk: ruangan lebih panas/dingin dari target.
4. AC menaikkan/menurunkan kapasitas pendinginan (atau on–off).
5. Gangguan lingkungan menaikkan suhu → sensor membaca → sistem mengoreksi.

**Penekanan Konseptual (ditampilkan):**
- Performa kontrol suhu sangat dipengaruhi konfigurasi sensor dan jalur koreksi.

**Catatan Penting (tidak ditampilkan di slide)**
Jika sensor berada di lokasi yang bias (misalnya terkena hembusan langsung), sistem akan salah menilai kondisi ruangan. Ini contoh kuat bahwa “letak kendali” bukan teori abstrak: pemasangan sensor bisa menentukan kenyamanan dan stabilitas.

## Slide 11 — Cascade Control: Definisi dan Alasan Menggunakan Struktur Bertingkat

**Teks Slide (ditampilkan):**
- **Cascade control**: dua loop (atau lebih) dengan hirarki.
- Loop utama (outer/master): menjaga variabel tujuan akhir.
- Loop sekunder (inner/slave): menjaga variabel perantara yang lebih cepat dan dekat dengan aktuator.
- Manfaat utama: gangguan cepat diredam lebih dini oleh loop sekunder.

**Contoh Nyata (ditampilkan):**
- Boiler: loop utama suhu, loop sekunder flow atau energi pemanas.

**Mekanisme Kerja (ditampilkan):**
1. Loop utama memonitor variabel akhir (misalnya suhu outlet).
2. Loop utama menghasilkan setpoint internal untuk loop sekunder.
3. Loop sekunder memonitor variabel perantara dan mengoreksi aktuator dengan cepat.
4. Gangguan cepat ditangani loop sekunder sebelum menjadi error besar pada variabel utama.
5. Loop utama menyesuaikan setpoint internal agar tujuan akhir tercapai.

**Penekanan Konseptual (ditampilkan):**
- Cascade menambah loop untuk menangani gangguan cepat melalui variabel perantara yang responsif.

**Catatan Penting (tidak ditampilkan di slide)**
Cascade masuk akal jika ada variabel perantara yang lebih cepat diukur dan lebih cepat dikoreksi dibanding variabel akhir. Jika tidak ada variabel perantara yang “lebih cepat”, cascade cenderung menambah kompleksitas tanpa manfaat nyata.

## Slide 12 — Struktur Cascade: Hubungan Outer Loop dan Inner Loop

**Teks Slide (ditampilkan):**
- Outer loop: keputusan “strategis” berdasarkan hasil akhir.
- Inner loop: eksekusi cepat agar aktuator mengikuti perintah dengan stabil.
- Syarat penting:
  - inner loop harus lebih cepat,
  - variabel inner loop dekat aktuator dan relevan untuk gangguan.

**Contoh Nyata (ditampilkan):**
- Motor: outer loop kecepatan, inner loop arus untuk respons torsi dan pembatasan lonjakan.

**Mekanisme Kerja (ditampilkan):**
1. Outer loop menetapkan target kecepatan.
2. Error kecepatan menghasilkan target internal arus/torsi.
3. Inner loop membaca arus aktual dan mengatur driver agar arus mengikuti target.
4. Beban berubah → inner loop merespons cepat menyesuaikan torsi.
5. Outer loop memantau kecepatan dan menyesuaikan target internal bila perlu.

**Penekanan Konseptual (ditampilkan):**
- Cascade efektif hanya jika inner loop benar-benar cepat dan dekat aktuator.

**Catatan Penting (tidak ditampilkan di slide)**
Dalam presentasi, pastikan Anda menekankan hubungan “setpoint internal”: output outer loop menjadi target untuk inner loop. Ini pembeda utama cascade dibanding single-loop.

## Slide 13 — Contoh Cascade: Boiler Temperature + Flow Control

**Teks Slide (ditampilkan):**
- Proses termal sering lambat (kapasitas termal, pencampuran).
- Gangguan dari flow/suhu input bisa terjadi lebih cepat daripada perubahan suhu outlet.
- Loop sekunder mengendalikan variabel cepat (flow/energi) untuk meredam gangguan lebih awal.

**Contoh Nyata (ditampilkan):**
- Pemanas air industri: loop utama menjaga suhu outlet, loop sekunder menjaga flow/posisi valve atau daya pemanas.

**Mekanisme Kerja (ditampilkan):**
1. Sensor suhu outlet memberi informasi ke loop utama.
2. Loop utama menentukan kebutuhan aksi pemanasan (konseptual).
3. Loop utama menetapkan setpoint internal untuk loop sekunder (target flow/valve/energi).
4. Loop sekunder mengoreksi aktuator dengan cepat.
5. Gangguan flow ditangani cepat → suhu outlet lebih mudah dijaga.

**Penekanan Konseptual (ditampilkan):**
- Pada proses termal lambat, mengendalikan variabel cepat membantu mencegah error suhu membesar.

**Catatan Penting (tidak ditampilkan di slide)**
Saat menjelaskan, sebutkan “mengapa” loop sekunder lebih cepat: flow/posisi valve biasanya bereaksi cepat terhadap aktuator, sementara suhu outlet berubah lebih lambat karena inersia termal.

## Slide 14 — Contoh Cascade: Motor Current Loop + Speed Loop

**Teks Slide (ditampilkan):**
- Intuisi motor:
  - arus ↔ torsi (konseptual),
  - kecepatan adalah hasil torsi melawan beban dan inersia.
- Gangguan beban butuh respons torsi cepat.
- Solusi: loop arus cepat (inner), loop kecepatan (outer).
- Loop arus juga berfungsi sebagai pembatas keselamatan (arus berlebih).

**Contoh Nyata (ditampilkan):**
- Drive motor robot kecil: loop kecepatan menjaga tracking, loop arus menahan lonjakan saat start/stop.

**Mekanisme Kerja (ditampilkan):**
1. Outer loop membaca kecepatan dan membandingkan dengan target.
2. Outer loop menghasilkan target arus/torsi.
3. Inner loop mengatur driver agar arus mengikuti target dengan cepat.
4. Beban naik mendadak → inner loop menaikkan torsi → kecepatan lebih stabil.
5. Outer loop menyesuaikan target arus bila kecepatan masih menyimpang.

**Penekanan Konseptual (ditampilkan):**
- Cascade memisahkan tujuan akhir (kecepatan) dari aksi cepat (arus/torsi) agar respons cepat dan aman.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda menampilkan diagram cascade motor, pastikan loop arus digambar “di dalam” dan dekat driver/aktuator. Ini membantu audiens memahami bahwa loop arus bekerja lebih cepat dibanding loop kecepatan.

## Slide 15 — Jenis Pengendali: Kendali On–Off (Konseptual)

**Teks Slide (ditampilkan):**
- **On–off**: keluaran pengendali hanya dua keadaan (nyala/mati).
- Dapat dipakai pada direct control maupun closed-loop.
- Kelebihan: sederhana dan andal.
- Kekurangan: output cenderung berosilasi di sekitar target.
- Sering memakai rentang ambang atas–bawah untuk mengurangi switching berlebih.

**Contoh Nyata (ditampilkan):**
- Water heater rumah: pemanas menyala saat suhu turun, mati saat suhu cukup.

**Mekanisme Kerja (ditampilkan):**
1. Sensor membaca suhu air di tangki.
2. Suhu < ambang bawah → pemanas menyala.
3. Suhu naik melewati ambang atas → pemanas mati.
4. Pemakaian air menurunkan suhu → pemanas menyala kembali.

**Penekanan Konseptual (ditampilkan):**
- On–off cocok untuk sistem toleran fluktuasi, tetapi menghasilkan “ayunan” dan bisa mempercepat keausan bila switching sering.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda diminta menjelaskan “mengapa berosilasi”, gunakan logika sederhana: aksi nyala/mati membuat keluaran melewati target, lalu kembali lagi. Anda tidak perlu rumus untuk menjelaskan fenomena ini.

## Slide 16 — Kendali On–Off: Kekuatan, Keterbatasan, dan Konsekuensi Praktis

**Teks Slide (ditampilkan):**
- Kekuatan: sederhana, mudah diterapkan, sering cukup untuk utilitas.
- Keterbatasan: fluktuasi output; kurang cocok untuk proses sensitif.
- Konsekuensi perangkat: switching sering → wear relay/kompresor/pemanas; arus start memperpendek umur.

**Contoh Nyata (ditampilkan):**
- Kompresor kulkas tidak dinyalakan-matikan terlalu rapat untuk mencegah kerusakan.

**Mekanisme Kerja (ditampilkan):**
1. Ambang atas–bawah membentuk rentang operasi.
2. Rentang sempit → output lebih stabil, tetapi switching lebih sering.
3. Rentang lebar → switching berkurang, tetapi fluktuasi output lebih besar.
4. Lingkungan berubah → frekuensi switching ikut berubah.

**Penekanan Konseptual (ditampilkan):**
- On–off selalu trade-off: stabilitas output vs umur pakai perangkat; desain ambang adalah keputusan rekayasa.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda menyertakan gambar/kurva konsep, pastikan kurva on–off menunjukkan naik-turun di sekitar target. Fokuskan penjelasan pada “rentang ambang” dan konsekuensi switching, bukan pada detail matematika.

## Slide 17 — Jenis Pengendali: Pengendali Proporsional (Konsep Tanpa Rumus)

**Teks Slide (ditampilkan):**
- **Proporsional (konsep)**: aksi koreksi mengikuti besar-kecilnya error.
- Error besar → koreksi kuat; error kecil → koreksi lembut.
- Cocok untuk aktuator yang bisa diatur bertahap/kontinu (driver motor, valve kontrol, kipas variabel).

**Contoh Nyata (ditampilkan):**
- Kontrol kecepatan motor: selisih kecepatan besar → daya ditambah lebih banyak.

**Mekanisme Kerja (ditampilkan):**
1. Setpoint ditetapkan (misalnya kecepatan target).
2. Sensor mengukur nilai aktual.
3. Error terbentuk (target vs aktual).
4. Perintah kendali dibesarkan/dikecilkan mengikuti error.
5. Saat error mengecil, koreksi juga mengecil.

**Penekanan Konseptual (ditampilkan):**
- Proporsional membuat koreksi lebih halus daripada on–off, tetapi tetap membutuhkan sensor dan aktuator yang baik.

**Catatan Penting (tidak ditampilkan di slide)**
Proporsional tidak otomatis “sempurna”. Jika koreksi terlalu lemah, respons lambat; jika terlalu agresif, output bisa berfluktuasi. Dalam pertemuan ini Anda cukup memahami ide “koreksi bertingkat” tanpa rumus.

## Slide 18 — On–Off vs Proporsional: Perbandingan Konseptual dan Dampaknya

**Teks Slide (ditampilkan):**
- On–off: aksi diskrit (nyala/mati) → fluktuasi output lebih jelas.
- Proporsional: aksi bertingkat → output cenderung lebih halus.
- Pertanyaan keputusan desain:
  - Seberapa kecil fluktuasi yang Anda butuhkan?
  - Aktuator tersedia: on/off atau kontinu?
  - Biaya dan kompleksitas yang bisa diterima?
  - Risiko keselamatan jika output berosilasi?

**Contoh Nyata (ditampilkan):**
- Water heater sederhana sering cukup on–off; kontrol kecepatan motor proses sensitif lebih cocok koreksi bertahap.

**Mekanisme Kerja (ditampilkan):**
1. Tentukan toleransi fluktuasi output.
2. Cek kemampuan aktuator.
3. Jika butuh output halus dan aktuator mendukung → pertimbangkan proporsional.
4. Jika prioritas kesederhanaan → on–off sering lebih sesuai.

**Penekanan Konseptual (ditampilkan):**
- Pilih jenis pengendali karena kecocokan konteks, bukan karena “lebih modern”.

**Catatan Penting (tidak ditampilkan di slide)**
Pada presentasi, Anda bisa memakai dua panel diagram: panel on–off (kurva berayun) dan panel proporsional (kurva lebih halus). Pastikan labelnya jelas dan tidak memakai persamaan.

## Slide 19 — Memilih Konfigurasi: Direct vs Single-loop vs Cascade (Konteks Keputusan)

**Teks Slide (ditampilkan):**
- Prinsip umum: pilih konfigurasi **paling sederhana** yang sudah memenuhi kebutuhan.
- Direct control cocok untuk toleransi besar dan gangguan tidak ekstrem.
- Single-loop cocok untuk koreksi berbasis error pada output utama.
- Cascade cocok saat gangguan cepat dan ada variabel perantara yang lebih cepat dikendalikan.
- Selalu pertimbangkan biaya, perawatan, dan risiko kegagalan.

**Contoh Nyata (ditampilkan):**
- Kontrol suhu proses: single-loop cukup saat flow stabil; cascade berguna saat flow sering berubah cepat.

**Mekanisme Kerja (ditampilkan):**
1. Tentukan target performa dan risiko (stabilitas, keselamatan, kenyamanan).
2. Uji apakah direct control memadai.
3. Jika tidak, gunakan single-loop untuk koreksi berbasis error.
4. Jika gangguan cepat dan variabel perantara lebih cepat, pertimbangkan cascade.

**Penekanan Konseptual (ditampilkan):**
- Konfigurasi adalah keputusan bertingkat: tambah kompleksitas hanya jika ada alasan performa atau keselamatan yang kuat.

**Catatan Penting (tidak ditampilkan di slide)**
Saat membandingkan konfigurasi, hindari kalimat “closed-loop selalu lebih baik”. Yang lebih penting adalah konteks: jenis gangguan, kebutuhan akurasi, dan konsekuensi kegagalan.

## Slide 20 — Alasan Kontekstual: Biaya, Kinerja, dan Ketahanan Gangguan

**Teks Slide (ditampilkan):**
- Tidak ada konfigurasi yang selalu paling baik.
- Closed-loop umumnya lebih akurat, tetapi bisa bermasalah jika sensor buruk atau ada delay besar.
- Cascade kuat, tetapi koordinasi antar loop dan pemeliharaan lebih rumit.
- Pertimbangan keputusan:
  - target stabilitas/akurasi,
  - karakter gangguan (lambat/cepat, kecil/besar),
  - biaya dan ketersediaan perangkat,
  - konsekuensi kegagalan (keselamatan).

**Contoh Nyata (ditampilkan):**
- Level tandon rumah tidak perlu cascade; kontrol tekanan/flow industri bisa memerlukan struktur bertingkat.

**Mekanisme Kerja (ditampilkan):**
1. Tentukan variabel yang harus dijaga dan batas toleransinya.
2. Identifikasi gangguan dominan.
3. Evaluasi sumber daya (sensor, aktuator, biaya, perawatan).
4. Pilih konfigurasi dengan risiko dan biaya yang wajar, tetapi tetap memenuhi kebutuhan.

**Penekanan Konseptual (ditampilkan):**
- Desain yang baik adalah yang paling tepat konteks, bukan yang paling kompleks.

**Catatan Penting (tidak ditampilkan di slide)**
Jika Anda menambahkan ilustrasi, pastikan ilustrasi memperkuat keputusan: “mengapa konfigurasi ini dipilih” dan “gangguan apa yang ingin diredam”. Foto perangkat tanpa diagram loop biasanya tidak membantu.

## Slide 21 — Ringkasan Pertemuan 3 dan Jembatan ke Pertemuan Berikutnya

**Teks Slide (ditampilkan):**
- Anda sudah melihat:
  - letak kendali,
  - direct control,
  - single-loop feedback,
  - cascade control,
  - jenis pengendali: on–off dan proporsional (konseptual).
- Bekal ini membantu Anda membahas:
  - gangguan,
  - spesifikasi kinerja,
  - alasan mengapa konfigurasi memengaruhi respons (pertemuan berikutnya).

**Contoh Nyata (ditampilkan):**
- Keluhan “AC tidak stabil” atau “motor melambat saat beban naik” bisa ditelusuri ke sensor, jalur aktuasi, atau konfigurasi loop.

**Mekanisme Kerja (ditampilkan):**
1. Identifikasi gejala (tidak stabil, lambat, berfluktuasi).
2. Petakan konfigurasi yang dipakai (direct/single-loop/cascade).
3. Cari sumber gangguan dan titik pengukuran yang mungkin bias.
4. Usulkan perbaikan: ubah letak sensor, tambah loop sekunder, atau ubah jenis aksi kendali.

**Penekanan Konseptual (ditampilkan):**
- Konfigurasi memberi “peta” untuk membahas gangguan dan kinerja secara jelas.

**Catatan Penting (tidak ditampilkan di slide)**
Pada tugas dan presentasi, gunakan kerangka sederhana: variabel target, sensor, pengendali, aktuator, plant, dan gangguan. Jika Anda bisa menjelaskan keenam hal ini dengan jelas, presentasi Anda biasanya sudah kuat dan tidak bergantung pada hafalan.

## Slide 22 — Pekerjaan Rumah (PR)

**Teks Slide (ditampilkan):**
- Tulis esai konseptual: bandingkan **direct**, **single-loop**, dan **cascade**.
- Fokus: letak kendali, variabel terukur, variabel aksi, dan alasan pemilihan konfigurasi.
- Wajib memuat:
  1) rancangan direct control,
  2) rancangan single-loop,
  3) rancangan cascade,
  4) rekomendasi pilihan + justifikasi (gangguan, biaya, akurasi, risiko).
- Panjang: ± 1 halaman, tanpa persamaan matematis.

**Contoh Nyata (ditampilkan):**
- Pilih satu: pemanas air rumah, conveyor motor, atau sistem tandon air.

**Mekanisme Kerja (ditampilkan):**
1. Deskripsikan sistem yang dipilih dan variabel tujuan.
2. Jelaskan direct control: sensor, aturan keputusan, aktuator, dan konsekuensi saat kondisi berubah.
3. Jelaskan single-loop: setpoint, sensor output, error, aksi koreksi, dan perilaku saat gangguan muncul.
4. Jelaskan cascade: variabel utama, variabel sekunder, setpoint internal, dan alasan inner loop lebih cepat.
5. Berikan rekomendasi konfigurasi paling tepat beserta justifikasi.

**Penekanan Konseptual (ditampilkan):**
- PR menilai kemampuan Anda menjelaskan konfigurasi sebagai keputusan desain (trade-off biaya–kinerja–risiko), bukan menghafal definisi.

**Catatan Penting (tidak ditampilkan di slide)**
Gunakan satu contoh sistem nyata yang Anda pahami. Pastikan Anda konsisten memakai istilah yang sama (setpoint, sensor, aktuator, gangguan). Esai yang baik biasanya menjawab: “gangguan apa yang dominan?” dan “konfigurasi mana yang paling masuk akal untuk kondisi tersebut?”.

