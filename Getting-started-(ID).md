[English](Getting-started) · **Bahasa Indonesia**


### Create a passphrase

Klik ikon Tuckfill, lalu buat **passphrase** minimal 10 karakter. Passphrase ini yang mengunci semua entry kamu.

> [!WARNING]
> **Ingat baik-baik.** Kalau lupa, data nggak bisa dipulihkan, oleh siapa pun.

Passphrase cukup dimasukkan sekali tiap Chrome dibuka. Setelah laptop dikunci, cukup PIN 6 angka atau Touch ID (lihat [section 7](Touch-ID-auto-lock-and-backup-(ID))).

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/setup.jpg" width="300" alt="Layar setup Tuckfill: create a passphrase">

### Add your first entry

Klik **Add** di checklist **Get started**, isi **Name** dan **Value**, lalu klik **Add entry**.

- **Secret**: untuk password atau token. Di-mask (••••), nggak bisa di-search, dan nggak bisa di-copy.
- **Only on this site**: entry cuma muncul di site yang sedang dibuka. Matikan kalau mau muncul di semua site. Bisa juga untuk beberapa site, port, atau `*.domain`: lihat [Many sites & entries](Many-sites-and-entries-(ID)).
- **Group**: opsional, buat mengelompokkan, misalnya "Staging ACME".

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/add-single.jpg" width="300" alt="Form Add entry dengan value qa+{{random}}@acme.test">

**Dynamic values.** Tulis kode ini di dalam value, dan Tuckfill akan menggantinya setiap kali fill:

| Tulis | Jadi |
|---|---|
| `{{random}}` | 6 angka random, misalnya 481920 |
| `{{date}}` | tanggal hari ini, misalnya 2026-11-06 |
| `{{time}}` | jam, misalnya 14:05 |
| `{{uuid}}` | ID unik yang panjang |

Contoh di screenshot: `qa+{{random}}@acme.test` menghasilkan email baru setiap kali sign up.
