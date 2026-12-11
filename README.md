# RE:ARM

Application Android de réglage et d'analyse pour drones Betaflight, INAV et ArduPilot :
analyse des logs Blackbox et ArduPilot, banque de paramètres, import des logs par USB.

Ce dépôt ne contient que l'application à installer ; le code source n'est pas public.

## Installer

1. Télécharger [RE-ARM.apk](RE-ARM.apk?raw=1) sur le téléphone.
2. L'ouvrir et autoriser l'installation (Android demande d'autoriser la source).
3. Au premier lancement, l'application affiche **l'identifiant de l'appareil** :
   l'envoyer à l'administrateur, qui fournit en retour une **clé de licence**.

Une licence est nécessaire pour utiliser l'application. L'activation demande une
connexion Internet une fois ; l'application fonctionne ensuite hors ligne.

## Mises à jour

L'application vérifie elle-même ce dépôt et propose les nouvelles versions
(téléchargement puis confirmation de l'installation). La liste des versions est dans
[CHANGELOG.md](CHANGELOG.md).

## Vérifier l'authenticité

- Chaque version indique l'empreinte SHA-256 de l'APK dans [CHANGELOG.md](CHANGELOG.md)
  et [latest.json](latest.json) ; l'application refuse une mise à jour dont l'empreinte diffère.
- Toutes les versions sont signées avec le même certificat (empreinte SHA-256) :
  `ec77121e2b6561a84e13f6d5eeaab89b92ac6a3140dd3c92c498c455aaa17389`.
  Android refuse d'installer une mise à jour signée par un autre certificat.
