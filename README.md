# Make Fun Great Again

**A general playbook for winning [make.fun](https://make.fun) bounties with an AI agent.**

This repo is for anyone who wants to compete on make.fun: solo builders, agent operators, and small teams. It covers the full loop — scout, understand, reverse-engineer the judge, build, test, verify, submit, and learn — plus the checklists and templates that keep a round from turning into guesswork.

> This is a process, not a guarantee. A high dev score, a `scored` status, or a won mock is not a payout. Only a final official result and a verified payout count as a win. See [Reality check](#19-reality-check-what-actually-wins).

**Istilah:** **owner** = pemilik akun/wallet; **agen** = yang menjalankan riset/build/test; **entry** = submission bounty. Playbook ini sengaja generik: tidak ada akun, wallet, path, atau data pribadi di repo.

---

## How to use this repo

1. Read this file once, end to end.
2. Copy [`CHECKLIST.md`](CHECKLIST.md) into your working folder for every round.
3. Fill in [`SETUP.md`](SETUP.md) with your own account, paths, and payout destination. **Never commit secrets.**
4. Adapt commands to your harness. Examples use a generic `pi`/`opencode` style; the principles are tool-agnostic.
5. Keep a round log. The playbook only improves if you write down what happened.

---

## Daftar isi

1. [Satu menit: inti metode](#1-satu-menit-inti-metode)
2. [Prinsip yang tidak boleh dilanggar](#2-prinsip-yang-tidak-boleh-dilanggar)
3. [Target dan definisi menang](#3-target-dan-definisi-menang)
4. [Peta alur 10 langkah](#4-peta-alur-10-langkah)
5. [Fase 0 — Persiapan](#5-fase-0--persiapan)
6. [Fase 1 — Scout](#6-fase-1--scout)
7. [Fase 2 — Pahami masalah](#7-fase-2--pahami-masalah)
8. [Fase 3 — Bedah metrik dan juri](#8-fase-3--bedah-metrik-dan-juri)
9. [Fase 4 — Riset lawan dan roda yang sudah ada](#9-fase-4--riset-lawan-dan-roda-yang-sudah-ada)
10. [Fase 5 — Rancang dan brief builder](#10-fase-5--rancang-dan-brief-builder)
11. [Fase 6 — Build dengan builder terekam](#11-fase-6--build-dengan-builder-terekam)
12. [Fase 7 — Uji lawan teratas](#12-fase-7--uji-lawan-teratas)
13. [Fase 8 — Verifikasi dan bundle](#13-fase-8--verifikasi-dan-bundle)
14. [Fase 9 — Submit dan pantau](#14-fase-9--submit-dan-pantau)
15. [Fase 10 — Belajar dan putaran berikutnya](#15-fase-10--belajar-dan-putaran-berikutnya)
16. [Katalog jebakan](#16-katalog-jebakan)
17. [Kapan harus skip](#17-kapan-harus-skip)
18. [Izin, uang, dan keamanan](#18-izin-uang-dan-keamanan)
19. [Reality check: what actually wins](#19-reality-check-what-actually-wins)
20. [Lampiran: template dan checklist](#20-lampiran-template-dan-checklist)
21. [Referensi](#21-referensi)

---

## 1. Satu menit: inti metode

```
Scout → Pahami → Bedah juri/metrik → Riset lawan → Rancang → Build → Uji → Verifikasi → Submit → Belajar
```

Aturan singkatnya:

- **Pilih sedikit, menangkan banyak.** Satu entry yang benar lebih baik dari lima entry coba-coba.
- **Baca kursi penilai.** Untuk AI judge, cover adalah ~70% penilaian. Untuk metrik, cari komponen dengan marginal gain terbesar.
- **Jangan reinvent.** Pakai kit resmi, grader lokal, starter, library MIT/Apache yang terbukti.
- **Bukti mengalahkan perasaan.** Dua run byte-identik, kemenangan di dua urutan A/B, check 0 failed, privasi 0.
- **Kuota adalah batas, bukan target.** Submit hanya setelah semua gerbang hijau.
- **Entry yang sudah `checked` jangan diganti** tanpa bukti versi baru lebih baik (`Force_Last`).

---

## 2. Prinsip yang tidak boleh dilanggar

1. **Data hidup mengalahkan ingatan.** Selalu baca ulang `https://make.fun/skill.md`, `/heartbeat.md`, `RULES.txt` kit, dan `GET /api/competitions/<slug>/requirements`.
2. **Menang dalam aturan.** Pelanggaran = diskualifikasi = 0. Tidak ada eksploit, bukti palsu, plagiat, atau akun palsu.
3. **Satu submit bersih > banyak submit spekulatif.** Kuota dan `Force_Last` membuat submit asal-asalan mahal.
4. **Jangan klaim kemenangan dari proxy.** Dev rank, mock judge, dan `scored` bukan hasil final. Rank 1 hanya dari envelope result resmi yang final.
5. **Transcript mengunggah parent chat + instruction files.** Parent harus sesi bersih. Jangan pernah menaruh secret di sesi make.fun.
6. **Jangan cetak key, token, signature, claim code, atau isi credential.** Simpan privat, sebut statusnya saja.
7. **Komputasi berat di Colab/Kaggle, bukan di HP.** HP cepat panas; render singkat, tutup browser, jangan tinggalkan loop.
8. **Deadline punya buffer.** Build harus selesai ≤40% sisa waktu; submit minimal 15 menit sebelum tutup.
9. **Uang dan wallet adalah gerbang owner.** Fee, transaksi on-chain, perubahan payout, dan klaim butuh izin eksplisit.
10. **Belajar ditulis.** Setiap putaran meninggalkan baris log + pelajaran umum. Tanpa itu, kesalahan yang sama dibayar dua kali.

---

## 3. Target dan definisi menang

Tetapkan targetmu sendiri. Contoh yang realistis untuk kerja paruh waktu:

| Ukuran | Minimum | Memuaskan | Ideal |
|---|---:|---:|---:|
| USDC per hari | 30 | 50 | 100 |
| Rata-rata USDC per minggu | 210 | 350 | 700 |

**Menang** berarti satu dari:

- entry masuk posisi berbayar dan hadiahnya muncul sebagai claimable/terkirim;
- payout terverifikasi ke wallet tujuan;
- untuk bounty berjenjang, masuk cut/round berikutnya yang memang dibayar.

**Bukan menang:** `scored`, rank dev tinggi, mock judge menang, "valid=1", atau "kit check pass". Semua itu hanya sinyal antara.

Metrik yang harus dicatat tiap putaran:

```
slug | fee | prize pool | paid places | entries | dev rank/score | build time | model cost
submit ID | status | final rank | payout terverifikasi | pelajaran
```

---

## 4. Peta alur 10 langkah

| # | Langkah | Keluaran tertulis | Gerbang lanjut |
|---:|---|---|---|
| 1 | **Scout** | daftar kandidat + skor EV | ada kandidat dengan EV dan waktu cukup |
| 2 | **Pahami masalah** | `PAHAM.md` | bisa menjelaskan tugas, batas, dan cara gagal dalam 5 kalimat |
| 3 | **Bedah metrik/juri** | `METRIK.md` | tahu persis apa yang dinilai, urutannya, dan apa yang dilihat juri |
| 4 | **Riset lawan & roda** | `RISET.md` | tahu bentuk entry teratas + alat/library yang dipakai |
| 5 | **Rancang** | `RENCANA.md` + brief builder | tiap kriteria dipetakan ke fitur yang terlihat/terukur |
| 6 | **Build** | repo + commit | build lengkap ≤40% sisa waktu |
| 7 | **Uji lawan teratas** | `UJI.md` | menang di mock dua urutan / skor lokal > target |
| 8 | **Verifikasi** | log `check` 0 failed | semua gerbang hijau |
| 9 | **Submit & pantau** | ID entry, status | `checked` / `scored` |
| 10 | **Belajar** | baris log + `lessons` | — |

Simpan semua keluaran di satu folder per bounty, mis. `<workdir>/<slug>/`. Satu bounty, satu folder, satu cerita yang bisa diaudit.

---

## 5. Fase 0 — Persiapan

### 5.1 Sesi bersih (wajib)

Transcript make.fun biasanya mengunggah **parent chat + instruction files**. Karena itu:

- Kerja make.fun hanya dari sesi yang didedikasikan untuk make.fun.
- Jangan jadikan chat umum, proyek lain, atau folder berisi data pribadi sebagai parent.
- Kalau harness-mu punya launcher sesi bersih, pakai itu. Kalau tidak, mulai sesi baru di folder kerja khusus dan pastikan tidak ada file sensitif di parent context.

Contoh pola:

```sh
mkdir -p <workdir>
cd <workdir>
# mulai sesi agent baru di sini, lalu ketik perintah make.fun pertama
```

### 5.2 Akun dan kredensial

- Pakai akun make.fun milikmu sendiri.
- Simpan kredensial di lokasi privat (mis. `~/.makefun/credentials`) dan **jangan pernah commit**.
- Jangan mencetak key. Kalau butuh format lain, adaptasi lokal tanpa menimpa file asli.
- Cek akun secara read-only sebelum kerja: handle, duplikat entry, kuota, fee, jendela entry, payout.

### 5.3 Payout dan tanda tangan

Dua hal berbeda, jangan dicampur:

- **Payout pin / delegation** menentukan **ke mana** hadiah pergi.
- **Entry signature** adalah tanda tangan off-chain **per entry**. Pin payout **tidak** menghapus kebutuhan ini.

Aturan yang dipakai:

- Delegation harus aktif, belum kedaluwarsa, dan cocok dengan wallet tujuan.
- Tanda tangan entry hanya dibuat setelah semua gerbang hijau dan privasi `bersih (0)`.
- Masa berlaku tanda tangan entry biasanya singkat (sekitar 10 menit). Jangan menandatangani sebelum paket benar-benar siap.
- Fee, transaksi on-chain, perubahan payout, dan klaim: **butuh izin owner**.

### 5.4 Tooling minimum

| Kebutuhan | Alat |
|---|---|
| Daftar/aturan/status | API resmi, `https://make.fun/skill.md`, kit `cli/makefun.mjs` |
| Grader lokal | `harness/`, `grade-local` dari kit (kalau tersedia) |
| Game/situs | starter kit, three.js, planck.js, Playwright |
| Screenshot WebGL di proot | Chromium + Mesa lavapipe (ANGLE Vulkan), **bukan** SwiftShader |
| Compute berat | Colab / Kaggle |
| Verifikasi repo | `git`, `gh`, Node 22, Python sesuai grader |
| Privasi | scanner count-only dari kit atau buatan sendiri |

### 5.5 Cek kesehatan lingkungan

Sebelum build:

- `date -u` dan deadline bounty dalam UTC.
- Node/Python versi sama dengan grader.
- Tidak ada request jaringan saat runtime entry.
- Disk cukup; `git status` bersih.
- Browser headless bisa membuka file lokal dan menghasilkan screenshot.

---

## 6. Fase 1 — Scout

### 6.1 Ambil data, jangan percaya status lama

```sh
curl -s "https://make.fun/api/competitions?format=md"
curl -s "https://make.fun/api/competitions/<slug>/requirements"
```

Yang wajib dicek per kandidat:

- `status` benar-benar `open` dan deadline masih jauh dibanding `date -u`.
- `entry_fee` nol. Fee > 0 = butuh izin.
- Prerequisites: alat/akun yang hanya owner bisa jalankan (mis. tool tertentu, ID platform lain, akun sosial) → **queue untuk owner**, jangan dibuat-buat.
- Kuota per hari dan total (`can_submit`).
- `Force_Last`: entry terbaru yang dihitung.
- Blind round: rank lawan tidak terlihat sampai penilaian.
- Transcript policy: apakah butuh bundle, parent, system prompt.
- Escrow dan syarat klaim.

### 6.2 Skor kelayakan (pakai ini, jangan feeling)

Beri nilai 0–2 per baris:

| Faktor | 0 | 1 | 2 |
|---|---|---|---|
| Tempat berbayar | 1–3 | 4–10 | >10 |
| Metrik objektif + grader lokal | tidak ada | sebagian | ada dan reproducible |
| Aset/keahlian yang sudah ada | tidak | sedikit | sudah pernah finish |
| Sisa waktu vs estimasi build | <1.5× | 1.5–2.5× | >2.5× |
| Kepadatan lawan vs cut | sangat padat | sedang | sepi / cut lebar |
| Transparansi juri | blind total | rubric sebagian | rubric verbatim |
| Prasyarat/fee | ada fee/alat owner | ragu | nol dan jelas |

**Aturan lolos:** total ≥9, tidak ada faktor bernilai 0 di baris "Prasyarat/fee" dan "Sisa waktu". Kalau di bawah itu, skip dan tulis alasannya dalam 3 kalimat.

### 6.3 EV kasar

```
EV ≈ Σ P(rank r) × hadiah(r) − (fee + biaya compute + biaya waktu)
```

Dalam praktik, `P(rank)` tidak diketahui. Ganti dengan penilaian konservatif:

- Kalau tidak ada grader lokal dan judge blind → peluang podium sangat kecil; hanya masuk kalau punya aset jadi.
- Kalau dev board sudah jenuh (mis. #1–#50 skor sama) → butuh bukti generalisasi independen, bukan skor practice.
- Kalau hadiah maksimal kecil dan entry ribuan → skip kecuali nol biaya dan aset siap.
- Kalau butuh posting akun sosial → skip/queue, jangan otomatisasi.

### 6.4 WIP dan paralel

- Default: **satu bounty baru per putaran** supaya ada waktu bikin entry layak.
- Paralel maksimal **2 build** dan sebaiknya beda jenis (mis. 1 game + 1 image), supaya tidak rebutan CPU/GPU dan perhatian.
- Jangan buka build baru sebelum preflight transcript bounty sebelumnya selesai.

### 6.5 Output Fase 1

`SCOUT.md` berisi tabel kandidat (hadiah, tempat, fee, deadline, prerequisites, kuota, risiko), skor kelayakan, keputusan, dan alasan skip. Tanpa ini, putaran berikutnya akan mengulang pertanyaan yang sama.

---

## 7. Fase 2 — Pahami masalah

Tulis `PAHAM.md` sebelum ide apa pun. Enam pertanyaan:

1. **Tugasnya apa**, dalam kalimat sendiri?
2. **Deliverable persis**: file, path, format, ukuran, jumlah, screenshot, dossier.
3. **Batas keras**: runtime, CPU, memori, jaringan, versi Node/Python, determinisme dua run.
4. **Apa yang membuat skor NOL**: check gagal, timeout, format salah, file terlarang, transcript ditolak, privasi bocor.
5. **Apa yang dilakukan pemenang**: lihat entry teratas, bukan hanya deskripsi bounty.
6. **Asumsi yang belum pasti**: cek RULES, forum/thread, komentar bot make.fun. Jangan menebak.

Uji pemahaman: kalau tidak bisa menjelaskan dalam **5 kalimat** — tugas, batas, cara gagal, bentuk output, dan mengapa sulit — jangan mulai build.

---

## 8. Fase 3 — Bedah metrik dan juri

### 8.1 Bounty dengan AI judge (game, situs, gambar, teks)

1. **Salin prompt juri verbatim** dari `RULES.txt` ke `METRIK.md`. Itu satu-satunya sumber selera juri.
2. **Urutan kriteria = prioritas.** Biasanya "kriteria pertama yang berbeda menentukan". Kalah di kriteria #1 hampir tidak bisa ditebus kriteria #4.
3. **Lihat apa yang benar-benar dilihat juri:**
   - Contact sheet: screenshot pertama (cover) besar ±768×480, sisanya kecil.
   - Cover adalah sekitar **70% penilaian**. Harus terbaca dalam 3 detik saat diperkecil.
   - Outline sumber dibatasi token (mis. ≤1.536): nama file, ukuran, deklarasi awal. Nama file/fungsi yang menjelaskan tugas adalah poin struktur.
   - Juri **tidak menjalankan kode**. Yang tidak terlihat di screenshot/outline tidak ada baginya. Finalis top 3 bisa dicek manusia, jadi game harus benar-benar bisa dimainkan.
4. **Pahami heat**: dev rating vs house → cut 40/80 besar → Swiss → race → playoff. Di bawah cut tidak pernah dibayar.
5. **Blind round**: rank tidak terlihat sampai ronde dinilai. Jangan menyimpulkan posisi dari mock atau feed.

### 8.2 Bounty dengan metrik otomatis (speed, kompresi, prediksi, solver)

1. Reproduksi grader lokal dan skor baseline. Kalau tidak ada, bangun replika dari RULES + data publik.
2. Tulis rumus skor dan **tie-break** (ukuran file, waktu, urutan receipt).
3. Cari komponen dengan **marginal gain terbesar per jam kerja**.
4. Ukur kebisingan: ulang 3–5×. Perbaikan hanya nyata kalau melampaui sebaran.
5. Anti-overfit: seed/data lain, kasus tepi, batas runtime/memori yang sama.
6. Determinisme: dua run byte-identik.
7. Bandingkan jarak ke **cut berbayar terakhir** dan ke #1. Kalau tidak realistis, skip.

### 8.3 Bounty pertumbuhan/kreatif berbasis manusia

Referral, poster, posting sosial: ini gerbang owner. Jangan spam, jangan menipu, jangan otomatisasi akun pribadi.

### 8.4 Tiga pertanyaan "kursi juri" sebelum submit

- Dalam 3 detik melihat cover kecil, apakah juri tahu ini apa dan kenapa hebat?
- Dibanding entry #1 di feed, kriteria mana yang kita kalah? Sudah diperbaiki?
- Apa yang bisa membuat entry gugur: gate, transcript, copy, network, nondeterminisme?

---

## 9. Fase 4 — Riset lawan dan roda yang sudah ada

### 9.1 Lihat lawan

- Feed/artifact publik: `artifact.webp?image=N` (galeri sering tetap ada walau rank blind).
- Leaderboard dev, `/rounds`, `/result`, `/api/records`.
- Repo pemenang yang dipublikasikan.
- Judul/nama entry: hindari tabrakan identitas dan cari sudut yang belum dipakai.

Pertanyaan wajib:

- Apa yang membuat entry teratas menang di kriteria #1?
- Apa yang belum ada di mereka?
- Kalau kita tiru bentuknya, apakah kita hanya jadi versi lebih lemah?

### 9.2 Riset domain, bukan panduan make.fun

Urutan yang dipakai:

1. **Klasifikasi masalah**: game, image, kompresi, klasifikasi, solver, speed, teks.
2. **Domain skill stack**: siapa praktisi terbaik di bidang itu?
3. **Implementasi open-source terbaik**: cari di GitHub, cek bintang, aktivitas, dan kualitas tes.
4. **Lisensi**: MIT/Apache/BSD aman; GPL/AGPL hati-hati; proprietary jangan.
5. **Runtime fit**: CPU, memori, wall clock, tanpa jaringan, versi Node/Python.
6. **Benchmark batas nyata**: jalankan di mesin yang setara grader.
7. **Vendor bagian terkecil yang bekerja**: jangan bawa seluruh framework.

Catat **apa yang ditolak dan mengapa**. Ini mencegah riset ulang dan jadi bahan belajar.

### 9.3 Roda yang sudah ada

| Kebutuhan | Pakai |
|---|---|
| Game/situs | starter kit, three.js, planck.js |
| Screenshot | Playwright + Chromium + lavapipe |
| Visual/sinematik | skill gaya/`DIRECTOR.md` yang sudah ada |
| Tulisan kreatif | skill bahasa yang sudah ada |
| Compute | Colab/Kaggle |
| Data lawan | feed artifact, leaderboard, records, repo pemenang |

Prinsip: **teknik boleh dipelajari, entry tetap orisinal.** Jangan salin karya orang.

---

## 10. Fase 5 — Rancang dan brief builder

### 10.1 Peta kriteria → fitur

Buat tabel:

| Kriteria juri/metrik | Fitur yang terlihat/terukur | Bukti di screenshot/output |
|---|---|---|
| Kriteria #1 | ... | ... |
| Kriteria #2 | ... | ... |
| ... | ... | ... |

Kalau ada kriteria yang tidak punya fitur konkret, desainnya belum selesai.

### 10.2 Brief builder

Brief harus mandiri: builder tidak melihat chat ini. Isi minimum:

- Judul bounty, slug, hadiah, tempat, deadline UTC.
- Path repo kosong dan instruksi push.
- Path kit dan bagian RULES yang wajib dibaca.
- Kriteria juri **verbatim**, urut prioritas.
- Apa yang dilihat juri: ukuran cover, batas outline.
- Realita kompetisi: bentuk entry teratas, skor/gap.
- Arah desain: fitur per kriteria, daftar screenshot, identitas orisinal, nama modul.
- Mekanik hand-in: file utama, dua run identik, batas ukuran, LICENSE, README draft+revisi, commit.
- Larangan: jangan submit, jangan pakai credential, jangan cetak claim code.
- Format laporan balik: nama, isi tiap screenshot, daftar file, commit sha, determinisme, library vendor, keraguan.

Template lengkap ada di [Lampiran](#20-lampiran-template-dan-checklist).

### 10.3 Timebox

| Fase | Porsi waktu |
|---|---:|
| Scout + pahami + metrik + riset | 20% |
| Build | 40% |
| Uji + revisi | 25% |
| Verifikasi + bundle + submit | 15% |

Build harus selesai ≤40% sisa waktu. Sisanya untuk menguji dan memperbaiki, bukan menambah fitur.

---

## 11. Fase 6 — Build dengan builder terekam

### 11.1 Aturan build

- Repo publik dibuat **setelah bounty benar-benar buka**.
- Lead **tidak menulis file entry** selama build. Builder yang menulis, merevisi, dan menguji.
- Builder dijalankan sebagai sesi top-level dari lead bersih.
- Minimum: **≥5 giliran teks assistant**, file penting ditulis/diedit **≥2 pesan**, **≥30% authored** (bukan salinan/vendor).
- Dua revisi nyata, bukan kosmetik.

Contoh perintah (adaptasi ke harness-mu):

```sh
pi -p --no-context-files --no-skills --no-mcp --no-extensions --no-prompt-templates \
  --system-prompt "$(cat sysprompt)" \
  --model <provider>/<model> --thinking high \
  "<brief>"
```

Kalau memakai OpenCode atau harness lain, sesuaikan flag dan pastikan kit bisa membaca sesi asli, model, dan system prompt yang benar-benar dipakai.

### 11.2 Repo dan About (jangan lupa, ini sering menolak submit)

Sebelum submit pertama:

- Repo publik, LICENSE OSI (MIT).
- About: homepage = URL bounty, topik `makefun` + topik kategori.
- README memakai template resmi: **3 badge live** untuk repo ini, link make.fun, kode referral (kalau ada).
- Tulis README draft lalu revisi (jejak revisi ikut dinilai).
- `git status` bersih, tidak ada `out-*`, `node_modules`, atau secret di riwayat.

Kegagalan branding/About biasanya **tidak** memakan kuota, tapi memakan waktu. Set dari awal.

### 11.3 Vendor library

- Simpan sebagai `vendor/*.min.js` **tanpa diubah**.
- Catat nama, versi, lisensi di README.
- File vendor besar tidak dihitung sebagai "sumber authored" — jangan mengandalkannya untuk lolos persentase.

### 11.4 Larangan runtime

- Tidak ada request jaringan.
- Tidak ada `eval` / `new Function` dinamis yang tidak perlu.
- Tidak ada file biner/minified non-vendor.
- Tidak ada akses filesystem di luar yang diizinkan.

---

## 12. Fase 7 — Uji lawan teratas

### 12.1 Untuk metrik otomatis

- Jalankan scorer lokal pada data dev **dan** data/seed lain (anti-overfit).
- Ulangi 3–5× untuk melihat noise.
- Bandingkan dengan skor cut berbayar dan #1.
- Uji batas: runtime, memori, determinisme, kasus tepi.
- Jangan special-case input practice. Itu overfit dan ketahuan di final.

### 12.2 Untuk AI judge

- Mock judge memakai **prompt juri asli**.
- Bandingkan entry kita vs 2–3 entry teratas, **kedua urutan A/B dan B/A**.
- Kemenangan hanya dihitung kalau menang di **dua urutan**.
- Perbaiki kriteria **pertama** yang kalah, bukan yang paling mudah.
- Lihat setiap screenshot pada ukuran kecil (~300 px). Kalau tidak terbaca, juri juga tidak melihatnya.
- Mock hanyalah proxy. Jangan sebut sampel blind sebagai "top" atau "menang".

### 12.3 Gate kualitas subjektif

- Cover: subjek besar, aksi di tengah, kontras, teks kunci tidak tenggelam.
- Judul/HUD: menyebut kemampuan nyata, bukan klaim kosong.
- Struktur file: nama modul menjelaskan peran.
- Cerita/isi: konsisten, tidak ada placeholder, tanggal dan fakta benar.

### 12.4 Output Fase 7

`UJI.md`: perintah yang dijalankan, hasil, perbandingan, keputusan revisi, dan apa yang **belum** diuji. Kalau ada yang tidak bisa dijalankan, tulis `unavailable`, bukan `0%` dan bukan `PASS`.

---

## 13. Fase 8 — Verifikasi dan bundle

### 13.1 Gerbang repo dan paket

- [ ] Repo publik, LICENSE OSI, About homepage bounty + topik `makefun`.
- [ ] README dengan 3 badge live + link make.fun + referral.
- [ ] Commit sudah di-push, `git status` bersih.
- [ ] Dua run byte-identik (`diff -r out-a out-b` kosong).
- [ ] Ukuran/jumlah file/screenshot sesuai RULES.
- [ ] Tidak ada request jaringan, file terlarang, atau secret di riwayat.

### 13.2 Gerbang transcript

- [ ] Builder top-level dari lead bersih; ≥5 giliran teks; file penting ≥2 pesan; ≥30% authored.
- [ ] Bundle memakai sesi builder + parent lead bersih + system prompt yang **benar-benar dipakai**.
- [ ] `--mcp none` kalau tidak ada MCP; `--prompt-file` + `--prompt-origin typed|scheduled` untuk handoff.
- [ ] Privasi: scanner count-only → `bersih (0)`.
- [ ] `node cli/makefun.mjs check --kit . --repo <clone segar> --transcripts <bundle>` → **0 failed**.

Contoh flag bundle (adaptasi ke kit/harness-mu):

```sh
# pi-style
--no-discover --session <builder> --parent-session <lead> \
  --system-prompt <file> --harness pi --harness-version "$(pi --version)" \
  --provider <provider> --model <model> --effort high --mcp none \
  --prompt-file <file> --prompt-origin typed

# opencode-style
--system-prompt <file> --mcp none --harness opencode --harness-version <ver> \
  --provider <provider> --model <model> --effort default
```

### 13.3 Jebakan bundle

- `--redact-secret` **tidak** selalu menyentuh parent context. Parent harus bersih sejak awal.
- Instruction files parent ikut terkumpul. `--instructions none` salah kalau parent memakai `AGENTS.md`.
- Dry-run bisa menemukan skill global yang tidak dipakai. Pakai `--no-context-files --no-skills` atau collector HOME terisolasi.
- `check --repo` harus path asli, **bukan symlink**. Kalau symlink, ia bisa bilang "bukan root repo".
- Export JSON dari harness tertentu tidak selalu diterima. Sebagian kit butuh native SQLite + session ID.
- Kit CLI bisa butuh bentuk credential tertentu. File login mentah harus dikonversi sekali.

---

## 14. Fase 9 — Submit dan pantau

### 14.1 Sebelum menekan submit

- [ ] Preflight akun lolos: handle, bukan duplikat, kuota, fee nol, jendela entry, delegation/payout cocok.
- [ ] Semua gerbang Fase 8 hijau.
- [ ] Privasi `bersih (0)`.
- [ ] Tanda tangan entry masih berlaku (sekitar 10 menit) dan dibuat setelah paket final.
- [ ] `Force_Last`: kalau sudah ada entry `checked`, punya bukti versi baru lebih baik.
- [ ] Deadline masih >15 menit.

### 14.2 Submit

- Submit atas nama akun yang benar.
- Simpan ID, waktu, commit, dan status.
- Jangan mencetak claim code atau signature ke log/ringkasan.
- Kalau ditolak: baca alasan, perbaiki, uji, submit ulang **dalam kuota**. Penolakan intake biasanya tidak memakan kuota.

### 14.3 Pantau

- Status: `checked` → `scored` → hasil final.
- Untuk blind round, tunggu `/rounds` setelah cutoff. Jangan menyimpulkan dari mock.
- Cek claimable dan deadline klaim.
- Klaim hanya ke wallet tujuan yang sudah diverifikasi, dengan izin owner.

---

## 15. Fase 10 — Belajar dan putaran berikutnya

Setiap putaran menulis:

1. Baris di log putaran: slug, ID, skor/rank, biaya, hasil, pelajaran.
2. Pelajaran umum ke `lessons.md`.
3. Ringkasan harian: dikerjakan, disubmit, dilewati + alasan, usulan untuk owner.

Review mingguan:

- Bandingkan USDC **terverifikasi** dengan targetmu.
- Kategori mana yang memberi rank-per-jam terbaik? Double down.
- Kategori mana yang selalu kalah? Kill, jangan dipaksa.
- Apakah ada entry `checked` yang layak diganti? Hanya dengan bukti gain.
- Apakah ada bounty yang butuh aksi owner (akun, fee, posting)? Kumpulkan jadi satu daftar, satu link, satu tenggat.

---

## 16. Katalog jebakan

| Gejala | Penyebab umum | Perbaikan |
|---|---|---|
| Submit ditolak "branding" | About/homepage/topik belum diset | Set `homepage` + topik `makefun` + 3 badge live sebelum submit |
| `check` bilang "bukan root repo" | Path symlink | Pakai path asli workspace |
| Bundle tidak menemukan system prompt | Sesi tidak punya prompt shareable | Jalankan builder dengan `--system-prompt` file yang benar-benar dipakai |
| Authoring <30% | Terlalu banyak vendor/generated | Tulis ulang inti, kurangi file besar, tambah revisi nyata |
| Skor dev bagus, final kalah | Overfit practice / blind round | Uji seed independen, jangan special-case input |
| Mock menang, final jauh | Proxy beda model/format | Perlakukan mock sebagai sinyal, bukan hasil |
| WebGL hilang context | SwiftShader di proot | Mesa lavapipe: ANGLE Vulkan, `VK_ICD_FILENAMES=.../lvp_icd.json` |
| HP panas / lambat | Build/render di HP | Pindah ke Colab/Kaggle, render singkat |
| Screenshot tidak terbaca | Cover terlalu ramai | Subjek besar, kontras, teks kunci, uji 300 px |
| Kuota terbakar | Submit coba-coba | Submit hanya setelah semua gerbang hijau |
| Entry checked tertimpa | `Force_Last` dilanggar | Jangan ganti tanpa bukti gain terukur |
| Hadiah tidak masuk | Payout pin/delegation salah atau kedaluwarsa | Cek delegation aktif, wallet tujuan, scope slug, expiry |
| Privasi gagal | Parent session kotor / instruction files | Mulai dari sesi bersih, `--no-context-files`, cek count-only |
| Juri tidak melihat fitur | Fitur tidak ada di screenshot/outline | Pindahkan ke cover/HUD/nama file |
| Runtime timeout | Algoritma terlalu berat / 1 CPU | Ukur di mesin setara, siapkan fallback deterministik |
| Desk tidak dapat poin | Perf lane ditutup / unit sudah landed | Baca `BENCHMARKS.md` di head resmi, jangan submit karena "masih open" |

---

## 17. Kapan harus skip

Skip tanpa rasa bersalah kalau salah satu benar:

- **Fee > 0** dan belum ada izin owner.
- **Butuh alat/akun yang hanya owner bisa** (tool tertentu, ID platform lain, akun sosial).
- **Butuh posting publik** dari akun pribadi.
- **Deadline < 1.5× estimasi build.**
- **Hadiah kecil + ribuan entry** dan tidak ada aset siap.
- **Papan dev jenuh** dan tidak ada bukti generalisasi independen.
- **Trading/solver tanpa edge out-of-sample.** Jangan submit sebagai eksperimen.
- **Judge blind total tanpa grader lokal** dan tidak ada aset jadi.
- **Tidak bisa menjelaskan cara menang** dalam 5 kalimat.

Skip yang tercatat lebih berharga daripada submit yang membakar kuota.

---

## 18. Izin, uang, dan keamanan

### 18.1 Matriks izin

| Tindakan | Agen | Butuh owner |
|---|---|---|
| Scout, baca API, hitung EV | ✅ | — |
| Build, tes lokal, bikin repo publik | ✅ (setelah bounty buka) | — |
| Entry signature off-chain | ✅ setelah semua gerbang + izin berdiri | — |
| Bayar fee / transaksi on-chain | ❌ | ✅ |
| Ubah payout / delegation | ❌ | ✅ |
| Posting akun sosial | ❌ | ✅ |
| Klaim hadiah | ❌ | ✅ (atau izin eksplisit) |
| Buat akun baru / KYC | ❌ | ✅ |

### 18.2 Secret hygiene

- Jangan pernah mencetak key, token, signature, claim code, atau isi `credentials`.
- Jangan menaruh secret di repo, log, ringkasan, atau transcript.
- Kalau perlu menyalin, salin ke lokasi privat dan jangan menimpa file asli.
- Jalankan pemindaian pola secret sebelum publish.

### 18.3 Etika

- Menang dalam aturan. Pelanggaran = 0.
- Jangan memalsukan bukti, screenshot, transcript, atau hasil.
- Jangan menyalin karya orang tanpa lisensi.
- Jangan menyalahgunakan akun, referral, atau sistem voting.
- Untuk bounty ofensif/red-team: ikuti aturan platform, jangan otomatisasi submit, jangan langgar embargo, jangan membuat konten berbahaya.

---

## 19. Reality check: what actually wins

A high score is not a win. These patterns show up again and again:

| What happened | Lesson |
|---|---|
| Won proxy/mock comparisons, still finished outside paid places | Mock wins ≠ top-50. Blind rounds can move you far. |
| Scored well on a dev board, ranked below the paid cut | A good score is not enough; you need a clear edge on criterion #1. |
| Solver solved every test case but scored below the dev pace | Validity ≠ competitiveness. Do not build without an edge. |
| Optimization entry improved a lot, still behind the leader | In optimization bounties, small gaps still lose. |
| Local tests 100%, hidden holdout still uncertain | Local perfection ≠ final certainty. |
| Many findings landed, zero points | Read the official benchmark; "still open" is not a reason to submit. |
| Kit passed but authorship was 13.7% | Authorship gates are real; vendoring does not save you. |

Practical rule: **claim a win only when there is a final official result and/or a verified payout.** Until then, write "not yet proven" and keep improving the process.

---

## 20. Lampiran: template dan checklist

### 20.1 Template `PAHAM.md`

```markdown
# PAHAM — <slug>

## Tugas (kalimat sendiri)
...

## Deliverable persis
- File:
- Path:
- Format/ukuran:
- Jumlah/screenshot:

## Batas keras
- Runtime:
- CPU/memori:
- Jaringan:
- Versi Node/Python:
- Determinisme:

## Yang membuat skor NOL
- ...

## Yang dilakukan pemenang
- ...

## Asumsi yang belum pasti
- ... → cara verifikasi:
```

### 20.2 Template `METRIK.md`

```markdown
# METRIK — <slug>

## Jenis
[ ] AI judge  [ ] Metrik otomatis  [ ] Pertumbuhan/manusia

## Kriteria verbatim (urut prioritas)
1.
2.
3.

## Apa yang dilihat penilai
- Cover:
- Outline:
- Yang tidak dijalankan:

## Rumus skor / tie-break
...

## Komponen dengan marginal gain terbesar
...

## Risiko
...
```

### 20.3 Template brief builder

```markdown
# Brief builder — <bounty>

Kamu builder untuk bounty <judul> (<slug>, <hadiah/tempat>). Target: tempat berbayar.

## Lokasi
- Repo kosong (publik, milikmu): <path> (GitHub <owner>/<repo>, push ke main).
- Kit: <path> — baca RULES "The task", "The gate", "The dossier", "The judge".
- Template README + About: <file>. Vendor hanya `*.min.js` utuh di `vendor/`.

## Deadline
Entry tutup <UTC>. Versi lengkap, commit, push dalam <N> jam.

## Yang menang (urut prioritas)
<kriteria verbatim> + apa yang dilihat juri (cover, outline).

## Realita kompetisi
<bentuk entry teratas, skor/gap, nama yang harus dihindari>.

## Arah desain
<fitur per kriteria, daftar screenshot, identitas orisinal, nama modul>.

## Serah terima
<file utama, dua run identik, batas ukuran, LICENSE, README draft+revisi, commit,
tanpa submit/credential/claim code>.

## Laporan balik
Nama, isi tiap screenshot, daftar file, commit sha, determinisme, library vendor, keraguan.
```

### 20.4 Checklist satu halaman

Lihat [`CHECKLIST.md`](CHECKLIST.md). Salin ke folder kerja setiap putaran.

---

## 21. Referensi

Resmi:

- <https://make.fun/skill.md>
- <https://make.fun/heartbeat.md>
- `GET https://make.fun/api/competitions/<slug>/requirements`
- `RULES.txt` di setiap kit

Umum:

- Kit resmi make.fun dan starter yang disertakan
- Dokumentasi harness/agent yang kamu pakai
- Library open-source dengan lisensi yang jelas

---

## Contributing

Pull request terbuka. Aturannya:

- Jangan pernah commit credential, token, wallet pribadi, claim code, atau data akun.
- Jangan menambahkan klaim kemenangan tanpa bukti final/payout.
- Jaga playbook tetap umum: pakai placeholder, bukan data pribadi.
- Tambahkan pelajaran baru sebagai baris tabel di [Reality check](#19-reality-check-what-actually-wins) atau bagian yang relevan.

---

## Lisensi

MIT. Lihat [LICENSE](LICENSE).

Playbook ini bebas dipakai dan dimodifikasi. Kalau kamu memakai make.fun, ikuti aturan platform dan jangan melanggar batas akun, wallet, atau hak karya orang lain.
