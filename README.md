# Animasi Cerita by Aditpedia

Skill agent untuk memproduksi video animasi cerita atau *explainer* vertikal 3D (9:16, 1080×1920, 30 fps, ±45–60 detik) dengan gaya formula **angka besar + pertanyaan mustahil + penjelasan bertahap**. Dibangun dengan model 3D Sculta (CPU), narasi TTS gaya ngobrol yang tidak kaku, subtitle putih beraksen kuning seperlunya, warna hidup, serta 11 efek visual realistis.

Contoh yang sudah terbukti: *"KRL 12 gerbong hampir 400 ton, kenapa relnya nggak amblas?"*

## Fitur utama

- **Output vertikal 9:16 siap tayang** — 1080×1920, 30 fps, durasi sekitar 45–60 detik.
- **Formula cerita teruji** — *[benda terkenal Indonesia] + [angka besar] + [pertanyaan mustahil]* → zoom detail mengejutkan → hitungan bertahap → mekanisme/diagram → perbandingan sehari-hari → penutup pertanyaan komentar (*"Tim X atau tim Y?"*). Ide selalu orisinal dan angka terverifikasi.
- **Alur pembagian kerja rapi** — tahap ide/naskah, pembuatan model & render, hingga pemeriksaan kualitas gambar diam sebelum render penuh agar tidak mengulang pekerjaan dua kali.
- **Narasi TTS gaya ngobrol** — kalimat pendek, jeda napas alami, dan kata seru secukupnya. Dibuat per segmen adegan dengan Google Gemini TTS (suara `Kore`, ceria). Contoh narasi *hook* dicek dulu sebelum rekaman penuh.
- **Visual 3D detail & warna hidup** — dimodelkan dengan Sculta (CPU) dengan detail kendaraan/benda utama, lingkungan kaya elemen, saturasi sehat, gerakan kamera & subjek yang hidup (bukan sekadar berputar di tempat), serta diagram mekanisme bila diperlukan.
- **11 efek realistis wajib** (diterapkan sesuai kebutuhan adegan dan dicek di gambar diam sebelum render penuh):
  1. *Procedural Noise* — tekstur permukaan kasar (batu, kayu, tanah, beton, karat).
  2. *Bump Mapping* — relief dan nat terasa dalam.
  3. *Roughness Map* — variasi kilap basah/kering per material.
  4. *Ambient Occlusion* — gelapkan celah dan kolong agar subjek menapak.
  5. *Directional Shadow* — bayangan jatuh searah sumber cahaya utama.
  6. *Subsurface Scattering* — cahaya menembus bahan tipis/translusen.
  7. *Planar Reflection* — pantulan pada permukaan datar mengkilap/basah.
  8. *Fresnel Rim* — *rim light* di tepi siluet subjek.
  9. *Distance Fog* — kabut tipis di kejauhan untuk kedalaman.
  10. *Emissive Bloom* — *glow* pada lampu atau sumber cahaya.
  11. *ACES Tone Mapping* — rentang terang-gelap filmic yang menyatu.
- **Teks, subtitle & watermark** — judul *hook* besar putih ber-outline gelap, subtitle kata-per-kata putih (kuning hanya sesekali untuk kata kunci/angka penting), tidak menutupi subjek, plus watermark kecil semi-transparan `adeathbiasaaja` di pojok kanan.
- **Sound effect opsional** — selingan pendek seperlunya (misalnya dari MyInstants Indonesia), dengan catatan kehati-hatian hak cipta untuk monetisasi.
- **Render hemat sumber daya** — direkomendasikan lewat GPU Google Colab dengan *fallback* render lokal per segmen agar segmen bermasalah cukup diulang satuan.

## Cara pakai

### Instal sebagai skill agent

Salin folder repo ini ke direktori skills agent yang dipakai. Contoh untuk Gemini CLI / Antigravity:

```bash
mkdir -p ~/.gemini/skills
cp -r animasi-cerita-byaditpedia ~/.gemini/skills/
```

Setelah terpasang, minta agent membuat video animasi cerita/explainer, misalnya:

```text
"Buatin animasi cerita/explainer kayak video KRL 400 ton, tentang [topik]."
"Bikin video explainer vertikal 3D angka besar soal [benda terkenal di Indonesia]."
```

### Prasyarat lingkungan

- **Sculta** (engine 3D pure-Rust berbasis CPU) untuk membuat model detail dan gambar diam awal.
- **Python 3** dan skrip **Google Gemini TTS** (`gemini_tts.py`, suara `Kore`) dengan kredensial API sendiri (tidak disertakan dalam repo ini).
- **Google Colab (GPU)** atau mesin lokal dengan WebGL/SwiftShader untuk render frame 3D/WebGL per segmen.
- **ffmpeg / ffprobe** untuk menggabungkan audio/video dan memverifikasi hasil akhir.

## Alur kerja singkat

1. **Ide & naskah segmen** — susun formula cerita dan setujui naskah.
2. **Contoh narasi hook** — buat dan setujui contoh suara hook, lalu rekam narasi penuh per segmen.
3. **Model 3D Sculta + gambar diam** — bangun model detail, render *still* (utuh & *close-up*), dan periksa kualitas termasuk 11 efek realistis yang relevan.
4. **Render penuh per segmen** — timing mengikuti durasi masing-masing file audio segmen.
5. **Verifikasi akhir** — cek dengan `ffprobe`, inspeksi frame hook/tengah/akhir, suara penuh, sinkronisasi subtitle, efek realistis, dan watermark.
6. **Revisi terarah** — perbaiki model/visual lebih dulu bila perlu, lalu render ulang hanya segmen yang terdampak.

## Struktur folder repo

```text
animasi-cerita-byaditpedia/
├── README.md
└── SKILL.md
```

## Kredit

By **Aditpedia** (serve-aditpedia).
