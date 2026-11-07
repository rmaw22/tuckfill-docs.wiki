**English** · [Bahasa Indonesia](Touch-ID-auto-lock-and-backup-(ID))


All of this lives in **Settings** (the sliders icon at the top right of the popup).

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/settings.jpg" width="300" alt="Tuckfill Settings: Lock, Backup, Sites">

**Touch ID / Windows Hello.** Settings → Lock → **Unlock with Touch ID**, or accept the offer after you type your passphrase. Save the passkey to **iCloud Keychain** or **Google Password Manager**, not "This Chrome profile". Tuckfill still asks for your passphrase every 2 weeks so you don't forget it. Inside web pages, Touch ID works on https sites only.

**Auto-lock.** Tuckfill locks itself after a period of inactivity (15 minutes by default) and when Chrome closes.

**Backup.**
- **Export** saves an encrypted `.tuckfill` file that opens with the same passphrase. Do it regularly: it's your only copy if your laptop dies or you forget the passphrase.
- **Import** merges a `.tuckfill` or `.csv` file without deleting any existing entries.
- On a new laptop, choose **Restore from a backup** during setup.
- A plain CSV export exists too, but that file is **not encrypted**.
