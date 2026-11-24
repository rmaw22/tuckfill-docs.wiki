**English** · [Bahasa Indonesia](Touch-ID-auto-lock-and-backup-(ID))


All of this lives in **Settings** (the sliders icon at the top right of the popup).

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/settings.jpg" width="300" alt="Tuckfill Settings: PIN, auto-lock, names while locked, Backup">

**Touch ID / Windows Hello.** Settings → Lock → **Unlock with Touch ID**, or accept the offer after you type your passphrase. Save the passkey to **iCloud Keychain** or **Google Password Manager**, not "This Chrome profile". Tuckfill still asks for your passphrase every 2 weeks so you don't forget it. Inside web pages, Touch ID works on https sites only.

**Auto-lock.** Tuckfill locks when your computer locks or sleeps, after an hour away from it, and when the browser (or its last window) closes. Firefox can't tell when the computer locks, so there it locks after 15 minutes away; Safari can't see any activity, so there it locks 15 minutes after you last used Tuckfill. Prefer a timer (5 minutes to 4 hours), or only when you close the browser? Change it in Settings → Lock. Touch ID works in Chrome and Safari, not in Firefox.

**6-digit PIN.** Settings → Lock → **Set PIN**, or accept the offer after you type your passphrase. After your computer locks, just type the PIN (or use Touch ID). When Chrome restarts, your passphrase or Touch ID is still needed. 5 wrong PINs lock Tuckfill fully. Forgot the PIN? Choose **Forgot PIN? Use passphrase**, then set a new one in Settings.

**Names while locked.** Entry names stay visible while locked (never their values). In the picker, click a name, enter your PIN or Touch ID, and the field is filled. Don't want names showing? Turn off **Show entry names while locked**.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/picker-locked.jpg" width="340" alt="The picker while locked: click a name, then enter the 6-digit PIN">

**Change passphrase.** Settings → Lock → **Change passphrase**. Confirm with your old passphrase, PIN or Touch ID first. Old backup files keep the old passphrase, so export a new backup right away. Every 2 weeks Tuckfill asks for your passphrase once (**Quick check**) so you don't forget it.

**Dark mode.** Tuckfill follows your computer's light or dark mode automatically.

**Backup.**
- **Export** saves an encrypted `.tuckfill` file that opens with the same passphrase. Do it regularly: it's your only copy if your laptop dies or you forget the passphrase.
- **Import** merges a `.tuckfill` or `.csv` file without deleting any existing entries.
- On a new laptop, choose **Restore from a backup** during setup.
- A plain CSV export exists too, but that file is **not encrypted**.
