# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
# SYSTEM ARCHITECTURE, USE CASE, ACTIVITY DIAGRAM & ERD
# WEBSITE FAKULTAS KEGURUAN DAN ILMU PENDIDIKAN (FKIP)

| Informasi | Detail |
|---|---|
| Project Name | Website Resmi FKIP |
| Document Name | Software Requirements Specification |
| File Name | SRS.md |
| Version | 1.0.0 |
| Status | Draft - Technical Design Baseline |
| Framework | Laravel 13 |
| Programming Language | PHP 8.3 |
| Database | MySQL |
| Frontend | Laravel Blade + Tailwind CSS |
| Architecture | Modular Monolith |
| Design Pattern | MVC |
| Authentication | Session-Based Authentication |
| Authorization | Role-Based Access Control (RBAC) |
| Deployment | Hosting Kampus |
| Domain | Domain Resmi Kampus (.ac.id) |

---

# TABLE OF CONTENTS

1. Introduction
2. System Overview
3. System Requirements
4. System Architecture
5. Application Module Architecture
6. Use Case Diagram
7. Use Case Description
8. Activity Diagram
9. Entity Relationship Diagram (ERD)
10. Database Design Overview
11. Authentication and Authorization Design
12. Security Requirements
13. Deployment Architecture
14. System Constraints and Assumptions
15. Testing Requirements
16. Conclusion

---

# 1. INTRODUCTION

## 1.1 Purpose

Dokumen Software Requirements Specification (SRS) ini menjelaskan spesifikasi kebutuhan perangkat lunak, rancangan arsitektur sistem, interaksi pengguna, alur aktivitas, dan struktur basis data untuk pengembangan Website Fakultas Keguruan dan Ilmu Pendidikan (FKIP).

Dokumen ini menjadi acuan teknis bagi tim pengembang dalam proses implementasi sistem berdasarkan kebutuhan produk yang telah ditetapkan pada Product Requirements Document (PRD).

SRS digunakan untuk:

1. Mendefinisikan kebutuhan fungsional dan nonfungsional sistem.
2. Menjelaskan komponen dan arsitektur aplikasi.
3. Mendefinisikan interaksi antara pengguna dan sistem.
4. Menggambarkan alur aktivitas setiap proses utama.
5. Menentukan entitas dan relasi database.
6. Menjadi dasar implementasi backend dan frontend.
7. Menjadi acuan pengujian sistem.

## 1.2 Scope

Sistem merupakan website resmi FKIP yang berfungsi sebagai pusat informasi dan publikasi digital fakultas.

Sistem menyediakan dua lingkungan utama:

**A. Public Website**

Digunakan oleh masyarakat umum untuk mengakses informasi fakultas tanpa autentikasi.

**B. Internal Management Dashboard**

Digunakan oleh pengguna internal fakultas untuk mengelola konten website berdasarkan role dan permission.

## 1.3 Technology Stack

| Layer | Teknologi |
|---|---|
| Backend Framework | Laravel 13 |
| Programming Language | PHP 8.3 |
| Database | MySQL |
| Frontend Template | Blade |
| CSS Framework | Tailwind CSS |
| JavaScript | JavaScript |
| ORM | Eloquent ORM |
| Authentication | Laravel Authentication |
| Authorization | RBAC |
| Database Migration | Laravel Migration |
| Version Control | Git |
| Repository | GitHub |

## 1.4 Reference Document

Dokumen yang menjadi referensi:

- `PRD.md`: Product Requirements Document.
- `SRS.md`: Software Requirements Specification.
- Dokumentasi resmi Laravel 13.
- Dokumentasi MySQL.

---

# 2. SYSTEM OVERVIEW

## 2.1 System Description

Website FKIP merupakan aplikasi berbasis web yang mengintegrasikan pengelolaan informasi fakultas dan publikasi digital dalam satu sistem.

Sistem memungkinkan pengguna internal mengelola konten melalui dashboard, sedangkan pengunjung dapat mengakses informasi yang telah dipublikasikan melalui website publik.

Seluruh konten dikelola secara terpusat oleh pengguna internal yang memiliki hak akses.

Sistem menggunakan tiga role utama:

1. Super Admin.
2. Faculty Leadership.
3. Faculty Staff.

## 2.2 System Actors

| Actor | Deskripsi |
|---|---|
| Public User | Pengunjung website tanpa akun |
| Super Admin | Pengelola utama sistem |
| Faculty Leadership | Dekan dan Wakil Dekan |
| Faculty Staff | Staf pengelola website |
| PMB System | Sistem eksternal Penerimaan Mahasiswa Baru universitas |

## 2.3 User Role Definition

### A. Super Admin

Memiliki hak akses tertinggi.

Tanggung jawab:

- Mengelola akun pengguna.
- Mengelola role pengguna.
- Mengelola seluruh konten.
- Mengelola konfigurasi sistem.
- Mengakses audit log.
- Mengelola informasi PMB.

### B. Faculty Leadership

Digunakan oleh:

- Dekan.
- Wakil Dekan I.
- Wakil Dekan II.
- Wakil Dekan III apabila tersedia.

Tanggung jawab:

- Melihat dashboard pimpinan.
- Mengelola profil fakultas.
- Mengelola program studi.
- Mengelola struktur organisasi.
- Mengelola berita.
- Mengelola pedoman.
- Mengelola informasi PMB.

### C. Faculty Staff

Digunakan oleh staf fakultas yang memiliki akun internal.

Tanggung jawab:

- Mengelola profil fakultas.
- Mengelola program studi.
- Mengelola struktur organisasi.
- Mengelola berita.
- Mengelola pedoman.
- Mengelola informasi PMB.

Faculty Leadership dan Faculty Staff memiliki hak CRUD yang sama terhadap konten.

Perbedaan keduanya hanya terletak pada identitas role dan jabatan pengguna.

## 2.4 Main System Features

| No. | Modul | Fungsi |
|---|---|---|
| 1 | Authentication | Login dan logout |
| 2 | Dashboard | Ringkasan informasi sistem |
| 3 | Profile | Pengelolaan profil fakultas |
| 4 | Study Programs | Pengelolaan program studi |
| 5 | Organization | Pengelolaan struktur organisasi |
| 6 | News | Pengelolaan berita |
| 7 | Guidelines | Pengelolaan pedoman |
| 8 | PMB | Informasi dan tautan PMB kampus |
| 9 | User Management | Pengelolaan akun |
| 10 | Media Management | Pengelolaan file |
| 11 | Audit Log | Pencatatan aktivitas |

---

# 3. SYSTEM REQUIREMENTS

## 3.1 Functional Requirements

### 3.1.1 Authentication

| ID | Requirement | Priority |
|---|---|---|
| FR-AUTH-001 | Sistem menyediakan satu halaman login internal | High |
| FR-AUTH-002 | Pengguna login menggunakan email dan password | High |
| FR-AUTH-003 | Sistem melakukan validasi kredensial | High |
| FR-AUTH-004 | Sistem mengarahkan pengguna berdasarkan role | High |
| FR-AUTH-005 | Sistem menyediakan logout | High |
| FR-AUTH-006 | Sistem menolak akun tidak aktif | High |
| FR-AUTH-007 | Sistem melindungi dashboard menggunakan middleware | High |
| FR-AUTH-008 | Sistem membatasi akses berdasarkan role | High |

### 3.1.2 Dashboard

| ID | Requirement | Priority |
|---|---|---|
| FR-DASH-001 | Sistem menampilkan dashboard internal | High |
| FR-DASH-002 | Dashboard menampilkan ringkasan data | High |
| FR-DASH-003 | Dashboard Super Admin menampilkan statistik pengguna dan konten | High |
| FR-DASH-004 | Dashboard Leadership menampilkan informasi fakultas dan publikasi | High |
| FR-DASH-005 | Dashboard Staff menampilkan informasi pengelolaan konten | High |

### 3.1.3 Faculty Profile

| ID | Requirement | Priority |
|---|---|---|
| FR-PROFILE-001 | Menampilkan profil fakultas | High |
| FR-PROFILE-002 | Mengelola sejarah fakultas | High |
| FR-PROFILE-003 | Mengelola visi dan misi | High |
| FR-PROFILE-004 | Mengelola tujuan fakultas | High |
| FR-PROFILE-005 | Mengelola sambutan pimpinan | Medium |
| FR-PROFILE-006 | Mengelola logo dan gambar fakultas | High |

### 3.1.4 Study Programs

| ID | Requirement | Priority |
|---|---|---|
| FR-PRODI-001 | Menampilkan daftar program studi | High |
| FR-PRODI-002 | Menampilkan detail program studi | High |
| FR-PRODI-003 | Menambahkan program studi | High |
| FR-PRODI-004 | Mengubah program studi | High |
| FR-PRODI-005 | Menghapus program studi | High |
| FR-PRODI-006 | Mengelola akreditasi | High |
| FR-PRODI-007 | Mengelola status aktif program studi | Medium |

### 3.1.5 Organization Structure

| ID | Requirement | Priority |
|---|---|---|
| FR-ORG-001 | Menampilkan struktur organisasi | High |
| FR-ORG-002 | Mengelola jabatan | High |
| FR-ORG-003 | Menambahkan anggota organisasi | High |
| FR-ORG-004 | Mengubah data anggota | High |
| FR-ORG-005 | Mengunggah foto anggota | High |
| FR-ORG-006 | Mengelola hierarki jabatan | High |
| FR-ORG-007 | Mengelola periode jabatan | High |

### 3.1.6 News

| ID | Requirement | Priority |
|---|---|---|
| FR-NEWS-001 | Menampilkan daftar berita | High |
| FR-NEWS-002 | Membuat berita | High |
| FR-NEWS-003 | Mengubah berita | High |
| FR-NEWS-004 | Menghapus berita | High |
| FR-NEWS-005 | Mempublikasikan berita langsung | High |
| FR-NEWS-006 | Mengelola kategori berita | High |
| FR-NEWS-007 | Mengelola tag berita | Medium |
| FR-NEWS-008 | Mengelola thumbnail | High |
| FR-NEWS-009 | Menampilkan detail berita | High |
| FR-NEWS-010 | Mencari dan memfilter berita | Medium |

### 3.1.7 Guidelines

| ID | Requirement | Priority |
|---|---|---|
| FR-GUIDE-001 | Menampilkan daftar pedoman | High |
| FR-GUIDE-002 | Mengunggah dokumen | High |
| FR-GUIDE-003 | Mengubah informasi pedoman | High |
| FR-GUIDE-004 | Menghapus pedoman | High |
| FR-GUIDE-005 | Mendukung format PDF | High |
| FR-GUIDE-006 | Mengunduh dokumen | High |
| FR-GUIDE-007 | Mencari dan memfilter pedoman | Medium |

### 3.1.8 PMB

| ID | Requirement | Priority |
|---|---|---|
| FR-PMB-001 | Menampilkan menu PMB | High |
| FR-PMB-002 | Menampilkan informasi PMB | High |
| FR-PMB-003 | Menyediakan tautan sistem PMB kampus | High |
| FR-PMB-004 | Mengelola informasi PMB | High |
| FR-PMB-005 | Memperbarui URL PMB | High |
| FR-PMB-006 | Menampilkan informasi kontak PMB | Medium |

### 3.1.9 User Management

| ID | Requirement | Priority |
|---|---|---|
| FR-USER-001 | Super Admin dapat membuat akun | High |
| FR-USER-002 | Super Admin dapat mengubah akun | High |
| FR-USER-003 | Super Admin dapat menghapus akun sesuai kebijakan | High |
| FR-USER-004 | Super Admin dapat menetapkan role | High |
| FR-USER-005 | Super Admin dapat mengubah status akun | High |
| FR-USER-006 | Sistem menyimpan jabatan pengguna | High |
| FR-USER-007 | Sistem mencegah email duplikat | High |
| FR-USER-008 | Sistem tidak menyediakan registrasi publik | High |

### 3.1.10 Media Management

| ID | Requirement | Priority |
|---|---|---|
| FR-MEDIA-001 | Mengunggah gambar dan dokumen | High |
| FR-MEDIA-002 | Memvalidasi format file | High |
| FR-MEDIA-003 | Membatasi ukuran file | High |
| FR-MEDIA-004 | Menyimpan metadata file | High |
| FR-MEDIA-005 | Mengelola file yang diunggah | High |

### 3.1.11 Audit Log

| ID | Requirement | Priority |
|---|---|---|
| FR-AUDIT-001 | Mencatat aktivitas pengguna | High |
| FR-AUDIT-002 | Mencatat identitas pengguna | High |
| FR-AUDIT-003 | Mencatat jenis aktivitas | High |
| FR-AUDIT-004 | Mencatat waktu aktivitas | High |
| FR-AUDIT-005 | Super Admin dapat melihat audit log | High |

## 3.2 Non-Functional Requirements

### Performance

- NFR-PERF-001: Halaman harus memiliki waktu respons optimal.
- NFR-PERF-002: Data yang banyak harus menggunakan pagination.
- NFR-PERF-003: Gambar harus dioptimalkan sebelum ditampilkan.
- NFR-PERF-004: Sistem harus mengoptimalkan query database.
- NFR-PERF-005: Sistem dapat menerapkan caching untuk konten publik.

### Security

- NFR-SEC-001: Password harus menggunakan hashing yang aman.
- NFR-SEC-002: Sistem harus menerapkan CSRF protection.
- NFR-SEC-003: Sistem harus menerapkan authentication middleware.
- NFR-SEC-004: Sistem harus menerapkan authorization middleware atau policy.
- NFR-SEC-005: Sistem harus memvalidasi seluruh input.
- NFR-SEC-006: Sistem harus memvalidasi file upload.
- NFR-SEC-007: Production harus menggunakan HTTPS.
- NFR-SEC-008: Sistem harus melindungi sesi pengguna.
- NFR-SEC-009: Sistem harus membatasi percobaan login berulang.

### Usability

- NFR-USE-001: Website harus responsif.
- NFR-USE-002: Navigasi harus mudah dipahami.
- NFR-USE-003: Dashboard harus konsisten.
- NFR-USE-004: Form harus menyediakan validasi.
- NFR-USE-005: Sistem harus menyediakan notifikasi operasi.

### Maintainability

- NFR-MAIN-001: Sistem menggunakan struktur Laravel yang terorganisasi.
- NFR-MAIN-002: Database menggunakan migration.
- NFR-MAIN-003: Kode mengikuti prinsip clean code.
- NFR-MAIN-004: Setiap modul memiliki tanggung jawab jelas.
- NFR-MAIN-005: Sistem memiliki automated tests untuk proses penting.

### Reliability

- NFR-REL-001: Sistem harus menjaga integritas database.
- NFR-REL-002: Database harus memiliki mekanisme backup.
- NFR-REL-003: Sistem harus memiliki error handling.
- NFR-REL-004: Deployment harus memiliki prosedur pemulihan.

---

# 4. SYSTEM ARCHITECTURE

## 4.1 Architectural Style

Sistem menggunakan pendekatan **Modular Monolith Architecture** dengan pola Model-View-Controller (MVC).

Modular Monolith dipilih karena:

1. Sistem memiliki domain bisnis yang relatif sederhana.
2. Seluruh pengelolaan konten dilakukan dalam satu aplikasi.
3. Tidak membutuhkan komunikasi antar-service.
4. Lebih mudah dikembangkan dan dipelihara.
5. Mengurangi kompleksitas deployment.
6. Memudahkan pengelolaan database dan transaksi.

Setiap modul memiliki tanggung jawab masing-masing, tetapi berjalan dalam satu aplikasi Laravel.

## 4.2 High-Level Architecture

```mermaid
flowchart TB
    U[Users]

    U --> P[Public Website]
    U --> D[Internal Dashboard]

    P --> WEB[Laravel Application]
    D --> WEB

    subgraph APP["Laravel 13 Application"]
        WEB --> MW[Middleware]
        MW --> AUTH[Authentication]
        AUTH --> RBAC[Authorization / RBAC]

        RBAC --> CTRL[Controllers]

        CTRL --> MOD[Application Modules]

        subgraph MODULES["Business Modules"]
            MOD --> PROF[Profile]
            MOD --> PRODI[Study Programs]
            MOD --> ORG[Organization]
            MOD --> NEWS[News]
            MOD --> GUIDE[Guidelines]
            MOD --> PMB[PMB Information]
            MOD --> USER[User Management]
            MOD --> MEDIA[Media Management]
        end

        MODULES --> MODEL[Eloquent Models]
    end

    MODEL --> DB[(MySQL Database)]
    MEDIA --> STORAGE[File Storage]
    PMB --> EXT[External PMB System]
```

## 4.3 Architecture Layers

Sistem memiliki beberapa lapisan utama.

### A. Presentation Layer

Bertanggung jawab terhadap tampilan dan interaksi pengguna.

Komponen:

- Blade Templates.
- Tailwind CSS.
- JavaScript.
- Form Input.
- Dashboard Interface.
- Public Website Interface.

### B. Routing Layer

Bertanggung jawab menerima dan mengarahkan HTTP Request.

Komponen:

- `routes/web.php`
- Route Groups.
- Named Routes.
- Route Middleware.

### C. Middleware Layer

Bertanggung jawab melakukan pemeriksaan sebelum request diteruskan.

Komponen:

- Authentication Middleware.
- Role Middleware.
- Permission Middleware.
- CSRF Protection.

### D. Controller Layer

Bertanggung jawab menangani request dan mengoordinasikan proses aplikasi.

Contoh:

- ProfileController.
- StudyProgramController.
- OrganizationController.
- NewsController.
- GuidelineController.
- PmbController.
- UserController.

### E. Model Layer

Bertanggung jawab mengelola data dan relasi database menggunakan Eloquent ORM.

Contoh:

- User.
- Role.
- Permission.
- Faculty.
- StudyProgram.
- OrganizationPosition.
- OrganizationMember.
- News.
- NewsCategory.
- Tag.
- Guideline.
- Media.
- AuditLog.

### F. Database Layer

Bertanggung jawab menyimpan seluruh data aplikasi.

Teknologi:

- MySQL.
- Laravel Migration.
- Eloquent ORM.
- Database Index.
- Foreign Key Constraints.

### G. Storage Layer

Bertanggung jawab menyimpan file gambar dan dokumen.

Implementasi storage akan mengikuti kebijakan infrastruktur kampus.

---

# 5. APPLICATION MODULE ARCHITECTURE

## 5.1 Module Structure

Modul aplikasi dibagi berdasarkan domain bisnis.

| Modul | Tanggung Jawab |
|---|---|
| Authentication | Login dan logout |
| Dashboard | Informasi ringkasan |
| Profile | Profil fakultas |
| Study Programs | Informasi program studi |
| Organization | Struktur organisasi |
| News | Berita dan publikasi |
| Guidelines | Dokumen pedoman |
| PMB | Informasi dan tautan PMB |
| User Management | Akun pengguna |
| Media Management | Pengelolaan file |
| Audit Log | Riwayat aktivitas |

## 5.2 Module Interaction

```mermaid
flowchart TD
    AUTH[Authentication] --> DASH[Dashboard]
    DASH --> PROFILE[Profile Module]
    DASH --> PRODI[Study Program Module]
    DASH --> ORG[Organization Module]
    DASH --> NEWS[News Module]
    DASH --> GUIDE[Guidelines Module]
    DASH --> PMB[PMB Module]

    DASH --> USER[User Management]
    DASH --> MEDIA[Media Management]

    PROFILE --> DB[(MySQL)]
    PRODI --> DB
    ORG --> DB
    NEWS --> DB
    GUIDE --> DB
    PMB --> DB
    USER --> DB

    NEWS --> MEDIA
    PROFILE --> MEDIA
    ORG --> MEDIA
    GUIDE --> MEDIA

    USER --> AUDIT[Audit Log]
    NEWS --> AUDIT
    PROFILE --> AUDIT
    PRODI --> AUDIT
    ORG --> AUDIT
    GUIDE --> AUDIT
    PMB --> AUDIT
```

## 5.3 Module Dependencies

| Modul | Dependencies |
|---|---|
| Authentication | Users, Roles |
| Dashboard | Authentication, seluruh modul |
| Profile | Media |
| Study Programs | Faculty |
| Organization | Media |
| News | News Categories, Tags, Media, Users |
| Guidelines | Media, Users |
| PMB | Settings |
| User Management | Roles, Permissions |
| Audit Log | Users |

---

# 6. USE CASE DIAGRAM

## 6.1 Actors

| Actor | Keterangan |
|---|---|
| Public User | Pengunjung website |
| Super Admin | Administrator sistem |
| Faculty Leadership | Dekan dan Wakil Dekan |
| Faculty Staff | Staf Fakultas |
| PMB System | Sistem eksternal universitas |

## 6.2 Use Case Overview

```mermaid
flowchart TB
    PUBLIC["Public User"]
    ADMIN["Super Admin"]
    LEAD["Faculty Leadership"]
    STAFF["Faculty Staff"]
    PMB["External PMB System"]

    subgraph PUBLIC_UC["Public Website"]
        UC1([Melihat Profile])
        UC2([Melihat Program Studi])
        UC3([Melihat Struktur Organisasi])
        UC4([Melihat Berita])
        UC5([Mencari Berita])
        UC6([Melihat Pedoman])
        UC7([Mengunduh Pedoman])
        UC8([Melihat Informasi PMB])
        UC9([Mengakses Sistem PMB])
    end

    subgraph INTERNAL_UC["Internal Management"]
        UC10([Login])
        UC11([Logout])
        UC12([Melihat Dashboard])
        UC13([Mengelola Profile])
        UC14([Mengelola Program Studi])
        UC15([Mengelola Organisasi])
        UC16([Mengelola Berita])
        UC17([Publikasi Berita])
        UC18([Mengelola Pedoman])
        UC19([Mengelola Informasi PMB])
        UC20([Mengelola Media])
    end

    subgraph ADMIN_UC["Administration"]
        UC21([Mengelola Akun])
        UC22([Mengelola Role])
        UC23([Melihat Audit Log])
        UC24([Mengelola Pengaturan Sistem])
    end

    PUBLIC --> UC1
    PUBLIC --> UC2
    PUBLIC --> UC3
    PUBLIC --> UC4
    PUBLIC --> UC5
    PUBLIC --> UC6
    PUBLIC --> UC7
    PUBLIC --> UC8
    PUBLIC --> UC9

    ADMIN --> UC10
    LEAD --> UC10
    STAFF --> UC10

    ADMIN --> UC11
    LEAD --> UC11
    STAFF --> UC11

    ADMIN --> UC12
    LEAD --> UC12
    STAFF --> UC12

    ADMIN --> UC13
    ADMIN --> UC14
    ADMIN --> UC15
    ADMIN --> UC16
    ADMIN --> UC17
    ADMIN --> UC18
    ADMIN --> UC19
    ADMIN --> UC20

    LEAD --> UC13
    LEAD --> UC14
    LEAD --> UC15
    LEAD --> UC16
    LEAD --> UC17
    LEAD --> UC18
    LEAD --> UC19
    LEAD --> UC20

    STAFF --> UC13
    STAFF --> UC14
    STAFF --> UC15
    STAFF --> UC16
    STAFF --> UC17
    STAFF --> UC18
    STAFF --> UC19
    STAFF --> UC20

    ADMIN --> UC21
    ADMIN --> UC22
    ADMIN --> UC23
    ADMIN --> UC24

    UC9 --> PMB
```

## 6.3 Use Case List

| ID | Use Case | Actor |
|---|---|---|
| UC-001 | Login | Internal Users |
| UC-002 | Logout | Internal Users |
| UC-003 | Melihat Dashboard | Internal Users |
| UC-004 | Mengelola Profile | Super Admin, Leadership, Staff |
| UC-005 | Mengelola Program Studi | Super Admin, Leadership, Staff |
| UC-006 | Mengelola Organisasi | Super Admin, Leadership, Staff |
| UC-007 | Mengelola Berita | Super Admin, Leadership, Staff |
| UC-008 | Publikasi Berita | Super Admin, Leadership, Staff |
| UC-009 | Mengelola Pedoman | Super Admin, Leadership, Staff |
| UC-010 | Mengelola PMB | Super Admin, Leadership, Staff |
| UC-011 | Mengelola Media | Super Admin, Leadership, Staff |
| UC-012 | Mengelola Akun | Super Admin |
| UC-013 | Mengelola Role | Super Admin |
| UC-014 | Melihat Audit Log | Super Admin |
| UC-015 | Melihat Informasi Publik | Public User |
| UC-016 | Mengunduh Pedoman | Public User |
| UC-017 | Mengakses Sistem PMB | Public User |

## 6.4 Use Case Description

### UC-001: Login

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-001 |
| Actor | Super Admin, Faculty Leadership, Faculty Staff |
| Precondition | Pengguna memiliki akun aktif |
| Trigger | Pengguna membuka halaman login |
| Postcondition | Pengguna berhasil masuk ke dashboard |

Main Flow:

1. Pengguna membuka halaman login.
2. Sistem menampilkan form login.
3. Pengguna memasukkan email dan password.
4. Sistem memvalidasi input.
5. Sistem memeriksa kredensial pengguna.
6. Sistem memeriksa status akun.
7. Sistem membuat session.
8. Sistem mengarahkan pengguna ke dashboard.

Alternative Flow:

- Email atau password salah: sistem menampilkan pesan kesalahan.
- Akun tidak aktif: sistem menolak login.
- Input tidak valid: sistem menampilkan validasi.

### UC-002: Mengelola Profile

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-002 |
| Actor | Super Admin, Faculty Leadership, Faculty Staff |
| Precondition | Pengguna sudah login |
| Trigger | Pengguna membuka menu Profile |
| Postcondition | Informasi profil berhasil diperbarui |

Main Flow:

1. Pengguna membuka dashboard.
2. Pengguna memilih menu Profile.
3. Sistem menampilkan informasi profil fakultas.
4. Pengguna memilih aksi tambah atau edit informasi.
5. Sistem menampilkan form.
6. Pengguna mengisi informasi.
7. Sistem melakukan validasi.
8. Sistem menyimpan perubahan ke database.
9. Sistem menampilkan notifikasi keberhasilan.

### UC-003: Mengelola Program Studi

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-003 |
| Actor | Super Admin, Faculty Leadership, Faculty Staff |
| Precondition | Pengguna sudah login |
| Trigger | Pengguna membuka menu Program Studi |
| Postcondition | Data program studi berhasil dikelola |

Main Flow:

1. Pengguna membuka menu Program Studi.
2. Sistem menampilkan daftar program studi.
3. Pengguna memilih tambah, edit, atau hapus.
4. Sistem menampilkan form sesuai aksi.
5. Pengguna memasukkan data program studi.
6. Sistem melakukan validasi.
7. Sistem menyimpan perubahan.
8. Sistem menampilkan hasil operasi.

### UC-004: Mengelola Struktur Organisasi

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-004 |
| Actor | Super Admin, Faculty Leadership, Faculty Staff |
| Precondition | Pengguna sudah login |
| Trigger | Pengguna membuka menu Struktur Organisasi |
| Postcondition | Data struktur organisasi berhasil diperbarui |

Main Flow:

1. Pengguna membuka menu Struktur Organisasi.
2. Sistem menampilkan daftar jabatan dan anggota.
3. Pengguna memilih tambah atau edit.
4. Pengguna mengisi informasi jabatan.
5. Pengguna mengisi informasi anggota.
6. Pengguna menentukan hierarki jabatan.
7. Sistem melakukan validasi.
8. Sistem menyimpan perubahan.
9. Website publik menampilkan struktur organisasi terbaru.

### UC-005: Mengelola Berita

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-005 |
| Actor | Super Admin, Faculty Leadership, Faculty Staff |
| Precondition | Pengguna sudah login |
| Trigger | Pengguna membuka menu Berita |
| Postcondition | Berita berhasil dibuat atau diperbarui |

Main Flow:

1. Pengguna membuka menu Berita.
2. Sistem menampilkan daftar berita.
3. Pengguna memilih tambah berita.
4. Sistem menampilkan form berita.
5. Pengguna mengisi judul dan konten.
6. Pengguna memilih kategori dan tag.
7. Pengguna mengunggah thumbnail.
8. Pengguna memilih Draft atau Publish.
9. Sistem melakukan validasi.
10. Sistem menyimpan berita.
11. Jika status Published, berita tampil pada website publik.

### UC-006: Mengelola Pedoman

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-006 |
| Actor | Super Admin, Faculty Leadership, Faculty Staff |
| Precondition | Pengguna sudah login |
| Trigger | Pengguna membuka menu Pedoman |
| Postcondition | Dokumen pedoman berhasil dikelola |

Main Flow:

1. Pengguna membuka menu Pedoman.
2. Sistem menampilkan daftar dokumen.
3. Pengguna memilih tambah dokumen.
4. Pengguna memasukkan judul dan deskripsi.
5. Pengguna menentukan kategori dan tahun.
6. Pengguna mengunggah file PDF.
7. Sistem memvalidasi file.
8. Sistem menyimpan metadata dan file.
9. Dokumen tersedia pada halaman publik.

### UC-007: Mengelola Informasi PMB

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-007 |
| Actor | Super Admin, Faculty Leadership, Faculty Staff |
| Precondition | Pengguna sudah login |
| Trigger | Pengguna membuka menu PMB |
| Postcondition | Informasi dan tautan PMB berhasil diperbarui |

Main Flow:

1. Pengguna membuka menu PMB.
2. Sistem menampilkan informasi PMB.
3. Pengguna memilih edit.
4. Pengguna memperbarui deskripsi dan tautan PMB.
5. Sistem memvalidasi URL.
6. Sistem menyimpan perubahan.
7. Halaman publik menampilkan informasi terbaru.

### UC-008: Mengelola Akun Pengguna

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-008 |
| Actor | Super Admin |
| Precondition | Super Admin sudah login |
| Trigger | Super Admin membuka User Management |
| Postcondition | Akun berhasil dibuat atau diperbarui |

Main Flow:

1. Super Admin membuka User Management.
2. Sistem menampilkan daftar pengguna.
3. Super Admin memilih tambah pengguna.
4. Sistem menampilkan form.
5. Super Admin mengisi nama, email, password, jabatan, dan role.
6. Sistem memvalidasi data.
7. Sistem melakukan hashing password.
8. Sistem menyimpan akun.
9. Sistem menampilkan notifikasi keberhasilan.

### UC-009: Mengakses Sistem PMB

| Item | Deskripsi |
|---|---|
| Use Case ID | UC-009 |
| Actor | Public User |
| External System | PMB System |
| Precondition | URL PMB tersedia |
| Trigger | Pengunjung memilih tombol PMB |
| Postcondition | Pengunjung diarahkan ke sistem PMB universitas |

Main Flow:

1. Pengunjung membuka website FKIP.
2. Pengunjung memilih menu PMB.
3. Sistem menampilkan informasi PMB.
4. Pengunjung memilih tombol Pendaftaran.
5. Browser membuka URL sistem PMB resmi.
6. Pengunjung melanjutkan proses pada sistem PMB kampus.

---

# 7. ACTIVITY DIAGRAM

## 7.1 Activity Diagram Login

```mermaid
flowchart TD
    A([Start]) --> B[Open Login Page]
    B --> C[Input Email and Password]
    C --> D[Validate Input]
    D --> E{Input Valid?}

    E -->|No| F[Display Validation Error]
    F --> C

    E -->|Yes| G[Check User Credentials]
    G --> H{Credentials Valid?}

    H -->|No| I[Display Login Error]
    I --> C

    H -->|Yes| J[Check Account Status]
    J --> K{Account Active?}

    K -->|No| L[Reject Login]
    L --> C

    K -->|Yes| M[Create Session]
    M --> N[Get User Role]
    N --> O[Redirect to Dashboard]
    O --> P([End])
```

## 7.2 Activity Diagram Role-Based Dashboard

```mermaid
flowchart TD
    A([Start]) --> B[User Successfully Authenticated]
    B --> C[Get User Role]
    C --> D{Identify Role}

    D -->|Super Admin| E[Load Super Admin Dashboard]
    D -->|Faculty Leadership| F[Load Leadership Dashboard]
    D -->|Faculty Staff| G[Load Staff Dashboard]

    E --> H[Display Dashboard]
    F --> H
    G --> H

    H --> I[User Selects Menu]
    I --> J[Check Authorization]
    J --> K{Permission Granted?}

    K -->|No| L[Display Access Denied]
    K -->|Yes| M[Open Requested Module]

    L --> N([End])
    M --> N
```

## 7.3 Activity Diagram News Publishing

```mermaid
flowchart TD
    A([Start]) --> B[Open News Management]
    B --> C[Select Create News]
    C --> D[Display News Form]
    D --> E[Input Title and Content]
    E --> F[Select Category and Tags]
    F --> G[Upload Thumbnail]
    G --> H[Validate Input]

    H --> I{Validation Passed?}

    I -->|No| J[Display Validation Errors]
    J --> D

    I -->|Yes| K{Select Action}

    K -->|Save Draft| L[Save as Draft]
    K -->|Publish| M[Save as Published]

    L --> N[Display Success Notification]
    M --> O[Display News on Public Website]

    O --> N
    N --> P([End])
```

## 7.4 Activity Diagram Guidelines Upload

```mermaid
flowchart TD
    A([Start]) --> B[Open Guidelines]
    B --> C[Select Upload Document]
    C --> D[Input Document Information]
    D --> E[Select PDF File]
    E --> F[Validate File]

    F --> G{File Valid?}

    G -->|No| H[Display Upload Error]
    H --> E

    G -->|Yes| I[Upload File to Storage]
    I --> J{Upload Successful?}

    J -->|No| K[Display Storage Error]
    K --> E

    J -->|Yes| L[Save Metadata to MySQL]
    L --> M[Display Success Notification]
    M --> N([End])
```

## 7.5 Activity Diagram User Management

```mermaid
flowchart TD
    A([Start]) --> B[Super Admin Login]
    B --> C[Open User Management]
    C --> D[Select Create User]
    D --> E[Input User Information]
    E --> F[Select Role]
    F --> G[Validate User Data]

    G --> H{Valid?}

    H -->|No| I[Display Validation Error]
    I --> E

    H -->|Yes| J[Hash Password]
    J --> K[Save User to Database]
    K --> L[Record Audit Log]
    L --> M[Display Success]
    M --> N([End])
```

## 7.6 Activity Diagram Public User Access

```mermaid
flowchart TD
    A([Start]) --> B[Open FKIP Website]
    B --> C[Display Homepage]
    C --> D[Select Navigation Menu]

    D --> E{Selected Menu}

    E -->|Profile| F[Display Faculty Profile]
    E -->|Program Studi| G[Display Study Programs]
    E -->|Organisasi| H[Display Organization]
    E -->|Berita| I[Display News]
    E -->|Pedoman| J[Display Guidelines]
    E -->|PMB| K[Display PMB Information]

    F --> L([End])
    G --> L
    H --> L
    I --> L
    J --> L

    K --> M[Click PMB Link]
    M --> N[Open External PMB System]
    N --> L
```

---

# 8. ENTITY RELATIONSHIP DIAGRAM (ERD)

## 8.1 Database Design Overview

Database menggunakan MySQL sebagai sistem manajemen basis data relasional.

Perancangan database mengikuti prinsip:

1. Setiap tabel memiliki primary key.
2. Relasi menggunakan foreign key.
3. Data pengguna dipisahkan dari data jabatan organisasi.
4. Role dan permission dikelola secara terpisah.
5. Konten berita memiliki relasi kategori dan tag.
6. Metadata file disimpan dalam database.
7. File fisik disimpan melalui storage.
8. Setiap data penting memiliki timestamps.

## 8.2 ERD Diagram

```mermaid
erDiagram
    ROLES ||--o{ USERS : assigns
    ROLES ||--o{ ROLE_PERMISSIONS : has
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : defines

    USERS ||--o{ NEWS : authors
    USERS ||--o{ GUIDELINES : uploads
    USERS ||--o{ MEDIA : uploads
    USERS ||--o{ AUDIT_LOGS : generates

    NEWS_CATEGORIES ||--o{ NEWS : categorizes
    NEWS ||--o{ NEWS_TAGS : has
    TAGS ||--o{ NEWS_TAGS : assigned

    ORGANIZATION_POSITIONS ||--o{ ORGANIZATION_POSITIONS : parent
    ORGANIZATION_POSITIONS ||--o{ ORGANIZATION_MEMBERS : contains

    FACULTIES ||--o{ STUDY_PROGRAMS : contains

    FACULTIES {
        bigint id PK
        varchar name
        varchar slug
        text history
        text vision
        text mission
        text objectives
        text welcome_message
        varchar logo
        timestamps created_at
        timestamps updated_at
    }

    ROLES {
        bigint id PK
        varchar name UK
        varchar description
        timestamps created_at
        timestamps updated_at
    }

    PERMISSIONS {
        bigint id PK
        varchar name UK
        varchar description
        timestamps created_at
        timestamps updated_at
    }

    ROLE_PERMISSIONS {
        bigint id PK
        bigint role_id FK
        bigint permission_id FK
    }

    USERS {
        bigint id PK
        bigint role_id FK
        varchar name
        varchar email UK
        varchar password
        varchar position
        boolean is_active
        timestamp email_verified_at
        varchar remember_token
        timestamps created_at
        timestamps updated_at
    }

    STUDY_PROGRAMS {
        bigint id PK
        bigint faculty_id FK
        varchar name
        varchar slug UK
        varchar degree
        text description
        text vision
        text mission
        varchar accreditation
        boolean is_active
        timestamps created_at
        timestamps updated_at
    }

    ORGANIZATION_POSITIONS {
        bigint id PK
        bigint parent_id FK
        varchar name
        integer sort_order
        timestamps created_at
        timestamps updated_at
    }

    ORGANIZATION_MEMBERS {
        bigint id PK
        bigint position_id FK
        varchar name
        varchar photo
        text description
        date start_date
        date end_date
        boolean is_active
        timestamps created_at
        timestamps updated_at
    }

    NEWS_CATEGORIES {
        bigint id PK
        varchar name
        varchar slug UK
        text description
        timestamps created_at
        timestamps updated_at
    }

    NEWS {
        bigint id PK
        bigint author_id FK
        bigint category_id FK
        varchar title
        varchar slug UK
        longtext content
        varchar thumbnail
        enum status
        timestamp published_at
        timestamps created_at
        timestamps updated_at
    }

    TAGS {
        bigint id PK
        varchar name
        varchar slug UK
        timestamps created_at
        timestamps updated_at
    }

    NEWS_TAGS {
        bigint news_id FK
        bigint tag_id FK
    }

    GUIDELINES {
        bigint id PK
        bigint uploaded_by FK
        varchar title
        varchar slug UK
        text description
        varchar category
        varchar file_path
        varchar file_type
        bigint file_size
        integer year
        boolean is_active
        timestamps created_at
        timestamps updated_at
    }

    MEDIA {
        bigint id PK
        bigint uploaded_by FK
        varchar file_name
        varchar file_path
        varchar mime_type
        bigint file_size
        timestamps created_at
        timestamps updated_at
    }

    AUDIT_LOGS {
        bigint id PK
        bigint user_id FK
        varchar action
        varchar entity_type
        bigint entity_id
        json old_values
        json new_values
        varchar ip_address
        timestamps created_at
    }
```

## 8.3 Entity Description

### A. Users

Menyimpan seluruh akun pengguna internal.

Kolom penting:

- `id`: Primary key.
- `role_id`: Foreign key menuju roles.
- `name`: Nama pengguna.
- `email`: Email login.
- `password`: Password hash.
- `position`: Jabatan pengguna.
- `is_active`: Status akun.

Contoh jabatan:

```text
IT Administrator
Dekan
Wakil Dekan I
Wakil Dekan II
Wakil Dekan III
Staf Fakultas
```

Role tidak ditentukan berdasarkan jabatan. Role disimpan pada `role_id`.

### B. Roles

Menyimpan tiga role utama:

```text
super_admin
faculty_leadership
faculty_staff
```

### C. Permissions

Menyimpan daftar hak akses sistem.

Contoh:

```text
profile.view
profile.create
profile.update
profile.delete

study_program.view
study_program.create
study_program.update
study_program.delete

news.view
news.create
news.update
news.delete
news.publish

user.view
user.create
user.update
user.delete
```

### D. Role Permissions

Menghubungkan role dengan permission.

Setiap role dapat memiliki banyak permission.

### E. Faculties

Menyimpan informasi profil fakultas.

Untuk MVP, tabel ini cukup memiliki satu record utama yang mewakili FKIP.

### F. Study Programs

Menyimpan informasi program studi.

Relasi:

- Satu fakultas memiliki banyak program studi.
- Setiap program studi berada di bawah satu fakultas.

### G. Organization Positions

Menyimpan daftar jabatan organisasi.

Kolom `parent_id` digunakan untuk membentuk hierarki jabatan.

Contoh:

```text
Dekan
├── Wakil Dekan I
├── Wakil Dekan II
└── Wakil Dekan III
```

### H. Organization Members

Menyimpan data orang yang mengisi jabatan organisasi.

Data yang disimpan:

- Nama.
- Foto.
- Deskripsi.
- Jabatan.
- Periode jabatan.
- Status aktif.

Data anggota organisasi tidak harus terhubung langsung dengan akun login.

### I. News

Menyimpan berita dan artikel fakultas.

Data utama:

- Judul.
- Slug.
- Konten.
- Thumbnail.
- Kategori.
- Penulis.
- Status.
- Tanggal publikasi.

Status:

```text
draft
published
archived
```

### J. News Categories

Menyimpan kategori berita.

Contoh:

```text
Akademik
Kegiatan
Pengumuman
Prestasi
Kerja Sama
```

### K. Tags dan News Tags

Digunakan untuk mengelompokkan berita berdasarkan topik.

Relasi:

- Satu berita dapat memiliki banyak tag.
- Satu tag dapat digunakan oleh banyak berita.

### L. Guidelines

Menyimpan metadata dokumen pedoman.

Contoh:

```text
Pedoman Akademik
Pedoman Skripsi
Pedoman KKN
Pedoman Kerja Praktik
SOP Fakultas
```

### M. Media

Menyimpan metadata gambar dan file yang diunggah.

File fisik disimpan di storage.

### N. Audit Logs

Menyimpan riwayat aktivitas pengguna.

Contoh:

```text
user.login
news.created
news.updated
news.published
news.deleted
guideline.uploaded
profile.updated
```

### O. PMB Information

Informasi PMB pada MVP dapat menggunakan konfigurasi terstruktur pada tabel `settings`, dengan key seperti:

```text
pmb.title
pmb.description
pmb.registration_url
pmb.contact_information
pmb.is_active
```

Tabel `settings` dapat ditambahkan dalam implementasi database.

Sistem PMB eksternal tidak disimpan sebagai bagian dari database lokal FKIP.

---

# 9. DATABASE DESIGN OVERVIEW

## 9.1 Table List

| No. | Table | Domain |
|---|---|---|
| 1 | users | Authentication |
| 2 | roles | Authorization |
| 3 | permissions | Authorization |
| 4 | role_permissions | Authorization |
| 5 | faculties | Profile |
| 6 | study_programs | Academic Information |
| 7 | organization_positions | Organization |
| 8 | organization_members | Organization |
| 9 | news | Publication |
| 10 | news_categories | Publication |
| 11 | tags | Publication |
| 12 | news_tags | Publication |
| 13 | guidelines | Documentation |
| 14 | media | Media Management |
| 15 | audit_logs | System Monitoring |
| 16 | settings | System Configuration |

## 9.2 Database Relationship Rules

| Relationship | Type |
|---|---|
| Roles - Users | One to Many |
| Roles - Permissions | Many to Many |
| Faculties - Study Programs | One to Many |
| Organization Positions - Organization Members | One to Many |
| Organization Positions - Parent Position | Self Referencing |
| Users - News | One to Many |
| News Categories - News | One to Many |
| News - Tags | Many to Many |
| Users - Guidelines | One to Many |
| Users - Media | One to Many |
| Users - Audit Logs | One to Many |

## 9.3 Database Constraints

1. Email pengguna harus unique.
2. Role name harus unique.
3. Permission name harus unique.
4. Slug berita harus unique.
5. Slug program studi harus unique.
6. Slug pedoman harus unique.
7. Relasi foreign key harus valid.
8. File path harus memiliki nilai yang valid.
9. Relasi news_tags harus memiliki composite unique key pada `news_id` dan `tag_id`.
10. Data organisasi harus menjaga konsistensi hierarki.

## 9.4 Data Integrity

Sistem harus menjaga konsistensi data melalui:

- Primary Key.
- Foreign Key.
- Unique Constraint.
- Not Null Constraint.
- Database Transaction.
- Application Validation.
- Soft Delete apabila diperlukan.

---

# 10. AUTHENTICATION AND AUTHORIZATION DESIGN

## 10.1 Authentication Flow

Seluruh pengguna internal menggunakan satu halaman login.

```mermaid
flowchart TD
    A[Login Page] --> B[Submit Credentials]
    B --> C[Authentication Validation]
    C --> D{Valid Credentials?}

    D -->|No| E[Return Error]
    E --> A

    D -->|Yes| F[Load User Role]
    F --> G{Determine Role}

    G -->|Super Admin| H[Super Admin Dashboard]
    G -->|Faculty Leadership| I[Leadership Dashboard]
    G -->|Faculty Staff| J[Staff Dashboard]
```

## 10.2 Authorization Rules

Hak akses sistem:

| Action | Super Admin | Leadership | Staff |
|---|---|---|---|
| Manage Profile | Yes | Yes | Yes |
| Manage Study Programs | Yes | Yes | Yes |
| Manage Organization | Yes | Yes | Yes |
| Manage News | Yes | Yes | Yes |
| Publish News | Yes | Yes | Yes |
| Manage Guidelines | Yes | Yes | Yes |
| Manage PMB | Yes | Yes | Yes |
| Manage Users | Yes | No | No |
| Manage Roles | Yes | No | No |
| Manage Settings | Yes | No | No |
| View Audit Logs | Yes | No | No |

## 10.3 Authorization Implementation

Authorization harus dilakukan pada backend.

Pendekatan implementasi:

1. Authentication menggunakan Laravel session.
2. Role disimpan pada tabel users melalui `role_id`.
3. Middleware digunakan untuk membatasi akses role.
4. Gates dan Policies digunakan untuk mengatur hak akses resource.
5. Seluruh proses CRUD harus melalui pemeriksaan authorization.

Contoh route authorization:

```php
Route::middleware(['auth'])->group(function () {

    Route::middleware('role:super_admin')->group(function () {
        Route::resource('users', UserController::class);
    });

    Route::middleware([
        'role:super_admin,faculty_leadership,faculty_staff'
    ])->group(function () {
        Route::resource('profile', ProfileController::class);
        Route::resource('study-programs', StudyProgramController::class);
        Route::resource('organization', OrganizationController::class);
        Route::resource('news', NewsController::class);
        Route::resource('guidelines', GuidelineController::class);
        Route::resource('pmb', PmbController::class);
    });

});
```

Catatan: Middleware `role` pada contoh tersebut merupakan middleware custom yang perlu diimplementasikan atau diganti dengan mekanisme authorization yang dipilih.

## 10.4 Role Seeder

Data role awal:

```php
[
    [
        'name' => 'super_admin',
        'description' => 'Administrator utama sistem'
    ],
    [
        'name' => 'faculty_leadership',
        'description' => 'Dekan dan Wakil Dekan'
    ],
    [
        'name' => 'faculty_staff',
        'description' => 'Staf pengelola website fakultas'
    ],
]
```

Seluruh role harus dibuat melalui database seeder.

Akun Super Admin pertama dibuat melalui proses initial deployment yang aman, bukan melalui registrasi publik.

---

# 11. SECURITY REQUIREMENTS

## 11.1 Authentication Security

- Password menggunakan hashing Laravel.
- Session ID harus diregenerasi setelah login.
- Session harus dihancurkan ketika logout.
- Login harus memiliki rate limiting.
- Akun nonaktif tidak boleh login.
- Halaman internal harus membutuhkan authentication.

## 11.2 Authorization Security

- Seluruh endpoint internal harus dilindungi middleware.
- Setiap proses perubahan data harus memeriksa permission.
- Pengguna tidak dapat mengubah role sendiri.
- Hanya Super Admin dapat mengelola akun.
- Akses tidak sah harus menghasilkan HTTP 403.

## 11.3 File Upload Security

- Validasi MIME type.
- Validasi ekstensi.
- Pembatasan ukuran file.
- Nama file harus dibuat secara aman.
- Hindari penggunaan nama file asli sebagai lokasi penyimpanan tanpa sanitasi.
- File harus disimpan menggunakan Laravel Storage.

## 11.4 Database Security

- Gunakan parameter binding melalui Eloquent atau Query Builder.
- Hindari raw query yang tidak aman.
- Database credentials disimpan pada environment configuration.
- Jangan menyimpan password dalam bentuk plaintext.
- Lakukan backup database secara berkala.

---

# 12. DEPLOYMENT ARCHITECTURE

## 12.1 Deployment Environment

Website akan menggunakan infrastruktur yang disediakan universitas.

Komponen:

- Web Server.
- PHP 8.3.
- Laravel 13.
- MySQL.
- Domain `.ac.id`.
- HTTPS.
- File Storage.

## 12.2 Deployment Diagram

```mermaid
flowchart TB
    USER[Public and Internal Users]

    USER --> DNS[Campus Domain .ac.id]
    DNS --> HTTPS[HTTPS / SSL]

    HTTPS --> SERVER[Campus Web Hosting]

    subgraph HOST["Application Environment"]
        SERVER --> LARAVEL[Laravel 13 Application]
        LARAVEL --> PHP[PHP 8.3 Runtime]
        LARAVEL --> MYSQL[(MySQL Database)]
        LARAVEL --> STORAGE[File Storage]
    end

    USER --> PMB[University PMB System]
```

## 12.3 Deployment Requirements

1. Server harus mendukung PHP 8.3.
2. Server harus mendukung ekstensi PHP yang dibutuhkan Laravel 13.
3. Composer harus tersedia untuk proses dependency installation.
4. MySQL harus tersedia dan dapat diakses aplikasi.
5. Web root harus mengarah ke direktori `public`.
6. File `.env` tidak boleh dapat diakses publik.
7. Folder storage dan bootstrap cache harus memiliki permission yang sesuai.
8. SSL/HTTPS harus aktif.
9. Database backup harus tersedia.
10. Deployment mengikuti kebijakan tim IT universitas.

## 12.4 External PMB Integration

Website FKIP hanya menyediakan tautan menuju sistem PMB universitas.

Alur:

```mermaid
flowchart LR
    USER[Visitor] --> FKIP[FKIP Website]
    FKIP --> INFO[PMB Information]
    INFO --> LINK[Registration Link]
    LINK --> PMB[University PMB System]
```

Tidak ada pertukaran data API yang diwajibkan pada MVP.

---

# 13. SYSTEM CONSTRAINTS AND ASSUMPTIONS

## 13.1 Constraints

1. Framework menggunakan Laravel 13.
2. PHP menggunakan versi 8.3.
3. Database menggunakan MySQL.
4. Sistem menggunakan Modular Monolith.
5. Seluruh pengguna internal menggunakan satu halaman login.
6. Sistem menggunakan tiga role utama.
7. Hanya Super Admin dapat membuat akun pengguna.
8. Faculty Leadership dan Faculty Staff memiliki hak CRUD seluruh konten.
9. Pengelolaan konten dilakukan secara terpusat.
10. PMB menggunakan sistem eksternal universitas.
11. Hosting dan domain menggunakan fasilitas resmi kampus.

## 13.2 Assumptions

1. Data profil fakultas disediakan oleh pihak FKIP.
2. Data program studi disediakan oleh pihak FKIP.
3. Struktur organisasi disediakan oleh pihak FKIP.
4. Dokumen pedoman disediakan oleh pihak FKIP.
5. Konten berita dikelola oleh pengguna internal.
6. Universitas menyediakan sistem PMB yang dapat diakses.
7. Universitas menyediakan hosting dan domain.
8. Kebijakan penyimpanan file mengikuti keputusan tim IT kampus.
9. Akun internal dibuat melalui Super Admin.

## 13.3 Pending Technical Decisions

| No. | Item | Status |
|---|---|---|
| 1 | Media storage provider | Pending |
| 2 | Maximum upload size | Pending |
| 3 | Production domain/subdomain | Pending |
| 4 | Hosting specifications | Pending |
| 5 | Database backup policy | Pending |
| 6 | PMB official URL | Pending |
| 7 | SSL management | Koordinasi IT Kampus |

---

# 14. TESTING REQUIREMENTS

## 14.1 Unit Testing

Pengujian dilakukan terhadap komponen individual.

Target pengujian:

- Authentication service.
- User model.
- Role model.
- Permission model.
- News model.
- Study Program model.
- Organization model.
- Guideline model.

## 14.2 Feature Testing

Pengujian terhadap fitur aplikasi.

| No. | Feature | Expected Result |
|---|---|---|
| 1 | Login | Pengguna dapat login |
| 2 | Logout | Session berakhir |
| 3 | Create User | Akun berhasil dibuat |
| 4 | Manage Profile | Data berhasil diperbarui |
| 5 | Manage Prodi | Data prodi berhasil dikelola |
| 6 | Manage Organization | Struktur berhasil diperbarui |
| 7 | Manage News | Berita berhasil dibuat |
| 8 | Publish News | Berita tampil di publik |
| 9 | Upload Guidelines | Dokumen berhasil diunggah |
| 10 | PMB Link | Pengunjung diarahkan ke PMB kampus |

## 14.3 Authorization Testing

| Actor | Test Case | Expected Result |
|---|---|---|
| Super Admin | Manage User | Allowed |
| Faculty Leadership | Manage User | Forbidden |
| Faculty Staff | Manage User | Forbidden |
| Super Admin | Manage News | Allowed |
| Faculty Leadership | Manage News | Allowed |
| Faculty Staff | Manage News | Allowed |
| Faculty Leadership | Manage Profile | Allowed |
| Faculty Staff | Manage Profile | Allowed |
| Public User | Access Dashboard | Forbidden |

## 14.4 Integration Testing

Pengujian meliputi:

1. Integrasi authentication dengan database.
2. Integrasi RBAC dengan dashboard.
3. Integrasi News dengan Media.
4. Integrasi Guidelines dengan File Storage.
5. Integrasi PMB dengan URL eksternal.
6. Integrasi seluruh konten dengan halaman publik.

## 14.5 User Acceptance Testing

Pengujian akhir dilakukan bersama pihak FKIP untuk memastikan sistem memenuhi kebutuhan produk.

---

# 15. CONCLUSION

Website FKIP dirancang sebagai sistem informasi dan publikasi digital fakultas dengan pengelolaan konten terpusat.

Sistem menggunakan Laravel 13, PHP 8.3, dan MySQL dengan pendekatan Modular Monolith serta Model-View-Controller (MVC).

Terdapat tiga role utama:

1. Super Admin.
2. Faculty Leadership.
3. Faculty Staff.

Super Admin memiliki hak akses penuh terhadap sistem dan manajemen akun. Faculty Leadership dan Faculty Staff memiliki hak CRUD terhadap seluruh konten website.

Modul utama sistem terdiri atas:

1. Profile.
2. Program Studi.
3. Struktur Organisasi.
4. Berita.
5. Pedoman.
6. PMB Information and Integration.

PMB menggunakan sistem eksternal yang disediakan universitas. Website FKIP hanya menyediakan informasi dan akses menuju sistem tersebut.

Dokumen ini menjadi acuan teknis dalam implementasi sistem, perancangan database, pengembangan aplikasi, dan pengujian perangkat lunak.

---

# DOCUMENT CONTROL

| Metadata | Detail |
|---|---|
| Document Name | Software Requirements Specification |
| File Name | SRS.md |
| Version | 1.0.0 |
| Status | Draft - Technical Design Baseline |
| Related Document | PRD.md |
| Prepared By | Development Team |
| Review By | Technical Lead |
| Approved By | FKIP Representative |
| Approval Date | Pending |

---

**END OF DOCUMENT**