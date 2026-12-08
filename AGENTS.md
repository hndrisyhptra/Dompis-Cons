# Petunjuk Kerja Codex — Dompis Cons

Instruksi ini berlaku untuk seluruh repository.

## 1. Orientasi wajib

Sebelum mengubah kode:

1. Baca [`HANDOVER_DOMPIS_CONS.md`](HANDOVER_DOMPIS_CONS.md).
2. Untuk analisis/pengembangan Dompis Cons, baca [`codex-skills/dompis-cons/SKILL.md`](codex-skills/dompis-cons/SKILL.md).
3. Gunakan [`Claude outputs/ANALISA_REFACTOR_PERSIAPAN.md`](Claude%20outputs/ANALISA_REFACTOR_PERSIAPAN.md) sebagai histori rinci, bukan sebagai sumber kebenaran database terbaru.
4. Periksa `git status --short`, commit terakhir, dan diff sebelum mengedit.
5. Pertahankan perubahan user yang sudah ada. Jangan reset, checkout, atau menghapus file yang tidak terkait.

Komunikasikan hasil dan pertanyaan kepada user dalam Bahasa Indonesia, kecuali user meminta bahasa lain.

## 2. Invariant domain

- Status operasional PT3 berada pada `lops.status_progress`, `lops.sdi_approval_status`, dan `lops.is_golive`.
- Status operasional PT2 berada pada `pt2_lops.status_progress`, `pt2_lops.sdi_approval_status`, dan `pt2_lops.is_golive`.
- Jangan membuat pembacaan/penulisan baru ke status project induk meskipun kolom legacy masih ada secara fisik.
- Satu project dapat mempunyai banyak LOP. Mutation spesifik pekerjaan harus mengidentifikasi LOP yang tepat.
- Jangan memilih LOP pertama secara implisit untuk fitur baru.
- Pertahankan histori KML, Site Survey, redesign, BOQ Survey Tahap, kronologi, evidence revision, dan stage history.
- DRM bukan tahap aktif. Jangan mengaktifkan kembali route/tombol/transisi DRM tanpa keputusan produk baru.
- `status_progress_before_hold` dan status domain lain bukan duplikasi status project; jangan dihapus.
- `quantity_survey` adalah Volume Survey; `quantity_actual` adalah realisasi Instalasi.
- Instalasi dan Finishing memakai `Project::materialProgressItems()`: Survey completed terbaru, fallback BOQ Plan.
- FI-OGP baru dapat disubmit setelah empat kategori wajib lengkap; setelah submit dokumen terkunci sampai proses SDI.
- Golive selesai hanya saat status/flag LOP Golive sudah final, bukan hanya karena eviden Admin approved.

## 3. Database dan migration

- Database lokal saat ini mempunyai ketidaksamaan antara migration ledger, baseline SQL, dan schema fisik.
- Jangan menjalankan seluruh migration pending, `migrate:fresh`, `db:wipe`, rollback/reset massal, atau operasi destruktif.
- Mulai dengan `php artisan migrate:status` dan inspeksi read-only `php artisan db:table <table>`.
- Audit setiap migration terhadap schema fisik dan data aktual.
- Ambil backup dan hitung orphan sebelum drop/rename/backfill massal.
- Gunakan path migration spesifik setelah review; sertakan preflight guard dan rollback yang realistis.
- `database:reconcile-migration-ledger --apply` hanya boleh dijalankan setelah dry-run, freeze aktif, backup, dan persetujuan user.
- Jangan menampilkan isi `.env`, token, kredensial, atau URL privat di output.

## 4. Pola implementasi

- Route wajib memakai `auth` dan middleware role sesuai cakupan fitur.
- Authorization backend tetap wajib walau menu/tombol disembunyikan.
- Controller mengorkestrasi request; aturan domain lintas halaman ditempatkan pada service/model helper.
- Gunakan transaction untuk perubahan beberapa tabel.
- Simpan activity log/notifikasi/webhook ketika flow existing memang mengharuskannya.
- Hindari query database di loop Blade. Gunakan eager loading, aggregate query, atau service.
- Jangan memuat relasi evidence/BOQ besar hanya untuk KPI sederhana.
- Pertahankan kompatibilitas data legacy dengan fallback yang eksplisit; jangan membuat data sintetis diam-diam.
- Untuk input/file, validasi jenis, ukuran, ownership project/LOP, dan status lock.
- Gunakan `apply_patch` untuk edit manual dan formatter untuk perubahan mekanis.

## 5. UI

- Pertahankan desain clean white/slate, tanpa gradient pada area yang sudah distandardisasi.
- Card/container utama baru memakai `rounded-lg`.
- Area yang mendukung dark mode harus mempunyai pasangan warna yang terbaca.
- Desain Waspang memakai primary `#1565D8`, background `#F8FAFC`, dan mobile-first.
- Tombol ikon harus mempunyai tooltip, `title`, dan/atau `aria-label`.
- Jangan mengubah gaya existing secara luas bila permintaan hanya menyentuh logika.

## 6. Verifikasi minimum

Pilih test sesuai risiko, bukan hanya syntax check. Minimum umum:

```bash
php -l path/ke/file.php
php artisan view:cache
php artisan test --filter=TestTerkait
npm run build
git diff --check
```

Pemetaan test utama:

- Survey/BOQ: `WaspangSurveyWorkflowTest`, `SurveyPreparationServiceTest`.
- Approval/Finishing/FI-OGP: `ConstructionApprovalFlowTest`, `LopGoliveSubmissionTest`.
- Main Monitoring/Inbox: `ApprovalCenterTest`.
- Kurva-S/reminder: `LopSCurveServiceTest`, `StaleProjectReminderCommandTest`.
- Timeline PT2: `Pt2TimelineServiceTest`.
- Webhook: `TelegramWebhookEventServiceTest`.
- Reporting movement: `DeploymentMovementSummaryServiceTest`, `ReportDeploymentRouteTest`.
- UI Master Data: `MasterDataUiTest`, `DesignatorProgressCategoryTest`.

Full suite saat ini memiliki kegagalan existing pada baseline migration, bootstrap SQLite Auth/Profile, dan generic root test. Laporkan terpisah dari regresi fitur yang sedang dikerjakan.

## 7. Selesai kerja

Sebelum menyerahkan hasil:

- periksa diff hanya berisi perubahan yang diminta;
- sebutkan file utama dan dampak perilaku;
- sebutkan test yang dijalankan dan hasilnya;
- sebutkan kegagalan existing yang tidak disentuh;
- perbarui `HANDOVER_DOMPIS_CONS.md` bila ada perubahan arsitektur, sumber status, migration, event webhook, role access, atau masalah prioritas;
- jangan mengklaim migration/deployment berhasil tanpa bukti dari environment terkait.

