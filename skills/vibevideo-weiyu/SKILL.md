---
name: vibevideo-weiyu
description: Dua gaya edit video vertikal adaptasi konsep weiyu-vibevideo-skills — REF-06 Kata Raksasa di Belakang (人后大字) dan REF-07 Jendela Bundar Relasi (圆窗关系图). Pakai saat Wildan memilih REF-06/REF-07 atau meminta gaya kata raksasa di belakang orang / diagram relasi dengan jendela bundar.
---

# VibeVideo Weiyu — Dua Gaya Edit Vertikal (Adaptasi)

Skill ini adaptasi **konsep** dari repo `sakuraoxo-clio/weiyu-vibevideo-skills` karya
**喂鱼 (sakuraoxo)** — https://github.com/sakuraoxo-clio/weiyu-vibevideo-skills —
yang dirilis CC BY-NC-SA 4.0 (gratis personal, **dilarang komersial**, wajib atribusi).

Batas yang berlaku di sini:
- Yang dipakai hanya **konsep dan aturan desainnya**, ditulis ulang dengan kata-kata
  sendiri dan diimplementasikan dengan pipeline kita (HyperFrames + faster-whisper).
- **Tidak** memakai file, template, font, SFX, skrip, atau aset apa pun dari repo itu.
  Repo aslinya juga butuh macOS (Vision untuk抠像/matting orang) + Remotion; kita di
  Linux. Matting jalur kita **sudah teruji 17 Des 2026**: rembg model
  `u2net_human_seg` (library di `~/workspace/matting-libs`, model 176 MB di
  `~/workspace/matting-test/models`) menghasilkan potongan orang bersih pada frame
  asli Wildan (tepi rambut/telinga/bahu/mik rapi; demo
  `~/workspace/matting-test/demo-ref06.jpg`, skrip `make_demo.py`). Biaya ±9 detik
  per frame 720×1280 di CPU — untuk video, matting hanya segmen kata raksasa,
  pertimbangkan matte 12 fps + interpolasi atau resolusi lebih rendah.
- Hasil edit gaya ini untuk konten personal Wildan; jangan jual template/paket gaya ini
  sebagai produk tanpa izin penulis aslinya.

Di sistem referensi Wildan, dua gaya ini terdaftar sebagai:
- **REF-06 "Kata Raksasa di Belakang"** — `~/workspace/video-reference/STYLE-GUIDE-06-kata-raksasa-belakang.md`
- **REF-07 "Jendela Bundar Relasi"** — `~/workspace/video-reference/STYLE-GUIDE-07-jendela-bundar-relasi.md`

Perintah pilih dari database: "Pakai REF-06 (Kata Raksasa di Belakang) untuk edit video
ini" / "Pakai REF-07 (Jendela Bundar Relasi) untuk edit video ini".

## REF-06 — Kata Raksasa di Belakang (人后大字)

Untuk video ngomong (口播/live/wawancara) satu orang, vertikal 720×1280.

Komposisi:
- Orang di **separuh bawah** frame. Semua kemasan visual hanya di **zona atas kepala**:
  kartu gambar asli, B-roll, motif gerak. Tiap segmen tanya dulu: gambar memberi apa
  yang tidak didengar telinga? Gambar asli didahulukan.
- Frasa penilaian kunci jadi **kata raksasa di belakang orang**: lapisan teks di atas
  latar, di bawah lapisan orang hasil matting (transparan). Lapisan orang hanya
  ditumpuk selama segmen kata raksasa. Kepala menutupi teks maks ±18%; posisi teks
  diukur dari masker, bukan ditebak.
- Di zona atas hanya label nomor urut + kata sesedikit mungkin (vertikal = jangan
  kebanyakan teks).
- Judul pembuka besar (±150px pada lebar 720) di area atas, digeser mengikuti tinggi
  posisi orang.
- Gradasi hitam bawah selalu di **atas** lapisan orang (tidak hilang-timbul).

Tipografi & warna:
- Kuning **hanya** untuk nomor urut. Kapsul, rute, angka, status terpilih: hitam-putih
  (terpilih = latar putih + garis tebal / diperbesar).
- Tanpa latar kapsul membulat; teks utama font serif display, nomor urut font sama
  ukuran kecil kuning di atas teks. Tanpa angka serif miring, tanpa garis bawah.
- Negasi **tidak pernah** coret merah: pakai memudar/jatuh, jadi abu-abu/tenggelam,
  atau stempel.
- Subtitle dwibahasa: bahasa utama besar, Inggris kecil di bawahnya (±32px), Inggris
  tanpa tanda baca.
- Teks cover ≤4 kata.

Prinsip isi:
- **Suara-gambar saling melengkapi**: yang diucapkan, itu yang ditampilkan; jangan
  mengulang kata yang terdengar jadi kapsul teks. Elemen muncul saat diucapkan.
- **Jangan jadi PPT**: tanpa kotak daftar, kotak alur, tabel, lencana sudut.
- BGM mengikuti titik balik emosi ucapan (musik masuk sejajar perubahan argumen,
  klimaks di akhir); suara orang 10–16 dB di atas musik. Ingatkan soal hak cipta musik.
- Pratinjau dulu, render hanya setelah Wildan bilang ekspor.

Pipeline kita:
1. Transkripsi kata-per-kata (faster-whisper small, id) seperti edit-video-2/3/4.
2. Pilih frasa penilaian kunci per segmen → kata raksasa; siapkan kartu gambar asli
   untuk zona atas (dari Wildan / stok yang jelas haknya — jangan mengarang tangkapan
   layar).
3. Matting orang (jalur Linux kita, uji kualitas tepi rambut/bahu dulu; kalau hasil
   matting buruk, tawarkan varian tanpa lapisan orang: kata raksasa di atas latar
   tetapi orang tetap utuh di bawah — sebutkan bedanya dengan jujur).
4. Komposisi HyperFrames 720×1280: latar → kata raksasa → lapisan orang (hanya segmen
   kata raksasa) → gradasi hitam bawah → subtitle. Cek kontak-sheet per detik sebelum
   kirim; loudnorm I=-15.

## REF-07 — Jendela Bundar Relasi (圆窗关系图)

Untuk segmen yang membahas relasi antar-orang/perusahaan ("siapa dengan siapa").

Komposisi:
- Saat diagram/B-roll tampil, orang menyusut ke **jendela bundar bertepi emas di kanan
  atas**, dengan transisi gerakan kamera (bukan potong kasar).
- Tengah frame: **diagram relasi** (node orang/perusahaan + garis hubungan). Ada fokus,
  blur, dan gerakan kamera dorong-tarik-geser: yang sedang dibahas jadi tajam dan
  didekati kamera, yang lain blur.
- Garis hubungan menyala **satu per satu mengikuti urutan cerita**; sebelum memudar,
  tahan ≥1 detik. Kalau semua sudah terhubung, jangan tambah garis dekorasi.
- Wajah di jendela bundar harus sejajar (tracking wajah + penghalusan); skala orang di
  jendela ±0,68 supaya bahu tetap terlihat.

Detail visual:
- Dekorasi teks Inggris selalu huruf kecil.
- Panah warna solid #8E8E8E, ketebalan ±18px, tidak tembus pandang.
- Garis tidak boleh menimpa label Inggris; nama + label Inggris makan ±100px, garis
  vertikal mulai dari bawahnya; kalau baris sempit, geser seluruh baris.
- Gambar ditaruh di tengah; tertutup sedikit tidak apa-apa.
- Logo dari Wildan dipakai apa adanya.
- Subtitle, gradasi hitam, judul pembuka satu lapisan overlay yang sama.
- Pratinjau dulu, render hanya setelah Wildan bilang ekspor.

Pipeline kita:
1. Transkripsi kata-per-kata; petakan siapa saja yang disebut dan relasinya, urut
   sesuai cerita (jangan menambah relasi yang tidak diucapkan).
2. Komposisi HyperFrames 720×1280: diagram SVG (node + garis + panah), animasi fokus
   (scale/blur per node mengikuti kata yang diucapkan), jendela bundar = video dengan
   masker lingkaran + cincin emas, transisi masuk/keluar dengan gerakan kamera.
3. Cek frame per segmen relasi; loudnorm I=-15.

## Catatan kejujuran

- Dua gaya ini konsepnya dari 喂鱼 (sakuraoxo); sebutkan atribusi itu kalau Wildan
  mempublikasikan hasil editnya atau bertanya asal gayanya.
- Jangan mengklaim hasil kita memakai template/font/SFX repo aslinya — tidak.
- REF-06 butuh matting orang yang bersih; itu bagian tersulit di Linux. Uji dulu,
  laporkan hasilnya apa adanya sebelum menjanjikan tampilan penuh.
