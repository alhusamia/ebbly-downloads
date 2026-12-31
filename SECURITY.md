**English** · [Português](SECURITY.pt-BR.md) · [Español](SECURITY.es.md) · [Français](SECURITY.fr.md) · [Deutsch](SECURITY.de.md) · [العربية](SECURITY.ar.md)

# Security Policy

Ebbly is a free app for macOS. It runs with your normal user account. For
the few things that need an administrator, it uses a privileged helper that you approve once. It
collects no data about you. This document explains exactly what Ebbly touches on your Mac and
how to report a problem.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting:
[report a vulnerability](https://github.com/alhusamia/ebbly-downloads/security/advisories/new).
Include the details and steps to reproduce. Please do not open
a public issue for a security report. You get an acknowledgement within a few days.

What counts: anything that lets another program make the helper do what you did not ask, lets
Ebbly delete or change something it should not, or lets an update install without the release
signature.

## Supported versions

Security fixes go into the latest release only. Always update to the newest version from
[Releases](https://github.com/alhusamia/ebbly-downloads/releases/latest), with **Check for
Updates…**.

## What Ebbly does on your Mac

### Network

Ebbly makes network connections for updates. When you choose **Check for
Updates…** (or **Check Now** in Settings), and, if you turned on **Check for updates
automatically**, about once a day while it runs, it reads the update feed hosted with the releases
on GitHub (`appcast.xml`). If you accept an update, it downloads the new version from GitHub
Releases. Nothing is sent about you, and Sparkle's optional system profile is not turned on.

The Updates module is off by default and contacts nothing while it is off. Once you turn it on, it contacts each installed app's own update address (a Sparkle feed or an Electron update file), `itunes.apple.com` for App Store apps (only the app's bundle identifier and your Mac's region) and, through `brew`, Homebrew. HTTPS only, no cookies, no list of your apps. It installs only a Sparkle update whose developer signature, code signature and signing requirement all check out, as the [Privacy Policy](PRIVACY.md) describes.

There is no analytics, no telemetry, and no crash reporting. The details are in the
[Privacy Policy](PRIVACY.md).

### Where your data is stored

Everything stays on your Mac. Ebbly's files are in `~/Library/Application Support/Ebbly/`,
`~/Library/Logs/Ebbly/`, the preferences file `~/Library/Preferences/com.alhusamia.ebbly.app.plist`,
and, for what the helper writes, `/Library/Application Support/Ebbly/`. The
[Privacy Policy](PRIVACY.md) lists each file. None of it is uploaded anywhere.

### What Ebbly deletes

| What | Where | Done by |
|---|---|---|
| Caches of apps that are closed | The per-user system cache folder (`/var/folders/…/C`), except Apple's own. The folders `Cache`, `Code Cache`, `GPUCache`, `DawnCache`, `DawnGraphiteCache`, `DawnWebGPUCache`, `GrShaderCache`, `ShaderCache` and `CachedData` inside a Chromium or Electron profile in `~/Library/Application Support`. | The app, as you |
| Diagnostic and crash reports older than 7 days | `/Library/Logs/DiagnosticReports` and `~/Library/Logs/DiagnosticReports`. A file you may not delete is skipped. | The app, as you |
| Unused system assets, released Apple Intelligence models, files apps marked purgeable | macOS's own purge service (CacheDelete). Ebbly asks for it in a short-lived child process, so a failure there cannot take the app down. | macOS |
| Local copies of cloud files | One cloud folder at a time (`~/Library/CloudStorage/…` or iCloud Drive). Only files that are uploaded and have no conflict. The files stay in the cloud. | The app, as you |
| Document version history | `/System/Volumes/Data/.DocumentRevisions-V100` | The helper |
| Earlier versions of the documents you choose | Through macOS's own version service, one document at a time, only in your home folder and never in iCloud Drive. Checked again just before: same file, same versions. The document itself stays. Cannot be undone. | The app, as you |
| Leftover macOS update files | `/System/Volumes/Data/macOS Install Data`, only if older than the installed system. The `Locked Files` folder stays. | The helper |
| Unfinished wallpaper and screen saver downloads | `CFNetworkDownload_*.tmp` files directly in `/private/var/folders/*/*/T/com.apple.idleassetsd`, not changed for 3 days. Regular files only: links and subfolders are refused. | The helper |
| Copies macOS made of an app when it checked it | `/var/folders/…/X/<app>.code_sign_clone`, only when it holds space of its own (an older version's), while the app is closed and nothing runs from it. | The app, as you |
| The system log | `/private/var/db/diagnostics` and `/private/var/db/uuidtext`, with Apple's own `log erase --all` and `log erase --uuidtext`. | The helper |
| The symbols for crash reports | Everything in `/System/Library/Caches/com.apple.coresymbolicationd`, the folder stays; then `coresymbolicationd` is stopped so its space comes back. macOS rebuilds the cache. | The helper |
| The Trash | Everything in `~/.Trash`. An item that is locked or another account's stays. | The app, as you |
| Time Machine's local snapshots | `tmutil deletelocalsnapshots <date>`, one date at a time: all but the newest and the newest from a backup. Never while a backup runs. | The app, as you |
| Backups on a Time Machine backup disk | `tmutil delete`, the ones you choose, never the latest, on a connected disk Time Machine uses. Never while a backup runs. | The helper |
| Docker volumes no container uses | `docker volume rm <name>`, the ones you choose, one at a time, only in a Docker already running on this Mac. Checked again just before: same name, same creation date, still unused. Never `prune`, never forced. Cannot be undone. | Docker |

What this section lists is deleted outright. Some pages move what you choose to the Trash instead, where you can put it back: Large and old files, Duplicate files, Photos (images in your folders; photos and videos from your library go to Recently Deleted in Photos), Uninstaller, Updates (the old version of an app), Malware scan, and in System Data the AI models, the Android SDK, iPhone and iPad backups, Mail attachments, iPhone and iPad updates, old wallpaper videos and the test browsers under Your choice in AI tools. Caches, system assets and purgeable files are rebuilt or downloaded
again when needed, and cloud copies download again when you open the file. Reports, version history,
update leftovers, the system log, items in the Trash, snapshots and Time Machine backups do not come back. Every one of these asks for confirmation first, except the
**Free** button of a single app's caches.

### What Ebbly changes (Debloat)

Each change is written to a journal first, so it can be undone with **Turn all back on** or by switching
the feature back on.

| Switch | What changes | Done by |
|---|---|---|
| Personalized ads | `com.apple.AdLib`, key `allowApplePersonalizedAdvertising` | The app, as you |
| Improve Siri & Dictation | `com.apple.assistant.support`, key `Siri Data Sharing Opt-In Status` | The app, as you |
| Crash report dialog | A launchd override for `com.apple.DiagnosticsReporter` and `com.apple.ReportGPURestart` | The app, as you |
| Share analytics with Apple (release builds of macOS) | `/Library/Application Support/CrashReporter/DiagnosticMessagesHistory.plist`, keys `AutoSubmit` and `ThirdPartyDataSubmit` | The helper |
| Siri AI, Visual Intelligence | Feature-flag overrides in `/Library/Preferences/FeatureFlags/Domain/` | The helper |
| Hang tracing (tailspin) | `tailspin disable`, and `tailspin enable` to undo it | The helper |
| The policies (six; seven on macOS 26 and on a beta of macOS) | One configuration profile, `com.alhusamia.ebbly.policies` (see below) | You approve it in System Settings |

These changes stay in place if you delete the app without switching them back on.

### Apple Intelligence

The **Apple Intelligence** switch changes the key `Session Language` in
`com.apple.assistant.backedup`, which is Siri's language. Switched off, Siri gets a language other
than the system's, and your Siri voice (`Output Voice`) is left as it is. Ebbly saves both in
`~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` and restores them when
you switch Apple Intelligence on, or if the change does not take effect. If macOS keeps the models
after the switch is off, Ebbly may set the language to the system language and back, which takes
about a minute, to make macOS release them. With Siri's iCloud sync on, these changes also reach
your other devices on the same Apple Account. Ebbly cannot turn that sync off. It tells you
where to do it.

### Permissions

macOS handles each prompt, so Ebbly never sees your password.

| Permission | Where | What Ebbly uses it for |
|---|---|---|
| Full Disk Access | System Settings > Privacy & Security | Measuring folders macOS protects, and reading the Apple Intelligence state, and reading the files the Malware scan checks, and shrinking Mail's index, and reading browser history and cookies and the permission databases, and listing iPhone and iPad backups and Mail attachments |
| Ebbly's helper | System Settings > General > Login Items & Extensions | The operations below |
| Configuration profile | System Settings > General > Device Management | Only when you switch off a Debloat policy |
| Notifications | macOS asks | Telling you that something finished |

### Malware scan

The Malware scan reads Apple's XProtect rules from `/private/var/protected/xprotect/XProtect.bundle` or `/Library/Apple/System/Library/CoreServices/XProtect.bundle` and never changes them. It matches them with the files in the places it checks using libyara (BSD 3-Clause, see [NOTICE](NOTICE)), in a separate process, `MacSpaceCli yara-scan`: the app sends it the rule files and a list of files, and it answers with the matches. Files are untrusted input, so a crash or a timeout there ends only that process and counts as a failed scan, never as "no matches". The process opens each file without following links (`O_NOFOLLOW`), reads only regular files, skips files over 100 MB and files that are not on this Mac, and never runs, opens in an app or changes a file. Neither the process nor the module makes network connections. During a scan the app keeps a copy of the rule files in `~/Library/Caches/com.alhusamia.ebbly.malwarescan/rules/`, deleted afterwards, so one scan never mixes two versions of the rules. All of it runs with your user account, not the helper. **Move to Trash** moves a match to the Trash, as you, only after you confirm and after checking the file again: an app is moved whole after it quits (never forced), and a background item (one of your launch agents) is switched off first. What only root can move is marked and left alone.

**Live protection** is off by default. While it is on, Ebbly is running (also in the menu bar) and Full Disk Access is granted, the module opens an `FSEventStream` (a public macOS API, file-level events) on `~/Downloads`, `~/Desktop`, `/Applications` and `~/Applications`. Nothing polls the folders, and it does not run when Ebbly is quit. A new or changed file is queued by name only, and is checked once its size and date have stayed the same for 5 seconds (partial downloads wait until they are renamed, and are dropped after an hour without change); inside an app only executable files are checked, and a folder moved in is walked, except folders named `.git`, `node_modules`, `.build`, `DerivedData`, `Pods` and `.venv`, which only a scan reads. The queue goes to the same `MacSpaceCli yara-scan` process every 15 seconds, and only when something is queued, with the same limits, a copy of the rules made the same way and the same rules about links and placeholders as a scan. A match is listed with **Move to Trash** and a notification and is never moved automatically. Ebbly cannot block a file from opening: that needs an endpoint security extension that Ebbly does not have, and macOS's own XProtect already does it when a downloaded file is first opened. If the app and the module stop scheduling it for 30 minutes (the module is switched off), the watcher stops at the next file event after that. It makes no network connections.

### Network activity

Network activity runs `/usr/bin/nettop`, a tool macOS includes, with your user account and fixed arguments (`-n -x -J state,bytes_in,bytes_out`, with `-L 1` for one reading and `-L 0 -s 2` while recording), and reads its text output. It needs no permission and does not use the helper. It makes no network connections and uses no network API: the owner of an address comes from the list inside the app (`IPOwners.bin`), never from a lookup. It never blocks or changes a connection itself (Block on a row asks Firewall to do it); only **Quit** in Open ports ends connections, by ending the program that holds them. The history is a set of files in `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` (7 days, at most 20 MB), written only by the Ebbly app. `MacSpaceCli` can read the connections of the moment but never starts a recording and never deletes the history. Turning recording off, or the module off, stops the `nettop` process and deletes the history, and quitting Ebbly ends the process.

**Open ports** is read with your user account through macOS's process interface (`libproc`), without the helper, and only for the programs in your account. **Quit** acts only after you confirm. An app is asked to quit the normal way, so it can ask you to save; any other program gets the signal `SIGTERM`, never `SIGKILL`. Right before that, Ebbly checks that the process number still belongs to the same program, by its start time and its place on the disk. It refuses Apple's programs, other users' processes, Ebbly's own and any program it cannot identify. Afterwards it looks again and says so when the program is still running or was started again. `MacSpaceCli` can list the ports but quits nothing.

### Firewall

Firewall blocks the addresses and ranges you choose for every app, through macOS's packet filter, with the helper. The helper runs `/sbin/pfctl` with fixed arguments, and only in the anchor `com.apple/ebbly`: it loads its rules there (`block return out quick`, so an outgoing connection is refused at once, and `block drop in quick` for new incoming connections, UDP and ping, so they are dropped; the refusal itself still reaches the app), reads the filter's state, and empties its own anchor. The addresses come from the caller as text the helper checks and writes itself; no rule text comes from the caller. It switches the packet filter on with `pfctl -E`, which counts how many programs asked for it, keeps the number that call returns (a token), and gives back only its own token with `pfctl -X`. It never runs `pfctl -d`, which would switch the filter off for every other program that uses it, and it never touches `/etc/pf.conf` or any other anchor. It runs as root.

What it refuses, in the helper: anything that is not an IPv4 or IPv6 address or range; a range wider than /16 (IPv4) or /32 (IPv6); your own network (loopback, link-local, private ranges, the shared 100.64.0.0/10 range, multicast and the unspecified addresses); and more than 1,000 entries. The module also refuses the addresses of GitHub, where Ebbly's updates come from, and warns before blocking the addresses of owners that serve many websites (Amazon, Cloudflare, Google, Akamai, Fastly, Apple, Microsoft).

The list is `/Library/Application Support/com.alhusamia.ebbly/firewall.json`, owned by root, readable only by root (mode 0600) and written only by the helper, one change at a time. The list also keeps the filter's token and the time the Mac last started; a token from another start is ignored. A list the helper cannot read is kept aside under another name and never silently replaced. Nothing is sent anywhere. macOS forgets the rules at every restart, so the helper starts when the Mac starts (`RunAtLoad`) and loads the list again. Ebbly's app is the only part that changes blocking (it pauses it when you turn the module off, the list stays, and applies it when you turn the module on); `MacSpaceCli` does not. The helper itself accepts these operations from any client that meets its signing requirement, if the account is an administrator, so changing the list needs an administrator account.

Limits: blocking works on the traffic of this Mac and says nothing about other devices. If Ebbly is deleted, the rules stay until the next restart and the list stays on disk; remove blocks in Firewall first (see the [README](README.md#uninstall)). If the app is force-quit right after you turn the module off, at a moment when the helper did not answer, blocking can stay on until you turn the module on and off again.

Rules per app are a second part of Firewall. While **Block apps** is off, or in a version without that switch, they only watch: a blocking rule blocks no connection, and Network activity marks the connections it would have blocked as **Would block**. When you turn **Block apps** on, macOS asks you to allow Ebbly's network extension, a content filter that macOS runs as root. macOS tells it, for each new connection, which app opens it and to which address and port, and the extension compares that with your rules and lets the connection through or refuses it. It does not look at what a connection carries, changes nothing in it, and keeps no list: its log entries say only when it started and stopped and how many connections it saw and blocked. It lets everything through when it can't read the rules, and never blocks what the Mac itself needs to be online. If the extension crashes, macOS starts it again, usually within seconds; until then blocked apps can connect, and for a moment other apps may not. Turning blocking on, and an update of Ebbly while it is on, can cut connections that are open. Remove Ebbly takes the filter and the extension away; macOS deletes the extension's file at the next restart. The rules, the profiles and their settings are `/Library/Application Support/com.alhusamia.ebbly/rules.json`, owned by root, mode 0600, in a folder only root can write, and are written only by the helper, atomically and never through a link; a file the helper cannot read is renamed aside (`rules.json.unreadable-<date>`) and never silently replaced. Three operations serve it: `rules.state` (read-only), `rules.change` (one change at a time) and `rules.import` (checks the file entry by entry, and a bad file changes nothing). Changing or importing rules needs an administrator account. The app reads the rules to judge connections but cannot write the file. The new apps (at most 200) and the daily counts of connections a rule would have blocked are kept in `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json`, in your own Caches folder, under a lock file; an app leaves the list when a rule decides it. **Export…** writes `Ebbly rules <date>.json` to Downloads. Nothing leaves your Mac.

What **Block apps** can't do:

- **It is no protection against malware.** Software that has administrator rights can change the rules or switch the filter off.
- **It judges new connections that go out.** A rule you add or change applies within about two seconds. A connection that is already open goes on until it ends, and connections that other devices open to your Mac are not judged.
- **It stops the app, not what others do for it.** A background download that macOS runs for a blocked app is blocked too, but a page that the app opens in your browser is the browser's connection.
- **A blocked app can still look up names.** Apple's service for that, and the few others the Mac needs to be online (certificates, time, Wi-Fi), are never blocked. Whoever runs your DNS server can see the names.
- **The other side can notice a try.** A blocked connection can open for a few thousandths of a second before it is refused. In our test on a busy Mac (30 December 2026), a blocked program tried 2,293 times and no data got through, but a server can still see that your address connected.
- **Other firewalls count too.** With another one on, an app connects only if both allow it. This was tested with another firewall on. Not tested yet: a VPN, changing Wi-Fi networks, a long sleep, and macOS 26.

### Extensions

Extensions reads macOS's extension registry with `pluginkit -mAv`, the extension folders of the Chrome-family browsers and the plug-in folders in `~/Library` and `/Library`, read only. It needs no permission and does not use the helper: everything runs as you, without a password. It changes two things. One is the per-user on/off setting of an app extension (`pluginkit -e use` or `-e ignore`, the same setting System Settings uses; switching on always uses `use`). The other is your own plug-ins in `~/Library`, which it moves to the Trash, refusing anything that is not directly inside a known plug-in folder or that is a link. It never removes a browser's extensions (the browser does), never changes shared plug-ins in `/Library` (it shows them in Finder), and never touches kernel or system extensions. Apple's own bundles are hidden from the page.

### Health

Health reads how the Mac is doing with calls to macOS and two tools it includes: `ps` (the programs using the processor) and `system_profiler SPPowerDataType` (the battery's condition and maximum capacity, at most once every 10 minutes). It reads memory, swap, the processor's load, the battery and the heat level from macOS directly, and reads no files, no network traffic and no private data of any app. For the live graphs it also reads how busy the graphics are, the power the Mac draws and macOS's own counters of bytes for each network connection and disk: totals, never contents or addresses. macOS has no public call for the chip's temperature, so Ebbly looks up Apple's own functions for it (`IOHIDEventSystemClient`) by name; without them it shows no temperature. It needs no permission and does not use the helper: everything runs as you. While the Health page or the menu bar panel is open, it reads the live graphs' figures once a second and the busiest apps every 3 seconds. It measures the processor and the busiest apps once a minute while Ebbly's window is open (every 10 minutes while another app is in front) and once when Ebbly starts. Home's check takes a light reading: memory pressure, battery, heat and when the Mac last started, with no processor sample and no `ps`. While the menu bar icon shows, it also takes the graphs' reading every 5 seconds with the panel closed, not while the display is off; turning Health off in Settings > Modules stops it. It reads more in the background only for the alerts and the menu bar figure you turn on (see [PRIVACY.md](PRIVACY.md)). It changes nothing, keeps nothing on disk and sends nothing anywhere. It has no Restart button; after 14 days it suggests restarting from the Apple menu.

### The privileged helper

The helper is a launch daemon, `com.alhusamia.ebbly.helper`, registered with macOS from inside the app.
launchd starts it when Ebbly asks for something, and when the Mac starts, so that Firewall can load its list again. It runs as root, and it accepts a connection only
from a program that satisfies this code-signing requirement, which macOS checks:

```
anchor apple generic and identifier "com.alhusamia.ebbly.app"
and certificate leaf[subject.OU] = "<the developer's team ID>"
```

It refuses to start without a requirement. It runs only named operations that are built into it.
A caller cannot send it commands. When the app is replaced by an update, the helper notices and
steps down so that the new one starts.

| Operation | What it does | Limits |
|---|---|---|
| `systemdata.measure` | Sizes of folders | Read-only. Only under `/private/var`, `/private/tmp`, `/Library`, `/System/Library`, the Data volume's root and `/opt`, never a home folder. Sizes, never contents. |
| `systemdata.versions.delete` | Deletes the document version history | Stops `revisiond` first, or pauses it if macOS refuses. Deletes the contents of the store, not the folder, then starts `revisiond` again. If it cannot stop it, it deletes nothing. |
| `systemdata.staged-update.delete` | Deletes leftover update files | Only if the folder is older than the installed system. Keeps `Locked Files`. |
| `systemdata.wallpaper-downloads.delete` | Deletes unfinished wallpaper and screen saver downloads | Takes no path: finds `/private/var/folders/*/*/T/com.apple.idleassetsd` itself, without following links. Deletes only regular files named `CFNetworkDownload_*.tmp` directly in it, not changed for 3 days. |
| `systemdata.unified-log.erase` | Erases the system log | Takes no argument. Runs only Apple's `/usr/bin/log erase --all`, then `log erase --uuidtext`. |
| `systemdata.symbolication-cache.delete` | Deletes the symbols for crash reports | Takes no argument. Only `/System/Library/Caches/com.apple.coresymbolicationd`, opened without following links; deletes what is in it, never the folder, then stops `coresymbolicationd` (`kill -TERM`, `-KILL` after 5 seconds). |
| `timemachine.backups.delete` | Deletes backups from a Time Machine backup disk | Only on a disk Time Machine lists as connected, only dates it finds there itself, never the latest backup, never while a backup runs or while that is unknown. Runs `/usr/bin/tmutil delete`. |
| `debloat.status`, `.apply`, `.revert` | Reads, switches off and switches on Debloat items | Control identifiers only, from the built-in catalog. Nothing else. |
| `debloat.removeProfile` | Removes an Ebbly profile | Only identifiers `com.alhusamia.ebbly.policies` and `com.alhusamia.ebbly.policies.…`. Any other profile is refused. |
| `siri.orphan-subscriptions.plan`, `.execute` | Finds and removes the Apple Intelligence subscriptions of accounts that no longer exist | Backs up the database to `/Library/Application Support/Ebbly/backups/` first, changes it in one transaction, touches only rows that match no local account, and refuses if the account list looks wrong. The Siri & Apple Intelligence page runs it with the Free button of a deleted account, after you confirm. |
| `startupitems.record` | Reads macOS's background items record for Startup items | Read-only. Runs `/usr/bin/sfltool dumpbtm` (as root it asks no password; as a user it asks every time) and returns only the block of the account that asked. |
| `firewall.state` | Reads the Firewall list and whether the packet filter is applying it | Read-only. Runs `/sbin/pfctl` with fixed arguments to read the filter's state, its rules in `com.apple/ebbly` and that anchor's table. |
| `firewall.block`, `.unblock`, `.reapply`, `.pause` | Adds or removes an address, loads the saved list again, or pauses blocking | Ebbly's app is the only part that changes blocking; `MacSpaceCli` does not. The helper accepts these from any client that meets its signing requirement, if the account is an administrator. See the Firewall section above. |
| `rules.state` | Reads the rules, the profiles and their settings | Read-only. See the Firewall section above. |
| `rules.change`, `rules.import` | Changes the rules one at a time, or replaces them from a file you export | Writes only `rules.json`. `rules.import` checks the file entry by entry and a bad file changes nothing. The helper accepts these from any client that meets its signing requirement, if the account is an administrator. |
| `maintenance.flushDNS` | Clears the DNS cache | Takes no argument (any are refused). Runs only `/usr/bin/dscacheutil -flushcache`, then `/usr/bin/killall -HUP mDNSResponder`. The helper accepts it only if the account is an administrator. |
| `maintenance.reindexSpotlight` | Rebuilds the Spotlight index | Takes no argument (any are refused). Runs only `/usr/bin/mdutil -E /`. The helper accepts it only if the account is an administrator. |
| `removal.files.delete` | Deletes Ebbly's files in `/Library`, only for **Remove Ebbly** | Takes no path. Only files with the exact names Ebbly gives them, in its two folders, owned by root, never through a link; anything else stays. Refuses while a change Debloat made as root is still in place, unless you chose to keep the changes. The helper accepts it only if the account is an administrator. |
| `helper.ping` | Answers, so the app knows the helper is up | None |

The app's command-line tool, `MacSpaceCli`, inside the app bundle, is signed with the same team, but a
release's helper does not accept it: the helper talks only to the app. So the tool runs nothing as root,
and nothing runs as root without the app's confirmations. `MacSpaceCli helper` only reads whether the
helper is registered. Running module actions from the command line, and a helper that accepts the tool
for that, exist only in development builds.

### The configuration profile

Debloat's policies are settings only a configuration profile can force. Ebbly builds one
profile, `com.alhusamia.ebbly.policies` (shown as **Ebbly: policies**, organization "Ebbly"), with
every policy you switched off. It opens the profile, and you approve it in System Settings >
General > Device Management. Approving it replaces the earlier one. It is not marked as
impossible to remove. Switching the last policy back on removes it, through the helper, with
nothing to approve. You can also remove it yourself in System Settings.

### Code signing and updates

From 1.11.0 on, Ebbly is signed with its developer's Developer ID (team `RVS8VP979M`), with the
hardened runtime, and notarized by Apple: Apple checked the app and its disk image for known
malware. Sparkle's own components are signed with the same identity. Versions up to 1.10.0 carry
another certificate (team `68DUH8F9W4`) and are not notarized.

Updates are signed with an EdDSA key as well. Its public half is inside Ebbly (`SUPublicEDKey`),
and Sparkle checks every download against it before installing. The private half of that key and
the signing identity are not in this repository. A copy of Ebbly built without the public key
never checks for updates.

## Verify a download

Put `Ebbly-x.y.z.dmg` and `Ebbly-x.y.z.dmg.sha256` in one folder:

```bash
shasum -a 256 -c Ebbly-x.y.z.dmg.sha256
```

Then, after you drag Ebbly to Applications:

```bash
codesign -dv --verbose=4 /Applications/Ebbly.app
codesign --verify --deep --strict --verbose=2 /Applications/Ebbly.app
```

You should see `Authority=Developer ID Application: Yazan Alhusamia (RVS8VP979M)`,
`TeamIdentifier=RVS8VP979M` and the `runtime` flag. `spctl -a -vv /Applications/Ebbly.app` says
`accepted` and `source=Notarized Developer ID`.

## Uninstall completely

In Ebbly, **Settings > General > Remove Ebbly** puts back what Ebbly changed and removes its helper, its files
and the app; it lists first what stays. To do it by hand, the full steps are in the
[README](README.md#uninstall). In short:

1. In **Debloat**, press **Turn all back on**. This removes the overrides and the profile it made.
2. If the profile **Ebbly: policies** is still in System Settings > General > Device
   Management, remove it.
3. Quit Ebbly. Turn it off under System Settings > General > Login Items & Extensions, or run
   `/Applications/Ebbly.app/Contents/MacOS/MacSpaceCli helper --unregister`.
4. Remove the app: drag **Ebbly** to the Trash.
5. Remove its data and preferences:
   ```bash
   rm -rf ~/Library/Application\ Support/Ebbly ~/Library/Logs/Ebbly ~/Library/Caches/com.alhusamia.ebbly.app
   defaults delete com.alhusamia.ebbly.app
   sudo rm -rf /Library/Application\ Support/Ebbly
   ```
6. Remove Ebbly from System Settings > Privacy & Security > Full Disk Access.
