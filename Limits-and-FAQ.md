**English** · [Bahasa Indonesia](Limits-and-FAQ-(ID))

## Common questions

**What is Tuckfill, and how do I use it?**
It saves text you type often (test emails, addresses, logins) and fills it into forms in one click.
1. Click the Tuckfill icon, create a passphrase, then **Add entry** (a single value, or a [set](Sets) like email + password).
2. Open the site you test and turn on the switch for it in the popup.
3. Click into a field, press the blue button inside it, pick an entry. Done. Tuckfill never submits the form for you.

More detail: [Getting started](Getting-started) and [Fill a field](Fill-a-field).

**How do I install the beta in my browser?**
The beta isn't on the Chrome Web Store yet, so it's installed from a zip:
1. Download the zip from [Releases](https://github.com/rmaw22/tuckfill-docs/releases) and unzip it into a folder that stays put (e.g. `Documents/Tuckfill`).
2. Open `chrome://extensions`, turn on **Developer mode** (top right), click **Load unpacked**, and pick that folder.
3. Pin Tuckfill from the puzzle icon in the toolbar.

Step by step with a picture: [Install](Install). Works in Chrome and other Chromium browsers (Edge, Brave, Arc) version 127 or newer.

**How do I update to a new beta?**
Replace the contents of the **same** folder with the new zip, then click the reload icon on the Tuckfill card in `chrome://extensions`. Your entries stay. Never install two copies of Tuckfill side by side.

**How will installing work after the official release?**
Once Tuckfill is on the Chrome Web Store: click **Add to Chrome**, done, and updates come in automatically. No Developer mode, no zip. The Store version counts as a different extension, so before switching, **Export a backup** from the beta (Settings → Backup) and **Restore from a backup** in the new one.

**Is it safe? Where is my data stored?**
- Everything stays **on your computer**, inside your Chrome profile. No account, no cloud, no server: Tuckfill makes no network requests at all.
- Entries are **encrypted** (AES-256) with a key made from your passphrase (PBKDF2, 600,000 rounds). The passphrase itself is never saved.
- Without your passphrase, nobody can open the data: not another app, not an AI tool, not us. The only way in is guessing the passphrase, so pick a long one.
- Websites can't read your entries. A site only gets the one value you choose to fill.
- Secrets (passwords) are masked everywhere, never searchable, and can't be copied.
- Good to know: entry **names** (not values) stay visible while locked so you can pick one; you can turn that off in Settings. While Tuckfill is unlocked, someone at your computer can use it, so lock your computer when you step away (Tuckfill locks with it).
- Uninstalling Tuckfill deletes its data. Keep an encrypted backup (Settings → Backup → Export).

**What can the random values do?**
Put a placeholder in any value; it's replaced with something fresh on every fill:

| Placeholder | Gives | Example value | Fills as |
|---|---|---|---|
| `{{random}}` | 6 random digits | `qa+{{random}}@acme.test` | `qa+481920@acme.test` |
| `{{date}}` | today's date | `Test order {{date}}` | `Test order 2026-11-08` |
| `{{time}}` | the time now | `Run {{date}} {{time}}` | `Run 2026-11-08 14:05` |
| `{{uuid}}` | a long unique ID | `{{uuid}}` | `3f2b8c1e-…` |

Handy for sign-up tests that need a new email or username every time, unique order notes, or phone numbers like `0812{{random}}`. You can use several in one value. Inside a [set](Sets), every `{{random}}` gets the **same** number, so `qa+{{random}}@acme.test` and `QA User {{random}}` match.

## Limits

- Up to **1,000 entries** (about 3 MB). A value can be up to 5,000 characters, an entry name 60 characters, and a set has 2–12 fields. Import files up to 5 MB.
- Not yet supported: dropdowns, checkboxes, radio buttons, and fields inside iframes from other sites.
- Whatever you fill is visible to that site (that's the point), so only fill on sites you trust.

## Troubleshooting

**The button doesn't show up in a field?**
Check that the site switch in the popup is on. Tuckfill only runs on regular http/https pages, not on `chrome://` pages or the Chrome Web Store.

**The site switch won't turn off?**
That site is on through a wildcard, like `*.acme.test`. Turn the wildcard off in Settings → Sites, or on the All entries page → Sites.

**An entry doesn't show up on the right site?**
Check the entry's sites. `localhost:8080` doesn't show up on `localhost:3000`; use plain `localhost` for every port.

**My entries disappeared after an update?**
They shouldn't: Tuckfill keeps the same ID whatever folder it's in. Make sure the old version is *removed* (never have two Tuckfills installed), then open the popup again. If it's still empty, restore from a backup and report it.

**Forgot your passphrase?**
If Tuckfill is still open, or opens with your PIN or Touch ID: Settings → **Change passphrase** (or **Forgot it? Set a new one** on the Quick check screen), and confirm with your PIN or Touch ID. Once it's fully locked and you have no Touch ID, it can't be recovered: choose "Forgot passphrase?" to reset (all entries are deleted), then restore from a backup if you have one.
