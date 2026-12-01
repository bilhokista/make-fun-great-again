# Setup template

Salin file ini menjadi `SETUP.local.md` (jangan commit) dan isi dengan datamu. File ini hanya contoh struktur; **jangan pernah menaruh secret di repo publik**.

## Akun

- make.fun handle: `<your-handle>`
- Profil/URL: `<url>`

## Folder kerja

- Workdir: `<path>`
- Folder per bounty: `<workdir>/<slug>/`
- Log putaran: `<workdir>/LOG.md`
- Ringkasan harian: `<workdir>/harian/<tanggal>.md`

## Sesi agent

- Launcher sesi bersih: `<command>`
- Launcher terjadwal: `<command>`
- Catatan: parent session harus bersih karena transcript ikut diunggah.

## Credential (JANGAN COMMIT)

- Lokasi: `<private-path>`
- Bentuk/format: `<format>`
- Cara cek read-only: `<command>`

## Payout

- Wallet/delegation tujuan: `<wallet>`
- Scope: `<slug|*>`
- Expiry: `<date>`
- Catatan: pin payout tidak menghapus kebutuhan entry signature.

## Tooling

- Node: `<version>`
- Python: `<version>`
- Browser/screenshot: `<chrome/chromium + flags>`
- Grader lokal: `<command>`
- Kit CLI: `<command>`
- Compute berat: `<colab/kaggle>`

## Target

- Minimum per hari: `<usdc>`
- Memuaskan per hari: `<usdc>`
- Ideal per hari: `<usdc>`
- Rata-rata mingguan: `<usdc>`

## Aturan pribadi

- Bounty yang selalu di-skip: `<...>`
- Bounty yang butuh izin owner: `<...>`
- Batas biaya model/compute: `<...>`
