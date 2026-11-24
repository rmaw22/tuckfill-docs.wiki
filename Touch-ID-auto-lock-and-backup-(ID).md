[English](Touch-ID-auto-lock-and-backup) · **Bahasa Indonesia**


Semuanya ada di **Settings** (ikon slider di kanan atas popup).

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/settings.jpg" width="300" alt="Settings Tuckfill: PIN, kunci otomatis, nama saat terkunci, Backup">

**Touch ID / Windows Hello.** Buka Settings → Lock → **Unlock with Touch ID**, atau terima tawarannya setelah kamu memasukkan passphrase. Simpan passkey-nya ke **iCloud Keychain** atau **Google Password Manager**, jangan ke "This Chrome profile". Passphrase tetap diminta tiap 2 minggu supaya nggak lupa. Di dalam halaman web, Touch ID cuma jalan di site https.

**Kunci otomatis.** Tuckfill ikut ke-lock saat laptop dikunci atau sleep, setelah 1 jam laptop nggak disentuh, dan saat browser (atau window terakhirnya) ditutup. Firefox nggak tahu kapan laptop dikunci, jadi di sana ke-lock setelah 15 menit laptop nggak disentuh; Safari nggak bisa melihat aktivitas sama sekali, jadi di sana ke-lock 15 menit setelah terakhir pakai Tuckfill. Mau pakai timer (5 menit–4 jam), atau hanya saat browser ditutup? Atur di Settings → Lock. Touch ID bisa di Chrome dan Safari, belum bisa di Firefox.

**PIN 6 angka.** Settings → Lock → **Set PIN**, atau terima tawarannya setelah kamu memasukkan passphrase. Setelah laptop dikunci, cukup ketik PIN (atau Touch ID). Setelah Chrome ditutup, tetap perlu passphrase atau Touch ID. Salah PIN 5 kali, Tuckfill ke-lock penuh. Lupa PIN? Pilih **Forgot PIN? Use passphrase**, lalu buat PIN baru di Settings.

**Nama entry saat terkunci.** Nama entry tetap kelihatan saat terkunci (isinya nggak). Di picker, klik nama entry, masukkan PIN atau Touch ID, dan field langsung terisi. Nggak mau nama kelihatan? Matikan **Show entry names while locked**.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/picker-locked.jpg" width="340" alt="Picker saat terkunci: klik nama entry lalu masukkan PIN 6 angka">

**Ganti passphrase.** Settings → Lock → **Change passphrase**. Konfirmasi dulu pakai passphrase lama, PIN, atau Touch ID. File backup lama tetap pakai passphrase lama, jadi langsung export backup baru. Tiap 2 minggu Tuckfill minta passphrase sekali (**Quick check**) supaya nggak lupa.

**Mode gelap.** Tampilan Tuckfill otomatis ikut mode gelap/terang laptop.

**Backup.**
- **Export** menyimpan file `.tuckfill` yang terenkripsi, dibuka dengan passphrase yang sama. Lakukan rutin, karena ini satu-satunya cadangan kalau laptop rusak atau passphrase lupa.
- **Import** menggabungkan file `.tuckfill` atau `.csv` tanpa menghapus entry yang sudah ada.
- Di laptop baru, pilih **Restore from a backup** waktu setup.
- Ada juga export ke CSV biasa, tapi file itu **nggak terenkripsi**.
