# Corofight

Corofight is a one-page COVID-19 awareness site from 2020, with animations made for Lottie. It was also a way to learn how to play Lottie animations on a web page.

![Preview of the Corofight page](https://user-images.githubusercontent.com/46257169/173133857-40825765-7096-463a-b66c-a9b23ff944fc.png)

Live demo: https://corofight.netlify.app/

## Status

This repo was archived in December 2026 and is read-only. The page was written in 2020. You can still clone or fork it, but it gets no fixes or updates.

**The health advice on this page dates from 2020. Do not rely on it today.** For current advice, use official sources:

- [World Health Organization: coronavirus](https://www.who.int/health-topics/coronavirus)
- [Ministry of Health of Indonesia (Kementerian Kesehatan)](https://kemkes.go.id/)
- [Kementerian Kesehatan: Infeksi Emerging](https://infeksiemerging.kemkes.go.id/)

## What it does

- Shows a header card with a moving virus animation
- Shows five prevention cards, each with its own animation: no handshakes, wear a mask, wash your hands with soap, wash for 20 seconds, and protect yourself
- Fades the cards in while you scroll
- Links to a health page on Halodoc from the menu

The Lottie part is short and easy to reuse. Any element with the class `bodymovin` and a `data-icon` path plays that animation file:

```html
<div class="bodymovin" data-icon="assets/json/corona-virus.json"></div>
```

The code that does this is in `assets/scripts/lottie.js`. It needs jQuery and lottie-web on the page.

## Built with

- HTML, CSS and JavaScript
- Bootstrap 5.0.0-alpha1, with Popper 1.16.0
- jQuery 3.3.1
- lottie-web (bodymovin) 5.7.1
- AOS 2.3.1 for the scroll effect
- Inter font from Google Fonts

All libraries load from public CDNs, so you need an internet connection.

## Run it locally

You need Git, a web browser and a small local web server. The page loads its animations as separate JSON files, and browsers usually block that when you open `index.html` with a double-click.

```bash
git clone https://github.com/syauqi/corofight.git
cd corofight
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser. On Windows the command may be `python` in place of `python3`.

If you do not have Python, any other static server is fine, for example the Live Server extension in Visual Studio Code.

## Known limits

- The text under each heading is lorem ipsum. Only the headings carry real content.
- The page mixes Indonesian and English.
- The three menu links all open the same Halodoc page. Halodoc is a separate site and is not part of this project.
- The "Mulai Sekarang" button only plays a small effect. It does not open anything.
- It uses an alpha version of Bootstrap 5 from 2020 and an old jQuery version. Do not start a new project from these versions.
- Two animation files, `calendar.json` and `defend-virus.json`, are in the repo but not used on the page.

## Credits

- [LottieFiles](https://lottiefiles.com/) for the animations. The names of the animation authors were not recorded in this repo.
- [lottie-web](https://github.com/airbnb/lottie-web) for playing the animations
- [Bootstrap](https://getbootstrap.com/), [jQuery](https://jquery.com/) and [AOS](https://github.com/michalsnik/aos)

## Support

If this project helped you, you can support the author on Trakteer.

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Support on Trakteer"></a>

## License

Copyright (c) 2022 Syauqizaidan Khairan Khalaf.

The code written for this project is under the [MIT licence](LICENSE). The animations, the font and the libraries are not covered by it and keep their own licences.

## Ringkasan (Bahasa Indonesia)

Corofight adalah situs satu halaman tentang pencegahan COVID-19 dari tahun 2020, dengan animasi Lottie. Project ini juga dibuat untuk belajar cara menampilkan animasi Lottie di website.

**Status:** repo ini diarsipkan pada Desember 2026 dan hanya bisa dibaca. Kamu masih bisa clone atau fork, tetapi tidak ada perbaikan atau pembaruan lagi.

**Penting:** saran kesehatan di halaman ini berasal dari tahun 2020. Untuk informasi terbaru, buka situs resmi [Kementerian Kesehatan](https://kemkes.go.id/) atau [WHO](https://www.who.int/health-topics/coronavirus).

**Cara menjalankan:**

1. Clone repo ini, lalu masuk ke folder `corofight`.
2. Jalankan `python3 -m http.server 8000`. Di Windows perintahnya bisa `python -m http.server 8000`.
3. Buka http://localhost:8000 di browser.

Jangan hanya klik dua kali `index.html`, karena browser biasanya memblokir file animasi JSON. Kamu juga bisa memakai ekstensi Live Server di Visual Studio Code. Koneksi internet tetap diperlukan.
