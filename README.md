<p align="center">
  <a href="https://ebbly.alhusamia-yazan.workers.dev"><img src="images/banner.png" alt="Ebbly: free the space macOS keeps for itself. Free for Mac" width="820"></a>
</p>

<p align="center">
  <a href="https://github.com/alhusamia/ebbly-downloads/releases/latest"><img src="https://img.shields.io/github/v/release/alhusamia/ebbly-downloads?label=current%20release&color=2c4468" alt="Current release"></a>
  <img src="https://img.shields.io/badge/macOS-26%20or%20later-2c4468" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/Apple%20Silicon-only-2c4468" alt="Apple Silicon only">
  <img src="https://img.shields.io/badge/price-free-c49a5b" alt="Free">
</p>

<p align="center">
  <b><a href="https://ebbly.alhusamia-yazan.workers.dev">Website</a></b> · <b><a href="https://ebbly.alhusamia-yazan.workers.dev/ar/">الموقع بالعربية</a></b> · <b><a href="https://github.com/alhusamia/ebbly-downloads/releases/latest">Download</a></b> ·
  <a href="https://github.com/alhusamia/ebbly-downloads/releases">Release notes</a> · <a href="PRIVACY.md">Privacy</a> · <a href="SECURITY.md">Security</a>
</p>

# Ebbly

Your Mac says the disk is full, and System Data is somehow huge. Ebbly shows what that space is, in one figure, and frees what is
safe with one button. Your files stay as they are. It is free, needs no account, and **collects no data about you**.

This is Ebbly's download page: the app, its release notes, and the place to report a problem.

## Current release: Ebbly 1.11.0

[**Download Ebbly 1.11.0 for Mac**](https://github.com/alhusamia/ebbly-downloads/releases/download/v1.11.0/Ebbly-1.11.0.dmg) (21.5 MB, Apple Silicon, macOS 26 or later)

- **More to choose from.** Old wallpaper videos, earlier versions of documents and unused Docker volumes. Nothing is chosen in advance.
- **Open ports.** See which programs wait for connections, and quit them.
- **At a glance.** Free space, processor or memory in the menu bar, and a notice when your Mac needs attention.
- **Remove Ebbly**, in Settings, shows what goes back and what stays before you confirm.

The app is signed with a Developer ID and checked by Apple (notarized). [All releases](https://github.com/alhusamia/ebbly-downloads/releases)

## A look inside

<p align="center">
  <img src="images/Home.webp" alt="Ebbly's Home: the disk, more than 30 GB that can be freed, a round Free button, and a card for each section" width="820">
</p>

| Cleanup: System Data explained | Protection: malware, firewall, privacy |
|:---:|:---:|
| <img src="images/SystemData.webp" alt="The System Data page: a chart of what fills System Data and the Free button" width="400"> | <img src="images/Protection.webp" alt="The Protection section: cards for Malware scan, Firewall, Network activity, Debloat and Siri" width="400"> |
| **Applications: uninstall and update** | **Media: photos, copies and large files** |
| <img src="images/Applications.webp" alt="The Applications section: cards for Extensions, Startup items, Uninstaller and Updates" width="400"> | <img src="images/Media.webp" alt="The Media section: Duplicate files, Large and old files and Photos" width="400"> |
| **Space: your whole disk as a map** | **Menu bar: one click away** |
| <img src="images/Space.webp" alt="The Disk map: blocks sized by the space each folder takes" width="400"> | <img src="images/MenuBar.webp" alt="Ebbly's menu bar panel: what can be freed, the disk and each section" width="200"> |

## Install

1. [Download Ebbly](https://github.com/alhusamia/ebbly-downloads/releases/latest), open the disk image and drag **Ebbly** to your Applications folder.
2. Open Ebbly. macOS asks once whether to open an app from the internet: click **Open**.
3. Some tools ask for Full Disk Access, and Ebbly says why first. Without it, some folders are not counted.

**Updating from 1.10.0 or earlier?** Download 1.11.0 by hand this once, because the update key is new. If Ebbly still asks for Full Disk
Access after that, remove it from that list in System Settings and add it again. Later versions arrive through **Check for Updates**.

**Used Ebbly 3.0 or SpaceClean before?** Follow [Moving from the old Ebbly](Moving-from-SpaceClean.md) first.

To check your download, put `Ebbly-1.11.0.dmg` and `Ebbly-1.11.0.dmg.sha256` in one folder and run
`shasum -a 256 -c Ebbly-1.11.0.dmg.sha256`. It prints `OK`.

## Help and problems

- Something wrong, an idea or a bad translation: [open an issue](https://github.com/alhusamia/ebbly-downloads/issues).
- A security problem: never in a public issue. [Report it privately](https://github.com/alhusamia/ebbly-downloads/security/advisories/new).

Ebbly speaks English, Portuguese, French, Spanish, German and Arabic. Privacy and security pages in each language:
[Português](PRIVACY.pt-BR.md) · [Español](PRIVACY.es.md) · [Français](PRIVACY.fr.md) · [Deutsch](PRIVACY.de.md) · [العربية](PRIVACY.ar.md)

## Uninstall

**In Ebbly:** open Settings > General > **Remove Ebbly**. It shows what goes back, what is removed and what stays, and does
nothing before you confirm. Then it puts back the settings Ebbly changed, removes its helper and its files, moves the app to the
Trash and quits.

**By hand:**

1. **Undo what Ebbly changed.** In **Debloat**, press **Turn all back on**. If you switched Apple Intelligence off, switch it on in
   **Siri & Apple Intelligence**. In **Firewall**, unblock your addresses.
2. **Remove the profile**, if there is one: System Settings > General > Device Management, select **Ebbly: policies** and remove it.
3. **Quit Ebbly** and remove its helper: switch Ebbly off under System Settings > General > Login Items & Extensions, or run
   `/Applications/Ebbly.app/Contents/MacOS/MacSpaceCli helper --unregister` before you delete the app.
4. **Move Ebbly** from Applications to the Trash.
5. **Remove its data**, if you want:
   ```bash
   rm -rf ~/Library/Application\ Support/Ebbly ~/Library/Logs/Ebbly ~/Library/Caches/com.alhusamia.ebbly.app
   defaults delete com.alhusamia.ebbly.app
   sudo rm -rf /Library/Application\ Support/Ebbly /Library/Application\ Support/com.alhusamia.ebbly
   ```
   Run the last line only after step 1: that folder holds the settings Ebbly puts back.
6. **Remove Full Disk Access:** System Settings > Privacy & Security > Full Disk Access, select Ebbly and press the minus button.

---

© 2026 Ebbly · Designed by Yazan Alhusamia · [Licence](LICENSE) · [Notices](NOTICE). Based on
[MacSpace](https://github.com/1architect/macspace-releases) by 1architect. macOS is a trademark of Apple Inc.
