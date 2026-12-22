# RotaLogic Video Skills

Kumpulan skill edit & produksi video milik Wildan (RotaLogic) dalam satu repo:
10 skill produksi video + 7 gaya edit referensi (REF-01 s.d. REF-07) + panduan
pipeline kerja. Mesin rendernya **HyperFrames** (dependensi eksternal, lihat
[Kebutuhan mesin](#kebutuhan-mesin)).

## Cara penggunaan cepat

### 1. Edit video yang sudah ada — pilih gaya REF

Kirim file videonya, lalu beri perintah persis format ini:

```text
Pakai REF-02 (Lime Kinetic) untuk edit video ini
```

| Kode | Gaya | Cocok untuk |
|---|---|---|
| REF-01 | Biru Elektrik | Demo produk/AI: hook persen raksasa, UI chat diketik, subtitle blok biru, CTA komentar |
| REF-02 | Lime Kinetic | Promo jasa/pengumuman agresif: punch zoom, kata kunci lime raksasa, frame REC |
| REF-03 | Neon Editor | Manifesto satu kalimat ±7 detik: kata neon raksasa di belakang subjek, tukar adegan |
| REF-04 | Podcast Putih | Podcast/wawancara tenang: teks putih polos skala campur + B-roll bermakna |
| REF-05 | Serif Montase | Monolog reflektif: kartu rounded di atas hitam, serif italic kata emosional, montase |
| REF-06 | Kata Raksasa di Belakang | Monolog argumen: frasa kunci raksasa di belakang orang, kartu gambar di atas kepala |
| REF-07 | Jendela Bundar Relasi | Cerita relasi orang/perusahaan: jendela bundar emas + diagram relasi berfokus |

Detail tiap gaya ada di folder [`styles/`](styles/). Boleh juga kirim video pendamping
(B-roll, klip berita, foto objek) dalam pesan yang sama — sebutkan mana video utama dan
mana sisipannya. Tanpa B-roll, gaya yang membutuhkannya (terutama REF-04) tetap jalan
dengan elemen lainnya, dan kekurangannya disebutkan apa adanya.

### 2. Buat video baru — sebut jenisnya

| Skill | Contoh perintah |
|---|---|
| `video-pembelajaran` | "Buatkan video pembelajaran Sesi 2 tentang relasi, landscape + Shorts" |
| `explainer-video` | "Buatkan explainer 45 detik tentang cara kerja CYBORG" |
| `diagram-animation` | "Animasikan diagram arsitektur ini, reveal bertahap" |
| `whiteboard-animation` | "Buatkan whiteboard animation tentang inflasi" |
| `isometric-animation` | "Buatkan animasi isometrik tumpukan layer server" |
| `wrapped-video` | "Buatkan video wrapped rekap tahunan RotaLogic" |
| `repo-launch-video` | "Buatkan video rilis untuk repo ini" |
| `vibevideo-weiyu` | Sama dengan REF-06 / REF-07 di atas |
| `video-sinematik` | "Buatkan video sinematik dari potongan video ini" (film pendek drama 1–2 menit dari klip + SFX/VFX) |
| `talking-head-reel` | "Edit talking head ini jadi reel" (+ video raw + reference; background studio, caption karaoke, kartu bernomor, CTA, cover) |

### 3. Yang terjadi sesudah perintah

1. **Probe** file (orientasi, durasi, audio). Video HP sering tersimpan miring dengan
   metadata rotasi — dekode polos membuatnya tegak; jangan tambah transpose.
2. **Transkripsi kata-per-kata** (faster-whisper, Bahasa Indonesia) untuk timing caption.
3. **Komposisi** dibangun mengikuti panduan gaya (HyperFrames, 720×1280 untuk vertikal).
4. **Pemeriksaan** komposisi (0 error) sebelum render.
5. **Render** di latar belakang (video 60 detik ≈ 5–7 menit total).
6. **Normalisasi audio** (loudnorm −15 LUFS) + **verifikasi frame** hasil satu per satu.
7. MP4 dikirim di chat dengan laporan checklist. Kata yang transkrip mesinnya ragu
   selalu ditandai untuk dikoreksi, tidak ditebak diam-diam.

Detail teknis pipeline: [`docs/pipeline-edit.md`](docs/pipeline-edit.md).

## Isi repo

```text
rotalogic-video-skills/
├── README.md                  ← dokumen ini (cara penggunaan)
├── skills/
│   ├── vibevideo-weiyu/       REF-06 & REF-07 (adaptasi konsep, lihat atribusi)
│   ├── video-pembelajaran/    video edukasi animasi karakter pengajar
│   ├── explainer-video/       explainer 30–90 detik
│   ├── diagram-animation/     diagram/flowchart/chart animasi
│   ├── whiteboard-animation/  gaya VideoScribe
│   ├── isometric-animation/   adegan 2.5D isometrik
│   ├── wrapped-video/         gaya Spotify Wrapped
│   ├── repo-launch-video/     video rilis dari repo software
│   ├── video-sinematik/       film pendek sinematik/drama dari potongan klip
│   ├── talking-head-reel/     raw take bicara ke kamera jadi reel vertikal
│   └── aset-edit-video/       indeks induk semua skill + gaya REF
├── styles/
│   ├── REF-01 … REF-07        panduan gaya edit (markdown)
│   └── thumbs/                pratinjau skematik REF-06/07 (buatan sendiri)
└── docs/
    ├── pipeline-edit.md       alur kerja teknis edit video
    └── atribusi-lisensi.md    asal-usul & lisensi tiap bagian
```

## Kebutuhan mesin

Repo ini berisi **pengetahuan** (skill + panduan gaya), bukan mesin rendernya.
Untuk menjalankan pipeline-nya dibutuhkan:

- **HyperFrames** — https://github.com/heygen-com/hyperframes (Apache 2.0).
  Pasang skill-nya: `npx -y hyperframes skills update` (butuh Node 22+).
- **ffmpeg** — probe, transkode, normalisasi audio, ekstrak frame.
- **faster-whisper** — transkripsi kata-per-kata (model `small`, Bahasa Indonesia).
- Chrome headless untuk render komposisi (disediakan HyperFrames/Puppeteer).

Catatan lingkungan: render panjang harus jalan sebagai layanan latar (systemd),
bukan di sesi chat, karena CLI membatalkan render saat proses induknya mati.

## Atribusi & lisensi

Ringkasnya (detail di [`docs/atribusi-lisensi.md`](docs/atribusi-lisensi.md)):

- Enam skill (`explainer-video`, `diagram-animation`, `whiteboard-animation`,
  `isometric-animation`, `wrapped-video`, `repo-launch-video`) berasal dari
  **iart-ai/explainer-video-skills** (pack explainer dari iart-ai/motion-skills),
  lisensi **MIT** © 2026 iart.ai — berkas teksnya saja, tanpa script pembantu.
  Tiap folder membawa `LICENSE` + `SOURCE.md` sendiri.
- `vibevideo-weiyu` (REF-06/07) adalah **adaptasi konsep** dari
  **sakuraoxo-clio/weiyu-vibevideo-skills** karya 喂鱼 (sakuraoxo),
  **CC BY-NC-SA 4.0**: personal, non-komersial, wajib atribusi. Tidak ada file,
  template, font, atau SFX dari repo itu di sini.
- `talking-head-reel` adalah adaptasi konsep panduan talking-head reel edit
  oleh **Vidit Mehrotra (@vdmsocial)**, ditulis ulang dengan kata-kata sendiri;
  tidak ada teks/file dari panduan aslinya di sini.
- `video-pembelajaran`, `video-sinematik`, `aset-edit-video`, dan panduan gaya
  REF-01 s.d. REF-05 adalah karya sendiri
  untuk Wildan/RotaLogic.
- Video referensi asli REF-01 s.d. REF-05 adalah karya pihak lain dan **tidak**
  disertakan di repo ini; yang ada hanya panduan gayanya.
