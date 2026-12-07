# ENTITY RELATIONSHIP DIAGRAM (ERD)
# WEBSITE FAKULTAS KEGURUAN DAN ILMU PENDIDIKAN (FKIP)

| Informasi | Detail |
|---|---|
| Project Name | Website Resmi FKIP |
| Document Name | Entity Relationship Diagram |
| File Name | ERD.md |
| Version | 1.0.0 |
| Status | Draft - Database Design Baseline |
| Database | MySQL |
| Backend Framework | Laravel 13 |
| ORM | Eloquent ORM |
| Reference Document | PRD.md, SRS.md |

---

# 1. INTRODUCTION

## 1.1 Purpose

Dokumen Entity Relationship Diagram (ERD) menjelaskan rancangan struktur basis data untuk Website Fakultas Keguruan dan Ilmu Pendidikan (FKIP).

Dokumen ini menjadi acuan dalam proses:

1. Perancangan database MySQL.
2. Pembuatan Laravel Migration.
3. Implementasi Eloquent Model.
4. Penentuan primary key dan foreign key.
5. Penentuan relasi antarentitas.
6. Pengembangan fitur CRUD.
7. Pengujian integritas data.

## 1.2 Database Design Scope

Database mencakup domain berikut:

| No. | Domain | Deskripsi |
|---|---|---|
| 1 | Authentication | Data akun pengguna |
| 2 | Authorization | Role dan permission |
| 3 | Faculty Profile | Informasi fakultas |
| 4 | Academic | Program studi |
| 5 | Organization | Struktur organisasi |
| 6 | Publication | Berita dan kategori |
| 7 | Documentation | Dokumen pedoman |
| 8 | Media | Metadata file |
| 9 | Configuration | Pengaturan sistem dan PMB |
| 10 | Audit | Riwayat aktivitas |

## 1.3 Database Design Principles

Rancangan database mengikuti prinsip:

- Relational Database.
- Primary Key dan Foreign Key.
- Referential Integrity.
- Normalization.
- Unique Constraints.
- Indexing.
- Separation of Concerns.
- Soft Delete untuk data yang memerlukan pemulihan.

---

# 2. DATABASE ARCHITECTURE

## 2.1 Database Overview

Database menggunakan MySQL dengan pendekatan relasional.

Seluruh data aplikasi disimpan dalam satu database, tetapi dikelompokkan berdasarkan domain bisnis.

```mermaid
flowchart TD
    DB[(FKIP Database)]

    DB --> AUTH[Authentication & Authorization]
    DB --> PROFILE[Faculty Profile]
    DB --> ACADEMIC[Academic]
    DB --> ORG[Organization]
    DB --> PUBLICATION[Publication]
    DB --> DOCUMENT[Documentation]
    DB --> MEDIA[Media Management]
    DB --> CONFIG[System Configuration]
    DB --> AUDIT[Audit]

    AUTH --> T1[users, roles, permissions, role_permissions]
    PROFILE --> T2[faculties]
    ACADEMIC --> T3[study_programs]
    ORG --> T4[organization_positions, organization_members]
    PUBLICATION --> T5[news, news_categories, tags, news_tags]
    DOCUMENT --> T6[guidelines]
    MEDIA --> T7[media]
    CONFIG --> T8[settings]
    AUDIT --> T9[audit_logs]
```

## 2.2 Database Naming Convention

Standar penamaan tabel:

- Menggunakan huruf kecil.
- Menggunakan format snake_case.
- Nama tabel menggunakan bentuk plural.
- Primary key menggunakan `id`.
- Foreign key menggunakan format `{entity}_id`.
- Timestamp menggunakan `created_at` dan `updated_at`.
- Tabel pivot menggunakan gabungan nama dua entitas.

Contoh:

```text
users
study_programs
organization_positions
news_categories
news_tags
```

---

# 3. ENTITY RELATIONSHIP DIAGRAM

## 3.1 Main ERD

Diagram berikut menunjukkan relasi utama antarentitas database.

```mermaid
erDiagram

    ROLES ||--o{ USERS : assigns
    ROLES ||--o{ ROLE_PERMISSIONS : has
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : grants

    FACULTIES ||--o{ STUDY_PROGRAMS : contains

    ORGANIZATION_POSITIONS o|--o{ ORGANIZATION_POSITIONS : parent_of
    ORGANIZATION_POSITIONS ||--o{ ORGANIZATION_MEMBERS : contains

    USERS ||--o{ NEWS : authors
    NEWS_CATEGORIES ||--o{ NEWS : categorizes
    NEWS ||--o{ NEWS_TAGS : has
    TAGS ||--o{ NEWS_TAGS : assigned_to

    USERS ||--o{ GUIDELINES : uploads
    USERS ||--o{ MEDIA : uploads
    USERS ||--o{ AUDIT_LOGS : generates

    ROLES {
        bigint id PK
        varchar name UK
        varchar description
        timestamp created_at
        timestamp updated_at
    }

    PERMISSIONS {
        bigint id PK
        varchar name UK
        varchar description
        timestamp created_at
        timestamp updated_at
    }

    ROLE_PERMISSIONS {
        bigint role_id PK, FK
        bigint permission_id PK, FK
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
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    FACULTIES {
        bigint id PK
        varchar name
        varchar slug UK
        text history
        text vision
        text mission
        text objectives
        text welcome_message
        bigint logo_media_id FK
        timestamp created_at
        timestamp updated_at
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
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    ORGANIZATION_POSITIONS {
        bigint id PK
        bigint parent_id FK
        varchar name
        integer sort_order
        timestamp created_at
        timestamp updated_at
    }

    ORGANIZATION_MEMBERS {
        bigint id PK
        bigint position_id FK
        bigint photo_media_id FK
        varchar name
        text description
        date start_date
        date end_date
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    NEWS_CATEGORIES {
        bigint id PK
        varchar name
        varchar slug UK
        text description
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    NEWS {
        bigint id PK
        bigint author_id FK
        bigint category_id FK
        bigint thumbnail_media_id FK
        varchar title
        varchar slug UK
        longtext content
        enum status
        timestamp published_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    TAGS {
        bigint id PK
        varchar name
        varchar slug UK
        timestamp created_at
        timestamp updated_at
    }

    NEWS_TAGS {
        bigint news_id PK, FK
        bigint tag_id PK, FK
    }

    GUIDELINES {
        bigint id PK
        bigint uploaded_by FK
        bigint media_id FK
        varchar title
        varchar slug UK
        text description
        varchar category
        integer year
        boolean is_active
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    MEDIA {
        bigint id PK
        bigint uploaded_by FK
        varchar disk
        varchar file_name
        varchar file_path
        varchar mime_type
        bigint file_size
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    SETTINGS {
        bigint id PK
        varchar key UK
        text value
        varchar group
        timestamp created_at
        timestamp updated_at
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
        text user_agent
        timestamp created_at
    }
```

## 3.2 ERD Relationship Explanation

| No. | Entity A | Relationship | Entity B | Cardinality |
|---|---|---|---|---|
| 1 | Roles | Assigns | Users | 1:N |
| 2 | Roles | Has | Role Permissions | 1:N |
| 3 | Permissions | Granted Through | Role Permissions | 1:N |
| 4 | Faculties | Contains | Study Programs | 1:N |
| 5 | Organization Positions | Parent Of | Organization Positions | 1:N |
| 6 | Organization Positions | Contains | Organization Members | 1:N |
| 7 | Users | Authors | News | 1:N |
| 8 | News Categories | Categorizes | News | 1:N |
| 9 | News | Has | News Tags | 1:N |
| 10 | Tags | Assigned Through | News Tags | 1:N |
| 11 | Users | Uploads | Guidelines | 1:N |
| 12 | Media | Attached To | Guidelines | 1:N |
| 13 | Users | Uploads | Media | 1:N |
| 14 | Users | Generates | Audit Logs | 1:N |
| 15 | Media | Used As Logo | Faculties | 1:N |
| 16 | Media | Used As Photo | Organization Members | 1:N |
| 17 | Media | Used As Thumbnail | News | 1:N |

---

# 4. ENTITY DATA DICTIONARY

Bagian ini menjelaskan setiap tabel beserta atribut dan tipe datanya.

## 4.1 Authentication and Authorization

### 4.1.1 Table: roles

Menyimpan role pengguna internal.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID role |
| name | VARCHAR(100) | UNIQUE, NOT NULL | Nama role |
| description | VARCHAR(255) | NULL | Deskripsi role |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |

Data awal:

| id | name |
|---|---|
| 1 | super_admin |
| 2 | faculty_leadership |
| 3 | faculty_staff |

### 4.1.2 Table: permissions

Menyimpan daftar permission aplikasi.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID permission |
| name | VARCHAR(150) | UNIQUE, NOT NULL | Nama permission |
| description | VARCHAR(255) | NULL | Deskripsi |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |

Contoh permission:

```text
profile.view
profile.create
profile.update
profile.delete

study_program.view
study_program.create
study_program.update
study_program.delete

organization.view
organization.create
organization.update
organization.delete

news.view
news.create
news.update
news.delete
news.publish

guideline.view
guideline.create
guideline.update
guideline.delete

pmb.view
pmb.update

user.view
user.create
user.update
user.delete

role.view
role.manage

settings.view
settings.manage

audit_log.view
```

### 4.1.3 Table: role_permissions

Tabel pivot yang menghubungkan role dengan permission.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| role_id | BIGINT UNSIGNED | PK, FK | ID role |
| permission_id | BIGINT UNSIGNED | PK, FK | ID permission |

Primary key gabungan:

```sql
PRIMARY KEY (role_id, permission_id)
```

Foreign key:

```text
role_id       -> roles.id
permission_id -> permissions.id
```

Aturan:

- Satu role memiliki banyak permission.
- Satu permission dapat digunakan oleh beberapa role.
- Kombinasi role dan permission tidak boleh duplikat.

### 4.1.4 Table: users

Menyimpan akun seluruh pengguna internal.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID pengguna |
| role_id | BIGINT UNSIGNED | FK, NOT NULL | Role pengguna |
| name | VARCHAR(150) | NOT NULL | Nama lengkap |
| email | VARCHAR(150) | UNIQUE, NOT NULL | Email login |
| password | VARCHAR(255) | NOT NULL | Password hash |
| position | VARCHAR(150) | NULL | Jabatan pengguna |
| is_active | BOOLEAN | DEFAULT TRUE | Status akun |
| email_verified_at | TIMESTAMP | NULL | Waktu verifikasi email |
| remember_token | VARCHAR(100) | NULL | Remember token |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |
| deleted_at | TIMESTAMP | NULL | Soft delete |

Contoh data:

| name | role | position |
|---|---|---|
| Administrator | super_admin | IT Administrator |
| Ahmad | faculty_leadership | Dekan |
| Budi | faculty_leadership | Wakil Dekan I |
| Citra | faculty_staff | Staf Fakultas |

Catatan:

`position` merupakan jabatan atau posisi pengguna, bukan role authorization.

---

## 4.2 Faculty Profile

### 4.2.1 Table: faculties

Menyimpan informasi profil fakultas.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID fakultas |
| name | VARCHAR(200) | NOT NULL | Nama fakultas |
| slug | VARCHAR(200) | UNIQUE | Slug fakultas |
| history | LONGTEXT | NULL | Sejarah fakultas |
| vision | TEXT | NULL | Visi |
| mission | LONGTEXT | NULL | Misi |
| objectives | LONGTEXT | NULL | Tujuan |
| welcome_message | LONGTEXT | NULL | Sambutan pimpinan |
| logo_media_id | BIGINT UNSIGNED | FK, NULL | Media logo |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |

Catatan:

Untuk MVP, sistem menggunakan satu record utama pada tabel faculties yang mewakili FKIP.

---

## 4.3 Academic Information

### 4.3.1 Table: study_programs

Menyimpan data program studi.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID program studi |
| faculty_id | BIGINT UNSIGNED | FK, NOT NULL | ID fakultas |
| name | VARCHAR(200) | NOT NULL | Nama program studi |
| slug | VARCHAR(200) | UNIQUE | Slug |
| degree | VARCHAR(50) | NOT NULL | Jenjang pendidikan |
| description | LONGTEXT | NULL | Deskripsi |
| vision | LONGTEXT | NULL | Visi program studi |
| mission | LONGTEXT | NULL | Misi program studi |
| accreditation | VARCHAR(100) | NULL | Akreditasi |
| is_active | BOOLEAN | DEFAULT TRUE | Status aktif |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |
| deleted_at | TIMESTAMP | NULL | Soft delete |

Contoh degree:

```text
S1
S2
S3
```

Relasi:

```text
faculties.id -> study_programs.faculty_id
```

---

## 4.4 Organization

### 4.4.1 Table: organization_positions

Menyimpan jabatan dan hierarki struktur organisasi.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID jabatan |
| parent_id | BIGINT UNSIGNED | FK, NULL | Jabatan induk |
| name | VARCHAR(150) | NOT NULL | Nama jabatan |
| sort_order | INT | DEFAULT 0 | Urutan tampilan |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |

Relasi:

```text
organization_positions.parent_id
    -> organization_positions.id
```

Contoh struktur:

```text
Dekan
├── Wakil Dekan I
├── Wakil Dekan II
└── Wakil Dekan III
```

### 4.4.2 Table: organization_members

Menyimpan informasi individu yang mengisi jabatan organisasi.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID anggota |
| position_id | BIGINT UNSIGNED | FK, NOT NULL | Jabatan |
| photo_media_id | BIGINT UNSIGNED | FK, NULL | Foto anggota |
| name | VARCHAR(150) | NOT NULL | Nama anggota |
| description | TEXT | NULL | Informasi tambahan |
| start_date | DATE | NULL | Awal periode |
| end_date | DATE | NULL | Akhir periode |
| is_active | BOOLEAN | DEFAULT TRUE | Status aktif |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |

Catatan:

Data anggota organisasi dipisahkan dari tabel users. Dengan demikian, individu yang ditampilkan pada struktur organisasi tidak wajib memiliki akun login.

---

## 4.5 Publication

### 4.5.1 Table: news_categories

Menyimpan kategori berita.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID kategori |
| name | VARCHAR(150) | NOT NULL | Nama kategori |
| slug | VARCHAR(150) | UNIQUE | Slug |
| description | TEXT | NULL | Deskripsi |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |
| deleted_at | TIMESTAMP | NULL | Soft delete |

Contoh kategori:

```text
Akademik
Kegiatan
Pengumuman
Prestasi
Kerja Sama
```

### 4.5.2 Table: news

Menyimpan berita dan artikel fakultas.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID berita |
| author_id | BIGINT UNSIGNED | FK, NOT NULL | Penulis |
| category_id | BIGINT UNSIGNED | FK, NULL | Kategori berita |
| thumbnail_media_id | BIGINT UNSIGNED | FK, NULL | Thumbnail |
| title | VARCHAR(255) | NOT NULL | Judul berita |
| slug | VARCHAR(255) | UNIQUE | URL slug |
| content | LONGTEXT | NOT NULL | Isi berita |
| status | VARCHAR(20) | NOT NULL | Status berita |
| published_at | TIMESTAMP | NULL | Tanggal publikasi |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |
| deleted_at | TIMESTAMP | NULL | Soft delete |

Nilai status:

```text
draft
published
archived
```

Aturan publikasi:

- Draft tidak tampil pada website publik.
- Published tampil pada website publik jika `published_at` tidak berada di masa depan.
- Archived tidak tampil pada daftar berita publik.
- Berita yang dihapus tidak ditampilkan.

### 4.5.3 Table: tags

Menyimpan tag berita.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID tag |
| name | VARCHAR(100) | NOT NULL | Nama tag |
| slug | VARCHAR(120) | UNIQUE | Slug |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |

### 4.5.4 Table: news_tags

Tabel pivot untuk relasi many-to-many antara berita dan tag.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| news_id | BIGINT UNSIGNED | PK, FK | ID berita |
| tag_id | BIGINT UNSIGNED | PK, FK | ID tag |

Primary key:

```sql
PRIMARY KEY (news_id, tag_id)
```

---

## 4.6 Documentation

### 4.6.1 Table: guidelines

Menyimpan informasi dokumen pedoman fakultas.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID pedoman |
| uploaded_by | BIGINT UNSIGNED | FK, NOT NULL | Pengunggah |
| media_id | BIGINT UNSIGNED | FK, NOT NULL | File pedoman |
| title | VARCHAR(255) | NOT NULL | Judul pedoman |
| slug | VARCHAR(255) | UNIQUE | Slug |
| description | TEXT | NULL | Deskripsi |
| category | VARCHAR(150) | NULL | Kategori |
| year | YEAR | NULL | Tahun dokumen |
| is_active | BOOLEAN | DEFAULT TRUE | Status aktif |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |
| deleted_at | TIMESTAMP | NULL | Soft delete |

Contoh kategori:

```text
Akademik
Kemahasiswaan
Administrasi
Penelitian
Pengabdian
SOP
```

File dokumen disimpan pada storage, sedangkan metadata file disimpan pada tabel media.

---

## 4.7 Media Management

### 4.7.1 Table: media

Menyimpan metadata seluruh file yang diunggah.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID media |
| uploaded_by | BIGINT UNSIGNED | FK, NOT NULL | Pengunggah |
| disk | VARCHAR(50) | NOT NULL | Nama storage disk |
| file_name | VARCHAR(255) | NOT NULL | Nama file |
| file_path | VARCHAR(500) | NOT NULL | Lokasi file |
| mime_type | VARCHAR(100) | NOT NULL | MIME type |
| file_size | BIGINT UNSIGNED | NOT NULL | Ukuran file dalam byte |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |
| deleted_at | TIMESTAMP | NULL | Soft delete |

Contoh disk:

```text
public
local
s3
```

Nilai disk yang digunakan bergantung pada konfigurasi storage kampus.

Relasi media digunakan oleh:

- Logo fakultas.
- Foto anggota organisasi.
- Thumbnail berita.
- Dokumen pedoman.

---

## 4.8 System Configuration

### 4.8.1 Table: settings

Menyimpan konfigurasi website yang dapat dikelola oleh Super Admin dan konfigurasi konten tertentu yang boleh dikelola role lain sesuai kebijakan akses.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID setting |
| key | VARCHAR(150) | UNIQUE, NOT NULL | Kunci konfigurasi |
| value | LONGTEXT | NULL | Nilai konfigurasi |
| group | VARCHAR(100) | NULL | Kelompok konfigurasi |
| created_at | TIMESTAMP | NULL | Waktu dibuat |
| updated_at | TIMESTAMP | NULL | Waktu diperbarui |

Contoh data:

| key | group | value |
|---|---|---|
| pmb.title | pmb | Informasi Penerimaan Mahasiswa Baru |
| pmb.description | pmb | Informasi PMB FKIP |
| pmb.registration_url | pmb | URL PMB universitas |
| pmb.contact_information | pmb | Kontak PMB |
| pmb.is_active | pmb | true |
| site.name | general | Website FKIP |

Catatan:

Tidak perlu membuat tabel pmb_registrations karena proses pendaftaran dilakukan oleh sistem PMB universitas.

---

## 4.9 Audit

### 4.9.1 Table: audit_logs

Menyimpan aktivitas penting pengguna pada sistem.

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | PK | ID log |
| user_id | BIGINT UNSIGNED | FK, NULL | Pengguna |
| action | VARCHAR(100) | NOT NULL | Jenis aktivitas |
| entity_type | VARCHAR(150) | NULL | Jenis entitas |
| entity_id | BIGINT UNSIGNED | NULL | ID data terkait |
| old_values | JSON | NULL | Data sebelum perubahan |
| new_values | JSON | NULL | Data setelah perubahan |
| ip_address | VARCHAR(45) | NULL | IP address |
| user_agent | TEXT | NULL | Browser/client |
| created_at | TIMESTAMP | NULL | Waktu aktivitas |

Contoh aktivitas:

```text
user.created
user.updated
news.created
news.updated
news.published
news.deleted
guideline.uploaded
profile.updated
```

`entity_type` dan `entity_id` dapat digunakan sebagai referensi polymorphic secara konseptual. Keduanya tidak menggunakan foreign key langsung karena dapat merujuk ke beberapa tabel berbeda.

---

# 5. CARDINALITY AND RELATIONSHIP RULES

## 5.1 Authentication

- Satu role dapat dimiliki banyak pengguna.
- Setiap pengguna memiliki satu role utama.
- Satu role dapat memiliki banyak permission.
- Satu permission dapat dimiliki banyak role.

## 5.2 Academic

- Satu fakultas dapat memiliki banyak program studi.
- Setiap program studi dimiliki satu fakultas.

## 5.3 Organization

- Satu jabatan dapat memiliki banyak jabatan turunan.
- Setiap jabatan dapat memiliki satu jabatan induk.
- Satu jabatan dapat memiliki banyak anggota dalam periode berbeda.
- Anggota organisasi tidak wajib menjadi pengguna internal.

## 5.4 Publication

- Satu pengguna dapat menulis banyak berita.
- Satu kategori dapat memiliki banyak berita.
- Satu berita dapat memiliki banyak tag.
- Satu tag dapat digunakan banyak berita.

## 5.5 Documentation

- Satu pengguna dapat mengunggah banyak dokumen pedoman.
- Satu dokumen pedoman merujuk pada satu file media.

## 5.6 Media

- Satu pengguna dapat mengunggah banyak media.
- Satu media dapat digunakan sebagai referensi oleh satu atau beberapa konten sesuai kebutuhan aplikasi.

---

# 6. DATABASE CONSTRAINTS AND INDEXING

## 6.1 Primary Key

Setiap tabel utama menggunakan:

```sql
BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY
```

Pengecualian:

- `role_permissions`: composite primary key.
- `news_tags`: composite primary key.

## 6.2 Unique Constraints

Kolom yang membutuhkan unique constraint:

| Table | Column |
|---|---|
| users | email |
| roles | name |
| permissions | name |
| faculties | slug |
| study_programs | slug |
| news_categories | slug |
| news | slug |
| tags | slug |
| guidelines | slug |
| settings | key |

## 6.3 Foreign Key Constraints

| Table | Foreign Key | References |
|---|---|---|
| users | role_id | roles.id |
| role_permissions | role_id | roles.id |
| role_permissions | permission_id | permissions.id |
| faculties | logo_media_id | media.id |
| study_programs | faculty_id | faculties.id |
| organization_positions | parent_id | organization_positions.id |
| organization_members | position_id | organization_positions.id |
| organization_members | photo_media_id | media.id |
| news | author_id | users.id |
| news | category_id | news_categories.id |
| news | thumbnail_media_id | media.id |
| news_tags | news_id | news.id |
| news_tags | tag_id | tags.id |
| guidelines | uploaded_by | users.id |
| guidelines | media_id | media.id |
| media | uploaded_by | users.id |
| audit_logs | user_id | users.id |

## 6.4 Recommended Indexes

| Table | Column | Purpose |
|---|---|---|
| users | role_id | Filter berdasarkan role |
| users | is_active | Filter akun aktif |
| study_programs | faculty_id | Query program studi |
| study_programs | is_active | Filter status |
| organization_positions | parent_id | Query hierarki |
| organization_members | position_id | Query anggota jabatan |
| news | author_id | Filter penulis |
| news | category_id | Filter kategori |
| news | status, published_at | Query publikasi |
| news_tags | tag_id | Pencarian berdasarkan tag |
| guidelines | uploaded_by | Filter pengunggah |
| guidelines | year | Filter tahun |
| media | uploaded_by | Filter pengunggah |
| audit_logs | user_id | Filter aktivitas pengguna |
| audit_logs | created_at | Filter waktu aktivitas |

Index tambahan dapat disesuaikan berdasarkan query yang benar-benar digunakan setelah aplikasi berjalan.

---

# 7. DATABASE NORMALIZATION

## 7.1 First Normal Form (1NF)

Setiap kolom harus memiliki nilai atomik.

Contoh yang benar:

| id | name | email |
|---|---|---|
| 1 | Ahmad | ahmad@example.com |
| 2 | Budi | budi@example.com |

Tidak menyimpan beberapa email dalam satu kolom.

## 7.2 Second Normal Form (2NF)

Setiap atribut non-key harus bergantung sepenuhnya pada primary key.

Contoh:

Tabel `news_tags` menggunakan composite primary key:

```text
news_id + tag_id
```

Tabel ini tidak menyimpan atribut lain yang hanya bergantung pada salah satu kolom.

## 7.3 Third Normal Form (3NF)

Atribut non-key tidak boleh bergantung pada atribut non-key lainnya.

Contoh:

Role disimpan dalam tabel `roles`, bukan sebagai nama role berulang pada setiap data permission.

Hubungan role dan permission dikelola melalui `role_permissions`.

---

# 8. DATA LIFECYCLE AND DELETE STRATEGY

## 8.1 Soft Delete

Soft delete direkomendasikan untuk data yang mungkin perlu dipulihkan:

- Users.
- Study Programs.
- News.
- News Categories.
- Guidelines.
- Media.

Soft delete menggunakan kolom `deleted_at`.

## 8.2 Permanent Delete

Permanent delete hanya digunakan jika:

- Data memang harus dihapus secara permanen.
- Tidak ada referensi aktif yang bergantung pada data.
- Kebijakan penyimpanan data mengizinkan penghapusan.

## 8.3 Foreign Key Delete Rules

Aturan umum:

| Relationship | Delete Strategy |
|---|---|
| Roles - Users | RESTRICT |
| Roles - Role Permissions | CASCADE |
| Permissions - Role Permissions | CASCADE |
| Faculties - Study Programs | RESTRICT |
| Organization Positions - Members | RESTRICT |
| News Categories - News | SET NULL atau RESTRICT sesuai kebijakan |
| News - News Tags | CASCADE |
| Tags - News Tags | CASCADE |
| Users - News | RESTRICT atau SET NULL sesuai kebijakan histori |
| Users - Media | RESTRICT |
| Media - Guidelines | RESTRICT |
| Users - Audit Logs | SET NULL |

Untuk data yang menggunakan soft delete, foreign key tidak otomatis menghapus record terkait. Kebijakan tersebut harus ditangani melalui application logic.

---

# 9. DATABASE IMPLEMENTATION NOTES

## 9.1 Laravel Migration

Setiap tabel akan dibuat melalui Laravel Migration.

Contoh migration tabel users:

```php
Schema::create('users', function (Blueprint $table) {
    $table->id();

    $table->foreignId('role_id')
        ->constrained('roles')
        ->restrictOnDelete();

    $table->string('name', 150);
    $table->string('email', 150)->unique();
    $table->string('password');

    $table->string('position', 150)->nullable();

    $table->boolean('is_active')->default(true);

    $table->timestamp('email_verified_at')->nullable();
    $table->rememberToken();

    $table->timestamps();
    $table->softDeletes();

    $table->index('role_id');
    $table->index('is_active');
});
```

Contoh migration tabel news:

```php
Schema::create('news', function (Blueprint $table) {
    $table->id();

    $table->foreignId('author_id')
        ->constrained('users')
        ->restrictOnDelete();

    $table->foreignId('category_id')
        ->nullable()
        ->constrained('news_categories')
        ->nullOnDelete();

    $table->foreignId('thumbnail_media_id')
        ->nullable()
        ->constrained('media')
        ->nullOnDelete();

    $table->string('title');
    $table->string('slug')->unique();
    $table->longText('content');

    $table->string('status', 20)->default('draft');
    $table->timestamp('published_at')->nullable();

    $table->timestamps();
    $table->softDeletes();

    $table->index(['status', 'published_at']);
    $table->index('author_id');
    $table->index('category_id');
});
```

Catatan:

Contoh tersebut mengasumsikan tabel referensi dibuat terlebih dahulu. Urutan migration harus mengikuti dependency foreign key.

## 9.2 Recommended Migration Order

Urutan pembuatan migration:

```text
01. roles
02. permissions
03. role_permissions
04. users
05. media
06. faculties
07. study_programs
08. organization_positions
09. organization_members
10. news_categories
11. tags
12. news
13. news_tags
14. guidelines
15. settings
16. audit_logs
```

Urutan ini mempertimbangkan dependency foreign key.

## 9.3 Recommended Eloquent Models

| Model | Table |
|---|---|
| User | users |
| Role | roles |
| Permission | permissions |
| Faculty | faculties |
| StudyProgram | study_programs |
| OrganizationPosition | organization_positions |
| OrganizationMember | organization_members |
| News | news |
| NewsCategory | news_categories |
| Tag | tags |
| Guideline | guidelines |
| Media | media |
| Setting | settings |
| AuditLog | audit_logs |

`RolePermission` dan `NewsTag` dapat menggunakan pivot relationship Eloquent tanpa harus membuat model tersendiri, kecuali nantinya membutuhkan business logic khusus.

---

# 10. ACCEPTANCE CRITERIA

Rancangan database dinyatakan memenuhi kebutuhan apabila:

1. Seluruh tabel utama sudah teridentifikasi.
2. Setiap tabel memiliki primary key.
3. Relasi antarentitas telah didefinisikan.
4. Foreign key telah sesuai dengan relasi.
5. Data role dan permission terpisah.
6. Data jabatan organisasi terpisah dari akun pengguna.
7. Berita memiliki relasi kategori dan tag.
8. Pedoman memiliki relasi dengan metadata file.
9. Pengaturan PMB dapat dikelola tanpa membuat sistem pendaftaran baru.
10. Audit log dapat mencatat aktivitas pengguna.
11. Database dapat diimplementasikan menggunakan Laravel Migration.
12. Relasi dapat direpresentasikan melalui Eloquent ORM.

---

# 11. PENDING DATABASE DECISIONS

Beberapa keputusan masih perlu dikonfirmasi sebelum implementasi final.

| No. | Item | Status |
|---|---|---|
| 1 | Apakah satu fakultas akan memiliki lebih dari satu record? | Diasumsikan satu |
| 2 | Kebijakan penyimpanan media | Pending |
| 3 | Batas ukuran upload | Pending |
| 4 | Apakah histori periode organisasi perlu dipertahankan seluruhnya? | Perlu konfirmasi |
| 5 | Apakah berita memerlukan fitur scheduled publishing? | Belum masuk MVP |
| 6 | Apakah kategori pedoman perlu tabel tersendiri? | Saat ini menggunakan kolom category |
| 7 | Apakah audit log menyimpan perubahan seluruh field atau field tertentu? | Perlu ditetapkan |

---

# 12. CONCLUSION

Rancangan ERD Website FKIP menggunakan pendekatan relational database dengan pembagian entitas berdasarkan domain bisnis.

Struktur database mendukung:

- Authentication dan Authorization.
- Pengelolaan profil fakultas.
- Pengelolaan program studi.
- Pengelolaan struktur organisasi.
- Pengelolaan berita.
- Pengelolaan dokumen pedoman.
- Pengelolaan media.
- Pengaturan informasi PMB.
- Audit aktivitas pengguna.

Rancangan ini menjadi dasar implementasi database MySQL melalui Laravel Migration dan Eloquent ORM.

Perubahan terhadap rancangan dapat dilakukan selama tahap implementasi apabila ditemukan kebutuhan tambahan yang telah disepakati dengan pihak FKIP.

---

# DOCUMENT CONTROL

| Metadata | Detail |
|---|---|
| Document Name | Entity Relationship Diagram |
| File Name | ERD.md |
| Version | 1.0.0 |
| Status | Draft - Database Design Baseline |
| Related Documents | PRD.md, SRS.md |
| Prepared By | Development Team |
| Reviewed By | Technical Lead |
| Approved By | FKIP Representative |
| Approval Date | Pending |

**END OF DOCUMENT**