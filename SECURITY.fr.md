[English](SECURITY.md) · [Português](SECURITY.pt-BR.md) · [Español](SECURITY.es.md) · **Français** · [Deutsch](SECURITY.de.md) · [العربية](SECURITY.ar.md)

# Politique de sécurité

Ebbly est un utilitaire gratuit pour macOS. Il s’exécute avec votre compte
utilisateur habituel. Pour les quelques tâches qui demandent un administrateur, il utilise un
assistant privilégié que vous approuvez une fois. Il ne collecte aucune donnée sur vous. Ce document
explique précisément ce qu’Ebbly touche sur votre Mac et comment signaler un problème.

## Signaler une vulnérabilité

Utilisez le signalement privé de vulnérabilités de GitHub :
[signaler une vulnérabilité](https://github.com/alhusamia/ebbly-downloads/security/advisories/new).
Joignez les détails et les étapes pour reproduire le
problème. Merci de ne pas ouvrir de ticket public pour un signalement de sécurité. Vous recevez un
accusé de réception sous quelques jours.

Ce qui compte comme vulnérabilité : tout ce qui permet à un autre programme de faire exécuter à l’assistant ce que vous
n’avez pas demandé, permet à Ebbly de supprimer ou de modifier ce qu’il ne devrait pas, ou
permet d’installer une mise à jour sans la signature de la version.

## Versions prises en charge

Les correctifs de sécurité ne sont publiés que dans la dernière version. Passez toujours à la
version la plus récente, depuis
[Releases](https://github.com/alhusamia/ebbly-downloads/releases/latest), avec **Rechercher des
mises à jour…**.

## Ce que fait Ebbly sur votre Mac

### Réseau

Ebbly établit des connexions réseau pour les mises à jour. Quand vous choisissez
**Rechercher des mises à jour…** (ou **Vérifier maintenant** dans Réglages) et, si vous avez activé
**Rechercher les mises à jour automatiquement**, environ une fois par jour tant qu’il est ouvert,
il lit le flux de mises à jour hébergé avec les versions sur GitHub (`appcast.xml`). Si vous
acceptez une mise à jour, il télécharge la nouvelle version depuis GitHub Releases. Rien n’est
envoyé à votre sujet, et le profil système facultatif de Sparkle n’est pas activé.

Le module Mises à jour est désactivé par défaut et ne contacte rien tant qu’il l’est. Une fois activé, il contacte l’adresse de mise à jour de chaque app installée (un flux Sparkle ou un fichier de mise à jour Electron), `itunes.apple.com` pour les apps de l’App Store (seulement l’identifiant de l’app et la région de votre Mac) et, par `brew`, Homebrew. HTTPS uniquement, sans cookies, sans la liste de vos apps. Il n’installe qu’une mise à jour Sparkle dont la signature du développeur, la signature du code et l’exigence de signature sont toutes vérifiées, comme le décrit la [Politique de confidentialité](PRIVACY.fr.md).

Il n’y a ni analyse d’usage, ni télémétrie, ni rapport de plantage. Les détails se trouvent dans la
[Politique de confidentialité](PRIVACY.fr.md).

### Où sont stockées vos données

Tout reste sur votre Mac. Les fichiers d’Ebbly se trouvent dans
`~/Library/Application Support/Ebbly/`, `~/Library/Logs/Ebbly/`, le fichier de préférences
`~/Library/Preferences/com.alhusamia.ebbly.app.plist` et, pour ce que l’assistant écrit,
`/Library/Application Support/Ebbly/`. La [Politique de confidentialité](PRIVACY.fr.md) liste
chaque fichier. Rien n’est envoyé nulle part.

### Ce qu’Ebbly supprime

| Quoi | Où | Effectué par |
|---|---|---|
| Caches des apps fermées | Le dossier de cache système de chaque utilisateur (`/var/folders/…/C`), sauf ceux d’Apple. Les dossiers `Cache`, `Code Cache`, `GPUCache`, `DawnCache`, `DawnGraphiteCache`, `DawnWebGPUCache`, `GrShaderCache`, `ShaderCache` et `CachedData` dans un profil Chromium ou Electron de `~/Library/Application Support`. | L’app, avec vos droits |
| Rapports de diagnostic et de plantage de plus de 7 jours | `/Library/Logs/DiagnosticReports` et `~/Library/Logs/DiagnosticReports`. Un fichier que vous n’avez pas le droit de supprimer est ignoré. | L’app, avec vos droits |
| Ressources système inutilisées, modèles Apple Intelligence libérés, fichiers que les apps ont marqués comme purgeables | Le service de purge propre à macOS (CacheDelete). Ebbly le sollicite dans un processus enfant de courte durée, si bien qu’une défaillance à ce niveau ne peut pas faire tomber l’app. | macOS |
| Copies locales de fichiers du cloud | Un dossier cloud à la fois (`~/Library/CloudStorage/…` ou iCloud Drive). Seulement les fichiers déjà envoyés et sans conflit. Les fichiers restent dans le cloud. | L’app, avec vos droits |
| Historique des versions des documents | `/System/Volumes/Data/.DocumentRevisions-V100` | L’assistant |
| Versions antérieures des documents que vous choisissez | Par le service de versions de macOS, un document à la fois, uniquement dans votre dossier personnel et jamais dans iCloud Drive. Revérifié juste avant : même fichier, mêmes versions. Le document lui-même reste. Irréversible. | L’app, avec vos droits |
| Fichiers restants de mise à jour de macOS | `/System/Volumes/Data/macOS Install Data`, seulement s’il est plus ancien que le système installé. Le dossier `Locked Files` reste en place. | L’assistant |
| Téléchargements inachevés de fonds d’écran et d’économiseurs d’écran | Fichiers `CFNetworkDownload_*.tmp` directement dans `/private/var/folders/*/*/T/com.apple.idleassetsd`, inchangés depuis 3 jours. Fichiers ordinaires seulement : les liens et les sous-dossiers sont refusés. | L’assistant |
| Copies d’une app que macOS a faites en la vérifiant | `/var/folders/…/X/<app>.code_sign_clone`, seulement quand elle occupe de l’espace à elle (celui d’une version précédente), app fermée et rien ne s’exécutant depuis elle. | L’app, avec vos droits |
| Le journal système | `/private/var/db/diagnostics` et `/private/var/db/uuidtext`, avec `log erase --all` et `log erase --uuidtext` d’Apple. | L’assistant |
| Les symboles des rapports de plantage | Tout ce qui est dans `/System/Library/Caches/com.apple.coresymbolicationd`, le dossier reste ; puis `coresymbolicationd` est arrêté pour que l’espace revienne. macOS reconstruit le cache. | L’assistant |
| La Corbeille | Tout ce qui est dans `~/.Trash`. Un élément verrouillé ou appartenant à un autre compte reste. | L’app, avec vos droits |
| Instantanés locaux de Time Machine | `tmutil deletelocalsnapshots <date>`, une date à la fois : tous sauf le plus récent et le plus récent issu d’une sauvegarde. Jamais pendant une sauvegarde. | L’app, avec vos droits |
| Sauvegardes sur un disque de sauvegarde Time Machine | `tmutil delete`, celles que vous choisissez, jamais la plus récente, sur un disque connecté utilisé par Time Machine. Jamais pendant une sauvegarde. | L’assistant |
| Volumes Docker qu’aucun conteneur n’utilise | `docker volume rm <nom>`, ceux que vous choisissez, un à la fois, seulement dans un Docker déjà lancé sur ce Mac. Vérifiés de nouveau juste avant : même nom, même date de création, toujours inutilisés. Jamais `prune`, jamais forcé. Irréversible. | Docker |

Ce que cette section énumère est supprimé définitivement. Certaines pages placent plutôt dans la Corbeille ce que vous choisissez, d’où vous pouvez le remettre : Fichiers volumineux et anciens, Fichiers en double, Photos (les images de vos dossiers ; les photos et vidéos de la photothèque vont dans Supprimées récemment, dans Photos), Désinstallateur, Mises à jour (l’ancienne version d’une app), Analyse antimalware et, dans Données système, les modèles d’IA, le SDK Android, les sauvegardes d’iPhone et d’iPad, les pièces jointes de Mail, les mises à jour d’iPhone et d’iPad, les anciennes vidéos de fond d’écran et les navigateurs de test sous À vous de choisir, dans Outils d’IA. Les caches, les ressources système et les fichiers purgeables sont
recréés ou retéléchargés au besoin, et les copies cloud sont retéléchargées quand vous ouvrez le
fichier. Les rapports, l’historique des versions, les restes de mises à jour, le journal système, les éléments
de la Corbeille, les instantanés et les sauvegardes Time Machine ne reviennent pas.
Chacune de ces actions demande d’abord confirmation, sauf le bouton **Libérer** des caches d’une
seule app.

### Ce qu’Ebbly modifie (Debloat)

Chaque modification est d’abord inscrite dans un journal, de sorte qu’elle peut être annulée avec
**Tout réactiver** ou en réactivant la fonction.

| Interrupteur | Ce qui change | Effectué par |
|---|---|---|
| Publicités personnalisées | `com.apple.AdLib`, clé `allowApplePersonalizedAdvertising` | L’app, avec vos droits |
| Améliorer Siri et Dictée | `com.apple.assistant.support`, clé `Siri Data Sharing Opt-In Status` | L’app, avec vos droits |
| Fenêtre de rapport de plantage | Une surcharge launchd pour `com.apple.DiagnosticsReporter` et `com.apple.ReportGPURestart` | L’app, avec vos droits |
| Partager l’analyse avec Apple (versions finales de macOS) | `/Library/Application Support/CrashReporter/DiagnosticMessagesHistory.plist`, clés `AutoSubmit` et `ThirdPartyDataSubmit` | L’assistant |
| Siri AI, Intelligence visuelle | Surcharges d’indicateurs de fonctionnalité dans `/Library/Preferences/FeatureFlags/Domain/` | L’assistant |
| Suivi des blocages (tailspin) | `tailspin disable`, et `tailspin enable` pour l’annuler | L’assistant |
| Les règles (six ; sept sur macOS 26 et sur une version bêta de macOS) | Un profil de configuration, `com.alhusamia.ebbly.policies` (voir ci-dessous) | Vous l’approuvez dans Réglages Système |

Ces modifications restent en place si vous supprimez l’app sans les avoir réactivées.

### Apple Intelligence

L’interrupteur **Apple Intelligence** modifie la clé `Session Language` de
`com.apple.assistant.backedup`, qui correspond à la langue de Siri. Une fois désactivé, Siri reçoit
une langue différente de celle du système, et votre voix de Siri (`Output Voice`) reste inchangée.
Ebbly enregistre les deux dans
`~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` et les rétablit quand
vous réactivez Apple Intelligence, ou si la modification ne prend pas effet. Si macOS garde les
modèles après la désactivation, Ebbly peut régler la langue sur celle du système, puis revenir à
la précédente, ce qui prend environ une minute, pour que macOS les libère. Avec la synchronisation
iCloud de Siri activée, ces modifications atteignent aussi vos autres appareils utilisant le même
compte Apple. Ebbly ne peut pas désactiver cette synchronisation. Il vous indique où le faire.

### Autorisations

macOS gère chaque demande : Ebbly ne voit donc jamais votre mot de passe.

| Autorisation | Où | À quoi Ebbly l’utilise |
|---|---|---|
| Accès complet au disque | Réglages Système > Confidentialité et sécurité | Mesurer les dossiers que macOS protège et lire l’état d’Apple Intelligence, et lire les fichiers que l’analyse antimalware vérifie, et réduire l’index de Mail, et lire l’historique et les cookies des navigateurs et les bases de données des autorisations, et lister les sauvegardes d’iPhone et d’iPad et les pièces jointes de Mail |
| Assistant d'Ebbly | Réglages Système > Général > Ouverture et extensions | Les opérations ci-dessous |
| Profil de configuration | Réglages Système > Général > Gestion de l’appareil | Seulement quand vous désactivez une règle Debloat |
| Notifications | macOS le demande | Vous dire que quelque chose est terminé |

### Analyse antimalware

L’analyse antimalware lit les règles XProtect d’Apple, dans `/private/var/protected/xprotect/XProtect.bundle` ou dans `/Library/Apple/System/Library/CoreServices/XProtect.bundle`, et ne les modifie jamais. Avec libyara (BSD à 3 clauses, voir le [NOTICE](NOTICE)), elle les compare aux fichiers des endroits qu’elle vérifie, dans un processus séparé, `MacSpaceCli yara-scan` : l’app lui envoie les fichiers de règles et une liste de fichiers, et il répond par les correspondances. Les fichiers sont une entrée non fiable : un plantage ou un délai dépassé ne met donc fin qu’à ce processus et compte comme une analyse échouée, jamais comme « aucune correspondance ». Le processus ouvre chaque fichier sans suivre les liens (`O_NOFOLLOW`), ne lit que des fichiers ordinaires, ignore ceux de plus de 100 Mo et ceux qui ne sont pas sur ce Mac, et n’exécute, n’ouvre dans une app ni ne modifie jamais un fichier. Ni le processus ni le module n’établissent de connexion réseau. Pendant une analyse, l’app garde une copie des fichiers de règles dans `~/Library/Caches/com.alhusamia.ebbly.malwarescan/rules/`, supprimée ensuite, pour qu’une analyse ne mélange jamais deux versions des règles. Tout s’exécute avec votre compte utilisateur, pas avec l’assistant. **Placer dans la Corbeille** place une correspondance dans la Corbeille, comme vous, seulement après votre confirmation et après avoir revérifié le fichier : une app est déplacée entière une fois quittée (jamais de force), et un élément en arrière-plan (un de vos agents en arrière-plan) est d’abord désactivé. Ce que seul root peut déplacer est signalé et laissé tranquille.

La **Protection en temps réel** est désactivée par défaut. Quand elle est activée, qu’Ebbly est ouvert (y compris dans la barre des menus) et que l’accès complet au disque est accordé, le module ouvre un `FSEventStream` (une API publique de macOS, événements au niveau des fichiers) sur `~/Downloads`, `~/Desktop`, `/Applications` et `~/Applications`. Rien ne consulte les dossiers à intervalles réguliers, et elle ne tourne pas quand Ebbly est quitté. Un fichier nouveau ou modifié est mis en file par son seul nom, puis analysé quand sa taille et sa date sont restées les mêmes pendant 5 secondes (les téléchargements partiels attendent d’être renommés, et sont abandonnés après une heure sans changement) ; dans une app, seuls les fichiers exécutables sont analysés, et un dossier déplacé là est parcouru, sauf les dossiers nommés `.git`, `node_modules`, `.build`, `DerivedData`, `Pods` et `.venv`, que seule une analyse lit. La file part vers le même processus `MacSpaceCli yara-scan` toutes les 15 secondes, et seulement quand elle n’est pas vide, avec les mêmes limites, une copie des règles faite de la même façon et les mêmes règles sur les liens et les fichiers de substitution qu’une analyse. Une correspondance est listée avec **Placer dans la Corbeille** et une notification, et n’est jamais déplacée automatiquement. Ebbly ne peut pas empêcher l’ouverture d’un fichier : cela demande une extension de sécurité des terminaux qu’Ebbly n’a pas, et le XProtect de macOS le fait déjà à la première ouverture d’un fichier téléchargé. Si l’app et le module cessent de la planifier pendant 30 minutes (le module est désactivé), l’observateur s’arrête au prochain événement de fichier qui suit. Elle ne fait aucune connexion réseau.

### Activité réseau

L’activité réseau lance `/usr/bin/nettop`, un outil inclus dans macOS, avec votre compte utilisateur et des arguments fixes (`-n -x -J state,bytes_in,bytes_out`, avec `-L 1` pour une lecture et `-L 0 -s 2` pendant l’enregistrement), et lit le texte qu’il écrit. Elle n’exige aucune autorisation et n’utilise pas l’assistant. Elle ne fait aucune connexion réseau et n’utilise aucune API réseau : le propriétaire d’une adresse vient de la liste intégrée à l’app (`IPOwners.bin`), jamais d’une recherche. Elle ne bloque et ne modifie jamais une connexion elle-même (le bouton Bloquer d’une ligne le demande au Coupe-feu) ; seul **Quitter**, dans Ports ouverts, met fin à des connexions, en quittant le programme qui les détient. L’historique est un ensemble de fichiers dans `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` (7 jours, 20 Mo au plus), écrits uniquement par l’app Ebbly. `MacSpaceCli` peut lire les connexions du moment, mais ne lance jamais d’enregistrement et ne supprime jamais l’historique. Désactiver l’enregistrement, ou le module, arrête le processus `nettop` et supprime l’historique, et quitter Ebbly met fin au processus.

**Ports ouverts** est lu avec votre compte utilisateur par l’interface des processus de macOS (`libproc`), sans l’assistant, et seulement pour les programmes de votre compte. **Quitter** n’agit qu’après votre confirmation. Une app est invitée à quitter de la façon normale, elle peut donc vous demander d’enregistrer ; tout autre programme reçoit le signal `SIGTERM`, jamais `SIGKILL`. Juste avant, Ebbly vérifie que le numéro de processus appartient toujours au même programme, par son heure de démarrage et son emplacement sur le disque. Il refuse les programmes d’Apple, les processus des autres utilisateurs, ceux d’Ebbly et tout programme qu’il ne peut pas identifier. Ensuite, il regarde de nouveau et signale si le programme tourne toujours ou a été relancé. `MacSpaceCli` peut lister les ports mais ne quitte rien.

### Coupe-feu

Le Coupe-feu bloque les adresses et plages que vous choisissez pour toutes les apps, par le filtre de paquets de macOS, avec l’assistant. L’assistant exécute `/sbin/pfctl` avec des arguments fixes, et seulement dans l’ancre `com.apple/ebbly` : il y charge ses règles (`block return out quick`, pour qu’une connexion sortante soit refusée aussitôt, et `block drop in quick` pour les nouvelles connexions entrantes, l’UDP et le ping, pour qu’ils soient jetés ; le refus lui-même parvient toujours à l’app), lit l’état du filtre et vide sa propre ancre. Les adresses arrivent de l’appelant sous forme de texte que l’assistant vérifie et écrit lui-même ; aucun texte de règle ne vient de l’appelant. Il active le filtre de paquets avec `pfctl -E`, qui compte combien de programmes l’ont demandé, garde le numéro que cet appel renvoie (un jeton) et ne rend que son propre jeton avec `pfctl -X`. Il n’exécute jamais `pfctl -d`, qui désactiverait le filtre pour tous les autres programmes qui l’utilisent, et ne touche jamais à `/etc/pf.conf` ni à une autre ancre. Il s’exécute en tant que root.

Ce que l’assistant refuse : tout ce qui n’est pas une adresse ou une plage IPv4 ou IPv6 ; une plage plus large que /16 (IPv4) ou /32 (IPv6) ; votre propre réseau (boucle locale, lien local, plages privées, la plage partagée 100.64.0.0/10, multidiffusion et adresses non spécifiées) ; et plus de 1 000 entrées. Le module refuse aussi les adresses de GitHub, d’où viennent les mises à jour d’Ebbly, et prévient avant de bloquer les adresses de propriétaires qui servent de nombreux sites (Amazon, Cloudflare, Google, Akamai, Fastly, Apple, Microsoft).

La liste est `/Library/Application Support/com.alhusamia.ebbly/firewall.json`, appartenant à root, lisible uniquement par root (mode 0600) et écrite uniquement par l’assistant, une modification à la fois. La liste garde aussi le jeton du filtre et l’heure du dernier démarrage du Mac ; un jeton d’un autre démarrage est ignoré. Une liste que l’assistant ne peut pas lire est mise de côté sous un autre nom et jamais remplacée en silence. Rien n’est envoyé nulle part. macOS oublie les règles à chaque redémarrage ; l’assistant démarre donc avec le Mac (`RunAtLoad`) et recharge la liste. L’app Ebbly est la seule partie qui modifie le blocage (elle le met en pause quand vous désactivez le module, la liste reste, et l’applique quand vous l’activez) ; `MacSpaceCli` ne le fait pas. L’assistant lui-même accepte ces opérations de tout client qui satisfait à son exigence de signature, si le compte est administrateur ; modifier la liste exige donc un compte administrateur.

Limites : le blocage vaut pour le trafic de ce Mac et ne dit rien des autres appareils. Si Ebbly est supprimé, les règles restent jusqu’au prochain redémarrage et la liste reste sur le disque ; retirez d’abord les blocages dans le Coupe-feu (voir le [README](README.fr.md#désinstallation)). Si l’app est forcée à quitter juste après que vous avez désactivé le module, à un moment où l’assistant n’a pas répondu, le blocage peut rester actif jusqu’à ce que vous activiez puis désactiviez de nouveau le module.

Les règles par app sont une deuxième partie du Coupe-feu. Tant que **Bloquer les apps** est désactivé, ou dans une version sans cet interrupteur, elles ne font qu’observer : une règle de blocage ne bloque aucune connexion, et l’Activité réseau marque comme **Bloquerait** les connexions qu’elle aurait bloquées. Quand vous activez **Bloquer les apps**, macOS vous demande d’autoriser l’extension réseau d’Ebbly, un filtre de contenu que macOS exécute en tant que root. Pour chaque nouvelle connexion, macOS lui indique quelle app l’ouvre et vers quelle adresse et quel port ; l’extension compare cela à vos règles et laisse passer la connexion ou la refuse. Elle ne regarde pas ce qu’une connexion transporte, n’y change rien et ne conserve aucune liste : ses entrées de journal indiquent seulement quand elle a démarré et s’est arrêtée, et combien de connexions elle a vues et bloquées. Elle laisse tout passer quand elle ne peut pas lire les règles et ne bloque jamais ce dont le Mac a lui-même besoin pour être en ligne. Si l’extension plante, macOS la relance, en général en quelques secondes ; d’ici là, les apps bloquées peuvent se connecter et, un court instant, d’autres apps peuvent ne pas y arriver. Activer le blocage, ou mettre Ebbly à jour pendant qu’il est activé, peut couper les connexions ouvertes. Supprimer Ebbly retire le filtre et l’extension ; macOS efface le fichier de l’extension au prochain redémarrage. Les règles, les profils et leurs réglages sont dans `/Library/Application Support/com.alhusamia.ebbly/rules.json`, propriété de root, mode 0600, dans un dossier que seul root peut écrire, et ne sont écrits que par l’assistant, de façon atomique et jamais à travers un lien ; un fichier que l’assistant ne peut pas lire est renommé (`rules.json.unreadable-<date>`) et jamais remplacé en silence. Trois opérations le servent : `rules.state` (lecture seule), `rules.change` (une modification à la fois) et `rules.import` (vérifie le fichier entrée par entrée, et un mauvais fichier ne change rien). Modifier ou importer des règles demande un compte administrateur. L’app lit les règles pour juger les connexions mais n’écrit pas le fichier. Les nouvelles apps (200 au plus) et les nombres quotidiens de connexions qu’une règle aurait bloquées sont dans `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json`, dans votre propre dossier Caches, sous un fichier de verrou ; une app quitte la liste quand une règle la décide. **Exporter…** écrit `Ebbly rules <date>.json` dans Téléchargements. Rien ne quitte votre Mac.

Ce que **Bloquer les apps** ne peut pas faire :

- **Ce n’est pas une protection contre les logiciels malveillants.** Un logiciel qui a les droits d’administrateur peut modifier les règles ou désactiver le filtre.
- **Il juge les nouvelles connexions sortantes.** Une règle ajoutée ou modifiée s’applique en deux secondes environ. Une connexion déjà ouverte continue jusqu’à sa fin, et les connexions que d’autres appareils ouvrent vers votre Mac ne sont pas jugées.
- **Il arrête l’app, pas ce que d’autres font pour elle.** Un téléchargement en arrière-plan que macOS effectue pour une app bloquée est bloqué aussi, mais une page que l’app ouvre dans votre navigateur est une connexion du navigateur.
- **Une app bloquée peut encore rechercher des noms.** Le service d’Apple prévu pour cela, et les quelques autres dont le Mac a besoin pour être en ligne (certificats, heure, Wi-Fi), ne sont jamais bloqués. Celui qui gère votre serveur DNS peut voir ces noms.
- **L’autre côté peut remarquer une tentative.** Une connexion bloquée peut s’ouvrir quelques millièmes de seconde avant d’être refusée. Lors de notre test sur un Mac très occupé (30 décembre 2026), un programme bloqué a essayé 2 293 fois et aucune donnée n’est passée, mais un serveur peut tout de même voir que votre adresse s’est connectée.
- **Les autres coupe-feu comptent aussi.** Si un autre est activé, une app ne se connecte que si les deux l’autorisent. Cela a été testé avec un autre coupe-feu activé. Pas encore testé : un VPN, un changement de réseau Wi-Fi, une longue suspension et macOS 26.

### Extensions

Extensions lit le registre des extensions de macOS avec `pluginkit -mAv`, les dossiers d’extensions des navigateurs de la famille Chrome et les dossiers de plug-ins de `~/Library` et `/Library`, en lecture seule. Elle n’a besoin d’aucune autorisation et n’utilise pas l’assistant : tout s’exécute sous votre compte, sans mot de passe. Elle modifie deux choses. La première est le réglage activé ou désactivé, par utilisateur, d’une extension d’app (`pluginkit -e use` ou `-e ignore`, le même réglage que Réglages Système ; l’activation utilise toujours `use`). La seconde est vos propres plug-ins de `~/Library`, qu’elle met à la corbeille en refusant tout ce qui n’est pas directement dans un dossier de plug-ins connu ou qui est un lien. Elle ne retire jamais les extensions d’un navigateur (c’est le navigateur qui le fait), ne modifie jamais les plug-ins partagés de `/Library` (elle les montre dans le Finder) et ne touche jamais aux extensions du noyau ou du système. Les paquets d’Apple sont masqués sur la page.

### Santé

Santé lit l’état du Mac avec des appels à macOS et deux outils fournis avec lui : `ps` (les programmes qui sollicitent le processeur) et `system_profiler SPPowerDataType` (l’état et la capacité maximale de la batterie, au plus une fois toutes les 10 minutes). Elle lit la mémoire, le swap, la charge du processeur, la batterie et le niveau de chaleur directement auprès de macOS, et ne lit ni fichiers, ni trafic réseau, ni données privées d’aucune app. Pour les graphiques en direct, elle lit aussi la charge de la partie graphique, l’énergie que consomme le Mac et les compteurs d’octets de macOS pour chaque connexion réseau et chaque disque : des totaux, jamais de contenu ni d’adresse. macOS n’a pas d’appel public pour la température de la puce : Ebbly cherche donc par leur nom les fonctions d’Apple (`IOHIDEventSystemClient`) ; sans elles, aucune température ne s’affiche. Elle n’a besoin d’aucune autorisation et n’utilise pas l’assistant : tout s’exécute sous votre compte. Lorsque la page Santé ou le panneau de la barre des menus est ouvert, elle lit les chiffres des graphiques en direct une fois par seconde et les apps les plus actives toutes les 3 secondes. Elle mesure le processeur et les apps les plus actives une fois par minute lorsque la fenêtre d’Ebbly est ouverte (toutes les 10 minutes lorsqu’une autre app est au premier plan) et une fois au démarrage d’Ebbly. La vérification de l’Accueil fait une lecture légère : pression sur la mémoire, batterie, chaleur et dernier démarrage du Mac, sans échantillon du processeur ni `ps`. Tant que l’icône est dans la barre des menus, elle fait aussi la lecture des graphiques toutes les 5 secondes lorsque le panneau est fermé, mais pas lorsque l’écran est éteint ; désactiver Santé dans Réglages > Modules l’arrête. Elle ne lit davantage en arrière-plan que pour les alertes et le chiffre de la barre des menus que vous activez (voir [PRIVACY.fr.md](PRIVACY.fr.md)). Elle ne modifie rien, ne garde rien sur le disque et n’envoie rien nulle part. Elle n’a pas de bouton Redémarrer ; après 14 jours, elle suggère de redémarrer depuis le menu Pomme.

### L’assistant privilégié

L’assistant est un démon de lancement, `com.alhusamia.ebbly.helper`, enregistré auprès de macOS depuis
l’app. launchd le démarre quand Ebbly lui demande quelque chose, et au démarrage du Mac, pour que le Coupe-feu recharge sa liste. Il s’exécute en tant que root,
et n’accepte une connexion que d’un programme qui satisfait à cette exigence de signature de code,
que macOS vérifie :

```
anchor apple generic and identifier "com.alhusamia.ebbly.app"
and certificate leaf[subject.OU] = "<the developer's team ID>"
```

Il refuse de démarrer sans exigence. Il n’exécute que des opérations nommées, intégrées à son code.
Un appelant ne peut pas lui envoyer de commandes. Quand l’app est remplacée par une mise à jour,
l’assistant s’en aperçoit et s’efface pour que le nouveau démarre.

| Opération | Ce qu’elle fait | Limites |
|---|---|---|
| `systemdata.measure` | Tailles de dossiers | Lecture seule. Seulement sous `/private/var`, `/private/tmp`, `/Library`, `/System/Library`, la racine du volume Data et `/opt`, jamais un dossier de départ. Des tailles, jamais des contenus. |
| `systemdata.versions.delete` | Supprime l’historique des versions des documents | Arrête d’abord `revisiond`, ou le met en pause si macOS refuse. Supprime le contenu du stockage, pas le dossier, puis redémarre `revisiond`. S’il ne peut pas l’arrêter, il ne supprime rien. |
| `systemdata.staged-update.delete` | Supprime les fichiers de mise à jour restants | Seulement si le dossier est plus ancien que le système installé. Conserve `Locked Files`. |
| `systemdata.wallpaper-downloads.delete` | Supprime les téléchargements inachevés de fonds d’écran et d’économiseurs d’écran | Ne reçoit aucun chemin : trouve lui-même `/private/var/folders/*/*/T/com.apple.idleassetsd`, sans suivre de lien. Ne supprime que les fichiers ordinaires nommés `CFNetworkDownload_*.tmp` directement dans le dossier, inchangés depuis 3 jours. |
| `systemdata.unified-log.erase` | Efface le journal système | Ne reçoit aucun argument. N’exécute que `/usr/bin/log erase --all` d’Apple, puis `log erase --uuidtext`. |
| `systemdata.symbolication-cache.delete` | Supprime les symboles des rapports de plantage | Ne reçoit aucun argument. Seulement `/System/Library/Caches/com.apple.coresymbolicationd`, ouvert sans suivre de lien ; supprime son contenu, jamais le dossier, puis arrête `coresymbolicationd` (`kill -TERM`, `-KILL` après 5 secondes). |
| `timemachine.backups.delete` | Supprime des sauvegardes d’un disque de sauvegarde Time Machine | Seulement sur un disque que Time Machine indique comme connecté, seulement des dates qu’il y trouve lui-même, jamais la sauvegarde la plus récente, jamais pendant une sauvegarde ni quand on ne le sait pas. Exécute `/usr/bin/tmutil delete`. |
| `debloat.status`, `.apply`, `.revert` | Lit, désactive et réactive des éléments Debloat | Seulement des identifiants de contrôle, issus du catalogue intégré. Rien d’autre. |
| `debloat.removeProfile` | Supprime un profil Ebbly | Seulement les identifiants `com.alhusamia.ebbly.policies` et `com.alhusamia.ebbly.policies.…`. Tout autre profil est refusé. |
| `siri.orphan-subscriptions.plan`, `.execute` | Trouve et supprime les abonnements Apple Intelligence de comptes qui n’existent plus | Sauvegarde d’abord la base de données dans `/Library/Application Support/Ebbly/backups/`, la modifie en une seule transaction, ne touche que les lignes qui ne correspondent à aucun compte local, et refuse si la liste des comptes semble erronée. La page Siri et Apple Intelligence la lance avec le bouton Libérer d’un compte supprimé, une fois que vous avez confirmé. |
| `startupitems.record` | Lit le registre des éléments en arrière-plan de macOS pour les Éléments de démarrage | Lecture seule. Exécute `/usr/bin/sfltool dumpbtm` (en root, aucun mot de passe ; en utilisateur, il en demande un à chaque fois) et ne renvoie que le bloc du compte qui l’a demandé. |
| `firewall.state` | Lit la liste du Coupe-feu et si le filtre de paquets l’applique | Lecture seule. Exécute `/sbin/pfctl` avec des arguments fixes pour lire l’état du filtre, ses règles dans `com.apple/ebbly` et la table de cette ancre. |
| `firewall.block`, `.unblock`, `.reapply`, `.pause` | Ajoute ou retire une adresse, recharge la liste enregistrée ou met le blocage en pause | L’app Ebbly est la seule partie qui modifie le blocage ; `MacSpaceCli` ne le fait pas. L’assistant accepte ces opérations de tout client qui satisfait à son exigence de signature, si le compte est administrateur. Voir la section Coupe-feu ci-dessus. |
| `rules.state` | Lit les règles, les profils et leurs réglages | Lecture seule. Voir la section Coupe-feu ci-dessus. |
| `rules.change`, `rules.import` | Modifie les règles une à une, ou les remplace par un fichier que vous avez exporté | N’écrit que `rules.json`. `rules.import` vérifie le fichier entrée par entrée et un mauvais fichier ne change rien. L’assistant accepte ces opérations de tout client qui satisfait son exigence de signature, si le compte est administrateur. |
| `maintenance.flushDNS` | Vide le cache DNS | Ne prend aucun argument (tout argument est refusé). Exécute seulement `/usr/bin/dscacheutil -flushcache`, puis `/usr/bin/killall -HUP mDNSResponder`. L’assistant ne l’accepte que si le compte est administrateur. |
| `maintenance.reindexSpotlight` | Reconstruit l’index de Spotlight | Ne prend aucun argument (tout argument est refusé). Exécute seulement `/usr/bin/mdutil -E /`. L’assistant ne l’accepte que si le compte est administrateur. |
| `removal.files.delete` | Supprime les fichiers d’Ebbly dans `/Library`, uniquement pour **Supprimer Ebbly** | Ne reçoit aucun chemin. Uniquement les fichiers portant les noms exacts qu’Ebbly leur donne, dans ses deux dossiers, appartenant à root, jamais à travers un lien ; tout le reste demeure. Refuse tant qu’une modification faite par Debloat en tant que root est en place, sauf si vous avez choisi de garder les modifications. L’assistant ne l’accepte que si le compte est administrateur. |
| `helper.ping` | Répond, pour que l’app sache que l’assistant est actif | Aucune |

L’outil en ligne de commande de l’app, `MacSpaceCli`, situé dans le paquet de l’app, est signé par la
même équipe, mais l’assistant d’une version publiée ne l’accepte pas : l’assistant ne dialogue qu’avec
l’app. L’outil n’exécute donc rien en root, et rien ne s’exécute en root sans les confirmations de
l’app. `MacSpaceCli helper` lit seulement si l’assistant est enregistré. Lancer des actions des modules
en ligne de commande, et un assistant qui accepte l’outil pour cela, n’existent que dans les versions de
développement.

### Le profil de configuration

Les règles de Debloat sont des réglages que seul un profil de configuration peut imposer. Ebbly
construit un seul profil, `com.alhusamia.ebbly.policies` (affiché sous le nom **Ebbly: policies**,
organisation « Ebbly »), avec chaque règle que vous avez désactivée. Il ouvre le profil, et vous
l’approuvez dans Réglages Système > Général > Gestion de l’appareil. L’approuver remplace le
précédent. Il n’est pas marqué comme impossible à supprimer. Réactiver la dernière règle le
supprime, par l’intermédiaire de l’assistant, sans rien à approuver. Vous pouvez aussi le supprimer
vous-même dans Réglages Système.

### Signature du code et mises à jour

À partir de la version 1.11.0, Ebbly est signé avec le Developer ID de son développeur (équipe
`RVS8VP979M`), avec l’environnement d’exécution renforcé, et notarisé par Apple : Apple a vérifié que
l’app et son image disque ne contiennent pas de logiciel malveillant connu. Les composants propres à
Sparkle sont signés avec la même identité. Les versions jusqu’à 1.10.0 portent un autre certificat
(équipe `68DUH8F9W4`) et ne sont pas notarisées.

Les mises à jour sont aussi signées avec une clé EdDSA. Sa moitié publique est dans Ebbly
(`SUPublicEDKey`), et Sparkle y confronte chaque téléchargement avant d’installer. La moitié privée
de cette clé et l’identité de signature ne sont pas dans ce dépôt. Une copie d’Ebbly compilée
sans la clé publique ne recherche jamais de mises à jour.

## Vérifier un téléchargement

Placez `Ebbly-x.y.z.dmg` et `Ebbly-x.y.z.dmg.sha256` dans un même dossier :

```bash
shasum -a 256 -c Ebbly-x.y.z.dmg.sha256
```

Puis, après avoir glissé Ebbly dans Applications :

```bash
codesign -dv --verbose=4 /Applications/Ebbly.app
codesign --verify --deep --strict --verbose=2 /Applications/Ebbly.app
```

Vous devriez voir `Authority=Developer ID Application: Yazan Alhusamia (RVS8VP979M)`,
`TeamIdentifier=RVS8VP979M` et l’indicateur `runtime`. `spctl -a -vv /Applications/Ebbly.app` indique
`accepted` et `source=Notarized Developer ID`.

## Désinstaller complètement

Dans Ebbly, **Réglages > Général > Supprimer Ebbly** rétablit ce qu’Ebbly a modifié et supprime son assistant, ses
fichiers et l’app ; la page indique d’abord ce qui reste. Pour le faire à la main, les étapes complètes se trouvent dans le
[README](README.fr.md#désinstallation). En bref :

1. Dans **Debloat**, appuyez sur **Tout réactiver**. Cela supprime les surcharges et le profil qu’il a
   créés.
2. Si le profil **Ebbly: policies** figure encore dans Réglages Système > Général > Gestion de
   l’appareil, supprimez-le.
3. Quittez Ebbly. Désactivez-le sous Réglages Système > Général > Ouverture et extensions, ou
   exécutez `/Applications/Ebbly.app/Contents/MacOS/MacSpaceCli helper --unregister`.
4. Supprimez l’app : glissez **Ebbly** vers la Corbeille.
5. Supprimez ses données et ses préférences :
   ```bash
   rm -rf ~/Library/Application\ Support/Ebbly ~/Library/Logs/Ebbly ~/Library/Caches/com.alhusamia.ebbly.app
   defaults delete com.alhusamia.ebbly.app
   sudo rm -rf /Library/Application\ Support/Ebbly
   ```
6. Retirez Ebbly de Réglages Système > Confidentialité et sécurité > Accès complet au disque.
