# Atribusi & Lisensi

Repo ini gabungan karya sendiri dan adaptasi/salinan berlisensi. Status tiap bagian:

## Dari iart-ai (MIT)

Skill berikut disalin **berkas teksnya saja** (SKILL.md, README.md, references/)
dari repo **iart-ai/explainer-video-skills** (pack explainer dari
iart-ai/motion-skills), atas persetujuan Wildan pada 17 Desember 2026, tanpa
script pembantu apa pun:

- `skills/explainer-video/`
- `skills/diagram-animation/`
- `skills/whiteboard-animation/`
- `skills/isometric-animation/`
- `skills/wrapped-video/`
- `skills/repo-launch-video/`

Lisensi: **MIT**, Copyright (c) 2026 iart.ai. Teks lisensi lengkap ada di berkas
`LICENSE` di tiap folder skill; asal-usulnya dicatat di `SOURCE.md` tiap folder.

## Adaptasi konsep 喂鱼 (sakuraoxo) (CC BY-NC-SA 4.0)

`skills/vibevideo-weiyu/` serta `styles/REF-06-*.md` dan `styles/REF-07-*.md`
adalah **adaptasi konsep** dari repo **sakuraoxo-clio/weiyu-vibevideo-skills**
karya **喂鱼 (sakuraoxo)** — https://github.com/sakuraoxo-clio/weiyu-vibevideo-skills —
yang dirilis **CC BY-NC-SA 4.0** (gratis personal, dilarang komersial, wajib
atribusi, share-alike).

Yang diambil hanya konsep dan aturan desainnya, ditulis ulang dengan kata-kata
sendiri dan diimplementasikan dengan pipeline sendiri (HyperFrames). Tidak ada
file, template, font, SFX, skrip, atau aset dari repo tersebut di repo ini.
Thumbnail di `styles/thumbs/` adalah pratinjau skematik buatan sendiri
(berlabel SKEMA), bukan frame dari video aslinya.

Konsekuensi: bagian adaptasi ini tidak untuk dijual sebagai template/produk,
dan atribusi ke 喂鱼 (sakuraoxo) + tautan repo sumbernya dipertahankan.

## Karya sendiri

- `skills/video-pembelajaran/` — ditulis untuk Wildan (Catatan Belajar Hasyim).
- `styles/REF-01` s.d. `REF-05` — panduan gaya yang ditulis dari pengamatan
  video referensi pilihan Wildan. Video referensi aslinya adalah karya pihak
  lain dan **tidak disertakan** di repo ini.
- `README.md` dan `docs/` — dokumentasi sendiri.

## Dependensi eksternal (tidak disertakan)

- **HyperFrames** (heygen-com/hyperframes, Apache 2.0) — mesin render.
- **ffmpeg**, **faster-whisper** — perkakas pipeline.
