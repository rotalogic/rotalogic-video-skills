---
name: video-pembelajaran
description: Video pembelajaran animasi untuk penonton umum dengan karakter pengajar manusia, struktur hook penjelasan CTA, narasi Bahasa Indonesia, checkpoint interaktif, dan keluaran landscape 1280x720 plus portrait 1080x1920. Pakai saat Wildan meminta video pembelajaran, video edukasi animasi, explainer dengan karakter pengajar, sesi belajar dijadikan video, materi pelajaran jadi video landscape dan portrait, atau revisi video pembelajaran yang sudah ada.
---

# Video Pembelajaran Animasi

Pola baku video pembelajaran Wildan, disetujui 17 Desember 2026 sesudah
video Ontologi Sesi 1 penuh landscape dan portrait dinilai bagus. Skill ini
membakukan pola yang terbukti di produksi itu, termasuk pelajaran dari
kegagalannya. Jangan mengganti keputusan di bawah ini dengan teori umum,
kecuali Wildan meminta lain di sesi berjalan.

Proyek acuan yang disalin dan disesuaikan, bukan dibangun dari nol:

- `~/workspace/ontologi/video-sesi-1/hyperframes-penuh-landscape/`
- `~/workspace/ontologi/video-sesi-1/hyperframes-penuh-portrait/`
- `~/workspace/ontologi/video-sesi-1/build-penuh/` berisi naskah.json
  (adegan, judul layar, ekspresi, kalimat narasi), audio_build.py
  (perakitan audio satu trek), karakter.py (karakter pengajar SVG
  ber-rig), generate.py (generator komposisi dua format)
- Catatan produksi lengkap: `contoh-ref07-catatan.md` di folder yang sama

## Kapan dipakai

- Sesi atau materi belajar dijadikan video pembelajaran atau video edukasi.
- Explainer animasi dengan karakter pengajar manusia yang menjelaskan.
- Video yang sama dibutuhkan dalam landscape dan portrait.
- Revisi atas video pembelajaran yang mengikuti pola ini.

## Struktur wajib: hook, penjelasan, CTA

1. **Hook, 3 detik pertama.** Pertanyaan atau pernyataan yang menahan
   penonton, teksnya tampil besar di layar masuk kata demi kata mengikuti
   narasi. Contoh terbukti: "Komputer kamu menyimpan data. Tapi dia tidak
   paham hubungan antar data itu. Di situlah ontologi bekerja."
2. **Penjelasan.** Satu konsep inti per video, diungkap bertahap adegan
   demi adegan. Satu titik fokus per momen, elemen yang sedang dibahas
   disorot dan sisanya diredupkan. Diagram dibangun mengikuti urutan
   ucapan, bukan tampil semua sekaligus.
3. **CTA penutup.** Ajakan praktik yang konkret dan lanjut ke sesi
   berikutnya, generik untuk penonton umum, tanpa janji berlebihan.
   Contoh terbukti: "Sekarang giliran kamu praktik. Tulis lima belas
   kelas dari dunia yang kamu kenal, lalu periksa satu per satu. Simpan
   video ini, dan lanjut ke sesi berikutnya."

## Penonton umum, tanpa identitas tertentu

- Tanpa nama orang tertentu dan tanpa nama lembaga, di narasi, teks
  layar, subtitle, maupun naskah. Sapaan generik: kamu, kita.
- Contoh selalu fiktif dan dilabeli fiktif di layar. Data asli tidak
  pernah dipakai, termasuk data anak, orang tua, pelanggan, atau siswa.
- Karakter pengajar generik, bukan wajah atau nama orang tertentu.

## Narasi dan suara

- Bahasa Indonesia gaya orang mengajar: kalimat pendek, sapaan langsung,
  jeda alami. Bukan bahasa buku, bukan bahasa presentasi.
- Istilah teknis dieja untuk pelafalan di narasi, label layar tetap
  bentuk teknisnya. Contoh: narasi "punya wali" dan "diajar oleh guru",
  label layar `punyaWali` dan `diajarOleh`.
- Suara baku: pria antusias, katalog `avocado_v2:vg_id_m28`, bahasa
  `id`, tempo 92. Ini pilihan Wildan dari tiga sampel suara. Ganti hanya
  bila Wildan memilih lain, dan tawarkan sampel dulu sebelum mengganti.

## Karakter pengajar manusia, wajib dan harus bagus

Karakter adalah pembeda pola ini, bukan tempelan. Keluhan yang pernah
masuk dan tidak boleh terulang: karakter kurang bagus dan kurang hidup.

- Gambar rapi: proporsi wajah enak dilihat, rambut rapi, pakaian dan
  aksesori konsisten antar adegan dan antar format (acuan: kacamata,
  cardigan, lanyard badge guru), tangan berjari, bukan bongkahan.
- Ekspresi berubah mengikuti isi: penasaran saat hook, menjelaskan,
  berpikir saat checkpoint, semangat saat CTA. Alis, mata, pupil,
  mulut, dan kemiringan kepala bergerak, pupil mengikuti fokus bahasan.
- Gestur bervariasi mengikuti ucapan: mengetik di komputer, menunjuk
  simpul atau elemen yang dibahas, telapak terbuka, menghitung dengan
  jari satu per satu, tangan di dagu saat berpikir, melambai dan
  melompat kecil saat CTA.
- Gerak sekunder selalu jalan: napas, goyangan badan halus, rambut
  depan mengikuti gerakan, badge berayun, pantulan halus kacamata.
  Karakter tidak pernah diam membeku menunggu adegan berikutnya.
- Mulut hanya bergerak saat narasi berbunyi, diam saat jeda checkpoint.
- Lihat frame hasil render sendiri dan nilai karakternya dengan jujur.
  Bila masih kaku, aneh, atau kurang hidup, perbaiki sebelum dinyatakan
  selesai. Jangan menyerahkan karakter yang belum dilihat.

## Animasi yang hidup

- Elemen masuk dengan overshoot dan easing berkarakter, misalnya
  back.out, bukan muncul datar.
- Simpul diagram pop masuk lalu berdenyut ring-nya saat jadi fokus.
- Panah tergambar memanjang, label muncul sesudah panah selesai, lalu
  titik cahaya berjalan di sepanjang garis. Garis yang sudah lewat
  ditahan lalu memudar. Tidak ada garis dekorasi: setiap garis adalah
  hubungan yang benar-benar diucapkan.
- Partikel atau aksen latar bergerak halus terus-menerus.
- Teks hook kinetic, masuk kata demi kata.
- Kamera zoom dan pan mengikuti fokus bahasan, simpul lain meredup dan
  blur, lalu zoom out memperlihatkan gambar utuh.
- Setiap gerakan punya tujuan mengarahkan mata. Animasi tempelan yang
  tidak membantu paham dibuang.

## Tulisan tidak boleh keluar frame saat zoom

Keluhan yang pernah masuk: tulisan ketika di zoom keluar frame. Aturan
kerasnya dua lapis:

1. **Lapisan UI tidak ikut kamera.** Judul, caption, chip, hitung
   mundur, dan CTA berada di lapisan yang tidak bergerak sama sekali
   saat zoom dan pan.
2. **Lapisan kamera di dalam kotak aman.** Teks simpul, label relasi,
   dan kartu boleh ikut kamera, tetapi seluruhnya harus berada di dalam
   kotak aman yang dihitung terhadap zoom maksimum dan pan maksimum
   (acuan Sesi 1: zoom 1,085 dan pan 13 piksel), sehingga tetap utuh
   dengan margin di momen terdalam.

Verifikasi khusus wajib: ekstrak frame momen zoom terdalam tiap adegan
di kedua format dan buktikan tidak ada tulisan terpotong tepi atau
menutupi teks lain.

## Audio satu trek bersih

- Narasi dirender per adegan, lalu dirakit menjadi satu berkas audio
  bersama musik dan SFX. Hasil akhir hanya satu trek audio.
- Jeda checkpoint disisipkan dengan geseran yang benar: titik potong
  ditambah durasi jeda.
- **Jebakan audio dobel, jangan diulang.** Di v2 narasi dipotong di
  68,5 detik untuk menyisipkan jeda, tetapi potongan kedua hanya
  digeser 3,2 detik dari nol, bukan dari titik potongnya. Akibatnya
  paruh kedua narasi bertumpuk di atas paruh pertama mulai detik 3,2
  dan penonton mendengar suara dobel di awal. Setiap menyisipkan jeda,
  hitung geseran dari titik potong, bukan dari nol.
- Musik dan SFX hasil sintesis sendiri atau berlisensi jelas, selalu di
  bawah suara narasi.
- Periksa spektrogram atau gelombang 10 detik pertama: satu rangkaian
  ucapan dengan jeda antar kalimat, tanpa tumpukan suara. Periksa juga
  durasi audio sama dengan durasi video.

## Checkpoint interaktif

- Satu pertanyaan cek paham di tengah penjelasan.
- Jeda hitung mundur yang benar-benar sunyi, acuan 3 detik untuk contoh
  pendek dan 5 detik untuk video penuh, angka hitung mundur berdenyut
  di layar dan karakter bereaksi berpikir.
- Jawaban diucapkan sesudah jeda selesai, tidak bocor sebelumnya.

## Dua format dari materi dan audio yang sama

- Landscape 1280x720 untuk YouTube dan web. Portrait 1080x1920 untuk
  Reels dan TikTok.
- Portrait disusun ulang untuk layar tegak, bukan potongan landscape:
  judul di atas, isi di tengah, karakter dan caption berdampingan di
  bawah, zona aman atas dan bawah untuk UI Reels dan TikTok, caption
  besar terbaca di ponsel.
- Trik ketajaman acuan: komposisi portrait dibuat 540x960 lalu
  dirender dua kali lipat menjadi 1080x1920 agar teks tetap tajam.
- Subtitle berkas `.srt` dibuat untuk versi final.

## Mesin dan alat

- HyperFrames sebagai mesin render HTML, CSS, GSAP menjadi MP4
  deterministik. Pelajaran teknis mesin ini: jalankan CLI dengan
  `HYPERFRAMES_CACHE_DIR=/root/hfcache`, dan GSAP dibundel lokal di
  proyek karena sandbox tidak bisa memuat CDN.
- Acuan gerak: skill `explainer-video` dan `diagram-animation` di
  `~/workspace/custom-skills/` untuk pipeline naskah sampai sinkron
  caption dan pengungkapan diagram bertahap. Prinsip gerak diagram
  relasi dari vibevideo-weiyu REF-07 boleh dipakai, tetapi label dan
  asetnya tidak, karena konsep asalnya berlisensi non-komersial.
- Anti-Slop mode during berlaku untuk teks dan visual: teks kunci
  sedikit dan besar, satu frasa per beat, tanpa em dash di teks layar,
  tanpa gradasi ungu biru generik, tanpa emoji dekorasi, tanpa
  statistik karangan.
- Palet acuan krem, biru tua, teal, sage, kecuali ada arah merek lain
  dari Wildan. Kontras teks tinggi, subtitle terbaca.

## Alur kerja

1. Kunci materi: satu konsep inti, daftar adegan, contoh fiktifnya.
2. Tulis naskah per adegan di naskah.json: judul layar, ekspresi
   karakter, kalimat narasi gaya pengajar. Susun hook, penjelasan,
   checkpoint, CTA sebelum produksi.
3. Salin proyek acuan Sesi 1 penuh, sesuaikan generatornya. Jangan
   membangun dari nol bila templatnya masih cocok.
4. Render narasi per adegan dengan suara baku, rakit audio satu trek
   dengan jeda checkpoint di titik yang benar, hitung timing adegan
   dan kalimat dari durasi narasi nyata.
5. Bangun komposisi landscape dan portrait dari materi dan audio yang
   sama, karakter dan diagram mengikuti timing narasi.
6. Render kedua format, buat subtitle .srt.
7. Verifikasi penuh sesuai checklist di bawah, perbaiki, baru kirim.
8. Simpan proyeknya di folder video itu supaya sesi berikutnya tinggal
   menyalin, dan perbarui catatan produksinya.

Estimasi waktu jujur bila ditanya: video penuh dua format memakan
waktu puluhan menit, bukan menit. Sesi 1 penuh 4 menit 48 detik dua
format selesai sekitar 53 menit termasuk perbaikan karakter dan
verifikasi. Contoh pendek sekitar 75 detik pernah selesai sekitar
13 menit. Sampaikan perkiraan sebagai perkiraan, bukan janji jam pasti,
dan laporkan tahap yang sudah ter-render bila berkasnya sudah ada.

## Checklist verifikasi sebelum kirim

- [ ] hyperframes check lulus di kedua proyek, 0 error.
- [ ] ffprobe kedua berkas: resolusi, durasi, codec video dan audio.
- [ ] Frame berurutan kedua format dilihat sendiri: hook, tiap adegan,
      zoom terdalam, checkpoint, CTA. Karakter bergerak dan ekspresif
      antar frame, tidak kaku.
- [ ] Tidak ada tulisan keluar atau terpotong frame di momen zoom
      terdalam, kedua format.
- [ ] Spektrogram atau gelombang 10 detik pertama bersih dari suara
      dobel, durasi audio sama dengan video, level audio wajar
      (acuan mean sekitar -17 dB, max sekitar -1 dB).
- [ ] Mulut karakter diam saat jeda checkpoint, jeda benar-benar sunyi.
- [ ] Tidak ada nama orang atau lembaga di narasi, teks layar,
      subtitle, dan naskah. Contoh berlabel fiktif.
- [ ] Tanpa em dash di teks layar, caption portrait terbaca dan aman
      dari zona UI Reels dan TikTok.
- [ ] Subtitle .srt ada dan sejajar dengan narasi final.

## Laporan akhir

Tutup dengan format laporan baku Wildan:

- ✅ Selesai: yang terbit dan terverifikasi
- 🔄 Berjalan: yang masih jalan
- ⬜ Belum: yang belum dikerjakan
- ⏸ Menunggumu: keputusan atau masukan yang ditunggu dari Wildan

Sertakan path dan tautan kedua berkas, durasi, resolusi, dan ukuran.
Bila ada yang kurang, tawarkan revisi dengan menyebut aspeknya, jangan
menganggap pola sudah final sebelum Wildan menonton.
