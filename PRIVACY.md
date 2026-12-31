**English** · [Português](PRIVACY.pt-BR.md) · [Español](PRIVACY.es.md) · [Français](PRIVACY.fr.md) · [Deutsch](PRIVACY.de.md) · [العربية](PRIVACY.ar.md)

# Privacy Policy — Ebbly

**Last updated: 6 October 2026 · Applies to Ebbly 1.0.0 and later**

Ebbly does not collect, store, or transmit any usage data. There is no analytics, no
telemetry, no crash reporting, and no advertising. Ebbly has no account system, so you never
create a profile or sign in.

This document describes exactly what Ebbly reads, where it keeps it, and when it
uses the network.

---

## What stays on your Mac

Ebbly measures your disk, reads a few system settings, and writes a few small files to your
own machine. None of it leaves your Mac. The one exception is the Updates page, which is off until you turn it on: see
[Updates for your other apps](#updates-for-your-other-apps).

| Data | Where it is stored |
|---|---|
| Your settings: theme, window choices, which modules are on, module options, automatic cleanup, notification choices, the last tile each module showed, the first-launch step | macOS preferences (`UserDefaults`) for Ebbly, `~/Library/Preferences/com.alhusamia.ebbly.app.plist` |
| Sparkle's own settings: whether to check for updates automatically, and when it last checked | The same preferences file |
| Cleanup history: when, which module, how much it freed, how it started, a one-line summary | `~/Library/Application Support/Ebbly/cleanup-history.json` |
| Space that macOS kept although Ebbly asked it to free it | `~/Library/Application Support/Ebbly/purge-holdouts.json` |
| Debloat journal: each setting Ebbly changed, its value before and after, the macOS build, and when | `~/Library/Application Support/Ebbly/debloat-journal.json`, and for changes made by the helper `/Library/Application Support/Ebbly/debloat-journal.json` |
| Debloat watch: which features macOS switched back on, and when (the last 20 events) | `~/Library/Application Support/Ebbly/debloat-watch.json` |
| The Debloat profile, as it is staged for your approval | `~/Library/Application Support/Ebbly/Profiles/Ebbly.mobileconfig` |
| Your Siri language and voice, saved while Apple Intelligence is off so Ebbly can restore them | `~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` |
| Apple Intelligence watch (only if you turn it on): the last state it saw, and a log of changes | `~/Library/Application Support/Ebbly/ai-watch-state.json` and `~/Library/Logs/Ebbly/ai-watch.jsonl` |
| A backup of macOS's subscription database, only if you remove leftover Apple Intelligence subscriptions of deleted accounts | `/Library/Application Support/Ebbly/backups/` |
| Update downloads | Sparkle's cache folder, `~/Library/Caches/com.alhusamia.ebbly.app/` |
| The Updates page's last results, and the downloads of an update while it installs (both deleted when you turn Updates off) | `~/Library/Caches/com.alhusamia.ebbly.updates/` |
| The Malware scan's last result: the files that matched Apple's rules and how many files it checked, and a temporary copy of Apple's rules while a scan runs | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/` |
| Live protection's findings, the day's count of new files it checked and which findings it already told you about | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/live.json` |
| The Network activity history, only if you turn on **Record network activity**: for the last 7 days, the apps that connected, the addresses and ports they connected to, and the data they sent and received (at most 20 MB; deleted when you turn recording off or the module off) | `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` |
| The Firewall list: the addresses and ranges you chose to block, who owns each, the app you blocked it from (if you did it from Network activity), when, and the number the packet filter gave Ebbly when it was switched on, with the time the Mac last started | `/Library/Application Support/com.alhusamia.ebbly/firewall.json` (readable only by root (the system account), written only by the helper) |
| Your Firewall rules, profiles and settings: for each app or program, whether it is allowed or blocked, with the addresses, ports and folders you chose | `/Library/Application Support/com.alhusamia.ebbly/rules.json` (readable only by root (the system account), written only by the helper) |
| The new apps waiting for your decision (at most 200) and, for each day, how many connections a rule would have blocked | `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json` (your own Caches folder) |

You can delete all of it at any time. [README.md](README.md#uninstall) lists the commands.
Deleting these files makes Ebbly forget its history and settings. If you delete the Debloat
journals while Debloat switches are off, Ebbly can no longer restore the original values it
saved, and uses macOS's defaults instead. Press **Turn all back on** first.

### What Ebbly reads

Ebbly reads these things on your Mac, to do its job. It does not send any of them anywhere.

- **Names and sizes of files and folders**, on the whole disk once you give it Full Disk Access.
  It does not read what is in your documents, photos, mail or messages. It measures how much
  space they take. The Malware scan, Shrink Mail's index and Privacy, below, are the exceptions.
- **Dates of the files in apps' caches** (`~/Library/Caches` and, with Full Disk Access, the caches
  folder in each app's container, `~/Library/Containers/<app>/Data/Library/Caches`): when each was
  created, changed or first read, and **when each app was last opened**, as Spotlight records it, to
  tell which caches nothing uses. It does not open the files.
- **Homebrew's own estimate**, if Homebrew is installed: Ebbly runs `brew cleanup -n`, which
  changes nothing, with Homebrew's auto-update and analytics off, and only when Homebrew already has
  its package list, so Homebrew does not go online.
- **Docker's own lists**, if Docker is already running on this Mac: the names, sizes, dates and
  project labels of its volumes, and whether a container uses them. Ebbly asks with the `docker`
  tool, through a socket on this Mac only, never a Docker on another computer. It never starts
  Docker and does not open the volumes.
- **A few system files:** the Apple Intelligence eligibility file, macOS's database of asset
  subscriptions, the list of installed configuration profiles, and the Apple Account database
  (read only, to learn whether Siri's iCloud sync is on).
- **The names of the user accounts on this Mac**, to say which account keeps Apple Intelligence on.
- **The state of macOS:** its version and build, whether System Integrity Protection is on, whether
  the Mac is enrolled in device management, the names of running processes (to check that a
  Debloat switch took effect), and a few lines of the system log that record macOS's own analytics
  decisions (to check that the analytics switch worked).
- **Your Photos library, only on the Photos page and only after you press Allow.** Ebbly reads each
  item's date, size, whether it is a Favorite or edited, and a small preview, and compares the previews
  on your Mac (with Apple's Vision) to find similar photos. The previews and the fingerprints made from
  them stay in Ebbly's folder in your Library on this Mac. Nothing is sent anywhere, and nothing
  is downloaded from iCloud.
- **Image files in the folders the Photos page searches, only if you allow Full Disk Access.** Ebbly
  reads these files on your Mac to find copies and similar photos. The thumbnails and fingerprints made from
  them stay in Ebbly's folder in your Library on this Mac. Nothing is sent anywhere.
- **Apple's malware rules and your files, only for the Malware scan.** It reads the rules Apple's XProtect keeps on your Mac (`XProtect.yara` and `XPScripts.yr`, in the XProtect bundle under `/private/var/protected` or `/Library/Apple`) and, when you press **Scan** or **Scan everything**, or when the Overview scans, the contents of the files in the places it checks: your apps, Downloads, background items, `~/Library/Application Support` and, for **Scan everything**, your home folder and `/Users/Shared`. It reads them and never runs them. The matching happens in a separate Ebbly process on this Mac. It keeps the last result (for each match its path, the malware family and rule, where it was found, its size and date; and how many files it checked, the version of Apple's rules and when the scan ran) in its own folder, `~/Library/Caches/com.alhusamia.ebbly.malwarescan/`, with a temporary copy of the rules while a scan runs. It uses no network and sends nothing anywhere.
- **New files, only for Live protection.** It is off until you turn it on. While it is on and Ebbly is open (also in the menu bar), macOS tells Ebbly when a file is created or changed in `~/Downloads`, `~/Desktop`, `/Applications` and `~/Applications`. Ebbly keeps the names in memory only, waits until a file stops changing, then reads it and matches it with Apple's rules, as the Malware scan does. It reads files and never runs them, and it does nothing when nothing new arrives or when Ebbly is quit. A match is kept in `live.json` in the Malware scan's folder (path, family, rule, size and date), with the day's count of files checked. It uses no network and sends nothing anywhere.
- **Mail's index, only when you run Shrink Mail's index on the Maintenance page.** It rewrites Mail's index on this Mac (`Envelope Index`, in `~/Library/Mail`) to make it smaller, reads nothing out of it, sends nothing, and keeps a copy next to it until it is done.
- **Your iPhone and iPad backups, Mail's downloaded attachments and device updates, only for System Data.** It lists the backup folders in `~/Library/Application Support/MobileSync/Backup` and reads the device name, model and date of the last backup from each backup's `Info.plist`, to show them on the row, and the device's identifier, kept in memory only to tell two devices apart, and nothing else in it. It lists the files in Mail's `Mail Downloads` folder and the `.ipsw` files in `~/Library/iTunes`, by name and size only. Nothing is opened or sent; a backup, an attachment or an update is moved to the Trash only when you press **Free**.
- **Which wallpaper you use, only for System Data.** It reads macOS's wallpaper settings in `~/Library/Application Support/com.apple.wallpaper` and which of the saved videos there are open, to keep the ones in use. It lists the videos by name, picture, size and date, and takes the names and pictures from files macOS already keeps in that folder. Nothing is downloaded or sent; the ones you choose are moved to the Trash only when you press **Free**.
- **What AI tools leave, only for System Data.** It measures the exact folders tools like Claude Code, OpenCode, Windsurf and Open Design keep, by size and date only, and reads where the links in `~/.local/bin` lead, to keep the version in use. It never opens a chat, a sign-in, a setting or a database. Nothing is sent.
- **The size of your Trash, only after a Free.** When the page after a Free (**All done** on Home) shows what is left to do, and when Needs attention lists what a page moved to the Trash, Ebbly reads the size of `~/.Trash` (the folder's own records, not what is in your files) and the free space on the disk. It needs Full Disk Access; without it, the Trash is not shown. Nothing is kept or sent, and Ebbly empties the Trash only when you press **Free** on its row and confirm.
- **Your browsers' history and cookies, the permission databases and saved Wi-Fi names, only for Privacy.** It counts the pages, sites and downloads in the history and cookie databases of Safari, Chrome, Edge, Brave, Arc, Vivaldi and Opera, and reads the size of Safari's cookie file, on this Mac only, opening them read only and keeping nothing. It reads which apps may use the camera, microphone, screen recording, Full Disk Access and similar permissions from macOS's permission databases (`TCC.db`, in your Library and in `/Library`), and the names of the Wi-Fi networks your Mac remembers, with `networksetup`. Both lists are read only: Ebbly never changes a permission or forgets a network. Nothing is sent anywhere. **Clear** moves a browser's own files to the Trash only when you press it and confirm, and only while that browser is closed. Passwords, bookmarks, extensions and settings are never touched.
- **What apps and browsers add to your Mac, only for Extensions.** It asks macOS's extension registry (`pluginkit -mAv`) which app extensions are installed and keeps only third-party ones (not Apple's, not under `/System`, not Ebbly's own). It reads the extension folders of Chrome, Edge, Brave, Arc, Vivaldi and Opera (each extension's name from its `manifest.json` and `_locales`, the profile names in `Local State`, and folder sizes) and the plug-in folders in `~/Library` and `/Library` (QuickLook, Spotlight, PreferencePanes, Internet Plug-Ins, Screen Savers, Input Methods and audio plug-ins), with each bundle's name and the name of its code signer. Apple's own bundles are hidden. It all stays on this Mac and nothing is sent anywhere. Ebbly changes two things, and only when you press a button: the on/off setting of an app extension (`pluginkit -e use` or `-e ignore`, the same setting System Settings > General > Login Items & Extensions uses), and it moves your own plug-ins in `~/Library` to the Trash. It never removes a browser's extensions (the browser does), never changes shared plug-ins in `/Library` (it shows them in Finder), and never touches kernel or system extensions.
- **How your Mac is doing, only for Health.** It reads, on this Mac only: the load of each processor core (`host_processor_info`), the programs using the processor (`ps -Aeo pcpu=,comm=`, grouped under the app, extension or service each belongs to and named as that app names itself), memory use and memory pressure (`host_statistics64`, `kern.memorystatus_vm_pressure_level`), swap (`vm.swapusage`), the battery's charge, cycle count and temperature (macOS's power sources and the battery's entry in the system registry), the battery's condition and maximum capacity as macOS reports them (`system_profiler SPPowerDataType`, at most once every 10 minutes), the heat level macOS reports (`ProcessInfo.thermalState`) and when the Mac last started (`kern.boottime`). While the Health page or the menu bar panel is open, it reads the busiest apps every 3 seconds and, once a second for the live graphs, the processor, memory, how busy the graphics are, the temperature of the chip and the battery, how many bytes the network and the disks have moved (only the totals, never what they were or where they went) and the power the Mac draws. It measures the processor and the busiest apps once a minute while Ebbly's window is open (every 10 minutes while another app is in front) and once when Ebbly starts. Home's check takes a light reading: memory pressure, battery, heat and when the Mac last started, with no processor sample and no `ps`. While the menu bar icon shows, it also takes the graphs' reading every 5 seconds with the panel closed, so they already have a line when you open it: with no `ps` and no `system_profiler`, and not while the display is off. The graphs' last minute is kept in memory only. To stop this, turn **Health** off in Settings > Modules. It reads more in the background only if you turn on **When your Mac needs attention** in Settings > Notifications. Then, while Ebbly is open, also in the menu bar, it reads the processor's load, memory pressure, the battery's charge, whether the Mac is connected to power, and heat once a minute, and again when macOS reports a change, with no `ps` and no `system_profiler`. The other exception is also your choice: with **Processor** or **Memory** next to the menu bar icon (Settings > General), it reads that one figure, the processor's load every 3 seconds or memory use every 10 seconds, with no `ps` and no `system_profiler`, and not while the displays or the Mac sleep. **Free space** there reads the disk's free space once a minute. It changes nothing and sends nothing anywhere. On disk it keeps only when each of these alerts last came, with Ebbly's settings.
- **The connections of your apps, only for Network activity.** It runs `nettop`, a tool macOS includes, which lists the connections each app has open. Ebbly reads each app's name, the address and port it is connected to, whether it uses TCP or UDP, and how much data it has sent and received, and works out who owns each address from a list built into the app (from iptoasn.com, Public Domain Dedication and License v1.0, dated 28 October 2026). Ebbly never downloads that list and looks up no address online. **Now** reads once each time the page is drawn and writes nothing to disk. If you turn on **Record network activity** (off by default), Ebbly keeps a history of the last 7 days, at most 20 MB, in `~/Library/Caches/com.alhusamia.ebbly.networkactivity/`. Turning recording off, or turning the module off, deletes it. Only the Ebbly app records, and only while it runs. It does not block a connection (blocking is done by Firewall, from a button on a row), does not read what apps send and sends nothing anywhere. A connection shorter than about two seconds can be missed.
- **Your programs' open ports, only for Network activity.** When Ebbly starts, when the page opens, on Refresh and after a Quit, Ebbly asks macOS which of the programs in your user account wait for connections: each one's name and place on the disk, its process number and start time, its port numbers and addresses, and the folder it works in, whose name helps tell two copies of one program apart. From each program's file it reads who signed it. It reads nothing they send or receive, keeps the list only in memory and sends nothing anywhere. Programs of other users are not read.
- **The addresses you block, only for Firewall.** It keeps the list you build with **Add address…** and with **Block** on Network activity's rows (see the table above), and asks macOS's packet filter, with `pfctl`, what it is doing now. It reads no traffic and no website names. The list is kept on this Mac, readable only by root (the system account), and nothing is sent anywhere. Removing an entry, or deleting the file, removes it from the list. The blocking rules themselves live in macOS's memory and are gone at the next restart.
- **Your rules, only for Firewall.** Rules say, for an app or program, whether its connections are allowed or blocked, optionally for one address, port or folder, and are grouped in profiles. They are kept on this Mac in the file in the table above, which only the helper writes. Network activity, which already sees the connections, compares them with the rules and keeps in your Caches folder the new apps that no rule decides yet and a daily count of connections a rule would have blocked; an app leaves that list when you decide it. **Export…** writes `Ebbly rules <date>.json` to your Downloads folder, and **Import…** reads such a file. Nothing leaves your Mac. While **Block apps** is off, or in a version without that switch, a blocking rule blocks nothing: Network activity shows it as **Would block**. While it is on, macOS tells Ebbly's network extension, for each new connection, which app opens it and to which address and port, so that it can refuse what your rules block. The extension doesn't look at what a connection carries, and writes down only when it started and stopped and how many connections it saw and blocked, in this Mac's log.

---

## When Ebbly uses the network

Ebbly uses the network for two purposes: **updates of Ebbly itself** and, only if you turn it on,
**finding newer versions of your other apps**. It has no analytics, no sign-in and no other connection.

### When it checks for updates

Ebbly uses [Sparkle](https://sparkle-project.org) to find and install updates. It contacts the
network in these cases:

- when you choose **Check for Updates…** in the Ebbly menu, or **Check Now** in Settings;
- about once a day while Ebbly runs, if automatic checks are on.

Automatic checks are off until you switch on **Check for updates automatically** in Settings, or
say yes to the question Sparkle asks once, from the second launch. Until then, Ebbly does not
check by itself. A build you make from source has no update key, and never checks at all.

A check requests one file from GitHub:

```
https://github.com/alhusamia/ebbly-downloads/releases/latest/download/appcast.xml
```

As with any web request, GitHub can see your IP address. The request also carries the name and
version of Ebbly and the version of Sparkle, in the usual `User-Agent` header. Ebbly sends no
system profile, no hardware information, and no identifier of any kind. Sparkle's optional system
profile is not turned on. GitHub's handling of that request is covered by the
[GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement).

If you accept an update, Sparkle downloads it from GitHub Releases. Every update is signed.
Sparkle checks the signature against the public key inside Ebbly before it installs anything.

### Updates for your other apps

The **Updates** page looks for newer versions of the apps on your Mac. It is **off by default**. While **Check for updates** is
off, Ebbly contacts none of the addresses below and sends nothing. Turning it off also deletes the results and downloads it kept.

When it is on, a check asks each app only the source that app uses:

- **Apps that update with Sparkle:** the app's own feed address and, only if you press **Update**, the app's own download address.
- **App Store apps:** `https://itunes.apple.com/lookup`. The request carries only the app's bundle identifier and your Mac's region (its country code).
- **Apps made with Electron:** the app's own update address, taken from the app (often a page on `github.com`).
- **Homebrew:** Ebbly runs `brew` on your Mac, with Homebrew's auto-update and analytics off. `brew` reads Homebrew's index
  through its own connection; Ebbly sends nothing itself.

A check runs when you press **Refresh** or **Turn on**, and when the Overview scans and the last check is more than ten minutes old.
Every request uses HTTPS only (it follows redirects to other HTTPS servers, for example GitHub's file servers and content delivery networks; a redirect to anything else is refused), carries no cookies, gives up after 15 seconds without an answer, and at most four
run at a time. The `User-Agent` header says `Ebbly/` and the version. As with any web request, each of those servers can see your
IP address. Ebbly sends no list of your apps, no system profile and no identifier of any kind: each server is asked only
about its own app.

Ebbly installs only an update whose developer signature checks out, and keeps the old version in the Trash.

### What is not Ebbly

If you switch Apple Intelligence back on, macOS (not Ebbly) may download its models. When you
open a downloaded app, macOS may check it with Apple. Those are macOS's own connections.

---

## What Ebbly never does

- It never sends your file list, disk figures, settings, cleanup history or account names
  anywhere.
- It never reads the contents of your documents, photos, mail or messages. The Photos page is one exception, and only if you allow it: see above. The Malware scan is another: it reads the files in the places it checks, to match them with Apple's rules, and keeps nothing of their contents. Shrink Mail's index is the third: it rewrites Mail's index on this Mac to make it smaller, reads nothing out of it, sends nothing, and keeps a copy until it is done. Privacy is the fourth: it counts what your browsers keep, as described above, and sends nothing.
- It never asks you to create an account or to sign in.
- It never reports crashes or usage, to the developer or to anyone else.

### About permissions and the helper

Ebbly asks for a few approvals, each in macOS's own dialog or in System Settings, so it never
sees your password:

- **Full Disk Access**, to measure everything on the disk and to read the state of Apple
  Intelligence.
- **A privileged helper**, a launch daemon (`com.alhusamia.ebbly.helper`) that does the few things that
  need an administrator. It accepts only clients signed by the same developer team as Ebbly and
  runs only operations that are built into it.
- **A configuration profile**, only if you switch off a Debloat policy.
- **Photos**, only if you press Allow on the Photos page, to find similar photos and large videos and to move the ones you choose to Recently Deleted.
- **Notifications**, to tell you when something finished or needs you.

What the helper and the profile can do is listed in [SECURITY.md](SECURITY.md).

---

## Children

Ebbly is a utility for macOS and is not directed at children. It collects no personal
information from anyone, of any age.

## Changes to this policy

If Ebbly's behavior changes, this document changes with it, and the date at the top changes
too. The history of this file is public in this repository, so you can see exactly what changed
and when.

## Contact

Questions about privacy, or about anything in this document:

[GitHub Issues](https://github.com/alhusamia/ebbly-downloads/issues)
