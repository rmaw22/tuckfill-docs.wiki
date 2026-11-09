[English](Many-sites-and-entries) · **Bahasa Indonesia**


### Satu entry untuk beberapa site

Di form entry, nyalakan **Only on this site**, lalu ketik site lain di **Add a site** dan tekan Enter.

| Tulis | Muncul di |
|---|---|
| `localhost` | localhost di port mana pun |
| `localhost:8080` | cuma port 8080 |
| `*.staging.acme.test` | staging.acme.test dan semua subdomain-nya |

- Boleh paste URL lengkap. Tuckfill cuma ambil nama site-nya; http dan https dianggap sama.
- Wildcard yang terlalu luas, misalnya `*.com` atau `*.co.id`, ditolak.
- Untuk wildcard, klik **Allow** supaya tombol Tuckfill langsung nyala di semua subdomain-nya, nggak perlu satu per satu.
- Kalau switch nyala, minimal harus ada satu site supaya bisa disimpan. Matikan switch-nya kalau mau entry muncul di semua site.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/add-sites.jpg" width="300" alt="Form entry dengan site localhost, localhost:8080 dan *.staging.acme.test, plus tawaran Allow">

### Kalau entry sudah banyak

Lebih dari 15 entry, popup cuma menampilkan **This site** dan **Recent**. Sisanya ada di baris **N more in N groups**: klik, lalu pilih group.

**Search** mencari di semua entry, termasuk nama group dan site. Entry site ini paling atas, lalu yang paling cocok. Bisa pakai inisial: `tpcm` menemukan "Test Payment Corp Maker". Pakai ↑/↓ dan Enter; Esc menghapus kata kunci. Isi Secret nggak pernah ikut dicari.

| <img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/list-long.jpg" width="280" alt="Popup dengan entry This site dan baris 14 more in 5 groups"> | <img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/list-groups.jpg" width="280" alt="Daftar group di popup dengan Manage all entries"> |
|---|---|

### Halaman All entries

Dari daftar group, klik **Manage all entries** (atau Settings → Sites → **Manage sites**). Di sini kamu bisa:

- lihat semua entry per group, Recent, atau yang muncul di semua site (**Everywhere**);
- centang beberapa entry, lalu **Move to group**, **Set sites**, atau **Delete** sekaligus;
- lihat semua site yang nyala, dikelompokkan per domain, dan matikan (**Sites**).

> [!IMPORTANT]
> Halaman ini menampilkan seluruh isi Tuckfill, jadi **selalu minta PIN, Touch ID, atau passphrase setiap kali dibuka**, walaupun popup sedang terbuka. Halaman ikut terkunci saat Tuckfill terkunci.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/manage.jpg" width="720" alt="Halaman All entries: sidebar group, tabel entry, dua entry dicentang">
