---
name: aset-edit-video
description: Aset Edit Video — indeks induk semua skill edit & produksi video Wildan plus 7 gaya REF, supaya gampang dipanggil. Pakai saat Wildan menyebut "aset edit video", bertanya skill/gaya edit video apa saja yang ada, atau meminta edit/buat video tanpa menyebut gaya/skill spesifik — dari sini arahkan ke skill atau gaya REF yang tepat lalu baca SKILL.md / STYLE-GUIDE-nya sebelum bekerja.
---

# Aset Edit Video

Satu pintu untuk semua kemampuan edit & produksi video Wildan. Wildan memanggilnya
cukup dengan menyebut **"aset edit video"**, nama skill, atau kode REF.

## Cara Wildan memanggil

- Edit video yang sudah ada: kirim video + `Pakai REF-0X (Nama Gaya) untuk edit video ini`
- Buat video baru: sebut jenisnya, mis. "buatkan explainer 45 detik tentang …",
  "buatkan video pembelajaran Sesi 2 …", "buatkan video wrapped rekap tahunan …"
- Lihat/pilih dari halaman: Space **Database Referensi Edit Video**
  (slug `database-referensi-edit-video`) — kartu gaya REF + kartu skill, tombol
  "Salin Perintah" menyalin perintah panggil persis.
- Repo publik: https://github.com/rotalogic/rotalogic-video-skills

## Skill produksi video (10)

Semua di `~/workspace/custom-skills/<nama>/SKILL.md` — baca SKILL.md-nya sebelum memakai.

| Skill | Untuk | Perintah contoh |
|---|---|---|
| `vibevideo-weiyu` | REF-06 Kata Raksasa di Belakang + REF-07 Jendela Bundar Relasi | "Pakai REF-06 (Kata Raksasa di Belakang) untuk edit video ini" |
| `video-pembelajaran` | Video edukasi animasi karakter pengajar, landscape 1280×720 + portrait 1080×1920, checkpoint interaktif | "Buatkan video pembelajaran Sesi 2 …" |
| `explainer-video` | Explainer 30–90 detik: skrip → storyboard → narasi/caption sinkron | "Buatkan explainer 45 detik tentang …" |
| `diagram-animation` | Diagram/flowchart/chart reveal bertahap, data mengalir di konektor | "Animasikan diagram ini …" |
| `whiteboard-animation` | Gaya VideoScribe: tangan menggambar sketsa | "Buatkan whiteboard animation tentang …" |
| `isometric-animation` | Adegan 2.5D isometrik, exploded diagram, kota/stack iso | "Buatkan animasi isometrik …" |
| `wrapped-video` | Gaya Spotify Wrapped / year-in-review / video data personal | "Buatkan video wrapped …" |
| `repo-launch-video` | Video rilis 15–30 detik dari repo software + GIF README | "Buatkan video rilis untuk repo ini" |
| `video-sinematik` | Film pendek sinematik/drama 1–2 menit dari potongan video + SFX/VFX (Drive): shot & tempo, grading LUT, letterbox, slow motion, dialog bersih, judul & kredit | "Buatkan video sinematik dari potongan video ini" |
| `talking-head-reel` | Satu raw take bicara ke kamera + satu reference = reel vertikal: jeda dipotong, audio HD bersih, background diganti studio kreator (matting), caption karaoke, hook text, kartu bernomor, progress pills, CTA card, cover frame; wajah/bahasa/gerakan tidak diubah | "Edit talking head ini jadi reel" (+ video + reference) |

## Gaya edit referensi (7)

Panduan lengkap di `~/workspace/video-reference/STYLE-GUIDE*.md`; video referensi asli
REF-01 s.d. REF-05 juga di folder itu (karya pihak lain, jangan disebar sebagai milik sendiri).

| Kode | Gaya | Cocok untuk |
|---|---|---|
| REF-01 | Biru Elektrik | Demo produk/AI: hook persen, UI chat diketik, subtitle blok biru, CTA komentar |
| REF-02 | Lime Kinetic | Promo/pengumuman agresif: punch zoom, kata kunci lime raksasa, frame REC |
| REF-03 | Neon Editor | Manifesto satu kalimat ±7 detik: kata neon di belakang subjek, tukar adegan |
| REF-04 | Podcast Putih | Podcast tenang: teks putih skala campur + B-roll bermakna |
| REF-05 | Serif Montase | Monolog reflektif: kartu rounded di atas hitam, serif italic, montase |
| REF-06 | Kata Raksasa di Belakang | Monolog argumen: frasa raksasa di belakang orang (matting), kartu di atas kepala, subtitle dwibahasa |
| REF-07 | Jendela Bundar Relasi | Cerita relasi: pembicara di jendela bundar emas + diagram relasi berfokus |

## Mesin & pipeline

- Render: **HyperFrames** (heygen-com/hyperframes) — skill terpasang di `~/.claude/skills`
  (hyperframes, hyperframes-cli, hyperframes-registry, media-use, reverse-any-video,
  slideshow, style-sampling).
- Transkripsi kata-per-kata: faster-whisper `small` Bahasa Indonesia
  (`~/workspace/transcribe-libs`).
- Matting orang REF-06: rembg `u2net_human_seg` (`~/workspace/matting-libs`, model di
  `~/workspace/matting-test/models`), teruji bersih 17 Des 2026, ±9 dtk/frame CPU —
  matting hanya segmen kata raksasa.
- Matting orang temporal (film): Robust Video Matting ONNX 15 MB
  (`~/workspace/cinematic-libs/models/`), teruji 17 Des 2026 ±295 ms/frame
  720×1280 CPU, matte stabil antar-frame. Pembersih dialog DeepFilterNet
  (`~/workspace/cinematic-libs/bin/deep-filter`), 8 dtk audio ±1,7 dtk CPU.
  LUT film .cube di `~/workspace/video-reference/luts/blackmagic-camera/`.
- Alur baku: probe (jangan transpose video berotasi) → transkripsi → komposisi
  720×1280 → check 0 error → render via systemd → loudnorm −15 LUFS → verifikasi
  frame → kirim + laporan checklist ✅/🔄/⬜/⏸. Detail: repo publik
  `docs/pipeline-edit.md`.
- Kata transkrip yang ragu selalu ditandai ke Wildan, tidak ditebak diam-diam.
  Tidak mengarang screenshot/angka/B-roll. Musik latar hanya bila diminta.

## Atribusi & batas

- Enam skill (explainer, diagram, whiteboard, isometric, wrapped, repo-launch) dari
  iart-ai/explainer-video-skills, MIT © 2026 iart.ai — LICENSE + SOURCE.md di tiap folder.
- REF-06/07 adaptasi konsep weiyu-vibevideo-skills karya 喂鱼 (sakuraoxo),
  CC BY-NC-SA 4.0: personal, non-komersial, wajib atribusi; file/skrip/aset repo itu
  tidak pernah dipakai (gagal cek risiko eksekusi + macOS/Remotion).
- `talking-head-reel` adaptasi konsep panduan Vidit Mehrotra (@vdmsocial),
  ditulis ulang kata-kata sendiri, tanpa file/teks aslinya.
- Plugin CapCut dari CDN TikTok tidak dipasang (target Codex Desktop + red flag).
- Skill/gaya baru yang Wildan tetapkan: tambahkan ke indeks ini, ke Database
  Referensi Edit Video, dan ke repo publik rotalogic-video-skills.
