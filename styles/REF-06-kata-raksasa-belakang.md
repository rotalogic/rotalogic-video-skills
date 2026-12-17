# Referensi 06 — "Kata Raksasa di Belakang" (人后大字, ditambahkan 15 Des 2026)

Sumber konsep: repo `sakuraoxo-clio/weiyu-vibevideo-skills` karya 喂鱼 (sakuraoxo),
CC BY-NC-SA 4.0 (personal, non-komersial, wajib atribusi). Tidak ada file video
referensi milik kita untuk gaya ini; thumbnail di database adalah **pratinjau skematik
buatan asisten**, bukan frame dari video aslinya. Implementasi memakai pipeline kita
(HyperFrames), bukan template/font/SFX repo tersebut. Skill: `vibevideo-weiyu`.

## Format & suasana
- Vertikal 9:16 (720×1280), video satu orang ngomong (live/wawancara/monolog).
- Orang di separuh bawah frame; separuh atas adalah panggung visualnya.
- Rasa: editorial tegas, hitam-putih, satu aksen kuning hemat.

## Ciri utama — kata raksasa di belakang orang
- Frasa penilaian kunci tampil sebagai **teks raksasa di belakang tubuh orang**:
  lapisan teks di atas latar, lapisan orang (hasil matting transparan) di atasnya,
  jadi kepala/bahu menutupi sebagian huruf (maks ±18% tertutup).
- Lapisan orang hanya ditumpuk selama segmen kata raksasa; di luar itu video utuh biasa.
- Zona atas kepala: kartu gambar asli / B-roll / motif gerak. Label nomor urut kecil
  + kata sesedikit mungkin — vertikal tidak boleh kebanyakan teks.
- Judul pembuka besar (±150px) di area atas.
- Gradasi hitam bawah selalu di atas lapisan orang.

## Tipografi & warna
- **Kuning hanya untuk nomor urut.** Kapsul, angka, rute, status terpilih: hitam-putih
  (terpilih = latar putih + garis tebal / diperbesar).
- Tanpa latar kapsul membulat; font serif display; nomor urut kecil kuning di atas teks.
- Negasi tanpa coret merah: memudar, jadi abu-abu, tenggelam, atau stempel.
- Subtitle dwibahasa: utama besar, Inggris kecil (±32px) di bawah, tanpa tanda baca.
- Teks cover ≤4 kata.

## Prinsip isi
- Suara-gambar saling melengkapi: yang diucapkan itu yang ditampilkan; jangan ulang
  kata terdengar jadi kapsul. Elemen muncul saat diucapkan.
- Jangan jadi PPT: tanpa kotak daftar/alur/tabel/lencana.
- BGM mengikuti titik balik emosi; suara 10–16 dB di atas musik.
- Pratinjau dulu; render setelah Wildan bilang ekspor.

## Aturan pakai
- Cocok untuk: monolog opini/bisnis, potongan live, wawancara satu narasumber yang
  argumennya kuat per frasa.
- Syarat: butuh **matting orang yang bersih** (repo aslinya memakai macOS Vision).
  Jalur Linux kita **teruji 17 Des 2026**: rembg `u2net_human_seg`
  (`~/workspace/matting-libs`, model di `~/workspace/matting-test/models`) memotong
  orang bersih pada frame asli Wildan — demo `~/workspace/matting-test/demo-ref06.jpg`.
  Biaya ±9 dtk/frame CPU: matting hanya segmen kata raksasa. Kalau pada video tertentu
  hasilnya buruk, tawarkan varian kata raksasa tanpa lapisan orang dan sebutkan bedanya.
- Bedakan: REF-03 = kata neon raksasa di belakang subjek juga, tetapi manifesto
  7 detik satu kalimat + scene swap; REF-06 = format panjang argumen per segmen dengan
  kartu gambar di atas kepala + subtitle dwibahasa.
- Atribusi konsep ke 喂鱼 (sakuraoxo) bila hasil dipublikasikan; jangan jual gaya ini
  sebagai template produk.
