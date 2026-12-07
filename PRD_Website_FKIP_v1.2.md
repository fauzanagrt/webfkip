# PRODUCT REQUIREMENTS DOCUMENT (PRD)
# WEBSITE FAKULTAS KEGURUAN DAN ILMU PENDIDIKAN (FKIP)

| Informasi | Detail |
|---|---|
| Nama Produk | Website Resmi FKIP |
| Jenis Dokumen | Product Requirements Document |
| Versi | 1.0.0 |
| Status | FINAL - Requirements Baseline |
| Framework | Laravel 13 |
| Programming Language | PHP 8.3 |
| Database | MySQL |
| Frontend | Laravel Blade + Tailwind CSS |
| Architecture | Model-View-Controller (MVC) |
| Authentication | Session-Based Authentication |
| Authorization | Role-Based Access Control (RBAC) |
| Hosting | Infrastruktur Hosting Kampus |
| Domain | Subdomain / Domain .ac.id milik Kampus |

---

# 1. PRODUCT OVERVIEW

## 1.1 Latar Belakang

Fakultas Keguruan dan Ilmu Pendidikan (FKIP) membutuhkan sebuah website resmi sebagai pusat informasi dan publikasi digital yang dapat diakses oleh mahasiswa, dosen, alumni, calon mahasiswa, serta masyarakat umum.

Website ini dikembangkan untuk menyediakan informasi fakultas secara terstruktur, informatif, dan mudah diakses. Informasi yang disediakan mencakup profil fakultas, program studi, struktur organisasi, berita, pedoman, serta informasi Penerimaan Mahasiswa Baru (PMB).

Selain berfungsi sebagai media informasi publik, website ini menyediakan sistem pengelolaan konten internal yang memungkinkan Super Admin, Dekan, Wakil Dekan, dan Staf Fakultas mengelola informasi melalui dashboard sesuai hak akses masing-masing.

Pengelolaan konten dilakukan secara terpusat untuk menjaga konsistensi informasi, mempermudah pemeliharaan, serta memastikan seluruh informasi yang ditampilkan pada website merupakan informasi resmi fakultas.

Untuk kebutuhan Penerimaan Mahasiswa Baru, website FKIP akan menyediakan akses informasi dan integrasi menuju sistem PMB yang telah disediakan oleh pihak universitas. Pengembangan sistem PMB tidak termasuk dalam ruang lingkup pembangunan website FKIP.

Infrastruktur deployment akan menggunakan hosting dan domain resmi kampus dengan ekstensi `.ac.id`.

## 1.2 Product Vision

Membangun website resmi FKIP sebagai pusat informasi, publikasi, dan representasi digital fakultas yang profesional, informatif, mudah diakses, serta mudah dikelola oleh pihak internal fakultas.

## 1.3 Product Objectives

Tujuan pengembangan website FKIP:

1. Menyediakan pusat informasi resmi fakultas yang dapat diakses secara publik.
2. Mempermudah masyarakat memperoleh informasi mengenai fakultas dan program studi.
3. Menyediakan informasi struktur organisasi fakultas secara transparan.
4. Mempermudah publikasi berita, kegiatan, dan informasi fakultas.
5. Menyediakan pusat dokumentasi pedoman akademik dan administratif.
6. Menyediakan akses informasi Penerimaan Mahasiswa Baru melalui integrasi sistem PMB kampus.
7. Mempermudah pengelolaan konten melalui dashboard internal.
8. Menerapkan sistem autentikasi dan otorisasi berdasarkan role pengguna.
9. Menjaga keamanan, konsistensi, dan kemudahan pemeliharaan website.
10. Mendukung penggunaan infrastruktur digital resmi yang disediakan universitas.

## 1.4 Target Users

Target pengguna website dibagi menjadi dua kategori.

### A. Public Users

Pengguna yang dapat mengakses website tanpa melakukan login:

- Mahasiswa.
- Calon mahasiswa.
- Dosen.
- Alumni.
- Orang tua mahasiswa.
- Masyarakat umum.
- Mitra institusi.

### B. Internal Users

Pengguna yang memiliki akun dan dapat mengakses dashboard pengelolaan website:

- Super Admin.
- Dekan.
- Wakil Dekan.
- Staf Fakultas.

---

# 2. PRODUCT SCOPE

## 2.1 In-Scope

Fitur yang termasuk dalam ruang lingkup pengembangan website FKIP versi pertama (MVP).

| No. | Modul | Deskripsi |
|---|---|---|
| 1 | Authentication | Login, logout, dan pengelolaan sesi pengguna |
| 2 | Dashboard | Dashboard internal berdasarkan role pengguna |
| 3 | Profile | Pengelolaan informasi profil fakultas |
| 4 | Program Studi | Pengelolaan informasi program studi |
| 5 | Struktur Organisasi | Pengelolaan jabatan dan anggota organisasi |
| 6 | Berita | Pengelolaan berita dan publikasi fakultas |
| 7 | Pedoman | Pengelolaan dokumen pedoman |
| 8 | PMB | Informasi dan akses menuju sistem PMB kampus |
| 9 | User Management | Pengelolaan akun pengguna oleh Super Admin |
| 10 | RBAC | Pengaturan hak akses berdasarkan role |
| 11 | Media Management | Pengelolaan gambar dan dokumen |
| 12 | Audit Log | Pencatatan aktivitas penting pengguna |

## 2.2 Out-of-Scope

Fitur berikut tidak termasuk dalam pengembangan MVP:

1. Sistem Informasi Akademik (SIAKAD).
2. Pengelolaan KRS dan KHS.
3. Sistem pembayaran biaya kuliah.
4. Pengembangan sistem pendaftaran mahasiswa baru secara mandiri.
5. Learning Management System (LMS).
6. Sistem pengajuan surat administrasi.
7. Sistem tracer study alumni.
8. Sistem komunikasi atau live chat.
9. Sistem persetujuan berjenjang untuk publikasi berita.
10. Sistem manajemen keuangan fakultas.

Khusus PMB, website FKIP hanya menyediakan informasi dan integrasi akses menuju sistem PMB resmi yang telah disediakan universitas.

---

# 3. USER ROLES AND PERMISSIONS

Website menggunakan pendekatan Role-Based Access Control (RBAC).

Setiap pengguna internal memiliki satu role utama yang menentukan hak akses terhadap fitur sistem.

Terdapat tiga role utama:

## 3.1 Super Admin

Super Admin merupakan pengguna dengan hak akses tertinggi dalam sistem.

Pengguna yang dapat diberikan role ini adalah administrator teknis atau pengelola utama website.

Tanggung jawab dan hak akses:

- Mengelola seluruh akun pengguna.
- Membuat akun pengguna baru.
- Mengubah data pengguna.
- Menonaktifkan dan mengaktifkan akun.
- Menetapkan role pengguna.
- Mengelola seluruh konten website.
- Mengelola profil fakultas.
- Mengelola seluruh program studi.
- Mengelola struktur organisasi.
- Mengelola berita.
- Mengelola pedoman.
- Mengelola informasi PMB.
- Mengelola media.
- Mengakses konfigurasi sistem.
- Melihat audit log.

## 3.2 Faculty Leadership

Role ini digunakan oleh pimpinan fakultas.

Pengguna yang termasuk dalam role ini:

- Dekan.
- Wakil Dekan I.
- Wakil Dekan II.
- Wakil Dekan III, apabila tersedia.

Tanggung jawab dan hak akses:

- Mengakses dashboard pimpinan.
- Melihat informasi fakultas.
- Mengelola profil fakultas.
- Mengelola informasi program studi.
- Mengelola struktur organisasi.
- Membuat, mengubah, dan menghapus berita.
- Mempublikasikan berita secara langsung.
- Mengelola dokumen pedoman.
- Mengelola media.
- Mengelola informasi PMB.

Dekan dan Wakil Dekan menggunakan satu role yang sama. Perbedaan jabatan disimpan pada atribut jabatan pengguna.

## 3.3 Faculty Staff

Role ini digunakan oleh staf fakultas yang memiliki tanggung jawab dalam pengelolaan website.

Tanggung jawab dan hak akses:

- Mengakses dashboard staf fakultas.
- Mengelola profil fakultas.
- Mengelola seluruh program studi.
- Mengelola struktur organisasi.
- Membuat, mengubah, dan menghapus berita.
- Mempublikasikan berita secara langsung.
- Mengelola dokumen pedoman.
- Mengelola media.
- Mengelola informasi PMB.

Seluruh pengguna dengan role Faculty Staff memiliki hak pengelolaan konten yang sama.

Faculty Staff tidak memiliki kewenangan untuk membuat akun pengguna, mengubah role, atau mengelola konfigurasi sistem.

## 3.4 Role Permission Matrix

| Modul | Super Admin | Faculty Leadership | Faculty Staff |
|---|---|---|---|
| Dashboard | Full Access | Full Access | Full Access |
| Profile | CRUD | CRUD | CRUD |
| Program Studi | CRUD | CRUD | CRUD |
| Struktur Organisasi | CRUD | CRUD | CRUD |
| Berita | CRUD | CRUD | CRUD |
| Pedoman | CRUD | CRUD | CRUD |
| PMB | CRUD | CRUD | CRUD |
| Media | CRUD | CRUD | CRUD |
| User Management | CRUD | - | - |
| Role Management | CRUD | - | - |
| System Settings | CRUD | - | - |
| Audit Log | View | - | - |

Keterangan:

- CRUD: Create, Read, Update, Delete.
- View: Hanya dapat melihat data.
- Full Access: Memiliki seluruh kewenangan pada modul terkait.
- Tanda (-): Tidak memiliki akses.

Catatan: Walaupun Faculty Leadership dan Faculty Staff memiliki permission konten yang sama, keduanya tetap dibedakan berdasarkan role untuk identifikasi pengguna dan pengembangan kebijakan akses berikutnya.

## 3.5 User Account Management Policy

Kebijakan pengelolaan akun:

1. Seluruh akun internal dibuat oleh Super Admin.
2. Tidak tersedia registrasi akun secara publik.
3. Setiap akun menggunakan email unik.
4. Setiap pengguna memiliki satu role utama.
5. Setiap pengguna dapat memiliki atribut jabatan.
6. Super Admin dapat mengaktifkan atau menonaktifkan akun.
7. Akun pengguna yang dinonaktifkan tidak dapat melakukan login.
8. Pengguna tidak dapat mengubah role miliknya sendiri.

---

# 4. FUNCTIONAL REQUIREMENTS

## 4.1 Authentication Management

- FR-AUTH-001: Sistem harus menyediakan satu halaman login untuk seluruh pengguna internal.
- FR-AUTH-002: Pengguna harus dapat login menggunakan email dan password.
- FR-AUTH-003: Sistem harus memvalidasi kredensial pengguna.
- FR-AUTH-004: Sistem harus mengarahkan pengguna ke dashboard sesuai role.
- FR-AUTH-005: Sistem harus menyediakan fitur logout.
- FR-AUTH-006: Sistem harus menolak autentikasi pengguna yang tidak aktif.
- FR-AUTH-007: Sistem harus melindungi halaman dashboard menggunakan middleware authentication.
- FR-AUTH-008: Sistem harus membatasi akses berdasarkan role pengguna.
- FR-AUTH-009: Sistem harus menggunakan session security untuk melindungi sesi autentikasi.

## 4.2 Dashboard Management

- FR-DASH-001: Sistem harus menyediakan dashboard untuk seluruh pengguna internal.
- FR-DASH-002: Dashboard harus menampilkan informasi ringkasan sesuai kebutuhan pengguna.
- FR-DASH-003: Dashboard Super Admin menampilkan ringkasan jumlah pengguna, konten, dan aktivitas sistem.
- FR-DASH-004: Dashboard Faculty Leadership menampilkan ringkasan informasi fakultas, program studi, berita, dan statistik publikasi.
- FR-DASH-005: Dashboard Faculty Staff menampilkan ringkasan konten dan aktivitas pengelolaan website.
- FR-DASH-006: Menu dashboard harus menyesuaikan role pengguna.

## 4.3 Faculty Profile Management

- FR-PROFILE-001: Sistem harus menampilkan profil fakultas pada halaman publik.
- FR-PROFILE-002: Sistem harus menyediakan fitur pengelolaan profil fakultas.
- FR-PROFILE-003: Pengguna yang berwenang harus dapat mengelola sejarah fakultas.
- FR-PROFILE-004: Pengguna yang berwenang harus dapat mengelola visi dan misi fakultas.
- FR-PROFILE-005: Pengguna yang berwenang harus dapat mengelola tujuan fakultas.
- FR-PROFILE-006: Pengguna yang berwenang harus dapat mengelola sambutan pimpinan fakultas.
- FR-PROFILE-007: Sistem harus mendukung pengelolaan logo dan gambar profil fakultas.

## 4.4 Study Program Management

- FR-PRODI-001: Sistem harus menampilkan daftar program studi.
- FR-PRODI-002: Sistem harus menyediakan halaman detail setiap program studi.
- FR-PRODI-003: Pengguna yang berwenang harus dapat menambahkan program studi.
- FR-PRODI-004: Pengguna yang berwenang harus dapat mengubah informasi program studi.
- FR-PRODI-005: Pengguna yang berwenang harus dapat menghapus program studi.
- FR-PRODI-006: Sistem harus mendukung pengelolaan nama, jenjang, deskripsi, visi, misi, dan akreditasi program studi.
- FR-PRODI-007: Sistem harus menyediakan status aktif dan tidak aktif untuk program studi.

## 4.5 Organization Structure Management

- FR-ORG-001: Sistem harus menampilkan struktur organisasi fakultas.
- FR-ORG-002: Sistem harus mendukung pengelolaan jabatan organisasi.
- FR-ORG-003: Pengguna yang berwenang harus dapat menambahkan anggota organisasi.
- FR-ORG-004: Pengguna yang berwenang harus dapat mengubah informasi anggota organisasi.
- FR-ORG-005: Pengguna yang berwenang harus dapat mengunggah foto anggota organisasi.
- FR-ORG-006: Sistem harus mendukung pengaturan hierarki jabatan.
- FR-ORG-007: Sistem harus mendukung periode jabatan.
- FR-ORG-008: Sistem harus dapat menampilkan anggota organisasi berdasarkan jabatan dan urutan hierarki.

## 4.6 News Management

- FR-NEWS-001: Sistem harus menyediakan halaman daftar berita publik.
- FR-NEWS-002: Pengguna yang berwenang harus dapat membuat berita.
- FR-NEWS-003: Pengguna yang berwenang harus dapat mengubah berita.
- FR-NEWS-004: Pengguna yang berwenang harus dapat menghapus berita.
- FR-NEWS-005: Sistem harus mendukung publikasi berita secara langsung.
- FR-NEWS-006: Sistem harus menyediakan status draft, published, dan archived.
- FR-NEWS-007: Sistem harus mendukung kategori berita.
- FR-NEWS-008: Sistem harus mendukung tag berita.
- FR-NEWS-009: Sistem harus mendukung thumbnail berita.
- FR-NEWS-010: Sistem harus menyimpan informasi penulis berita.
- FR-NEWS-011: Sistem harus menyediakan halaman detail berita.
- FR-NEWS-012: Sistem harus menyediakan pencarian dan filter berita.
- FR-NEWS-013: Sistem harus menyimpan tanggal publikasi berita.
- FR-NEWS-014: Sistem harus mengizinkan pengguna dengan permission yang sesuai untuk mengedit berita yang dibuat pengguna lain.

## 4.7 Guidelines Management

- FR-GUIDE-001: Sistem harus menyediakan halaman daftar pedoman.
- FR-GUIDE-002: Pengguna yang berwenang harus dapat mengunggah dokumen pedoman.
- FR-GUIDE-003: Pengguna yang berwenang harus dapat mengubah informasi pedoman.
- FR-GUIDE-004: Pengguna yang berwenang harus dapat menghapus pedoman.
- FR-GUIDE-005: Sistem harus mendukung dokumen PDF.
- FR-GUIDE-006: Sistem harus menyediakan fitur download dokumen.
- FR-GUIDE-007: Sistem harus menyediakan informasi judul, deskripsi, kategori, dan tahun dokumen.
- FR-GUIDE-008: Sistem harus mendukung pencarian dan filter dokumen pedoman.

## 4.8 PMB Information and Integration

Modul PMB berfungsi sebagai media informasi dan akses menuju sistem Penerimaan Mahasiswa Baru yang telah disediakan oleh universitas.

Website FKIP tidak membangun sistem pendaftaran mahasiswa baru secara mandiri.

Functional Requirements:

- FR-PMB-001: Sistem harus menyediakan menu PMB pada navigasi website publik.
- FR-PMB-002: Sistem harus menampilkan informasi Penerimaan Mahasiswa Baru yang relevan dengan FKIP.
- FR-PMB-003: Sistem harus menyediakan akses menuju sistem PMB resmi universitas.
- FR-PMB-004: Pengguna yang berwenang harus dapat mengelola informasi PMB pada website FKIP.
- FR-PMB-005: Pengguna yang berwenang harus dapat memperbarui tautan menuju sistem PMB resmi apabila terjadi perubahan alamat.
- FR-PMB-006: Sistem harus menampilkan informasi kontak atau petunjuk pendaftaran apabila disediakan oleh pihak kampus.

Batasan integrasi:

1. Sistem PMB utama tetap dikelola oleh universitas.
2. Website FKIP hanya bertindak sebagai media informasi dan penghubung.
3. Integrasi API tidak menjadi kebutuhan MVP kecuali ditetapkan oleh pihak universitas.
4. Mekanisme integrasi lebih lanjut mengikuti dokumentasi dan fasilitas resmi dari pengelola PMB kampus.

## 4.9 User Management

- FR-USER-001: Super Admin harus dapat membuat akun pengguna.
- FR-USER-002: Super Admin harus dapat mengubah data pengguna.
- FR-USER-003: Super Admin harus dapat menonaktifkan akun pengguna.
- FR-USER-004: Super Admin harus dapat mengaktifkan kembali akun pengguna.
- FR-USER-005: Super Admin harus dapat menetapkan role pengguna.
- FR-USER-006: Sistem harus menyimpan informasi jabatan pengguna.
- FR-USER-007: Sistem harus mencegah penggunaan email yang sama untuk beberapa akun.
- FR-USER-008: Sistem harus menyediakan informasi status akun.
- FR-USER-009: Sistem tidak boleh menyediakan registrasi akun publik.

## 4.10 Media Management

- FR-MEDIA-001: Pengguna yang berwenang harus dapat mengunggah gambar dan dokumen.
- FR-MEDIA-002: Sistem harus memvalidasi format file.
- FR-MEDIA-003: Sistem harus membatasi ukuran file berdasarkan konfigurasi.
- FR-MEDIA-004: Sistem harus menyimpan metadata file.
- FR-MEDIA-005: Sistem harus menyediakan fitur pengelolaan media.
- FR-MEDIA-006: Sistem harus menggunakan mekanisme penyimpanan file yang sesuai dengan infrastruktur kampus.

## 4.11 Audit Log

- FR-AUDIT-001: Sistem harus mencatat aktivitas penting pengguna.
- FR-AUDIT-002: Sistem harus mencatat identitas pengguna yang melakukan aktivitas.
- FR-AUDIT-003: Sistem harus mencatat jenis aktivitas dan waktu kejadian.
- FR-AUDIT-004: Super Admin harus dapat melihat riwayat aktivitas.
- FR-AUDIT-005: Audit log harus mencatat aktivitas penting seperti login, pembuatan, perubahan, publikasi, dan penghapusan konten.

---

# 5. NON-FUNCTIONAL REQUIREMENTS

## 5.1 Security

1. Password harus disimpan menggunakan hashing yang aman.
2. Sistem harus menerapkan CSRF protection.
3. Sistem harus menggunakan middleware untuk membatasi akses.
4. Sistem harus memvalidasi seluruh input pengguna.
5. Sistem harus melindungi proses file upload dari file berbahaya.
6. Sistem harus membatasi akses terhadap data sensitif.
7. Sistem harus menggunakan HTTPS pada lingkungan production.
8. Sistem harus menerapkan session security.
9. Sistem harus mencatat aktivitas penting pengguna.
10. Sistem harus menerapkan perlindungan terhadap brute-force login.
11. Sistem harus menggunakan prinsip least privilege untuk hak akses sistem.

## 5.2 Performance

1. Halaman website harus memiliki waktu respons yang optimal.
2. Sistem harus menerapkan pagination untuk data yang banyak.
3. Sistem harus mengoptimalkan gambar sebelum ditampilkan.
4. Sistem harus menggunakan caching untuk data yang sering diakses.
5. Query database harus dioptimalkan untuk mengurangi beban server.
6. Sistem harus menghindari query database yang tidak efisien.

## 5.3 Usability

1. Website harus memiliki navigasi yang mudah dipahami.
2. Dashboard harus memiliki tampilan yang konsisten.
3. Sistem harus menyediakan notifikasi keberhasilan dan kegagalan operasi.
4. Form input harus memiliki validasi yang jelas.
5. Website harus responsif pada desktop, tablet, dan smartphone.
6. Informasi harus disusun secara hierarkis dan mudah dibaca.

## 5.4 Maintainability

1. Sistem harus menggunakan struktur kode Laravel yang terorganisasi.
2. Sistem harus menggunakan database migration.
3. Sistem harus menerapkan prinsip clean code.
4. Sistem harus memiliki dokumentasi teknis.
5. Sistem harus menyediakan pengujian untuk fungsi penting.
6. Sistem harus memisahkan konfigurasi environment development dan production.

## 5.5 Reliability

1. Sistem harus menangani kesalahan aplikasi secara terstruktur.
2. Sistem harus memiliki mekanisme backup database.
3. Sistem harus menjaga integritas data.
4. Sistem harus memiliki mekanisme pemulihan apabila terjadi kegagalan.
5. Sistem harus memiliki prosedur deployment yang terdokumentasi.

## 5.6 Compatibility

1. Website harus dapat diakses melalui browser modern.
2. Website harus mendukung perangkat desktop dan mobile.
3. Website harus kompatibel dengan lingkungan hosting yang disediakan universitas.
4. Sistem harus menggunakan PHP dan ekstensi yang kompatibel dengan Laravel 13.

---

# 6. USER FLOW

## 6.1 Public User Flow

1. Pengunjung membuka website FKIP.
2. Pengunjung melihat halaman beranda.
3. Pengunjung memilih menu Profile.
4. Pengunjung membuka informasi Program Studi.
5. Pengunjung melihat Struktur Organisasi.
6. Pengunjung membaca Berita.
7. Pengunjung mencari dan mengunduh Pedoman.
8. Pengunjung memilih menu PMB.
9. Website menampilkan informasi PMB dan menyediakan tautan menuju sistem PMB resmi universitas.

Public user tidak diwajibkan memiliki akun.

## 6.2 Internal User Flow

1. Pengguna membuka halaman login.
2. Pengguna memasukkan email dan password.
3. Sistem memvalidasi akun.
4. Sistem mengambil role pengguna.
5. Sistem mengarahkan pengguna ke dashboard.
6. Pengguna mengakses fitur sesuai permission.
7. Pengguna melakukan aktivitas pengelolaan konten.
8. Sistem mencatat aktivitas penting.
9. Pengguna melakukan logout setelah selesai.

## 6.3 News Publishing Flow

1. Pengguna dengan role Faculty Leadership atau Faculty Staff membuka menu berita.
2. Pengguna membuat berita.
3. Pengguna mengisi judul, isi konten, kategori, tag, dan thumbnail.
4. Pengguna memilih menyimpan draft atau memublikasikan berita.
5. Jika memilih publish, berita langsung tersedia pada website publik.
6. Sistem mencatat aktivitas publikasi.

Tidak ada proses approval berjenjang pada mekanisme publikasi berita versi MVP.

---

# 7. DATABASE REQUIREMENTS

Database menggunakan MySQL dengan struktur relasional.

## 7.1 Core Tables

| No. | Table | Deskripsi |
|---|---|---|
| 1 | users | Data akun pengguna |
| 2 | roles | Data role pengguna |
| 3 | permissions | Daftar permission |
| 4 | role_permissions | Relasi role dan permission |
| 5 | faculties | Data profil fakultas |
| 6 | study_programs | Data program studi |
| 7 | organization_positions | Data jabatan organisasi |
| 8 | organization_members | Data anggota organisasi |
| 9 | news | Data berita |
| 10 | news_categories | Kategori berita |
| 11 | tags | Data tag |
| 12 | news_tags | Relasi berita dan tag |
| 13 | guidelines | Data pedoman |
| 14 | media | Data file media |
| 15 | audit_logs | Riwayat aktivitas |

## 7.2 Database Design Principles

1. Menggunakan primary key pada setiap tabel.
2. Menggunakan foreign key untuk menjaga integritas relasi.
3. Menggunakan unique constraint pada email dan slug.
4. Menggunakan index pada kolom yang sering digunakan untuk pencarian.
5. Menggunakan timestamps untuk mencatat waktu perubahan data.
6. Menggunakan soft delete pada data penting apabila dibutuhkan.
7. Menyimpan file pada storage, sedangkan database menyimpan metadata dan lokasi file.
8. Menggunakan migration untuk pengelolaan perubahan struktur database.
9. Menyimpan role dan jabatan pengguna secara terpisah secara konseptual.

Catatan: Detail skema database, relasi, tipe data, dan constraint akan ditetapkan lebih lanjut pada dokumen Database Design dan ERD.

---

# 8. TECHNICAL REQUIREMENTS

## 8.1 Technology Stack

| Komponen | Teknologi |
|---|---|
| Framework | Laravel 13 |
| Programming Language | PHP 8.3 |
| Database | MySQL |
| Frontend | Laravel Blade |
| CSS Framework | Tailwind CSS |
| Authentication | Laravel Session Authentication |
| Authorization | Role-Based Access Control |
| ORM | Eloquent ORM |
| Database Migration | Laravel Migration |
| Version Control | Git |
| Repository | GitHub |

## 8.2 Architecture

Sistem menggunakan arsitektur Model-View-Controller (MVC).

Komponen utama:

- Model: Mengelola data dan interaksi database.
- View: Menampilkan antarmuka website menggunakan Blade.
- Controller: Menangani request dan mengoordinasikan proses aplikasi.
- Middleware: Mengontrol authentication dan authorization.
- Policy/Gate: Mengatur hak akses terhadap resource tertentu.
- Service Layer: Menangani business logic yang kompleks apabila diperlukan.

Pengembangan menggunakan pendekatan Modular Monolith agar setiap modul memiliki tanggung jawab yang jelas tanpa menambah kompleksitas distribusi service.

## 8.3 Development Environment

Kebutuhan lingkungan pengembangan:

- PHP 8.3.
- Composer.
- Laravel 13.
- MySQL.
- Node.js dan NPM.
- Git.
- Code Editor seperti Visual Studio Code.

## 8.4 Deployment Environment

Deployment website akan menggunakan infrastruktur yang disediakan oleh universitas.

Ketentuan:

1. Hosting menggunakan fasilitas resmi kampus.
2. Domain menggunakan domain resmi universitas dengan ekstensi `.ac.id`.
3. Konfigurasi server harus mendukung Laravel 13 dan PHP 8.3.
4. Database production menggunakan MySQL.
5. Website production harus menggunakan HTTPS.
6. Deployment mengikuti kebijakan dan prosedur infrastruktur kampus.
7. Konfigurasi domain dan server dilakukan melalui koordinasi dengan administrator IT universitas.

---

# 9. UI/UX REQUIREMENTS

## 9.1 Public Website

Website publik harus memiliki:

- Header dan navigation menu.
- Hero section.
- Informasi profil fakultas.
- Informasi program studi.
- Struktur organisasi.
- Daftar berita terbaru.
- Daftar pedoman.
- Informasi PMB.
- Tombol atau tautan menuju sistem PMB universitas.
- Footer dan informasi kontak.

## 9.2 Admin Dashboard

Dashboard internal harus memiliki:

- Sidebar navigation.
- Header dashboard.
- Ringkasan statistik.
- Informasi aktivitas terbaru.
- Data management interface.
- Form tambah dan edit data.
- Notifikasi sistem.
- Profil pengguna.

Tampilan dashboard dapat disesuaikan berdasarkan role:

- Super Admin: Dashboard pengelolaan sistem.
- Faculty Leadership: Dashboard pimpinan fakultas.
- Faculty Staff: Dashboard pengelolaan konten.

Walaupun ketiga role memiliki perbedaan tampilan dashboard, akses terhadap seluruh modul konten tetap mengikuti permission yang telah ditentukan.

---

# 10. ACCEPTANCE CRITERIA

Produk dianggap memenuhi kebutuhan MVP apabila kriteria berikut terpenuhi.

| ID | Acceptance Criteria |
|---|---|
| AC-001 | Pengunjung dapat mengakses website tanpa login. |
| AC-002 | Seluruh halaman publik dapat diakses dengan baik. |
| AC-003 | Pengguna internal dapat login menggunakan satu halaman login. |
| AC-004 | Sistem dapat mengidentifikasi role pengguna. |
| AC-005 | Dashboard ditampilkan sesuai role. |
| AC-006 | Pengguna tidak dapat mengakses fitur di luar permission. |
| AC-007 | Hanya Super Admin yang dapat membuat akun pengguna. |
| AC-008 | Super Admin dapat mengelola seluruh akun pengguna. |
| AC-009 | Faculty Leadership dapat melakukan CRUD seluruh konten. |
| AC-010 | Faculty Staff dapat melakukan CRUD seluruh konten. |
| AC-011 | Sistem dapat mengelola informasi profil fakultas. |
| AC-012 | Sistem dapat mengelola informasi program studi. |
| AC-013 | Sistem dapat mengelola struktur organisasi. |
| AC-014 | Berita dapat dibuat dan dipublikasikan secara langsung. |
| AC-015 | Dokumen pedoman dapat diunggah dan diunduh. |
| AC-016 | Website menyediakan informasi PMB dan tautan menuju sistem PMB kampus. |
| AC-017 | Sistem dapat mencatat aktivitas penting pengguna. |
| AC-018 | Website dapat digunakan pada perangkat desktop dan mobile. |
| AC-019 | Website dapat dijalankan pada infrastruktur hosting kampus. |
| AC-020 | Website menggunakan domain resmi kampus dengan ekstensi `.ac.id`. |

---

# 11. DEVELOPMENT ROADMAP

Pengembangan dilakukan secara bertahap agar setiap modul dapat diuji sebelum melanjutkan ke tahap berikutnya.

| Phase | Aktivitas | Output |
|---|---|---|
| Phase 1 | Project Initialization | Laravel project siap digunakan |
| Phase 2 | Database Design | ERD dan database schema |
| Phase 3 | Authentication | Sistem login dan logout |
| Phase 4 | RBAC | Role dan permission |
| Phase 5 | Dashboard | Dashboard berdasarkan role |
| Phase 6 | Faculty Profile | Modul profil fakultas |
| Phase 7 | Study Programs | Modul program studi |
| Phase 8 | Organization | Modul struktur organisasi |
| Phase 9 | News | Modul berita |
| Phase 10 | Guidelines | Modul pedoman |
| Phase 11 | PMB Integration | Informasi dan tautan PMB kampus |
| Phase 12 | Public Website | Integrasi seluruh konten publik |
| Phase 13 | Testing | Pengujian sistem |
| Phase 14 | Deployment | Website production pada hosting kampus |

---

# 12. RISKS AND CONSTRAINTS

## 12.1 Risks

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Perubahan kebutuhan client | Perubahan desain sistem | Requirement change management |
| Kesalahan permission | Akses tidak sah | Authorization testing |
| File upload berbahaya | Risiko keamanan | File validation |
| Kehilangan data | Gangguan layanan | Database backup |
| Konten tidak diperbarui | Informasi tidak akurat | Pengelolaan konten terpusat |
| Keterbatasan hosting | Kegagalan deployment | Environment testing |
| Perubahan alamat sistem PMB | Tautan tidak valid | Pengaturan tautan PMB yang dapat diperbarui |
| Belum ditentukannya media storage | Hambatan integrasi file | Koordinasi dengan IT kampus |

## 12.2 Constraints

1. Framework harus menggunakan Laravel 13.
2. Bahasa pemrograman menggunakan PHP 8.3.
3. Database menggunakan MySQL.
4. Pengelolaan konten dilakukan secara terpusat.
5. Sistem menggunakan tiga role utama.
6. Seluruh pengguna internal menggunakan satu halaman login.
7. Hanya Super Admin yang dapat membuat dan mengelola akun pengguna.
8. Faculty Leadership dan Faculty Staff memiliki hak CRUD seluruh konten.
9. Sistem PMB tetap dikelola oleh universitas.
10. Hosting dan domain menggunakan fasilitas resmi kampus.
11. Penyimpanan gambar dan dokumen mengikuti keputusan infrastruktur kampus.

---

# 13. FUTURE IMPROVEMENTS

Fitur yang dapat dipertimbangkan pada pengembangan berikutnya:

1. Galeri foto dan video kegiatan fakultas.
2. Kalender dan agenda kegiatan.
3. Prestasi mahasiswa dan dosen.
4. Integrasi API dengan sistem PMB kampus apabila tersedia.
5. Search Engine Optimization (SEO) lanjutan.
6. Statistik pengunjung website.
7. Integrasi Single Sign-On universitas.
8. Integrasi media sosial.
9. Multi-language support.
10. Sistem notifikasi publikasi.

Fitur-fitur tersebut tidak termasuk dalam ruang lingkup MVP dan memerlukan persetujuan kebutuhan tambahan.

---

# 14. ASSUMPTIONS AND DEPENDENCIES

## 14.1 Assumptions

1. Universitas menyediakan infrastruktur hosting untuk website FKIP.
2. Universitas menyediakan domain resmi dengan ekstensi `.ac.id`.
3. Pihak universitas telah memiliki sistem PMB yang dapat diakses oleh calon mahasiswa.
4. Pengguna internal merupakan pihak yang ditunjuk oleh fakultas.
5. Konten awal website disediakan atau divalidasi oleh pihak FKIP.
6. Pengelolaan konten dilakukan oleh pengguna internal yang memiliki akun.
7. Seluruh akun internal dibuat oleh Super Admin.

## 14.2 External Dependencies

| Dependency | Penanggung Jawab |
|---|---|
| Hosting | Tim IT Universitas |
| Domain .ac.id | Tim IT Universitas |
| Sistem PMB | Pengelola PMB Universitas |
| Informasi profil fakultas | Pihak FKIP |
| Data program studi | Pihak FKIP |
| Data struktur organisasi | Pihak FKIP |
| Konten berita | Staf Fakultas |
| Dokumen pedoman | Pihak FKIP |
| Kebijakan media storage | Tim IT Universitas |

## 14.3 Pending Technical Decisions

Beberapa keputusan teknis masih menunggu koordinasi dengan pihak universitas.

| No. | Keputusan | Status |
|---|---|---|
| 1 | Provider media storage | Pending |
| 2 | Kapasitas maksimal upload file | Pending |
| 3 | Alamat domain atau subdomain .ac.id | Pending |
| 4 | Spesifikasi hosting production | Pending |
| 5 | Mekanisme backup | Pending |
| 6 | URL resmi sistem PMB | Pending |
| 7 | Mekanisme integrasi PMB lebih lanjut | Pending / Jika diperlukan |

Catatan: Pending Technical Decisions tidak mengubah kebutuhan fungsional utama yang telah disepakati. Detail implementasi ditetapkan pada tahap system design dan koordinasi infrastruktur.

---

# 15. PRODUCT SUCCESS METRICS

Keberhasilan produk akan dievaluasi berdasarkan beberapa indikator:

1. Seluruh modul utama dapat digunakan sesuai requirement.
2. Seluruh pengguna internal dapat login sesuai role.
3. Tidak terjadi akses tidak sah antar-role.
4. Pengelolaan berita dapat dilakukan tanpa proses approval manual.
5. Informasi fakultas dapat diperbarui melalui dashboard.
6. Dokumen pedoman dapat diakses dan diunduh oleh pengunjung.
7. Informasi PMB dapat diakses melalui website FKIP.
8. Website dapat digunakan dengan baik pada perangkat desktop dan mobile.
9. Website dapat dioperasikan dan dipelihara oleh staf fakultas.
10. Website berhasil di-deploy menggunakan infrastruktur resmi universitas.

---

# 16. DOCUMENT APPROVAL

Dokumen ini menjadi acuan kebutuhan produk dalam proses analisis, perancangan, pengembangan, pengujian, dan implementasi website FKIP.

Persetujuan dokumen dilakukan oleh perwakilan pihak fakultas dan tim pengembang.

| Peran | Nama | Status |
|---|---|---|
| Perwakilan FKIP / Client | __________________ | Pending Signature |
| Project Manager | __________________ | Pending Signature |
| Technical Lead | __________________ | Pending Signature |

| Metadata | Detail |
|---|---|
| Document Version | 1.0.0 |
| Document Status | Final - Requirements Baseline |
| Prepared By | Tim Pengembang |
| Approval Date | Menunggu persetujuan |
| Last Updated | 8 Desember 2026 |

---

# 17. CONCLUSION

Website FKIP dirancang sebagai pusat informasi dan publikasi digital fakultas dengan pengelolaan konten terpusat.

Sistem dikembangkan menggunakan Laravel 13, PHP 8.3, dan MySQL dengan pendekatan Model-View-Controller (MVC) serta Role-Based Access Control (RBAC).

Website memiliki lima modul informasi utama, yaitu Profile, Program Studi, Struktur Organisasi, Berita, dan Pedoman, serta modul tambahan PMB yang terintegrasi melalui akses menuju sistem Penerimaan Mahasiswa Baru yang disediakan oleh universitas.

Sistem menyediakan tiga role pengguna internal, yaitu Super Admin, Faculty Leadership, dan Faculty Staff. Seluruh pengguna internal menggunakan satu halaman login dengan hak akses yang disesuaikan berdasarkan role masing-masing.

Super Admin memiliki kewenangan penuh terhadap sistem dan pengelolaan akun. Faculty Leadership serta Faculty Staff memiliki kewenangan CRUD terhadap seluruh konten website.

Infrastruktur deployment menggunakan hosting dan domain resmi universitas dengan ekstensi `.ac.id`, sedangkan keputusan penyimpanan gambar dan dokumen akan mengikuti kebijakan infrastruktur kampus.

Dengan ruang lingkup dan kebutuhan yang telah ditetapkan, website FKIP diharapkan menjadi media informasi resmi fakultas yang profesional, aman, mudah dikelola, dan dapat dikembangkan sesuai kebutuhan pada masa mendatang.

---

**END OF DOCUMENT**