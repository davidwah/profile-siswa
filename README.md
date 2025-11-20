# Profile Siswa - SKOMDA

Proyek ini adalah tampilan profil siswa dengan desain modern, responsif, dan dinamis.


## ✏️ Cara Mengubah Konten

### 1. Mengubah Foto Profil
Buka file `index.html`, cari bagian berikut:
```html
<img src="https://ui-avatars.com/api/?name=Cloud+Engineer&background=random&size=200" alt="Profile Image">
```

**Opsi A - Menggunakan URL gambar:**
```html
<img src="URL_GAMBAR_ANDA" alt="Profile Image">
```

**Opsi B - Menggunakan file lokal:**
1. Letakkan foto Anda di folder project (misal: `foto.jpg`)
2. Ganti menjadi:
```html
<img src="foto.jpg" alt="Profile Image">
```

### 2. Mengubah Nama
Cari baris:
```html
<div class="name">Nama Siswa</div>
```
Ubah `Nama Siswa` dengan nama Anda.

### 3. Mengubah Role/Jabatan
Cari baris:
```html
<div class="role">DTP Cloud Engineer</div>
```
Ubah `DTP Cloud Engineer` dengan role/jurusan Anda (contoh: `Web Developer`, `Network Engineer`, dll).

### 4. Mengubah Kelas
Cari bagian:
```html
<div class="info-item">
    <span class="label">Kelas</span>
    <span class="value">XI SIJA / TJAT </span>
</div>
```
Ubah `XI SIJA / TJAT` dengan kelas Anda (contoh: `XII RPL 1`, `XI TKJ 2`, dll).

### 5. Mengubah Hobby
Cari bagian:
```html
<div class="info-item">
    <span class="label">Hobby</span>
    <span class="value">Coding & Gaming</span>
</div>
```
Ubah `Coding & Gaming` dengan hobby Anda.

### 6. Mengubah URL Sosial Media

**Instagram:**
Cari baris:
```html
<a href="https://www.instagram.com/#" class="social-icon instagram">
```
Ubah `#` dengan username Instagram Anda:
```html
<a href="https://www.instagram.com/username_anda" class="social-icon instagram">
```

**LinkedIn:**
Cari baris:
```html
<a href="https://www.linkedin.com/in/#" class="social-icon linkedin">
```
Ubah `#` dengan username LinkedIn Anda:
```html
<a href="https://www.linkedin.com/in/username_anda" class="social-icon linkedin">
```

## 🚀 Cara Menggunakan

1. Download atau clone repository ini
2. Ubah konten sesuai dengan data Anda (ikuti panduan di atas)
3. Buka file `index.html` di browser
4. Selesai!

## 📁 Struktur File

```
smk-telkom-profile/
│
├── index.html          # File HTML utama
├── style.css           # File CSS untuk styling
└── README.md           # Dokumentasi project
```

## 🎨 Kustomisasi Warna

Jika ingin mengubah warna, edit file `style.css`:

- **Background gradient**: Line 9-11 (body)
- **Card border color**: Line 42 (pic img border)
- **Role text gradient**: Line 66 (role background)
- **Social media hover colors**: Line 132-139

## 🎨 Fitur

- **Desain Modern**: Menggunakan glassmorphism effect dengan backdrop blur
- **Fully Responsive**: Otomatis menyesuaikan tampilan untuk semua perangkat (mobile, tablet, desktop)
- **Animasi Smooth**: Hover effect dan transisi yang halus
- **Social Media Icons**: Terintegrasi dengan Font Awesome icons


## 📝 Lisensi

Free to use untuk project sekolah atau personal.

---

**Dibuat untuk DTP Cloud Engineer**