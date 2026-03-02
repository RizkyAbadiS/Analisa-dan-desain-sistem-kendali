# List Prompt untuk Pertemuan 3  
## Konfigurasi Sistem Kendali Berdasarkan Letak Kendali

### Petunjuk Umum (Wajib Dibaca)

Gambar dalam presentasi sistem kendali **bukan dekorasi**. Gambar harus membantu audiens memahami **struktur sistem**, **aliran sinyal**, atau **logika pengendalian**. Untuk mata kuliah ini, **diagram sederhana** (blok + panah + label) biasanya jauh lebih efektif daripada foto realistis perangkat.

Anda boleh memperoleh gambar dengan dua cara:
- **Membuat sendiri** (misalnya menggambar di PowerPoint/Draw.io) atau **menghasilkan dengan AI** (image generator).
- **Mencari manual** di internet (pastikan sumbernya jelas dan tidak menyesatkan).

Aturan utama:
- Setiap gambar **harus mendukung penjelasan slide** (bisa dijelaskan dalam 10–20 detik).
- Jika gambar tidak membantu menjelaskan konsep kendali, **jangan digunakan**.
- Utamakan diagram yang menampilkan **blok, panah, dan label**, bukan detail mekanik.

---

## 1. Gambar: Konsep Letak Kendali dalam Sistem Kendali

### Tujuan Gambar
Gambar ini membantu Anda memvisualisasikan **di mana proses pengukuran (sensor), pengambilan keputusan (controller), dan aksi (actuator)** terjadi dalam sebuah sistem. Audiens harus langsung “melihat” titik-titik kunci: apa yang diukur, apa yang dibandingkan, dan apa yang diubah.

### Ciri-ciri Gambar yang Benar
- Menampilkan komponen sebagai **blok** (bukan foto alat).
- Ada label: **Sensor**, **Controller/Pengendali**, **Actuator/Aktuator**, **Plant/Proses**.
- Ada **panah** yang menunjukkan aliran sinyal (misalnya “nilai terukur”, “perintah aktuator”).
- Menunjukkan hubungan “ukur → putuskan → aksi” secara jelas.
- Menghindari detail mekanik yang tidak relevan (gear, baut, casing, dll.).

### Contoh Prompt AI (Opsional)
*(Gunakan bahasa Inggris agar hasil AI lebih konsisten.)*

> Create a clean vector-style block diagram titled “Letak Kendali dalam Sistem Kendali”. Use a white background. Include four labeled blocks in Indonesian: “Sensor”, “Pengendali (Controller)”, “Aktuator”, “Plant/Proses”. Add arrows showing signal flow from Plant output to Sensor, Sensor to Pengendali, Pengendali to Aktuator, Aktuator to Plant. Keep it minimal, readable, and classroom-friendly.

### Alternatif Pencarian Manual
Kata kunci yang bisa dicoba:
- `control system block diagram sensor controller actuator plant`
- `diagram blok sistem kendali sensor pengendali aktuator plant`
- `control loop components diagram`
- `feedback control system blocks sensor actuator`

---

## 2. Gambar: Direct Control (Kendali Langsung)

### Tujuan Gambar
Gambar ini harus menunjukkan struktur kendali yang **sederhana dan langsung**, biasanya berbasis aturan ambang (on/off). Penekanan utamanya: **tidak ada struktur bertingkat**, dan keputusan dilakukan secara langsung dari pengukuran menuju aksi.

### Ciri-ciri Gambar yang Benar
- Diagram sederhana: **Sensor → Keputusan sederhana (Switch/Comparator) → Aktuator → Proses**.
- Tidak perlu menampilkan “error” yang kompleks; cukup menunjukkan **aturan ambang**.
- Bisa menambahkan label “Ambang atas/bawah” atau “ON/OFF” (konseptual).
- Hindari diagram yang “terlihat closed-loop kompleks” (jangan ada dua loop bersarang).
- Jika memakai contoh tandon/pelampung: tetap tampilkan dalam bentuk blok (bukan foto pelampung).

### Contoh Prompt AI (Opsional)
> Create a minimal block diagram titled “Direct Control (Kendali Langsung)”. White background, thick lines. Show blocks labeled in Indonesian: “Sensor”, “Keputusan Ambang (ON/OFF)”, “Aktuator”, “Proses”. Use arrows from Sensor to Keputusan, to Aktuator, to Proses. Optionally show a simple note: “Jika nilai < ambang → ON, jika nilai ≥ ambang → OFF”. Keep it simple and readable.

### Alternatif Pencarian Manual
Kata kunci yang bisa dicoba:
- `on off control diagram thermostat`
- `float switch pump control diagram`
- `direct control block diagram on off`
- `diagram kendali on off termostat`

---

## 3. Gambar: Single-loop Feedback Control

### Tujuan Gambar
Gambar ini wajib memperlihatkan **loop umpan balik tertutup**: keluaran diukur, dibandingkan dengan referensi, muncul **error**, lalu dikoreksi oleh pengendali. Audiens harus bisa melihat “siklus koreksi” dan memahami bahwa sistem berusaha mengurangi selisih antara target dan aktual.

### Ciri-ciri Gambar yang Benar
- Ada elemen: **Referensi/Setpoint**, **Pembanding (Comparator)**, **Error**, **Pengendali**, **Aktuator**, **Plant/Proses**, **Sensor**, dan **jalur umpan balik**.
- Panah umpan balik jelas kembali ke pembanding.
- Label sederhana, konsisten, dan tidak berlebihan.
- Tidak memakai rumus, tidak perlu simbol matematika rumit (cukup kata “error”).
- Hindari gambar yang hanya menunjukkan perangkat fisik (misalnya foto motor) tanpa loop feedback.

### Contoh Prompt AI (Opsional)
> Create a clean closed-loop feedback block diagram titled “Single-loop Feedback Control”. White background, vector style. Use Indonesian labels: “Setpoint/Referensi”, “Pembanding”, “Error”, “Pengendali”, “Aktuator”, “Plant/Proses”, “Sensor”. Show arrows forming a single closed loop with the feedback arrow returning from output through Sensor back to Pembanding. Emphasize clarity and readability for a classroom slide.

### Alternatif Pencarian Manual
Kata kunci yang bisa dicoba:
- `single loop feedback control block diagram`
- `closed loop control system diagram comparator error sensor`
- `diagram sistem kendali umpan balik single loop`
- `feedback loop diagram setpoint error controller`

---

## 4. Gambar: Cascade Control

### Tujuan Gambar
Gambar ini harus menunjukkan bahwa cascade memiliki **dua loop**: **loop luar (outer loop)** dan **loop dalam (inner loop)**. Inti yang harus terlihat: output loop luar menghasilkan **setpoint internal** untuk loop dalam, dan loop dalam bereaksi lebih cepat untuk mengendalikan variabel perantara.

### Ciri-ciri Gambar yang Benar
- Menampilkan dua loop yang jelas: **outer loop** dan **inner loop**.
- Ada dua sensor/dua pengukuran (atau minimal dua titik umpan balik) untuk menunjukkan dua loop.
- Ada label “Setpoint utama” dan “Setpoint internal” (atau istilah serupa).
- Menunjukkan bahwa loop dalam lebih dekat ke aktuator/plant.
- Hindari gambar yang tampak seperti “dua plant berbeda”; fokus pada hirarki pengendalian.

### Contoh Prompt AI (Opsional)
> Create a vector-style cascade control diagram titled “Cascade Control (Outer Loop & Inner Loop)”. White background. Use Indonesian labels: “Setpoint Utama”, “Pengendali Utama (Outer)”, “Setpoint Internal”, “Pengendali Sekunder (Inner)”, “Aktuator”, “Plant/Proses”, “Sensor Utama”, “Sensor Sekunder”. Show two nested feedback loops: the outer loop controls the main output, the inner loop controls an intermediate variable closer to the actuator. Keep it clean and slide-ready.

### Alternatif Pencarian Manual
Kata kunci yang bisa dicoba:
- `cascade control block diagram inner loop outer loop`
- `cascade control example boiler temperature flow diagram`
- `current loop speed loop cascade diagram`
- `diagram kendali cascade loop dalam loop luar`

---

## 5. Gambar: Perbandingan Jenis Pengendali (On–Off vs Proporsional)

### Tujuan Gambar
Gambar ini membantu audiens memahami perbedaan perilaku **secara konseptual**:
- On–off: aksi “nyala/mati” → output cenderung berfluktuasi di sekitar target.
- Proporsional: aksi bertingkat → koreksi lebih halus (konseptual).

Gambar yang baik membuat audiens mengerti “mengapa hasilnya terasa berbeda”, tanpa rumus.

### Ciri-ciri Gambar yang Benar
- Bisa berbentuk **dua panel** berdampingan: “On–Off” vs “Proporsional”.
- Menampilkan konsep “target” dan “output” secara visual (misalnya garis target + kurva output).
- On–off terlihat seperti “naik-turun” melewati target; proporsional terlihat lebih halus (konseptual).
- Atau memakai diagram alur: error kecil/besar → aksi kecil/besar (untuk proporsional).
- Tidak menggunakan persamaan; cukup label “aksi kecil/besar”, “ON/OFF”, “lebih halus”.

### Contoh Prompt AI (Opsional)
> Create a simple two-panel conceptual infographic titled “On–Off vs Proporsional (Konseptual)”. White background, vector style. Left panel: On–Off control, show a target line and an output curve that oscillates around the target with labels “ON” and “OFF”. Right panel: Proportional control, show a smoother output curve approaching the target with labels “koreksi bertingkat” and “lebih halus”. Use Indonesian labels only. No equations.

### Alternatif Pencarian Manual
Kata kunci yang bisa dicoba:
- `on-off control response vs proportional control response conceptual`
- `thermostat on off oscillation around setpoint diagram`
- `proportional control conceptual curve`
- `perbandingan kendali on off dan proporsional diagram`

---

## Important Notes for Students (Final Section)

Hal-hal yang harus dihindari:
- Jangan memakai gambar yang hanya menunjukkan **perangkat fisik** (misalnya foto motor/AC/pompa) **tanpa** menjelaskan logika kendalinya.
- Jangan memakai diagram yang panahnya tidak jelas arah alirannya, atau labelnya ambigu.
- Jangan menggunakan gambar yang terlihat “keren” tetapi tidak dapat Anda jelaskan kaitannya dengan materi.

Hal-hal yang disarankan:
- Diagram dengan **panah + label** biasanya lebih bernilai daripada foto realistis.
- Pilih satu gambar yang benar-benar menjelaskan konsep, daripada banyak gambar yang membingungkan.
- Jika Anda ragu, tanyakan: “Apakah gambar ini membantu menjelaskan struktur/loop/jenis kendali dalam 10–20 detik?” Jika tidak, ganti.
