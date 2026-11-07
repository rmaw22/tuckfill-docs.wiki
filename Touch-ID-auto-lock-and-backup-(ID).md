[English](Touch-ID-auto-lock-and-backup) · **Bahasa Indonesia**


Semuanya ada di **Settings** (ikon slider di kanan atas popup).

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/settings.jpg" width="300" alt="Settings Tuckfill: Lock, Backup, Sites">

**Touch ID / Windows Hello.** Buka Settings → Lock → **Unlock with Touch ID**, atau terima tawarannya setelah kamu memasukkan passphrase. Simpan passkey-nya ke **iCloud Keychain** atau **Google Password Manager**, jangan ke "This Chrome profile". Passphrase tetap diminta tiap 2 minggu supaya nggak lupa. Di dalam halaman web, Touch ID cuma jalan di site https.

**Auto-lock.** Tuckfill otomatis ke-lock kalau nggak dipakai (default 15 menit) dan saat Chrome ditutup.

**Backup.**
- **Export** menyimpan file `.tuckfill` yang terenkripsi, dibuka dengan passphrase yang sama. Lakukan rutin, karena ini satu-satunya cadangan kalau laptop rusak atau passphrase lupa.
- **Import** menggabungkan file `.tuckfill` atau `.csv` tanpa menghapus entry yang sudah ada.
- Di laptop baru, pilih **Restore from a backup** waktu setup.
- Ada juga export ke CSV biasa, tapi file itu **nggak terenkripsi**.
