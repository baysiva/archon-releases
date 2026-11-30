<div align="center">

```text
 █████╗ ██████╗  ██████╗██╗  ██╗ ██████╗ ███╗   ██╗
██╔══██╗██╔══██╗██╔════╝██║  ██║██╔═══██╗████╗  ██║
███████║██████╔╝██║     ███████║██║   ██║██╔██╗ ██║
██╔══██║██╔══██╗██║     ██╔══██║██║   ██║██║╚██╗██║
██║  ██║██║  ██║╚██████╗██║  ██║╚██████╔╝██║ ╚████║
╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝
   lossless block compression · transfer · live  v2.6.0
```

### Compression sans perte par blocs vérifiés · Transfert HTTPS · Streaming en direct

[![Version](https://img.shields.io/badge/version-2.6.0-2ea44f?style=for-the-badge)](https://github.com/baysiva/archon-releases/releases/tag/v2.6.0)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0-blue?style=for-the-badge)](LICENSE)
[![Kali Linux](https://img.shields.io/badge/Kali_Linux-test%C3%A9-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](#kali-linux-parrot-os-debian-ubuntu)
[![Arch Linux](https://img.shields.io/badge/Arch_Linux-test%C3%A9-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)](#arch-linux-blackarch-manjaro-endeavouros)

[![Linux](https://img.shields.io/badge/Linux-x86__64%20%7C%20arm64-FCC624?style=flat-square&logo=linux&logoColor=black)](#linux)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](#windows)
[![macOS](https://img.shields.io/badge/macOS-Intel%20%7C%20Apple%20Silicon-000000?style=flat-square&logo=apple&logoColor=white)](#macos)
[![Docker](https://img.shields.io/badge/Docker-HTTPS-2496ED?style=flat-square&logo=docker&logoColor=white)](#docker)
[![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](#python)
[![Téléchargements](https://img.shields.io/github/downloads/baysiva/archon-releases/total?style=flat-square&label=t%C3%A9l%C3%A9chargements&color=orange)](https://github.com/baysiva/archon-releases/releases)

**[Linux](#linux)** •
**[Windows](#windows)** •
**[macOS](#macos)** •
**[Docker](#docker)** •
**[Python](#python)** •
**[SDK web](#sdk-web-javascript-et-typescript)**

[Utilisation](#utilisation) •
[Archives zip, rar, 7z](#archives-zip-rar-7z-et-autres) •
[Ligne de commande](#ligne-de-commande-archon) •
[Stockage S3](#stockage-s3-et-emplacements) •
[OpenID Connect](#administrateurs-et-openid-connect) •
[Applications et SDK](#applications-web-et-mobiles-sdk) •
[Commandes](#commandes) •
[Modes](#modes-de-compression) •
[Éditions](#éditions) •
[Performances](#performances) •
[Sécurité](#intégrité-et-sécurité) •
[Désinstallation](#désinstallation)

</div>

---

## Présentation

**ARCHON** est un protocole de compression **sans perte**. Les données sont
découpées en blocs de 4 Kio à 8 Mio ; chaque bloc est compressé (zstd, zlib ou
lzma) puis scellé par un SHA-256, et **aucun octet n'est livré avant d'avoir été
vérifié**. Le même format sert aux fichiers, aux transferts HTTP(S) et au
streaming en direct, et se décompresse jusque dans le navigateur.

```text
[*] Codec       zstd · zlib · lzma (boost), blocs de 4 Kio à 8 Mio
[*] Intégrité   SHA-256 par bloc, vérifié avant toute sortie, aucun fichier partiel
[*] Parallèle   compression et décompression multi-cœurs, ordre préservé
[*] Accès       lecture partielle indexée, recherche dans une vidéo par HTTP Range
[*] Direct      publish / watch, spectateurs tardifs, reprise après coupure
[*] Service     API REST v1, HTTPS intégré, comptes, quotas, liens signés
[*] Stockage    dossiers, NAS, buckets S3 (AWS, MinIO, Ceph, R2…), règles, migration
[*] Comptes     clés d'API ou OpenID Connect (Keycloak, Entra ID…), administrateurs
[*] Intégration jetons limités, envois en arrière-plan, webhooks, SDK web
[*] CLI         login, store, restore, list, transfer, link, usage, profils
[*] Lecteur     décompression dans le navigateur, composants web personnalisables
[*] Archives    extraction zip, rar, 7z, tar.gz, iso… · conversion en .archon
[*] Bureau      Windows · macOS · Linux, apparence de la console web, clair et sombre
```

```text
Outil         : ARCHON 2.6.0 (édition full)
Binaires      : archon (ligne de commande), archon-desktop (application)
Paquets       : archon (.deb) · archon-bin (pacman) · AppImage · .tar.gz
                setup.exe · .zip · .dmg · image Docker · .whl · .pyz
SDK           : @archon/sdk (.tgz) : navigateur, Node.js, Deno, Bun, TypeScript
Architectures : x86_64 / amd64, arm64 / aarch64
Testé sur     : Kali GNU/Linux Rolling, Arch Linux, Debian 13, Ubuntu 22.04/24.04
Licence       : GPL-3.0
```

<p align="center">
  <img src="docs/bureau-sombre.png" alt="Application de bureau ARCHON, thème sombre" width="49%">
  <img src="docs/bureau-clair.png" alt="Application de bureau ARCHON, thème clair" width="49%">
  <br><sub>L'application de bureau (ici sous Linux) : mêmes couleurs, menu et cartes que la console web, thèmes sombre et clair.</sub>
</p>

## Téléchargements

Tous les fichiers sont sur la page
**[Releases › v2.6.0](https://github.com/baysiva/archon-releases/releases/tag/v2.6.0)**,
en accès public : aucun compte GitHub n'est nécessaire. Les paquets, les
installateurs et l'image Docker embarquent leur propre Python : rien d'autre à
installer. Choisissez votre système :

| Système | Fichier | Aller à |
| --- | --- | --- |
| Kali Linux, Parrot OS, Debian, Ubuntu | `.deb` | [Linux › Kali, Debian](#kali-linux-parrot-os-debian-ubuntu) |
| Arch Linux, BlackArch, Manjaro, EndeavourOS | `.pkg.tar.zst` | [Linux › Arch](#arch-linux-blackarch-manjaro-endeavouros) |
| Fedora, openSUSE et autres distributions | AppImage | [Linux › Autres](#autres-distributions-appimage) |
| Linux sans droits root | `.tar.gz` | [Linux › Sans root](#sans-droits-root-targz) |
| Windows 10 et 11 | `setup.exe`, `.zip` | [Windows](#windows) |
| macOS (Apple Silicon, Intel) | `.dmg` | [macOS](#macos) |
| Serveur HTTPS | image Docker | [Docker](#docker) |
| Toute plateforme avec Python 3.11+ | `.whl`, `.pyz` | [Python](#python) |
| Applications web, mobiles et serveurs Node.js | SDK `.tgz` | [SDK web](#sdk-web-javascript-et-typescript) |

Sommes de contrôle de tous les fichiers :
[`SHA256SUMS.txt`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/SHA256SUMS.txt)
(voir [Intégrité et sécurité](#intégrité-et-sécurité)).

> [!TIP]
> **Nouveau en 2.6.0.** `archon extract` ouvre les archives des autres outils :
> `.zip`, `.rar` (volumes compris), `.7z`, `.tar.gz`, `.iso`… avec mot de passe,
> liste et test sans rien écrire, et `archon convert` les transforme en archive
> ARCHON vérifiée. L'application de bureau prend l'**apparence de la console
> web** (menu, cartes, boutons, thèmes clair et sombre) et s'ouvre en 0,3 s sous
> Linux. Voir [Archives zip, rar, 7z](#archives-zip-rar-7z-et-autres).

---

## Linux

| Format | Distributions | x86_64 | arm64 / aarch64 |
| --- | --- | --- | --- |
| `.deb` | Kali, Parrot, Debian, Ubuntu | [`archon_2.6.0_amd64.deb`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_2.6.0_amd64.deb) · 25,3 Mo | [`archon_2.6.0_arm64.deb`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_2.6.0_arm64.deb) · 21,3 Mo |
| `pacman` | Arch, BlackArch, Manjaro, EndeavourOS | [`archon-bin-2.6.0-1-x86_64.pkg.tar.zst`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-bin-2.6.0-1-x86_64.pkg.tar.zst) · 33,5 Mo | [`PKGBUILD`](arch/PKGBUILD) (construction locale) |
| AppImage | toutes | [`ARCHON-2.6.0-x86_64.AppImage`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-x86_64.AppImage) · 33,1 Mo | [`ARCHON-2.6.0-aarch64.AppImage`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-aarch64.AppImage) · 32,0 Mo |
| `.tar.gz` | toutes, sans root | [`archon-2.6.0-linux-x86_64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-2.6.0-linux-x86_64.tar.gz) · 34,9 Mo | [`archon-2.6.0-linux-arm64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-2.6.0-linux-arm64.tar.gz) · 33,8 Mo |

Tous les formats Linux installent les commandes `archon` (ligne de commande)
et `archon-desktop` (application de bureau) et demandent glibc 2.35 ou plus
récente.

### Kali Linux, Parrot OS, Debian, Ubuntu

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_2.6.0_amd64.deb
sudo apt install ./archon_2.6.0_amd64.deb
archon --version                     # ARCHON 2.6.0 (full edition, archon-engine)
archon-desktop                       # application de bureau
```

Sur arm64, remplacer `amd64` par `arm64`. Le paquet installe le programme dans
`/opt/archon`, les commandes dans `/usr/bin`, une entrée dans le menu des
applications et le type MIME `.archon`. `apt` installe aussi libarchive,
recommandée pour extraire les `.rar`, `.iso`… ; `sudo apt install 7zip unrar`
ajoute les RAR et 7z chiffrées. Le `./` devant le nom du fichier est
nécessaire : sans lui, `apt` cherche un paquet dans les dépôts.

### Arch Linux, BlackArch, Manjaro, EndeavourOS

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-bin-2.6.0-1-x86_64.pkg.tar.zst
sudo pacman -U ./archon-bin-2.6.0-1-x86_64.pkg.tar.zst
archon --version
```

Le paquet `archon-bin` installe le programme dans `/opt/archon`, les commandes
dans `/usr/bin`, l'entrée de menu, les icônes et le type MIME `.archon` ;
pacman ajoute les dépendances (`libx11`, `libxft`, `libxss`, `fontconfig`).
Pour `archon extract` : `sudo pacman -S --needed libarchive 7zip unrar`
(dépendances optionnelles : RAR, ISO, archives chiffrées).
Le paquet n'est pas signé : le télécharger d'abord comme ci-dessus, car
`pacman -U <URL>` exige une signature `.sig`.
Pour le construire soi-même, par exemple sur aarch64, avec le
[`PKGBUILD`](arch/PKGBUILD) de ce dépôt (il télécharge l'archive Linux publiée
et vérifie son SHA-256) :

```sh
git clone https://github.com/baysiva/archon-releases.git
cd archon-releases/arch
makepkg -si
```

### Autres distributions (AppImage)

Fedora, openSUSE et toute distribution avec glibc 2.35+ : un seul fichier,
sans installation.

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-x86_64.AppImage
chmod +x ARCHON-2.6.0-x86_64.AppImage
./ARCHON-2.6.0-x86_64.AppImage                       # application de bureau
./ARCHON-2.6.0-x86_64.AppImage --cli --version       # ligne de commande
```

Sur arm64, prendre `ARCHON-2.6.0-aarch64.AppImage`. Sans FUSE (conteneur,
système minimal) : préfixer par `APPIMAGE_EXTRACT_AND_RUN=1`.

### Sans droits root (.tar.gz)

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-2.6.0-linux-x86_64.tar.gz
tar -xzf archon-2.6.0-linux-x86_64.tar.gz
./archon-2.6.0-linux-x86_64/install.sh              # dans ~/.local ; --prefix DIR pour changer
archon --version
```

Ajouter `~/.local/bin` au `PATH` si la commande `archon` n'est pas trouvée.
Installation pour tout le système : `sudo ./archon-2.6.0-linux-x86_64/install.sh --prefix /usr/local`.

---

## Windows

| Fichier | Usage | Taille |
| --- | --- | ---: |
| [`ARCHON-2.6.0-windows-x64-setup.exe`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-windows-x64-setup.exe) | Installateur, Windows 10 et 11 x64 | 13,7 Mo |
| [`ARCHON-2.6.0-windows-x64.zip`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-windows-x64.zip) | Version portable, sans installation | 17,6 Mo |

Télécharger l'installateur et le lancer, ou depuis PowerShell :

```powershell
Invoke-WebRequest -Uri https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-windows-x64-setup.exe -OutFile ARCHON-setup.exe
Get-FileHash .\ARCHON-setup.exe -Algorithm SHA256      # comparer avec SHA256SUMS.txt
.\ARCHON-setup.exe
```

Installation par utilisateur, sans droits administrateur : menu Démarrer,
association `.archon`, « Compresser avec ARCHON » dans le menu contextuel et,
en option, la commande `archon` dans le `PATH`. L'installateur n'est pas
signé : dans SmartScreen, choisir « Informations complémentaires » puis
« Exécuter quand même ».

Version portable :

```powershell
Invoke-WebRequest -Uri https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-windows-x64.zip -OutFile ARCHON.zip
Expand-Archive ARCHON.zip -DestinationPath .
.\ARCHON-2.6.0\archon.exe --version                     # ligne de commande
.\ARCHON-2.6.0\archon-desktop.exe                       # application de bureau
```

---

## macOS

| Fichier | Mac | Taille |
| --- | --- | ---: |
| [`ARCHON-2.6.0-macos-arm64.dmg`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-macos-arm64.dmg) | Apple Silicon (M1 à M4), macOS 11+ | 18,1 Mo |
| [`ARCHON-2.6.0-macos-x86_64.dmg`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-macos-x86_64.dmg) | Intel, macOS 10.15+ | 18,1 Mo |

Ouvrir le `.dmg` et glisser ARCHON dans Applications, ou depuis le Terminal
(remplacer `arm64` par `x86_64` sur un Mac Intel) :

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.6.0/ARCHON-2.6.0-macos-arm64.dmg
hdiutil attach -nobrowse -mountpoint /tmp/archon-dmg ARCHON-2.6.0-macos-arm64.dmg
cp -R /tmp/archon-dmg/ARCHON.app /Applications/
hdiutil detach /tmp/archon-dmg
/Applications/ARCHON.app/Contents/MacOS/archon --version
sudo ln -sf /Applications/ARCHON.app/Contents/MacOS/archon /usr/local/bin/archon   # commande archon
```

L'application n'est pas notariée : au premier lancement depuis le Finder,
Réglages Système › Confidentialité et sécurité › « Ouvrir quand même »
(macOS 15), ou clic droit › « Ouvrir » (versions antérieures). Si macOS
indique que l'application est endommagée :

```sh
xattr -dr com.apple.quarantine /Applications/ARCHON.app
```

> [!NOTE]
> Les builds macOS sont expérimentaux : ils sont produits par compilation
> croisée et n'ont pas encore été validés sur un Mac physique. Vos retours sont
> les bienvenus dans les [issues](https://github.com/baysiva/archon-releases/issues).

---

## Docker

| Fichier | Image | Taille |
| --- | --- | ---: |
| [`archon-2.6.0-docker-full-amd64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-2.6.0-docker-full-amd64.tar.gz) | `archon:2.6.0-full`, amd64, HTTPS | 44,7 Mo |

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-2.6.0-docker-full-amd64.tar.gz
docker load -i archon-2.6.0-docker-full-amd64.tar.gz               # image archon:2.6.0-full
docker run -d --name archon -p 8443:8443 -v archon-data:/data archon:2.6.0-full
docker exec archon cat /data/.archon-tls/ca.pem > archon-ca.pem
curl --cacert archon-ca.pem https://localhost:8443/v1/health        # {"status": "ok", "version": "2.6.0"}
```

L'image sert l'API et l'interface web en **HTTPS sur 8443**, avec une autorité
de certification locale créée au premier démarrage. Elle tourne sans
privilèges (uid 10001) et garde ses données dans le volume `/data`. Le service
est ouvert par défaut ; avant de l'exposer, le lancer plutôt avec les clés
d'API :

```sh
docker rm -f archon
docker run -d --name archon -p 8443:8443 -v archon-data:/data -e ARCHON_AUTH=api-keys archon:2.6.0-full
docker exec archon archon service add-key alice                     # affiche la clé une seule fois
```

Puis, depuis n'importe quel poste où ARCHON est installé :

```sh
archon login https://localhost:8443 --ca-file archon-ca.pem        # demande la clé, enregistre le profil
archon store sauvegarde.tar && archon list
```

Les options du service passent par des variables `ARCHON_*`, par exemple
`-e ARCHON_AUTH=oidc -e ARCHON_OIDC_ISSUER=… -e ARCHON_OIDC_CLIENT_ID=archon`
(voir [OpenID Connect](#administrateurs-et-openid-connect)).
La ligne de commande est aussi disponible dans l'image :
`docker run -i --rm archon:2.6.0-full compress - -o - < fichier > fichier.archon`.

---

## Python

Pour toute plateforme avec Python 3.11 ou plus récent. Ces fichiers contiennent
l'édition **full** ; les éditions plus légères sont listées dans
[Éditions](#éditions).

| Fichier | Usage | Taille |
| --- | --- | ---: |
| [`archon_engine-2.6.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_engine-2.6.0-py3-none-any.whl) | Paquet pip | 0,5 Mo |
| [`archon-full-2.6.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-full-2.6.0.pyz) | Application en un seul fichier | 0,5 Mo |

### Wheel dans un venv

Kali et Debian protègent le Python du système (PEP 668) : `pip install` y est
refusé hors d'un environnement virtuel.

Linux et macOS :

```sh
sudo apt install python3-venv          # Kali, Debian, Ubuntu uniquement
python3 -m venv ~/.venvs/archon
~/.venvs/archon/bin/pip install https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_engine-2.6.0-py3-none-any.whl
~/.venvs/archon/bin/archon --version
```

Windows (PowerShell) :

```powershell
py -m venv $HOME\venvs\archon
& $HOME\venvs\archon\Scripts\pip.exe install https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_engine-2.6.0-py3-none-any.whl
& $HOME\venvs\archon\Scripts\archon.exe --version
```

pip installe aussi Click et, avant Python 3.14, `backports.zstd`.

### Fichier unique .pyz

Une seule application, Click inclus :

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-full-2.6.0.pyz
python3 archon-full-2.6.0.pyz --version
```

Le `.pyz` n'embarque aucun module compilé : sous Python 3.14 il utilise le zstd
intégré ; avant 3.14, `backports.zstd` s'il est installé, sinon il écrit en zlib
et refuse les archives zstd avec un message explicite.

---

## SDK web (JavaScript et TypeScript)

Pour intégrer ARCHON dans une application : envoi de fichiers, liste, lecteur
et décompression dans le navigateur. Types TypeScript inclus, aucune
dépendance.

| Fichier | Usage | Taille |
| --- | --- | ---: |
| [`archon-sdk-2.6.0.tgz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-sdk-2.6.0.tgz) | Paquet npm `@archon/sdk` | 59 ko |

```sh
npm install https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-sdk-2.6.0.tgz
```

Le paquet sert côté navigateur (React, Vue, Angular, Svelte, HTML simple) et
côté serveur (Node.js 18+, Deno, Bun) : `@archon/sdk` (client),
`@archon/sdk/elements` (composants web) et `@archon/sdk/codec` (format).
Chaque service ARCHON sert aussi ces fichiers sur `/sdk/`, sans installation.
Voir [Applications web et mobiles](#applications-web-et-mobiles-sdk).

---

## Utilisation

```console
┌──(kali㉿kali)-[~]
└─$ archon compress sources.tar
Compressed 2,590,720 -> 750,101 bytes; ratio 28.95%
Output: sources.tar.archon; time: 0.05s

┌──(kali㉿kali)-[~]
└─$ archon compress sources.tar -m boost -o sources-boost.tar.archon
Compressed 2,590,720 -> 615,123 bytes; ratio 23.74%
Output: sources-boost.tar.archon; time: 2.54s

┌──(kali㉿kali)-[~]
└─$ archon inspect sources-boost.tar.archon
ARCHON inspection
Blocks: 1
Original size: 2,590,720 bytes
Archive size: 615,123 bytes

┌──(kali㉿kali)-[~]
└─$ archon decompress sources-boost.tar.archon -o restaure.tar
Decompressed: restaure.tar (2,590,720 bytes)

┌──(kali㉿kali)-[~]
└─$ sha256sum sources.tar restaure.tar
a58556cebb282917ff692fd5816f5de2e7d49d5343a4175048a38058ecc9c70f  sources.tar
a58556cebb282917ff692fd5816f5de2e7d49d5343a4175048a38058ecc9c70f  restaure.tar
```

Progression en direct avec `--progress` (débit, ETA, ratio) :

```console
┌──(kali㉿kali)-[~]
└─$ archon compress sources.tar -m ultra --progress
compress 100.0% [########################] 2.5 MiB -> 678.4 KiB (26.8%) in 00:00, 6.1 MiB/s avg, 3 blocks
Compressed 2,590,720 -> 694,676 bytes; ratio 26.81%
Output: sources.tar.archon; time: 0.41s
```

Tubes Unix : `-` désigne stdin ou stdout, les messages passent sur stderr.

```sh
tar -c dossier | archon compress - -o dossier.tar.archon
archon decompress dossier.tar.archon -o - | tar -t
cat video.mp4 | archon compress - --workers 4 | archon decompress - --workers 4 > copie.mp4
archon stream video.mp4.archon --start 0 --end 1048576 > debut.bin      # plage d'octets décompressée
archon serve video.mp4.archon --port 8080                               # lecteur web avec recherche
```

Un dossier est compressé en TAR (`dossier.tar.archon`) ; sa décompression
restitue le TAR, sans extraction automatique.

### Service HTTPS et direct

```sh
archon service run --storage ./donnees --tls-auto --port 8443     # HTTPS, CA locale (openssl requis)
archon service run --storage ./donnees                            # HTTP sur 127.0.0.1:8080, interface web sur /

tail -f app.log | archon live publish app.log - --latency-ms 20 --record
archon live watch app.log -o -                                    # chaque bloc est vérifié
archon live link app.log --player                                 # lien expirant vers le lecteur web
ffmpeg -f v4l2 -i /dev/video0 -c:v libvpx -deadline realtime -f webm - | archon live publish camera.webm
archon channels                                                   # canaux en cours, spectateurs, débits
```

Les commandes client visent le profil courant (voir ci-dessous), sinon
`http://127.0.0.1:8080`. Pour une commande isolée : `-p NOM` (`--profile`), ou
`--url` avec `--api-key` et `--ca-file ./donnees/.archon-tls/ca.pem`
(variables `ARCHON_URL`, `ARCHON_API_KEY`, `ARCHON_CA_FILE`).

## Archives zip, rar, 7z et autres

`archon extract` ouvre les archives créées par les autres outils et
`archon convert` les transforme en archive ARCHON vérifiée. Le format est
reconnu par le contenu du fichier, pas par son extension. L'application de
bureau fait de même : déposer un `.zip`, `.rar` ou `.7z` choisit l'action
*Extraire*, et le mot de passe est demandé dans une fenêtre.

```console
┌──(kali㉿kali)-[~]
└─$ archon extract rapport.zip
Extracted: /home/kali/rapport (11 file(s), 260.2 KiB; ZIP via python)

┌──(kali㉿kali)-[~]
└─$ archon extract sauvegarde.part2.rar -o restaure
Extracted: restaure/sauvegarde (2 file(s), 5.2 KiB; RAR via libarchive 3.8.11)

┌──(kali㉿kali)-[~]
└─$ archon extract -l projet.7z
projet.7z: 7z (python)
        Size  Modified          Name
              2023-11-14 23:13  bin/
              2023-11-14 23:13  data/
              2023-11-14 23:13  docs/
              2023-11-14 23:13  emptydir/
           0  2023-11-14 23:13  docs/empty.txt
       3,300  2023-11-14 23:13  bin/prog
       2,048  2023-11-14 23:13  data/numbers.bin
         460  2023-11-14 23:13  docs/readme.txt
              2023-11-14 23:13  link (symbolic link)
4 file(s), 5,808 bytes (5.7 KiB)

┌──(kali㉿kali)-[~]
└─$ archon extract -t rapport.zip sauvegarde.part1.rar projet.7z
OK: rapport.zip (ZIP, 11 file(s), 260.2 KiB; python)
OK: sauvegarde.part1.rar (RAR, 2 file(s), 5.2 KiB; libarchive 3.8.11)
OK: projet.7z (7z, 4 file(s), 5.7 KiB; python)

┌──(kali㉿kali)-[~]
└─$ archon convert rapport.zip -m boost
Extracted 11 file(s), 260.2 KiB (ZIP via python); compressing...
Compressed directory: /home/kali/rapport.tar.archon
Decompression returns a TAR file; members are never extracted automatically.
Converted: rapport.zip (99.8 KiB) -> /home/kali/rapport.tar.archon (79.5 KiB, 79.7% of the original archive)

┌──(kali㉿kali)-[~]
└─$ archon extract --backends
python             zip, tar, gz, bz2, xz, lzma, zst, 7z (LZMA, LZMA2, Deflate, BZip2)
libarchive 3.8.11  rar, rar5, 7z, zip (AES), cab, iso, xar, cpio, ar, lha, Z, lz4...
```

| Commande | Effet |
| --- | --- |
| `archon extract ARCHIVE… [-o DOSSIER]` | Extrait chaque archive ; plusieurs éléments vont dans un dossier à son nom (`photos.zip` → `photos/`) |
| `archon extract -l ARCHIVE` | Liste le contenu sans rien écrire (`*` = chiffré) |
| `archon extract -t ARCHIVE…` | Lit et vérifie tout sans rien écrire ; code de sortie 1 si une archive échoue |
| `archon extract -p MOT_DE_PASSE` | Archives chiffrées ; ou `ARCHON_ARCHIVE_PASSWORD`, sinon demandé sans écho sur un terminal |
| `archon extract --json` / `--overwrite` | Un rapport JSON par archive / remplace un fichier du même nom |
| `archon extract --backends` | Ce que cette installation sait ouvrir |
| `archon convert ARCHIVE [-m boost]` | Réempaquette en `.tar.archon` vérifié ; l'archive d'origine reste |

- **Formats** : zip (ZipCrypto et AES), RAR 4 et 5, 7z, tar, `.tar.gz`, `.tar.bz2`,
  `.tar.xz`, `.tar.zst`, `.gz`, `.bz2`, `.xz`, `.zst` seuls, ISO, CAB, xar, cpio,
  ar, lha…
- **Volumes** : `film.part1.rar`…, `film.rar` + `film.r00`…, `sauvegarde.7z.001`,
  `archive.zip.001` ; donner n'importe quel volume du jeu. Un volume manquant
  est une erreur, jamais un fichier tronqué.
- **Moteurs**, essayés dans cet ordre : Python seul (zip, tar, gz, bz2, xz, zst,
  7z LZMA/LZMA2, sans rien installer) ; **libarchive** (RAR, 7z PPMd, zip AES,
  ISO, CAB… : fournie par macOS et Windows 10+, installée avec le `.deb`) ;
  puis 7-Zip ou unrar pour les RAR et 7z **chiffrées**. Quand rien ne sait
  ouvrir une archive, le message dit quoi installer.

| Système | Pour tout ouvrir |
| --- | --- |
| Kali, Parrot, Debian, Ubuntu | `sudo apt install 7zip unrar` (libarchive vient avec le `.deb`) |
| Arch, BlackArch, Manjaro | `sudo pacman -S --needed libarchive 7zip unrar` |
| macOS | `brew install sevenzip` (libarchive est fournie par le système) |
| Windows | `winget install 7zip.7zip` (libarchive est fournie par Windows 10+) |

`unrar` est dans la section *non-free* de Debian et *multiverse* d'Ubuntu
(déjà activées sur Kali).

Les images Docker restent légères, sans libarchive : elles extraient zip, tar,
gz, bz2, xz, zst et 7z LZMA/LZMA2. Pour un RAR, utiliser `archon extract` sur
la machine.

## Ligne de commande ARCHON

Un service ARCHON est un coffre d'archives vérifiables. On s'y connecte une
fois (un **profil** par service), puis on **stocke**, **restaure**, liste,
**transfère** et partage des fichiers. La compression a lieu **sur votre
machine** avant l'envoi, et chaque bloc reçu est **vérifié localement** avant
d'être écrit.

```console
┌──(kali㉿kali)-[~]
└─$ echo "$ARCHON_KEY" | archon login https://localhost:8443 --name labo --api-key-stdin --ca-file archon-ca.pem
Logged in to https://localhost:8443 as 'alice'
Profile 'labo' saved, now the current profile

┌──(kali㉿kali)-[~]
└─$ archon store sources.tar -m boost
sources.tar: 1.7 MiB -> 436.7 KiB (25.1%), 1 block, created on https://localhost:8443 (profile labo) in 1.7s

┌──(kali㉿kali)-[~]
└─$ archon list
NAME          SIZE      STORED      RATIO   BLOCKS   MODIFIED
sources.tar   1.7 MiB   436.7 KiB   25.1%   1        just now

┌──(kali㉿kali)-[~]
└─$ archon restore sources.tar -o restaure.tar
sources.tar: 1.7 MiB -> restaure.tar (every block verified here) in 0.1s

┌──(kali㉿kali)-[~]
└─$ archon link sources.tar --ttl 1h
https://localhost:8443/v1/files/sources.tar?account=alice&expires=1796016891&signature=LPRM164q…
Valid until 2026-11-30 06:34; anyone with this link can read 'sources.tar'.

┌──(kali㉿kali)-[~]
└─$ archon usage
ACCOUNT   FILES   SIZE      STORED      SAVED             QUOTA       USE%
alice     1       1.7 MiB   436.7 KiB   1.3 MiB (74.9%)   unlimited   -

┌──(kali㉿kali)-[~]
└─$ archon store journal.log --background
journal.log: 3.9 MiB received by https://localhost:8443 (profile labo) in 0.1s; compressing in the background as job_tojutEXOMgb7yEBe
Follow it: archon jobs wait job_tojutEXOMgb7yEBe

┌──(kali㉿kali)-[~]
└─$ archon jobs
ID                     NAME          STATUS   PROGRESS   SIZE      STORED    CREATED
job_tojutEXOMgb7yEBe   journal.log   done     100%       3.9 MiB   2.9 MiB   just now

┌──(kali㉿kali)-[~]
└─$ archon version
Client:
 Version:     2.6.0
 Edition:     full (archon-engine)
 Python:      3.11.18
 OS/Arch:     linux/x86_64

Server: https://localhost:8443 (profile labo)
 Version:     2.6.0
 Protocol:    archon-v2
 Edition:     full
```

| Commande | Effet |
| --- | --- |
| `archon login URL` / `archon logout` | Vérifie l'accès et enregistre le service comme profil / oublie sa clé |
| `archon profile list\|use\|add\|show\|inspect\|remove` | Plusieurs services : labo, prod, sauvegarde… ; `-p NOM` pour une seule commande |
| `archon store FICHIER\|DOSSIER\|- [NOM]` | Compresse ici puis stocke ; un dossier part en TAR, `-` lit stdin |
| `archon store … --background` / `archon jobs` | Envoi immédiat, compression ensuite par le service ; `jobs list\|show\|wait\|cancel` |
| `archon restore NOM [-o FICHIER\|-]` | Télécharge, vérifie chaque bloc, écrit atomiquement |
| `archon list [MOTIF…]` / `archon delete NOM…` | Liste (`-q`, `--json`, `-s size\|time\|ratio`) et suppression |
| `archon transfer SOURCE DEST` | `:NOM` = service courant, `prod:NOM` = autre profil ; entre deux services, sans recompression |
| `archon link NOM --ttl 1d [--player]` | Lien signé et expirant vers le fichier ou le lecteur web, sans compte |
| `archon usage` / `status` / `version` | Espace économisé et quota / modes, codecs, limites / versions client et serveur |
| `archon channels` / `archon live` | Canaux en direct / `publish`, `watch`, `link`, `list`, `info`, `stop` |
| `archon token create\|list\|revoke` | Jetons limités pour les applications (voir [Applications](#applications-web-et-mobiles-sdk)) |
| `archon verify ARCHIVE\|:NOM` | Contrôle complet ; code de sortie non nul si corrompu |
| `archon completion bash\|zsh\|fish` | Complétion des commandes, profils et fichiers distants |
| `archon compress` / `decompress` | Archive locale, sans service |

**Profils.** `archon login` enregistre l'URL, le compte, la clé d'API et le
certificat d'autorité dans `~/.config/archon/contexts.json` sous Linux (droits
`600` ; autre emplacement avec `ARCHON_CLIENT_CONFIG`).
Ordre de résolution : `--url`, `-p/--profile`, `ARCHON_URL`, `ARCHON_PROFILE`,
profil courant, puis `http://127.0.0.1:8080`. La clé d'`ARCHON_API_KEY`
n'est jamais envoyée à un profil enregistré qui a la sienne.

**Usages avancés :**

```sh
# Sauvegarde de base de données en flux, sans fichier intermédiaire
pg_dump -Fc ma_base | archon store - "ma_base-$(date +%F).dump" -m boost

# Sauvegarde nocturne vérifiée (cron) : échec visible si l'archive est corrompue
tar -C /etc -c . | archon -p sauvegarde store - "etc-$(date +%F).tar" && \
    archon -p sauvegarde verify -q ":etc-$(date +%F).tar"

# Réplication d'un service à l'autre (les blocs sont revérifiés au passage)
archon transfer labo:rapport.pdf prod:

# Lien de téléchargement temporaire, sans compte pour le destinataire
archon link rapport.pdf --ttl 1d

# Gros fichier depuis un poste lent : envoi brut, compression boost par le service
archon store capture.pcap -m boost --background && archon jobs wait $(archon jobs list -q)

# Scripts et CI : sorties JSON et noms seuls
archon list --json | jq -r '.files[] | select(.stored_size < .size / 2) | .name'   # gain de plus de 50 %
archon list -q 'logs-*' | xargs archon delete

# Volume Docker vers ARCHON
docker run --rm -v donnees:/d alpine tar -C /d -c . | archon store - donnees.tar
```

Les noms de la 2.4 (`push`, `pull`, `ls`, `rm`, `cp`, `share`, `df`, `info`,
`ps`, `context`, `-c`) et `archon remote …` restent acceptés, avec un
avertissement, jusqu'à ARCHON 3.0 : les scripts existants fonctionnent sans
changement.

## Stockage S3 et emplacements

Les archives vont dans un ou plusieurs *espaces de stockage* : un dossier
(disque, NAS monté) ou un stockage d'objets compatible S3 : AWS S3, MinIO,
Ceph, Garage, SeaweedFS, Scaleway, OVHcloud, Wasabi, Backblaze B2, Cloudflare
R2… Des règles choisissent l'espace d'un nouveau fichier selon son compte, son
nom ou son type ; la lecture trouve un fichier où qu'il soit, et une migration
vérifiée déplace les fichiers existants.

```sh
export AWS_ACCESS_KEY_ID=… AWS_SECRET_ACCESS_KEY=…          # ou ARCHON_STORE_MEDIAS_*
archon service storage add medias "s3://archon-medias?endpoint=https://minio.exemple.fr:9000" \
    --create-bucket --default --storage /srv/archon
archon service storage route add nas --account "equipe-*" --storage /srv/archon
archon service storage test medias --storage /srv/archon     # écriture, lecture partielle, suppression
archon service storage migrate --apply --storage /srv/archon
archon service storage paths --state-dir /var/lib/archon --storage /srv/archon   # bases du service
archon service storage show --storage /srv/archon
```

Les mêmes réglages existent dans la console web (*Administration › Stockage*,
appliqués sans redémarrage) et dans le code Python (`create_app(stores=…,
routes=…)`). Avec `redirect=true`, un téléchargement d'archive peut être
redirigé vers une URL présignée : le client lit directement le bucket.

## Administrateurs et OpenID Connect

Trois façons de contrôler l'accès au service et à sa console web :

- `--auth none` (défaut) : un seul espace partagé, pour un usage local ;
- `--auth api-keys` : chaque compte a sa clé `ark_…` et son espace isolé ;
- `--auth oidc` : connexion par le fournisseur d'identité de l'organisation
  (Keycloak, Authentik, Microsoft Entra ID, Google, Auth0…). La console
  redirige vers sa page de connexion (PKCE), les applications envoient un
  jeton d'accès du même fournisseur, et les clés `ark_…` restent valables pour
  les comptes techniques.

```sh
export ARCHON_OIDC_CLIENT_SECRET="$SECRET_CLIENT"
archon service run --storage /srv/archon --tls-auto --auth oidc \
    --oidc-issuer https://sso.exemple.fr/realms/entreprise --oidc-client-id archon \
    --admin-role archon-admin --console-access admins
archon service audit --storage /srv/archon          # connexions, refus, clés, fichiers, liens
```

Les administrateurs sont choisis par compte (`--admin`), rôle (`--admin-role`),
groupe (`--admin-group`) ou e-mail (`ARCHON_OIDC_ADMIN_EMAILS`) ;
`--console-access admins` leur réserve la console. La page *Administration* montre qui est administrateur et pourquoi,
les identités connectées, les clés d'API, les espaces de stockage et le journal
d'audit.

## Applications web et mobiles (SDK)

Une application peut laisser ses utilisateurs **envoyer** leurs fichiers
directement à ARCHON, puis les **lister** et les **lire** dans sa propre
interface. Sa clé d'API reste sur son serveur : pour chaque utilisateur, ce
serveur crée un **jeton d'intégration** court et limité (droits, motif de noms,
types de médias, taille, durée, origines web), révocable à tout moment.

```sh
archon service run --auth api-keys --storage /srv/archon --cors https://app.exemple.fr \
    --webhook-url https://app.exemple.fr/webhooks/archon     # secret : ARCHON_WEBHOOK_SECRET
TOKEN=$(archon token create --name 'user-42-*' --media 'video/*' \
    -s upload -s read -s list --max-size 2G --processing background --ttl 15m)
curl -T clip.mp4 -H "Authorization: Bearer $TOKEN" "$ARCHON_URL/v1/files/user-42-clip.mp4?background=1"
archon token list ; archon token revoke "$TOKEN"
```

La compression se choisit par envoi ou s'impose par jeton : **en
arrière-plan** (réponse `202` immédiate, puis tâche à suivre ou webhook
`job.completed` signé HMAC-SHA256), **par le service pendant l'envoi**, ou
**dans le navigateur** (seule l'archive voyage). Côté page web, trois
composants suffisent :

```html
<script type="module" src="https://archon.exemple.fr/sdk/archon-elements.js"></script>
<archon-uploader server="https://archon.exemple.fr" token-url="/api/archon-token"
                 compression="background" prefix="user-42-" accept="video/*" multiple wait></archon-uploader>
<archon-files server="https://archon.exemple.fr" token-url="/api/archon-token"
              pattern="user-42-*" player="lecteur"></archon-files>
<archon-player id="lecteur" server="https://archon.exemple.fr" token-url="/api/archon-token"
               controls download></archon-player>
```

Côté serveur (Node.js, Deno, Bun), le même paquet crée les jetons :

```js
import { ArchonClient } from "@archon/sdk";
const archon = new ArchonClient({ server: process.env.ARCHON_URL, apiKey: process.env.ARCHON_API_KEY });
const { token } = await archon.createToken({
  scopes: ["upload", "read", "list"], names: [`user-${user.id}-*`],
  maxBytes: 2 * 1024 ** 3, processing: "background", ttl: 900,
});
```

L'affichage reste celui de l'application : variables CSS, `::part()`, slots,
mode `unstyled`, libellés, fonctions activées ou non, événements
(`archon-progress`, `archon-uploaded`…) et contrôles maison. Les autres
plateformes utilisent l'API HTTP :

| Plateforme | Intégration |
| --- | --- |
| Navigateur : HTML, React, Vue, Angular, Svelte | composants `<archon-*>` ou client `@archon/sdk` |
| Node.js, Deno, Bun | `@archon/sdk` (jetons, envois, tâches) |
| Python : Flask, Django, FastAPI | `ArchonClient.create_token`, `upload(background=True)` (wheel ARCHON) |
| Flutter / Dart, React Native | API HTTP avec jeton ; lecture par `?token=` dans le lecteur vidéo natif |
| Swift (iOS, macOS), Kotlin (Android) | API HTTP avec jeton (`URLSession`, OkHttp) |
| Java, Go, Rust, C# / .NET, PHP, Ruby, C++ | API HTTP : création de jetons et vérification des webhooks |

La console web (*Intégration et API › Applications et SDK*) crée les jetons,
suit les tâches, montre les webhooks et génère le code des composants avec un
aperçu réel.

## Commandes

```console
┌──(kali㉿kali)-[~]
└─$ archon --help
Usage: archon [OPTIONS] COMMAND [ARGS]...

  ARCHON lossless compression and streaming.

  Everyday use:
    archon login https://archon.example.com     save a service as a profile
    archon store FILE / restore NAME            compress and store / fetch, verify, restore
    archon list / delete NAME                   stored files
    archon transfer FILE :  /  prod:NAME .      between this machine and services
    archon link NAME --ttl 1d                   signed link without credentials
    archon token create --name 'user-42-*'      scoped token for an application
    archon store FILE --background / jobs       compressed later by the service
    archon usage / status / version / channels  space saved, service, versions, live
    archon verify ARCHIVE|:NAME                 full integrity check (exit status)

Options:
  -V, --version       Show the version and exit.
  -p, --profile TEXT  Service profile for this command (env ARCHON_PROFILE;
                      see 'archon profile list')
  --url TEXT          Service URL; overrides profiles (env ARCHON_URL;
                      default: current profile, else http://127.0.0.1:8080)
  --api-key TEXT      API key (default: the profile's, or ARCHON_API_KEY with
                      --url/ARCHON_URL)
  --ca-file FILE      Also trust this CA (e.g. the service's ca.pem) for https
                      URLs (default: the profile's, or ARCHON_CA_FILE)
  --help              Show this message and exit.

Commands:
  benchmark   Benchmark and verify compression/decompression.
  channels    List your live channels: viewers, rates, ratio, state.
  compare     Compare seeded data and optional FILES against stdlib...
  completion  Print the shell completion script.
  compress    Compress a file, directory (restores as TAR) or - (stdin).
  convert     Re-pack zip, rar, 7z, tar.gz...
  decompress  Decompress an archive (or - for stdin) to a file or stdout.
  delete      Delete stored files; prints each deleted name.
  desktop     Open the desktop application, optionally with PATHS queued.
  edition     Show the installed edition and the features it includes.
  extract     Extract archives made by other tools: zip, rar, 7z, tar...
  index       Fully verify an archive and atomically build an optional...
  inspect     Validate and inspect a container, or describe a stored file...
  jobs        Background uploads: the service compresses them after...
  link        Print a signed link to NAME that works without credentials...
  list        List stored files; PATTERNS are wildcards such as '*.mp4'.
  live        Live streaming: publish a stream, watch it as it is produced.
  login       Check access to a service and save it as a profile.
  logout      Forget the API key saved for a profile (default: the...
  profile     Manage named services (profiles): URL, API key and CA...
  remote      Use a remote ARCHON service (compression and verification...
  restore     Fetch NAME, verify every block here and restore it atomically.
  serve       Serve a player page (/), seekable media with HTTP Range...
  service     HTTP service: REST API v1, optional web UI, optional accounts.
  status      Describe the service: version, modes, codecs, limits and...
  store       Compress SOURCE here and store it on the service.
  stream      Write decompressed bytes to stdout (errors go to stderr).
  token       Integration tokens: scoped, expiring credentials for...
  transfer    Transfer files between this machine and services, or...
  usage       Show the space used and saved on the service, and the quota.
  verify      Check archives completely: every block checksum and the...
  version     Show client, platform and server versions.
```

**Fichiers locaux**

| Commande | Rôle |
| --- | --- |
| `compress` | Compresse un fichier, un dossier (restitué en TAR) ou `-` (stdin) |
| `decompress` | Vérifie et décompresse une archive vers un fichier ou stdout |
| `extract` | Extrait les archives d'autres outils : zip, rar, 7z, tar.gz, iso… (`-l`, `-t`, `-p`, `--json`) |
| `convert` | Réempaquette une archive zip, rar, 7z… en `.tar.archon` vérifié |
| `verify` | Contrôle complet d'archives locales ou stockées (`:NOM`) ; `-q` : code de sortie seul |
| `inspect` | Valide une archive et affiche ses blocs et ses tailles (`:NOM` : fichier stocké) |
| `stream` | Écrit une plage décompressée (`--start`, `--end`) sur stdout |
| `index` | Vérifie toute l'archive et crée un index de lecture partielle (`.aidx`) |
| `serve` | Lecteur web local : page `/`, média avec HTTP Range `/media`, `/stream`, `/info` |

**Services**

| Commande | Rôle |
| --- | --- |
| `login` / `logout` | Vérifie l'accès à un service et l'enregistre comme profil / oublie sa clé |
| `profile` | `list`, `use`, `add`, `show`, `inspect`, `remove` : plusieurs services nommés |
| `store` / `restore` | Compresse ici et stocke (`--background` : par le service) / télécharge et vérifie chaque bloc ici |
| `list` / `delete` | Liste (`-q`, `--json`, `-s size\|time\|ratio`, motifs) / supprime |
| `transfer` | Entre cette machine et des services, ou entre deux services |
| `link` | Lien signé et expirant (`--ttl 1h`, `1d`…) utilisable sans compte |
| `usage` / `status` / `version` | Espace et gain / limites, modes, codecs / versions client et serveur |
| `channels` / `live` | Canaux en direct / `publish`, `watch`, `link`, `list`, `info`, `stop` |
| `token` / `jobs` | Jetons d'intégration / envois en arrière-plan (`list`, `show`, `wait`, `cancel`) |
| `service` | Service HTTP(S) : `run`, `add-key`, `list-keys`, `revoke-key`, `storage`, `audit`, `tls`, `health` |
| `remote` | Ancienne interface client (`upload`, `download`, `list`, `link`, `delete`), toujours acceptée |

**Outils**

| Commande | Rôle |
| --- | --- |
| `benchmark` | Mesure et vérifie un aller-retour complet sur un fichier |
| `compare` | Compare ARCHON aux codecs de la bibliothèque standard |
| `desktop` | Ouvre l'application de bureau, avec des fichiers en attente (`--self-test` : contrôle) |
| `edition` | Affiche l'édition installée et ses fonctions |
| `completion` | Script de complétion `bash`, `zsh` ou `fish` : `source <(archon completion bash)` |

Options principales de `compress` et `decompress` :

| Option | Effet |
| --- | --- |
| `-o, --output FICHIER` | Fichier de sortie, ou `-` pour stdout |
| `-m, --mode MODE` | `fast`, `balanced` (défaut), `ultra` ou `boost` |
| `--codec CODEC` | `auto` (défaut), `zstd`, `zlib` ou `lzma` |
| `--block-size OCTETS` | Taille des blocs, jusqu'à 8 Mio |
| `--workers N` | Cœurs utilisés (défaut : `min(processeurs, 8)`, ou `ARCHON_MAX_THREADS`) |
| `--progress / --no-progress` | Progression, débit et ETA sur stderr |
| `--max-output-bytes`, `--max-blocks`, `--max-processing-seconds` | Limites de décompression (données non fiables) |

## Modes de compression

| Mode | Codec | Usage conseillé |
| --- | --- | --- |
| `fast` | zstd 1 (zlib 1) | Transferts et direct : vitesse maximale |
| `balanced` | zstd 6 (zlib 6) | Défaut : bon compromis taille / vitesse |
| `ultra` | zstd 17 (zlib 9) | Archives plus petites, décompression toujours rapide |
| `boost` | lzma (xz 9e), filtre choisi par bloc, blocs de 8 Mio | Taille minimale : sauvegardes, archivage, distribution |

Aucun mode ne change la fidélité : la décompression restitue toujours les
octets d'origine et n'a besoin d'aucune option. Un bloc déjà compressé (vidéo,
JPEG, archive) est détecté et stocké brut, sans compression inutile.

## Éditions

Quatre éditions emboîtées : chacune contient la précédente. Une seule édition
par environnement Python. Les installateurs, les paquets Linux et l'image
Docker contiennent l'édition **full**.

| Édition | Contenu | Wheel | Application `.pyz` |
| --- | --- | --- | --- |
| **core** | Compression et décompression : bibliothèque, CLI, lecteur local | [`archon_core-2.6.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_core-2.6.0-py3-none-any.whl) | [`archon-core-2.6.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-core-2.6.0.pyz) |
| **transfer** | + service HTTP(S), client, comptes, OpenID Connect, quotas, liens signés, stockage S3, jetons, webhooks, SDK web, interface web | [`archon_transfer-2.6.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_transfer-2.6.0-py3-none-any.whl) | [`archon-transfer-2.6.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-transfer-2.6.0.pyz) |
| **live** | + streaming en direct : canaux, spectateurs tardifs, reprise, enregistrement | [`archon_live-2.6.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_live-2.6.0-py3-none-any.whl) | [`archon-live-2.6.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-live-2.6.0.pyz) |
| **full** | + application de bureau, outils comparatifs, image Docker HTTPS | [`archon_engine-2.6.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon_engine-2.6.0-py3-none-any.whl) | [`archon-full-2.6.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.6.0/archon-full-2.6.0.pyz) |

`archon edition` indique l'édition installée et ses fonctions.

## Performances

Mesure sur 41 fichiers réels (764 Mo : textes, journaux, JSON, code,
exécutables, base SQLite, audio, images, vidéo, archives, données
aléatoires), 16 fils, ligne de commande, Intel i7-11850H bridé à 1,3 GHz.
Taille en pourcentage de l'original (plus bas = mieux) ; débits en Mo/s.

| Outil | Tout le corpus | Texte et binaire | Compression | Décompression |
| --- | ---: | ---: | ---: | ---: |
| **ARCHON boost** | **41,86 %** | **25,53 %** | 2,2 | 51 |
| 7-Zip `-mx5` | 42,50 % | 26,38 % | 2,4 | 34 |
| xz `-9e` | 42,70 % | 26,64 % | 0,8 | 47 |
| zstd `-19` | 44,87 % | 29,43 % | 1,5 | 329 |
| ARCHON ultra | 46,68 % | 31,71 % | 21,8 | 87 |

- **Boost** donne les archives les plus petites mesurées sur ce corpus, devant
  7-Zip, xz et zstd -19, avec une compression lente : à réserver à
  l'archivage. Sur les fichiers compressibles, il descend à 25,5 % de la taille
  d'origine (journaux 3,1 %, base SQLite 11,3 %).
- **Balanced** (48,33 %) est plus compact que gzip -6 (49,81 %) et zstd -3
  (49,45 %), et compresse à 63 Mo/s sur 16 fils sur ce processeur bridé.
- **Moteur** : par la bibliothèque, sans démarrage de Python, ARCHON vérifie et
  décompresse à 290–310 Mo/s sur un fil et 660–730 Mo/s sur 16.
- **Limites** : en ligne de commande, le démarrage de Python (environ 0,14 s)
  domine sur les petits fichiers, et zstd ou lz4 restent bien plus rapides en
  décompression. Les fichiers déjà compressés (JPEG, MP4, ZIP) restent vers
  99 % avec tous les outils.

Toutes les restitutions ont été vérifiées octet par octet (SHA-256).

## Intégrité et sécurité

- Chaque bloc porte un SHA-256, vérifié avant que ses octets ne soient écrits.
  Une archive corrompue est refusée et aucun fichier partiel n'est laissé.
- Pour des archives d'origine inconnue, `--max-output-bytes`, `--max-blocks`
  et `--max-processing-seconds` bornent la décompression (protection contre
  les bombes de décompression).
- Un dossier est restitué sous forme de TAR, jamais extrait automatiquement.
- `archon extract` écrit dans un dossier temporaire puis publie le résultat
  d'un coup : noms en `..` et liens qui sortent de la destination refusés,
  fichiers spéciaux ignorés, bits setuid retirés, aucun écrasement sans
  `--overwrite` (un nom pris devient `nom (1)`).
- Les builds ne sont pas encore signés : vérifiez les sommes de contrôle.

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.6.0/SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt                  # Linux
shasum -a 256 ARCHON-2.6.0-macos-arm64.dmg                    # macOS : comparer avec SHA256SUMS.txt
```

```powershell
Get-FileHash .\ARCHON-2.6.0-windows-x64-setup.exe -Algorithm SHA256   # Windows
```

## Configuration requise

| Système | Format | Minimum |
| --- | --- | --- |
| Kali, Parrot, Debian, Ubuntu | `.deb` | x86_64 ou arm64, glibc 2.35+ : Kali Rolling, Debian 12+, Ubuntu 22.04+ |
| Arch, BlackArch, Manjaro, EndeavourOS | `pacman` | x86_64 (paquet) ; aarch64 avec le `PKGBUILD` |
| Autres distributions Linux | AppImage, `.tar.gz` | x86_64 ou arm64, glibc 2.35+ |
| Windows | `setup.exe`, `.zip` | Windows 10 ou 11, x64 |
| macOS | `.dmg` | 10.15+ sur Intel, 11+ sur Apple Silicon |
| Docker | image | amd64 ; port 8443 |
| Python | `.whl`, `.pyz` | Python 3.11+ ; zstd intégré à partir de 3.14 |

## Désinstallation

| Installé avec | Commande |
| --- | --- |
| `.deb` (Kali, Debian, Ubuntu) | `sudo apt remove archon` |
| `pacman` (Arch et dérivées) | `sudo pacman -R archon-bin` |
| AppImage | supprimer le fichier `.AppImage` |
| `.tar.gz` | `./archon-2.6.0-linux-x86_64/install.sh --uninstall` |
| Windows (installateur) | Paramètres › Applications › ARCHON › Désinstaller |
| Windows (portable) | supprimer le dossier `ARCHON-2.6.0` |
| macOS | `rm -rf /Applications/ARCHON.app` et, si créé, `sudo rm /usr/local/bin/archon` |
| Docker | `docker rm -f archon && docker volume rm archon-data` (supprime aussi les données) |
| Python | `rm -rf ~/.venvs/archon` |
| SDK web | `npm uninstall @archon/sdk` |
| Profils de la CLI et réglages du bureau | `archon profile remove NOM`, ou supprimer `~/.config/archon` (Linux), `~/Library/Application Support/archon` (macOS), `%APPDATA%\archon` (Windows) |

## Signaler un problème

Ouvrez une [issue](https://github.com/baysiva/archon-releases/issues) en
indiquant la sortie de `archon --version`, le système, la commande lancée et le
message d'erreur.

## Licence

ARCHON est distribué sous licence [GPL-3.0](LICENSE), **sans aucune
garantie**. Le code source Python d'ARCHON est inclus dans les paquets `.whl`
et `.pyz`.

<div align="center">

Développé par [ivan-14-dev](https://github.com/ivan-14-dev) · Publié par [BAYSIVA](https://github.com/baysiva)

</div>
