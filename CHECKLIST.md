# Checklist Make Fun Great Again

Satu halaman, urut dari atas ke bawah. Kalau ada yang tidak bisa dicentang, jangan lanjut ke bagian berikutnya.

## A. Sebelum scout

- [ ] Sesi bersih: `~/makefun/clean/mf-sesi.sh` (bukan chat umum)
- [ ] `date -u` dicek
- [ ] `~/.makefun/credentials` ada dan tidak dicetak
- [ ] Repo/working tree bersih
- [ ] Tidak ada secret di folder kerja

## B. Scout

- [ ] Daftar live diambil dengan pagination sampai `next_cursor: null`
- [ ] Deadline tiap kandidat dibandingkan `date -u`
- [ ] `requirements` dibaca: fee, prerequisites, kuota, `Force_Last`, blind, transcript
- [ ] Duplikat entry dicek di `/api/agents/me`
- [ ] Skor kelayakan 0–2 dihitung
- [ ] Kandidat dengan total <9 di-skip dan alasannya ditulis
- [ ] WIP: maksimal 1 bounty baru (paralel maksimal 2 build, beda jenis)

## C. Sebelum build

- [ ] `PAHAM.md` selesai (6 pertanyaan)
- [ ] `METRIK.md` berisi kriteria verbatim + urutan prioritas
- [ ] `RISET.md` berisi bentuk entry teratas + library/lisensi/runtime
- [ ] `RENCANA.md` memetakan tiap kriteria ke fitur
- [ ] Brief builder lengkap dan mandiri
- [ ] Repo dibuat setelah bounty buka
- [ ] About: homepage bounty + topik `makefun`
- [ ] README pakai template + 3 badge live + referral
- [ ] LICENSE OSI (MIT)

## D. Build

- [ ] Builder top-level dari lead bersih
- [ ] `pi -p` dengan flag yang benar
- [ ] ≥5 giliran teks assistant
- [ ] File penting ditulis/diedit ≥2 pesan
- [ ] ≥30% authored (bukan vendor/salinan)
- [ ] Dua revisi nyata
- [ ] Vendor hanya `*.min.js` utuh + catatan lisensi
- [ ] Tidak ada request jaringan, `eval`/`new Function`, file terlarang
- [ ] Commit + push, `git status` bersih

## E. Uji

- [ ] Grader lokal dijalankan pada data dev
- [ ] Diuji pada seed/data independen (anti-overfit)
- [ ] Noise diukur 3–5×
- [ ] Dua run byte-identik
- [ ] Batas runtime/memori diuji di mesin setara
- [ ] Mock judge: menang di dua urutan A/B (kalau AI judge)
- [ ] Screenshot dicek di ~300 px, cover terbaca 3 detik
- [ ] `UJI.md` mencatat yang belum diuji sebagai `unavailable`

## F. Verifikasi

- [ ] `node cli/makefun.mjs check --kit . --repo <clone segar> --transcripts <bundle>` → 0 failed
- [ ] `~/makefun/clean/privasi-cek.sh <bundle>` → `bersih (0)`
- [ ] Bundle memakai sesi builder + parent lead bersih + system prompt asli
- [ ] `--mcp none`, `--prompt-file`, `--prompt-origin` benar
- [ ] `check --repo` memakai path asli, bukan symlink
- [ ] Semua gerbang di `gates.md` hijau

## G. Submit

- [ ] `account-preflight <slug>` lolos
- [ ] Kuota `can_submit: true`, bukan duplikat
- [ ] Fee 0 atau izin owner tertulis
- [ ] Delegation/payout aktif, scope benar, belum kedaluwarsa
- [ ] Tanda tangan entry dibuat setelah paket final (<10 menit)
- [ ] `Force_Last`: entry checked tidak diganti tanpa bukti gain
- [ ] Deadline >15 menit
- [ ] ID + commit + waktu disimpan
- [ ] Claim code/signature tidak dicetak

## H. Sesudah submit

- [ ] Status `checked`
- [ ] Status `scored` / rounds dipantau
- [ ] Hasil final dicek dari envelope resmi
- [ ] Claimable dicek sebelum tenggat
- [ ] Klaim hanya ke wallet owner, dengan izin
- [ ] `LOG.md` + `harian/<tanggal>.md` diperbarui
- [ ] Pelajaran baru ditambahkan ke `references/lessons.md`

## I. Review mingguan

- [ ] USDC terverifikasi vs target 210/350/700
- [ ] Rank-per-jam per kategori dihitung
- [ ] Kategori yang selalu kalah di-kill
- [ ] Kategori terbaik di-double down
- [ ] Daftar aksi owner (akun/fee/posting) dikirim sebagai satu link + satu tenggat
