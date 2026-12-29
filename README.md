# sandi-portfolio

Source portofolio Sandi Ceriadi (SANDIC) dari Cloudflare Worker `sandic-portofolio`, tanpa secret/env/kredensial.

- Live: https://sandic-portofolio.beritapuanas.workers.dev/
- `index.html` — source halaman live hasil sinkronisasi.
- `src/worker.js` — Worker yang menyajikan halaman tersebut.
- `wrangler.toml` — konfigurasi Worker tanpa account_id/secret.
- `.github/workflows/sync-live.yml` — workflow sinkronisasi source live (Actions > Sync source live portofolio > Run workflow).

> Catatan: Worker live saat ini juga memiliki logika gate/KV di Cloudflare. Periksa dan gabungkan logika itu sebelum deploy `src/worker.js` menimpa Worker live.
