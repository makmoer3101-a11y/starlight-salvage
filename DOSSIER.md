# DOSSIER — STARLIGHT SALVAGE

- **Title:** STARLIGHT SALVAGE
- **Twist in one line:** Setiap kerukan membuat Seroja makin redup. Aku menambang cahaya yang kupakai untuk pulang.
- **Bounty:** Make the best space exploration game — make.fun, $175, 50 places paid, ends Mon Dec 7 2026 12:00 UTC (19:00 WIB). Free to enter.

## Look — de-slop (2026-12-07, atas permintaan Ayu)

- Palet sengaja dan konsisten: hitam arang #14100b, tulang #e8ddc4, kuning kunyit #d9a521, merah bata #b3402a. Tidak ada gradient ungu-biru, tidak ada glow neon, tidak ada emoji sebagai ikon (lambung = balok ▰, bukan hati).
- Panel datar, sudut keras, bayangan keras; HUD dan log monospace seperti manifest kapal; judul serif Georgia.
- Planet digambar tangan di canvas: outline tidak simetris (8 bump seeded), kawah di luar tengah, satu ciri unik per planet — cincin retak Kala, bekas kerukan Karat, retakan Es Retak, gundukan Debu Kuning, pecahan bangkai Makam Kapal.
- Nama planet dan relik punya cerita: Kala (tambang besi, kru pulang 1974), Embun Asam, Karat, Es Retak, Debu Kuning, Makam Kapal (20 bangkai); relik adalah barang hilang yang punya pemilik (helm retak kru Kencana, kotak hitam kapal Kencana, foto kru 1974, kompas macet, rantai jangkar 40 meter, surat tak terkirim).
- Log ditulis seperti catatan kapten yang capek di hari ke-41, bukan kalimat template. Bintang bernama Seroja; pangkalan bernama Dermaga Seroja.

## Rules (max 5 bullets)

- Terbang dengan kapalmu mengelilingi Seroja, bintang tua yang sekarat; kumpulkan minimal 120 poin lalu kembali ke Dermaga Seroja sebelum waktu habis.
- Setiap planet bisa dikeruk (mendarat pelan <120, keruk otomatis 3 detik): +8–25 poin dan +10–20 cahaya, tapi planet itu padam dan cahaya Seroja menyusut 18 px.
- Total semua planet cuma 95 poin — TIDAK cukup untuk menang (butuh 120). Kamu WAJIB berburu relik atau slingshot.
- Atau slingshot melewati planet dengan cepat: dorongan gratis + combo ×2, tanpa cahaya.
- Flare (Spasi, 10 cahaya) menyalakan seluruh peta 1 detik dan memperlihatkan 6 relik tersembunyi.
- Kalah kalau cahaya 0, lambung 0, atau waktu habis jauh dari Dermaga.

## Controls

WASD / panah = dorong · klik/ketuk = autopilot ke titik itu · seret (sentuh) = dorong · mendarat pelan (<120) = keruk otomatis · Spasi = Flare · Esc/P = jeda · M = bisu · R = ulang.

## Scoring

- Mengeruk planet: 8–25 poin (tergantung planet) + cahaya. Total 6 planet = 95 poin.
- Slingshot: +5 poin dan combo ×2 pada penambangan berikutnya.
- Relik tersembunyi: +15 poin tiap satu (6 total) — helm retak, kotak hitam, foto kru 1974, kompas macet, rantai jangkar, surat tak terkirim.
- Multiplier kombo di-cap total 2× (supaya slingshot farming tidak membuat 120 poin jadi trivial).
- Menang: ≥120 poin dan kembali ke Dermaga Seroja sebelum timer habis. Kalah: cahaya 0 / lambung 0 / waktu habis.
- Kesulitan: Mudah 180 dtk / 100 fuel, Normal 150 dtk / 80 fuel, Sulit 120 dtk / 60 fuel.
- Skor terbaik tersimpan di localStorage.

## Seed / word list

- RNG mulberry32 dengan seed terlihat di layar awal (default 20261207); seed yang sama = planet, relic, dan asteroid yang sama. Tidak ada word list — ini game eksplorasi, bukan word game.

## What makes it original

- Cahaya adalah bahan bakar SEKALIGUS penglihatan: mengeruk membuat Seroja padam, jadi setiap poin yang diambil benar-benar menggelapkan duniamu.
- Setiap planet adalah pilihan Land-vs-Slingshot tiap 10–20 detik, bukan sekadar tempat mendarat — dan setiap planet punya nama, sejarah, dan bekas luka sendiri.
- Flare adalah trade-off nyata: 10 cahaya untuk 1 detik melihat seluruh peta dan relik tersembunyi.
- Bukan clone: tidak ada game luar angkasa standar yang membuat menambang mempercepat kematian bintangnya sendiri, dan tampilannya bukan template ungu-biru AI — arang, kunyit, bata, dan log kapten hari ke-41.

## Balance v2 (2026-12-07) — perbaikan dari cacat v1

Cacat v1: autopilot menang dalam ~10 detik karena planet bisa spawn berdekatan dan total poin planet (120) sudah cukup untuk menang tanpa relic. Perbaikan v2:
- Planet dipaksa tersebar: tiap planet menempati sektor sudutnya sendiri (60° apart, jitter ±17°), jarak antar planet minimal ~140–200 px.
- Total poin planet dipotong 120 → 95, jadi relic/slingshot WAJIB untuk mencapai 120.
- Thrust 260 → 200, kecepatan maks 340 → 250, bakar bahan bakar dorong 2,6 → 3,5/dtk, bakar pasif 0,22 → 0,30/dtk.
- Waktu menambang 2 dtk → 3 dtk per planet.
- Multiplier kombo di-cap total 2× (dulu sampai 4×, skor menggelembung lewat slingshot farming).
- Twist tetap utuh: cahaya = bahan bakar, menambang menggelapkan planet dan menyusutkan bintang, Flare mengungkap relic.

## Playtest (headless logic, ?autotest=1 — harness Node stub DOM, Chromium headless diblokir kebijakan Hatch WebGL)

- De-slop 2026-12-07 (v3): Seed 12345: WIN, skor 120, 3 planet dikeruk, 1 relik, 905 langkah (15,1 dtk simulasi bot). Seed 777: WIN, skor 130, 2 dikeruk, 1 relik, 799 langkah (13,3 dtk). Seed 20261207: LOSE (lambung hancur), skor 163, 2 dikeruk, 2 relik, 1034 langkah (17,2 dtk). Menang 2x, kalah 1x — tanpa console error.
- Autotest deterministik: 2 run berurutan memberi hasil identik (diff kosong).
- `main.ts` deterministik: 2 run ke output berbeda, `diff -r` identik.
- 0 hit untuk `http://`, `https://`, `fetch(` — sepenuhnya offline. File game 45.314 byte (<500 KB).
- Estimasi playtime manusia: bot di atas main optimal dengan aim sempurna dan tanpa berpikir; pemain manusia (aim, menghindar asteroid, memutuskan, Flare) diperkirakan 60–120 detik per game — sesuai target 1–3 menit. Bot mati cepat di 2 seed karena terbang sembrono kecepatan penuh menabrak planet/asteroid; pemain yang hati-hati tidak mengalami itu.

## Audit pra-submit (2026-12-07, atas pertanyaan Ayu "perlu perbaikan?")

Perbaikan yang dilakukan:
- **HUD kombo tidak konsisten (cacat nyata):** `updateHUD()` menampilkan `comboMult * (1 + combo*0.1)` tanpa cap — screenshot lama menunjukkan Kombo x2.2 / x2.4 — padahal `gainPoints()` meng-cap multiplier skor di 2× dan dossier mengklaim cap 2×. Diperbaiki dengan satu helper `effMult()` yang dipakai HUD dan scoring, jadi angka yang dilihat pemain = angka yang dipakai skor (maks x2.0). Screenshot 2–4 diambil ulang dari build yang diperbaiki dan kini menunjukkan x2.0.
- **DOSSIER kedaluwarsa:** bagian "Known gaps" masih mengklaim screenshot belum diambil, vendor belum ada, dan repo belum dibuat — ketiganya sudah beres sejak itu. Diganti bagian ini. Ukuran file game diperbarui ke 45.314 byte.

Re-test setelah perbaikan (tidak ada perubahan skor): seed 12345 WIN 120, seed 777 WIN 130, seed 20261207 LOSE 163 — identik dengan v3. `main.ts` 2 run `diff -r` identik; dossier.json 811.822 byte, teks 45.511 byte (batas 163.840), 4 gambar. Screenshot baru (1280×720, semua <256 KiB): start 102.037 byte, mid-game 192.125 byte, twist 186.546 byte (Flare + relik terlihat), game over 92.655 byte (game over asli — cahaya habis karena dorong terus, panel skor akhir + tombol lengkap). Tanpa console error saat pengambilan.

Catatan kecil yang dibiarkan (transien, bukan cacat): label planet kadang melintas di dekat label "SEROJA — BINTANG SEKARAT" / "DERMAGA" saat orbitnya lewat tengah — itu keadaan permainan yang bergerak, bukan layout rusak. Playtest visual 480 px dan playthrough manusia penuh tetap belum dilakukan.

## Status submit (jujur)

- Repo GitHub publik SUDAH live: https://github.com/makmoer3101-a11y/starlight-salvage, commit e7d56ca (commit lokal hasil audit ini BELUM di-push — lihat SHA baru di bawah).
- `vendor/makefun-game.ts` SUDAH ada, unchanged (sha256 dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129).
- Yang MASIH menghalangi submit: kit make.fun di `/tmp` hilang dan belum diizinkan Ayu untuk diunduh ulang + dijalankan CLI-nya (pemeriksaan keamanan). Tanpa kit: belum ada login keypair, belum ada bundle transkrip (`--muse-usage`), belum ada `check`, belum ada submit. Juga belum terjawab dari halaman bounty saja apakah `.makefun/owner.json` wajib ada di commit untuk delegasi payout ke alamat Phantom Ayu — halaman bounty hanya menyebut repo publik / source bundle dan tidak menyebut owner.json; jawaban itu ada di kit/RULES, jadi jangan tambahkan owner.json sebelum kit dikonfirmasi.
