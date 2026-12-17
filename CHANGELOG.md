# Versions de RE:ARM

## 1.20.1 · 2026-12-17

**Améliorations**
- Les messages et confirmations s'affichent aux couleurs de l'application, sans bloquer l'écran.
- Connexion au drone et ouverture des logs réorganisées et couvertes par de nouveaux tests, pour plus de fiabilité.

SHA-256 de l'APK : `88b5fd3f2c844013af38ca28a4881464e5fd0584343ec3bfb0ebd28b0101bec2`

## 1.20.0 · 2026-12-17

Nouveau : onglet Centrage (ailes volantes et VTOL ArduPlane)
- Stabilité en vol avion d'après la profondeur selon la vitesse : stable, proche du point neutre ou instable.
- Marge en mm en comparant deux vols après un déplacement connu du centrage.
- Retour à plat après perturbation : amorti ou oscillant.
- VTOL : position du centre de gravité par rapport aux moteurs en stationnaire.

SHA-256 de l'APK : `754267d47beb3d184f5c80958ded6a52c9374481eaf35c01de01131fa75d9cd5`

## 1.19.1 · 2026-12-17

Fiabilité et sécurité
- Une erreur imprévue n'affiche plus d'écran blanc : un message permet de réessayer sans relancer l'application, et l'erreur est notée dans le journal de connexion.
- Mises à jour : l'empreinte du fichier téléchargé est désormais toujours vérifiée avant l'installation (Android et Windows).
- Carte 3D : composants mis à jour (correctifs de sécurité).
- Contrôles automatiques renforcés sur l'envoi de configuration Betaflight, la communication avec le contrôleur, la lecture des fichiers de paramètres et la détection du drone.

SHA-256 de l'APK : `c335c644c0b91e53d71c47e958ee4fa505835243dfcb996af9064621894ebd16`

## 1.19.0 · 2026-12-16

Nouveau : comparer deux configurations Betaflight
- Page Comparer, onglet Betaflight : deux sauvegardes CLI (diff all ou dump) ou archives .json RE:ARM.
- Réglages généraux, profils PID et rates, ports série, modes AUX et fonctions, regroupés par thème avec leur explication.
- Export du tableau (.csv) et des réglages de B qui diffèrent, en lignes CLI prêtes à envoyer (.txt).
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `3c8a59d80e57a841f3db29b889e905eeb7f0c10151c2bc42efadea5a1e8de81b`

## 1.18.12 · 2026-12-16

- Import du Blackbox sur ordinateur environ 5 fois plus rapide : le contrôleur passe en mode clé USB, l'application trouve son lecteur toute seule et liste les vols.
- Le mode clé USB ne s'affiche plus comme une erreur.
- « Paramétrer le drone » (Betaflight) : bouton pour lire directement la configuration du drone connecté.
- Télémétrie Betaflight par USB plus robuste.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `9150347ef4cafa85dec9322d83727366cbf8a0faec100b3500b43e892a74ee3b`

## 1.18.11 · 2026-12-16

- Import du Blackbox (mémoire flash) plus rapide : demandes enchaînées au contrôleur et lecture USB par gros blocs sur Android.
- Durée estimée selon la vitesse réellement mesurée ; vitesse notée dans le journal de connexion.
- Nouveau : mode clé USB pour la mémoire flash, la façon la plus rapide de récupérer les vols sur ordinateur.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `5170f738b69337faa532e50b5163fb50d4c4262949795f26df331c5735a0ad9c`

## 1.18.10 · 2026-12-16

- Réglages par thème (Betaflight) : 3 colonnes Réglage / Valeur / Description, et listes déroulantes pour les réglages à choix, selon la version du firmware (4.3 à 2026.12).
- Panneau du drone : boutons pleine largeur, séparateurs entre informations, actions, Blackbox et Déconnecter.
- Mémoire flash presque pleine ou pleine : pourcentage affiché et avertissement.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `105fa0f0c9ea36199a2a7a07bfe3eca0c9e6b050579b3cef7b7a504c1d4ea794`

## 1.18.9 · 2026-12-16

- Télémétrie Betaflight en USB-C : le tangage n'est plus inversé.
- Panneau du drone plus clair sur téléphone : un bouton par action, centré, avec une aide courte.
- Drone déjà connecté : la page Télémétrie ouvre directement sa télémétrie, sans « Se connecter ».
- « Déconnecter » est en bas du panneau et demande une confirmation.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `7cf18a5a0d0e5445691c9a0ed8094a8ac669df3caa1780c85eb5f668abd6198d`

## 1.18.8 · 2026-12-16

Betaflight et INAV en USB
- Télémétrie en direct par le câble USB : attitude, GPS, altitude, batterie et mode, depuis le panneau du drone ou la page Télémétrie (contrôleur reconnu tout seul).
- « Lire la configuration du drone » est proposé en premier à la connexion.
- Envoi d'une configuration : si tout est accepté et relu correctement, elle est enregistrée et le contrôleur redémarre tout seul, avec un message de confirmation.
- Réglages par thème : une explication simple pour chaque thème et chaque réglage.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `1f1fa6de29601c56171938033be43bced0c7620a06fb82c1a548061ce065d3e4`

## 1.18.7 · 2026-12-16

Retrouver mon drone
- « J'ai retrouvé mon drone » affiche directement un résumé (heure du crash, heure retrouvé, durée de la recherche), sans question intermédiaire.
- Confirmer (vert) enregistre le drone dans l'historique et remet la boussole à zéro pour une nouvelle recherche ; Annuler (rouge) revient au cap et à la distance.
- La date du crash s'affiche quand il remonte à un autre jour.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `a20cb2a719a0631a9fc54f600700eceb5cf3ba504c8ca2dfe92d02efd0244379`

## 1.18.6 · 2026-12-16

Journal de connexion
- Sélection de plusieurs fichiers (journaux et enregistrements .tlog) pour les sauvegarder ou les supprimer.
- « Sauvegarder » demande où ranger les fichiers, sur téléphone comme sur ordinateur (un fichier : dossier et nom au choix ; plusieurs : un dossier).
- L'enregistrement de télémétrie en cours est protégé tant que la séance n'est pas finie.

Retrouver mon drone
- Historique des drones retrouvés (date, drone, durée de la recherche, position), effaçable entrée par entrée ou en entier.
- Une fois le drone retrouvé, l'outil se remet à zéro pour la recherche suivante, avec un résumé court (heure du crash, heure retrouvé, durée) et la possibilité d'annuler.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `1fb9611f18e0583c7a132b359a5defb1d88c1ccef906a54e0a359f3a2f5dc3dd`

## 1.18.5 · 2026-12-16

Télémétrie plus fluide en backpack ELRS (ArduPilot)
- L'application ne demande plus au drone que les messages qu'elle affiche (attitude, position, cap et vitesse, GPS, état, batterie, voies radio, point de départ). Sur une liaison ELRS limitée, plus de la moitié du débit partait auparavant dans des messages inutiles au téléphone : l'attitude et la position arrivent nettement plus souvent.
- Les cadences laissées par d'autres logiciels (Mission Planner, QGroundControl) ne viennent plus encombrer la liaison.
- Repli automatique sur l'ancienne méthode pour les contrôleurs qui ne gèrent pas cette demande.
- En fin de séance, le drone retrouve des cadences normales pour le logiciel suivant.

Analyse de vol, carte Liaison
- Nouveau constat : part du débit du drone occupée par des messages que l'application n'affiche pas.
- Nouveau constat : le drone réclame des données de terrain (conseil TERRAIN_ENABLE et ce qu'on perd en le désactivant).
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `86b6d6ead68783fa29e6d20270a7c17e0eb74ada1afc002cbc7d409a8b673c10`

## 1.18.4 · 2026-12-16

Nouvelle carte « Liaison » dans l'analyse : comprendre pourquoi la télémétrie est lente ou saccadée.

- En ouvrant un .tlog (RE:ARM, QGroundControl, Mission Planner) ou un .rlog : un verdict en clair, la part de la liaison prise par chaque appareil (drone, ordinateur de bord, GPS externe, nacelle…), les cadences demandées et reçues, les messages perdus et les coupures.
- En ouvrant un log .BIN : ce que le drone a noté de sa radio (tampon plein) et de ses ports MAVLink (télémétrie ralentie par ArduPilot, appareil dont les messages sont relayés vers la radio).
- Chaque constat est expliqué simplement, avec ce qu'il faut faire (par exemple l'option « Don't forward mavlink to/from » sur le port d'un appareil qui encombre la radio). Les détails techniques et les courbes sont dans une partie repliable.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `0372877c9f1df459d62cb84e8ba1602b4075b84d4b9243ff7bf23e2bd64c98ad`

## 1.18.3 · 2026-12-15

Connexion au drone plus fiable, et journal de connexion pour comprendre les problèmes.

- Backpack ELRS (WiFi) : une ancienne connexion ne coupe plus la nouvelle. Si le WiFi du backpack se perd ou que plus rien n'arrive, la liaison se rétablit d'elle-même pendant 30 s.
- USB-C : un appareil branché n'est plus pris en compte deux fois ; il est retrouvé en revenant dans l'application ; le démarrage d'une carte ArduPilot (bootloader) ne fait plus échouer la connexion ; un module ELRS est ouvert directement au bon débit (460 800 bauds) ; la détection fait un deuxième essai.
- Page Télémétrie : un module ELRS branché en USB-C se connecte tout seul. Nouvelle case « Cadence fixe 4 Hz, comme QGroundControl ».
- Journal de connexion, un fichier par jour dans Documents/RE-ARM/Journaux : connexions, réseau WiFi, autorisations USB, détection du contrôleur, débit, pertes, silences, cadences de télémétrie et état de la radio. Bouton « Journal de connexion » dans le panneau Drone, la page Télémétrie et Mes drones, avec Partager.
- Chaque séance de télémétrie ArduPilot est enregistrée au format .tlog (comme QGroundControl), à partager depuis la même fenêtre.
- Application de bureau : Windows seulement pour cette version.

SHA-256 de l'APK : `15825892f441d92a7e980d18e4af7d8f4f5d227ff3f1b8b2685be1a484191a96`

## 1.18.2 · 2026-12-15

Nouveau « Vol de calibration » :
- Les 6 étapes du vol type en dalles animées : le drone et le manche à bouger, l'action à réaliser, le temps, ce que RE:ARM mesure.
- Coche les étapes faites, importe le log : RE:ARM retrouve chaque étape, dit si elle est validée ou incomplète et ce qu'il faut refaire au prochain vol.

Channels : nouvelle section « Gouvernes : commande et réponse » (logs ArduPilot) :
- Rotation demandée et obtenue sur chaque axe, commande envoyée et sortie de chaque servo avec MIN, TRIM et MAX.
- Repère quand l'appareil tourne à l'opposé de la consigne, une réponse plus faible d'un côté, une commande permanente pour voler à plat ou des gouvernes trop peu sollicitées.

SHA-256 de l'APK : `c9e280456589d911164baca87a220399228c98a76107b65550d99b2f177ae58b`

## 1.18.1 · 2026-12-14

Correction : les notes de mise à jour sont repliées sur quelques lignes, avec « Afficher tout » pour les lire en entier. Le panneau de version ne dépasse plus de l'écran.

SHA-256 de l'APK : `e8473c2f6dce80295db49131002a24330ea8239e24802adbc6eb49997f28f442`

## 1.18.0 · 2026-12-14

Retrouver le drone :

SHA-256 de l'APK : `0aa67332f64c3158aae33f661a1bff1ef27182fade2a22ea7375a8034307a0ef`

## 1.17.1 · 2026-12-14

Correction : les notes de mise à jour défilent dans leur cadre au lieu de passer sous le bouton « Mettre à jour ».

SHA-256 de l'APK : `51bc6dde329c35968389534702c2ce4014bfac2b9c47c4d9f4d5c4fc289657fe`

## 1.17.0 · 2026-12-14

Nouveau cockpit de télémétrie :
- Horizon artificiel rond façon avion de ligne, avec échelle de roulis, rubans vitesse et altitude, vario et vecteur de trajectoire.
- Cap sur une rose tournante, avec la direction du point de départ.
- Distance et direction du point de départ en haut à gauche, chrono de vol, mode et armement en pastilles.
- Alertes au-dessus du cap : messages du contrôleur, batterie faible, liaison faible, GPS perdu.
- Mouvements fluides, même avec une liaison lente (backpack ELRS).
- ArduPilot : le rythme de télémétrie s'adapte automatiquement à la liaison pour éviter la latence. Le débit reçu et le retard s'affichent dans le cockpit.

SHA-256 de l'APK : `3256100efc75d07851ebe51a317b794db2a37e854c1952af392474a24bead010`

## 1.16.5 · 2026-12-14

Suppression de logs sur la FC en sélection multiple :
- ArduPilot : coche plusieurs logs de la carte SD et supprime-les en une fois (tout supprimer si tout est coché). Refusé si le drone est armé.
- Betaflight / INAV : nouveau bouton « Effacer la mémoire flash » (le firmware ne permet que l'effacement complet).

SHA-256 de l'APK : `35de3e6cacd5cfbf92547d6d1bb476c78f1bcbe8f514d210aa4e6b59efefcb33`

## 1.16.4 · 2026-12-14

« Mes drones » : sélection multiple pour supprimer plusieurs fichiers d'un coup (case à cocher par fichier, « tout sélectionner » par tableau, confirmation listant les fichiers et la taille totale).

SHA-256 de l'APK : `e654887f233ea5e120466c091698f919d25dbc08dd4349fe711b7e72127eb4fd`

## 1.16.3 · 2026-12-14

Télémétrie : nouvel onglet « Vol » qui réunit la carte de navigation (en haut) et le cockpit (en bas) sur la même page, en portrait comme en paysage.

SHA-256 de l'APK : `aa0bdde0f6e00630d589d879bd77d18d164701859409d0888097bd5609541450`

## 1.16.2 · 2026-12-14

Écran « Retrouver mon drone » : position aussi en MGRS ; cap et distance affichés seulement une fois le GPS du téléphone calibré et fiable (bouton « Afficher quand même ») ; nombre de satellites captés par le téléphone dans un coin de l'écran. Nouveau : détection de crash pendant la télémétrie (liaison perdue en vol, désarmement en l'air, drone retourné, message de crash du contrôleur) : bascule automatique sur « Retrouver », alerte et vibration.

SHA-256 de l'APK : `cd794b174269c07e823b4b598a1da9aaf0f0d880b0b08836249f0f7782724324`

## 1.16.1 · 2026-12-14

Analyse par axe ArduPilot : nouvelle dalle « Réglages à modifier » qui indique précisément quels paramètres changer (PID ATC_RAT_*, Q_A_RAT_* ou RLL/PTCH/YAW_RATE_*, filtre gyro, filtre D) avec la valeur actuelle et la valeur proposée, à copier ou envoyer au drone. Le conseil de notch n'est plus affiché quand le log est trop lent pour être fiable.

SHA-256 de l'APK : `5fbaf32fe292704b63df999ac3761d4f6c1a3f0bebda97361e4d34bffe7b3611`

## 1.16.0 · 2026-12-14

Nouvelle analyse du filtre notch harmonique ArduPilot (onglet Moteurs > Notch) : spectre du bruit gyro en vol, suivi du bruit moteur selon les gaz, efficacité du notch actuel et réglages INS_HNTCH proposés, à envoyer au drone. La version PC se télécharge désormais depuis le dépôt RE-ARM-Desktop.

SHA-256 de l'APK : `2d0b30eda8214a26b845b336b4a6c2647758c35f1d2f6de2e682d2569a984f2e`

## 1.15.1 · 2026-12-14

Nouveau : suppression des paramètres et des logs dans « Mes drones » (icône corbeille, avec confirmation).

SHA-256 de l'APK : `0eb2a1174acf9e61703699c993085d02b897481c1d2e6082314453e70ab641ec`

## 1.15.0 · 2026-12-14

Nouveau : choix de la radio (Boxer, TX16S, GX12) dans l'onglet Radio. Boxer : répartition d'usine des voies reprise sans modèle ouvert. ArduPilot → Radio : chaque voie garde la commande de la radio.

SHA-256 de l'APK : `09f9fccd55fb4e4b2f4ea54a0e365da9d268c23b0b5d97f2922bad81263df3f4`

## 1.14.0 · 2026-12-14

Nouveau : la connexion au drone reste ouverte quand on ferme le panneau, et les paramètres ArduPilot déjà lus s'ouvrent immédiatement.

SHA-256 de l'APK : `f7cfe16454c658a56c2a8b7bb663bb43ba23545aa77ee6b0f9e26c691ffcd7fd`

## 1.13.1 · 2026-12-13

Corrections des rates Betaflight

SHA-256 de l'APK : `1e9db47dc135fb7f7ffe5ab4168399245c861d64df76a459cd7242c4197cb357`

## 1.13.0 · 2026-12-13

Nouveauté : analyse des télémétries MAVLink (.tlog et .rlog)

SHA-256 de l'APK : `ab830598b2d027f30398f646a304ccc70ba212f9cb0ecd4c156ee4888a087ef4`

## 1.12.2 · 2026-12-13

Configuration Betaflight : versions récentes.

SHA-256 de l'APK : `9948909bf00b8f1bea68bad3ce28d4144c08176631188cc096f2725ff2eafb30`

## 1.12.1 · 2026-12-13

Nouveau : assistant pas à pas Betaflight dans « Paramétrer le drone ».

SHA-256 de l'APK : `c221d5c2ab171d1c72cec37c762a9b37b7c9af36471bad4305c3607160001cbd`

## 1.12.0 · 2026-12-13

Nouveau : configuration Betaflight dans « Paramétrer le drone ».

SHA-256 de l'APK : `a588d62597a99707466dd503aeab58cf32aec5e89252febe691a60803eeeece0`

## 1.11.1 · 2026-12-13

Page Rates : prise en charge d'ArduCopter et d'ArduPlane (mode Acro).

SHA-256 de l'APK : `40f178be6b77d3379815820706c3cd01ac2279674a9c7d87547669fe41dc4ce3`

## 1.11.0 · 2026-12-13

Nouvelle page Rates : courbes de tes rates, usage réel du manche en vol, conseils, modification des rates avec commandes CLI, équivalences entre types et courbe des gaz. Onglet Moteurs renommé PID.

SHA-256 de l'APK : `a03b749a2e2fe1299f6a94a64d32cd6bcce2d89ca21720df3300ba72d3217fda`

## 1.10.2 · 2026-12-13

Menu réorganisé : Analyse de log en premier. Un log s'ouvre sur l'analyse du vol. Bouton pour remonter en haut des pages. Titres des statistiques du Vol 3D plus lisibles.

SHA-256 de l'APK : `88708dc5a4fcd62e05ea6bc122d348a2b57add1e66114dfad3bfd706623ab2f5`

## 1.10.1 · 2026-12-13

Liste des vols : tri par temps de vol, une seule progression au chargement. Préset BF et réglages PID plus fiables : analyse sur tous les vols, valeurs lues dans le log, vivacité jugée sur les coups de manche francs. Flèches sur les onglets qui défilent.

SHA-256 de l'APK : `2798a953f2aad64cea472a5efed4c0e7c878b33d8c19c8b04527d47bf76a31c6`

## 1.10.0 · 2026-12-13

Fichiers à plusieurs vols : liste des vols, essais courts (armement au sol, mode tortue) masqués et écartés de la synthèse. Réglages PID suggérés d'après l'ensemble des vols. Dépassement fiable sur les petits drones.

SHA-256 de l'APK : `5d9d8a9ece1e5cf1d7916cdceaef210b3e782b897e1db10bc6e7005c013cd731`

## 1.9.6 · 2026-12-12

Vol 3D : accélérations min et max dans le récapitulatif ; sur téléphone, récapitulatif accessible et chiffres clés sur la carte.

SHA-256 de l'APK : `79d3174ce73bcaa85dbde8d0f43433e5f870450c853a912cac35389795be1710`

## 1.9.5 · 2026-12-11

Assistant pas à pas : sous-catégories dépliables et paramètres en dalles alternées.

SHA-256 de l'APK : `54a063b5efe29fa2d06634069ea42ce7af0a33bdc8edc63bedf1ce51e4e0c208`

## 1.9.4 · 2026-12-11

Assistant pas à pas en catégories dépliables. Page .param : boutons d'envoi et de téléchargement sur une ligne. Téléphone : comparer les paramètres d'un log ouvert.

SHA-256 de l'APK : `f8fc4bf03054aa4272c832955b56daac365b0003a43cc3036b790b0d7e8c7dcc`

## 1.9.3 · 2026-12-11

Téléphone : accès direct aux paramètres d'un log ouvert.

SHA-256 de l'APK : `b48c83124859771aef9bf4096c1e298b2f7572abf4b5668f549b3d5e8756ff5d`

## 1.9.2 · 2026-12-11

Page .param : mise en page corrigée, modèle du drone rempli automatiquement.

SHA-256 de l'APK : `adbee00a545e487066b3ef7de31ab99a58ba592f1faf6abd0c8df48d091a49e8`

## 1.9.1 · 2026-12-11

Choix du port USB intégré à l'application sur ordinateur.

SHA-256 de l'APK : `e3e68af65023f5400550fada7a7a87e3c438f9f9f767c060b68b66ec4223deda`

## 1.9.0 · 2026-12-11

Nouvelle application de bureau pour Windows et Linux (dont Raspberry Pi 4 et 5, système 64 bits) : paramétrage du drone en USB, télémétrie en direct par le backpack ELRS en WiFi ou en USB-C, et analyse de logs, avec mise à jour automatique.

SHA-256 de l'APK : `3240bf2be2da23e78805144273d6a6c1519fc3149a17dbb348e1920a68d5e968`

## 1.8.5 · 2026-12-11

Corrections mineures.

SHA-256 de l'APK : `43b15d525077a035e7fc86bf2f4d2d58e7a3225f8c581f36ee5ad1422ee43a8b`

## 1.8.4 · 2026-12-11

Corrections mineures.

SHA-256 de l'APK : `9b746760be9435c2e9278238ccfe2d5c575d2aa88243c3320ee54c4a6aad6aa8`

## 1.8.3 · 2026-12-11

Corrections mineures.

SHA-256 de l'APK : `a34e7720b9a7ec1c89d66f1e34d26ace71ed702d31a6b5dac8ff13dafd140f3f`

## 1.8.2 · 2026-12-11

Télémétrie INAV en MAVLink (backpack ELRS en WiFi ou module ELRS en USB-C) : modes de vol INAV, failsafe, point de départ. Accueil du téléphone : boutons sur deux colonnes.

SHA-256 de l'APK : `cedde802793738872bb0fc3f931e90e74920c2244449957fc9583c2f3ffce508`

## 1.8.1 · 2026-12-11

Télémétrie : nouvelle page dédiée « Télémétrie » (menu et accueil du téléphone). Télémétrie Betaflight / INAV en CRSF par le backpack ELRS en WiFi. Connexion possible aussi par le module ELRS branché en USB-C (Nomad, ArduPilot en MAVLink). Page « Retrouver mon drone » accessible à tout moment depuis la page Télémétrie.

SHA-256 de l'APK : `90ae28bbf02ecb52a7c3659782f1151473f95290ab2ae824b39cab9de87a6331`

## 1.8.0 · 2026-12-11

Nouveau : télémétrie ArduPilot en direct par le backpack ELRS. Cockpit façon glass cockpit (horizon, vitesse, altitude, cap, batterie, liaison), carte du vol, et écran « Retrouver mon drone » avec cap et distance depuis la position du téléphone. La dernière position est enregistrée en cas de crash. Par le backpack, on choisit maintenant entre télémétrie et lecture des paramètres.

SHA-256 de l'APK : `285cdd788628ee05b88b098d1f767e2685ecce0069fb8259631475366743f07e`

## 1.7.2 · 2026-12-11

Panneau de version : le reste de l'écran est assombri quand il est ouvert, pour bien distinguer les informations ; un toucher à côté le ferme.

SHA-256 de l'APK : `992b70515fde9719e4e9e1f32b684a2face2e681a6ef553bf75041569d93024e`

## 1.7.1 · 2026-12-11

Recherche de mise à jour à chaque ouverture de l'application (et au retour dans l'application), nouvelle version visible aussitôt publiée. Panneau de version redessiné : carte licence, bouton « Application à jour » ou « Mettre à jour ».

SHA-256 de l'APK : `4c80c3793bdd5fc2c3f906245a09e1542284895eb69df9dc02cc973c33e89f94`

## 1.7.0 · 2026-12-11

Envoi de configuration sur le drone. ArduPilot : fichier .param / .json ou configuration de « Paramétrer le drone », revue des changements, sauvegarde, écriture vérifiée, calibrations et identité non recopiées, redémarrage du contrôleur (USB ou backpack ELRS). Betaflight / INAV : fichier diff, dump ou préset (bouton « Envoyer au drone » dans l'onglet Préset), revue, sauvegarde, relecture puis choix d'enregistrer ou d'annuler (USB). Écran des paramètres sur téléphone : boutons sur une ligne.

SHA-256 de l'APK : `06bfc057225f567b78b45c6723aafcd7e4c14ae9b51a9dee895d8486d0154e0e`

## 1.6.0 · 2026-12-11

Graphiques d'analyse du vol : zoom à deux doigts et déplacement directement dans les courbes sur téléphone (double toucher ou bouton « Vue complète » pour revenir au vol entier), sans zoomer l'application.

SHA-256 de l'APK : `d4c7297774a7c92d48ebcad0d8bd14a04ebe7b3e46b5f8f80e52e46f6b5bc255`

## 1.5.0 · 2026-12-11

Téléphone : bouton « Drone » en haut à droite, avec un choix USB-C ou backpack ELRS avant la connexion ; thème sombre par défaut ; chargement des logs animé (drone et pourcentage), décodage en arrière-plan sans figer l'écran.

SHA-256 de l'APK : `6d73f3a69e4acd4b1dfe4fb7f6df74d70643df9a7d1fb636252b1b2b99084fcf`

## 1.4.0 · 2026-12-11

Lecture des paramètres ArduPilot par MAVLink, par défaut sur une liaison radio (backpack ELRS en USB ou en WiFi) ; nom du drone et dossier Documents/RE-ARM sur le téléphone, rangé par type puis par drone ; connexion WiFi au backpack ELRS (UDP 14550) conservée.

SHA-256 de l'APK : `aef1970f1fd460a24346b0459ca93c2390a7ddab9eaa45e6c7793b61093bb792`

## 1.3.0 · 2026-12-11

Connexion sans fil au drone par le backpack ExpressLRS de la radio (MAVLink en UDP, port 14550) : bouton « Drone » → section « Sans fil ». ArduPilot uniquement ; télémétrie du backpack sur « WiFi », récepteur en protocole MAVLink, port série du contrôleur en MAVLink2.

SHA-256 de l'APK : `fab880ca6182fea47187203b3ac099628d06b10d0366882d2935930bf2ce05e3`

## 1.2.0 · 2026-12-11

Première version publique : licences par appareil (identifiant à transmettre à l'administrateur), gestion des licences dans l'application pour les administrateurs, mises à jour automatiques depuis ce dépôt, APK signé de production.

SHA-256 de l'APK : `1112f310b1d3cea4467e9dc7fa903163b158118236bd7b07537d56ed3010b978`
