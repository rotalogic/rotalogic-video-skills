# Referensi 07 — "Jendela Bundar Relasi" (圆窗关系图, ditambahkan 15 Des 2026)

Sumber konsep: repo `sakuraoxo-clio/weiyu-vibevideo-skills` karya 喂鱼 (sakuraoxo),
CC BY-NC-SA 4.0 (personal, non-komersial, wajib atribusi). Tidak ada file video
referensi milik kita untuk gaya ini; thumbnail di database adalah **pratinjau skematik
buatan asisten**, bukan frame dari video aslinya. Implementasi memakai pipeline kita
(HyperFrames), bukan template/font/SFX repo tersebut. Skill: `vibevideo-weiyu`.

## Format & suasana
- Vertikal 9:16 (720×1280), segmen ngomong yang membahas relasi antar-orang/perusahaan.
- Rasa: papan penjelasan hidup — diagram yang "bernapas" mengikuti cerita, bukan slide statis.

## Ciri utama — jendela bundar + diagram relasi
- Saat diagram tampil, pembicara menyusut ke **jendela bundar bertepi emas di kanan
  atas**, masuk/keluar dengan transisi gerakan kamera (bukan potong kasar).
- Tengah frame: **diagram relasi** — node orang/perusahaan, garis hubungan, panah arah.
- **Fokus mengikuti cerita:** yang sedang dibahas jadi tajam dan didekati kamera
  (didorong/digeser), node lain blur. Garis hubungan menyala satu per satu sesuai
  urutan ucapan; tahan ≥1 detik sebelum memudar.
- Wajah di jendela bundar sejajar (tracking + penghalusan), skala ±0,68 agar bahu terlihat.

## Detail visual
- Dekorasi teks Inggris selalu huruf kecil.
- Panah solid #8E8E8E ±18px, tidak tembus pandang; garis tidak menimpa label.
- Gambar/logo ditaruh di tengah frame; logo dari Wildan dipakai apa adanya.
- Subtitle, gradasi hitam, judul pembuka satu lapisan overlay.
- Pratinjau dulu; render setelah Wildan bilang ekspor.

## Prinsip isi
- Diagram hanya memuat relasi yang **benar-benar diucapkan**; jangan menambah hubungan
  karangan. Urutan menyala = urutan cerita.
- Semua sudah terhubung → berhenti, jangan tambah garis dekorasi.

## Aturan pakai
- Cocok untuk: cerita bisnis/organisasi, silsilah, peta pemain industri, kronologi
  siapa-berhubungan-dengan-siapa.
- Syarat: materi harus memang punya relasi untuk digambar; untuk monolog opini tanpa
  relasi, pakai REF-06.
- Bedakan: REF-01 = diagram UI produk; REF-07 = diagram relasi orang/perusahaan
  dengan pembicara tetap hadir di jendela bundar.
- Atribusi konsep ke 喂鱼 (sakuraoxo) bila hasil dipublikasikan; jangan jual gaya ini
  sebagai template produk.
