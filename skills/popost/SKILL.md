---
name: popost
description: Referensi Popost (PopostAI/popost), remake postingan viral jadi konten sendiri. Pakai saat mengubah link video/carousel viral (TikTok, Instagram, YouTube, Threads, dll.) atau template viral menjadi proyek video/gambar yang bisa diedit dengan topik, produk, atau karakter sendiri.
---

# Popost (referensi library)

Sumber: https://github.com/PopostAI/popost (Apache-2.0 dengan syarat
tambahan Popost License dari CLIPCAT AI LTD: bebas untuk kerja organisasi
sendiri termasuk kerja berbayar/klien dan hasil konten sepenuhnya milik
pembuat, tetapi menawarkan Popost sebagai layanan hosted/SaaS ke pihak
lain atau menjualnya butuh lisensi komersial tertulis; nama/logo Popost
yang tampil ke user tidak boleh dihapus).
Syarat: Node.js ^20.19.0 atau >=22.12.0; produksi video juga butuh
FFmpeg dan Chrome/Chromium.

## Pola pemakaian

- Pola dasarnya "post to code": tempel link referensi dari 10+ platform
  (Instagram, TikTok, YouTube, X, Threads, LinkedIn, Reddit, Lemon8,
  Xiaohongshu, Douyin, WeChat, Weibo, Bilibili, Kuaishou) atau file
  lokal, beri brief isi sendiri (topik, produk, karakter, aset foto),
  agent menganalisis gaya/struktur/hook/rhythm referensi lalu membuat
  versi kita sebagai proyek yang tetap bisa diedit (teks, layer,
  timeline) di editor gambar/video Popost — bukan hasil sekali jadi
  yang harus di-generate ulang untuk revisi kecil.
- Tanpa referensi pun bisa mulai dari brief atau 200+ template konten
  viral. Format yang dicakup: motion graphics, explainer, video
  shoppable, promo produk, brand short, animasi, AI presenter, dan
  remake carousel/image post.
- Biaya: Popost-nya gratis jalan lokal, tetapi model gambar/video/TTS
  mengikuti layanan yang dipilih — model hosted Popost, API key sendiri,
  atau model bawaan agent host. Format motion/explainer bisa tanpa model
  video (biaya produksi $0); AI presenter butuh model video. Jangan
  pakai layanan berbayar/API key tanpa persetujuan user.
- Instalasi resmi README adalah `npm install -g popost && popost install`
  dan paketnya memperbarui diri otomatis di background. Di lingkungan
  ini jangan install global dan jangan jalankan script instalasinya
  tanpa persetujuan; bila suatu saat dipakai, install per proyek,
  periksa dulu isi paketnya, dan matikan auto-update
  (`POPOST_NO_AUTO_UPDATE=1`) supaya versi terkendali.
- Hak atas referensi tanggung jawab kita: remake format/struktur/hook,
  ganti isi dengan materi sendiri; jangan publikasikan salinan materi
  orang lain.

## Hubungan dengan skill lokal

- Pasangan hilir `rea-video`: bedah dulu cara video referensi dibuat,
  lalu remake terkontrol di sini; untuk remake cepat langsung dari link,
  popost saja cukup.
- Alternatif lokal tanpa layanan eksternal: bangun ulang formatnya
  dengan `hyperframes`/`remotion` + `caption-styles`, copy dengan
  `copywriting`, dan untuk iklan produk bandingkan dengan
  `ecommerce-video-ads`/`ai-ugc-ad-video`.
- Relevan untuk brand produk (promo produk mengikuti format viral) dan
  channel edukasi (explainer mengikuti struktur yang terbukti), dengan
  brand dan aset tetap terpisah.
- Beda dari tetangga remake: `scene-recast-video` mengganti cast adegan lewat model video, `varg-ad-library-remix` mengubah iklan kompetitor jadi angle baru, dan `ai-parody-video` membuat parodi adegan terkenal. Popost unik di pola "post to code" dari link/template menjadi proyek gambar/video yang tetap bisa diedit layer dan timeline-nya.
