# Audit CineAI Hub v13h — 13 Des 2026

Tujuan: menentukan apa yang **dipertahankan, dibetulkan, dan di-update** sebelum Cinehub dijadikan
skill "one stop cinema studio" + app gratis. Tidak ada fitur yang dibuang. Belum ada kode yang diubah.

**Cara audit:** kode dibaca, lalu app dijalankan di browser headless dan prompt aslinya dibangun
(gambar, prosa Higgsfield, Seedance, Kling) untuk dicek kata per kata.

**Kondisi dasar:** sintaks OK, app terbuka tanpa error, dan semua fungsi utama (genStory, genAll,
reset, Suno, storyboard, AI Director) jalan tanpa crash.

Tanda status: ✅ jalan · 🔧 rusak · ⏳ ketinggalan versi · ⚠️ bertentangan dengan temuan tes kamu
sendiri (CLAUDE.md) · ❔ belum bisa dinilai tanpa tes generate

---

## 1. Kategori proyek

| Menu | Isi | Status | Catatan |
|---|---|---|---|
| Genre | 15 | ✅ / ❔ | Semua genre ikut ke prompt. Penanganan khusus hanya ada untuk Music Video, Drama Reel, Talking Head dan Commercial. 11 genre lain (Horror, Sci-Fi, Romance, dll.) cuma mengirim namanya, tanpa aturan visual sendiri. |
| Content Intent | 6 | ✅ / ⚠️ | Mengatur tingkat tekstur dan arahan sutradara dengan benar. Tapi token gambarnya masih kata sifat ("aspirational hero-shot energy, polished premium finish"), padahal temuanmu: **staging lebih ampuh daripada kata sifat**. |
| Platform | 8 | ✅ | Menentukan aspek rasio dan format. |
| Mood | 15 | ✅ | Dipakai di anchor gaya dan Suno. |
| Emotional Core | 15 | ✅ | Dipakai di script, Technical Suggestion dan Suno. |
| Brand DNA (tone, audiens, pesan, pain point) | 9 tone | ✅ | Masuk ke prompt script. |
| Drama Brand Mode | 3 | ✅ | Hanya dipakai di genStory, sesuai tujuannya. |
| Texture Finish (raw/balanced/clean) | 3 | ✅ | Otomatis mengikuti intent dan bisa di-override. |

## 2. Gaya visual

| Menu | Isi | Status | Catatan |
|---|---|---|---|
| Gaya realistis | 11 (Wes Anderson, Wong Kar-wai, A24, Commercial, Lo-fi, Retro Film, Cyberpunk, Malick, Mann, Nolan, Deakins) | ✅ / ❔ | Tiap gaya punya rig kamera, komposisi dan grade. Palet Wong Kar-wai sudah benar (amber/jade/merah, tanpa teal). Komposisi sebagian besar gaya masih kata sifat; menurut BACKLOG #7, 12 gaya belum pernah dites. |
| Gaya animasi | 10 + 13 art style | ❔ | Belum pernah dites generate. |
| Rig bawaan gaya | 13 | 🔧 | Rig gaya memakai nama kamera lama (ARRI Alexa Mini LF, RED Dragon 6K, Sony Venice 2) dan tipe lensa umum (Prime, Zoom, Anamorphic) yang **tidak ada di dropdown**. Lihat bagian 3. |

## 3. Kamera, lensa, look, lighting — temuan terpenting

**Yang bisa dipilih di dropdown sekarang:**
- 9 kamera: 6 kamera Higgsfield + iPhone, GoPro, DJI Mavic
- 11 lensa: semuanya lensa Higgsfield
- 9 focal length, 9 aperture, 14 look/film stock, 12 setup lighting, 5 kualitas cahaya

**Koreksi dari pesan saya sebelumnya:** Sony FX3, Canon C70, Blackmagic, Fujifilm dan lensa Fisheye
**sudah tidak ada di dropdown**. Datanya masih tersimpan di kode (LOOK_DICT), tapi nggak bisa dipilih.
Jadi masalahnya bukan "10 kamera diganti", melainkan dua hal di bawah ini.

### 🔧 3a. Kamera yang dipilih ≠ kamera di prompt (hasil tes nyata)

| Dipilih | Prompt gambar | Prompt video | Penilaian |
|---|---|---|---|
| ARRI Alexa 35, Sony Venice, dll. (6 kamera Higgsfield) | sesuai | sesuai | ✅ |
| iPhone 15 Pro | gaya HP | smartphone | ✅ cabang HP bekerja |
| **GoPro Hero (POV)** | **dianggap HP** | action-cam | 🔧 gambar salah jenis kamera |
| **DJI Mavic (drone)** | **"Shot on IMAX, Cooke S4 lens"** | aerial | 🔧 gambar: drone jadi kamera IMAX + lensa cinema, nuansa udaranya hilang |

Temuan tambahan: kalau kamera di luar daftar masuk lewat jalur gaya atau impor, **color grade yang
menentukan kameranya**. Contoh: GoPro + grade "Warm Kodak" ditulis jadi ARRI Alexa 35 + Canon K-35.

### 🔧 3b. Technical Suggestion memberi instruksi yang saling bertabrakan

Ke ChatGPT/Claude, app bilang "pilih kamera dari daftar ini" (9 kamera dropdown), tapi sekaligus
"pakai default gaya ini" (misalnya "ARRI Alexa Mini LF", lensa "Anamorphic"), dan default itu tidak
ada di daftar. Temuanmu sendiri: **kontradiksi menghasilkan output generik**. Kalau AI menjawab dengan
nama lama, saat impor kolomnya bisa kosong.

### ⏳ 3c. Pilihan kamera menyempit

Dulu Cinehub unggul karena bisa memilih kamera apa saja. Sekarang dropdown dikunci ke perangkat
Higgsfield, karena Cinema Studio cuma menerima 6 kamera. Padahal GPT Image, Nano Banana, Kling dan
Seedance menerima nama kamera bebas, dan temuanmu menunjukkan nama kamera menggeser "kelas harga"
gambar.

**Usulan perbaikan:**
- Kembalikan daftar kamera dan lensa lengkap.
- Nama yang kamu pilih ditulis **apa adanya** untuk model yang bebas.
- Khusus Higgsfield Cinema Studio, kamera dipetakan ke yang paling mirip dan **ditampilkan**
  ("FX3 → dikirim ke Higgsfield sebagai Sony Venice").
- Drone dan GoPro mendapat cabang sendiri, seperti iPhone.

### ⚠️ 3d. Efek kamera yang terbukti tidak muncul tetap ditulis

- Look "Kodak Vision3" menulis "fine tight grain".
- Prompt Seedance selalu menulis "realistic motion blur on fast movement" dan "film grain ... persist".
- Total di kode: 56 sebutan grain dan 28 sebutan halation.

Temuanmu: grain, motion blur, chromatic aberration dan clipping tidak pernah muncul. Catatan: temuan
itu dites di **model gambar**, sedangkan di video belum dites. Jadi untuk prompt gambar kata-kata ini
dihapus; untuk video, tandai "perlu satu tes" dulu.

## 4. Teknik shot & gerakan kamera

| Menu | Isi | Status | Catatan |
|---|---|---|---|
| Ukuran shot | 11 | ✅ | Semua punya deskripsi komposisi yang jelas. |
| Shot talking head | 5 | 🔧 kecil | **"Two-Shot" tidak punya deskripsi komposisi**, jadi prompt hanya menulis namanya. |
| Gerakan kamera (Scene) | 25 | ✅ | Kamus gerakan sangat bagus: fisika per gerakan, versi terpisah untuk Seedance dan Kling, termasuk dolly zoom, snorricam, crash zoom. |
| Gerakan kamera (Storyboard) | 17 | 🔧 | Daftar terpisah dengan nama berbeda (`dolly_in` vs "Dolly In"), tidak memakai kamus 25 gerakan. Pilihan yang sama bisa menghasilkan kata berbeda. |
| Titik akhir gerakan | — | ⏳ | Skill ai-cinema-director mewajibkan 4 bagian: gerakan → kecepatan → apa yang dikunci → **titik akhir** ("lalu berhenti di MCU"). Di app, titik akhir hanya ada di sebagian gerakan dan bukan kolom yang bisa diisi per scene. |

## 5. Prompt gambar, video, musik, export

| Bagian | Status | Catatan |
|---|---|---|
| Prompt gambar detail (`bldImg`) | ✅ / ⚠️ | Strukturnya kuat. Masih ada blok AVOID dengan "AI artifacts, low quality" dan kalimat "no CGI, no plastic, no AI smoothness". Temuanmu: **negasi estetika tidak ngefek (0 dari 8 generate)**. |
| Prompt prosa Higgsfield (`bldImgProse`, ≤2500) | ✅ | |
| Seedance (`bldSeed`, block plan) | ⏳ | Label dan export masih **Seedance 2.0**, block plan dikunci 15 detik / 3 shot. Seedance 2.5 bisa 4–30 detik (BACKLOG #1, perlu satu tes). |
| Kling (`bldKling`) | ⏳ | Footer menulis Kling 3.0. Kling 4.0 sudah ada (`@Element`, multi-shot). |
| STAGING + LIGHT SOURCES | ⏳ | Belum ada. Ini perbaikan yang **sudah terbukti** (BACKLOG #2). |
| Model gambar di export | ⏳ | Hanya GPT Image 2 / Nano Banana Pro. Model baru perlu dites dulu (BACKLOG #4). |
| Model lain | ⏳ | Veo, MiniMax-H3 dan HappyWan belum ada. Masuk akal untuk skill; untuk app, opsional. |
| Music Video + Suno | ✅ / ❔ | Jalan tanpa error. Kesesuaian dengan versi Suno sekarang belum dicek. |
| Storyboard | ✅ / 🔧 | Jalan. Daftar gerakannya terpisah (lihat bagian 4). |
| AI Director (Banana mode 0–5) | ✅ | Selaras dengan banana-pro-director-30 (mode 0–4). App punya tambahan Mode 5 (ganti outfit). |
| Export Production .md | ❔ | Belum pernah dites end-to-end (BACKLOG #6). Targetnya masih seedance_2_0. |

## 6. Teknis kecil

- `padStart` dipakai di 3 tempat. Ini bukan ES5, jadi melanggar aturan repo, tapi aman di semua
  browser modern. Rendah prioritas.

---

## Urutan perbaikan yang diusulkan

Satu rilis per baris, dites sebelum push, dan push hanya setelah kamu OK.

| # | Perbaikan | Alasan | Butuh tes generate? |
|---|---|---|---|
| 1 | Kamera: GoPro & drone dapat cabang sendiri; rig gaya dan Technical Suggestion pakai satu daftar yang sama; penggantian ke Higgsfield ditampilkan | Bug nyata, bikin hasil beda dari pilihan | Tidak |
| 2 | Kembalikan daftar kamera/lensa lengkap, nama ditulis apa adanya untuk model bebas | Inti Cinehub | Sebaiknya 1 tes (FX3 vs Venice) |
| 3 | Satukan daftar gerakan Storyboard dengan kamus 25 gerakan; tambah deskripsi Two-Shot | Konsistensi | Tidak |
| 4 | Kolom STAGING + LIGHT SOURCES per scene | Sudah terbukti | Tidak |
| 5 | Hapus efek kamera & negasi estetika dari prompt **gambar**; pindahkan ke resep post-production | Sudah terbukti | Tidak (gambar) / 1 tes (video) |
| 6 | Titik akhir gerakan kamera (aturan 4 bagian) | Selaras dengan skill | 1 tes |
| 7 | Update Seedance 2.5 (durasi, sintaks) & Kling 4.0 | Model sudah berubah | Ya (BACKLOG #1, #3) |
| 8 | Ubah kata sifat intent dan komposisi gaya jadi staging | Temuan tes | Ya, per gaya |
| 9 | Model gambar baru di export | — | Ya (BACKLOG #4) |

## Belum diaudit (jujur)

- Kualitas isi prompt Suno terhadap versi Suno sekarang.
- Kualitas prompt AI Director dan Storyboard per mode. Saya hanya cek bahwa semuanya jalan.
- Import timestamp music video.
- Export Production di Higgsfield Supercomputer (BACKLOG #6).
- Apa pun yang butuh generate sungguhan: semua tanda ❔ di atas.
