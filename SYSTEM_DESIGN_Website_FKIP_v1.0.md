# System Design Document
## Website Resmi Fakultas Keguruan dan Ilmu Pendidikan (FKIP)

| Metadata | Nilai |
|---|---|
| Versi | 1.0 |
| Status | In Progress |
| Acuan | PRD v1.2 |
| Tanggal | 7 Desember 2026 |

---

## 1. Pendahuluan

### 1.1 Tujuan
Dokumen ini menjelaskan rancangan teknis awal Website Resmi FKIP sebagai turunan dari kebutuhan pada PRD v1.2. Dokumen menjadi acuan implementasi backend, frontend, database, authorization, dan pengujian.

### 1.2 Prinsip Desain
- Public website dapat diakses tanpa login.
- Dashboard hanya dapat diakses pengguna internal yang terautentikasi.
- Authorization diterapkan pada setiap aksi, bukan sekadar visibilitas menu.
- Konten publik hanya ditampilkan jika statusnya memenuhi aturan publikasi.
- Struktur organisasi mendukung hierarki dinamis.
- Workflow approval berita tercatat dan dapat diaudit.
- Bahasa aplikasi hanya Bahasa Indonesia.

### 1.3 Asumsi dan Batasan
- Framework yang direkomendasikan adalah Laravel 12/13, tetapi pilihan final belum dikonfirmasi.
- Database yang direncanakan adalah MySQL.
- Approval yang telah dikonfirmasi hanya berlaku untuk berita.
- Approval dan publikasi berita dimodelkan sebagai dua tahap sampai klien mengonfirmasi apakah keduanya otomatis.
- Permission Wakil Dekan dan Staf masih perlu dirinci.

## 2. System Context

Sistem terdiri atas dua area utama:

1. **Public Website**: menyajikan informasi fakultas, program studi, berita, pedoman, tautan PMB, dan kontak.
2. **Admin Dashboard**: menyediakan autentikasi dan pengelolaan data bagi Dekan, Wakil Dekan, dan Staf sesuai permission.

Integrasi eksternal yang diketahui:
- Website PMB FKIP melalui tautan/redirect.
- Peta atau layanan lokasi dapat ditambahkan bila klien menyediakan kebutuhan dan sumbernya.

## 3. Aktor Sistem

| Aktor | Deskripsi |
|---|---|
| Public User | Pengunjung tanpa login yang membaca konten publik |
| Dekan | Pengguna internal dengan akses penuh |
| Wakil Dekan | Pengguna internal dengan permission yang diberikan; dapat menyetujui/menolak berita |
| Staf Fakultas | Pengguna internal dengan permission yang diberikan; dapat menyiapkan dan mengajukan berita |

Kelompok calon mahasiswa, mahasiswa, dosen, alumni, masyarakat umum, dan orang tua/wali digabung menjadi Public User karena pola interaksinya sama.

## 4. Use Case Map

### 4.1 Public User
- Melihat homepage.
- Melihat profil fakultas.
- Melihat sejarah.
- Melihat visi dan misi.
- Melihat struktur organisasi.
- Melihat program studi dan detailnya.
- Melihat daftar dan detail berita.
- Mengunduh pedoman.
- Mengakses website PMB.
- Melihat informasi kontak.

### 4.2 Pengguna Internal
**Dekan**
- Login/logout.
- Melihat dashboard.
- Mengelola seluruh modul.
- Mengelola pengguna dan permission.
- Mengajukan berita.
- Meninjau, menyetujui, atau menolak berita.

**Wakil Dekan**
- Login/logout.
- Mengakses dashboard sesuai permission.
- Mengelola modul sesuai permission.
- Mengajukan berita jika memiliki permission.
- Meninjau, menyetujui, atau menolak berita.

**Staf Fakultas**
- Login/logout.
- Mengakses dashboard sesuai permission.
- Mengelola modul sesuai permission.
- Menyiapkan dan mengajukan berita.
- Tidak memiliki hak approval secara default.

## 5. Use Case Specification

### UC-01 Melihat Informasi Fakultas
- **Aktor:** Public User
- **Precondition:** Website dapat diakses.
- **Main Flow:**
  1. Pengunjung membuka website.
  2. Sistem menampilkan homepage.
  3. Pengunjung memilih menu informasi fakultas.
  4. Sistem menampilkan konten yang telah dipublikasikan.
- **Alternative:** Jika konten belum tersedia, sistem menampilkan keadaan kosong/informasi yang sesuai.
- **Postcondition:** Informasi publik ditampilkan tanpa autentikasi.

### UC-02 Melihat Program Studi
- **Aktor:** Public User
- **Precondition:** Data program studi tersedia dan berstatus tampil.
- **Main Flow:**
  1. Pengunjung membuka menu Program Studi.
  2. Sistem menampilkan daftar program studi.
  3. Pengunjung memilih salah satu program studi.
  4. Sistem menampilkan detail.
- **Postcondition:** Detail program studi dapat dibaca.

### UC-03 Membaca Berita
- **Aktor:** Public User
- **Precondition:** Terdapat berita berstatus Published.
- **Main Flow:**
  1. Pengunjung membuka halaman berita.
  2. Sistem mengambil berita yang dipublikasikan.
  3. Pengunjung memilih berita.
  4. Sistem menampilkan detail berita.
- **Alternative:** Berita yang tidak ditemukan atau tidak berstatus Published tidak ditampilkan.
- **Postcondition:** Pengunjung hanya melihat berita publik.

### UC-04 Mengunduh Pedoman
- **Aktor:** Public User
- **Precondition:** Dokumen tersedia dan berstatus tampil.
- **Main Flow:**
  1. Pengunjung membuka halaman Pedoman.
  2. Sistem menampilkan daftar dokumen.
  3. Pengunjung memilih dokumen.
  4. Sistem mengirim file untuk diunduh.
- **Alternative:** Jika file tidak tersedia, sistem menampilkan pesan yang sesuai.
- **Postcondition:** Dokumen yang diizinkan dapat diunduh.

### UC-05 Login Admin
- **Aktor:** Dekan, Wakil Dekan, Staf
- **Precondition:** Akun telah dibuat dan aktif.
- **Main Flow:**
  1. Pengguna membuka halaman login.
  2. Pengguna memasukkan kredensial.
  3. Sistem memvalidasi kredensial dan status akun.
  4. Sistem membuat sesi autentikasi.
  5. Sistem mengarahkan pengguna ke dashboard sesuai akses.
- **Alternative:** Kredensial salah atau akun tidak aktif, sistem menolak login dan menampilkan pesan aman.
- **Postcondition:** Pengguna terautentikasi atau tetap berada di halaman login.

### UC-06 Mengelola Konten
- **Aktor:** Pengguna internal dengan permission terkait
- **Precondition:** Pengguna telah login dan memiliki permission modul.
- **Main Flow:**
  1. Pengguna membuka modul konten.
  2. Sistem memeriksa permission.
  3. Pengguna membuat, mengubah, atau menghapus data.
  4. Sistem memvalidasi input.
  5. Sistem menyimpan perubahan.
- **Alternative:** Permission tidak ada, validasi gagal, atau data tidak ditemukan; sistem menolak aksi dan memberi umpan balik.
- **Postcondition:** Data berubah sesuai aksi yang diizinkan.

### UC-07 Mengelola Struktur Organisasi
- **Aktor:** Pengguna internal dengan permission organisasi
- **Precondition:** Pengguna telah login dan memiliki permission.
- **Main Flow:**
  1. Pengguna membuka modul struktur organisasi.
  2. Sistem menampilkan data dan hierarki.
  3. Pengguna menambah/mengubah/menghapus entri sesuai permission.
  4. Pengguna menentukan parent/atasan jika diperlukan.
  5. Sistem memvalidasi relasi dan menyimpan data.
  6. Data yang berstatus tampil disajikan di website publik.
- **Alternative:** Relasi parent tidak valid atau berpotensi membentuk siklus; sistem menolak penyimpanan.
- **Postcondition:** Struktur organisasi tersimpan dengan relasi yang valid.

### UC-08 Mengajukan Berita untuk Persetujuan
- **Aktor:** Staf atau pengguna yang memiliki permission submit
- **Precondition:** Pengguna telah login dan memiliki permission membuat/mengajukan berita.
- **Main Flow:**
  1. Pengguna membuat atau membuka draft berita.
  2. Pengguna melengkapi informasi berita.
  3. Sistem memvalidasi data.
  4. Pengguna memilih Ajukan Persetujuan.
  5. Sistem mengubah status menjadi Pending Approval.
  6. Sistem mencatat waktu dan pengaju.
- **Alternative:** Data tidak lengkap, permission tidak ada, atau berita tidak dapat diajukan dari status saat ini.
- **Postcondition:** Berita menunggu review dan belum tampil ke publik.

### UC-09 Menyetujui atau Menolak Berita
- **Aktor:** Dekan atau Wakil Dekan
- **Precondition:** Pengguna telah login, memiliki permission approval, dan berita berstatus Pending Approval.
- **Main Flow:**
  1. Reviewer membuka antrean berita.
  2. Sistem menampilkan berita yang menunggu review.
  3. Reviewer membaca isi berita.
  4. Reviewer memilih Approve atau Reject.
  5. Reviewer dapat mengisi catatan keputusan.
  6. Sistem mencatat keputusan, reviewer, dan timestamp.
  7. Status menjadi Approved atau Rejected.
- **Alternative:** Reviewer tidak memiliki permission, berita sudah diproses, atau data tidak valid; sistem menolak aksi.
- **Postcondition:** Keputusan tersimpan dalam riwayat approval. Publikasi mengikuti proses publish yang nantinya dikonfirmasi.

### UC-10 Mengelola Pengguna
- **Aktor:** Dekan atau pengguna yang diberi permission pengelolaan akun
- **Precondition:** Pengguna telah login dan memiliki permission user management.
- **Main Flow:**
  1. Pengguna membuka modul pengguna.
  2. Sistem memeriksa permission.
  3. Pengguna membuat atau memperbarui akun.
  4. Pengguna menetapkan role/permission sesuai kewenangan.
  5. Sistem memvalidasi dan menyimpan perubahan.
- **Alternative:** Permission tidak ada atau data tidak valid; sistem menolak aksi.
- **Postcondition:** Data pengguna diperbarui dan tercatat.

## 6. Business Rules Teknis

| ID | Aturan |
|---|---|
| TBR-001 | Semua route dashboard memerlukan autentikasi. |
| TBR-002 | Setiap aksi sensitif harus memeriksa permission di server. |
| TBR-003 | Dekan memiliki akses penuh sesuai kebutuhan klien. |
| TBR-004 | Wakil Dekan dan Staf menggunakan permission granular. |
| TBR-005 | Hanya Dekan/Wakil Dekan yang dapat melakukan approval berita. |
| TBR-006 | Berita Draft/Pending Approval/Revision Required/Rejected/Approved tidak otomatis dianggap publik. |
| TBR-007 | Hanya berita Published yang dapat diambil oleh query halaman publik. |
| TBR-008 | Keputusan approval menyimpan reviewer, keputusan, waktu, dan catatan bila ada. |
| TBR-009 | Relasi organisasi harus mencegah parent yang tidak valid dan siklus hierarki. |
| TBR-010 | Website menggunakan Bahasa Indonesia saja. |

## 7. Activity Diagrams

Diagram berikut menggunakan Mermaid flowchart untuk merepresentasikan alur aktivitas. Ini adalah representasi alur kerja, bukan notasi swimlane UML formal.

### 7.1 Authentication dan Authorization

```mermaid
flowchart TD
    A([Mulai]) --> B[Pengguna membuka halaman login]
    B --> C[Masukkan email/username dan password]
    C --> D{Kredensial valid dan akun aktif?}
    D -- Tidak --> E[Tampilkan pesan gagal]
    E --> C
    D -- Ya --> F[Buat sesi autentikasi]
    F --> G[Pengguna membuka dashboard]
    G --> H{Memiliki permission untuk aksi?}
    H -- Tidak --> I[Tolak akses]
    H -- Ya --> J[Jalankan aksi]
    I --> K([Selesai])
    J --> K
```

### 7.2 Content Management

```mermaid
flowchart TD
    A([Mulai]) --> B[Pengguna login]
    B --> C[Pilih modul konten]
    C --> D{Memiliki permission modul dan aksi?}
    D -- Tidak --> E[Tolak akses]
    D -- Ya --> F[Pilih tambah, ubah, atau hapus]
    F --> G[Isi atau konfirmasi data]
    G --> H[Validasi input]
    H --> I{Valid?}
    I -- Tidak --> J[Tampilkan kesalahan validasi]
    J --> G
    I -- Ya --> K[Simpan perubahan]
    K --> L[Catat metadata perubahan]
    L --> M([Selesai])
    E --> M
```

### 7.3 News Approval Workflow

```mermaid
flowchart TD
    A([Mulai]) --> B[Staf membuat berita]
    B --> C[Simpan sebagai Draft]
    C --> D{Berita siap diajukan?}
    D -- Tidak --> B
    D -- Ya --> E[Ajukan untuk persetujuan]
    E --> F[Status Pending Approval]
    F --> G[Dekan atau Wakil Dekan melakukan review]
    G --> H{Keputusan reviewer}
    H -- Perlu revisi --> I[Status Revision Required]
    I --> B
    H -- Tolak --> J[Status Rejected]
    H -- Setujui --> K[Status Approved]
    K --> L{Mekanisme publikasi}
    L -- Publish terpisah --> M[Pengguna berwenang melakukan publish]
    L -- Otomatis setelah approval --> N[Sistem menerbitkan berita]
    M --> O[Status Published]
    N --> O
    O --> P[Berita tampil pada website publik]
    J --> Q([Selesai])
    P --> Q
```

**Catatan:** Cabang otomatis vs publish terpisah masih merupakan keputusan terbuka. Implementasi final harus mengikuti keputusan klien. Jika penulis boleh mengajukan berita, tetapi tidak boleh menyetujui berita sendiri, aturan pemisahan tugas perlu diterapkan pada server.

## 8. Rancangan ERD Awal

### 8.1 Daftar Entitas

| Entitas | Fungsi |
|---|---|
| users | Akun pengguna internal |
| roles | Definisi role |
| permissions | Definisi permission granular |
| role_permissions | Relasi role dan permission |
| faculty_profiles | Profil fakultas |
| histories | Riwayat/sejarah fakultas |
| visions_missions | Visi dan misi |
| organizations | Struktur organisasi hierarkis |
| study_programs | Data program studi |
| news | Konten berita dan status publikasi |
| categories | Kategori berita |
| guidelines | Dokumen pedoman |
| media | Metadata file/media |
| content_approvals | Riwayat keputusan approval |
| settings | Konfigurasi website |

### 8.2 Relasi Konseptual

- `roles` memiliki banyak `users` jika satu akun hanya memiliki satu role; bila multi-role diperlukan, gunakan pivot `user_roles`.
- `roles` memiliki banyak `permissions` melalui `role_permissions`.
- `organizations` memiliki relasi parent-child ke tabelnya sendiri melalui `parent_id`.
- `categories` memiliki banyak `news`.
- `news` memiliki banyak `content_approvals`.
- `users` dapat membuat banyak `news`.
- `users` dapat membuat banyak keputusan pada `content_approvals`.
- `media` dapat direferensikan oleh modul berita, pedoman, profil, atau organisasi sesuai desain final.

### 8.3 Mermaid ER Diagram (Konseptual)

```mermaid
erDiagram
    ROLES ||--o{ USERS : assigns
    ROLES ||--o{ ROLE_PERMISSIONS : has
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : grants
    USERS ||--o{ NEWS : authors
    CATEGORIES ||--o{ NEWS : categorizes
    NEWS ||--o{ CONTENT_APPROVALS : has_history
    USERS ||--o{ CONTENT_APPROVALS : reviews
    ORGANIZATIONS o|--o{ ORGANIZATIONS : parent_child
    MEDIA ||--o{ NEWS : featured_media
    MEDIA ||--o{ GUIDELINES : document_media

    ROLES {
      bigint id PK
      string name
    }
    USERS {
      bigint id PK
      bigint role_id FK
      string name
      string email
      string password
      boolean is_active
    }
    PERMISSIONS {
      bigint id PK
      string name
      string description
    }
    ROLE_PERMISSIONS {
      bigint role_id FK
      bigint permission_id FK
    }
    CATEGORIES {
      bigint id PK
      string name
      string slug
    }
    NEWS {
      bigint id PK
      bigint author_id FK
      bigint category_id FK
      bigint featured_media_id FK
      string title
      string slug
      text body
      string status
      datetime published_at
    }
    CONTENT_APPROVALS {
      bigint id PK
      bigint news_id FK
      bigint reviewer_id FK
      string decision
      text note
      datetime decided_at
    }
    ORGANIZATIONS {
      bigint id PK
      bigint parent_id FK
      string position
      string person_name
      int sort_order
      boolean is_visible
    }
    MEDIA {
      bigint id PK
      string file_path
      string mime_type
      bigint file_size
    }
    GUIDELINES {
      bigint id PK
      bigint media_id FK
      string title
      boolean is_visible
    }
```

**Catatan ERD:** Diagram ini masih konseptual. Relasi satu-role atau multi-role, pemakaian media polymorphic, kolom audit, soft delete, serta detail tabel konten akan diputuskan pada tahap Database Design. Jangan membuat migration final hanya dari diagram awal ini.

## 9. Rancangan Arsitektur Sistem

### 9.1 Rekomendasi Arsitektur
Untuk kebutuhan website institusional dengan dashboard internal, pendekatan awal yang sederhana dan mudah dirawat adalah **Monolithic Layered Architecture** menggunakan Laravel.

Lapisan:
1. Presentation Layer: Blade, Tailwind CSS, komponen UI.
2. Application Layer: Controller, Form Request, service/use-case bila kompleks.
3. Domain/Authorization Layer: Model, Policy, Gate, aturan bisnis.
4. Data Access Layer: Eloquent ORM dan query database.
5. Infrastructure Layer: MySQL, file storage, logging, cache, backup.

### 9.2 Diagram Konteks Arsitektur

```mermaid
flowchart TD
    Visitor[Public User] --> Web[Public Website]
    Admin[Internal User] --> Dashboard[Admin Dashboard]
    Web --> App[Laravel Application]
    Dashboard --> App
    App --> Auth[Authentication and Authorization]
    App --> Logic[Application and Domain Logic]
    Logic --> ORM[Eloquent ORM]
    ORM --> DB[(MySQL)]
    App --> Storage[File Storage]
    Web --> PMB[External PMB Website]
```

### 9.3 Modul Aplikasi
- Authentication
- Dashboard
- User & Role Management
- Permission Management
- Faculty Profile
- History
- Vision & Mission
- Organization
- Study Programs
- News
- News Approval
- Guidelines
- Media/File Management
- Contact & Settings

### 9.4 Usulan Struktur Direktori Laravel

```text
app/
├── Http/
│   ├── Controllers/
│   │   ├── Public/
│   │   └── Admin/
│   ├── Requests/
│   └── Middleware/
├── Models/
├── Policies/
├── Services/
└── Enums/

resources/
├── views/
│   ├── public/
│   ├── admin/
│   ├── layouts/
│   └── components/
└── css/

database/
├── migrations/
├── seeders/
└── factories/

routes/
├── web.php
└── console.php

storage/
└── app/
```

Struktur ini adalah usulan awal dan dapat disesuaikan dengan kompleksitas aplikasi. Tidak perlu membuat service class untuk setiap CRUD sederhana tanpa alasan.

## 10. Database Design: Prinsip Awal

- Gunakan primary key konsisten.
- Gunakan foreign key untuk integritas relasi.
- Tambahkan unique index untuk email dan slug yang harus unik.
- Index kolom yang sering digunakan untuk filter, misalnya status dan published_at pada berita.
- Gunakan timestamp `created_at` dan `updated_at`.
- Pertimbangkan `deleted_at` untuk soft delete pada konten yang perlu pemulihan.
- Simpan file di storage, sedangkan database menyimpan metadata dan path.
- Simpan riwayat approval secara append-only sejauh memungkinkan agar jejak keputusan tidak hilang.
- Validasi siklus pada struktur organisasi ketika menggunakan `parent_id`.

Detail tipe data, panjang kolom, constraint, dan index ditetapkan pada dokumen Database Design.

## 11. Rancangan UI/UX

### 11.1 Public Website
Halaman:
- Homepage
- Profil Fakultas
- Sejarah
- Visi dan Misi
- Struktur Organisasi
- Program Studi
- Detail Program Studi
- Daftar Berita
- Detail Berita
- Pedoman
- Kontak Kami

Prinsip:
- Navigasi konsisten.
- Responsive layout.
- Tipografi dan warna mengikuti identitas visual resmi FKIP.
- Konten mudah dibaca.
- CTA PMB terlihat jelas tanpa membuat sistem PMB internal.

### 11.2 Admin Dashboard
Halaman:
- Login
- Dashboard Overview
- Manajemen Profil/Informasi
- Manajemen Struktur Organisasi
- Manajemen Program Studi
- Manajemen Berita
- Antrean Approval
- Manajemen Pedoman
- Manajemen Pengguna
- Manajemen Permission
- Pengaturan Website

Prinsip:
- Menu ditampilkan sesuai permission.
- Server tetap memvalidasi permission setiap aksi.
- Form memiliki validasi dan pesan kesalahan.
- Status konten dan berita terlihat jelas.
- Aksi destruktif memerlukan konfirmasi.

## 12. Security Design

- Gunakan hashing password bawaan Laravel.
- Gunakan CSRF protection pada form.
- Validasi input melalui Form Request atau mekanisme setara.
- Escape output dan hindari render HTML mentah tanpa sanitasi.
- Terapkan authorization melalui middleware, Policy, atau Gate.
- Batasi percobaan login dan gunakan pesan error yang tidak membocorkan detail.
- Validasi MIME type, ekstensi, ukuran, dan nama file upload.
- Simpan file sensitif di lokasi non-public dan layani melalui route berizin.
- Gunakan HTTPS pada production.
- Simpan secret di environment variables, bukan repository.
- Lakukan backup database dan file serta uji proses restore.

## 13. Deployment Design (Awal)

Komponen production yang diperkirakan:
- Web server (Nginx/Apache)
- PHP runtime yang kompatibel
- Laravel application
- MySQL database
- Storage untuk file upload
- HTTPS certificate
- Scheduled backup dan monitoring dasar

Detail hosting, domain, CI/CD, kapasitas server, dan strategi backup menunggu keputusan klien/penyedia infrastruktur.

## 14. Traceability: PRD ke System Design

| Kebutuhan PRD | Bagian System Design |
|---|---|
| FR-001–011 Authentication/Authorization | UC-05, UC-10, Activity 7.1, Security Design |
| FR-012–019 Homepage | UC-01, UI/UX |
| FR-020–023 Profil/Sejarah/Visi Misi | UC-01, modul konten |
| FR-024–031 Organisasi | UC-07, ERD organizations |
| FR-032–037 Program Studi | UC-02, modul study programs |
| FR-038–049 Berita dan approval | UC-03, UC-08, UC-09, Activity 7.3, ERD news |
| FR-050–056 Pedoman | UC-04, ERD guidelines/media |
| FR-057–059 PMB | System Context, UI/UX |
| FR-060–063 Kontak | UI/UX dan modul settings |
| FR-064–073 Workflow/audit | UC-08, UC-09, TBR, content_approvals |

## 15. Open Decisions

| No. | Keputusan | Rekomendasi sementara | Status |
|---|---|---|---|
| 1 | Approval konten selain berita | Jangan diberlakukan sebelum diminta klien | Pending |
| 2 | Wakil Dekan mengelola akun | Tidak secara default; permission eksplisit | Pending |
| 3 | Staf menghapus konten | Permission eksplisit | Pending |
| 4 | Penulis menyetujui berita sendiri | Larang self-approval | Pending |
| 5 | Approval otomatis publish? | Pisahkan Approved dan Published | Pending |
| 6 | Perubahan berita terbit perlu review ulang? | Terapkan review ulang untuk perubahan signifikan | Pending |
| 7 | Organisasi perlu foto? | Opsional | Pending |
| 8 | Role tunggal atau multi-role | Mulai satu role per akun kecuali klien butuh multi-role | Pending |
| 9 | Framework dan versi final | Laravel 12/13 direkomendasikan | Pending |
| 10 | URL PMB, domain, hosting | Minta data resmi dari klien | Pending |

## 16. System Design Progress

| No. | Komponen | Status | Catatan |
|---|---|---|---|
| 1 | Use Case Map/Diagram | Completed (Draft) | Aktor dan interaksi utama teridentifikasi |
| 2 | Use Case Specification | Completed (Draft) | 10 use case utama |
| 3 | Business Rules | Completed (Draft) | Aturan sistem awal |
| 4 | Traceability Matrix | Completed (Draft) | FR dipetakan ke use case/desain |
| 5 | Activity Diagram | Completed (Draft) | Authentication, content CRUD, news approval |
| 6 | ERD | Completed (Conceptual Draft) | Belum menjadi skema final |
| 7 | System Architecture | Completed (Initial Draft) | Monolithic layered Laravel direkomendasikan |
| 8 | Database Design | Not Started | Detail tabel dan constraint |
| 9 | UI/UX Wireframe | Not Started | Halaman publik dan dashboard |
| 10 | API Design | Conditional | Hanya jika dibutuhkan integrasi/API terpisah |
| 11 | Deployment Design | Initial Draft | Infrastruktur production belum ditentukan |

## 17. Next Steps

1. Konfirmasi open decisions yang memengaruhi workflow dan model data.
2. Finalisasi ERD berdasarkan keputusan role, approval, dan media.
3. Susun Database Design lengkap dan migration plan.
4. Buat wireframe public website dan dashboard.
5. Finalisasi arsitektur dan struktur repository.
6. Lakukan design review terhadap PRD.
7. Setelah rancangan disetujui, mulai implementation planning dan development.

## 18. Definition of Done

System Design dapat dinyatakan siap implementasi apabila:
- [ ] Use case dan alur aktivitas telah direview.
- [ ] Workflow berita telah disetujui klien.
- [ ] Role dan permission telah ditentukan.
- [ ] ERD final telah direview.
- [ ] Database schema dan constraint telah didefinisikan.
- [ ] Arsitektur aplikasi dan struktur modul telah ditetapkan.
- [ ] Wireframe halaman publik dan dashboard tersedia.
- [ ] Security dan deployment baseline terdokumentasi.
- [ ] Setiap kebutuhan penting dapat ditelusuri ke desain.
- [ ] Keputusan terbuka yang berdampak pada implementasi telah diselesaikan atau disetujui sebagai asumsi.

---

**Catatan status:** Dokumen ini merupakan rancangan awal. ERD, struktur tabel, arsitektur, dan workflow perlu divalidasi terhadap keputusan final klien sebelum dijadikan spesifikasi implementasi.
