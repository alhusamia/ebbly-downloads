[English](SECURITY.md) · [Português](SECURITY.pt-BR.md) · [Español](SECURITY.es.md) · [Français](SECURITY.fr.md) · **Deutsch** · [العربية](SECURITY.ar.md)

# Sicherheitsrichtlinie

Ebbly ist eine kostenlose App für macOS. Sie läuft mit deinem normalen
Benutzeraccount. Für die wenigen Aufgaben, die einen Administrator erfordern, nutzt sie ein
privilegiertes Hilfsprogramm, das du einmal genehmigst. Sie erfasst keine Daten über dich. Dieses
Dokument erklärt genau, was Ebbly auf deinem Mac berührt und wie du ein Problem meldest.

## Sicherheitslücke melden

Nutze die private Schwachstellenmeldung von GitHub:
[Sicherheitslücke melden](https://github.com/alhusamia/ebbly-downloads/security/advisories/new).
Gib die Details und die Schritte zur Reproduktion an. Bitte eröffne kein öffentliches Issue für eine Sicherheitsmeldung. Du erhältst
innerhalb weniger Tage eine Eingangsbestätigung.

Was zählt: alles, womit ein anderes Programm das Hilfsprogramm dazu bringen kann, etwas zu tun,
was du nicht verlangt hast, womit Ebbly etwas löschen oder ändern kann, was es nicht dürfte,
oder womit sich ein Update ohne die Signatur der Version installieren lässt.

## Unterstützte Versionen

Sicherheitskorrekturen erscheinen nur in der neuesten Version. Aktualisiere immer auf die neueste
Version, von [Releases](https://github.com/alhusamia/ebbly-downloads/releases/latest), mit
**Nach Updates suchen …**.

## Was Ebbly auf deinem Mac tut

### Netzwerk

Ebbly baut Netzwerkverbindungen für Updates auf. Wenn du **Nach Updates
suchen …** wählst (oder **Jetzt prüfen** in den Einstellungen) und, falls du **Automatisch nach
Updates suchen** eingeschaltet hast, etwa einmal am Tag, solange es läuft, liest es den
Update-Feed (`appcast.xml`), der mit den Versionen auf GitHub gehostet wird. Wenn du ein Update
annimmst, lädt es die neue Version von GitHub Releases herunter. Über dich wird nichts gesendet,
und das optionale Systemprofil von Sparkle ist nicht eingeschaltet.

Das Modul „Updates“ ist standardmäßig ausgeschaltet und kontaktiert nichts, solange es aus ist. Eingeschaltet kontaktiert es die Update-Adresse jeder installierten App (einen Sparkle-Feed oder eine Electron-Update-Datei), `itunes.apple.com` für Apps aus dem App Store (nur die Kennung der App und die Region deines Mac) und über `brew` Homebrew. Nur HTTPS, keine Cookies, keine Liste deiner Apps. Es installiert nur ein Sparkle-Update, dessen Entwicklersignatur, Codesignatur und Signaturanforderung alle stimmen, wie die [Datenschutzerklärung](PRIVACY.de.md) beschreibt.

Es gibt keine Analyse, keine Telemetrie und keine Absturzberichte. Die Einzelheiten stehen in der
[Datenschutzerklärung](PRIVACY.de.md).

### Wo deine Daten gespeichert sind

Alles bleibt auf deinem Mac. Die Dateien von Ebbly liegen in
`~/Library/Application Support/Ebbly/`, `~/Library/Logs/Ebbly/`, in der Einstellungsdatei
`~/Library/Preferences/com.alhusamia.ebbly.app.plist` und, für das, was das Hilfsprogramm schreibt, in
`/Library/Application Support/Ebbly/`. Die [Datenschutzerklärung](PRIVACY.de.md) listet jede
Datei auf. Nichts davon wird irgendwohin hochgeladen.

### Was Ebbly löscht

| Was | Wo | Ausgeführt von |
|---|---|---|
| Caches von Apps, die geschlossen sind | Der Systemcache-Ordner pro Benutzer (`/var/folders/…/C`), außer den eigenen von Apple. Die Ordner `Cache`, `Code Cache`, `GPUCache`, `DawnCache`, `DawnGraphiteCache`, `DawnWebGPUCache`, `GrShaderCache`, `ShaderCache` und `CachedData` in einem Chromium- oder Electron-Profil in `~/Library/Application Support`. | Die App, als du |
| Diagnose- und Absturzberichte, die älter als 7 Tage sind | `/Library/Logs/DiagnosticReports` und `~/Library/Logs/DiagnosticReports`. Eine Datei, die du nicht löschen darfst, wird übersprungen. | Die App, als du |
| Ungenutzte Systemressourcen, freigegebene Apple Intelligence-Modelle, Dateien, die Apps als löschbar markiert haben | Der eigene Bereinigungsdienst von macOS (CacheDelete). Ebbly fordert ihn in einem kurzlebigen Kindprozess an, sodass ein Fehler dort die App nicht zum Absturz bringen kann. | macOS |
| Lokale Kopien von Cloud-Dateien | Jeweils ein Cloud-Ordner (`~/Library/CloudStorage/…` oder iCloud Drive). Nur Dateien, die hochgeladen sind und keinen Konflikt haben. Die Dateien bleiben in der Cloud. | Die App, als du |
| Versionsverlauf von Dokumenten | `/System/Volumes/Data/.DocumentRevisions-V100` | Das Hilfsprogramm |
| Frühere Versionen der Dokumente, die du auswählst | Über den Versionsdienst von macOS, ein Dokument nach dem anderen, nur in deinem Benutzerordner und nie in iCloud Drive. Kurz vorher erneut geprüft: dieselbe Datei, dieselben Versionen. Das Dokument selbst bleibt. Kann nicht rückgängig gemacht werden. | Die App, als du |
| Übrige macOS-Update-Dateien | `/System/Volumes/Data/macOS Install Data`, nur wenn älter als das installierte System. Der Ordner `Locked Files` bleibt. | Das Hilfsprogramm |
| Unvollständige Downloads von Hintergrundbildern und Bildschirmschonern | Dateien `CFNetworkDownload_*.tmp` direkt in `/private/var/folders/*/*/T/com.apple.idleassetsd`, die sich seit 3 Tagen nicht geändert haben. Nur normale Dateien: Links und Unterordner werden abgelehnt. | Das Hilfsprogramm |
| Kopien, die macOS beim Prüfen einer App angelegt hat | `/var/folders/…/X/<App>.code_sign_clone`, nur wenn sie eigenen Speicher belegt (den einer älteren Version), bei geschlossener App und wenn nichts daraus läuft. | Die App, als du |
| Das Systemprotokoll | `/private/var/db/diagnostics` und `/private/var/db/uuidtext`, mit Apples eigenem `log erase --all` und `log erase --uuidtext`. | Das Hilfsprogramm |
| Die Symbole für Absturzberichte | Alles in `/System/Library/Caches/com.apple.coresymbolicationd`, der Ordner bleibt; danach wird `coresymbolicationd` beendet, damit der Speicher frei wird. macOS baut den Cache neu auf. | Das Hilfsprogramm |
| Der Papierkorb | Alles in `~/.Trash`. Ein geschütztes Objekt oder eines eines anderen Accounts bleibt. | Die App, als du |
| Lokale Schnappschüsse von Time Machine | `tmutil deletelocalsnapshots <Datum>`, ein Datum nach dem anderen: alle außer dem neuesten und dem neuesten aus einem Backup. Nie während eines Backups. | Die App, als du |
| Backups auf einem Time Machine-Backup-Volume | `tmutil delete`, die du auswählst, nie das neueste, auf einem angeschlossenen Volume, das Time Machine nutzt. Nie während eines Backups. | Das Hilfsprogramm |
| Docker-Volumes, die kein Container nutzt | `docker volume rm <Name>`, die du auswählst, eines nach dem anderen, nur in einem Docker, das auf diesem Mac schon läuft. Direkt davor erneut geprüft: gleicher Name, gleiches Erstellungsdatum, weiterhin ungenutzt. Nie `prune`, nie erzwungen. Nicht widerrufbar. | Docker |

Was dieser Abschnitt aufzählt, wird endgültig gelöscht. Einige Seiten legen stattdessen, was du auswählst, in den Papierkorb, aus dem du es zurücklegen kannst: Große und alte Dateien, Doppelte Dateien, Fotos (Bilder in deinen Ordnern; Fotos und Videos der Mediathek kommen in „Zuletzt gelöscht“ in Fotos), Deinstallation, Updates (die alte Version einer App), Malware-Scan und in „Systemdaten“ die KI-Modelle, das Android-SDK, die Backups von iPhone und iPad, die Anhänge von Mail, die Updates für iPhone und iPad, alte Hintergrundvideos und die Testbrowser unter „Deine Wahl“ in „KI-Tools“. Caches, Systemressourcen und löschbare Dateien werden bei Bedarf neu
aufgebaut oder erneut geladen, und Cloud-Kopien werden beim Öffnen der Datei erneut geladen.
Berichte, Versionsverlauf, Update-Überbleibsel, das Systemprotokoll, Objekte im Papierkorb,
Schnappschüsse und Backups von Time Machine kommen nicht zurück. Jedes davon fragt zuerst
nach einer Bestätigung, außer der Schaltfläche **Freigeben** für die Caches einer einzelnen App.

### Was Ebbly ändert (Debloat)

Jede Änderung wird zuerst in ein Journal geschrieben, damit sie sich mit **Alle wieder einschalten** oder
durch Wiedereinschalten der Funktion rückgängig machen lässt.

| Schalter | Was sich ändert | Ausgeführt von |
|---|---|---|
| Personalisierte Werbung | `com.apple.AdLib`, Schlüssel `allowApplePersonalizedAdvertising` | Die App, als du |
| Siri & Diktat verbessern | `com.apple.assistant.support`, Schlüssel `Siri Data Sharing Opt-In Status` | Die App, als du |
| Absturzbericht-Dialog | Eine launchd-Überschreibung für `com.apple.DiagnosticsReporter` und `com.apple.ReportGPURestart` | Die App, als du |
| Analysedaten mit Apple teilen (Release-Builds von macOS) | `/Library/Application Support/CrashReporter/DiagnosticMessagesHistory.plist`, Schlüssel `AutoSubmit` und `ThirdPartyDataSubmit` | Das Hilfsprogramm |
| Siri AI, Visuelle Intelligenz | Überschreibungen von Feature-Flags in `/Library/Preferences/FeatureFlags/Domain/` | Das Hilfsprogramm |
| Hänger-Aufzeichnung (tailspin) | `tailspin disable` und `tailspin enable`, um es rückgängig zu machen | Das Hilfsprogramm |
| Die Richtlinien (sechs; sieben unter macOS 26 und in einer Betaversion von macOS) | Ein Konfigurationsprofil, `com.alhusamia.ebbly.policies` (siehe unten) | Du genehmigst es in den Systemeinstellungen |

Diese Änderungen bleiben bestehen, wenn du die App löschst, ohne sie wieder einzuschalten.

### Apple Intelligence

Der Schalter **Apple Intelligence** ändert den Schlüssel `Session Language` in
`com.apple.assistant.backedup`, das ist die Sprache von Siri. Ist er ausgeschaltet, erhält Siri
eine andere Sprache als die des Systems, und deine Siri-Stimme (`Output Voice`) bleibt
unverändert. Ebbly sichert beides in
`~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` und stellt es wieder
her, wenn du Apple Intelligence einschaltest oder wenn die Änderung nicht wirkt. Behält macOS die
Modelle, nachdem der Schalter aus ist, setzt Ebbly die Sprache möglicherweise auf die
Systemsprache und wieder zurück, was etwa eine Minute dauert, damit macOS sie freigibt. Bei aktiver
iCloud-Synchronisierung von Siri erreichen diese Änderungen auch deine anderen Geräte mit
demselben Apple Account. Ebbly kann diese Synchronisierung nicht ausschalten. Es sagt dir, wo
du das tun kannst.

### Berechtigungen

macOS übernimmt jede Abfrage, daher sieht Ebbly nie dein Passwort.

| Berechtigung | Wo | Wofür Ebbly sie nutzt |
|---|---|---|
| Festplattenvollzugriff | Systemeinstellungen > Datenschutz & Sicherheit | Messen von Ordnern, die macOS schützt, und Lesen des Zustands von Apple Intelligence, und Lesen der Dateien, die der Malware-Scan prüft, und Verkleinern des Index von Mail, und Lesen von Verlauf und Cookies der Browser und der Berechtigungsdatenbanken, und Auflisten der Backups von iPhone und iPad und der Anhänge von Mail |
| Ebbly-Hilfsprogramm | Systemeinstellungen > Allgemein > Anmeldeobjekte & Erweiterungen | Die Operationen unten |
| Konfigurationsprofil | Systemeinstellungen > Allgemein > Geräteverwaltung | Nur wenn du eine Debloat-Richtlinie ausschaltest |
| Mitteilungen | macOS fragt | Dir sagen, dass etwas fertig ist |

### Malware-Scan

Der Malware-Scan liest die XProtect-Regeln von Apple, in `/private/var/protected/xprotect/XProtect.bundle` oder in `/Library/Apple/System/Library/CoreServices/XProtect.bundle`, und ändert sie nie. Mit libyara (BSD 3-Clause, siehe [NOTICE](NOTICE)) vergleicht er sie mit den Dateien an den Orten, die er prüft, in einem eigenen Prozess, `MacSpaceCli yara-scan`: Die App schickt ihm die Regeldateien und eine Liste von Dateien, und er antwortet mit den Treffern. Dateien sind unvertrauenswürdige Eingaben: Ein Absturz oder eine Zeitüberschreitung beendet dort nur diesen Prozess und zählt als fehlgeschlagene Prüfung, nie als „Keine Treffer“. Der Prozess öffnet jede Datei, ohne Verknüpfungen zu folgen (`O_NOFOLLOW`), liest nur reguläre Dateien, überspringt Dateien über 100 MB und solche, die nicht auf diesem Mac liegen, und führt nie eine Datei aus, öffnet sie in einer App oder ändert sie. Weder der Prozess noch das Modul bauen Netzwerkverbindungen auf. Während einer Prüfung hält die App eine Kopie der Regeldateien in `~/Library/Caches/com.alhusamia.ebbly.malwarescan/rules/`, die danach gelöscht wird, damit eine Prüfung nie zwei Versionen der Regeln mischt. Alles läuft mit deinem Benutzeraccount, nicht mit dem Hilfsprogramm. **In den Papierkorb legen** legt einen Treffer in den Papierkorb, als du, erst nachdem du bestätigt hast und nachdem die Datei noch einmal geprüft wurde: Eine App wird ganz verschoben, nachdem sie sich beendet hat (nie erzwungen), und ein Hintergrundobjekt (einer deiner Hintergrundagenten) wird vorher ausgeschaltet. Was nur root verschieben kann, wird markiert und in Ruhe gelassen.

Der **Echtzeitschutz** ist standardmäßig aus. Ist er an, Ebbly geöffnet (auch in der Menüleiste) und der Festplattenvollzugriff erteilt, öffnet das Modul einen `FSEventStream` (eine öffentliche macOS-API, Ereignisse auf Dateiebene) für `~/Downloads`, `~/Desktop`, `/Applications` und `~/Applications`. Nichts fragt die Ordner in Abständen ab, und bei beendetem Ebbly läuft er nicht. Eine neue oder geänderte Datei kommt nur mit ihrem Namen in die Warteschlange und wird geprüft, wenn Größe und Datum 5 Sekunden gleich geblieben sind (unvollständige Downloads warten, bis sie umbenannt werden, und werden nach einer Stunde ohne Änderung verworfen); in einer App werden nur ausführbare Dateien geprüft, und ein hineinverschobener Ordner wird ganz durchlaufen, außer Ordnern namens `.git`, `node_modules`, `.build`, `DerivedData`, `Pods` und `.venv`, die nur ein Scan liest. Die Warteschlange geht alle 15 Sekunden an denselben Prozess `MacSpaceCli yara-scan`, und nur wenn etwas darin ist, mit denselben Grenzen, einer auf dieselbe Weise angelegten Kopie der Regeln und denselben Regeln für Links und Platzhalter wie bei einem Scan. Ein Treffer steht mit **In den Papierkorb legen** und einer Mitteilung in der Liste und wird nie automatisch verschoben. Ebbly kann nicht verhindern, dass eine Datei geöffnet wird: Dafür braucht es eine Endpoint-Security-Erweiterung, die Ebbly nicht hat, und das XProtect von macOS tut es schon beim ersten Öffnen einer heruntergeladenen Datei. Wenn App und Modul ihn 30 Minuten lang nicht mehr einplanen (das Modul ist ausgeschaltet), hält der Beobachter beim nächsten Dateiereignis danach an. Er stellt keine Netzwerkverbindungen her.

### Netzwerkaktivität

Die Netzwerkaktivität startet `/usr/bin/nettop`, ein in macOS enthaltenes Werkzeug, mit deinem Benutzerkonto und festen Argumenten (`-n -x -J state,bytes_in,bytes_out`, mit `-L 1` für eine Messung und `-L 0 -s 2` während der Aufzeichnung) und liest seine Textausgabe. Sie braucht keine Berechtigung und nutzt den Helfer nicht. Sie baut keine Netzwerkverbindungen auf und nutzt keine Netzwerk-API: Wem eine Adresse gehört, kommt aus der Liste in der App (`IPOwners.bin`), nie aus einer Abfrage. Sie selbst blockiert oder ändert nie eine Verbindung (Blockieren in einer Zeile bittet die Firewall darum); nur **Beenden** unter Offene Ports beendet Verbindungen, indem es das Programm beendet, das sie hält. Der Verlauf besteht aus Dateien in `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` (7 Tage, höchstens 20 MB), die nur die App Ebbly schreibt. `MacSpaceCli` kann die Verbindungen des Augenblicks lesen, startet aber nie eine Aufzeichnung und löscht nie den Verlauf. Schaltest du die Aufzeichnung oder das Modul aus, wird der Prozess `nettop` beendet und der Verlauf gelöscht; beendest du Ebbly, endet auch der Prozess.

**Offene Ports** wird mit deinem Benutzerkonto über die Prozess-Schnittstelle von macOS (`libproc`) gelesen, ohne den Helfer und nur für die Programme deines Kontos. **Beenden** handelt erst, nachdem du bestätigt hast. Eine App wird auf normale Weise gebeten, sich zu beenden, und kann daher nach dem Sichern fragen; jedes andere Programm erhält das Signal `SIGTERM`, nie `SIGKILL`. Unmittelbar davor prüft Ebbly anhand der Startzeit und des Orts auf der Festplatte, dass die Prozessnummer noch zum selben Programm gehört. Abgelehnt werden Programme von Apple, Prozesse anderer Benutzer, Ebblys eigene und jedes Programm, das Ebbly nicht erkennen kann. Danach sieht es noch einmal nach und sagt, wenn das Programm noch läuft oder wieder gestartet wurde. `MacSpaceCli` kann die Ports auflisten, beendet aber nichts.

### Firewall

Die Firewall blockiert die Adressen und Bereiche, die du wählst, für alle Apps, über den Paketfilter von macOS, mit dem Hilfsprogramm. Das Hilfsprogramm führt `/sbin/pfctl` mit festen Argumenten aus, und nur im Anker `com.apple/ebbly`: Es lädt dort seine Regeln (`block return out quick`, damit eine ausgehende Verbindung sofort abgelehnt wird, und `block drop in quick` für neue eingehende Verbindungen, UDP und Ping, damit sie verworfen werden; die Ablehnung selbst erreicht die App weiterhin), liest den Zustand des Filters und leert seinen eigenen Anker. Die Adressen kommen vom Aufrufer als Text, den das Hilfsprogramm selbst prüft und schreibt; kein Regeltext kommt vom Aufrufer. Es schaltet den Paketfilter mit `pfctl -E` ein, was mitzählt, wie viele Programme ihn angefordert haben, behält die Nummer, die dieser Aufruf zurückgibt (ein Token), und gibt mit `pfctl -X` nur sein eigenes Token zurück. Es führt nie `pfctl -d` aus, was den Filter für alle anderen Programme ausschalten würde, die ihn nutzen, und berührt nie `/etc/pf.conf` oder einen anderen Anker. Es läuft als root.

Was das Hilfsprogramm ablehnt: alles, was keine IPv4- oder IPv6-Adresse oder kein solcher Bereich ist; einen Bereich, der größer ist als /16 (IPv4) oder /32 (IPv6); dein eigenes Netzwerk (Loopback, Link-Local, private Bereiche, den gemeinsamen Bereich 100.64.0.0/10, Multicast und die unbestimmten Adressen); und mehr als 1.000 Einträge. Das Modul lehnt außerdem die Adressen von GitHub ab, woher die Updates von Ebbly kommen, und warnt, bevor du Adressen von Eigentümern blockierst, die viele Websites bedienen (Amazon, Cloudflare, Google, Akamai, Fastly, Apple, Microsoft).

Die Liste ist `/Library/Application Support/com.alhusamia.ebbly/firewall.json`, gehört root, ist nur für root lesbar (Modus 0600) und wird nur vom Hilfsprogramm geschrieben, eine Änderung nach der anderen. Die Liste enthält auch das Token des Filters und den Zeitpunkt des letzten Starts des Mac; ein Token von einem anderen Start wird ignoriert. Eine Liste, die das Hilfsprogramm nicht lesen kann, wird unter einem anderen Namen beiseitegelegt und nie stillschweigend ersetzt. Nichts wird irgendwohin gesendet. macOS vergisst die Regeln bei jedem Neustart, daher startet das Hilfsprogramm mit dem Mac (`RunAtLoad`) und lädt die Liste wieder. Die App Ebbly ist der einzige Teil, der das Blockieren ändert (sie pausiert es, wenn du das Modul ausschaltest, die Liste bleibt, und wendet es an, wenn du das Modul einschaltest); `MacSpaceCli` tut das nicht. Das Hilfsprogramm selbst nimmt diese Operationen von jedem Client an, der seine Signatur-Anforderung erfüllt, wenn das Konto ein Administrator ist; das Ändern der Liste setzt also ein Administratorkonto voraus.

Grenzen: Das Blockieren gilt für den Datenverkehr dieses Mac und sagt nichts über andere Geräte. Wird Ebbly gelöscht, bleiben die Regeln bis zum nächsten Neustart und die Liste bleibt auf der Platte; hebe die Sperren vorher in der Firewall auf (siehe die [README](README.de.md#deinstallieren)). Wird die App kurz nach dem Ausschalten des Moduls zwangsweise beendet, zu einem Zeitpunkt, an dem das Hilfsprogramm nicht geantwortet hat, kann das Blockieren aktiv bleiben, bis du das Modul wieder ein- und ausschaltest.

Regeln pro App sind ein zweiter Teil der Firewall. Solange **Apps blockieren** ausgeschaltet ist, oder in einer Version ohne diesen Schalter, beobachten sie nur: Eine Blockierregel blockiert keine Verbindung, und die Netzwerkaktivität markiert die Verbindungen, die sie blockiert hätte, als **Würde blockieren**. Wenn du **Apps blockieren** einschaltest, bittet dich macOS, die Netzwerkerweiterung von Ebbly zu erlauben, einen Inhaltsfilter, den macOS als root ausführt. Bei jeder neuen Verbindung teilt macOS ihr mit, welche App sie öffnet und zu welcher Adresse und welchem Port; die Erweiterung vergleicht das mit deinen Regeln und lässt die Verbindung durch oder lehnt sie ab. Sie sieht nicht nach, was eine Verbindung überträgt, ändert nichts daran und führt keine Liste: Ihre Protokolleinträge sagen nur, wann sie gestartet und beendet wurde und wie viele Verbindungen sie gesehen und blockiert hat. Sie lässt alles durch, wenn sie die Regeln nicht lesen kann, und blockiert nie, was der Mac selbst braucht, um online zu sein. Stürzt die Erweiterung ab, startet macOS sie neu, meist innerhalb von Sekunden; bis dahin können blockierte Apps sich verbinden und andere Apps für einen Moment vielleicht nicht. Das Einschalten der Blockierung und ein Update von Ebbly, während sie eingeschaltet ist, können offene Verbindungen trennen. „Ebbly entfernen“ entfernt den Filter und die Erweiterung; macOS löscht die Datei der Erweiterung beim nächsten Neustart. Die Regeln, die Profile und ihre Einstellungen liegen in `/Library/Application Support/com.alhusamia.ebbly/rules.json`, gehören root, Modus 0600, in einem Ordner, den nur root beschreiben kann, und werden nur vom Helfer geschrieben, atomar und nie über einen Link; eine Datei, die der Helfer nicht lesen kann, wird umbenannt (`rules.json.unreadable-<Datum>`) und nie stillschweigend ersetzt. Drei Operationen bedienen sie: `rules.state` (nur lesend), `rules.change` (eine Änderung nach der anderen) und `rules.import` (prüft die Datei Eintrag für Eintrag, und eine fehlerhafte Datei ändert nichts). Regeln zu ändern oder zu importieren erfordert ein Administratorkonto. Die App liest die Regeln, um Verbindungen zu beurteilen, schreibt die Datei aber nicht. Die neuen Apps (höchstens 200) und die täglichen Zahlen der Verbindungen, die eine Regel blockiert hätte, liegen in `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json`, in deinem eigenen Caches-Ordner, unter einer Sperrdatei; eine App verlässt die Liste, wenn eine Regel sie entscheidet. **Exportieren…** schreibt `Ebbly rules <Datum>.json` nach Downloads. Nichts verlässt deinen Mac.

Was **Apps blockieren** nicht kann:

- **Es ist kein Schutz vor Malware.** Software mit Administratorrechten kann die Regeln ändern oder den Filter ausschalten.
- **Es beurteilt neue Verbindungen nach außen.** Eine neue oder geänderte Regel gilt nach etwa zwei Sekunden. Eine schon offene Verbindung läuft weiter, bis sie endet, und Verbindungen, die andere Geräte zu deinem Mac öffnen, werden nicht beurteilt.
- **Es stoppt die App, nicht was andere für sie tun.** Ein Download im Hintergrund, den macOS für eine blockierte App ausführt, wird auch blockiert. Eine Seite, die die App in deinem Browser öffnet, ist aber eine Verbindung des Browsers.
- **Eine blockierte App kann weiterhin Namen nachschlagen.** Apples Dienst dafür und die wenigen anderen, die der Mac braucht, um online zu sein (Zertifikate, Uhrzeit, WLAN), werden nie blockiert. Wer deinen DNS-Server betreibt, kann die Namen sehen.
- **Die Gegenseite kann einen Versuch bemerken.** Eine blockierte Verbindung kann für einige Tausendstelsekunden offen sein, bevor sie abgelehnt wird. In unserem Test auf einem stark ausgelasteten Mac (30. Dezember 2026) versuchte es ein blockiertes Programm 2.293-mal, und es kamen keine Daten durch. Ein Server kann aber trotzdem sehen, dass sich deine Adresse verbunden hat.
- **Andere Firewalls zählen auch.** Ist eine weitere eingeschaltet, verbindet sich eine App nur, wenn beide es erlauben. Das wurde mit einer weiteren eingeschalteten Firewall getestet. Noch nicht getestet: ein VPN, ein Wechsel des WLANs, ein langer Ruhezustand und macOS 26.

### Erweiterungen

„Erweiterungen“ liest das Erweiterungsregister von macOS mit `pluginkit -mAv`, die Erweiterungsordner der Browser der Chrome-Familie und die Plug-in-Ordner in `~/Library` und `/Library`, nur lesend. Es braucht keine Berechtigung und nutzt das Hilfsprogramm nicht: Alles läuft als du, ohne Passwort. Es ändert zwei Dinge. Das eine ist die Ein-/Aus-Einstellung einer Erweiterung einer App, pro Benutzer (`pluginkit -e use` oder `-e ignore`, dieselbe Einstellung wie in den Systemeinstellungen; Einschalten nutzt immer `use`). Das andere sind deine eigenen Plug-ins in `~/Library`, die es in den Papierkorb legt, und es lehnt alles ab, was nicht direkt in einem bekannten Plug-in-Ordner liegt oder ein Link ist. Es entfernt nie die Erweiterungen eines Browsers (das macht der Browser), ändert nie gemeinsame Plug-ins in `/Library` (es zeigt sie im Finder) und berührt nie Kernel- oder Systemerweiterungen. Pakete von Apple selbst werden auf der Seite ausgeblendet.

### Mac-Zustand

„Mac-Zustand“ liest, wie es dem Mac geht, mit Aufrufen an macOS und zwei Programmen, die es mitbringt: `ps` (die Programme, die den Prozessor nutzen) und `system_profiler SPPowerDataType` (Zustand und maximale Kapazität des Akkus, höchstens alle 10 Minuten). Arbeitsspeicher, Swap, Prozessorlast, Akku und Wärmestufe liest es direkt von macOS und liest keine Dateien, keinen Netzwerkverkehr und keine privaten Daten einer App. Für die Live-Diagramme liest es auch die Last der Grafik, die Leistung, die der Mac aufnimmt, und die Bytezähler von macOS für jede Netzwerkverbindung und jeden Datenträger: Summen, nie Inhalte oder Adressen. Für die Temperatur des Chips hat macOS keinen öffentlichen Aufruf, deshalb sucht Ebbly Apples eigene Funktionen dafür (`IOHIDEventSystemClient`) über ihren Namen; ohne sie zeigt es keine Temperatur. Es braucht keine Berechtigung und nutzt den Helfer nicht: alles läuft als du. Solange die Seite Mac-Zustand oder das Fenster der Menüleiste offen ist, liest es die Werte der Live-Diagramme einmal pro Sekunde und die aktivsten Apps alle 3 Sekunden. Es misst Prozessor und die aktivsten Apps einmal pro Minute, solange das Fenster von Ebbly offen ist (alle 10 Minuten, wenn eine andere App vorne ist), und einmal beim Start von Ebbly. Die Prüfung auf der Seite Start liest weniger: Speicherdruck, Akku, Wärme und wann der Mac zuletzt gestartet wurde, ohne Prozessorprobe und ohne `ps`. Solange das Symbol in der Menüleiste ist, liest es die Werte der Diagramme auch bei geschlossenem Fenster alle 5 Sekunden, aber nicht, während der Bildschirm aus ist; schaltest du Mac-Zustand unter Einstellungen > Module aus, hört das auf. Mehr liest es im Hintergrund nur für die Mitteilungen und den Wert in der Menüleiste, die du einschaltest (siehe [PRIVACY.de.md](PRIVACY.de.md)). Es ändert nichts, speichert nichts auf dem Datenträger und sendet nichts irgendwohin. Es hat keine Taste „Neustart“; nach 14 Tagen schlägt es vor, im Apple-Menü neu zu starten.

### Das privilegierte Hilfsprogramm

Das Hilfsprogramm ist ein Launch-Daemon, `com.alhusamia.ebbly.helper`, der aus der App heraus bei macOS
registriert wird. launchd startet ihn, wenn Ebbly etwas anfordert, und beim Start des Mac, damit die Firewall ihre Liste wieder lädt. Er läuft als root und
akzeptiert eine Verbindung nur von einem Programm, das diese Codesignatur-Anforderung erfüllt, die
macOS prüft:

```
anchor apple generic and identifier "com.alhusamia.ebbly.app"
and certificate leaf[subject.OU] = "<the developer's team ID>"
```

Ohne eine solche Anforderung startet er nicht. Er führt nur benannte Operationen aus, die fest in
ihm eingebaut sind. Ein Aufrufer kann ihm keine Befehle schicken. Wird die App durch ein Update
ersetzt, bemerkt das Hilfsprogramm es und beendet sich, damit das neue startet.

| Operation | Was sie tut | Grenzen |
|---|---|---|
| `systemdata.measure` | Größen von Ordnern | Nur lesend. Nur unter `/private/var`, `/private/tmp`, `/Library`, `/System/Library`, dem Stammverzeichnis des Datenvolumes und `/opt`, nie ein Benutzerordner. Größen, nie Inhalte. |
| `systemdata.versions.delete` | Löscht den Versionsverlauf von Dokumenten | Beendet zuerst `revisiond` oder hält es an, wenn macOS das verweigert. Löscht den Inhalt des Speichers, nicht den Ordner, und startet `revisiond` dann wieder. Kann es `revisiond` nicht beenden, löscht es nichts. |
| `systemdata.staged-update.delete` | Löscht übrige Update-Dateien | Nur wenn der Ordner älter ist als das installierte System. Behält `Locked Files`. |
| `systemdata.wallpaper-downloads.delete` | Löscht unvollständige Downloads von Hintergrundbildern und Bildschirmschonern | Nimmt keinen Pfad an: findet `/private/var/folders/*/*/T/com.apple.idleassetsd` selbst, ohne Links zu folgen. Löscht nur normale Dateien namens `CFNetworkDownload_*.tmp` direkt im Ordner, die sich seit 3 Tagen nicht geändert haben. |
| `systemdata.unified-log.erase` | Löscht das Systemprotokoll | Nimmt kein Argument an. Führt nur Apples `/usr/bin/log erase --all` aus, danach `log erase --uuidtext`. |
| `systemdata.symbolication-cache.delete` | Löscht die Symbole für Absturzberichte | Nimmt kein Argument an. Nur `/System/Library/Caches/com.apple.coresymbolicationd`, ohne Links zu folgen geöffnet; löscht den Inhalt, nie den Ordner, und beendet danach `coresymbolicationd` (`kill -TERM`, `-KILL` nach 5 Sekunden). |
| `timemachine.backups.delete` | Löscht Backups von einem Time Machine-Backup-Volume | Nur auf einem Volume, das Time Machine als angeschlossen meldet, nur Daten, die es dort selbst findet, nie das neueste Backup, nie während eines Backups oder wenn das unbekannt ist. Führt `/usr/bin/tmutil delete` aus. |
| `debloat.status`, `.apply`, `.revert` | Liest Debloat-Objekte, schaltet sie aus und wieder ein | Nur Kennungen von Einstellungen aus dem eingebauten Katalog. Sonst nichts. |
| `debloat.removeProfile` | Entfernt ein Ebbly-Profil | Nur die Kennungen `com.alhusamia.ebbly.policies` und `com.alhusamia.ebbly.policies.…`. Jedes andere Profil wird abgelehnt. |
| `siri.orphan-subscriptions.plan`, `.execute` | Findet und entfernt die Apple Intelligence-Abonnements von Accounts, die es nicht mehr gibt | Sichert zuerst die Datenbank in `/Library/Application Support/Ebbly/backups/`, ändert sie in einer einzigen Transaktion, berührt nur Zeilen, die zu keinem lokalen Account passen, und lehnt ab, wenn die Account-Liste falsch aussieht. Die Seite Siri & Apple Intelligence führt sie mit der Taste Freigeben eines gelöschten Accounts aus, nachdem du bestätigt hast. |
| `startupitems.record` | Liest das Hintergrundobjekte-Protokoll von macOS für Startobjekte | Nur lesend. Führt `/usr/bin/sfltool dumpbtm` aus (als root ohne Passwort; als Benutzer fragt es jedes Mal) und gibt nur den Block des fragenden Kontos zurück. |
| `firewall.state` | Liest die Firewall-Liste und ob der Paketfilter sie anwendet | Nur lesend. Führt `/sbin/pfctl` mit festen Argumenten aus, um den Zustand des Filters, seine Regeln in `com.apple/ebbly` und die Tabelle dieses Ankers zu lesen. |
| `firewall.block`, `.unblock`, `.reapply`, `.pause` | Fügt eine Adresse hinzu oder entfernt sie, lädt die gespeicherte Liste neu oder pausiert das Blockieren | Die App Ebbly ist der einzige Teil, der das Blockieren ändert; `MacSpaceCli` tut das nicht. Das Hilfsprogramm nimmt diese Operationen von jedem Client an, der seine Signatur-Anforderung erfüllt, wenn das Konto ein Administrator ist. Siehe den Abschnitt Firewall oben. |
| `rules.state` | Liest die Regeln, die Profile und ihre Einstellungen | Nur lesend. Siehe den Abschnitt Firewall oben. |
| `rules.change`, `rules.import` | Ändert die Regeln einzeln oder ersetzt sie durch eine Datei, die du exportiert hast | Schreibt nur `rules.json`. `rules.import` prüft die Datei Eintrag für Eintrag, und eine fehlerhafte Datei ändert nichts. Der Helfer nimmt diese Operationen von jedem Client an, der seine Signaturanforderung erfüllt, wenn das Konto ein Administrator ist. |
| `maintenance.flushDNS` | Leert den DNS-Cache | Nimmt keine Argumente an (jedes wird abgelehnt). Führt nur `/usr/bin/dscacheutil -flushcache` aus, dann `/usr/bin/killall -HUP mDNSResponder`. Der Helfer nimmt sie nur an, wenn das Konto ein Administrator ist. |
| `maintenance.reindexSpotlight` | Baut den Spotlight-Index neu auf | Nimmt keine Argumente an (jedes wird abgelehnt). Führt nur `/usr/bin/mdutil -E /` aus. Der Helfer nimmt sie nur an, wenn das Konto ein Administrator ist. |
| `removal.files.delete` | Löscht die Dateien von Ebbly in `/Library`, nur für **Ebbly entfernen** | Nimmt keinen Pfad an. Nur Dateien mit genau den Namen, die Ebbly ihnen gibt, in seinen zwei Ordnern, im Besitz von root, nie über einen Link; alles andere bleibt. Lehnt ab, solange eine Änderung, die Debloat als root gemacht hat, noch wirksam ist, außer du behältst die Änderungen. Das Hilfsprogramm nimmt es nur an, wenn das Konto ein Administrator ist. |
| `helper.ping` | Antwortet, damit die App weiß, dass das Hilfsprogramm läuft | Keine |

Das Befehlszeilenwerkzeug der App, `MacSpaceCli`, im App-Bundle, ist mit demselben Team signiert, aber
das Hilfsprogramm einer veröffentlichten Version nimmt es nicht an: Das Hilfsprogramm spricht nur mit der
App. Das Werkzeug führt also nichts als root aus, und nichts läuft ohne die Bestätigungen der App als
root. `MacSpaceCli helper` liest nur, ob das Hilfsprogramm registriert ist. Aktionen der Module über die
Befehlszeile, und ein Hilfsprogramm, das das Werkzeug dafür annimmt, gibt es nur in
Entwicklungsversionen.

### Das Konfigurationsprofil

Die Richtlinien von Debloat sind Einstellungen, die nur ein Konfigurationsprofil erzwingen kann.
Ebbly erstellt ein Profil, `com.alhusamia.ebbly.policies` (angezeigt als **Ebbly: policies**,
Organisation „Ebbly“), mit jeder Richtlinie, die du ausgeschaltet hast. Es öffnet das Profil,
und du genehmigst es unter Systemeinstellungen > Allgemein > Geräteverwaltung. Die Genehmigung
ersetzt das frühere Profil. Es ist nicht als unentfernbar markiert. Schaltest du die letzte
Richtlinie wieder ein, wird es über das Hilfsprogramm entfernt, ohne dass etwas zu genehmigen
ist. Du kannst es auch selbst in den Systemeinstellungen entfernen.

### Codesignatur und Updates

Ab Version 1.11.0 ist Ebbly mit der Developer ID seines Entwicklers signiert (Team `RVS8VP979M`),
mit Hardened Runtime, und von Apple notarisiert: Apple hat die App und ihr Disk-Image auf bekannte
Malware geprüft. Die eigenen Komponenten von Sparkle sind mit derselben Identität signiert. Versionen
bis 1.10.0 tragen ein anderes Zertifikat (Team `68DUH8F9W4`) und sind nicht notarisiert.

Updates sind außerdem mit einem EdDSA-Schlüssel signiert. Seine öffentliche Hälfte steckt in
Ebbly (`SUPublicEDKey`), und Sparkle prüft jeden Download dagegen, bevor es installiert. Die
private Hälfte dieses Schlüssels und die Signaturidentität sind nicht in diesem Repository. Eine
ohne den öffentlichen Schlüssel gebaute Kopie von Ebbly sucht nie nach Updates.

## Download prüfen

Lege `Ebbly-x.y.z.dmg` und `Ebbly-x.y.z.dmg.sha256` in einen Ordner:

```bash
shasum -a 256 -c Ebbly-x.y.z.dmg.sha256
```

Dann, nachdem du Ebbly in „Programme“ gezogen hast:

```bash
codesign -dv --verbose=4 /Applications/Ebbly.app
codesign --verify --deep --strict --verbose=2 /Applications/Ebbly.app
```

Du solltest `Authority=Developer ID Application: Yazan Alhusamia (RVS8VP979M)`,
`TeamIdentifier=RVS8VP979M` und das Flag `runtime` sehen. `spctl -a -vv /Applications/Ebbly.app` meldet
`accepted` und `source=Notarized Developer ID`.

## Vollständig deinstallieren

In Ebbly setzt **Einstellungen > Allgemein > Ebbly entfernen** zurück, was Ebbly geändert hat, und entfernt das
Hilfsprogramm, die Dateien und die App; vorher zeigt die Seite, was bleibt. Für den Weg von Hand stehen die vollständigen Schritte in der
[README](README.de.md#deinstallieren). Kurz gesagt:

1. Klicke in **Debloat** auf **Alle wieder einschalten**. Das entfernt die Überschreibungen und das
   Profil, das es angelegt hat.
2. Ist das Profil **Ebbly: policies** noch in Systemeinstellungen > Allgemein >
   Geräteverwaltung vorhanden, entferne es.
3. Beende Ebbly. Schalte es unter Systemeinstellungen > Allgemein > Anmeldeobjekte &
   Erweiterungen aus oder führe
   `/Applications/Ebbly.app/Contents/MacOS/MacSpaceCli helper --unregister` aus.
4. Entferne die App: Ziehe **Ebbly** in den Papierkorb.
5. Entferne ihre Daten und Einstellungen:
   ```bash
   rm -rf ~/Library/Application\ Support/Ebbly ~/Library/Logs/Ebbly ~/Library/Caches/com.alhusamia.ebbly.app
   defaults delete com.alhusamia.ebbly.app
   sudo rm -rf /Library/Application\ Support/Ebbly
   ```
6. Entferne Ebbly aus Systemeinstellungen > Datenschutz & Sicherheit > Festplattenvollzugriff.
