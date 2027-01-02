<p align="center">
  <a href="https://ebbly.alhusamia-yazan.workers.dev"><img src="images/banner.png" alt="Ebbly: free the space macOS keeps for itself. Free for Mac" width="820"></a>
</p>

<p align="center">
  <a href="https://github.com/alhusamia/ebbly-downloads/releases/latest"><img src="https://img.shields.io/github/v/release/alhusamia/ebbly-downloads?label=current%20release&color=2c4468" alt="Current release"></a>
  <img src="https://img.shields.io/badge/macOS-26%20or%20later-2c4468" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/Apple%20Silicon-only-2c4468" alt="Apple Silicon only">
  <img src="https://img.shields.io/badge/price-free-c49a5b" alt="Free">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-c49a5b" alt="MIT License"></a>
</p>

<p align="center">
  <b><a href="https://ebbly.alhusamia-yazan.workers.dev">Website</a></b> · <b><a href="https://ebbly.alhusamia-yazan.workers.dev/ar/">الموقع بالعربية</a></b> · <b><a href="https://github.com/alhusamia/ebbly-downloads/releases/latest">Download</a></b> ·
  <a href="https://github.com/alhusamia/ebbly-downloads/releases">Release notes</a> · <a href="PRIVACY.md">Privacy</a> · <a href="SECURITY.md">Security</a>
</p>

# Ebbly

Your Mac says the disk is full, and System Data is somehow huge. Ebbly shows what that space is, in one figure, and frees what is
safe with one button. Your files stay as they are. It is free, needs no account, and **collects no data about you**.

This is Ebbly's download page: the app, its release notes, and the place to report a problem.

## Current release: Ebbly 1.13.1

[**Download Ebbly 1.13.1 for Mac**](https://github.com/alhusamia/ebbly-downloads/releases/download/v1.13.1/Ebbly-1.13.1.dmg) (23.8 MB, Apple Silicon, macOS 26 or later)

- **Faster Free, with real progress.** The main Free goes straight from one tool to the next, and its bar follows the space your Mac really
  gains. Every item is still checked just before it is deleted.

New in 1.13.0:

- **Block apps.** In Protection > Firewall, turn on rules, block the apps you choose there or in Network activity, then turn on **Block apps**.
  All of it is off until you turn it on. macOS asks you once to allow Ebbly Firewall, and Ebbly opens the right list in System Settings for you.
- **Private.** Ebbly sees which app connects and where, not what it sends. Nothing leaves your Mac.
- **With other firewalls.** Ebbly tells you when another one is on. An app then connects only if both allow it.

Turning blocking on can cut downloads and calls that are open, and it is no protection against malware. [Security](SECURITY.md) says how it
works, what it can't do, and what is not tested yet.

New in 1.12:

- **A live menu bar panel.** The processor, graphics, memory, chip temperature and network, each with its last minute as a moving graph,
  then the battery and the busiest apps. Health shows the same graphs larger, with the speed of the disk.
- **Your disk in bubbles.** Space shows each folder as a glass bubble in water, as large as what it holds. Open one to dive into it, and
  go back to come out again.
- **Smoother.** Pages open at once and whole, and Back returns to the page you came from.
- **Lighter on your Mac.** Ebbly checks the disk less often, and stops reading your Mac while you use another app.
- **Quiet updates.** A small dot on the menu bar icon and at most one silent notification tell you about a new version.

For the graphs, Ebbly reads these figures every 5 seconds while its icon is in the menu bar. They stay in memory on your Mac, and turning
Health off in Settings > Modules stops it. [Privacy](PRIVACY.md) has the details.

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
| **Space: your whole disk in bubbles** | **Health: your Mac, live** |
| <img src="images/Space.webp" alt="The Disk map: each folder a glass bubble floating in water, as large as the space it takes" width="400"> | <img src="images/Health.webp" alt="The Health page: live graphs of the processor, graphics, memory, chip temperature, network and disk" width="400"> |

<p align="center">
  <img src="images/MenuBar.webp" alt="Ebbly's menu bar panel: live graphs, the battery, the busiest apps and the Free button" width="300"><br>
  <b>Menu bar: your Mac, live, one click away</b>
</p>

## Install

1. [Download Ebbly](https://github.com/alhusamia/ebbly-downloads/releases/latest), open the disk image and drag **Ebbly** to your Applications folder.
2. Open Ebbly. macOS asks once whether to open an app from the internet: click **Open**.
3. Some tools ask for Full Disk Access, and Ebbly says why first. Without it, some folders are not counted.

**Updating from 1.10.0 or earlier?** Download the current release by hand this once, because the update key is new. If Ebbly still asks for Full Disk
Access after that, remove it from that list in System Settings and add it again. Later versions arrive through **Check for Updates**.

**Used Ebbly 3.0 or SpaceClean before?** Follow [Moving from the old Ebbly](Moving-from-SpaceClean.md) first.

To check your download, put `Ebbly-1.13.1.dmg` and `Ebbly-1.13.1.dmg.sha256` in one folder and run
`shasum -a 256 -c Ebbly-1.13.1.dmg.sha256`. It prints `OK`.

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
   **Siri & Apple Intelligence**. In **Firewall**, turn off **Block apps** and unblock your addresses.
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

## License

Ebbly is released under the [MIT License](LICENSE): you may use, copy, change and share the app, also commercially, as long as the
copyright and license text stay with it. It comes without any warranty. The license in other languages, for reference:
[Português](LICENSE.pt-BR.md) · [Español](LICENSE.es.md) · [Français](LICENSE.fr.md) · [Deutsch](LICENSE.de.md) · [العربية](LICENSE.ar.md)

---

© 2026 Ebbly · Designed by Yazan Alhusamia · [MIT License](LICENSE) · [Notices](NOTICE).
macOS is a trademark of Apple Inc.
