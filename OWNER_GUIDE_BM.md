# Panduan Pemilik Laman Web
### MAS Kampong Bharu — Manual Penyelenggaraan Lengkap

> 🇬🇧 **English version available:** See [OWNER_GUIDE.md](./OWNER_GUIDE.md)

---

## Selamat Datang

Tahniah — laman web anda sudah aktif! Panduan ini ditulis khas untuk anda sebagai pemilik perniagaan. Anda tidak memerlukan sebarang pengetahuan teknikal untuk memastikan laman web anda sentiasa kemas kini dan menarik.

**Semua yang anda perlukan ada di dua tempat:**
1. **Google Drive** — tempat foto-foto anda disimpan
2. **Google Sheets** — tempat semua teks, senarai makanan, maklumat pasukan, dan kapsyen galeri anda disimpan

Itu sahaja. Tiada kod. Tiada kata laluan untuk sistem yang rumit. Tiada keperluan untuk menghubungi pembangun untuk kemaskini harian.

> **Peraturan utama:** Laman web anda secara automatik membaca Google Sheet anda setiap kali seseorang melawat halaman tersebut. Edit Sheet → pelawat akan melihat perubahan dengan serta-merta.

---

## Apa Yang Anda Perlukan

- Akaun **Google** (anda hampir pasti sudah mempunyainya)
- Pelayar web (Chrome, Firefox, Safari — mana-mana pun boleh)
- Itu sahaja ✓

---

## Gambaran Keseluruhan Laman Web Anda

Laman web anda mempunyai bahagian-bahagian berikut, mengikut urutan:

| Bahagian | Apa yang dipaparkan | Dikawal oleh |
|----------|---------------------|--------------|
| Bar pengumuman | Notis di bahagian paling atas (cth. jadual jalan warisan) | `site_config` → kunci `announcement` |
| Hero | Foto tajuk utama yang besar dan tagline | `site_config` → `hero_photo_url` |
| Jalur statistik | 125 tahun, 7 kampung, dll. — nombor tetap | Terbina dalam laman web |
| Lawat & Terokai | Empat kad "Makan / Berjalan / Gambar / Belajar" | Terbina dalam laman web |
| Sejarah Kami | Penerangan warisan dan foto pasukan | `site_config` → `about`, `about_2`, `about_photo_url` |
| Laluan Makanan | Kad hidangan dengan lokasi dan waktu | Tab `services` |
| Jalan Warisan | Jadual jalan dan hentian laluan | Terbina dalam laman web |
| Galeri | Grid foto dengan penapis kategori | Tab `gallery` |
| Pemimpin Komuniti | Kad ahli pasukan | Tab `team` |
| Rancang Lawatan | Pengangkutan, masa terbaik, jadual jalan | Terbina dalam laman web |
| Hubungi & Peta | E-mel, telefon, alamat, peta | Tab `site_config` |
| Pengaki | Logo, pautan, tarikh kemaskini terakhir | `site_config` → `last_updated` |

---

## Bahagian 1: Mengemaskini Kandungan Anda

### Cara Membuka Google Sheet Anda

1. Pergi ke [drive.google.com](https://drive.google.com)
2. Cari helaian bernama **"MAS Kampong Bharu — Website Content"**
3. Klik untuk membukanya
4. Anda akan melihat empat tab di bahagian bawah: `site_config`, `services`, `team`, `gallery`

Setiap tab mengawal bahagian laman web yang berlainan.

---

### Cara Mengedit Teks dalam Bahasa Inggeris dan Bahasa Melayu

Setiap teks pada laman web anda mempunyai **dua versi** — satu dalam Bahasa Inggeris, satu dalam Bahasa Melayu.

- Lajur yang berakhir dengan `_en` → teks Bahasa Inggeris
- Lajur yang berakhir dengan `_bm` → teks Bahasa Melayu

**Contoh (dalam tab `site_config`):**

| key | value_en | value_bm |
|-----|----------|----------|
| about | Kampong Bharu has stood for 125 years... | Kampong Bharu telah berdiri selama 125 tahun... |

**Untuk mengemaskini teks:**
1. Cari baris dengan `key` yang ingin anda ubah
2. Klik sel dalam lajur `value_en` dan taip teks Bahasa Inggeris baharu anda
3. Klik sel dalam lajur `value_bm` dan taip teks Bahasa Melayu baharu anda
4. Tekan **Enter** — perubahan disimpan secara automatik

> ⚠️ **Sentiasa isi kedua-dua lajur `_en` dan `_bm`.** Jika anda biarkan `_bm` kosong, laman web akan memaparkan teks Bahasa Inggeris kepada pelawat Bahasa Melayu — tetapi adalah lebih baik untuk mengisi kedua-duanya.

---

### Cara Mengemaskini Bar Pengumuman

Bar emas di bahagian paling atas setiap halaman dikawal oleh kunci `announcement` dalam `site_config`.

**Untuk mengemaskini pengumuman:**
1. Buka tab `site_config`
2. Cari baris di mana `key` = `announcement`
3. Kemaskini `value_en` dengan teks pengumuman Bahasa Inggeris anda
4. Kemaskini `value_bm` dengan versi Bahasa Melayu
5. Tekan **Enter**

**Untuk menyembunyikan bar pengumuman sepenuhnya:**
- Kosongkan kedua-dua sel `value_en` dan `value_bm`

> 💡 Kegunaan terbaik untuk bar pengumuman: acara khas, waktu operasi Ramadan, pembatalan jalan warisan, notis festival.

---

### Cara Mengemaskini Item Makanan

Item makanan dipaparkan dalam bahagian **"Di Mana Rasa Bertemu Tradisi"** dan disimpan dalam tab **`services`**.

**Untuk mengubah penerangan hidangan atau lokasi:**
1. Buka tab **`services`**
2. Cari baris untuk hidangan yang ingin anda kemaskini
3. Edit sel yang berkaitan — `description_en`, `description_bm`, `where_en`, `where_bm`, atau `hours`
4. Tekan **Enter**

**Untuk menambah hidangan baharu:**
1. Buka tab **`services`**
2. Tatal ke baris terakhir yang mempunyai data
3. Klik baris kosong di bawahnya dan isi setiap lajur:
   - `name_en` — Nama hidangan dalam Bahasa Inggeris (cth. `Bubur Lambuk`)
   - `name_bm` — Nama hidangan dalam Bahasa Melayu
   - `description_en` — 1–2 ayat dalam Bahasa Inggeris
   - `description_bm` — 1–2 ayat dalam Bahasa Melayu
   - `where_en` — Nama gerai dan jalan dalam Bahasa Inggeris
   - `where_bm` — Nama gerai dan jalan dalam Bahasa Melayu
   - `hours` — Waktu operasi, cth. `7:00 PG – 2:00 PTG` (sama untuk kedua-dua bahasa)
   - `photo_url` — Pautan imej terus Google Drive (lihat panduan muat naik foto di bawah)
   - `badge_en` — Label sudut pilihan, cth. `Seasonal` (biarkan kosong jika tiada)
   - `badge_bm` — Label yang sama dalam Bahasa Melayu, cth. `Bermusim`
   - `visible` — Taip `TRUE`

**Untuk menyembunyikan hidangan tanpa memadamnya:**
- Tukar sel `visible` daripada `TRUE` kepada `FALSE`

---

### Cara Menambah atau Mengeluarkan Ahli Pasukan

**Untuk menambah pemimpin komuniti baharu:**
1. Buka tab **`team`**
2. Klik baris kosong pertama di bahagian bawah
3. Isi:
   - `name` — Nama penuh (sama untuk kedua-dua bahasa)
   - `role_en` — Gelaran dalam Bahasa Inggeris (cth. `Chairman`)
   - `role_bm` — Gelaran dalam Bahasa Melayu (cth. `Pengerusi`)
   - `bio_en` — 1–2 ayat dalam Bahasa Inggeris
   - `bio_bm` — 1–2 ayat dalam Bahasa Melayu
   - `photo_url` — Pautan imej terus Google Drive
   - `visible` — Taip `TRUE`

**Untuk mengeluarkan ahli pasukan tanpa memadam baris:**
1. Cari baris mereka dalam tab `team`
2. Tukar sel `visible` daripada `TRUE` kepada `FALSE`
3. Mereka akan hilang daripada laman web dengan serta-merta

> ⚠️ **Jangan padam baris** — tukar `visible` kepada `FALSE` sebaliknya. Ini menjaga data anda selamat dan membolehkan anda memulihkannya kemudian.

---

### Cara Memuat Naik Foto dan Menambahnya ke Laman Web

Foto disimpan dalam **Google Drive**. Ikuti langkah-langkah ini dengan tepat:

**Langkah 1 — Muat naik foto**
1. Pergi ke [drive.google.com](https://drive.google.com)
2. Buka folder **"MAS Kampong Bharu — Website Photos"** anda
3. Klik **"+ New"** → **"File upload"**
4. Pilih foto anda dan tunggu sehingga muat naik selesai

**Langkah 2 — Dapatkan pautan boleh kongsi**
1. Klik kanan pada foto yang dimuat naik
2. Klik **"Share"**
3. Di bawah "General access", klik menu lungsur dan pilih **"Anyone with the link"**
4. Klik **"Copy link"** — anda kini mempunyai pautan seperti:
   `https://drive.google.com/file/d/1AbCdEfGhIj.../view?usp=sharing`

**Langkah 3 — Tukar kepada pautan imej terus**
Pautan di atas tidak berfungsi secara langsung sebagai imej. Anda perlu menukarnya.

Pautan anda mengandungi **ID Fail** — rentetan panjang antara `/d/` dan `/view`:
```
https://drive.google.com/file/d/[ID_FAIL_DI_SINI]/view?usp=sharing
```

Salin ID Fail sahaja, kemudian bina URL ini:
```
https://drive.google.com/uc?export=view&id=[ID_FAIL_DI_SINI]
```

**Contoh:**
- Pautan asal: `https://drive.google.com/file/d/1AbCdEfGhIjKlMnOpQrSt/view?usp=sharing`
- ID Fail: `1AbCdEfGhIjKlMnOpQrSt`
- URL imej terus: `https://drive.google.com/uc?export=view&id=1AbCdEfGhIjKlMnOpQrSt`

**Langkah 4 — Tampal ke dalam Sheet**
1. Pergi ke Google Sheet anda
2. Cari baris dan tab yang betul (cth. `gallery` untuk foto galeri, `team` untuk foto seseorang)
3. Tampal URL imej terus ke dalam lajur `photo_url` atau `image_url`
4. Tekan **Enter**

> ⚠️ **Kesilapan paling biasa** adalah menampal pautan perkongsian asal dan bukannya URL terus yang telah ditukar. Jika foto anda tidak muncul, semak bahawa URL bermula dengan `https://drive.google.com/uc?export=view&id=`

---

### Cara Menambah Foto ke Galeri

1. Muat naik foto anda ke Google Drive dan tukar pautan (lihat di atas)
2. Buka tab **`gallery`**
3. Tambah baris baharu di bahagian bawah:
   - `image_url` — pautan imej terus Google Drive
   - `caption_en` — kapsyen ringkas dalam Bahasa Inggeris (atau biarkan kosong)
   - `caption_bm` — kapsyen ringkas dalam Bahasa Melayu (atau biarkan kosong)
   - `category` — taip salah satu nilai ini dengan tepat: `architecture`, `food`, `culture`, atau `people`
   - `visible` — taip `TRUE`

> ⚠️ Nilai `category` mesti ditulis dalam **huruf kecil**. Jika anda menaip `Architecture` atau `FOOD`, butang penapis galeri tidak akan berfungsi dengan betul untuk foto tersebut.

> 💡 Penapis **"Semua"** sentiasa memaparkan setiap foto. Butang penapis lain (Seni Bina, Makanan, Budaya, Manusia) hanya memaparkan foto yang `category`-nya sepadan. Foto tanpa `category` yang ditetapkan hanya akan muncul di bawah "Semua".

---

### Cara Menyembunyikan Sebarang Item Tanpa Memadamnya

Dalam mana-mana tab (`services`, `team`, `gallery`), cari baris yang ingin anda sembunyikan dan:
1. Klik sel `visible`
2. Tukar `TRUE` kepada `FALSE`
3. Tekan **Enter**

Item tersebut hilang daripada laman web dengan serta-merta. Tukar kembali kepada `TRUE` untuk memulihkannya.

---

## Bahagian 2: Mengurus Kandungan Dwibahasa

### Memahami Lajur `_en` dan `_bm`

Setiap teks yang dibaca oleh pelawat anda wujud dalam dua versi:

| Akhiran lajur | Bahasa | Contoh lajur |
|---------------|--------|--------------|
| `_en` | Bahasa Inggeris | `name_en`, `description_en`, `where_en`, `value_en` |
| `_bm` | Bahasa Melayu | `name_bm`, `description_bm`, `where_bm`, `value_bm` |

Apabila pelawat mengklik butang **EN** dalam navigasi atas, mereka melihat semua teks `_en`.
Apabila mereka mengklik **BM**, mereka melihat semua teks `_bm`.

Pilihan bahasa mereka diingati — jadi apabila mereka melawat lain kali, laman web akan dibuka dalam bahasa pilihan mereka secara automatik.

---

### Tips untuk Memastikan Kedua-Dua Bahasa Sentiasa Dikemas Kini

- **Sentiasa kemaskini kedua-dua lajur pada masa yang sama.** Apabila anda mengubah nama hidangan atau penerangan dalam Bahasa Inggeris, kemaskini lajur Bahasa Melayu dalam sesi yang sama.
- Untuk `name` (nama orang), `hours`, `category`, `photo_url`, `image_url`, dan `visible` — tiada pembahagian bahasa. Satu nilai digunakan untuk kedua-dua bahasa.
- Untuk `where_en` / `where_bm` dalam tab makanan — anda biasanya boleh menyalin nilai yang sama ke dalam kedua-dua lajur jika nama gerai adalah sama dalam kedua-dua bahasa.
- Lajur `hours` (cth. `6:00 PG – 12:00 PTG`) adalah sama untuk kedua-dua bahasa — tidak perlu menduplikasinya.

---

### Apa Yang Berlaku Jika Lajur `_bm` Dibiarkan Kosong?

**Laman web tidak akan rosak.** Jika sel `_bm` kosong, laman web secara automatik memaparkan teks Bahasa Inggeris (`_en`) kepada pelawat Bahasa Melayu sebaliknya.

Ini adalah gelagat "sandaran". Ia memastikan halaman tidak pernah memaparkan ruang kosong.

Walau bagaimanapun, pelawat Bahasa Melayu akan melihat teks Bahasa Inggeris di tempat tersebut. **Sentiasa berusaha untuk mengisi kedua-dua lajur** bagi memberikan pengalaman terbaik kepada setiap pelawat.

---

## Bahagian 3: Menggunakan Semula Laman Web (Memuat Naik Semula ke Netlify dalam 60 Saat)

Oleh kerana laman web anda membaca Google Sheet secara langsung pada setiap lawatan, **kebanyakan kemaskini berlaku secara automatik** — anda tidak perlu memuat naik semula apa-apa untuk perubahan teks, foto, atau senarai makanan.

Anda hanya perlu memuat naik semula `index.html` jika pembangun anda telah membuat perubahan pada fail laman web itu sendiri (cth. mengemaskini susun atur atau menambah bahagian baharu).

**Langkah-langkah untuk memuat naik semula:**
1. Anda akan menerima fail `index.html` yang dikemas kini daripada pembangun anda
2. Pergi ke [netlify.com](https://netlify.com) dan log masuk
3. Klik nama laman web anda dalam papan pemuka
4. Cari tab **"Deploys"**
5. Seret dan lepaskan fail `index.html` baharu ke kawasan deploy
6. Tunggu kira-kira 10 saat — laman web anda dikemas kini ✓

> 💡 Itu sahaja. Netlify mengendalikan segala-galanya secara automatik.

---

## Bahagian 4: Domain Tersuai (Pilihan)

Jika anda ingin laman web anda berada di alamat seperti `www.maskampongbharu.org.my` dan bukannya URL yang dijana oleh Netlify:

1. **Dalam Netlify:**
   - Pergi ke laman web anda → **"Domain settings"**
   - Klik **"Add custom domain"**
   - Taip nama domain anda dan klik **"Verify"**
   - Netlify akan menunjukkan rekod DNS yang perlu ditambah

2. **Di pendaftar domain anda** (cth. Exabytes, Shinjiru — tempat anda membeli domain):
   - Log masuk dan cari **"DNS Management"** atau **"DNS Settings"**
   - Tambah rekod yang diberikan oleh Netlify:
     - **Rekod CNAME**: `www` → nilai yang diberikan oleh Netlify
     - **Rekod A** (jika perlu): `@` → alamat IP yang diberikan oleh Netlify
   - Simpan perubahan

3. **Tunggu 24–48 jam** untuk perubahan berkuat kuasa di seluruh dunia

> ⚠️ Perubahan DNS boleh mengambil masa sehingga 48 jam untuk disebarkan. Laman web anda mungkin menunjukkan URL lama sementara waktu — ini adalah perkara biasa.

---

## Bahagian 5: Penyelesaian Masalah

### 1. Perubahan dalam Sheet saya tidak muncul di laman web

**Punca paling biasa:** Pelayar anda memaparkan versi lama (tersimpan dalam cache) halaman tersebut.

**Penyelesaian:** Tekan **Ctrl + Shift + R** (Windows/Linux) atau **Cmd + Shift + R** (Mac) untuk muat semula paksa. Ini memaksa pelayar untuk memuatkan semula segala-galanya secara segar daripada Sheet.

Jika masalah berterusan, tunggu 1–2 minit dan cuba lagi. Google Sheets mungkin mengambil sedikit masa untuk menerbitkan kemaskini.

---

### 2. Foto tidak muncul — terdapat imej rosak atau ruang kosong

**Punca paling biasa:** URL foto dalam Sheet adalah salah, atau fail tidak dikongsi secara awam.

**Penyelesaian:**
1. Buka tab yang berkaitan dan cari sel `photo_url` atau `image_url`
2. Pastikan URL bermula dengan: `https://drive.google.com/uc?export=view&id=`
3. Pastikan fail Google Drive dikongsi sebagai **"Anyone with the link"**
4. Salin URL daripada Sheet, tampalkan dalam tab pelayar baharu, dan tekan Enter — anda sepatutnya melihat foto tersebut

> ⚠️ Kesilapan biasa adalah menampal URL perkongsian (yang berakhir dengan `/view?usp=sharing`) dan bukannya URL terus yang telah ditukar.

---

### 3. Butang penapis galeri tidak berfungsi dengan betul

**Punca paling biasa:** Nilai `category` dalam tab `gallery` tidak ditulis dalam huruf kecil.

**Penyelesaian:**
1. Buka tab `gallery`
2. Semak setiap baris dalam lajur `category`
3. Pastikan nilai ditulis dalam huruf kecil: `architecture`, `food`, `culture`, atau `people`
4. Betulkan mana-mana baris yang menggunakan huruf besar (cth. tukar `Architecture` kepada `architecture`)

---

### 4. Togol bahasa (EN / BM) tidak menukar kandungan

**Punca paling biasa:** Lajur `_bm` dalam Sheet anda belum diisi.

**Semak:**
1. Buka Sheet anda dan lihat tab `services`, `team`, dan `gallery`
2. Pastikan setiap lajur `_bm` mempunyai teks di dalamnya
3. Jika kosong, laman web memaparkan teks Bahasa Inggeris sebagai sandaran — ia kelihatan seperti bahasa tidak bertukar

**Penyelesaian:** Isi lajur `_bm` untuk mana-mana baris yang kosong.

---

### 5. Keseluruhan halaman memaparkan kandungan placeholder dan bukannya data Sheet saya

**Punca paling biasa:** Google Sheet tidak diterbitkan ke web, atau ID Sheet dalam fail laman web adalah salah.

**Penyelesaian:**
1. Buka Google Sheet anda
2. Klik **File** → **Share** → **Publish to web**
3. Pastikan **"Entire Document"** dan **"Comma-separated values (.csv)"** dipilih
4. Klik **"Publish"** (jika belum diterbitkan)
5. Jika masalah berterusan, hubungi pembangun anda untuk mengesahkan ID Sheet dalam `index.html`

---

## Kad Rujukan Pantas

```
╔══════════════════════════════════════════════════════════════╗
║        MAS KAMPONG BHARU — HELAIAN PANDUAN LAMAN WEB        ║
╠══════════════════════════════════════════════════════════════╣
║ KEMASKINI BAR PENGUMUMAN ║ site_config → kunci announcement  ║
║ KEMASKINI FOTO HERO      ║ site_config → hero_photo_url      ║
║ KEMASKINI TEKS TENTANG   ║ site_config → about, about_2      ║
║ KEMASKINI ITEM MAKANAN   ║ tab services → edit mana-mana baris║
║ TAMBAH ITEM MAKANAN      ║ tab services → baris baharu → TRUE ║
║ TAMBAH AHLI PASUKAN      ║ tab team → baris baharu → TRUE     ║
║ TAMBAH FOTO GALERI       ║ tab gallery → baris baharu → TRUE  ║
║ TETAPKAN KATEGORI GALERI ║ tab gallery → lajur category       ║
║                          ║ (architecture/food/culture/        ║
║                          ║  people — mesti huruf kecil)       ║
║ SEMBUNYIKAN SEBARANG     ║ lajur visible → FALSE              ║
║ TAMBAH FOTO              ║ Muat naik ke Drive → kongsi →      ║
║                          ║ uc?export=view&id=ID_FAIL          ║
║ MUAT SEMULA PELAYAR      ║ Ctrl+Shift+R / Cmd+Shift+R         ║
║ MUAT NAIK SEMULA LAMAN   ║ Netlify → Deploys → seret fail     ║
╠══════════════════════════════════════════════════════════════╣
║ PERATURAN UTAMA:                                             ║
║  • Sentiasa isi kedua-dua lajur _en DAN _bm                  ║
║  • Nilai category mesti huruf kecil                          ║
║  • Gunakan format uc?export=view&id= untuk semua URL foto    ║
╚══════════════════════════════════════════════════════════════╝
```

---

*Jika anda memerlukan bantuan, hubungi pembangun web anda dengan tangkapan skrin masalah dan nyatakan tab/lajur mana dalam Sheet yang anda sedang edit.*
