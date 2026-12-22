---
name: talking-head-reel
description: Talking-Head Reel — ubah satu raw take HP Jenderal yang bicara ke kamera menjadi reel vertikal siap posting: jeda dipotong, audio dibersihkan, background diganti studio kreator, caption karaoke kata-per-kata, hook text, kartu bernomor per poin, progress pills, kartu CTA, dan cover frame, mengikuti satu reference reel. Pakai saat Jenderal bilang "Edit talking head ini jadi reel" atau mengirim video bicara ke kamera untuk dijadikan reel/Shorts/TikTok.
---

# Talking-Head Reel

Sumber konsep: panduan "Edit your talking-head reel with Muse" oleh
**Vidit Mehrotra (@vdmsocial)**, dipelajari 23 Des 2026 dan ditulis ulang
dengan kata-kata sendiri, diadaptasi ke pipeline kita (HyperFrames + ffmpeg,
faster-whisper, DeepFilterNet, matting RVM/rembg). Tidak ada teks, gambar,
atau file dari panduan aslinya yang disalin.

## Konsep

Satu raw take HP + satu prompt + satu reference reel = reel jadi, tanpa
menyentuh timeline manual. Prinsip utamanya: **wajah, bahasa, dan gerakan
Jenderal tidak diubah sama sekali** — piksel orangnya tetap; yang berubah
hanya background dan lapisan grafis di atasnya. Satu reference menentukan
satu gaya: grafis, tempo, dan tampilan caption mengikuti reference itu,
jangan mencampur dua gaya sekaligus.

Perintah panggil: **"Edit talking head ini jadi reel"** — sertakan video
raw-nya dan link/contoh reference reel yang gayanya mau ditiru.

## Syarat rekaman (sampaikan ke Jenderal sebelum/saat take)

- Vertikal 9:16, HP sejajar mata (ganjal buku pun boleh), rekam 1080p bila
  bisa — tepi rambut dan tangan lebih tajam setelah background diganti;
  720p tetap jalan, hasil akhirnya upscale bersih.
- Wajah menghadap jendela/lampu. Cahaya di wajah lebih penting daripada
  background.
- Mic dekat mulut. Mic wireless kecil membantu, mic HP pun cukup.
- Background polos tidak masalah — tirai, dinding, kamar berantakan akan
  diganti studio. Tangan dan prop (mic, produk) tetap dalam frame, itu
  menambah energi.
- Satu take bersih sudah cukup. Jeda dan diam itu wajar, nanti dipotong;
  jangan mengulang take hanya karena ada jeda.

## Struktur naskah 35–50 detik

1. **Hook masalah** di 3 detik pertama — kalimat yang menghentikan scroll.
2. **Setup list** — jembatan "ini caranya / ini alatnya".
3. **Satu baris per poin** — kalimat pendek, satu poin satu kartu bernomor;
   baris pendek = kartu bersih = gampang diikuti.
4. **Twist pribadi di akhir** — simpan pengungkapan terbaik untuk penutup
   (mis. "video ini pun diedit dengan cara itu"); baris terakhir inilah yang
   biasanya memancing komentar.
5. **CTA komentar** — satu kata kunci, mis. "Komen: MUSE".

Sisipkan satu frame "screenshot": satu daftar ringkas yang bersih sehingga
penonton berhenti dan menyimpannya — simpanan (saves) adalah sinyal kuat
untuk jangkauan.

## Prompt baku (siap salin Jenderal)

```text
Edit talking head ini jadi reel, gaya seperti reference ini: [link/contoh reference].
Bersihkan audionya kualitas HD, hapus jeda-jedanya, ganti background-nya jadi
studio kreator modern, dan tambahkan motion graphics seperti reference: hook
text, kartu bernomor per poin, caption karaoke kata-per-kata, indikator
progres, dan kartu CTA di akhir, plus cover frame. Jangan ubah penampilan,
bahasa, dan gerakanku. Ejaan nama yang harus benar: [tulis nama brand/alat].
```

Baris terpenting adalah larangan mengubah penampilan/bahasa/gerakan.
Nama brand/alat yang ejaannya tricky ditulis eksplisit di prompt, karena
caption dan kartu dibuat dari suara — ucapkan juga namanya dengan jelas
saat take.

## Hasil standar satu kali edit

- **Jeda terpotong** — pacing rapat dan menghentak, tidak ada kata hilang.
- **Audio HD bersih** — denoise (DeepFilterNet) + EQ + loudnorm −14 LUFS,
  suara Jenderal tetap suaranya, hanya bersih dan lantang setara reel.
- **Background studio kreator** — orang di-matting (RVM temporal,
  `~/workspace/cinematic-libs`, ±295 ms/frame CPU; rembg sebagai cadangan)
  lalu dikomposit di atas latar studio hasil generate/blur yang rapi.
- **Caption karaoke kata-per-kata** dalam bahasa Jenderal, sinkron word
  timestamps faster-whisper.
- **Kartu bernomor per poin** dengan mini-demo/ikon bila membantu, muncul
  mengikuti ucapan.
- **Hook text + progress pills** — hook menjual 3 detik pertama, pills yang
  terisi menjaga penonton bertahan.
- **Kartu CTA akhir** — satu aksi jelas + kartu profil Jenderal.
- **Cover frame** bersih siap dipasang sebagai sampul.
- Output **1080×1920 HQ** siap upload, plus **versi tanpa musik** bila
  Jenderal mau menempel trending audio di platform dengan volume rendah di
  bawah suara.

## Review per timestamp

Jenderal menonton sekali, lalu menyebut detik + perubahan seperti bicara ke
editor: "0:12 teksnya besarkan", "background agak gelapkan", "caption
kuning saja", "hook text lebih bold". Revisi dikerjakan pada edit yang sama.

Cek 30 detik sebelum Jenderal menyetujui:

- Mic dan prop utuh — logo, tangan, produk sama seperti take asli.
- Ejaan nama benar di caption/kartu (bukan seperti bunyinya).
- Caption sesuai kata yang diucapkan, terutama nama, angka, dan CTA.

## Posting

- Upload file 1080×1920, pasang cover frame yang disiapkan.
- Caption + pinned comment berisi semua link — di situlah klik terjadi.
- Akhiri dengan CTA komentar satu kata dan balas komentar-komentar awal;
  jam pertama itu penting.
- Musik trending: pakai versi tanpa musik, tempel track di platform dengan
  volume rendah di bawah suara.

## Pro tips

- Twist terbaik disimpan terakhir.
- Satu frame "screenshot" yang layak disimpan penonton.
- Rekam 1080p untuk tepi matting yang tajam.
- Minta versi tanpa musik untuk trending audio.
- Satu reference, satu gaya — jangan campur dua reference.
- Ucapkan nama brand/alat dengan jelas; eja yang tricky di prompt.

## Batas jujur pipeline kita

Matting berjalan di CPU (RVM ±3,4 fps di 720×1280), jadi reel 40 detik
butuh waktu proses menit-an, bukan sulap real-time. Background studio adalah
hasil generate/komposit, kualitas tepinya tergantung cahaya dan kontras take
asli. Wajah, bahasa, dan gerakan tidak pernah diubah; kata transkrip yang
ragu selalu ditandai ke Jenderal, tidak ditebak diam-diam. Musik berlisensi
tidak ditempel dari sini — versi tanpa musik disiapkan untuk trending audio
di platform.
