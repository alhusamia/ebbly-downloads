[English](PRIVACY.md) · [Português](PRIVACY.pt-BR.md) · [Español](PRIVACY.es.md) · **Français** · [Deutsch](PRIVACY.de.md) · [العربية](PRIVACY.ar.md)

# Politique de confidentialité — Ebbly

**Dernière mise à jour : 6 octobre 2026 · S’applique à Ebbly 1.0.0 et aux versions ultérieures**

Ebbly ne collecte, ne stocke et ne transmet aucune donnée d’usage. Il n’y a ni analyse d’usage,
ni télémétrie, ni rapport de plantage, ni publicité. Ebbly n’a pas de système de comptes : vous
ne créez donc jamais de profil et ne vous connectez jamais.

Ce document décrit précisément ce qu’Ebbly lit, où il le conserve, et quand il
utilise le réseau.

---

## Ce qui reste sur votre Mac

Ebbly mesure votre disque, lit quelques réglages système et écrit quelques petits fichiers sur
votre propre machine. Rien de tout cela ne quitte votre Mac. La seule exception est la page Mises à jour, désactivée tant que vous ne l’activez pas : voir
[Mises à jour de vos autres apps](#mises-à-jour-de-vos-autres-apps).

| Données | Où elles sont stockées |
|---|---|
| Vos réglages : thème, choix de fenêtre, modules activés, options des modules, nettoyage automatique, choix de notifications, la dernière tuile affichée par chaque module, l’étape du premier lancement | Préférences macOS (`UserDefaults`) d’Ebbly, `~/Library/Preferences/com.alhusamia.ebbly.app.plist` |
| Réglages propres à Sparkle : recherche automatique des mises à jour ou non, et date de la dernière vérification | Le même fichier de préférences |
| Historique de nettoyage : quand, quel module, combien d’espace libéré, comment il a démarré, un résumé d’une ligne | `~/Library/Application Support/Ebbly/cleanup-history.json` |
| Espace que macOS a conservé alors qu’Ebbly lui avait demandé de le libérer | `~/Library/Application Support/Ebbly/purge-holdouts.json` |
| Journal Debloat : chaque réglage qu’Ebbly a modifié, sa valeur avant et après, le build de macOS, et la date | `~/Library/Application Support/Ebbly/debloat-journal.json` et, pour les modifications faites par l’assistant, `/Library/Application Support/Ebbly/debloat-journal.json` |
| Surveillance Debloat : les fonctions que macOS a réactivées, et quand (les 20 derniers événements) | `~/Library/Application Support/Ebbly/debloat-watch.json` |
| Le profil Debloat, tel qu’il est préparé pour votre approbation | `~/Library/Application Support/Ebbly/Profiles/Ebbly.mobileconfig` |
| Votre langue et votre voix de Siri, enregistrées pendant qu’Apple Intelligence est désactivé pour qu’Ebbly puisse les rétablir | `~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` |
| Surveillance d’Apple Intelligence (seulement si vous l’activez) : le dernier état observé, et un journal des changements | `~/Library/Application Support/Ebbly/ai-watch-state.json` et `~/Library/Logs/Ebbly/ai-watch.jsonl` |
| Une sauvegarde de la base de données d’abonnements de macOS, seulement si vous supprimez les abonnements Apple Intelligence restants de comptes supprimés | `/Library/Application Support/Ebbly/backups/` |
| Téléchargements de mises à jour | Dossier de cache de Sparkle, `~/Library/Caches/com.alhusamia.ebbly.app/` |
| Les derniers résultats de la page Mises à jour et les téléchargements d’une mise à jour pendant son installation (tous deux supprimés quand vous désactivez Mises à jour) | `~/Library/Caches/com.alhusamia.ebbly.updates/` |
| Le dernier résultat de l’analyse antimalware : les fichiers qui correspondent aux règles d’Apple et le nombre de fichiers vérifiés, et une copie temporaire des règles d’Apple pendant une analyse | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/` |
| Les résultats de la Protection en temps réel, le nombre de nouveaux fichiers analysés dans la journée et les résultats déjà signalés | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/live.json` |
| L’historique de l’activité réseau, uniquement si vous activez **Enregistrer l’activité réseau** : pour les 7 derniers jours, les apps qui se sont connectées, les adresses et les ports auxquels elles se sont connectées, et les données qu’elles ont envoyées et reçues (20 Mo au plus ; supprimé quand vous désactivez l’enregistrement ou le module) | `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` |
| La liste du Coupe-feu : les adresses et plages que vous avez choisi de bloquer, à qui appartient chacune, l’app depuis laquelle vous l’avez bloquée (si c’était depuis l’activité réseau), quand, et le numéro que le filtre de paquets a donné à Ebbly quand il a été activé, avec l’heure du dernier démarrage du Mac | `/Library/Application Support/com.alhusamia.ebbly/firewall.json` (lisible uniquement par root (le compte du système), écrite uniquement par l’assistant) |
| Les règles, profils et réglages du Coupe-feu : pour chaque app ou programme, s’il est autorisé ou bloqué, avec les adresses, ports et dossiers que vous avez choisis | `/Library/Application Support/com.alhusamia.ebbly/rules.json` (lisible uniquement par root (le compte système), écrit uniquement par l’assistant) |
| Les nouvelles apps qui attendent votre décision (200 au plus) et, par jour, le nombre de connexions qu’une règle aurait bloquées | `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json` (votre propre dossier Caches) |

Vous pouvez tout supprimer à tout moment. [README.fr.md](README.fr.md#désinstallation) donne les
commandes. Supprimer ces fichiers fait oublier à Ebbly son historique et ses réglages. Si vous
supprimez les journaux Debloat alors que des fonctions Debloat sont désactivées, Ebbly ne peut
plus rétablir les valeurs d’origine qu’il avait enregistrées, et utilise à la place les valeurs par
défaut de macOS. Appuyez d’abord sur **Tout réactiver**.

### Ce qu’Ebbly lit

Ebbly lit ces éléments sur votre Mac pour faire son travail. Il n’en envoie aucun nulle part.

- **Les noms et les tailles des fichiers et des dossiers**, sur tout le disque une fois l’accès
  complet au disque accordé. Il ne lit pas le contenu de vos documents, photos, e-mails ou
  messages. Il mesure l’espace qu’ils occupent. L’analyse antimalware, Réduire l’index de Mail et Confidentialité, plus bas, font exception.
- **Les dates des fichiers dans les caches des apps** (`~/Library/Caches` et, avec l’accès complet
  au disque, le dossier des caches du conteneur de chaque app,
  `~/Library/Containers/<app>/Data/Library/Caches`) : quand chacun a été créé, modifié ou lu pour la
  première fois, et **quand chaque app a été ouverte pour la dernière fois**, comme Spotlight
  l’enregistre, pour savoir quels caches rien n’utilise. Il n’ouvre pas les fichiers.
- **L’estimation propre à Homebrew**, si Homebrew est installé : Ebbly lance `brew cleanup -n`,
  qui ne change rien, avec la mise à jour automatique et les statistiques de Homebrew désactivées,
  et seulement quand Homebrew a déjà sa liste de paquets, pour qu’il n’aille pas en ligne.
- **Les listes propres à Docker**, si Docker est déjà lancé sur ce Mac : les noms, tailles, dates et
  étiquettes de projet de ses volumes, et si un conteneur les utilise. Ebbly les demande avec l’outil
  `docker`, uniquement par un socket de ce Mac, jamais à un Docker sur un autre ordinateur. Il ne
  lance jamais Docker et n’ouvre pas les volumes.
- **Quelques fichiers système :** le fichier d’éligibilité à Apple Intelligence, la base de données
  d’abonnements aux ressources de macOS, la liste des profils de configuration installés, et la
  base de données du compte Apple (en lecture seule, pour savoir si la synchronisation iCloud de
  Siri est activée).
- **Les noms des comptes utilisateur de ce Mac**, pour indiquer quel compte garde Apple
  Intelligence activé.
- **L’état de macOS :** sa version et son numéro de build, l’état de la protection de l’intégrité
  du système, l’inscription ou non du Mac à la gestion des appareils, les noms des processus en
  cours (pour vérifier qu’un interrupteur Debloat a pris effet), et quelques lignes du journal
  système qui consignent les décisions d’analyse de macOS (pour vérifier que l’interrupteur
  d’analyse a fonctionné).
- **Votre photothèque, uniquement sur la page Photos et seulement après avoir cliqué sur Autoriser.** Ebbly lit
  la date et la taille de chaque élément, s’il est en favori ou modifié, et un petit aperçu, et compare les aperçus
  sur votre Mac (avec Vision, d’Apple) pour trouver des photos semblables. Les aperçus et les empreintes qui en
  sont tirées restent dans le dossier d’Ebbly dans votre Bibliothèque, sur ce Mac. Rien n’est envoyé
  nulle part et rien n’est téléchargé depuis iCloud.
- **Les fichiers image des dossiers que la page Photos parcourt, seulement si vous autorisez l’accès complet au disque.**
  Ebbly lit ces fichiers sur votre Mac pour trouver des copies et des photos semblables. Les miniatures et
  les empreintes qui en sont tirées restent dans le dossier d’Ebbly dans votre Bibliothèque, sur ce Mac.
  Rien n’est envoyé nulle part.
- **Les règles antimalware d’Apple et vos fichiers, uniquement pour l’analyse antimalware.** Elle lit les règles que le XProtect d’Apple garde sur votre Mac (`XProtect.yara` et `XPScripts.yr`, dans le paquet XProtect sous `/private/var/protected` ou `/Library/Apple`) et, quand vous appuyez sur **Analyser** ou **Tout analyser**, ou quand l’**Aperçu** analyse, le contenu des fichiers des endroits qu’elle vérifie : vos apps, Téléchargements, éléments en arrière-plan, `~/Library/Application Support` et, avec **Tout analyser**, votre dossier personnel et `/Users/Shared`. Elle les lit et ne les exécute jamais. La comparaison se fait dans un processus séparé d’Ebbly, sur ce Mac. Elle garde le dernier résultat (pour chaque correspondance : le chemin, la famille de malware et la règle, l’endroit où elle a été trouvée, la taille et la date ; et le nombre de fichiers vérifiés, la version des règles d’Apple et le moment de l’analyse) dans son propre dossier, `~/Library/Caches/com.alhusamia.ebbly.malwarescan/`, avec une copie temporaire des règles pendant une analyse. Elle n’utilise pas le réseau et n’envoie rien nulle part.
- **Les nouveaux fichiers, uniquement pour la Protection en temps réel.** Elle est désactivée tant que vous ne l’activez pas. Quand elle est activée et qu’Ebbly est ouvert (y compris dans la barre des menus), macOS signale à Ebbly qu’un fichier est créé ou modifié dans `~/Downloads`, `~/Desktop`, `/Applications` et `~/Applications`. Ebbly ne garde les noms qu’en mémoire, attend que le fichier cesse de changer, puis le lit et le compare aux règles d’Apple, comme l’analyse antimalware. Il lit les fichiers sans jamais les exécuter, et ne fait rien quand rien de nouveau n’arrive ou quand Ebbly est quitté. Une correspondance est conservée dans `live.json`, dans le dossier de l’analyse antimalware (chemin, famille, règle, taille et date), avec le nombre de fichiers analysés dans la journée. Elle n’utilise pas le réseau et n’envoie rien nulle part.
- **L’index de Mail, seulement quand vous lancez Réduire l’index de Mail sur la page Maintenance.** Il réécrit l’index de Mail sur ce Mac (`Envelope Index`, dans `~/Library/Mail`) pour le rendre plus petit, n’en lit rien, n’envoie rien et garde une copie à côté jusqu’à la fin.
- **Vos sauvegardes d’iPhone et d’iPad, les pièces jointes téléchargées par Mail et les mises à jour d’appareils, uniquement pour Données système.** Il liste les dossiers de sauvegarde de `~/Library/Application Support/MobileSync/Backup` et lit, dans l’`Info.plist` de chacune, le nom de l’appareil, son modèle et la date de la dernière sauvegarde, pour les afficher sur la ligne, et l’identifiant de l’appareil, gardé en mémoire seulement pour distinguer deux appareils, et rien d’autre. Il liste les fichiers du dossier `Mail Downloads` de Mail et les fichiers `.ipsw` de `~/Library/iTunes`, par nom et taille seulement. Rien n’est ouvert ni envoyé ; une sauvegarde, une pièce jointe ou une mise à jour n’est placée dans la Corbeille que lorsque vous appuyez sur **Libérer**.
- **Le fond d’écran que vous utilisez, uniquement pour Données système.** Il lit les réglages de fond d’écran de macOS dans `~/Library/Application Support/com.apple.wallpaper` et regarde lesquelles des vidéos enregistrées là sont ouvertes, pour garder celles en cours d’utilisation. Il liste les vidéos par nom, image, taille et date, et prend les noms et les images dans des fichiers que macOS garde déjà dans ce dossier. Rien n’est téléchargé ni envoyé ; celles que vous choisissez ne sont placées dans la Corbeille que lorsque vous appuyez sur **Libérer**.
- **Ce que laissent les outils d’IA, uniquement pour Données système.** Il mesure les dossiers exacts que conservent des outils comme Claude Code, OpenCode, Windsurf et Open Design, par taille et date seulement, et lit où mènent les liens de `~/.local/bin`, pour garder la version utilisée. Il n’ouvre jamais une conversation, un identifiant, un réglage ou une base de données. Rien n’est envoyé.
- **La taille de votre Corbeille, seulement après un Libérer.** Quand la page Terminé, après un Libérer, montre ce qu’il reste à faire, et quand Requiert votre attention indique ce qu’une page a mis à la Corbeille, Ebbly lit la taille de `~/.Trash` (les relevés du dossier lui-même, pas le contenu de vos fichiers) et l’espace libre du disque. Cela demande l’accès complet au disque ; sans lui, la Corbeille n’apparaît pas. Rien n’est conservé ni envoyé, et Ebbly ne vide la Corbeille que si vous appuyez sur **Libérer** sur sa ligne et confirmez.
- **L’historique et les cookies de vos navigateurs, les bases de données des autorisations et les noms des réseaux Wi-Fi enregistrés, seulement pour Confidentialité.** Elle compte les pages, les sites et les téléchargements dans les bases d’historique et de cookies de Safari, Chrome, Edge, Brave, Arc, Vivaldi et Opera, et lit la taille du fichier de cookies de Safari, sur ce Mac uniquement, en les ouvrant en lecture seule et sans rien conserver. Elle lit quelles apps peuvent utiliser la caméra, le micro, l’enregistrement de l’écran, l’accès complet au disque et des autorisations semblables dans les bases d’autorisations de macOS (`TCC.db`, dans votre Bibliothèque et dans `/Library`), et les noms des réseaux Wi-Fi que votre Mac mémorise, avec `networksetup`. Les deux listes sont en lecture seule : Ebbly ne modifie jamais une autorisation et n’oublie aucun réseau. Rien n’est envoyé nulle part. **Effacer** met les fichiers propres du navigateur à la corbeille seulement quand vous appuyez dessus et confirmez, et seulement quand ce navigateur est fermé. Les mots de passe, les favoris, les extensions et les réglages ne sont jamais touchés.
- **Ce que les apps et les navigateurs ajoutent à votre Mac, seulement pour Extensions.** Elle interroge le registre des extensions de macOS (`pluginkit -mAv`) pour savoir quelles extensions d’apps sont installées et ne garde que celles de tiers (ni celles d’Apple, ni celles sous `/System`, ni celles d’Ebbly). Elle lit les dossiers d’extensions de Chrome, Edge, Brave, Arc, Vivaldi et Opera (le nom de chaque extension dans son `manifest.json` et `_locales`, les noms des profils dans `Local State` et la taille des dossiers) et les dossiers de plug-ins dans `~/Library` et `/Library` (QuickLook, Spotlight, PreferencePanes, Internet Plug-Ins, Screen Savers, Input Methods et plug-ins audio), avec le nom de chaque paquet et celui de son signataire. Les paquets d’Apple sont masqués. Tout reste sur ce Mac et rien n’est envoyé nulle part. Ebbly modifie deux choses, et seulement quand vous appuyez sur un bouton : le réglage activé ou désactivé d’une extension d’app (`pluginkit -e use` ou `-e ignore`, le même réglage que Réglages Système > Général > Éléments de connexion et extensions) et il met à la corbeille vos propres plug-ins de `~/Library`. Il ne retire jamais les extensions d’un navigateur (c’est le navigateur qui le fait), ne modifie jamais les plug-ins partagés de `/Library` (il les montre dans le Finder) et ne touche jamais aux extensions du noyau ou du système.
- **Comment va votre Mac, uniquement pour Santé.** Elle lit, sur ce Mac seulement : la charge de chaque cœur du processeur (`host_processor_info`), les programmes qui sollicitent le processeur (`ps -Aeo pcpu=,comm=`, regroupés sous l’app, l’extension ou le service auquel ils appartiennent et nommés comme cette app se nomme elle-même), l’utilisation et la pression de la mémoire (`host_statistics64`, `kern.memorystatus_vm_pressure_level`), le swap (`vm.swapusage`), la charge, le nombre de cycles et la température de la batterie (les sources d’alimentation de macOS et l’entrée de la batterie dans le registre du système), l’état et la capacité maximale de la batterie tels que macOS les indique (`system_profiler SPPowerDataType`, au plus une fois toutes les 10 minutes), le niveau de chaleur indiqué par macOS (`ProcessInfo.thermalState`) et le moment du dernier démarrage du Mac (`kern.boottime`). Lorsque la page Santé ou le panneau de la barre des menus est ouvert, elle lit les apps les plus actives toutes les 3 secondes et, une fois par seconde pour les graphiques en direct, le processeur, la mémoire, la charge de la partie graphique, la température de la puce et de la batterie, le nombre d’octets échangés par le réseau et les disques (seulement les totaux, jamais leur contenu ni leur destination) et l’énergie que consomme le Mac. Elle mesure le processeur et les apps les plus actives une fois par minute lorsque la fenêtre d’Ebbly est ouverte (toutes les 10 minutes lorsqu’une autre app est au premier plan) et une fois au démarrage d’Ebbly. La vérification de l’Accueil fait une lecture légère : pression sur la mémoire, batterie, chaleur et dernier démarrage du Mac, sans échantillon du processeur ni `ps`. Tant que l’icône est dans la barre des menus, elle fait aussi la lecture des graphiques toutes les 5 secondes lorsque le panneau est fermé, pour qu’ils aient déjà une courbe quand vous l’ouvrez : sans `ps` ni `system_profiler`, et pas lorsque l’écran est éteint. La dernière minute des graphiques reste seulement en mémoire. Pour l’arrêter, désactivez **Santé** dans Réglages > Modules. Elle ne lit davantage en arrière-plan que si vous activez **Quand votre Mac requiert votre attention** dans Réglages > Notifications. Dans ce cas, tant qu’Ebbly est ouvert, y compris dans la barre des menus, elle lit la charge du processeur, la pression sur la mémoire, la charge de la batterie, si le Mac est branché et la chaleur une fois par minute, et de nouveau quand macOS signale un changement, sans `ps` ni `system_profiler`. L’autre exception est aussi votre choix : avec **Processeur** ou **Mémoire** à côté de l’icône dans la barre des menus (Réglages > Général), elle lit ce seul chiffre, la charge du processeur toutes les 3 secondes ou l’utilisation de la mémoire toutes les 10 secondes, sans `ps` ni `system_profiler`, et pas lorsque les écrans ou le Mac sont en veille. **Espace libre** y lit l’espace libre du disque une fois par minute. Elle ne modifie rien et n’envoie rien nulle part. Sur le disque, elle garde seulement la date de la dernière alerte de chaque type, avec les réglages d’Ebbly.
- **Les connexions de vos apps, uniquement pour l’activité réseau.** L’activité réseau lance `nettop`, un outil inclus dans macOS, qui liste les connexions ouvertes de chaque app. Ebbly lit le nom de chaque app, l’adresse et le port auxquels elle est connectée, si elle utilise TCP ou UDP, et la quantité de données qu’elle a envoyées et reçues, et trouve à qui appartient chaque adresse grâce à une liste intégrée à l’app (d’iptoasn.com, Public Domain Dedication and License v1.0, datée du 28 octobre 2026). Ebbly ne télécharge jamais cette liste et ne cherche aucune adresse en ligne. **Maintenant** lit une fois chaque fois que la page est affichée et n’écrit rien sur le disque. Si vous activez **Enregistrer l’activité réseau** (désactivé par défaut), Ebbly conserve un historique des 7 derniers jours, 20 Mo au plus, dans `~/Library/Caches/com.alhusamia.ebbly.networkactivity/`. Désactiver l’enregistrement, ou désactiver le module, le supprime. Seule l’app Ebbly enregistre, et seulement tant qu’elle est ouverte. L’activité réseau ne bloque pas de connexion elle-même (le blocage est l’affaire du Coupe-feu, depuis un bouton sur une ligne), ne lit pas ce que les apps envoient et n’envoie rien nulle part. Une connexion de moins de deux secondes environ peut ne pas apparaître.
- **Les ports ouverts de vos programmes, uniquement pour l’activité réseau.** Au démarrage d’Ebbly, à l’ouverture de la page, quand vous actualisez et après un Quitter, Ebbly demande à macOS quels programmes de votre compte utilisateur attendent des connexions : le nom et l’emplacement de chacun sur le disque, son numéro de processus et son heure de démarrage, ses numéros de port et ses adresses, et le dossier où il travaille, dont le nom aide à distinguer deux copies d’un même programme. Dans le fichier de chaque programme, il lit qui l’a signé. Il ne lit rien de ce qu’ils envoient ou reçoivent, garde la liste uniquement en mémoire et n’envoie rien nulle part. Les programmes des autres utilisateurs ne sont pas lus.
- **Les adresses que vous bloquez, uniquement pour le Coupe-feu.** Il conserve la liste que vous construisez avec **Ajouter une adresse…** et avec **Bloquer** sur les lignes de l’activité réseau (voir le tableau ci-dessus), et demande au filtre de paquets de macOS, avec `pfctl`, ce qu’il fait en ce moment. Il ne lit ni le trafic ni les noms de sites. La liste reste sur ce Mac, lisible uniquement par root (le compte du système), et rien n’est envoyé nulle part. Supprimer une entrée, ou supprimer le fichier, la retire de la liste. Les règles de blocage elles-mêmes vivent dans la mémoire de macOS et disparaissent au prochain redémarrage.
- **Vos règles, uniquement pour le Coupe-feu.** Une règle dit, pour une app ou un programme, si ses connexions sont autorisées ou bloquées, au besoin pour une adresse, un port ou un dossier, et les règles sont réunies en profils. Elles restent sur ce Mac, dans le fichier du tableau ci-dessus, que seul l’assistant écrit. L’Activité réseau, qui voit déjà les connexions, les compare aux règles et garde dans votre dossier Caches les nouvelles apps qu’aucune règle ne décide encore et le nombre quotidien de connexions qu’une règle aurait bloquées ; une app quitte cette liste quand vous la décidez. **Exporter…** écrit `Ebbly rules <date>.json` dans Téléchargements, et **Importer…** lit un tel fichier. Rien ne quitte votre Mac. Tant que **Bloquer les apps** est désactivé, ou dans une version sans cet interrupteur, une règle de blocage ne bloque rien : l’Activité réseau l’affiche comme **Bloquerait**. Quand il est activé, macOS indique à l’extension réseau d’Ebbly, pour chaque nouvelle connexion, quelle app l’ouvre et vers quelle adresse et quel port, afin qu’elle puisse refuser ce que vos règles bloquent. L’extension ne regarde pas ce qu’une connexion transporte et note seulement quand elle a démarré et s’est arrêtée, et combien de connexions elle a vues et bloquées, dans le journal de ce Mac.

---

## Quand Ebbly utilise le réseau

Ebbly n’utilise le réseau que dans deux buts : les **mises à jour d’Ebbly lui-même** et, seulement si vous l’activez,
la **recherche de versions plus récentes de vos autres apps**. Il n’a ni analyse d’usage, ni connexion à un compte, ni aucune autre connexion.

### Quand il recherche des mises à jour

Ebbly utilise [Sparkle](https://sparkle-project.org) pour trouver et installer les mises à
jour. Il contacte le réseau dans ces cas :

- quand vous choisissez **Rechercher des mises à jour…** dans le menu Ebbly, ou **Vérifier
  maintenant** dans Réglages ;
- environ une fois par jour tant qu’Ebbly est ouvert, si la recherche automatique est activée.

La recherche automatique est désactivée tant que vous n’activez pas **Rechercher les mises à jour
automatiquement** dans Réglages, ou que vous ne répondez pas oui à la question que Sparkle pose une
seule fois, à partir du deuxième lancement. Jusque-là, Ebbly ne recherche rien de lui-même. Une
version que vous compilez depuis les sources n’a pas de clé de mise à jour et ne recherche jamais
rien.

Une recherche demande un seul fichier à GitHub :

```
https://github.com/alhusamia/ebbly-downloads/releases/latest/download/appcast.xml
```

Comme pour toute requête web, GitHub peut voir votre adresse IP. La requête contient aussi le nom
et la version d’Ebbly et la version de Sparkle, dans l’en-tête `User-Agent` habituel. Ebbly
n’envoie ni profil système, ni information sur le matériel, ni identifiant d’aucune sorte. Le
profil système facultatif de Sparkle n’est pas activé. Le traitement de cette requête par GitHub
est couvert par la
[Déclaration de confidentialité de GitHub](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement).

Si vous acceptez une mise à jour, Sparkle la télécharge depuis GitHub Releases. Chaque mise à jour
est signée. Sparkle vérifie la signature avec la clé publique contenue dans Ebbly avant
d’installer quoi que ce soit.

### Mises à jour de vos autres apps

La page **Mises à jour** cherche des versions plus récentes des apps de votre Mac. Elle est **désactivée par défaut**. Tant que
**Rechercher des mises à jour** est désactivé, Ebbly ne contacte aucune des adresses ci-dessous et n’envoie rien. La désactiver
supprime aussi les résultats et les téléchargements conservés.

Quand elle est activée, une vérification n’interroge chaque app que sur la source qu’elle utilise :

- **Apps qui se mettent à jour avec Sparkle :** l’adresse du flux de l’app elle-même et, seulement si vous appuyez sur **Mettre à
  jour**, l’adresse de téléchargement de l’app elle-même.
- **Apps de l’App Store :** `https://itunes.apple.com/lookup`. La requête ne contient que l’identifiant de l’app (bundle identifier)
  et la région de votre Mac (son code de pays).
- **Apps créées avec Electron :** l’adresse de mise à jour de l’app elle-même, lue dans l’app (souvent une page sur `github.com`).
- **Homebrew :** Ebbly exécute `brew` sur votre Mac, avec la mise à jour automatique et l’analyse d’usage de Homebrew
  désactivées. `brew` lit l’index de Homebrew par sa propre connexion ; Ebbly n’envoie rien lui-même.

Une vérification a lieu quand vous appuyez sur **Actualiser** ou **Activer**, et quand la Vue d’ensemble analyse et que la dernière
vérification date de plus de dix minutes. Chaque requête utilise uniquement HTTPS (elle suit les redirections vers d’autres serveurs HTTPS, par exemple les serveurs de fichiers de GitHub et des réseaux de diffusion de contenu ; une redirection vers autre chose est refusée), ne
porte aucun cookie, est abandonnée après 15 secondes sans réponse, et quatre au plus tournent en même temps. L’en-tête `User-Agent` indique `Ebbly/`
et la version. Comme pour toute requête web, chacun de ces serveurs peut voir votre adresse IP. Ebbly n’envoie ni la liste de
vos apps, ni profil système, ni identifiant d’aucune sorte : chaque serveur n’est interrogé que sur sa propre app.

Ebbly n’installe qu’une mise à jour dont la signature du développeur est vérifiée, et garde l’ancienne version dans la Corbeille.

### Ce qui ne relève pas d’Ebbly

Si vous réactivez Apple Intelligence, macOS (et non Ebbly) peut télécharger ses modèles. Quand
vous ouvrez une app téléchargée, macOS peut la faire vérifier par Apple. Ce sont des connexions
propres à macOS.

---

## Ce qu’Ebbly ne fait jamais

- Il n’envoie jamais nulle part votre liste de fichiers, vos chiffres de disque, vos réglages,
  votre historique de nettoyage ou les noms de vos comptes.
- Il ne lit jamais le contenu de vos documents, photos, e-mails ou messages. La page Photos est une exception, et seulement si vous l’autorisez : voir plus haut. L’analyse antimalware en est une autre : elle lit les fichiers des endroits qu’elle vérifie, pour les comparer aux règles d’Apple, et ne garde rien de leur contenu. Réduire l’index de Mail est la troisième : elle réécrit l’index de Mail sur ce Mac pour le rendre plus petit, n’en lit rien, n’envoie rien et garde une copie jusqu’à la fin. Confidentialité est la quatrième : elle compte ce que vos navigateurs conservent, comme décrit plus haut, et n’envoie rien.
- Il ne vous demande jamais de créer un compte ni de vous connecter.
- Il ne signale jamais de plantages ni d’usage, ni au développeur ni à personne d’autre.

### À propos des autorisations et de l’assistant

Ebbly demande quelques approbations, chacune dans la fenêtre propre à macOS ou dans Réglages
Système, si bien qu’il ne voit jamais votre mot de passe :

- **Accès complet au disque**, pour mesurer tout le disque et lire l’état d’Apple Intelligence.
- **Un assistant privilégié**, un démon de lancement (`com.alhusamia.ebbly.helper`) qui effectue les
  quelques tâches qui demandent un administrateur. Il n’accepte que les clients signés par la même
  équipe de développement qu’Ebbly et n’exécute que les opérations intégrées à son code.
- **Un profil de configuration**, seulement si vous désactivez une règle Debloat.
- **Photos**, seulement si vous cliquez sur Autoriser dans la page Photos, pour trouver des photos semblables et de grosses vidéos et placer celles que vous choisissez dans Supprimées récemment.
- **Notifications**, pour vous dire quand quelque chose est terminé ou a besoin de vous.

[SECURITY.fr.md](SECURITY.fr.md) liste ce que l’assistant et le profil peuvent faire.

---

## Enfants

Ebbly est un utilitaire pour macOS et ne s’adresse pas aux enfants. Il ne collecte aucune
information personnelle, auprès de personne, quel que soit l’âge.

## Modifications de cette politique

Si le comportement d’Ebbly change, ce document change avec lui, et la date en haut aussi.
L’historique de ce fichier est public dans ce dépôt : vous pouvez voir exactement ce qui a changé
et quand.

## Contact

Questions sur la confidentialité, ou sur tout point de ce document :

[GitHub Issues](https://github.com/alhusamia/ebbly-downloads/issues)
