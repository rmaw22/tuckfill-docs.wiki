[English](Install) · **Bahasa Indonesia**


**Chrome:** [pasang Tuckfill dari Chrome Web Store](https://chromewebstore.google.com/detail/tuckfill/lckamablgchhcllnedlmcdehdjpiepol) (beta). **Safari**, atau Chrome dari file: [tuckfill-0.6.1-beta.1.zip](https://github.com/rmaw22/tuckfill-docs/releases/download/v0.6.1-beta.1/tuckfill-0.6.1-beta.1.zip). **Firefox:** [tuckfill-firefox-0.6.1-beta.1.xpi](https://github.com/rmaw22/tuckfill-docs/releases/download/v0.6.1-beta.1/tuckfill-firefox-0.6.1-beta.1.xpi). Versi baru selalu ada di halaman [Releases](https://github.com/rmaw22/tuckfill-docs/releases).

## Chrome (juga Edge, Brave)

1. Buka [Tuckfill di Chrome Web Store](https://chromewebstore.google.com/detail/tuckfill/lckamablgchhcllnedlmcdehdjpiepol), lalu klik **Add to Chrome**. Jalan di Chrome 127 ke atas; di Edge, izinkan dulu extension dari store lain.
2. Klik ikon puzzle di toolbar, lalu pin **Tuckfill** supaya selalu kelihatan.

Versi baru terpasang sendiri.

> **Pindah dari versi zip?** Versi Store adalah pemasangan terpisah, jadi awalnya kosong. Di versi lama: Settings → Backup → **Export**. Pasang Tuckfill dari Store, pilih **Restore from a backup** saat setup, lalu pilih file tadi. Setelah itu hapus Tuckfill yang lama di `chrome://extensions` supaya tidak ada dua. PIN atau Touch ID diatur ulang.

### Dari file zip

1. Unzip `tuckfill-<versi>.zip` ke folder yang **tetap**, misalnya `Documents/Tuckfill`. Jangan dihapus atau dipindah, karena Chrome menjalankan Tuckfill dari folder itu.
2. Buka `chrome://extensions`, lalu nyalakan **Developer mode** di pojok kanan atas.
3. Klik **Load unpacked**, lalu pilih folder tadi (yang berisi `manifest.json` dan `PANDUAN.html`).
4. Klik ikon puzzle di toolbar Chrome, lalu pin **Tuckfill** supaya selalu kelihatan.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/install.jpg" width="720" alt="Halaman chrome://extensions dengan Developer mode on dan card Tuckfill">

> **Update versi zip:** timpa isi folder yang **sama** dengan isi zip baru, lalu klik ikon reload di card Tuckfill di `chrome://extensions`. Data kamu tetap aman.

## Firefox (140 ke atas)

Tidak perlu unzip: buka file `tuckfill-firefox-<versi>.xpi` di Firefox (drag ke jendelanya), lalu klik **Add**. Tetap terpasang walau Firefox ditutup. Touch ID belum bisa di Firefox, jadi pakai PIN.

## Safari (26 ke atas)

1. Unzip `tuckfill-<versi>.zip` ke folder yang tetap, sama seperti untuk Chrome.
2. Safari → Settings → Advanced: centang **Show features for web developers**.
3. Di tab **Developer**: centang **Allow unsigned extensions**, klik **Add Temporary Extension…** dan pilih folder tadi.
4. Di tab **Extensions**: pastikan Tuckfill tercentang.

> Safari mencopot Tuckfill setiap kali ditutup (⌘Q). Ulangi langkah 3 dan 4 setiap membuka Safari. Entry kamu tetap ada.
