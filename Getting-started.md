**English** · [Bahasa Indonesia](Getting-started-(ID))


### Create a passphrase

Click the Tuckfill icon and create a **passphrase** of at least 10 characters. It locks all your entries.

> [!WARNING]
> **Remember it.** If you forget it, your data can't be recovered by anyone.

You enter it once each time Chrome starts. After your computer locks, a 6-digit PIN or Touch ID is enough (see [section 7](Touch-ID-auto-lock-and-backup)).

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/setup.jpg" width="300" alt="Tuckfill setup screen: create a passphrase">

### Add your first entry

Click **Add** in the **Get started** checklist, fill in **Name** and **Value**, then click **Add entry**.

- **Secret**: for passwords and tokens. Masked (••••), not searchable, and can't be copied.
- **Only on this site**: the entry shows up only on the site you have open. Turn it off to show it everywhere. It can cover several sites, ports or `*.domain` too: see [Many sites & entries](Many-sites-and-entries).
- **Group**: optional, to keep things together, e.g. "Staging ACME".

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/add-single.jpg" width="300" alt="Add entry form with the value qa+{{random}}@acme.test">

**Dynamic values.** Put these in a value and Tuckfill replaces them every time it fills:

| Write | Becomes |
|---|---|
| `{{random}}` | 6 random digits, e.g. 481920 |
| `{{date}}` | today's date, e.g. 2026-11-06 |
| `{{time}}` | the time, e.g. 14:05 |
| `{{uuid}}` | a long unique ID |

In the screenshot, `qa+{{random}}@acme.test` gives a fresh email for every sign-up.
