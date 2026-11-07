[English](Sets) · **Bahasa Indonesia**


Untuk akun test yang terdiri dari beberapa value, misalnya Corporate ID + User ID + Password, buat satu **set**:

1. Klik **Add entry**, lalu pilih **Set of fields**.
2. Kasih nama tiap field **mirip label di form-nya** ("Email", "User ID", "No. HP", "Kata sandi"), lalu isi value-nya.
3. Tandai password sebagai **Secret**.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/add-set.jpg" width="300" alt="Add entry mode Set of fields dengan Corporate ID, User ID, dan Password">

Klik field **mana saja** di form itu, lalu pilih set-nya. Tiap value akan masuk ke field yang namanya cocok.

| Klik field mana saja, pilih set-nya | Tiga field terisi sekaligus |
|---|---|
| <img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/picker-set.jpg" width="340" alt="Picker terbuka di field Corporate ID"> | <img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/filled-set.jpg" width="340" alt="Tiga field terisi, dengan toast Filled 3 fields"> |

- Value yang nggak ketemu pasangan field-nya akan **di-skip**, nggak ditebak. Toast-nya akan kasih tahu, misalnya "Filled 2 of 3, 1 not found".
- Password cuma diisi ke field password.
- Satu klik **Undo** mengembalikan semua field.
- Dalam satu set, semua `{{random}}` pakai angka yang sama.
