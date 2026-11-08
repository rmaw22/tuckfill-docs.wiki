[English](Limits-and-FAQ) · **Bahasa Indonesia**


- Maksimal **1.000 entry** (sekitar 3 MB). Satu value maksimal 5.000 karakter, nama entry 60 karakter, dan 2–12 field per set. File import maksimal 5 MB.
- Belum bisa mengisi dropdown, checkbox, radio button, atau field di dalam iframe dari site lain.
- Value yang di-fill pasti terlihat oleh site itu (memang itu tujuannya), jadi fill hanya di site yang kamu percaya.

**Tombol nggak muncul di field?**
Pastikan site switch di popup sudah on. Tuckfill cuma jalan di halaman http/https biasa, nggak jalan di halaman `chrome://` atau Chrome Web Store.

**Entry hilang setelah update?**
Harusnya nggak, karena Tuckfill punya ID yang tetap di folder mana pun. Pastikan versi lama sudah di-*remove* (jangan sampai ada dua Tuckfill terpasang), lalu buka popup lagi. Kalau masih kosong, restore dari backup dan laporkan.

**Lupa passphrase?**
Kalau Tuckfill masih terbuka, atau bisa dibuka pakai PIN / Touch ID: Settings → **Change passphrase** (atau **Forgot it? Set a new one** di layar Quick check), lalu konfirmasi pakai PIN atau Touch ID. Kalau sudah ke-lock penuh dan nggak punya Touch ID, passphrase nggak bisa dipulihkan: pilih "Forgot passphrase?" untuk reset (semua entry terhapus), lalu restore dari backup kalau punya.
