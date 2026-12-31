⚔️ JURUS — Duel Padepokan 5×5

JURUS adalah game strategi abstrak berbasis grid 5×5 bertema Padepokan Silat Nusantara yang terinspirasi dari Onitama. Dibangun dalam format single-file HTML5 Canvas yang ringan, responsif untuk layar HP maupun komputer, serta mendukung aset sprite sheet eksternal berlatar transparan.

Dua aliran pendekar—Tirta (Biru) dan Api (Merah)—bertarung memperebutkan supremasi dengan menggunakan 5 kartu jurus yang terus berputar di antara kedua pemain.

✨ Fitur Utama

16 Kartu Jurus Nusantara: Mengadaptasi pola gerak klasik yang seimbang (Harimau, Naga, Garuda, Hanoman, Kancil, Kobra, dll.) dengan diagram mini 5×5 yang tajam dan otomatis menyesuaikan arah hadap pemain.

Mode Lawan AI (3 Tingkat Kesulitan):

Mudah: Langkah acak taktis.

Sedang: Evaluasi posisi & ancaman dasar.

Sulit: Algoritma Minimax dengan Alpha-Beta Pruning yang memperhitungkan rotasi kartu.

Mode 2 Pemain (Pass-and-Play): Main berdua di satu HP atau PC, dilengkapi fitur Putar Kartu Lawan 180° agar nyaman dimainkan saling berhadapan di meja.

Dukungan Sprite Sheet & Offscreen Canvas: Memotong otomatis ubin papan, efek tebasan/benturan (VFX), dan segel giliran langsung dari sprite sheet PNG, lengkap dengan fallback grafis vektor jika aset belum tersedia.

Web Audio API (SFX): Efek suara sintetis ringan tanpa file audio eksternal.

🎯 Cara Bermain

Setiap pemain mengendalikan 1 Guru Besar (Master) dan 4 Murid. Di setiap giliran, pilih 1 dari 2 kartu jurus di tangan untuk menggerakkan salah satu bidak. Setelah dipakai, kartu tersebut berpindah ke slot tengah (cadangan) dan kamu mengambil kartu tengah sebelumnya.

Ada 2 Syarat Menang:

Jalan Batu: Menumbangkan Guru Besar (Master) milik lawan.

Jalan Sungai: Memindahkan Guru Besarmu sendiri masuk ke petak Kuil/Padepokan awal milik lawan.

📁 Struktur Folder

jurus-game/
├── index.html
└── assets/
    ├── logo_jurus.png
    ├── p1_master.png
    ├── p1_student.png
    ├── p2_master.png
    ├── p2_student.png
    ├── tiles_sheet.png      # Sprite sheet 2x2 (ubin & kuil)
    ├── vfx_sheet.png        # Sprite sheet 2x2 (efek tebasan & benturan)
    └── stamps_sheet.png     # Sprite sheet 2x1 (segel Tirta & Api)

🚀 Cara Menjalankan

Clone atau unduh repositori ini.

Pastikan file index.html berdampingan dengan folder assets/.

Buka index.html langsung di browser modern (Chrome, Safari, Firefox, Edge), atau aktifkan GitHub Pages pada pengaturan repositori untuk memainkannya secara online.

🛠️ Teknologi yang Digunakan

HTML5 Canvas 2D (Animasi idle, lunge, VFX, & pemotongan sprite sheet)

Tailwind CSS (Tata letak responsif Portrait & Landscape)

Vanilla JavaScript (Logika game & AI Minimax)

Web Audio API (Efek suara prosedural)
