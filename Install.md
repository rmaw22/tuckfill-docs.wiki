**English** · [Bahasa Indonesia](Install-(ID))


**Chrome:** [add Tuckfill from the Chrome Web Store](https://chromewebstore.google.com/detail/tuckfill/lckamablgchhcllnedlmcdehdjpiepol) (beta). **Safari**, or Chrome from a file: [tuckfill-0.6.1-beta.1.zip](https://github.com/rmaw22/tuckfill-docs/releases/download/v0.6.1-beta.1/tuckfill-0.6.1-beta.1.zip). **Firefox:** [tuckfill-firefox-0.6.1-beta.1.xpi](https://github.com/rmaw22/tuckfill-docs/releases/download/v0.6.1-beta.1/tuckfill-firefox-0.6.1-beta.1.xpi). Newer versions show up on the [Releases](https://github.com/rmaw22/tuckfill-docs/releases) page.

## Chrome (and Edge, Brave)

1. Open [Tuckfill on the Chrome Web Store](https://chromewebstore.google.com/detail/tuckfill/lckamablgchhcllnedlmcdehdjpiepol) and click **Add to Chrome**. It works in Chrome 127 or later; Edge asks you to allow extensions from other stores first.
2. Click the puzzle icon in the toolbar and pin **Tuckfill** so it's always visible.

New versions install on their own.

> **Moving from the zip version?** The Store version is a separate install, so it starts empty. In the old one: Settings → Backup → **Export**. Add Tuckfill from the Store, choose **Restore from a backup** during setup and pick that file. Then remove the old Tuckfill in `chrome://extensions` so there aren't two. Set your PIN or Touch ID again.

### From the zip instead

1. Unzip `tuckfill-<version>.zip` into a folder that **stays put**, e.g. `Documents/Tuckfill`. Don't delete or move it: Chrome runs Tuckfill from that folder.
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and pick that folder (the one with `manifest.json` and `PANDUAN.html`).
4. Click the puzzle icon in Chrome's toolbar and pin **Tuckfill** so it's always visible.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/install.jpg" width="720" alt="chrome://extensions with Developer mode on and the Tuckfill card">

> **Updating the zip version:** replace the contents of the **same** folder with the new zip, then click the reload icon on the Tuckfill card in `chrome://extensions`. Your data stays.

## Firefox (140 or later)

No unzipping: open `tuckfill-firefox-<version>.xpi` in Firefox (drag it onto the window) and click **Add**. It stays installed when Firefox closes. Touch ID isn't available in Firefox; use a PIN.

## Safari (26 or later)

1. Unzip `tuckfill-<version>.zip` into a folder that stays put, as for Chrome.
2. Safari → Settings → Advanced: tick **Show features for web developers**.
3. On the **Developer** tab: tick **Allow unsigned extensions**, click **Add Temporary Extension…** and pick the folder.
4. On the **Extensions** tab: make sure Tuckfill is ticked.

> Safari removes Tuckfill every time it quits (⌘Q). Repeat steps 3 and 4 each time you open Safari. Your entries stay.
