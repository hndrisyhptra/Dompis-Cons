# Paket Handover Dompis Cons

> Snapshot audit: **7 Oktober 2026, Asia/Jakarta**  
> Repository: `/Applications/XAMPP/xamppfiles/htdocs/dompis-cons`  
> Branch saat audit: `main`  
> Commit aplikasi terakhir: `053ed95` — `fix: Approval refrensi BOQ Survey`  
> Kondisi awal working tree saat audit: bersih dan sama dengan `origin/main`.

Dokumen ini adalah pintu masuk utama untuk melanjutkan pengembangan Dompis Cons pada akun Codex baru. Baca juga [`AGENTS.md`](AGENTS.md) sebelum mengubah kode. Dokumen historis lengkap tetap tersedia di [`Claude outputs/ANALISA_REFACTOR_PERSIAPAN.md`](Claude%20outputs/ANALISA_REFACTOR_PERSIAPAN.md), tetapi beberapa klaim database lama di sana sudah dikoreksi oleh audit 7 Oktober 2026 pada dokumen ini.

## 1. Ringkasan Eksekutif

Dompis Cons adalah aplikasi Laravel untuk mengelola deployment PT3/reguler dan PT2 dari import PID/BOQ, assignment pelaksana, survey, pekerjaan lapangan, approval eviden, FI-OGP, verifikasi SDI, sampai Golive. Aplikasi juga mempunyai reporting deployment, timeline, Kurva-S PT3, Main Monitoring, inbox approval, webhook Telegram, dan master data operasional.

Keputusan arsitektur terpenting:

- status operasional kanonik berada pada LOP, bukan project induk;
- PT3 memakai `lops.status_progress`, `lops.sdi_approval_status`, dan `lops.is_golive`;
- PT2 memakai `pt2_lops.status_progress`, `pt2_lops.sdi_approval_status`, dan `pt2_lops.is_golive`;
- satu project dapat mempunyai lebih dari satu LOP; fitur baru harus menggunakan `lop_id` bila tindakannya spesifik LOP;
- histori Survey/BOQ/KML tidak boleh ditimpa atau dihapus ketika ada redesign/re-survey;
- BOQ Survey Tahap terbaru yang selesai menjadi acuan Instalasi dan Finishing; jika belum ada, gunakan BOQ Plan;
- migration ledger database lokal belum konsisten dengan schema fisik. **Jangan menjalankan seluruh migration pending sekaligus.**

## 2. Stack dan Struktur Aplikasi

### 2.1 Stack runtime

| Komponen | Kondisi audit |
|---|---|
| Backend | Laravel `12.59.0` |
| PHP lokal | `8.5.10`; batas Composer minimal `^8.2` |
| Database | MySQL/MariaDB, database lokal `dompis_cons` |
| Frontend | Blade, Tailwind CSS, Alpine.js, Vite |
| Queue | Database queue; event webhook memakai queue `webhooks` |
| Cache/session | Database |
| Spreadsheet/dokumen | PhpSpreadsheet dan PHPWord |
| Route terdaftar | 291 route pada audit ini |
| Skala kode | 39 controller, 49 model, 21 service, 210 Blade, 27 file test |

`.env` lokal memakai `APP_DEBUG=true`. Jangan menyalin konfigurasi ini ke production. Deployment production harus memakai `APP_DEBUG=false`, OPcache, queue worker terkelola, dan cache Laravel yang sesuai.

### 2.2 Alur request

```text
routes/web.php atau routes/api.php
        ↓
middleware auth + role
        ↓
controller
        ↓
service domain / model Eloquent / transaction
        ↓
Blade atau JSON API
        ↓
activity log / notification / webhook / queue bila diperlukan
```

Jangan memindahkan logika domain besar ke Blade. Untuk fitur agregasi atau perhitungan lintas model, gunakan service agar controller dan UI membaca hasil yang sama.

### 2.3 Folder utama

| Lokasi | Fungsi |
|---|---|
| `app/Http/Controllers` | Orkestrasi request PT3, PT2, role, approval, monitoring, webhook |
| `app/Models` | Relasi, cast, helper status/progress, sumber data Eloquent |
| `app/Services` | Domain Survey, Kurva-S, Main Monitoring, approval, timeline, import, webhook |
| `app/Jobs` | Import async dan push webhook eksternal |
| `app/Console/Commands` | Reminder stale, audit/rekonsiliasi, tugas operasional |
| `resources/views` | Blade per role dan flow |
| `database/migrations` | Perubahan schema; wajib diaudit satu per satu |
| `database/schema/mysql-schema.sql` | Baseline schema repository; saat ini ledger-nya belum sinkron dengan seluruh migration baru |
| `tests` | Unit dan feature test domain utama |
| `Claude outputs` | Audit historis dan SOP/buku saku PT2/PT3 |
| `codex-skills/dompis-cons` | Skill portable untuk melanjutkan audit/pengembangan |

## 3. Ringkasan Fitur Aktif

### 3.1 PT3 / reguler

Alur aktif:

1. Inisiasi — Admin import/input PID dan BOQ.
2. Survey — assignment Waspang, map KML, Sesuai/Redesign, tagging/rute, BOQ Survey.
3. Perizinan.
4. Material Delivery.
5. Persiapan Instalasi.
6. Instalasi.
7. Pengukuran.
8. Finishing.
9. FI-OGP Golive.
10. Golive setelah verifikasi SDI dan eviden UIM.

`hold` dan `drop` tetap tersedia. DRM sudah dikeluarkan dari flow aktif; data historis DRM jangan dihapus sembarangan.

Fitur PT3 utama:

- import PID/LOP dan BOQ;
- assignment Admin → Waspang/Mitra;
- Survey dengan KML awal, redesign, histori map, dan re-survey;
- Finalisasi Survey dengan deduplikasi `pair_code`, Simpan Draf, Copy Volume, designator tambahan, dan histori Tahap;
- Perizinan dengan kategori, kronologi, dan eviden;
- eviden Instalasi/Pengukuran/Finishing dan approval Admin;
- FI-OGP draft/submit dengan empat syarat: Capture Valins, PDF ABD & Valid4, KML, Mancore;
- lock dokumen setelah submit;
- verifikasi SDI, upload UIM, dan Golive;
- Timeline PT3;
- Kurva-S per LOP;
- webhook review tahap, verifikasi SDI, Golive, rejection, assignment, dan stale reminder.

### 3.2 PT2

PT2 mendukung satu project/PID dengan banyak LOP. Proses spesifik pekerjaan harus berorientasi `pt2_lop_id`, bukan hanya `pt2_project_id`.

Fitur utama:

- import dan daftar Project ID PT2;
- assignment Admin → Teknisi;
- Survey, eviden pekerjaan, Dismantle, Mancore, dan dokumen terkait;
- approval Admin dan verifikasi SDI;
- Golive PT2;
- BAUT dan LACT;
- Timeline per LOP untuk Admin, Superadmin, Super TIF, Officer, PM, dan TIF;
- Report Deployment PT2 dan monitoring gabungan.

### 3.3 Monitoring dan reporting

- **Main Monitoring** menggantikan nama Approval Center.
- Tab **Monitoring Approval** menampilkan antrean eviden pending.
- Tab **Monitoring Operational** menampilkan aging, bottleneck, belum assign pelaksana, pending approval, summary per Admin/Branch, dan drill-down.
- Menu **Report Deployment** mempunyai tab Report Deployment dan Summary Deployment.
- Detail per staging memakai matrix Branch × Step/Sub-step dengan indikator LOP bergerak/tidak bergerak.
- Admin mempunyai Inbox Approval personal dan popup saat login bila assignment-nya masih mempunyai eviden pending.
- Approval Konstruksi mempunyai tab Menunggu Review, On Progress, dan Selesai dengan definisi pada bagian 5.2.

### 3.4 Master data dan UI

- master Designator mendukung progress category `KABEL`, `TIANG`, `GALIAN`, `OTHER`;
- master stage, kategori kendala, kategori perizinan, package, user/role;
- Data PID dan Data BOQ memakai aksi ikon, tooltip, `rounded-lg`, clean white, serta dark mode;
- menu Master Designator disembunyikan dari role Admin dan tetap tersedia bagi Superadmin;
- desain Waspang memakai primary `#1565D8`, background terang, card putih, tanpa gradient;
- area monitoring/approval menggunakan clean white/slate, dark mode, dan card `rounded-lg`.

## 4. File Utama per Domain

### 4.1 PT3 dan approval konstruksi

- `app/Models/Project.php`
- `app/Models/Lop.php`
- `app/Models/Evidence.php`
- `app/Http/Controllers/ProjectController.php`
- `app/Http/Controllers/WaspangController.php`
- `app/Http/Controllers/SdiController.php`
- `app/Http/Controllers/SdiGoliveController.php`
- `resources/views/admin/evidences/`
- `resources/views/waspang/steps/`
- `tests/Feature/ConstructionApprovalFlowTest.php`
- `tests/Feature/WaspangSurveyWorkflowTest.php`

### 4.2 Survey dan BOQ

- `app/Services/SurveyPreparationService.php`
- `app/Models/BoqItem.php`
- `app/Models/BoqSurveyRound.php`
- `app/Models/BoqSurveyRoundItem.php`
- `resources/views/waspang/partials/survey-workflow.blade.php`
- `resources/views/surveyor/show.blade.php`

### 4.3 PT2

- `app/Models/Pt2Project.php`
- `app/Models/Pt2Lop.php`
- `app/Http/Controllers/AdminPt2Controller.php`
- `app/Http/Controllers/TeknisiPt2Controller.php`
- `app/Services/Pt2TimelineService.php`
- `resources/views/admin/pt2/`
- `resources/views/teknisi/pt2/`
- `resources/views/pt2/timeline.blade.php`
- `tests/Unit/Pt2TimelineServiceTest.php`

### 4.4 Monitoring, reporting, dan performa

- `app/Http/Controllers/ApprovalCenterController.php`
- `app/Services/ApprovalCenterService.php`
- `app/Services/OperationalMonitoringService.php`
- `app/Services/DatabaseSchemaInspector.php`
- `app/Services/DeploymentMovementSummaryService.php`
- `resources/views/approval-center/`
- `resources/views/pm/report_deployment.blade.php`
- `tests/Feature/ApprovalCenterTest.php`
- `tests/Unit/DeploymentMovementSummaryServiceTest.php`

### 4.5 Kurva-S dan timeline

- `app/Services/LopSCurveService.php`
- `app/Services/Pt2TimelineService.php`
- `resources/views/lops/s-curve.blade.php`
- `resources/views/admin/projects/timeline.blade.php`
- `resources/views/pt2/timeline.blade.php`
- `tests/Unit/LopSCurveServiceTest.php`
- `tests/Unit/Pt2TimelineServiceTest.php`

### 4.6 Webhook dan reminder

- `app/Services/TelegramWebhookEventService.php`
- `app/Jobs/PushTelegramWebhookEventJob.php`
- `app/Http/Controllers/Api/TelegramWebhookEventController.php`
- `app/Console/Commands/PublishStaleProjectReminders.php`
- `routes/api.php`
- `routes/console.php`
- `config/services.php`
- `tests/Unit/TelegramWebhookEventServiceTest.php`
- `tests/Feature/StaleProjectReminderCommandTest.php`

Webhook mendukung dua mekanisme sekaligus:

- pull API `/api/webhook/telegram-events` dengan token;
- push async ke receiver eksternal jika konfigurasi push aktif dan URL tersedia.

Queue worker harus aktif agar push berjalan. Komentar lama di `TelegramWebhookEventController` yang menyatakan aplikasi tidak mengirim apa pun sudah tidak sepenuhnya benar karena mekanisme push telah ditambahkan; ini termasuk utang dokumentasi kecil.

## 5. Invariant Bisnis yang Tidak Boleh Dilanggar

### 5.1 Status dan identitas LOP

- Jangan membuat fitur baru yang membaca status utama dari `projects.status_project` atau `pt2_projects.status_project`.
- Gunakan status LOP kanonik meskipun kolom status parent masih ada secara fisik pada database lokal.
- Jangan menganggap satu project selalu mempunyai satu LOP. Relasi `Project::lop()` masih dipertahankan untuk kompatibilitas lama; gunakan `Project::lops()` atau `lop_id` untuk fitur baru.
- Transisi PT3 sebaiknya melalui mekanisme model/service yang juga memperbarui histori, bukan update mentah dari controller/Blade.
- `status_progress_before_hold` tidak boleh dihapus karena dipakai untuk kembali dari Hold/Drop.

### 5.2 Semantik tab Approval Konstruksi

- **Menunggu Review**: belum ada satu pun eviden project yang berstatus `approved`.
- **On Progress**: minimal satu eviden sudah approved, tetapi masih ada eviden belum approved atau belum seluruh LOP Golive.
- **Selesai**: seluruh eviden approved dan seluruh LOP terkait mempunyai `status_progress=golive` serta `is_golive=1`.
- Search dan filter harus tetap tunduk pada tab aktif.

### 5.3 BOQ Survey, Instalasi, dan Finishing

- `Project::materialProgressItems()` adalah sumber bersama untuk daftar material Instalasi dan Finishing.
- Pilih `boq_survey_rounds` berstatus `completed` dengan `round_number` terbaru.
- Volume referensi berasal dari `boq_survey_round_items.quantity_survey`.
- Bila tidak ada round Survey selesai, gunakan `boq_items.quantity_plan`.
- Jangan menggunakan `quantity_actual` sebagai Volume Survey; kolom itu khusus realisasi Instalasi.
- Pasangan M/J dengan `pair_code` sama dihitung atau ditampilkan sekali sesuai konteks bisnis.

### 5.4 FI-OGP dan Golive

- Draft masih dapat diubah/hapus/upload ulang.
- Submit hanya aktif setelah empat kategori wajib lengkap.
- Setelah submit, dokumen terkunci dan menunggu SDI.
- Golive belum final hanya karena FI-OGP selesai; perlu verifikasi SDI/eviden UIM dan flag LOP Golive.

### 5.5 UI dan akses

- Pertahankan allow-list role pada route; menyembunyikan menu bukan pengganti middleware.
- PM/TIF umumnya monitoring/read-only, kecuali ada kebutuhan eksplisit.
- Jangan menambah gradient pada UI clean white yang sudah distandardisasi.
- Card utama pada area terbaru memakai `rounded-lg`; dark mode harus tetap terbaca pada layout yang mendukungnya.

## 6. Perubahan Terakhir

### 6.1 1 Oktober 2026 — commit `053ed95`

- Approval Instalasi dan Finishing Admin diselaraskan dengan BOQ Survey Tahap terbaru, fallback BOQ Plan.
- Tampilan Waspang Instalasi dan Finishing memakai sumber volume yang sama.
- Label UI menjelaskan apakah volume berasal dari BOQ Survey atau BOQ Plan.
- Tab Approval Konstruksi diperketat sesuai definisi bisnis pada bagian 5.2, termasuk project multi-LOP.
- Pencarian tidak lagi mencampur data antar-tab.
- Card Approval, Instalasi, Finishing, dan ringkasan Timeline PT2/PT3 distandardisasi menjadi `rounded-lg`.
- Test regresi ditambahkan ke `ConstructionApprovalFlowTest`.

### 6.2 30 September 2026 — commit `2335abf`

- Event webhook setiap tahap PT3/PT2 meminta review kepada Admin yang melakukan assignment.
- Event `sdi_verification_requested` meminta SDI melakukan verifikasi Golive.
- Event `project_golive` memberi tahu Waspang/Teknisi setelah Golive.
- `project_stale_reminder` PT3 menggunakan due date dari engine Kurva-S dan dikirim ke Admin assigner, Waspang, dan role PM.
- SOP/buku saku end-to-end PT3/PT2 dibuat dalam format Markdown, DOCX, dan PDF.
- Copy Volume Finalisasi Survey dan nama Tahap Survey ikut diselaraskan pada rangkaian perubahan ini.

Artefak SOP:

- `Claude outputs/SOP_BUKU_SAKU_FLOW_DOMPIS_CONS_PT3_PT2_2026-09-28.md`
- `Claude outputs/SOP_BUKU_SAKU_FLOW_DOMPIS_CONS_PT3_PT2_2026-09-28.docx`
- `Claude outputs/SOP_BUKU_SAKU_FLOW_DOMPIS_CONS_PT3_PT2_2026-09-28.pdf`

### 6.3 27 September 2026 — commit `6e1400f`

- optimasi query Dashboard Admin, Project list, Program, Main Monitoring, Approval Center, dan halaman PT2;
- `DatabaseSchemaInspector` ditambahkan untuk menghindari inspeksi schema berulang;
- index performa ditambahkan melalui migration spesifik dan sudah tercatat sebagai batch 31;
- asset berat tidak lagi dimuat global pada seluruh layout;
- kompresi/cache browser ditambahkan di `.htaccess`;
- payload awal Project PT2 dipangkas dengan initial render terbatas.

### Audit performa 7 Desember 2026

- Approval Konstruksi menghitung jumlah eviden per status di database. Ringkasan daftar memakai tahap LOP dan tahap sebelum Hold/Drop. Jalur lengkap tetap dipakai untuk data historis tanpa urutan tahap dan detail review.
- Pada 10 baris pertama, benchmark MySQL lokal mencatat Menunggu Review **63 → 26 query** dan On Progress **39 → 10 query**. Jumlah proyek di ketiga tab pada sampel tetap sama.
- Summary Deployment memakai satu pengambilan data LOP untuk total Branch dan posisi staging. Payload HTML saat diuji pada 1.682 LOP turun dari **804 KB menjadi 576 KB**. Matrik staging baru dirakit ketika mode Staging dipilih.
- Reminder PT3 membaca jadwal target dalam batch tanpa memuat eviden, log aktivitas, dan checklist realisasi. Pengecekan pengiriman ulang memakai rentang waktu satu hari.
- Layout Admin memuat skrip halaman sekali. Chart.js, TomSelect, jQuery, dan Select2 hanya dimuat di halaman yang memerlukannya.

### Audit performa 8 Desember 2026

Inventaris mencakup 291 route, 129 file PHP di `app/`, 210 Blade, konfigurasi, skrip frontend, dan worker Python. Pemeriksaan statis memetakan operasi query, pembacaan relasi dalam loop, materialisasi koleksi, dan jalur I/O. Benchmark runtime dipilih untuk jalur yang memiliki bottleneck teramati. Angka MySQL di bawah berasal dari sampel lokal, dan uji GIS memakai data sintetis untuk pengukuran algoritme.

| Area | Hasil audit dan perubahan |
|---|---|
| Dashboard Teknisi PT2 | Statistik 44 LOP dan waktu update terakhir menghasilkan angka yang sama dengan **49 → 2 query**. Mancore memakai `EXISTS` dan update eviden memakai `MAX`. |
| Project PT2 Admin | Ringkasan tetap mencakup 311 LOP. Saat 75 LOP terlihat, detail BOQ yang dibaca turun dari **1.182 → 208 item**. |
| Tracking PT3 | Untuk 723 aktivitas, halaman pertama turun dari **115 → 37 query** dan **2,57 MB → 221 KB HTML**. Riwayat tersedia 30 entri per halaman dan ringkasan tahap tetap membaca keseluruhan histori. |
| Dashboard Waspang dan Inbox Admin PT3 | Dashboard menghitung kartu di controller serta mengindeks eviden per item BOQ. Inbox memakai posisi tahap untuk penyaringan, dengan hitungan pending dan detail teknisi untuk proyek pada halaman aktif. |
| SDI | Matriks mengambil agregat Branch dari SQL. Drill-down membatasi Branch dan Golive pada query yang sama. |
| Import dan Survey | Import BOQ memakai customer yang sudah diverifikasi ketika memetakan header. Snapshot Survey selesai dipindahkan ke `INSERT … SELECT`. Lookup harga dan revisi eviden yang berulang dikurangi. |
| Ekspor dan eviden | PID PT3 dan PT2 memakai cursor. Ekspor BOQ membentuk worksheet XLSX bertahap dan berhasil menulis **16.106 baris dengan peak PHP 30 MiB**. Percobaan sebelumnya gagal pada batas 128 MiB. ZIP memakai file sementara terpisah per unduhan dan berhasil diuji dengan 14 eviden. |
| GIS/CAD | Pengelompokan 4.500 titik sintetis turun dari sekitar **3,9 detik → 7 ms**, dengan kelompok dan urutan hasil yang sama. File DXF contoh berhasil dibuka ulang. |
| Queue | Nilai bawaan `retry_after` koneksi database menjadi 1.200 detik untuk job import dengan timeout 900 detik. Konfigurasi lokal sudah memakai 1.200 detik. |

Verifikasi akhir mencatat 58 tes terkait lulus dengan 276 assertion. Build frontend, kompilasi Blade, dan pemeriksaan PHP lulus. Seluruh suite mencatat 78 lulus dan 25 gagal pada baseline migration, bootstrap SQLite Auth/Profile, dan test root yang mengharapkan HTTP 200.

Perubahan ini tidak membutuhkan migrasi. Profil beban serentak di produksi belum dilakukan. Beberapa jalur yang masih perlu pengukuran volume besar adalah approval massal, upload paralel, impor master CSV, dan antrean worker saat beberapa impor berjalan bersamaan. Ledger dan baseline migration masih perlu rekonsiliasi terpisah. Dua file lokal di `database/migrations/` yang tidak bertipe migration tetap berada di working tree.

## 7. Status Database dan Migration — Risiko Prioritas

### 7.1 Kondisi yang diverifikasi 7 Oktober 2026

`MIGRATIONS_FROZEN` tidak diset pada `.env`, sehingga memakai default `false`. Freeze guard tersedia, tetapi saat ini tidak aktif.

Hasil `php artisan migrate:status` menunjukkan banyak migration berstatus **Pending**, walaupun sebagian besar struktur fisiknya sudah ada. Contoh penting:

- tabel `boq_survey_rounds` ada dan migration pembuatnya tercatat Ran;
- index performa 27 September tercatat Ran batch 31;
- beberapa migration pembuat tabel/role/webhook lama masih Pending di ledger walaupun tabel/kolomnya ada;
- `2026_09_10_121000_drop_legacy_project_status_columns` masih Pending dan efeknya memang belum diterapkan penuh;
- `2026_09_17_020000_backfill_pt2_lops_status_progress_terms` masih Pending.

Inspeksi fisik membuktikan:

- `projects` masih mempunyai `status`, `status_project`, `sdi_approval_status`, `is_golive`, `golive_evidence_path`, dan `golive_at`;
- `pt2_projects` masih mempunyai `status`, `status_project`, `sdi_approval_status`, dan `is_golive`;
- status kanonik LOP dan index performa sudah ada pada `lops`;
- baseline repository mencatat 54 migration, sedangkan ledger database lokal tidak sama dengan baseline tersebut.

Kesimpulan: kode aplikasi sudah diarahkan ke status LOP, tetapi cleanup kolom parent belum selesai secara fisik pada database lokal. Dokumen audit lama yang menyatakan kolom parent sudah dihapus tidak sesuai dengan snapshot database 7 Oktober 2026.

### 7.2 Aturan wajib sebelum migration

1. Jangan menjalankan `php artisan migrate` tanpa daftar migration yang akan dieksekusi.
2. Ambil backup database dan catat jumlah row/orphan.
3. Jalankan `php artisan migrate:status`.
4. Audit schema fisik memakai `php artisan db:table <nama_tabel>` atau query `information_schema` read-only.
5. Bandingkan migration dengan `database/schema/mysql-schema.sql` dan `MigrationLedgerReconciler`.
6. Pisahkan tiga kondisi: benar-benar belum diterapkan, sudah ada fisik tetapi ledger hilang, dan signature berbeda/blocked.
7. Untuk ledger-only reconciliation, aktifkan freeze dan jalankan dry-run `database:reconcile-migration-ledger` terlebih dahulu. Jangan memakai `--apply` tanpa review hasil dan backup.
8. Untuk migration perubahan data/drop kolom, buat preflight guard, path spesifik, dan rencana rollback.
9. Setelah deploy kode queue/job, restart queue worker.

Jangan memakai `migrate:fresh`, `db:wipe`, rollback massal, atau reset database pada data operasional.

## 8. Status Masalah dan Utang Teknis

| Prioritas | Status | Masalah / risiko | Arahan |
|---|---|---|---|
| P0 | Terbuka | Ledger migration live, baseline, dan schema fisik tidak selaras | Audit migration satu per satu; jangan migrate massal |
| P0 | Terbuka | Kolom status project induk masih ada secara fisik walau kode memakai LOP | Jangan kembali memakai kolom parent; selesaikan cleanup hanya setelah rekonsiliasi dan backup |
| P1 | Terbuka | `DatabaseSchemaBaselineTest` tidak memuat migration baru setelah baseline lama | Perbarui baseline/expected ledger lewat pekerjaan database terpisah |
| P1 | Existing | Test Auth/Profile SQLite gagal karena migration lama mengubah `evidences` sebelum tabel tersedia | Perbaiki bootstrap fixture/schema test; jangan ubah produksi hanya demi generic Breeze test |
| P1 | Existing | Test contoh `/` mengharapkan 200, aplikasi sebenarnya redirect 302 | Sesuaikan test dengan kontrak route aktual |
| P1 | Risiko data | Eviden PT3 lama belum selalu mempunyai `lop_id`; sebagian atribusi masih lewat project/BOQ/activity | Fitur baru harus spesifik LOP dan menambahkan jejak relasi yang eksplisit |
| P1 | Kompatibilitas | Banyak jalur lama masih memakai relasi singular `Project::lop()` | Audit setiap fitur baru untuk project multi-LOP |
| P1 | Operasional | Push webhook bergantung pada queue worker | Pastikan worker queue `webhooks` aktif dan dimonitor |
| P2 | Data | Kurva-S tidak dapat dihitung bila `start_tgl`, permit category, atau mapping Branch/STO belum lengkap | Jangan membuat tanggal fallback tersembunyi; tampilkan kualitas data |
| P2 | Dokumentasi | Komentar controller webhook masih menggambarkan pull-only | Selaraskan komentar tanpa mengubah kontrak API |
| P2 | Operasional | Local `APP_DEBUG=true` | Production wajib false dan cache/OPcache aktif |

## 9. Status Pengujian 7 Oktober 2026

### 9.1 Hasil keseluruhan

- `npm run build`: **lulus**.
- Bundle: CSS sekitar 156 KB (22,67 KB gzip), JS sekitar 90 KB (33,15 KB gzip).
- `php artisan test`: **73 lulus, 25 gagal, 313 assertions**.

Kegagalan full suite yang dikenal:

- 1 kegagalan baseline migration karena daftar ledger baseline belum diperbarui;
- rangkaian Auth/Profile/Registration gagal pada SQLite memory karena migration legacy `add_updated_at_to_evidences` berjalan ketika tabel `evidences` belum ada;
- `Feature/ExampleTest` mengharapkan HTTP 200 pada `/`, tetapi aplikasi mengembalikan redirect 302.

Suite domain utama yang lulus pada full run:

- Approval Center/Main Monitoring;
- Approval Konstruksi;
- Survey Waspang;
- Kurva-S;
- Timeline PT2;
- webhook dan stale reminder;
- Report Deployment route;
- Master Data UI;
- kategori GALIAN;
- state FI-OGP draft/submit.

### 9.2 Perintah verifikasi minimum setelah perubahan

```bash
php -l path/ke/file.php
php artisan view:cache
php artisan test --filter=NamaTestTerkait
npm run build
git diff --check
```

Untuk perubahan alur approval/survey, jalankan minimal:

```bash
php artisan test --filter=ConstructionApprovalFlowTest
php artisan test --filter=WaspangSurveyWorkflowTest
php artisan test --filter=ApprovalCenterTest
```

Untuk perubahan webhook/Kurva-S:

```bash
php artisan test --filter=TelegramWebhookEventServiceTest
php artisan test --filter=StaleProjectReminderCommandTest
php artisan test --filter=LopSCurveServiceTest
```

## 10. Panduan Audit Sebelum Memperbaiki atau Menambah Fitur

### Tahap A — Snapshot dan batas perubahan

1. Baca `AGENTS.md`, dokumen ini, lalu bagian relevan dari audit historis.
2. Jalankan `git status --short`, `git log -10 --oneline`, dan `git diff`.
3. Jangan membersihkan perubahan user atau file yang tidak terkait.
4. Tentukan flow: PT3 atau PT2; role; project-level atau LOP-level; read-only atau mutation.

### Tahap B — Trace end-to-end

1. Temukan route dan middleware role.
2. Temukan controller action.
3. Telusuri service/model yang menjadi sumber keputusan.
4. Periksa query dan relasi multi-LOP.
5. Periksa Blade desktop/mobile/dark mode yang memakai data tersebut.
6. Periksa activity log, notifikasi, webhook, dan queue yang harus ikut berubah.
7. Cari test existing sebelum menambah test baru.

Gunakan pencarian berdasarkan nama route, status code, evidence type, dan nama kolom. Jangan mengandalkan nama tampilan saja.

### Tahap C — Audit data dan schema

1. Gunakan operasi read-only dahulu.
2. Bandingkan model `$fillable`/casts/relasi dengan schema fisik.
3. Untuk perubahan status, pastikan sumbernya LOP.
4. Untuk BOQ, pastikan pembatas `project_id` dan `lop_id` benar.
5. Untuk migration, ikuti aturan bagian 7.2.

### Tahap D — Implementasi

1. Jadikan satu helper/service sebagai sumber aturan yang dipakai Admin dan Waspang.
2. Gunakan transaction untuk perubahan multi-tabel.
3. Pertahankan histori dan audit trail.
4. Terapkan authorization pada route/controller, bukan hanya UI.
5. Hindari query di dalam loop Blade dan eager-load hanya kolom/relasi yang diperlukan.

### Tahap E — Verifikasi dan handover

1. Uji happy path, fallback, multi-LOP, role ditolak, status pending/rejected, dan data legacy.
2. Kompilasi Blade dan build frontend jika UI berubah.
3. Jalankan `git diff --check`.
4. Catat test yang lulus dan kegagalan existing secara terpisah.
5. Perbarui bagian “Perubahan Terakhir” atau “Status Masalah” dokumen ini bila keputusan arsitektur berubah.

## 11. Panduan Memindahkan ke Akun Codex Baru

1. Pastikan repository dan file tersembunyi/artefak berikut ikut dipindahkan atau tersedia dari Git:
   - `AGENTS.md`
   - `HANDOVER_DOMPIS_CONS.md`
   - `codex-skills/dompis-cons/`
   - `Claude outputs/ANALISA_REFACTOR_PERSIAPAN.md`
   - SOP PT2/PT3 di `Claude outputs/`.
2. Buka repository sebagai project pada akun baru.
3. Instruksikan Codex baru membaca `AGENTS.md` dan `HANDOVER_DOMPIS_CONS.md` sebelum perubahan pertama.
4. Untuk memasang skill secara personal, salin folder `codex-skills/dompis-cons` ke direktori skills akun Codex baru, atau gunakan folder tersebut sebagai sumber instalasi skill.
5. Restart Codex setelah instalasi skill bila skill belum muncul.
6. Mulai prompt dengan `$dompis-cons` saat meminta audit/perbaikan fitur ini.
7. Jangan menyalin `.env`, token, kredensial database, atau URL webhook privat ke chat atau repository.

## 12. Prompt Awal yang Disarankan pada Akun Baru

```text
Gunakan $dompis-cons. Baca AGENTS.md dan HANDOVER_DOMPIS_CONS.md terlebih dahulu.
Audit working tree dan perubahan terakhir tanpa mengubah database. Setelah itu
lanjutkan permintaan saya dengan mempertahankan status kanonik di level LOP,
dukungan multi-LOP, histori Survey, role access, dan pengujian regresi terkait.
```
