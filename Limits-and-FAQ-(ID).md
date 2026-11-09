[English](Limits-and-FAQ) · **Bahasa Indonesia**

## Pertanyaan yang sering ditanya

**Tuckfill itu apa, dan cara pakainya gimana?**
Tuckfill menyimpan teks yang sering kamu ketik (email test, alamat, login) dan mengisinya ke form dengan sekali klik.
1. Klik ikon Tuckfill, buat passphrase, lalu **Add entry** (satu value, atau [set](Sets-(ID)) seperti email + password).
2. Buka situs yang mau dites, lalu nyalakan switch situs itu di popup.
3. Klik field, tekan tombol biru di dalamnya, pilih entry. Beres. Tuckfill nggak pernah submit form-nya.

Lebih lengkap: [Mulai](Getting-started-(ID)) dan [Isi field](Fill-a-field-(ID)).

**Cara pasang versi beta di browser?**
Beta belum ada di Chrome Web Store, jadi dipasang dari file zip:
1. Download zip dari [Releases](https://github.com/rmaw22/tuckfill-docs/releases), unzip ke folder yang **tetap** (misalnya `Documents/Tuckfill`).
2. Buka `chrome://extensions`, nyalakan **Developer mode** (kanan atas), klik **Load unpacked**, pilih folder tadi.
3. Pin Tuckfill dari ikon puzzle di toolbar.

Langkah lengkap dengan gambar: [Pasang](Install-(ID)). Jalan di Chrome dan browser Chromium lain (Edge, Brave, Arc) versi 127 ke atas.

**Cara update ke beta yang baru?**
Ganti isi folder yang **sama** dengan isi zip baru, lalu klik ikon reload di kartu Tuckfill di `chrome://extensions`. Entry kamu tetap ada. Jangan pasang dua Tuckfill sekaligus.

**Nanti setelah rilis resmi, masangnya gimana?**
Setelah Tuckfill ada di Chrome Web Store: klik **Add to Chrome**, selesai, dan update datang otomatis. Nggak perlu Developer mode atau zip lagi. Versi Store dianggap extension yang berbeda, jadi sebelum pindah, **Export backup** dulu dari versi beta (Settings → Backup), lalu **Restore from a backup** di versi baru.

**Aman nggak? Datanya disimpan di mana?**
- Semua data tetap **di laptop kamu**, di dalam profil Chrome. Nggak ada akun, cloud, atau server: Tuckfill sama sekali nggak mengirim apa pun lewat internet.
- Entry **dienkripsi** (AES-256) dengan kunci dari passphrase kamu (PBKDF2, 600.000 putaran). Passphrase-nya sendiri nggak pernah disimpan.
- Tanpa passphrase, nggak ada yang bisa membuka datanya: aplikasi lain, tools AI, bahkan kami. Satu-satunya cara cuma menebak passphrase, jadi pakai yang panjang.
- Situs web nggak bisa membaca entry kamu. Situs cuma dapat satu value yang kamu pilih untuk diisi.
- Secret (password) selalu disamarkan, nggak bisa dicari, dan nggak bisa di-copy.
- Perlu tahu: **nama** entry (bukan isinya) tetap kelihatan saat terkunci supaya bisa langsung dipilih; bisa dimatikan di Settings. Saat Tuckfill terbuka, orang yang pegang laptop kamu bisa memakainya, jadi kunci laptop kalau ditinggal (Tuckfill ikut terkunci).
- Uninstall Tuckfill = datanya ikut terhapus. Simpan backup terenkripsi (Settings → Backup → Export).

**Nilai acak (randomize) bisa apa aja?**
Tulis placeholder di value mana pun; setiap kali diisi, diganti dengan nilai baru:

| Placeholder | Hasilnya | Contoh value | Terisi jadi |
|---|---|---|---|
| `{{random}}` | 6 angka acak | `qa+{{random}}@acme.test` | `qa+481920@acme.test` |
| `{{date}}` | tanggal hari ini | `Order test {{date}}` | `Order test 2026-11-08` |
| `{{time}}` | jam sekarang | `Run {{date}} {{time}}` | `Run 2026-11-08 14:05` |
| `{{uuid}}` | ID unik panjang | `{{uuid}}` | `3f2b8c1e-…` |

Cocok buat tes daftar akun yang butuh email atau username baru tiap kali, catatan order yang unik, atau nomor HP seperti `0812{{random}}`. Satu value boleh berisi beberapa placeholder. Di dalam [set](Sets-(ID)), semua `{{random}}` dapat angka yang **sama**, jadi `qa+{{random}}@acme.test` dan `QA User {{random}}` cocok.

## Batasan

- Maksimal **1.000 entry** (sekitar 3 MB). Satu value maksimal 5.000 karakter, nama entry 60 karakter, dan 2–12 field per set. File import maksimal 5 MB.
- Belum bisa mengisi dropdown, checkbox, radio button, atau field di dalam iframe dari site lain.
- Value yang di-fill pasti terlihat oleh site itu (memang itu tujuannya), jadi fill hanya di site yang kamu percaya.

## Kalau ada masalah

**Tombol nggak muncul di field?**
Pastikan site switch di popup sudah on. Tuckfill cuma jalan di halaman http/https biasa, nggak jalan di halaman `chrome://` atau Chrome Web Store.

**Switch site nggak bisa dimatikan?**
Site itu nyala lewat wildcard, misalnya `*.acme.test`. Matikan wildcard-nya di Settings → Sites, atau di halaman All entries → Sites.

**Entry nggak muncul di site yang benar?**
Cek site di entry itu. `localhost:8080` nggak muncul di `localhost:3000`; pakai `localhost` saja untuk semua port.

**Entry hilang setelah update?**
Harusnya nggak, karena Tuckfill punya ID yang tetap di folder mana pun. Pastikan versi lama sudah di-*remove* (jangan sampai ada dua Tuckfill terpasang), lalu buka popup lagi. Kalau masih kosong, restore dari backup dan laporkan.

**Lupa passphrase?**
Kalau Tuckfill masih terbuka, atau bisa dibuka pakai PIN / Touch ID: Settings → **Change passphrase** (atau **Forgot it? Set a new one** di layar Quick check), lalu konfirmasi pakai PIN atau Touch ID. Kalau sudah ke-lock penuh dan nggak punya Touch ID, passphrase nggak bisa dipulihkan: pilih "Forgot passphrase?" untuk reset (semua entry terhapus), lalu restore dari backup kalau punya.
