# Pipeline Edit Video

Alur kerja baku setiap edit video gaya REF (terbukti di REF-01 s.d. REF-04) dan
catatan teknis yang tidak boleh dilanggar.

## Alur

1. **Probe** — `ffprobe` untuk codec, dimensi, rotasi, durasi, audio.
   - Video HP sering terkode landscape + metadata `rotation=90`; ffmpeg
     meng-autorotate saat dekode sehingga hasil dekode polos sudah tegak
     portrait. **Jangan tambah filter transpose** — itu membuat hasil miring.
   - Peringatan: strip frame pratinjau unggahan di chat bisa tertukar antar-file.
     Selalu verifikasi isi file dari disk (ffprobe + frame ekstrak) sebelum
     menentukan mana video utama dan mana B-roll.
2. **Transkripsi** — faster-whisper model `small`, `language="id"`,
   `word_timestamps=True`, VAD aktif. Koreksi kata yang jelas salah dengar
   (nama tempat, istilah) di caption; kata yang ragu ditandai ke Wildan.
3. **Aset** — video utama ditranskode plain-decode + `scale=720:1280:flags=lanczos`
   (H.264, AAC). B-roll dipotong per segmen makna.
4. **Komposisi** — satu komposisi root HyperFrames 720×1280, generator Python
   menulis `index.html` dari data chunk caption (kata, waktu, gaya).
   - Setiap `<video>` wajib punya `id` dan `data-start`/`data-duration` sendiri
     sebagai anak langsung stage; video bersuara wajib `data-has-audio="true"`
     dan **tanpa** atribut `muted`.
   - Kata caption: span per kata, fade+naik lembut pada waktu ucapannya.
   - Deterministik: tanpa `Date.now`/`Math.random`/timer; satu timeline GSAP paused.
5. **Check** — `hyperframes check` harus 0 error sebelum render.
   Peringatan craft/safe-zone dinilai kasus per kasus, bukan diabaikan diam-diam.
6. **Render** — lewat layanan systemd (oneshot), bukan sesi chat/exec biasa:
   CLI membatalkan render saat proses induk mati. Environment yang dibutuhkan:
   `HYPERFRAMES_CACHE_DIR`, `HYPERFRAMES_BROWSER_PATH` (chrome-headless-shell),
   `TMPDIR` di disk besar (bukan tmpfs kecil), `HOME`, `PATH`.
   Unit systemd di `/etc/systemd/system` bisa hilang saat VM diganti — buat ulang
   dari pola yang sama bila tidak ada.
7. **Normalisasi audio** — loudnorm `I=-15:TP=-1.5:LRA=11`, video stream disalin.
8. **Verifikasi frame** — ekstrak frame pada momen kunci (kata raksasa, sisipan
   B-roll, penutup) dan lihat sendiri sebelum kirim. Cacat (teks kepotong tepi,
   dsb.) diperbaiki dan di-render ulang, disebutkan jujur di laporan.
9. **Kirim** — MP4 final + laporan checklist ✅/🔄/⬜/⏸.

## Estimasi waktu

Video vertikal 60 detik: transkripsi ±1 menit, bangun komposisi ±5 menit,
render ±5–7 menit, normalisasi + verifikasi ±1 menit.

## Yang tidak dilakukan pipeline ini

- Tidak memasang/menjalankan skrip dari repo pihak ketiga yang gagal pemeriksaan
  risiko eksekusi; konsepnya boleh dipelajari dari teks dan diadaptasi.
- Tidak mengarang tangkapan layar, angka, atau B-roll: bukti visual harus asli
  atau diberi label skema.
- Tidak menambah musik latar tanpa diminta (beberapa gaya memang mengandalkan
  suara + teks); musik bisa ditambahkan sebagai revisi cepat.
