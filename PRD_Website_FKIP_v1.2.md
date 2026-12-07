# Product Requirements Document (PRD)
## Website Resmi Fakultas Keguruan dan Ilmu Pendidikan (FKIP)

| Metadata | Nilai |
|---|---|
| Versi | 1.2 |
| Status | Baseline untuk System Design, masih memuat klarifikasi terbuka |
| Tanggal | 7 Desember 2026 |
| Produk | Website Resmi FKIP |
| Bahasa antarmuka | Bahasa Indonesia |

---

## 1. Pendahuluan

### 1.1 Latar Belakang
FKIP membutuhkan website resmi sebagai pusat informasi fakultas yang dapat diakses publik serta sarana bagi pengelola internal untuk memperbarui konten secara terstruktur melalui dashboard administrasi.

### 1.2 Tujuan Dokumen
PRD ini mendefinisikan tujuan produk, pengguna, ruang lingkup, kebutuhan fungsional dan nonfungsional, aturan bisnis, serta kriteria penerimaan. Dokumen menjadi acuan bagi System Design, implementasi, dan pengujian.

### 1.3 Tujuan Produk
1. Menyediakan informasi resmi FKIP yang mudah diakses.
2. Menampilkan profil, program studi, berita, pedoman, dan informasi kontak.
3. Memungkinkan pengelola memperbarui konten tanpa mengubah kode aplikasi.
4. Menyediakan proses persetujuan berita sebelum publikasi.
5. Menampilkan struktur organisasi yang dapat dikelola secara dinamis.

## 2. Visi dan Sasaran Produk

### 2.1 Visi
Menjadi kanal informasi digital resmi FKIP yang informatif, mudah digunakan, responsif, dan dapat dikelola secara berkelanjutan.

### 2.2 Sasaran
- Informasi fakultas tersedia secara terpusat.
- Pengunjung dapat menemukan informasi utama dengan navigasi yang jelas.
- Pengelola dapat memperbarui konten melalui dashboard.
- Berita publik melewati proses persetujuan Dekan atau Wakil Dekan.
- Hak akses internal diterapkan berdasarkan role dan permission.

## 3. Pengguna dan Aktor

### 3.1 Pengunjung Publik
Kelompok yang dilayani mencakup calon mahasiswa, mahasiswa, dosen, alumni, masyarakat umum, dan orang tua/wali. Seluruhnya menggunakan website tanpa login dan memiliki pola akses publik yang sama.

### 3.2 Pengguna Internal
| Role | Deskripsi | Hak akses tingkat tinggi |
|---|---|---|
| Dekan | Pimpinan fakultas | Akses penuh terhadap sistem |
| Wakil Dekan | Pimpinan/wakil pimpinan | Akses berdasarkan permission yang diberikan; dapat menyetujui atau menolak berita |
| Staf Fakultas | Pengelola operasional | Akses berdasarkan permission yang diberikan; dapat menyiapkan dan mengajukan berita |

Detail permission Wakil Dekan dan Staf perlu ditetapkan bersama klien. Nama role saja tidak boleh dianggap otomatis memberikan akses ke semua tindakan.

## 4. Ruang Lingkup Produk

### 4.1 Public Website
- Homepage
- Profil Fakultas
- Sejarah
- Visi dan Misi
- Struktur Organisasi
- Program Studi
- Berita
- Pedoman
- PMB (tautan ke website PMB FKIP yang sudah tersedia)
- Kontak Kami

### 4.2 Admin Dashboard
- Login dan logout
- Dashboard ringkasan
- Pengelolaan konten sesuai permission
- Pengelolaan struktur organisasi
- Pengelolaan program studi
- Pengelolaan berita dan proses persetujuan
- Pengelolaan dokumen pedoman
- Pengelolaan pengguna dan permission sesuai kewenangan

### 4.3 Di Luar Ruang Lingkup
- Website multibahasa
- Akun/login mahasiswa atau dosen untuk layanan akademik
- SIAKAD, KRS, KHS, nilai, dan layanan akademik internal
- Sistem PMB internal
- Pembayaran online/payment gateway
- Tracer study
- Aplikasi mobile native

## 5. Kebutuhan Fungsional

Prioritas: **Must** = wajib untuk rilis awal; **Should** = penting namun dapat dijadwalkan setelah kebutuhan inti.

### 5.1 Authentication dan Authorization
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-001 | Sistem menyediakan halaman login untuk pengguna internal. | Must |
| FR-002 | Sistem memvalidasi kredensial pengguna. | Must |
| FR-003 | Sistem menyediakan logout. | Must |
| FR-004 | Dashboard hanya dapat diakses pengguna yang telah terautentikasi. | Must |
| FR-005 | Sistem membatasi tindakan berdasarkan role dan permission. | Must |
| FR-006 | Dekan memiliki akses penuh terhadap fitur administrasi. | Must |
| FR-007 | Wakil Dekan dan Staf hanya dapat menjalankan tindakan yang diizinkan. | Must |
| FR-008 | Sistem dapat mengaktifkan atau menonaktifkan akun pengguna oleh pihak berwenang. | Should |
| FR-009 | Sistem menyediakan pengelolaan pengguna sesuai permission. | Must |
| FR-010 | Sistem menyimpan informasi dasar pengguna dan role. | Must |
| FR-011 | Sistem menolak akses yang tidak memiliki permission. | Must |

### 5.2 Homepage
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-012 | Sistem menampilkan homepage FKIP. | Must |
| FR-013 | Homepage menampilkan identitas dan informasi ringkas fakultas. | Must |
| FR-014 | Homepage menyediakan navigasi ke halaman utama. | Must |
| FR-015 | Homepage dapat menampilkan berita terbaru yang telah dipublikasikan. | Must |
| FR-016 | Homepage dapat menampilkan tautan/akses cepat ke informasi penting. | Should |
| FR-017 | Homepage menampilkan elemen visual resmi fakultas. | Must |
| FR-018 | Konten homepage dapat dikelola melalui dashboard sesuai permission. | Must |
| FR-019 | Homepage responsif pada desktop, tablet, dan perangkat mobile. | Must |

### 5.3 Profil, Sejarah, Visi dan Misi
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-020 | Pengunjung dapat melihat profil fakultas. | Must |
| FR-021 | Pengunjung dapat melihat sejarah fakultas. | Must |
| FR-022 | Pengunjung dapat melihat visi dan misi fakultas. | Must |
| FR-023 | Pengelola berwenang dapat memperbarui konten tersebut melalui dashboard. | Must |

### 5.4 Struktur Organisasi
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-024 | Pengunjung dapat melihat struktur organisasi fakultas. | Must |
| FR-025 | Struktur organisasi dikelola secara dinamis melalui dashboard. | Must |
| FR-026 | Pengelola dapat menambah, mengubah, dan menghapus entri organisasi sesuai permission. | Must |
| FR-027 | Struktur mendukung hubungan hierarkis antarposisi/entri. | Must |
| FR-028 | Entri organisasi dapat menyimpan nama jabatan/posisi. | Must |
| FR-029 | Entri organisasi dapat menyimpan nama pejabat/personel. | Must |
| FR-030 | Foto personel dapat disimpan jika tersedia dan disepakati. | Should |
| FR-031 | Website publik hanya menampilkan data organisasi yang berstatus tampil/publik. | Must |

### 5.5 Program Studi
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-032 | Pengunjung dapat melihat daftar program studi. | Must |
| FR-033 | Pengunjung dapat melihat detail program studi. | Must |
| FR-034 | Detail dapat memuat deskripsi dan informasi program studi. | Must |
| FR-035 | Pengelola berwenang dapat menambah program studi. | Must |
| FR-036 | Pengelola berwenang dapat mengubah dan menghapus program studi. | Must |
| FR-037 | Pengelola dapat mengatur status tampil program studi. | Must |

### 5.6 Berita dan Persetujuan
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-038 | Pengunjung dapat melihat daftar berita yang dipublikasikan. | Must |
| FR-039 | Pengunjung dapat membaca detail berita. | Must |
| FR-040 | Pengelola berwenang dapat membuat berita. | Must |
| FR-041 | Pengelola berwenang dapat mengubah berita sesuai aturan status dan permission. | Must |
| FR-042 | Staf dapat mengajukan berita untuk persetujuan. | Must |
| FR-043 | Dekan dapat menyetujui atau menolak berita. | Must |
| FR-044 | Wakil Dekan dapat menyetujui atau menolak berita. | Must |
| FR-045 | Sistem mencatat keputusan persetujuan/penolakan dan pelakunya. | Must |
| FR-046 | Berita Draft atau Pending Approval tidak ditampilkan kepada publik. | Must |
| FR-047 | Hanya berita yang telah memenuhi status publikasi yang dapat ditampilkan. | Must |
| FR-048 | Sistem mendukung status Draft, Pending Approval, Revision Required, Rejected, Approved, dan Published. | Must |
| FR-049 | Sistem menyimpan metadata berita seperti judul, isi, penulis, tanggal, kategori, dan gambar bila tersedia. | Must |

### 5.7 Pedoman
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-050 | Pengunjung dapat melihat daftar pedoman. | Must |
| FR-051 | Pengunjung dapat mengunduh dokumen pedoman. | Must |
| FR-052 | Pengelola berwenang dapat mengunggah dokumen pedoman. | Must |
| FR-053 | Pengelola berwenang dapat memperbarui metadata dan dokumen pedoman. | Must |
| FR-054 | Sistem membatasi jenis dan ukuran file sesuai konfigurasi keamanan. | Must |
| FR-055 | Sistem menyimpan metadata dokumen. | Must |
| FR-056 | Pengelola dapat mengatur status tampil pedoman. | Must |

### 5.8 PMB
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-057 | Website menyediakan tautan menuju website PMB FKIP yang sudah ada. | Must |
| FR-058 | Tautan PMB dapat dikelola oleh pengguna berwenang. | Should |
| FR-059 | Sistem mengarahkan pengunjung ke website PMB eksternal. | Must |

### 5.9 Kontak Kami
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-060 | Pengunjung dapat melihat informasi kontak fakultas. | Must |
| FR-061 | Halaman kontak dapat menampilkan alamat dan informasi komunikasi. | Must |
| FR-062 | Halaman kontak dapat menampilkan peta/lokasi jika data tersedia. | Should |
| FR-063 | Halaman kontak dapat menampilkan tautan media sosial resmi jika tersedia. | Should |

### 5.10 Workflow dan Audit
| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-064 | Sistem menyediakan status workflow berita. | Must |
| FR-065 | Sistem mencatat waktu pengajuan berita. | Must |
| FR-066 | Sistem mencatat pihak yang mengajukan berita. | Must |
| FR-067 | Sistem mencatat pihak yang menyetujui/menolak berita. | Must |
| FR-068 | Sistem dapat menyimpan catatan/reason dari reviewer. | Should |
| FR-069 | Sistem membedakan status persetujuan dari status publikasi jika proses bisnis mengharuskannya. | Must |
| FR-070 | Sistem mencegah pengguna tanpa kewenangan mengubah status approval. | Must |
| FR-071 | Sistem menyimpan timestamp pembuatan dan perubahan data penting. | Must |
| FR-072 | Sistem menyediakan riwayat keputusan approval berita. | Must |
| FR-073 | Sistem dapat menampilkan konten publik hanya sesuai status publikasinya. | Must |

## 6. User Stories

| ID | Sebagai | Saya ingin | Sehingga |
|---|---|---|---|
| US-01 | Pengunjung | melihat profil dan informasi FKIP | memahami identitas fakultas |
| US-02 | Calon mahasiswa | melihat program studi | memperoleh informasi pilihan studi |
| US-03 | Pengunjung | membaca berita terbaru | mengetahui kegiatan dan pengumuman |
| US-04 | Pengunjung | mengunduh pedoman | memperoleh dokumen resmi |
| US-05 | Pengunjung | mengakses tautan PMB | menuju kanal penerimaan mahasiswa |
| US-06 | Staf | membuat dan mengajukan berita | berita dapat ditinjau pimpinan |
| US-07 | Dekan/Wakil Dekan | meninjau dan memutuskan berita | publikasi mengikuti tata kelola |
| US-08 | Pengelola berwenang | mengelola struktur organisasi | informasi organisasi tetap mutakhir |
| US-09 | Dekan | mengelola akses internal | keamanan sistem terjaga |

## 7. Matriks Role dan Permission

| Fitur/Aksi | Dekan | Wakil Dekan | Staf |
|---|---|---|---|
| Akses dashboard | Penuh | Sesuai permission | Sesuai permission |
| Kelola konten | Penuh | Sesuai permission | Sesuai permission |
| Kelola struktur organisasi | Penuh | Sesuai permission | Sesuai permission |
| Buat/ajukan berita | Ya | Jika diberi permission | Ya |
| Approve/reject berita | Ya | Ya | Tidak secara default |
| Kelola pengguna | Penuh | Belum ditetapkan | Belum ditetapkan |
| Kelola permission | Penuh | Belum ditetapkan | Belum ditetapkan |

Permission final Wakil Dekan dan Staf harus dikonfirmasi klien. Implementasi harus memeriksa permission pada setiap aksi, bukan hanya menyembunyikan menu.

## 8. Business Rules

| ID | Aturan |
|---|---|
| BR-001 | Dashboard hanya dapat diakses pengguna yang telah login. |
| BR-002 | Dekan memiliki akses penuh terhadap sistem. |
| BR-003 | Wakil Dekan dan Staf bekerja berdasarkan permission. |
| BR-004 | Berita memerlukan persetujuan Dekan atau Wakil Dekan sebelum publikasi. |
| BR-005 | Draft dan Pending Approval tidak dapat diakses publik. |
| BR-006 | Keputusan approval/rejection harus tercatat. |
| BR-007 | Struktur organisasi dikelola secara dinamis. |
| BR-008 | Pengunjung publik hanya melihat konten yang telah dipublikasikan/ditampilkan. |
| BR-009 | Bahasa website adalah Bahasa Indonesia saja. |
| BR-010 | Pengelolaan pengguna dibatasi oleh kewenangan. |

## 9. Alur Persetujuan Berita

Status yang direncanakan:

`Draft → Pending Approval → (Revision Required | Rejected | Approved) → Published`

- Staf dapat menyiapkan dan mengajukan berita.
- Dekan atau Wakil Dekan dapat menyetujui atau menolak.
- Berita yang memerlukan revisi dapat dikembalikan kepada penulis/pengelola.
- Berita yang belum memenuhi status publikasi tidak ditampilkan ke publik.
- Apakah status Approved otomatis menjadi Published atau memerlukan tindakan publish terpisah masih menunggu konfirmasi klien.

## 10. Data Utama

Entitas awal yang diperkirakan diperlukan:

- users
- roles
- permissions
- role_permissions
- faculty_profiles
- histories
- visions_missions
- organizations
- study_programs
- news
- categories
- guidelines
- media
- content_approvals
- settings

Daftar dan struktur final ditentukan pada tahap ERD dan Database Design.

## 11. Non-Functional Requirements

| ID | Kategori | Kebutuhan |
|---|---|---|
| NFR-001 | Performance | Halaman utama dan halaman konten harus memiliki waktu muat yang wajar pada koneksi umum. Target numerik ditetapkan saat pengujian. |
| NFR-002 | Responsive | Antarmuka mendukung desktop, tablet, dan mobile. |
| NFR-003 | Security | Password disimpan menggunakan hashing yang aman. |
| NFR-004 | Security | Seluruh input divalidasi dan output ditangani untuk mengurangi risiko XSS, SQL injection, dan serangan umum lainnya. |
| NFR-005 | Authorization | Setiap aksi admin dilindungi middleware/policy/permission yang sesuai. |
| NFR-006 | Availability | Target ketersediaan layanan ditetapkan bersama klien/penyedia hosting. |
| NFR-007 | SEO | Halaman publik memiliki title, meta description, URL yang jelas, dan struktur konten semantik. |
| NFR-008 | Usability | Navigasi publik dan dashboard konsisten dan mudah dipahami. |
| NFR-009 | Maintainability | Kode terstruktur, terdokumentasi, dan menggunakan konvensi framework. |
| NFR-010 | Compatibility | Mendukung browser modern yang umum digunakan. |
| NFR-011 | Backup | Database dan file penting memiliki strategi backup dan pemulihan. |
| NFR-012 | Accessibility | Kontras, label form, navigasi keyboard, dan teks alternatif diperhatikan. |
| NFR-013 | File Handling | Upload file dibatasi berdasarkan tipe, ukuran, dan validasi konten. |

## 12. Rekomendasi Teknologi

| Komponen | Rekomendasi |
|---|---|
| Backend | Laravel 12/13 |
| PHP | 8.3/8.4/8.5, mengikuti matriks kompatibilitas versi framework dan dependency |
| Database | MySQL |
| Frontend | Laravel Blade |
| CSS | Tailwind CSS |
| ORM | Eloquent |
| Authorization | Laravel Policies/Gates atau Spatie Laravel Permission |
| Version Control | Git |
| Repository | GitHub atau platform setara |

CodeIgniter 4 tetap menjadi alternatif sesuai keputusan klien. Versi final harus dipilih setelah memeriksa kompatibilitas runtime, framework, dan dependency.

## 13. Acceptance Criteria

Rilis awal dapat diterima apabila:

- Pengunjung dapat membuka seluruh halaman publik yang termasuk ruang lingkup.
- Konten yang dikelola dapat diperbarui melalui dashboard sesuai permission.
- Struktur organisasi dapat diatur secara dinamis dan ditampilkan dengan hierarki yang benar.
- Berita dapat diajukan, ditinjau, disetujui/ditolak, dan ditampilkan sesuai status.
- Pengunjung tidak dapat melihat berita yang belum dipublikasikan.
- Pedoman dapat diunggah oleh pengelola dan diunduh pengunjung.
- Tautan PMB mengarah ke website PMB yang benar.
- Dashboard dan aksi admin terlindungi autentikasi serta authorization.
- Tampilan dapat digunakan pada desktop dan perangkat mobile.
- Tidak ada fitur multilingual.

## 14. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Permission belum rinci | Akses berlebih atau fitur terhambat | Validasi matriks permission bersama klien |
| Workflow approval belum final | Perubahan desain database dan proses | Konfirmasi transisi status sebelum implementasi |
| Konten dari klien terlambat | Pengisian konten dan pengujian tertunda | Tetapkan format dan tenggat penyerahan konten |
| File upload tidak aman | Risiko keamanan dan penyimpanan | Validasi tipe/ukuran, storage privat bila perlu, dan kontrol akses |
| Versi stack tidak kompatibel | Hambatan instalasi/deployment | Verifikasi kompatibilitas sebelum inisialisasi proyek |

## 15. Milestone Tingkat Tinggi

1. Finalisasi PRD dan klarifikasi klien.
2. System Design: diagram, ERD, arsitektur, database, UI/UX.
3. Setup repository dan fondasi aplikasi.
4. Implementasi autentikasi, role, dan permission.
5. Implementasi modul konten dan struktur organisasi.
6. Implementasi berita dan approval workflow.
7. Implementasi pedoman, PMB link, dan kontak.
8. Testing, UAT, perbaikan, deployment.
9. Handover dan dokumentasi operasional.

## 16. Open Questions

| No. | Pertanyaan | Status |
|---|---|---|
| 1 | Apakah konten selain berita memerlukan approval? | Pending |
| 2 | Apakah Wakil Dekan boleh mengelola akun pengguna? | Pending |
| 3 | Apakah Staf boleh menghapus konten? | Pending |
| 4 | Apakah penulis berita boleh menyetujui berita sendiri? Rekomendasi: tidak. | Pending |
| 5 | Apakah approval otomatis mempublikasikan berita? | Pending |
| 6 | Apakah perubahan berita yang sudah terbit perlu approval ulang? | Pending |
| 7 | Apakah foto pejabat pada struktur organisasi wajib? | Pending |
| 8 | Framework dan versi final yang dipilih klien? | Pending |
| 9 | URL resmi website PMB FKIP? | Pending |
| 10 | Target hosting, domain, backup, dan availability? | Pending |

---

## 17. Definition of Done

PRD dianggap siap menjadi baseline implementasi apabila:
- [ ] Ruang lingkup dan fitur utama disetujui klien.
- [ ] Role dan permission telah dikonfirmasi.
- [ ] Workflow berita telah dikonfirmasi.
- [ ] Kriteria penerimaan dapat diuji.
- [ ] Open questions yang memengaruhi desain inti telah diselesaikan atau diberi keputusan sementara yang disetujui.
- [ ] Perubahan kebutuhan setelah baseline dicatat melalui change log.

**Catatan:** PRD v1.2 merupakan baseline kerja. Bagian yang berstatus Pending bukan keputusan final klien.
