**English** · [Bahasa Indonesia](Sets-(ID))


For a test account made of several values, e.g. Corporate ID + User ID + Password, create a **set**:

1. Click **Add entry** and choose **Set of fields**.
2. Name each field **like its label on the form** ("Email", "User ID", "Phone", "Password"), then fill in its value.
3. Mark the password as **Secret**.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/add-set.jpg" width="300" alt="Add entry in Set of fields mode with Corporate ID, User ID and Password">

Click **any** field on that form and pick the set. Each value goes into the field whose name matches.

| Click any field, pick the set | Three fields filled at once |
|---|---|
| <img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/picker-set.jpg" width="340" alt="Picker open on the Corporate ID field"> | <img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/filled-set.jpg" width="340" alt="Three fields filled, with a Filled 3 fields toast"> |

- Values without a matching field are **skipped**, never guessed. The toast tells you, e.g. "Filled 2 of 3, 1 not found".
- A password only ever goes into a password box.
- One **Undo** restores every field.
- Within a set, every `{{random}}` uses the same number.
