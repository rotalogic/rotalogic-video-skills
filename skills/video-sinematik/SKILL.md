---
name: video-sinematik
description: Video Sinematik — merakit potongan-potongan video + bahan SFX/VFX (biasanya dari Google Drive) menjadi film pendek sinematik/drama 1–2 menit gaya perfilman. Pakai saat Wildan berkata "buatkan video sinematik dari potongan video ini", mengirim beberapa klip untuk dijadikan satu film pendek, atau meminta edit drama/sinematik (letterbox, grading film, slow motion, SFX per adegan, judul & kredit film). Bukan untuk edit talking-head satu klip (itu gaya REF-01 s.d. REF-07) dan bukan video animasi/explainer.
---

# Video Sinematik

Merakit klip-klip mentah Wildan menjadi satu film pendek 1–2 menit yang terasa
seperti film: urutan shot bercerita, warna film konsisten, tempo drama, suara
berlapis (dialog bersih + ambience + SFX + musik), judul dan kredit sinematik.

Perintah panggil: **"Buatkan video sinematik dari potongan video ini"**
(variasi: "jadikan film pendek", "edit sinematik", "drama 1 menit").

## Mesin & alat (sudah terpasang dan teruji)

- **HyperFrames** — komposisi & render (skill di `~/.claude/skills`).
- **ffmpeg 8.1.2** — `lut3d` (grading .cube), `vidstabdetect/transform`
  (stabilisasi), `minterpolate` (slow motion), `afftdn`/`arnndn` (denoise),
  `loudnorm`. Semua filter ini sudah ada di binary, tidak perlu pasang apa pun.
- **LUT film** — `~/workspace/video-reference/luts/blackmagic-camera/`
  (12 Rec709 + 4 Log). Pakai Rec709 untuk klip HP biasa; Log hanya untuk
  footage yang memang direkam log.
- **Matting orang temporal** — Robust Video Matting ONNX
  `~/workspace/cinematic-libs/models/rvm_mobilenetv3_fp32.onnx` (15 MB,
  GPL-3.0, dipakai lokal saja, jangan didistribusikan). Jalan di onnxruntime
  dari `~/workspace/matting-libs`. Teruji 17 Des 2026: ±295 ms/frame
  720×1280 CPU (±3,4 fps), tepi rambut/telinga/mic bersih, dan karena
  recurrent, matte stabil antar-frame (tidak berkedip seperti matting
  per-frame). Estimasi: klip 60 dtk @30fps ≈ 9 menit proses.
- **Matting per-frame** — rembg `u2net_human_seg` (`~/workspace/matting-libs`,
  ±9 dtk/frame): hanya untuk frame tunggal / segmen sangat pendek.
- **Pembersih dialog** — DeepFilterNet `~/workspace/cinematic-libs/bin/deep-filter`
  (v0.5.6, MIT/Apache-2.0). Teruji: 8 dtk audio diproses ±1,7 dtk CPU.
  Khusus suara manusia; jangan lewatkan musik/ambience ke alat ini.
- **Transkripsi** — faster-whisper (`~/workspace/transcribe-libs`) untuk
  subtitle & mencari titik potong dialog.
- **Voice over** — `/opt/hatch/bin/tts` bila narasi diminta.
- **Musik** — bahan dari Wildan lebih dulu; bila tidak ada dan diminta,
  MusicGen lokal (`~/workspace/hyperframes-otw/otw-scale-film/music/pylibs`).
- **SFX** — bahan dari Wildan (Drive) lebih dulu; cadangan pustaka SFX
  media-use di `~/.claude/skills/media-use/audio/assets/sfx/`.

## Alur kerja

### 1. Intake bahan
- Unduh semua bahan dari Google Drive (klip, SFX, VFX, musik) ke folder kerja
  `~/workspace/film-<nama>/bahan/`. Jangan mengedit file asli; kerja di salinan.
- Inventarisasi tiap klip dengan ffprobe: durasi, resolusi, fps, rotasi,
  ada/tidak audio. **Jangan transpose** klip ber-metadata rotasi — decode polos
  sudah tegak (pelajaran edit-video-1 s.d. 4).
- Ekstrak 1–3 frame contoh per klip dan lihat isinya. Catat shot list:
  nomor klip, isi adegan, momen terbaik (in/out), dialog bila ada
  (transkripsi klip berdialog).
- Laporkan inventaris ke Wildan bila urutan cerita belum jelas. Bila ia sudah
  memberi urutan/naskah, ikuti itu; jangan mengarang adegan yang tidak ada
  bahannya.

### 2. Rancangan film (sebelum render)
Tulis rancangan singkat dan tunjukkan ke Wildan bila arahnya belum dikunci:
- Logline satu kalimat + struktur: pembuka (hook visual 3 dtk pertama) →
  pengembangan → klimaks → penutup.
- Urutan shot + durasi tiap shot (total 60–120 dtk). Shot drama umumnya
  2–6 dtk; shot pembuka/penutup boleh lebih panjang untuk napas.
- Look: pilihan LUT + letterbox atau penuh (lihat §4).
- Peta suara: dialog, ambience, SFX per adegan, musik (lihat §6).
Render penuh hanya setelah rancangan disetujui atau Wildan bilang gas.

### 3. Penyusunan shot & tempo
- **Cut on action**: potong di tengah gerakan (langkah, menoleh, membuka
  pintu) supaya sambungan tidak terasa.
- **J-cut / L-cut**: suara adegan berikut masuk ±0,3–1 dtk sebelum gambarnya
  (J) atau suara adegan ini bertahan di gambar berikut (L) — ini yang paling
  membuat edit terasa film, bukan slideshow.
- Tempo drama: beri napas sebelum kalimat penting; jangan potong reaksi
  wajah terlalu cepat. Klimaks boleh lebih rapat, penutup melambat.
- Hindari jump cut tak sengaja pada subjek sama dari sudut sama; selingi
  shot sisipan (detail tangan, benda, suasana) dari bahan yang ada.
- Setiap potongan harus punya alasan cerita. Ragu antara dua titik potong:
  pilih yang gerakannya lebih bersih.

### 4. Look film
- **Rasio**: letterbox 2.39:1 di kanvas 16:9 untuk rasa bioskop, atau 16:9
  penuh; vertikal 9:16 hanya bila memang untuk Reels/Shorts (letterbox di
  vertikal biasanya membuang terlalu banyak gambar — tanyakan bila ragu).
- **Grading**: satu LUT yang sama untuk semua shot agar konsisten
  (`lut3d` ffmpeg atau filter CSS di HyperFrames untuk pratinjau; hasil akhir
  lebih baik dibakar via ffmpeg sebelum komposisi). Koreksi dulu paparan/
  white balance antar-klip (eq/colorbalance) baru LUT, supaya shot dari
  kamera/suasana berbeda menyatu. Kekuatan LUT boleh diturunkan dengan
  mencampur versi asli (blend 60–80%) bila terlalu pekat.
- **Grain**: noise halus bergerak (ffmpeg `noise=alls=6:allf=t+u` atau
  overlay grain di HyperFrames, opacity rendah). Grain menyamarkan beda
  kualitas antar-klip.
- **Vignette** lembut di semua shot. **Halation/glow** hanya seperlunya pada
  sorotan terang (blur + screen, opacity sangat rendah) — berlebihan membuat
  gambar terlihat seperti filter HP.
- **Gerak kamera digital**: push-in sangat perlahan (scale 1.0→1.05–1.08
  sepanjang shot) untuk shot statis; punch zoom hanya untuk aksen, jangan
  jadi gaya utama film drama.
- **Stabilisasi**: klip goyang yang mengganggu → `vidstabdetect` +
  `vidstabtransform` (smoothing 10–30, crop secukupnya). Goyang tangan ringan
  yang natural boleh dipertahankan; film tidak harus steril.

### 5. Slow motion, speed ramp, transisi
- Slow motion dari footage 30fps: perlambat 50% dengan `minterpolate`
  (mi_mode=mci) atau setpts + minterpolate ke fps target. Di bawah 40%
  artefak mulai terlihat; sampaikan batas ini bila Wildan minta lebih lambat.
  Footage 60fps bisa 25% dengan bersih.
- Speed ramp: ubah kecepatan bertahap di sekitar momen penting (masuk lambat,
  keluar normal) — satu-dua kali per film, jangan di semua shot.
- Transisi hemat: cut lurus adalah bawaan film. Dissolve 0.5–1 dtk untuk
  lompat waktu/kenangan; match cut bila ada kemiripan bentuk/gerakan antar
  shot; whip pan hanya bila gerak kamera memang mendukung. Hindari transisi
  efek CapCut (glitch, spin, zoom blur) kecuali Wildan memintanya.

### 6. Suara (setengah dari rasa film)
- **Dialog**: ekstrak WAV 48 kHz mono → `deep-filter -D` → kembalikan.
  Hasilnya hanya untuk trek dialog; ambience direkam terpisah di bawahnya
  supaya ruangan tetap hidup. Samakan level dialog antar-klip.
- **Ambience**: lapisan suasana ruangan/jalan/alam di bawah seluruh adegan,
  level rendah, crossfade antar-adegan (jangan putus mendadak).
- **SFX per adegan**: pasang dari bahan Wildan mengikuti aksi di gambar
  (langkah, pintu, kendaraan). SFX yang tidak ada bahannya: cari di pustaka
  cadangan atau laporkan kosong — jangan mengarang bunyi yang menyesatkan.
- **Musik**: masuk/keluar dengan fade, ducking otomatis di bawah dialog
  (sidechain), berhenti/hening sesaat sebelum klimaks sering lebih kuat
  daripada musik terus-menerus.
- **Loudness akhir**: −14 LUFS (standar platform), true peak −1,5 dB.
  Dialog harus selalu di atas musik; cek dengan telinga di hasil akhir,
  bukan hanya angka.

### 7. Judul, kredit, subtitle
- Judul film: tipografi tenang (serif atau sans bersih, tracking lebar,
  huruf kapital), muncul perlahan (fade 1 dtk) di atas shot pembuka atau
  layar hitam singkat. Tanpa animasi ramai.
- Kredit penutup: nama pemeran/peran dan "Film pendek oleh …" seperlunya,
  fade in/out, tahan cukup lama untuk dibaca.
- Subtitle hanya bila diminta atau dialog sulit didengar: teks putih kecil
  di area bawah (di dalam letterbox bila ada), satu-dua baris, tanpa blok
  warna gaya REF. Tanda kata yang ragu dari transkripsi ke Wildan.

### 8. Matting & tracking (bila adegan membutuhkannya)
- Orang di depan latar lain / teks di belakang orang / ganti latar:
  RVM ONNX per frame berurutan (state recurrent diteruskan antar-frame,
  `downsample_ratio` ±0.375 untuk 720p, 0.25 untuk 1080p), hasilkan
  rangkaian PNG alpha atau video alpha, lalu komposit di HyperFrames/ffmpeg.
  Proses hanya segmen yang perlu, bukan seluruh film.
- Objek bukan orang, atau teks/efek mengikuti titik bergerak: belum ada alat
  terpasang. Jalur yang sudah diriset (keputusan Wildan sebelum pasang):
  SAM 2 (Meta, Apache-2.0, butuh torch ≥2.5.1, CPU sangat lambat — hanya
  klip pendek resolusi rendah) untuk mask objek; MediaPipe (Google,
  Apache-2.0, CPU ringan) untuk landmark wajah/pose/tangan; CoTracker
  (Meta, CC-BY-NC — non-komersial, GPU disarankan) untuk titik. Jangan
  menjanjikan tracking kompleks sebelum alatnya terpasang dan teruji.

### 9. Render & verifikasi (aturan yang sudah terbukti)
- Komposisi HyperFrames: setiap `<video>` wajib punya `id`, `class="clip"`,
  `data-start`, `data-duration`, `data-track-index`, dan
  `data-has-audio="true"` (atau `muted`); video adalah anak langsung stage,
  jangan dibungkus div berwaktu. `hyperframes check` harus 0 error.
- Render panjang via **systemd service**, bukan sesi chat/exec (render batal
  bila proses induk mati). Env: `HYPERFRAMES_CACHE_DIR=/root/hfcache`,
  `HYPERFRAMES_BROWSER_PATH=...chrome-headless-shell...`,
  `TMPDIR` di workspace (/tmp hanya 512 MB). Pakai
  `node_modules/.bin/hyperframes` lokal proyek, bukan npx.
- Alternatif murni ffmpeg (tanpa teks/overlay): rangkai shot dengan
  filter_complex concat + xfade; lebih cepat untuk film tanpa grafis.
- Verifikasi hasil dari file-nya: durasi, resolusi, fps (ffprobe); ekstrak
  frame di tiap sambungan shot + judul + kredit dan lihat; cek loudness.
  Jangan menyatakan selesai dari log saja.
- Kirim file akhir ke `~/workspace/your_files/` + laporan checklist
  ✅ selesai / 🔄 berjalan / ⬜ belum / ⏸ menunggunya.

## Batas jujur (sampaikan apa adanya)

- Tanpa Premiere Pro/After Effects dan tanpa mengendalikan aplikasi di laptop
  Wildan (Tailscale hanya untuk mengambil/mengirim file, bukan mengklik GUI).
- CPU saja: matting RVM ±3,4 fps di 720×1280; slow motion minterpolate dan
  render HyperFrames 1080p butuh menit, bukan detik. Beri estimasi waktu
  sebelum render panjang.
- VFX tracking/rotoscoping objek umum terbatas sampai SAM 2/MediaPipe
  dipasang atas keputusan Wildan. Efek 3D/partikel kompleks di luar jangkauan.
- Tidak mengarang adegan, SFX, atau dialog yang tidak ada bahannya; kekurangan
  bahan dilaporkan sebagai daftar belanja shot, bukan ditambal diam-diam.

## Atribusi alat

HyperFrames (HeyGen, Apache-2.0), ffmpeg (LGPL/GPL), Robust Video Matting
(PeterL1n, GPL-3.0 — model dipakai lokal), rembg (MIT), DeepFilterNet
(Rikorose, MIT/Apache-2.0), faster-whisper (MIT). LUT pihak ketiga di folder
luts tidak didistribusikan ulang. Skill ini tulisan orisinal RotaLogic.
