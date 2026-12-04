# IndoGhost

[![Video demo IndoGhost di YouTube](docs/screenshots/video-thumbnail.jpg)](https://youtu.be/FIpKsbxWdmo)

**[▶ Tonton video demo (1:58)](https://youtu.be/FIpKsbxWdmo)** · **[Mainkan di browser](https://indoghost.vercel.app)** · Dibuat dengan Kiro untuk Kiroween 2026, kategori Costume Contest.

Jalani tujuh malam sebagai penjaga ronda di Desa Kalisepi. Jelajahi gerbang, gang koin, serambi tegel, dan pendopo melalui cerita berbasis scroll. Pilih **Mulai ronda** untuk kampanye. Tiga mode latihan dapat dimainkan tanpa mengubah jurnal.

## Tangkapan layar

Diambil dari [indoghost.vercel.app](https://indoghost.vercel.app) pada 1280×720 dan layar ponsel 390×844.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/01-opening.webp" alt="Gerbang pembuka dengan judul INDOGHOST dan penghitung pemuatan 100%"><br><sub>Gerbang pembuka</sub></td>
    <td width="50%"><img src="docs/screenshots/02-village-gate.webp" alt="Bab 1, gerbang desa: joglo Kalisepi dengan lampion menyala"><br><sub>Bab 1 · Gerbang desa</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/03-coin-alley.webp" alt="Bab 2, gang koin: tuyul berlari di kabut merah"><br><sub>Bab 2 · Gang koin</sub></td>
    <td><img src="docs/screenshots/04-tiled-veranda.webp" alt="Bab 3, serambi tegel: jejak kaki basah di lantai tegel"><br><sub>Bab 3 · Serambi tegel</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/05-old-pavilion.webp" alt="Bab 4, pendopo tua: kuntilanak di serambi bawah bulan"><br><sub>Bab 4 · Pendopo tua</sub></td>
    <td><img src="docs/screenshots/06-intensity.webp" alt="Dialog pilihan intensitas horor dengan tiga kartu"><br><sub>Pilih intensitas horor</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/07-chase.webp" alt="Tuyul Chase: peta desa dari atas dengan koin dan tuyul"><br><sub>Tuyul Chase</sub></td>
    <td><img src="docs/screenshots/08-night-complete.webp" alt="Layar Night complete: 5 koin kembali, 2 nyala lampion"><br><sub>Malam pertama selesai</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/09-sweeper.webp" alt="Tuyul Sweeper: papan tegel dengan angka dan petunjuk Mbah Ronda"><br><sub>Tuyul Sweeper</sub></td>
    <td><img src="docs/screenshots/10-escape.webp" alt="Lolos dari Kuntilanak: denah rumah dengan sembilan ruangan"><br><sub>Lolos dari Kuntilanak</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/11-bestiary.webp" alt="Bestiari Kalisepi: kartu Tuyul, Kuntilanak dan Ronda"><br><sub>Bestiari Kalisepi</sub></td>
    <td align="center"><img src="docs/screenshots/12-mobile.webp" alt="Tampilan ponsel: halaman gerbang desa" width="220"><br><sub>Tampilan ponsel</sub></td>
  </tr>
</table>

## Video demo

**[IndoGhost – Indonesian Folk-Horror Night Watch in Your Browser | Kiroween 2026](https://youtu.be/FIpKsbxWdmo)**

IndoGhost is a browser game set in Desa Kalisepi, a fictional village in Java. Tonight the village watch lantern passes into your hands: scroll through a haunted village, then survive seven nights against the tuyul, the kuntilanak and other ghosts from Indonesian folklore.

Built with Kiro for the Kiroween 2026 hackathon (Costume Contest category).

| Time | Chapter |
| --- | --- |
| [0:00](https://youtu.be/FIpKsbxWdmo?t=0) | Opening gate |
| [0:08](https://youtu.be/FIpKsbxWdmo?t=8) | Scroll-driven village story |
| [0:34](https://youtu.be/FIpKsbxWdmo?t=34) | Night 1: Tuyul Chase |
| [0:55](https://youtu.be/FIpKsbxWdmo?t=55) | Tuyul Sweeper |
| [1:08](https://youtu.be/FIpKsbxWdmo?t=68) | Escape the Kuntilanak |
| [1:20](https://youtu.be/FIpKsbxWdmo?t=80) | Bestiary and bilingual UI |
| [1:31](https://youtu.be/FIpKsbxWdmo?t=91) | Built with Kiro: specs and steering |

**What's inside**

- A cinematic opening gate and a scroll-driven story through four locations, each with its own lighting, shader transition and scare moment
- A seven-night campaign across three game modes: Tuyul Chase (real-time chase), Tuyul Sweeper (deduction puzzle) and Escape the Kuntilanak (room-to-room stealth)
- Horror you can tune: three intensity levels, jump scares can be turned off, reduced motion respected
- Fully bilingual (English / Bahasa Indonesia), keyboard and touch controls everywhere
- All music and ambience synthesized live with Web Audio

**How it was built**

React 19, TypeScript, Vite, Phaser 3, Three.js / React Three Fiber, GSAP + ScrollTrigger, Lenis, Vitest + fast-check, Playwright. Developed spec-first with Kiro: two specs (requirements → design → tasks) and three always-on steering docs, all in the [`.kiro`](.kiro) folder.

The demo video has no audio. Play the game with headphones for the full atmosphere.

## Menjalankan game

Gunakan Node.js 22.12 atau lebih baru yang didukung Vite, lalu jalankan dari folder proyek.

```sh
npm ci
npm start
```

Buka [pratinjau lokal](http://127.0.0.1:4173/). Seluruh gambar, font, musik sintesis dan pustaka runtime tersedia dari aplikasi. Setelah dependensi dipasang, game bisa dijalankan di komputer tanpa internet. Untuk hosting statis, jalankan `npm run build` dan layani isi direktori `dist/` melalui HTTP(S).

Pada awal sesi tab, gerbang Kalisepi menampilkan kesiapan ilustrasi dan font. Aktifkan suara jika diinginkan, lalu pilih **ENTER THE VILLAGE**. Tombol **Lewati pembuka** dan tombol Esc tersedia sejak awal. Setelah masuk, memuat ulang halaman atau membuka jurnal membawa pemain langsung kembali ke desa. [Implementasi dan pengujian pembuka](docs/pembuka-sinematik.md)

## Membawa progres lama

Save v1 dibaca otomatis jika browser, profil, protokol, nama host dan port sama. Alamat `localhost` dan `127.0.0.1` memiliki penyimpanan masing-masing.

Jika dahulu bermain dengan klik ganda, buka kembali **index.html di lokasi berkas dan profil browser yang sama**, unduh jurnal lama, kemudian impor berkas JSON dari **Jurnal** di versi web. Pemindahan ini menggunakan unduhan lokal.

## Kontrol

| Mode | Cara bermain |
| --- | --- |
| Tuyul Chase | Bergerak dengan panah, WASD atau D-pad. Ambil seluruh koin, nyalakan lampion dengan Spasi, lalu capai gerbang. |
| Tuyul Sweeper | Pilih tegel dengan sentuhan atau panah. Enter memakai alat, F memasang kurungan dan H meminta petunjuk. |
| Lolos dari Kuntilanak | Sentuh ruangan terhubung atau gunakan panah/WASD. Dengarkan patroli, ambil kunci dan pemukul kentongan, lalu kembali ke serambi. |

Esc menjeda permainan. Preferensi gerak, intensitas horor, bahasa dan suara dapat diubah melalui pengaturan.

## Arsitektur dan verifikasi

React dan TypeScript mengelola antarmuka dan kampanye. Phaser menjalankan simulasi pengejaran. Solver dan patroli rumah memiliki modul aturan mandiri. GSAP, ScrollTrigger dan Lenis menyelaraskan narasi dengan gulir. React Three Fiber dan Three.js merender kamera, pencahayaan dan partikel. Aset sinematik memiliki fallback poster.

```sh
npm run lint
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

Pengujian browser menjalankan preview build produksi pada port 4185 dengan profil terpisah. Jika Chrome sudah terpasang, set variabel lingkungan `PW_CHANNEL=chrome` untuk menggunakannya. Di PowerShell gunakan `$env:PW_CHANNEL = 'chrome'`.

Baca [audit dan keputusan migrasi](docs/audit-migrasi.md), [desain Kiro](.kiro/specs/migrasi-sinematik/design.md), [daftar tugas Kiro](.kiro/specs/migrasi-sinematik/tasks.md), [hasil pengujian dan tangkapan layar](docs/pengujian-migrasi.md), serta [asal aset](public/assets/ASSET_LICENSES.md).
