# Corofight

Corofight adalah website edukasi satu halaman tentang pencegahan COVID-19 dari tahun 2020, dengan animasi Lottie. Project ini sekaligus jadi tempat belajar cara menampilkan animasi Lottie di halaman web.

![Tampilan halaman Corofight](https://user-images.githubusercontent.com/46257169/173133857-40825765-7096-463a-b66c-a9b23ff944fc.png)

Halaman demo: https://corofight.netlify.app/

## Status

Repo ini diarsipkan pada Desember 2026 dan hanya bisa dibaca (read-only). Isi halamannya ditulis pada 2020. Kamu masih bisa clone atau fork, tapi tidak ada perbaikan atau pembaruan lagi.

**Saran kesehatan di halaman ini berasal dari tahun 2020. Jangan dijadikan acuan untuk sekarang.** Untuk informasi terbaru, buka sumber resmi:

- [World Health Organization (WHO): coronavirus](https://www.who.int/health-topics/coronavirus)
- [Kementerian Kesehatan Republik Indonesia](https://kemkes.go.id/)
- [Kementerian Kesehatan: Infeksi Emerging](https://infeksiemerging.kemkes.go.id/)

## Fitur

- Kartu pembuka dengan animasi virus yang bergerak
- Lima kartu pencegahan, masing-masing dengan animasinya sendiri: jangan bersalaman, pakai masker, cuci tangan pakai sabun, cuci tangan selama 20 detik, dan lindungi diri kamu
- Kartu muncul perlahan (fade in) saat halaman di-scroll
- Link dari menu ke halaman kesehatan di Halodoc

Bagian Lottie-nya pendek dan gampang dipakai ulang. Elemen apa pun yang punya class `bodymovin` dan path di `data-icon` akan memutar file animasi tersebut:

```html
<div class="bodymovin" data-icon="assets/json/corona-virus.json"></div>
```

Kode yang menjalankannya ada di `assets/scripts/lottie.js`. Kode ini butuh jQuery dan lottie-web di halaman yang sama.

## Dibuat dengan

- HTML, CSS, dan JavaScript
- Bootstrap 5.0.0-alpha1, dengan Popper 1.16.0
- jQuery 3.3.1
- lottie-web (bodymovin) 5.7.1
- AOS 2.3.1 untuk efek scroll
- Font Inter dari Google Fonts

Semua library dimuat dari CDN publik, jadi kamu butuh koneksi internet.

## Cara menjalankan di komputer kamu

Yang perlu disiapkan: Git, web browser, dan web server lokal yang sederhana. Halaman ini memuat animasinya dari file JSON terpisah, dan browser biasanya memblokir file itu kalau `index.html` dibuka dengan klik dua kali.

```bash
git clone https://github.com/syauqi/corofight.git
cd corofight
python3 -m http.server 8000
```

Setelah itu buka http://localhost:8000 di browser. Di Windows, perintahnya bisa jadi `python`, bukan `python3`.

Kalau tidak punya Python, kamu bisa pakai static server lain, misalnya ekstensi Live Server di Visual Studio Code.

## Keterbatasan

- Teks di bawah setiap judul masih lorem ipsum. Hanya judulnya yang berisi konten asli.
- Halamannya mencampur bahasa Indonesia dan bahasa Inggris.
- Ketiga link di menu membuka halaman Halodoc yang sama. Halodoc adalah website terpisah dan bukan bagian dari project ini.
- Tombol "Mulai Sekarang" hanya menampilkan efek kecil, tidak membuka apa pun.
- Project ini memakai Bootstrap 5 versi alpha dari 2020 dan jQuery versi lama. Jangan pakai versi ini untuk memulai project baru.
- Dua file animasi, `calendar.json` dan `defend-virus.json`, ada di repo tapi tidak dipakai di halaman.

## Kredit

- [LottieFiles](https://lottiefiles.com/) untuk animasinya. Nama pembuat animasinya tidak tercatat di repo ini.
- [lottie-web](https://github.com/airbnb/lottie-web) untuk memutar animasi
- [Bootstrap](https://getbootstrap.com/), [jQuery](https://jquery.com/), dan [AOS](https://github.com/michalsnik/aos)

## Dukungan

Kalau project ini membantu kamu, kamu bisa mendukung saya di Trakteer.

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Trakteer Saya"></a>

## Lisensi

Copyright (c) 2022 Syauqizaidan Khairan Khalaf.

Kode yang ditulis untuk project ini memakai [lisensi MIT](LICENSE). Animasi, font, dan library tidak termasuk di dalamnya dan tetap mengikuti lisensi masing-masing.
