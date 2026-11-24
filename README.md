# RomCloud PC

[![Release](https://img.shields.io/github/v/release/biliboobrian/romcloud-pc?label=APK&logo=android)](https://github.com/biliboobrian/romcloud-pc/releases/latest)
[![RomCloud PC](https://github.com/biliboobrian/romcloud-pc/actions/workflows/release.yml/badge.svg)](https://github.com/biliboobrian/romcloud-pc/actions/workflows/release.yml)

**RomCloud PC** (`com.romcloud.wine`) lance les jeux PC (Windows) de [RomCloud](https://github.com/biliboobrian/romcloud-android) sous Android : moteur [Winlator Cmod](https://github.com/coffincolors/winlator) (Wine / Proton, Box64, FEXCore, DXVK, VKD3D-Proton, pilotes Adreno) repris dans le module [`pc/`](pc/), en application compagnon (targetSdk 28). RomCloud télécharge le jeu depuis le serveur puis le confie à RomCloud PC.

## Dépôts RomCloud

| Dépôt | Contenu |
|---|---|
| [romcloud-server](https://github.com/biliboobrian/romcloud-server) | Serveur (Node.js, image Docker) : bibliothèque de jeux, scraping, API |
| [romcloud-android](https://github.com/biliboobrian/romcloud-android) | Application Android (téléphone, tablette) et Android TV |
| [romcloud-desktop](https://github.com/biliboobrian/romcloud-desktop) | Application Windows (Tauri) et son moteur intégré |
| [romcloud-pc](https://github.com/biliboobrian/romcloud-pc) | RomCloud PC : jeux PC sous Android (Winlator Cmod), application compagnon |
| [romcloud-native](https://github.com/biliboobrian/romcloud-native) | RomCloud Native : jeux PC traduits en ARM64 (prototype de recherche) |

Historique commun jusqu’à la version 1.105 : [romCloud](https://github.com/biliboobrian/romCloud) (archivé).

## Installation

- **Depuis RomCloud** (recommandé) : au premier lancement d’un jeu PC, RomCloud propose d’installer RomCloud PC (par le miroir des émulateurs de [romcloud-server](https://github.com/biliboobrian/romcloud-server)), puis vérifie avant chaque lancement d’un jeu PC qu’il est à jour (Releases de ce dépôt).
- **Obtainium** : ajoutez l’URL `https://github.com/biliboobrian/romcloud-pc` (filtre des APK : `RomCloud-PC`).
- **Manuellement** : `RomCloud-PC-<version>.apk` de la [dernière Release](https://github.com/biliboobrian/romcloud-pc/releases/latest).

Même clé de signature que RomCloud (empreinte SHA-256 du certificat :
`3d7da376fa94f95e0c7d46b26638961c9a818c6f2170c04a6dd8cec9d371d559`).

## Développement

```bash
./gradlew :pc:assembleRelease      # pc/build/outputs/apk/release/pc-release.apk
./gradlew :pc:testDebugUnitTest
```

Signature : variables `ROMCLOUD_KEYSTORE_FILE`, `ROMCLOUD_KEYSTORE_PASSWORD`, `ROMCLOUD_KEY_ALIAS`, `ROMCLOUD_KEY_PASSWORD`, ou `keystore.properties` (non versionné), comme RomCloud.

**Publication** : le workflow [`.github/workflows/release.yml`](.github/workflows/release.yml) compile à chaque push ; sur un tag `v*`, il joint `RomCloud-PC-<version>.apk` à la Release (nom cherché par RomCloud et par le miroir du serveur). Secrets : `ROMCLOUD_KEYSTORE_BASE64`, `ROMCLOUD_KEYSTORE_PASSWORD`, `ROMCLOUD_KEY_ALIAS`, `ROMCLOUD_KEY_PASSWORD` (la même clé que romcloud-android, sinon la mise à jour depuis RomCloud est refusée). Versions indépendantes de celles de RomCloud ; `versionCode` tiré du tag (`1.106.0` → `1106000`).

Licences : Winlator et ses composants gardent leurs licences d’origine (voir les fichiers de `pc/`).
