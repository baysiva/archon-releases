<div align="center">

```text
 █████╗ ██████╗  ██████╗██╗  ██╗ ██████╗ ███╗   ██╗
██╔══██╗██╔══██╗██╔════╝██║  ██║██╔═══██╗████╗  ██║
███████║██████╔╝██║     ███████║██║   ██║██╔██╗ ██║
██╔══██║██╔══██╗██║     ██╔══██║██║   ██║██║╚██╗██║
██║  ██║██║  ██║╚██████╗██║  ██║╚██████╔╝██║ ╚████║
╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝
   lossless block compression · transfer · live  v2.4.0
```

### Compression sans perte par blocs vérifiés · Transfert HTTPS · Streaming en direct

[![Version](https://img.shields.io/badge/version-2.4.0-2ea44f?style=for-the-badge)](https://github.com/baysiva/archon-releases/releases/tag/v2.4.0)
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
**[Python](#python)**

[Utilisation](#utilisation) •
[CLI façon Docker](#ligne-de-commande-façon-docker) •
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
[*] CLI         façon Docker : login, push, pull, ls, cp, share, df, ps, contextes
[*] Lecteur     décompression dans le navigateur (JavaScript, Service Worker)
[*] Bureau      application Windows · macOS · Linux, installateurs autonomes
```

```text
Outil         : ARCHON 2.4.0 (édition full)
Binaires      : archon (ligne de commande), archon-desktop (application)
Paquets       : archon (.deb) · archon-bin (pacman) · AppImage · .tar.gz
                setup.exe · .zip · .dmg · image Docker · .whl · .pyz
Architectures : x86_64 / amd64, arm64 / aarch64
Testé sur     : Kali GNU/Linux Rolling 2026.3, Arch Linux, Debian 12/13, Ubuntu 22.04/24.04
Licence       : GPL-3.0
```

## Téléchargements

Tous les fichiers sont sur la page
**[Releases › v2.4.0](https://github.com/baysiva/archon-releases/releases/tag/v2.4.0)**,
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

Sommes de contrôle de tous les fichiers :
[`SHA256SUMS.txt`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/SHA256SUMS.txt)
(voir [Intégrité et sécurité](#intégrité-et-sécurité)).

> [!TIP]
> **Nouveau en 2.4.0 : une ligne de commande façon Docker.** `archon login`
> enregistre un service une fois pour toutes, puis `archon push`, `pull`, `ls`,
> `rm`, `cp`, `share`, `df`, `info`, `version` et `ps` s'utilisent comme
> leurs équivalents Docker. Voir [CLI façon Docker](#ligne-de-commande-façon-docker).

---

## Linux

| Format | Distributions | x86_64 | arm64 / aarch64 |
| --- | --- | --- | --- |
| `.deb` | Kali, Parrot, Debian, Ubuntu | [`archon_2.4.0_amd64.deb`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_2.4.0_amd64.deb) · 21,6 Mo | [`archon_2.4.0_arm64.deb`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_2.4.0_arm64.deb) · 20,3 Mo |
| `pacman` | Arch, BlackArch, Manjaro, EndeavourOS | [`archon-bin-2.4.0-1-x86_64.pkg.tar.zst`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-bin-2.4.0-1-x86_64.pkg.tar.zst) · 31,7 Mo | [`PKGBUILD`](arch/PKGBUILD) (construction locale) |
| AppImage | toutes | [`ARCHON-2.4.0-x86_64.AppImage`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-x86_64.AppImage) · 31,4 Mo | [`ARCHON-2.4.0-aarch64.AppImage`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-aarch64.AppImage) · 30,4 Mo |
| `.tar.gz` | toutes, sans root | [`archon-2.4.0-linux-x86_64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-2.4.0-linux-x86_64.tar.gz) · 33,2 Mo | [`archon-2.4.0-linux-arm64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-2.4.0-linux-arm64.tar.gz) · 32,2 Mo |

Tous les formats Linux installent les commandes `archon` (ligne de commande)
et `archon-desktop` (application de bureau) et demandent glibc 2.35 ou plus
récente.

### Kali Linux, Parrot OS, Debian, Ubuntu

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_2.4.0_amd64.deb
sudo apt install ./archon_2.4.0_amd64.deb
archon --version                     # ARCHON 2.4.0 (full edition, archon-engine)
archon-desktop                       # application de bureau
```

Sur arm64, remplacer `amd64` par `arm64`. Le paquet installe le programme dans
`/opt/archon`, les commandes dans `/usr/bin`, une entrée dans le menu des
applications et le type MIME `.archon`. Le `./` devant le nom du fichier est
nécessaire : sans lui, `apt` cherche un paquet dans les dépôts.

### Arch Linux, BlackArch, Manjaro, EndeavourOS

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-bin-2.4.0-1-x86_64.pkg.tar.zst
sudo pacman -U ./archon-bin-2.4.0-1-x86_64.pkg.tar.zst
archon --version
```

Le paquet `archon-bin` installe le programme dans `/opt/archon`, les commandes
dans `/usr/bin`, l'entrée de menu, les icônes et le type MIME `.archon` ;
pacman ajoute les dépendances (`libx11`, `libxft`, `libxss`, `fontconfig`).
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
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-x86_64.AppImage
chmod +x ARCHON-2.4.0-x86_64.AppImage
./ARCHON-2.4.0-x86_64.AppImage                       # application de bureau
./ARCHON-2.4.0-x86_64.AppImage --cli --version       # ligne de commande
```

Sur arm64, prendre `ARCHON-2.4.0-aarch64.AppImage`. Sans FUSE (conteneur,
système minimal) : préfixer par `APPIMAGE_EXTRACT_AND_RUN=1`.

### Sans droits root (.tar.gz)

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-2.4.0-linux-x86_64.tar.gz
tar -xzf archon-2.4.0-linux-x86_64.tar.gz
./archon-2.4.0-linux-x86_64/install.sh              # dans ~/.local ; --prefix DIR pour changer
archon --version
```

Ajouter `~/.local/bin` au `PATH` si la commande `archon` n'est pas trouvée.
Installation pour tout le système : `sudo ./archon-2.4.0-linux-x86_64/install.sh --prefix /usr/local`.

---

## Windows

| Fichier | Usage | Taille |
| --- | --- | ---: |
| [`ARCHON-2.4.0-windows-x64-setup.exe`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-windows-x64-setup.exe) | Installateur, Windows 10 et 11 x64 | 13,0 Mo |
| [`ARCHON-2.4.0-windows-x64.zip`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-windows-x64.zip) | Version portable, sans installation | 16,4 Mo |

Télécharger l'installateur et le lancer, ou depuis PowerShell :

```powershell
Invoke-WebRequest -Uri https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-windows-x64-setup.exe -OutFile ARCHON-setup.exe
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
Invoke-WebRequest -Uri https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-windows-x64.zip -OutFile ARCHON.zip
Expand-Archive ARCHON.zip -DestinationPath .
.\ARCHON-2.4.0\archon.exe --version                     # ligne de commande
.\ARCHON-2.4.0\archon-desktop.exe                       # application de bureau
```

---

## macOS

| Fichier | Mac | Taille |
| --- | --- | ---: |
| [`ARCHON-2.4.0-macos-arm64.dmg`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-macos-arm64.dmg) | Apple Silicon (M1 à M4), macOS 11+ | 17,7 Mo |
| [`ARCHON-2.4.0-macos-x86_64.dmg`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-macos-x86_64.dmg) | Intel, macOS 10.15+ | 17,7 Mo |

Ouvrir le `.dmg` et glisser ARCHON dans Applications, ou depuis le Terminal
(remplacer `arm64` par `x86_64` sur un Mac Intel) :

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.4.0/ARCHON-2.4.0-macos-arm64.dmg
hdiutil attach -nobrowse -mountpoint /tmp/archon-dmg ARCHON-2.4.0-macos-arm64.dmg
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
| [`archon-2.4.0-docker-full-amd64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-2.4.0-docker-full-amd64.tar.gz) | `archon:2.4.0-full`, amd64, HTTPS | 44,2 Mo |

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-2.4.0-docker-full-amd64.tar.gz
docker load -i archon-2.4.0-docker-full-amd64.tar.gz               # image archon:2.4.0-full
docker run -d --name archon -p 8443:8443 -v archon-data:/data archon:2.4.0-full
docker exec archon cat /data/.archon-tls/ca.pem > archon-ca.pem
curl --cacert archon-ca.pem https://localhost:8443/v1/health        # {"status": "ok", "version": "2.4.0"}
```

L'image sert l'API et l'interface web en **HTTPS sur 8443**, avec une autorité
de certification locale créée au premier démarrage. Elle tourne sans
privilèges (uid 10001) et garde ses données dans le volume `/data`. Le service
est ouvert par défaut ; avant de l'exposer, le lancer plutôt avec les clés
d'API :

```sh
docker rm -f archon
docker run -d --name archon -p 8443:8443 -v archon-data:/data -e ARCHON_AUTH=api-keys archon:2.4.0-full
docker exec archon archon service add-key alice                     # affiche la clé une seule fois
```

Puis, depuis n'importe quel poste où ARCHON est installé :

```sh
archon login https://localhost:8443 --ca-file archon-ca.pem        # demande la clé, enregistre le contexte
archon push sauvegarde.tar && archon ls
```

La ligne de commande est aussi disponible dans l'image :
`docker run -i --rm archon:2.4.0-full compress - -o - < fichier > fichier.archon`.

---

## Python

Pour toute plateforme avec Python 3.11 ou plus récent. Ces fichiers contiennent
l'édition **full** ; les éditions plus légères sont listées dans
[Éditions](#éditions).

| Fichier | Usage | Taille |
| --- | --- | ---: |
| [`archon_engine-2.4.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_engine-2.4.0-py3-none-any.whl) | Paquet pip | < 0,4 Mo |
| [`archon-full-2.4.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-full-2.4.0.pyz) | Application en un seul fichier | < 0,4 Mo |

### Wheel dans un venv

Kali et Debian protègent le Python du système (PEP 668) : `pip install` y est
refusé hors d'un environnement virtuel.

Linux et macOS :

```sh
sudo apt install python3-venv          # Kali, Debian, Ubuntu uniquement
python3 -m venv ~/.venvs/archon
~/.venvs/archon/bin/pip install https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_engine-2.4.0-py3-none-any.whl
~/.venvs/archon/bin/archon --version
```

Windows (PowerShell) :

```powershell
py -m venv $HOME\venvs\archon
& $HOME\venvs\archon\Scripts\pip.exe install https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_engine-2.4.0-py3-none-any.whl
& $HOME\venvs\archon\Scripts\archon.exe --version
```

pip installe aussi Click et, avant Python 3.14, `backports.zstd`.

### Fichier unique .pyz

Une seule application, Click inclus :

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-full-2.4.0.pyz
python3 archon-full-2.4.0.pyz --version
```

Le `.pyz` n'embarque aucun module compilé : sous Python 3.14 il utilise le zstd
intégré ; avant 3.14, `backports.zstd` s'il est installé, sinon il écrit en zlib
et refuse les archives zstd avec un message explicite.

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
archon ps                                                         # canaux en cours, spectateurs, débits
```

Les commandes client visent le contexte courant (voir ci-dessous), sinon
`http://127.0.0.1:8080`. Pour une commande isolée : `--context NOM`, ou
`--url` avec `--api-key` et `--ca-file ./donnees/.archon-tls/ca.pem`
(variables `ARCHON_URL`, `ARCHON_API_KEY`, `ARCHON_CA_FILE`).

## Ligne de commande façon Docker

Depuis la 2.4.0, on travaille avec un service ARCHON comme avec un registre
Docker : on s'y connecte une fois, puis on pousse, récupère, liste et partage
des fichiers. La compression a lieu **sur votre machine** avant l'envoi, et
chaque bloc reçu est **vérifié localement** avant d'être écrit.

```console
┌──(kali㉿kali)-[~]
└─$ echo "$ARCHON_KEY" | archon login https://localhost:8443 --name labo --api-key-stdin --ca-file archon-ca.pem
Login Succeeded
Context 'labo': https://localhost:8443, account 'alice', now the current context

┌──(kali㉿kali)-[~]
└─$ archon push sources.tar -m boost
sources.tar: 3.4 MiB -> 697.7 KiB (20.3%), 1 block, created on https://localhost:8443 (context labo) in 3.6s

┌──(kali㉿kali)-[~]
└─$ archon ls
NAME          SIZE      STORED      RATIO   BLOCKS   MODIFIED
sources.tar   3.4 MiB   697.7 KiB   20.3%   1        just now

┌──(kali㉿kali)-[~]
└─$ archon pull sources.tar -o restaure.tar
sources.tar: 3.4 MiB -> restaure.tar (every block verified here) in 0.1s

┌──(kali㉿kali)-[~]
└─$ archon share sources.tar --ttl 1h
https://localhost:8443/v1/files/sources.tar?account=alice&expires=1795983051&signature=64xum5BJ…
Valid until 2026-11-29 21:10; anyone with this link can read 'sources.tar'.

┌──(kali㉿kali)-[~]
└─$ archon df
ACCOUNT   FILES   SIZE      STORED      SAVED             QUOTA       USE%
alice     1       3.4 MiB   697.7 KiB   2.7 MiB (79.7%)   unlimited   -

┌──(kali㉿kali)-[~]
└─$ archon version
Client:
 Version:     2.4.0
 Edition:     full (archon-engine)
 Python:      3.14.6
 OS/Arch:     linux/x86_64

Server: https://localhost:8443 (context labo)
 Version:     2.4.0
 Protocol:    archon-v2
 Edition:     full
```

| Docker | ARCHON | Effet |
| --- | --- | --- |
| `docker login` / `logout` | `archon login URL` / `archon logout` | Vérifie l'accès et enregistre le service (contexte) |
| `docker context ls` / `use` | `archon context ls` / `use NOM` | Plusieurs services : labo, prod, sauvegarde… |
| `docker push` | `archon push FICHIER [NOM]` | Compresse ici puis stocke ; un dossier part en `DOSSIER.tar`, `-` lit stdin |
| `docker pull` | `archon pull NOM [-o FICHIER]` | Télécharge, vérifie chaque bloc, écrit atomiquement |
| `docker image ls` / `rm` | `archon ls [MOTIF…]` / `archon rm NOM…` | Liste (`-q`, `--json`, `-s ratio`) et suppression |
| `docker cp` | `archon cp SOURCE DEST` | `:NOM` = service courant, `prod:NOM` = autre contexte, entre deux services |
| `docker system df` / `info` | `archon df` / `archon info` | Espace et gain, limites, modes et codecs du service |
| `docker version` | `archon version` | Versions du client et du serveur |
| `docker ps` | `archon ps` | Canaux en direct : spectateurs, débits, ratio |
| `docker trust inspect` | `archon verify ARCHIVE\|:NOM` | Contrôle complet ; code de sortie non nul si corrompu |
| `docker completion` | `archon completion bash\|zsh\|fish` | Complétion des commandes, contextes et fichiers |
| `docker save` / `load` | `archon compress` / `decompress` | Archive locale, sans service |

**Contextes.** `archon login` enregistre l'URL, le compte, la clé d'API et le
certificat d'autorité dans `~/.config/archon/contexts.json` sous Linux (droits
`600` ; autre emplacement avec `ARCHON_CLIENT_CONFIG`).
Ordre de résolution : `--url`, `--context`, `ARCHON_URL`, `ARCHON_CONTEXT`,
contexte courant, puis `http://127.0.0.1:8080`. La clé d'`ARCHON_API_KEY`
n'est jamais envoyée à un contexte enregistré qui a la sienne.

**Usages avancés :**

```sh
# Sauvegarde de base de données en flux, sans fichier intermédiaire
pg_dump -Fc ma_base | archon push - "ma_base-$(date +%F).dump" -m boost

# Sauvegarde nocturne vérifiée (cron) : échec visible si l'archive est corrompue
tar -C /etc -c . | archon --context sauvegarde push - "etc-$(date +%F).tar" && \
    archon --context sauvegarde verify -q ":etc-$(date +%F).tar"

# Réplication d'un service à l'autre (les blocs sont revérifiés au passage)
archon cp labo:rapport.pdf prod:

# Lien de téléchargement temporaire, sans compte pour le destinataire
archon share rapport.pdf --ttl 1d

# Scripts et CI : sorties JSON et noms seuls
archon ls --json | jq -r '.files[] | select(.stored_size < .size / 2) | .name'   # gain de plus de 50 %
archon ls -q 'logs-*' | xargs archon rm

# Volume Docker vers ARCHON
docker run --rm -v donnees:/d alpine tar -C /d -c . | archon push - donnees.tar
```

Les anciennes commandes `archon remote upload|download|list|link|delete`
restent acceptées : les scripts existants fonctionnent sans changement.

## Commandes

```console
┌──(kali㉿kali)-[~]
└─$ archon --help
Usage: archon [OPTIONS] COMMAND [ARGS]...

  ARCHON lossless compression and streaming.

  Everyday use, like Docker:
    archon login https://archon.example.com   save a service (context)
    archon push FILE / pull NAME / ls / rm    store, fetch, list, delete
    archon cp FILE :  /  cp prod:NAME .       copy to or from a service
    archon share NAME --ttl 1d                signed link without credentials
    archon df / info / version / ps           usage, service, versions, live channels
    archon verify ARCHIVE|:NAME               full integrity check (exit status)

Options:
  -V, --version       Show the version and exit.
  -c, --context TEXT  Service context for this command (env ARCHON_CONTEXT;
                      see 'archon context ls')
  --url TEXT          Service URL; overrides contexts (env ARCHON_URL;
                      default: current context, else http://127.0.0.1:8080)
  --api-key TEXT      API key (default: the context's, or ARCHON_API_KEY with
                      --url/ARCHON_URL)
  --ca-file FILE      Also trust this CA (e.g. the service's ca.pem) for https
                      URLs (default: the context's, or ARCHON_CA_FILE)
  --help              Show this message and exit.

Commands:
  benchmark   Benchmark and verify compression/decompression.
  compare     Compare seeded data and optional FILES against stdlib...
  completion  Print the shell completion script (like docker completion).
  compress    Compress a file, directory (restores as TAR) or - (stdin).
  context     Manage named services: URL, API key and CA (like docker...
  cp          Copy files between this machine and services (like docker cp).
  decompress  Decompress an archive (or - for stdin) to a file or stdout.
  desktop     Open the desktop application, optionally with PATHS queued.
  df          Show the space used on the service (like docker system df).
  edition     Show the installed edition and the features it includes.
  index       Fully verify an archive and atomically build an optional...
  info        Describe the service: version, modes, codecs, limits and...
  inspect     Validate and inspect a container, or describe a stored file...
  live        Live streaming: publish a stream, watch it as it is produced.
  login       Check access to a service and save it as a context (like...
  logout      Forget the API key saved for a context (default: the...
  ls          List stored files (like docker image ls); PATTERNS are...
  ps          List live channels: viewers, rates, ratio (like docker ps).
  pull        Download NAME, verify every block here and write it...
  push        Compress SOURCE here and store it on the service (like...
  remote      Use a remote ARCHON service (compression and verification...
  rm          Delete stored files (like docker rm); prints each deleted...
  serve       Serve a player page (/), seekable media with HTTP Range...
  service     HTTP service: REST API v1, optional web UI, optional accounts.
  share       Print a signed link to NAME that works without credentials...
  stream      Write decompressed bytes to stdout (errors go to stderr).
  verify      Check archives completely: every block checksum and the...
  version     Show client, platform and server versions (like docker...
```

**Fichiers locaux**

| Commande | Rôle |
| --- | --- |
| `compress` | Compresse un fichier, un dossier (restitué en TAR) ou `-` (stdin) |
| `decompress` | Vérifie et décompresse une archive vers un fichier ou stdout |
| `verify` | Contrôle complet d'archives locales ou stockées (`:NOM`) ; `-q` : code de sortie seul |
| `inspect` | Valide une archive et affiche ses blocs et ses tailles (`:NOM` : fichier stocké) |
| `stream` | Écrit une plage décompressée (`--start`, `--end`) sur stdout |
| `index` | Vérifie toute l'archive et crée un index de lecture partielle (`.aidx`) |
| `serve` | Lecteur web local : page `/`, média avec HTTP Range `/media`, `/stream`, `/info` |

**Services (façon Docker)**

| Commande | Rôle |
| --- | --- |
| `login` / `logout` | Vérifie l'accès à un service et l'enregistre comme contexte / oublie sa clé |
| `context` | `ls`, `use`, `show`, `create`, `inspect`, `rm` : plusieurs services nommés |
| `push` / `pull` | Compresse ici et stocke / télécharge et vérifie chaque bloc ici |
| `ls` / `rm` | Liste (`-q`, `--json`, `-s size\|time\|ratio`, motifs) / supprime |
| `cp` | Copie entre cette machine et des services, ou entre deux services |
| `share` | Lien signé et expirant (`--ttl 1h`, `1d`…) utilisable sans compte |
| `df` / `info` / `version` | Espace et gain / limites, modes, codecs / versions client et serveur |
| `ps` / `live` | Canaux en direct / `publish`, `watch`, `link`, `list`, `info`, `stop` |
| `service` | Service HTTP(S) : `run`, `add-key`, `list-keys`, `revoke-key`, `tls`, `health` |
| `remote` | Ancienne interface client (`upload`, `download`, `list`, `link`, `delete`), toujours acceptée |

**Outils**

| Commande | Rôle |
| --- | --- |
| `benchmark` | Mesure et vérifie un aller-retour complet sur un fichier |
| `compare` | Compare ARCHON aux codecs de la bibliothèque standard |
| `desktop` | Ouvre l'application de bureau (`--self-test` : contrôle sans fenêtre) |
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
| **core** | Compression et décompression : bibliothèque, CLI, lecteur local | [`archon_core-2.4.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_core-2.4.0-py3-none-any.whl) | [`archon-core-2.4.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-core-2.4.0.pyz) |
| **transfer** | + service HTTP(S), client, comptes, quotas, liens signés, interface web | [`archon_transfer-2.4.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_transfer-2.4.0-py3-none-any.whl) | [`archon-transfer-2.4.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-transfer-2.4.0.pyz) |
| **live** | + streaming en direct : canaux, spectateurs tardifs, reprise, enregistrement | [`archon_live-2.4.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_live-2.4.0-py3-none-any.whl) | [`archon-live-2.4.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-live-2.4.0.pyz) |
| **full** | + application de bureau, outils comparatifs, image Docker HTTPS | [`archon_engine-2.4.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon_engine-2.4.0-py3-none-any.whl) | [`archon-full-2.4.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.4.0/archon-full-2.4.0.pyz) |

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
- Les builds ne sont pas encore signés : vérifiez les sommes de contrôle.

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.4.0/SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt                  # Linux
shasum -a 256 ARCHON-2.4.0-macos-arm64.dmg                    # macOS : comparer avec SHA256SUMS.txt
```

```powershell
Get-FileHash .\ARCHON-2.4.0-windows-x64-setup.exe -Algorithm SHA256   # Windows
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
| `.tar.gz` | `./archon-2.4.0-linux-x86_64/install.sh --uninstall` |
| Windows (installateur) | Paramètres › Applications › ARCHON › Désinstaller |
| Windows (portable) | supprimer le dossier `ARCHON-2.4.0` |
| macOS | `rm -rf /Applications/ARCHON.app` et, si créé, `sudo rm /usr/local/bin/archon` |
| Docker | `docker rm -f archon && docker volume rm archon-data` (supprime aussi les données) |
| Python | `rm -rf ~/.venvs/archon` |
| Contextes de la CLI (URL et clés d'API) | `archon context rm NOM`, ou supprimer `~/.config/archon` (Linux), `~/Library/Application Support/archon` (macOS), `%APPDATA%\archon` (Windows) |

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
