[English](PRIVACY.md) · [Português](PRIVACY.pt-BR.md) · [Español](PRIVACY.es.md) · [Français](PRIVACY.fr.md) · **Deutsch** · [العربية](PRIVACY.ar.md)

# Datenschutzerklärung — Ebbly

**Zuletzt aktualisiert: 6. Oktober 2026 · Gilt für Ebbly 1.0.0 und neuer**

Ebbly erfasst, speichert oder überträgt keine Nutzungsdaten. Es gibt keine Analyse, keine
Telemetrie, keine Absturzberichte und keine Werbung. Ebbly hat kein Account-System, du legst
also nie ein Profil an und meldest dich nie an.

Dieses Dokument beschreibt genau, was Ebbly liest, wo es das ablegt und wann
es das Netzwerk nutzt.

---

## Was auf deinem Mac bleibt

Ebbly misst deinen Speicher, liest einige Systemeinstellungen und schreibt einige kleine
Dateien auf deinen eigenen Mac. Nichts davon verlässt deinen Mac. Die einzige Ausnahme ist die Seite „Updates“, die ausgeschaltet bleibt, bis du sie einschaltest: siehe
[Updates für deine anderen Apps](#updates-für-deine-anderen-apps).

| Daten | Wo sie gespeichert werden |
|---|---|
| Deine Einstellungen: Thema, Fensterauswahl, welche Module aktiviert sind, Moduloptionen, automatische Bereinigung, Mitteilungseinstellungen, die zuletzt von jedem Modul gezeigte Kachel, der Schritt beim ersten Start | macOS-Einstellungen (`UserDefaults`) für Ebbly, `~/Library/Preferences/com.alhusamia.ebbly.app.plist` |
| Eigene Einstellungen von Sparkle: ob automatisch nach Updates gesucht wird und wann zuletzt gesucht wurde | Dieselbe Einstellungsdatei |
| Bereinigungsverlauf: wann, welches Modul, wie viel freigegeben wurde, wie es gestartet wurde, eine einzeilige Zusammenfassung | `~/Library/Application Support/Ebbly/cleanup-history.json` |
| Speicher, den macOS behalten hat, obwohl Ebbly ihn zur Freigabe angefordert hatte | `~/Library/Application Support/Ebbly/purge-holdouts.json` |
| Debloat-Journal: jede Einstellung, die Ebbly geändert hat, ihr Wert davor und danach, der macOS-Build und der Zeitpunkt | `~/Library/Application Support/Ebbly/debloat-journal.json` und, für Änderungen durch das Hilfsprogramm, `/Library/Application Support/Ebbly/debloat-journal.json` |
| Debloat-Überwachung: welche Funktionen macOS wieder eingeschaltet hat und wann (die letzten 20 Ereignisse) | `~/Library/Application Support/Ebbly/debloat-watch.json` |
| Das Debloat-Profil, so wie es zu deiner Genehmigung bereitliegt | `~/Library/Application Support/Ebbly/Profiles/Ebbly.mobileconfig` |
| Deine Siri-Sprache und deine Siri-Stimme, gesichert, solange Apple Intelligence aus ist, damit Ebbly sie wiederherstellen kann | `~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` |
| Apple Intelligence-Überwachung (nur wenn du sie einschaltest): der zuletzt gesehene Zustand und ein Protokoll der Änderungen | `~/Library/Application Support/Ebbly/ai-watch-state.json` und `~/Library/Logs/Ebbly/ai-watch.jsonl` |
| Ein Backup der Abonnement-Datenbank von macOS, nur wenn du übrige Apple Intelligence-Abonnements gelöschter Accounts entfernst | `/Library/Application Support/Ebbly/backups/` |
| Update-Downloads | Der Cache-Ordner von Sparkle, `~/Library/Caches/com.alhusamia.ebbly.app/` |
| Die letzten Ergebnisse der Seite „Updates“ und die Downloads eines Updates während der Installation (beides wird gelöscht, wenn du Updates ausschaltest) | `~/Library/Caches/com.alhusamia.ebbly.updates/` |
| Das letzte Ergebnis des Malware-Scans: die Dateien, die zu den Regeln von Apple passten, wie viele Dateien geprüft wurden und eine vorübergehende Kopie der Regeln von Apple, solange eine Prüfung läuft | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/` |
| Die Funde des Echtzeitschutzes, die Tageszahl der neu geprüften Dateien und welche Funde er schon gemeldet hat | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/live.json` |
| Der Verlauf der Netzwerkaktivität, nur wenn du **Netzwerkaktivität aufzeichnen** einschaltest: für die letzten 7 Tage die Apps, die sich verbunden haben, die Adressen und Ports, mit denen sie verbunden waren, und die Daten, die sie gesendet und empfangen haben (höchstens 20 MB; wird gelöscht, wenn du die Aufzeichnung oder das Modul ausschaltest) | `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` |
| Die Firewall-Liste: die Adressen und Bereiche, die du blockieren wolltest, wem jede gehört, die App, aus der du sie blockiert hast (falls aus der Netzwerkaktivität), wann, und die Nummer, die der Paketfilter Ebbly beim Einschalten gegeben hat, mit dem Zeitpunkt des letzten Starts des Mac | `/Library/Application Support/com.alhusamia.ebbly/firewall.json` (nur von root (dem Systemkonto) lesbar, nur vom Hilfsprogramm geschrieben) |
| Die Regeln, Profile und Einstellungen der Firewall: für jede App oder jedes Programm, ob es erlaubt oder blockiert wird, mit den Adressen, Ports und Ordnern, die du gewählt hast | `/Library/Application Support/com.alhusamia.ebbly/rules.json` (nur für root (das Systemkonto) lesbar, nur vom Helfer geschrieben) |
| Die neuen Apps, die auf deine Entscheidung warten (höchstens 200), und pro Tag, wie viele Verbindungen eine Regel blockiert hätte | `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json` (dein eigener Caches-Ordner) |

Du kannst alles jederzeit löschen. [README.de.md](README.de.md#deinstallieren) listet die Befehle
auf. Löschst du diese Dateien, vergisst Ebbly seinen Verlauf und seine Einstellungen. Löschst
du die Debloat-Journale, während Debloat-Schalter ausgeschaltet sind, kann Ebbly die
gesicherten Originalwerte nicht mehr wiederherstellen und verwendet stattdessen die Standardwerte
von macOS. Klicke zuerst auf **Alle wieder einschalten**.

### Was Ebbly liest

Ebbly liest diese Dinge auf deinem Mac, um seine Aufgabe zu erfüllen. Nichts davon sendet es
irgendwohin.

- **Namen und Größen von Dateien und Ordnern**, auf dem gesamten Speicher, sobald du ihm
  Festplattenvollzugriff gibst. Es liest nicht, was in deinen Dokumenten, Fotos, E-Mails oder
  Nachrichten steht. Es misst, wie viel Speicher sie belegen. Der Malware-Scan, „Index von Mail verkleinern“ und „Datenschutz“ weiter unten sind die Ausnahmen.
- **Die Daten der Dateien in den Caches der Apps** (`~/Library/Caches` und, mit
  Festplattenvollzugriff, der Cache-Ordner im Container jeder App,
  `~/Library/Containers/<App>/Data/Library/Caches`): wann jede erstellt, geändert oder zum ersten
  Mal gelesen wurde, und **wann jede App zuletzt geöffnet wurde**, wie Spotlight es festhält, um zu
  erkennen, welche Caches nichts nutzt. Die Dateien öffnet es nicht.
- **Die eigene Schätzung von Homebrew**, wenn Homebrew installiert ist: Ebbly führt
  `brew cleanup -n` aus, das nichts ändert, mit ausgeschalteter automatischer Aktualisierung und
  ohne Homebrews Statistiken, und nur, wenn Homebrew seine Paketliste schon hat, damit es nicht ins
  Internet geht.
- **Dockers eigene Listen**, wenn Docker auf diesem Mac schon läuft: Namen, Größen, Daten und
  Projekt-Labels seiner Volumes und ob ein Container sie nutzt. Ebbly fragt mit dem Werkzeug `docker`,
  nur über einen Socket auf diesem Mac, nie ein Docker auf einem anderen Computer. Es startet Docker
  nie und öffnet die Volumes nicht.
- **Einige Systemdateien:** die Datei zur Verfügbarkeit von Apple Intelligence, die Datenbank
  von macOS für Ressourcen-Abonnements, die Liste der installierten Konfigurationsprofile und die
  Apple Account-Datenbank (nur lesend, um herauszufinden, ob die iCloud-Synchronisierung von Siri
  an ist).
- **Die Namen der Benutzeraccounts auf diesem Mac**, um zu sagen, welcher Account Apple
  Intelligence an lässt.
- **Der Zustand von macOS:** Version und Build, ob der Systemintegritätsschutz an ist, ob der Mac
  in einer Geräteverwaltung registriert ist, die Namen laufender Prozesse (um zu prüfen, ob ein
  Debloat-Schalter gewirkt hat) und einige Zeilen des Systemprotokolls, die die eigenen
  Analyse-Entscheidungen von macOS festhalten (um zu prüfen, ob der Schalter für Analysedaten
  gewirkt hat).
- **Deine Fotomediathek, nur auf der Seite „Fotos“ und nur nachdem du auf „Erlauben“ gedrückt hast.** Ebbly liest
  Datum und Größe jedes Objekts, ob es ein Favorit oder bearbeitet ist, und eine kleine Vorschau, und vergleicht die
  Vorschauen auf deinem Mac (mit Apples Vision), um ähnliche Fotos zu finden. Die Vorschauen und die daraus
  gebildeten Fingerabdrücke bleiben im Ebbly-Ordner in deiner Library auf diesem Mac. Nichts wird irgendwohin
  gesendet und nichts aus iCloud geladen.
- **Bilddateien in den Ordnern, die die Seite „Fotos“ durchsucht, nur wenn du Festplattenvollzugriff erlaubst.**
  Ebbly liest diese Dateien auf deinem Mac, um Kopien und ähnliche Fotos zu finden. Die Miniaturen und die
  daraus gebildeten Fingerabdrücke bleiben im Ebbly-Ordner in deiner Library auf diesem Mac. Nichts wird
  irgendwohin gesendet.
- **Die Malware-Regeln von Apple und deine Dateien, nur für den Malware-Scan.** Er liest die Regeln, die das XProtect von Apple auf deinem Mac ablegt (`XProtect.yara` und `XPScripts.yr`, im XProtect-Paket unter `/private/var/protected` oder `/Library/Apple`) und, wenn du **Prüfen** oder **Alles prüfen** drückst oder die Übersicht prüft, den Inhalt der Dateien an den Orten, die er prüft: deine Apps, Downloads, Hintergrundobjekte, `~/Library/Application Support` und bei **Alles prüfen** deinen Home-Ordner und `/Users/Shared`. Er liest sie und führt sie nie aus. Der Abgleich läuft in einem eigenen Ebbly-Prozess auf diesem Mac. Das letzte Ergebnis (zu jedem Treffer: Pfad, Malware-Familie und Regel, wo er gefunden wurde, Größe und Datum; dazu, wie viele Dateien geprüft wurden, die Version der Regeln von Apple und wann die Prüfung lief) bleibt in seinem eigenen Ordner, `~/Library/Caches/com.alhusamia.ebbly.malwarescan/`, zusammen mit einer vorübergehenden Kopie der Regeln, solange eine Prüfung läuft. Er nutzt kein Netzwerk und sendet nichts irgendwohin.
- **Neue Dateien, nur für den Echtzeitschutz.** Er ist aus, bis du ihn einschaltest. Ist er an und Ebbly geöffnet (auch in der Menüleiste), meldet macOS Ebbly, wenn in `~/Downloads`, `~/Desktop`, `/Applications` und `~/Applications` eine Datei entsteht oder sich ändert. Ebbly behält die Namen nur im Arbeitsspeicher, wartet, bis sich die Datei nicht mehr ändert, liest sie dann und gleicht sie mit den Regeln von Apple ab, wie der Malware-Scan. Er liest Dateien und führt sie nie aus, und er tut nichts, wenn nichts Neues eintrifft oder Ebbly beendet ist. Ein Treffer wird in `live.json` im Ordner des Malware-Scans gespeichert (Pfad, Familie, Regel, Größe und Datum), dazu die Tageszahl der geprüften Dateien. Er nutzt kein Netzwerk und sendet nichts irgendwohin.
- **Der Index von Mail, nur wenn du auf der Seite „Wartung“ „Index von Mail verkleinern“ ausführst.** Es schreibt den Index von Mail auf diesem Mac neu (`Envelope Index`, in `~/Library/Mail`), damit er kleiner wird, liest nichts daraus, sendet nichts und behält eine Kopie daneben, bis es fertig ist.
- **Deine Backups von iPhone und iPad, die von Mail geladenen Anhänge und Geräte-Updates, nur für „Systemdaten“.** Es listet die Backup-Ordner in `~/Library/Application Support/MobileSync/Backup` auf und liest aus der `Info.plist` jedes Backups den Gerätenamen, das Modell und das Datum des letzten Backups, um sie in der Zeile zu zeigen, und die Kennung des Geräts, nur im Arbeitsspeicher, um zwei Geräte auseinanderzuhalten, sonst nichts. Es listet die Dateien im Ordner `Mail Downloads` von Mail und die `.ipsw`-Dateien in `~/Library/iTunes` nur nach Name und Größe auf. Nichts wird geöffnet oder gesendet; ein Backup, ein Anhang oder ein Update kommt nur in den Papierkorb, wenn du auf **Freigeben** drückst.
- **Welches Hintergrundbild du verwendest, nur für „Systemdaten“.** Es liest die Hintergrundbild-Einstellungen von macOS in `~/Library/Application Support/com.apple.wallpaper` und welche der dort gesicherten Videos geöffnet sind, um die verwendeten zu behalten. Es listet die Videos mit Name, Bild, Größe und Datum auf und nimmt Namen und Bilder aus Dateien, die macOS in diesem Ordner schon aufbewahrt. Nichts wird geladen oder gesendet; die ausgewählten kommen nur in den Papierkorb, wenn du auf **Freigeben** drückst.
- **Was KI-Tools hinterlassen, nur für „Systemdaten“.** Es misst genau die Ordner, die Tools wie Claude Code, OpenCode, Windsurf und Open Design anlegen, nur nach Größe und Datum, und liest, wohin die Links in `~/.local/bin` führen, um die verwendete Version zu behalten. Es öffnet nie einen Chat, eine Anmeldung, eine Einstellung oder eine Datenbank. Nichts wird gesendet.
- **Die Größe deines Papierkorbs, nur nach einem Freigeben.** Wenn die Seite Fertig nach einem Freigeben zeigt, was noch zu tun ist, und wenn Erfordert Aufmerksamkeit aufführt, was eine Seite in den Papierkorb verschoben hat, liest Ebbly die Größe von `~/.Trash` (die Aufzeichnungen des Ordners selbst, nicht den Inhalt deiner Dateien) und den freien Speicher des Datenträgers. Das braucht Festplattenvollzugriff; ohne ihn erscheint der Papierkorb nicht. Nichts wird gespeichert oder gesendet, und Ebbly leert den Papierkorb nur, wenn du in seiner Zeile auf **Freigeben** drückst und bestätigst.
- **Verlauf und Cookies deiner Browser, die Datenbanken der Berechtigungen und die Namen gemerkter WLAN-Netzwerke, nur für „Datenschutz“.** Es zählt die Seiten, Websites und Downloads in den Verlaufs- und Cookie-Datenbanken von Safari, Chrome, Edge, Brave, Arc, Vivaldi und Opera und liest die Größe der Cookie-Datei von Safari, nur auf diesem Mac, öffnet sie nur zum Lesen und behält nichts. Es liest aus den Berechtigungsdatenbanken von macOS (`TCC.db`, in deiner Library und in `/Library`), welche Apps die Kamera, das Mikrofon, die Bildschirmaufnahme, den Festplattenvollzugriff und ähnliche Berechtigungen nutzen dürfen, und mit `networksetup` die Namen der WLAN-Netzwerke, die dein Mac kennt. Beide Listen sind nur lesbar: Ebbly ändert nie eine Berechtigung und vergisst kein Netzwerk. Nichts wird irgendwohin gesendet. **Löschen** legt die eigenen Dateien eines Browsers nur dann in den Papierkorb, wenn du es drückst und bestätigst, und nur solange dieser Browser geschlossen ist. Passwörter, Lesezeichen, Erweiterungen und Einstellungen bleiben immer unberührt.
- **Was Apps und Browser deinem Mac hinzufügen, nur für „Erweiterungen“.** Es fragt das Erweiterungsregister von macOS (`pluginkit -mAv`), welche Erweiterungen von Apps installiert sind, und behält nur die von Drittanbietern (nicht die von Apple, nicht die unter `/System`, nicht die von Ebbly selbst). Es liest die Erweiterungsordner von Chrome, Edge, Brave, Arc, Vivaldi und Opera (den Namen jeder Erweiterung aus ihrer `manifest.json` und `_locales`, die Profilnamen in `Local State` und die Größe der Ordner) und die Plug-in-Ordner in `~/Library` und `/Library` (QuickLook, Spotlight, PreferencePanes, Internet Plug-Ins, Screen Savers, Input Methods und Audio-Plug-ins), mit dem Namen jedes Pakets und dem Namen dessen, der den Code signiert hat. Pakete von Apple selbst werden ausgeblendet. Alles bleibt auf diesem Mac, nichts wird irgendwohin gesendet. Ebbly ändert zwei Dinge, und nur wenn du eine Taste drückst: die Ein-/Aus-Einstellung einer Erweiterung einer App (`pluginkit -e use` oder `-e ignore`, dieselbe Einstellung, die Systemeinstellungen > Allgemein > Anmeldeobjekte & Erweiterungen nutzt) und es legt deine eigenen Plug-ins in `~/Library` in den Papierkorb. Es entfernt nie die Erweiterungen eines Browsers (das macht der Browser), ändert nie gemeinsame Plug-ins in `/Library` (es zeigt sie im Finder) und berührt nie Kernel- oder Systemerweiterungen.
- **Wie es deinem Mac geht, nur für Mac-Zustand.** Es liest, nur auf diesem Mac: die Last jedes Prozessorkerns (`host_processor_info`), die Programme, die den Prozessor nutzen (`ps -Aeo pcpu=,comm=`, gruppiert unter der App, Erweiterung oder dem Dienst, zu der sie gehören, und so benannt, wie sich diese App selbst nennt), Speichernutzung und Speicherdruck (`host_statistics64`, `kern.memorystatus_vm_pressure_level`), Swap (`vm.swapusage`), Ladestand, Zyklenzahl und Temperatur des Akkus (die Energiequellen von macOS und der Eintrag des Akkus in der Systemregistrierung), den Zustand und die maximale Kapazität des Akkus, wie macOS sie meldet (`system_profiler SPPowerDataType`, höchstens alle 10 Minuten), die von macOS gemeldete Wärmestufe (`ProcessInfo.thermalState`) und wann der Mac zuletzt gestartet wurde (`kern.boottime`). Solange die Seite Mac-Zustand oder das Fenster der Menüleiste offen ist, liest es alle 3 Sekunden die aktivsten Apps und für die Live-Diagramme einmal pro Sekunde den Prozessor, den Arbeitsspeicher, die Last der Grafik, die Temperatur von Chip und Akku, wie viele Bytes das Netzwerk und die Datenträger bewegt haben (nur die Summen, nie den Inhalt oder das Ziel) und die Leistung, die der Mac aufnimmt. Es misst Prozessor und die aktivsten Apps einmal pro Minute, solange das Fenster von Ebbly offen ist (alle 10 Minuten, wenn eine andere App vorne ist), und einmal beim Start von Ebbly. Die Prüfung auf der Seite Start liest weniger: Speicherdruck, Akku, Wärme und wann der Mac zuletzt gestartet wurde, ohne Prozessorprobe und ohne `ps`. Solange das Symbol in der Menüleiste ist, liest es die Werte der Diagramme auch bei geschlossenem Fenster alle 5 Sekunden, damit sie beim Öffnen schon eine Linie haben: ohne `ps` und ohne `system_profiler`, und nicht, während der Bildschirm aus ist. Die letzte Minute der Diagramme bleibt nur im Arbeitsspeicher. Willst du das nicht, schalte **Mac-Zustand** unter Einstellungen > Module aus. Mehr liest es im Hintergrund nur, wenn du **Wenn dein Mac Aufmerksamkeit braucht** unter Einstellungen > Mitteilungen einschaltest. Dann liest es, solange Ebbly geöffnet ist, auch in der Menüleiste, einmal pro Minute die Last des Prozessors, den Speicherdruck, den Ladestand des Akkus, ob der Mac am Strom hängt, und die Wärme, und noch einmal, wenn macOS eine Änderung meldet, ohne `ps` und ohne `system_profiler`. Auch die andere Ausnahme wählst du selbst: Mit **Prozessor** oder **Speicher** neben dem Symbol in der Menüleiste (Einstellungen > Allgemein) liest es nur diesen einen Wert, die Last des Prozessors alle 3 Sekunden oder den belegten Arbeitsspeicher alle 10 Sekunden, ohne `ps` und ohne `system_profiler`, und nicht, während die Bildschirme oder der Mac schlafen. **Freier Speicherplatz** liest dort einmal pro Minute den freien Platz auf dem Datenträger. Es ändert nichts und sendet nichts irgendwohin. Auf dem Datenträger speichert es nur, wann jede dieser Mitteilungen zuletzt kam, zusammen mit den Einstellungen von Ebbly.
- **Die Verbindungen deiner Apps, nur für die Netzwerkaktivität.** Die Netzwerkaktivität startet `nettop`, ein Werkzeug, das in macOS enthalten ist und die offenen Verbindungen jeder App auflistet. Ebbly liest den Namen jeder App, die Adresse und den Port, mit denen sie verbunden ist, ob sie TCP oder UDP nutzt und wie viele Daten sie gesendet und empfangen hat, und ermittelt aus einer in die App eingebauten Liste, wem jede Adresse gehört (von iptoasn.com, Public Domain Dedication and License v1.0, Stand 28. Oktober 2026). Ebbly lädt diese Liste nie herunter und schlägt keine Adresse online nach. **Jetzt** liest einmal, jedes Mal wenn die Seite gezeichnet wird, und schreibt nichts auf die Festplatte. Wenn du **Netzwerkaktivität aufzeichnen** einschaltest (standardmäßig aus), führt Ebbly einen Verlauf der letzten 7 Tage, höchstens 20 MB, in `~/Library/Caches/com.alhusamia.ebbly.networkactivity/`. Schaltest du die Aufzeichnung oder das Modul aus, wird er gelöscht. Nur die App Ebbly zeichnet auf, und nur solange sie läuft. Die Netzwerkaktivität blockiert selbst keine Verbindung (das macht die Firewall, über eine Taste in einer Zeile), liest nicht, was Apps senden, und sendet nichts irgendwohin. Eine Verbindung, die kürzer als etwa zwei Sekunden dauert, kann fehlen.
- **Die offenen Ports deiner Programme, nur für die Netzwerkaktivität.** Beim Start von Ebbly, beim Öffnen der Seite, beim Aktualisieren und nach einem Beenden fragt Ebbly macOS, welche Programme deines Benutzerkontos auf Verbindungen warten: Name und Ort auf der Festplatte, Prozessnummer und Startzeit, Portnummern und Adressen sowie den Ordner, in dem das Programm arbeitet, dessen Name zwei Kopien eines Programms unterscheiden hilft. Aus der Datei jedes Programms liest Ebbly, wer es signiert hat. Ebbly liest nichts, was sie senden oder empfangen, behält die Liste nur im Speicher und sendet nichts irgendwohin. Programme anderer Benutzer werden nicht gelesen.
- **Die Adressen, die du blockierst, nur für die Firewall.** Sie führt die Liste, die du mit **Adresse hinzufügen…** und mit **Blockieren** in den Zeilen der Netzwerkaktivität aufbaust (siehe die Tabelle oben), und fragt den Paketfilter von macOS mit `pfctl`, was er gerade tut. Sie liest weder Datenverkehr noch Namen von Websites. Die Liste bleibt auf diesem Mac, nur von root (dem Systemkonto) lesbar, und nichts wird irgendwohin gesendet. Entfernst du einen Eintrag oder löschst du die Datei, ist er aus der Liste weg. Die Sperrregeln selbst liegen im Speicher von macOS und sind beim nächsten Neustart weg.
- **Deine Regeln, nur für die Firewall.** Eine Regel legt für eine App oder ein Programm fest, ob seine Verbindungen erlaubt oder blockiert werden, auf Wunsch für eine Adresse, einen Port oder einen Ordner, und Regeln werden in Profilen zusammengefasst. Sie bleiben auf diesem Mac in der Datei aus der Tabelle oben, die nur der Helfer schreibt. Die Netzwerkaktivität, die die Verbindungen schon sieht, vergleicht sie mit den Regeln und hält in deinem Caches-Ordner die neuen Apps fest, die noch keine Regel entscheidet, und die tägliche Zahl der Verbindungen, die eine Regel blockiert hätte; eine App verlässt diese Liste, sobald du sie entscheidest. **Exportieren…** schreibt `Ebbly rules <Datum>.json` in deinen Ordner Downloads, **Importieren…** liest eine solche Datei. Nichts verlässt deinen Mac. Solange **Apps blockieren** ausgeschaltet ist, oder in einer Version ohne diesen Schalter, blockiert eine Blockierregel nichts: Die Netzwerkaktivität zeigt sie als **Würde blockieren**. Ist es eingeschaltet, teilt macOS der Netzwerkerweiterung von Ebbly bei jeder neuen Verbindung mit, welche App sie öffnet und zu welcher Adresse und welchem Port, damit sie ablehnen kann, was deine Regeln blockieren. Die Erweiterung sieht nicht nach, was eine Verbindung überträgt, und notiert nur, wann sie gestartet und beendet wurde und wie viele Verbindungen sie gesehen und blockiert hat, im Protokoll dieses Mac.

---

## Wann Ebbly das Netzwerk nutzt

Ebbly nutzt das Netzwerk für zwei Zwecke: **Updates für Ebbly selbst** und, nur wenn du es einschaltest,
**die Suche nach neueren Versionen deiner anderen Apps**. Es hat keine Analyse, keine Anmeldung und keine andere Verbindung.

### Wann es nach Updates sucht

Ebbly nutzt [Sparkle](https://sparkle-project.org), um Updates zu finden und zu installieren.
Es nimmt in diesen Fällen Verbindung zum Netzwerk auf:

- wenn du im Menü „Ebbly“ **Nach Updates suchen …** wählst oder in den Einstellungen **Jetzt
  prüfen**;
- etwa einmal am Tag, solange Ebbly läuft, wenn automatische Prüfungen an sind.

Automatische Prüfungen sind aus, bis du in den Einstellungen **Automatisch nach Updates suchen**
einschaltest oder die Frage, die Sparkle ab dem zweiten Start einmal stellt, mit Ja beantwortest.
Bis dahin sucht Ebbly nicht von selbst. Ein Build, den du selbst aus dem Quellcode erstellst,
hat keinen Update-Schlüssel und sucht nie nach Updates.

Eine Prüfung ruft eine Datei von GitHub ab:

```
https://github.com/alhusamia/ebbly-downloads/releases/latest/download/appcast.xml
```

Wie bei jeder Webanfrage kann GitHub deine IP-Adresse sehen. Die Anfrage enthält außerdem den
Namen und die Version von Ebbly sowie die Version von Sparkle, im üblichen
`User-Agent`-Header. Ebbly sendet kein Systemprofil, keine Hardwareinformationen und keinerlei
Kennung. Das optionale Systemprofil von Sparkle ist nicht eingeschaltet. Wie GitHub diese Anfrage
behandelt, regelt die
[GitHub-Datenschutzerklärung](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
(auf Englisch).

Wenn du ein Update annimmst, lädt Sparkle es von GitHub Releases herunter. Jedes Update ist
signiert. Sparkle prüft die Signatur gegen den öffentlichen Schlüssel in Ebbly, bevor es etwas
installiert.

### Updates für deine anderen Apps

Die Seite **Updates** sucht nach neueren Versionen der Apps auf deinem Mac. Sie ist **standardmäßig ausgeschaltet**. Solange **Nach
Updates suchen** ausgeschaltet ist, kontaktiert Ebbly keine der folgenden Adressen und sendet nichts. Ausschalten löscht auch die
gespeicherten Ergebnisse und Downloads.

Ist sie eingeschaltet, fragt eine Prüfung jede App nur bei der Quelle, die diese App nutzt:

- **Apps, die sich mit Sparkle aktualisieren:** die Feed-Adresse der App selbst und, nur wenn du **Installieren** drückst, die
  Download-Adresse der App selbst.
- **Apps aus dem App Store:** `https://itunes.apple.com/lookup`. Die Anfrage enthält nur die Kennung der App (Bundle Identifier) und
  die Region deines Mac (ihr Ländercode).
- **Apps, die mit Electron gebaut sind:** die Update-Adresse der App selbst, aus der App gelesen (oft eine Seite auf `github.com`).
- **Homebrew:** Ebbly führt `brew` auf deinem Mac aus, mit ausgeschalteter automatischer Aktualisierung und Analyse von
  Homebrew. `brew` liest den Index von Homebrew über seine eigene Verbindung; Ebbly sendet selbst nichts.

Eine Prüfung läuft, wenn du **Aktualisieren** oder **Einschalten** drückst und wenn die Übersicht sucht und die letzte
Prüfung über zehn Minuten her ist. Jede Anfrage nutzt nur HTTPS (sie folgt Weiterleitungen auf andere HTTPS-Server, etwa die Dateiserver von GitHub und Content-Delivery-Netzwerke; eine Weiterleitung auf etwas anderes wird abgelehnt), trägt keine
Cookies, wird nach 15 Sekunden ohne Antwort abgebrochen, und höchstens vier laufen gleichzeitig. Der `User-Agent`-Header lautet `Ebbly/` und die
Version. Wie bei jeder Webanfrage kann jeder dieser Server deine IP-Adresse sehen. Ebbly sendet keine Liste deiner Apps, kein
Systemprofil und keine Kennung irgendeiner Art: Jeder Server wird nur nach seiner eigenen App gefragt.

Ebbly installiert nur ein Update, dessen Entwicklersignatur stimmt, und legt die alte Version in den Papierkorb.

### Was nicht von Ebbly stammt

Schaltest du Apple Intelligence wieder ein, lädt macOS (nicht Ebbly) möglicherweise dessen
Modelle. Wenn du eine geladene App öffnest, prüft macOS sie möglicherweise bei Apple. Das sind
eigene Verbindungen von macOS.

---

## Was Ebbly nie tut

- Es sendet nie deine Dateiliste, Speicherwerte, Einstellungen, deinen Bereinigungsverlauf oder
  Account-Namen irgendwohin.
- Es liest nie den Inhalt deiner Dokumente, Fotos, E-Mails oder Nachrichten. Die Seite „Fotos“ ist eine Ausnahme, und nur wenn du es erlaubst: siehe oben. Der Malware-Scan ist eine weitere: Er liest die Dateien an den Orten, die er prüft, um sie mit den Regeln von Apple zu vergleichen, und behält nichts von ihrem Inhalt. „Index von Mail verkleinern“ ist die dritte: Es schreibt den Index von Mail auf diesem Mac neu, damit er kleiner wird, liest nichts daraus, sendet nichts und behält eine Kopie, bis es fertig ist. „Datenschutz“ ist die vierte: Es zählt, was deine Browser speichern, wie oben beschrieben, und sendet nichts.
- Es bittet dich nie, einen Account anzulegen oder dich anzumelden.
- Es meldet nie Abstürze oder Nutzung, weder an den Entwickler noch an sonst jemanden.

### Zu Berechtigungen und zum Hilfsprogramm

Ebbly bittet um einige Genehmigungen, jeweils im eigenen Dialog von macOS oder in den
Systemeinstellungen, daher sieht es nie dein Passwort:

- **Festplattenvollzugriff**, um alles auf dem Speicher zu messen und den Zustand von Apple
  Intelligence zu lesen.
- **Ein privilegiertes Hilfsprogramm**, ein Launch-Daemon (`com.alhusamia.ebbly.helper`), der die
  wenigen Aufgaben erledigt, die einen Administrator erfordern. Es akzeptiert nur Clients, die
  vom selben Entwicklerteam wie Ebbly signiert sind, und führt nur Operationen aus, die fest
  in ihm eingebaut sind.
- **Ein Konfigurationsprofil**, nur wenn du eine Debloat-Richtlinie ausschaltest.
- **Fotos**, nur wenn du auf der Seite „Fotos“ „Erlauben“ drückst, um ähnliche Fotos und große Videos zu finden und die gewählten nach „Zuletzt gelöscht“ zu legen.
- **Mitteilungen**, um dir zu sagen, wenn etwas fertig ist oder dich braucht.

Was das Hilfsprogramm und das Profil tun können, steht in [SECURITY.de.md](SECURITY.de.md).

---

## Kinder

Ebbly ist ein Dienstprogramm für macOS und richtet sich nicht an Kinder. Es erfasst von
niemandem personenbezogene Daten, in keinem Alter.

## Änderungen an dieser Erklärung

Ändert sich das Verhalten von Ebbly, ändert sich dieses Dokument mit, und das Datum oben
ändert sich ebenfalls. Der Verlauf dieser Datei ist in diesem Repository öffentlich, du kannst
also genau sehen, was sich wann geändert hat.

## Kontakt

Fragen zum Datenschutz oder zu allem in diesem Dokument:

[GitHub Issues](https://github.com/alhusamia/ebbly-downloads/issues)
