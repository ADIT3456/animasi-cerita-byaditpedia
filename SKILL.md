---
name: animasi-cerita-byaditpedia
description: Bikin video animasi cerita/explainer vertikal 3D gaya formula angka besar + pertanyaan mustahil + penjelasan bertahap (model Sculta CPU, gerakan hidup, narasi TTS gaya ngobrol tidak kaku, subtitle putih aksen kuning seperlunya, warna hidup, detail tinggi). Pakai saat Adit minta animasi cerita/explainer seperti video KRL 400 ton.
---

# Animasi Cerita by Aditpedia

Video explainer vertikal 1080x1920 30fps, ±45-60 detik. Contoh terbukti: "KRL 12 gerbong hampir 400 ton, kenapa relnya nggak amblas?" (~/workspace/krl-explainer/).

## Pembagian kerja (wajib)
- Muse = otak: ide, naskah, brief, verifikasi akhir, laporan. agy = pekerja utama (model + render). **opencode = tukang cek** (perintah Adit 2026-12-24): memeriksa hasil agy terhadap brief (detail model, frame, subtitle, suara) dan melaporkan lolos/kurang per poin, supaya opencode ikut kerja. Adit tidak perlu cek tahap antara; Muse yang putuskan lanjut/revisi dari laporan opencode + cek sendiri.
- **Model Sculta dibenerin dulu, baru render video** (perintah Adit 2026-12-24, biar tidak kerja dua kali): model detail -> render gambar diam -> opencode cek + Muse verifikasi -> baru render video sekali jalan.
- Contoh narasi TTS dikirim dulu ke Adit sebelum render full.

## Formula cerita
[benda terkenal Indonesia] + [angka besar] + [pertanyaan mustahil] -> zoom detail mengejutkan -> hitungan bertahap -> mekanisme/diagram -> perbandingan sehari-hari -> penutup pertanyaan komentar ("Tim X atau tim Y?"). Ide harus orisinal, jangan meniru isi video contoh orang; yang ditiru hanya formulanya. Angka harus masuk akal/terverifikasi.

## Naskah & narasi
- Gaya ngobrol, TIDAK kaku: kalimat pendek, jeda napas alami, kata seru secukupnya ("nah", "ternyata", "tunggu dulu"). Bukan gaya buku.
- TTS Gemini suara Kore (ceria) via ~/workspace/custom-connectors/custom.gemini/bin/gemini_tts.py, per segmen adegan. Tanda baca diatur buat intonasi. Tanpa jeda kosong berarti antar segmen.
- Kirim contoh narasi hook ke Adit, tunggu setuju, baru rekam full.
- Sound selingan/efek lucu bila perlu ambil dari MyInstants Indonesia: https://www.myinstants.com/en/index/id/ (pilihan Adit 2026-12-24). Hati-hati hak cipta untuk monetisasi Facebook: pakai seperlunya, pendek, dan jangan jadikan musik utama.

## Visual (detail tinggi, warna hidup)
- Model 3D Sculta (CPU, tanpa GPU): detail wajib — kendaraan/benda utama (jendela berbingkai, pintu, panel, bagian mekanis), lingkungan (batu-batu individual bervariasi, rel/benda pendukung berprofil realistis, tiang + kabel, langit gradasi biru hidup + awan lembut, pohon/daun hijau berlapis).
- Warna hidup: saturasi sehat, kontras tegas, tidak norak/lebai. Efek kalem: tanpa flash/shake/zoom keras.
- Gerakan HIDUP: kamera bergerak (melintas, menyusuri, zoom ke detail), subjek bergerak, parallax lingkungan. Bukan model berputar di tempat.
- Diagram mekanisme bila perlu (potongan melintang, panah beban, label bertahap sinkron narasi).

### 11 efek realistis (wajib, perintah Adit 2026-12-28: "Pasang ini agar animasi mu ga jelek ... jadi realistis")
Setiap adegan/model wajib memakai 11 efek ini sejauh bahan/adegannya memang ada (jangan memaksa genangan/lampu/daun masuk adegan yang tidak membutuhkannya, tapi jangan juga menghilangkan efek yang relevan). opencode mengecek 11 poin ini di gambar diam sebelum render full; yang relevan tapi belum ada = revisi model/material dulu, bukan render ulang belakangan.

1. **Procedural Noise** — kasih noise di batu & kayu (dan permukaan kasar lain: tanah, beton, karat) supaya punya tekstur, tidak polos seperti plastik.
2. **Bump Mapping** — timbulkan nat & permukaan (nat ubin/batu, panel, alur ban/rel) supaya nat dan reliefnya terasa dalam.
3. **Roughness Map** — sebagian basah, sebagian kering: variasi kilap permukaan mengikuti bahan/kondisi, bukan satu kilap rata untuk semua.
4. **Ambient Occlusion** — gelapkan celah & kolong (bawah kendaraan/benda, sela roda, sudut bangunan) supaya subjek nempel ke tanah, tidak terlihat mengambang.
5. **Directional Shadow** — cahaya utama searah matahari (mis. matahari sore dari belakang/samping) dengan bayangan jatuh yang konsisten arahnya di semua objek.
6. **Subsurface Scattering** — cahaya menembus bahan tipis/translusen (daun, awan tipis, plastik/kaca buram) supaya tembus cahaya, tidak gelap mati.
7. **Planar Reflection** — permukaan mengkilap datar memantulkan subjek (genangan air, lantai basah, bodi kendaraan) sampai pantulannya terbaca; contoh Adit: genangan memantulkan motor, Vespanya jadi dua.
8. **Fresnel Rim** — tepi bodi/benda menangkap cahaya (rim light di siluet) supaya tepinya menyala dan subjek lepas dari latar.
9. **Distance Fog** — kabut tipis di kejauhan: yang jauh makin samar/pudar, yang dekat tetap tegas, supaya kedalaman adegan terasa.
10. **Emissive Bloom** — lampu/sumber cahaya dinyalakan dengan glow (lampu kendaraan, lampu jalan, jendela menyala) supaya lampunya nyala beneran, bukan sekadar titik kuning.
11. **ACES Tone Mapping** — tone mapping filmic ACES di hasil akhir supaya terang-gelapnya menyatu, highlight tidak pecah putih dan bayangan tidak hitam pekat.

Catatan performa: render CPU/Colab bisa berat; pakai resolusi noise/bump/reflection secukupnya dan bake bila perlu, tapi efek yang relevan tidak boleh hilang diam-diam demi kecepatan — kalau terpaksa dikurangi, catat di laporan render.

## Teks
- Teks besar hook putih tebal outline gelap ("400 TON" -> pertanyaan).
- Subtitle kata-per-kata PUTIH sebagai default; kuning HANYA kata kunci/angka penting sesekali, tidak kuning terus (perintah Adit 2026-12-24).
- Subtitle tidak menutupi subjek.
- **Watermark wajib di setiap video** (perintah Adit 2026-12-24): teks "adeathbiasaaja" di pojok kanan video, kecil, semi-transparan, terbaca tapi tidak mengganggu subjek/subtitle.

## Urutan produksi
1. Ide + naskah segmen -> Adit setuju.
2. Contoh narasi hook -> Adit setuju -> rekam narasi full per segmen.
3. Model Sculta detail -> gambar diam (utuh + close-up) -> Adit nilai.
4. Brief render full ke agy (adegan per segmen narasi, timing dari durasi wav).
5. Verifikasi Muse: ffprobe, frame hook/tengah/akhir, suara penuh, subtitle sinkron, dan 11 efek realistis yang relevan benar-benar terlihat di frame. Kirim video ke Adit, tanya kurangnya di mana.
6. Revisi: daftar detail dari Adit -> perbaiki model dulu bila soal visual -> render ulang segmen terdampak saja.

## Jebakan
- Render pakai Google Colab (perintah Adit 2026-12-24, biar tidak makan kuota Muse): GPU Colab untuk render frame 3D/WebGL, hasil diunduh balik. Colab sudah dibuka Adit dan boleh dipakai tanpa izin lagi. Bila Colab gagal/antre, fallback render lokal dan laporkan.
- Render segmen 3D bisa lambat (SwiftShader ±0,5 fps): beri timeout panjang, render per segmen terpisah supaya yang rusak cukup diulang satu segmen.
- Sculta binary global bisa hilang setelah VM restart: pakai runner repo ~/workspace/sculta-src/ bila perlu.
- Jangan upload ke mana pun tanpa perintah Adit. Akun TikTok @animationkomik istirahat sampai Adit putuskan strategi.
