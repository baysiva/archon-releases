<div align="center">

```text
 █████╗ ██████╗  ██████╗██╗  ██╗ ██████╗ ███╗   ██╗
██╔══██╗██╔══██╗██╔════╝██║  ██║██╔═══██╗████╗  ██║
███████║██████╔╝██║     ███████║██║   ██║██╔██╗ ██║
██╔══██║██╔══██╗██║     ██╔══██║██║   ██║██║╚██╗██║
██║  ██║██║  ██║╚██████╗██║  ██║╚██████╔╝██║ ╚████║
╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝
   lossless block compression · transfer · live  v2.3.0
```

### Compression sans perte par blocs vérifiés · Transfert HTTPS · Streaming en direct

[![Version](https://img.shields.io/badge/version-2.3.0-2ea44f?style=for-the-badge)](https://github.com/baysiva/archon-releases/releases/tag/v2.3.0)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0-blue?style=for-the-badge)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#python-wheel-dans-un-venv)
[![Kali Linux](https://img.shields.io/badge/Kali_Linux-test%C3%A9-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](#kali-linux-debian-ubuntu)

[![Linux](https://img.shields.io/badge/Linux-x86__64%20%7C%20arm64-FCC624?style=flat-square&logo=linux&logoColor=black)](#installation)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](#windows)
[![macOS](https://img.shields.io/badge/macOS-Intel%20%7C%20Apple%20Silicon-000000?style=flat-square&logo=apple&logoColor=white)](#macos)
[![Docker](https://img.shields.io/badge/Docker-HTTPS-2496ED?style=flat-square&logo=docker&logoColor=white)](#docker)
[![Téléchargements](https://img.shields.io/github/downloads/baysiva/archon-releases/total?style=flat-square&label=t%C3%A9l%C3%A9chargements&color=orange)](https://github.com/baysiva/archon-releases/releases)

[Installation](#installation) •
[Utilisation](#utilisation) •
[Commandes](#commandes) •
[Modes](#modes-de-compression) •
[Éditions](#éditions) •
[Performances](#performances) •
[Sécurité](#intégrité-et-sécurité)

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
[*] Lecteur     décompression dans le navigateur (JavaScript, Service Worker)
[*] Bureau      application Windows · macOS · Linux, installateurs autonomes
```

```text
Paquet        : archon
Version       : 2.3.0
Section       : utils
Binaires      : archon, archon-desktop
Dépendances   : libc6 (>= 2.35), libx11-6, libxft2, libxss1, libfontconfig1
Architectures : amd64, arm64
Testé sur     : Kali GNU/Linux Rolling 2026.3, Debian 12/13, Ubuntu 22.04/24.04
Licence       : GPL-3.0
```

## Téléchargements

Tous les fichiers sont sur la page
**[Releases › v2.3.0](https://github.com/baysiva/archon-releases/releases/tag/v2.3.0)**.
Les liens sont publics : aucun compte GitHub n'est nécessaire.

| Système | Architecture | Fichier | Taille |
| --- | --- | --- | ---: |
| Kali Linux, Debian, Ubuntu | x86_64 | [`archon_2.3.0_amd64.deb`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon_2.3.0_amd64.deb) | 21,5 Mo |
| Kali Linux, Debian, Ubuntu | arm64 | [`archon_2.3.0_arm64.deb`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon_2.3.0_arm64.deb) | 20,3 Mo |
| Toute distribution Linux | x86_64 | [`ARCHON-2.3.0-x86_64.AppImage`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-x86_64.AppImage) | 31,3 Mo |
| Toute distribution Linux | aarch64 | [`ARCHON-2.3.0-aarch64.AppImage`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-aarch64.AppImage) | 30,2 Mo |
| Linux sans droits root | x86_64 | [`archon-2.3.0-linux-x86_64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-2.3.0-linux-x86_64.tar.gz) | 33,0 Mo |
| Linux sans droits root | arm64 | [`archon-2.3.0-linux-arm64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-2.3.0-linux-arm64.tar.gz) | 32,0 Mo |
| Windows 10/11 (installateur) | x64 | [`ARCHON-2.3.0-windows-x64-setup.exe`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-windows-x64-setup.exe) | 12,9 Mo |
| Windows 10/11 (portable) | x64 | [`ARCHON-2.3.0-windows-x64.zip`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-windows-x64.zip) | 16,2 Mo |
| macOS 11+ | Apple Silicon | [`ARCHON-2.3.0-macos-arm64.dmg`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-macos-arm64.dmg) | 17,6 Mo |
| macOS 10.15+ | Intel | [`ARCHON-2.3.0-macos-x86_64.dmg`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-macos-x86_64.dmg) | 17,7 Mo |
| Docker (image complète, HTTPS) | amd64 | [`archon-2.3.0-docker-full-amd64.tar.gz`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-2.3.0-docker-full-amd64.tar.gz) | 44,1 Mo |
| Python 3.11+ | toutes | wheels `.whl` et applications `.pyz` des 4 [éditions](#éditions) | < 0,4 Mo |
| Sommes de contrôle | — | [`SHA256SUMS.txt`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/SHA256SUMS.txt) | — |

Les installateurs, les paquets Linux et l'image Docker embarquent leur propre
Python : rien d'autre à installer.

## Installation

### Kali Linux, Debian, Ubuntu

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon_2.3.0_amd64.deb
sudo apt install ./archon_2.3.0_amd64.deb
archon --version
```

Sur arm64, remplacer `amd64` par `arm64`. Le paquet installe le programme dans
`/opt/archon`, les commandes `archon` et `archon-desktop` dans `/usr/bin`, une
entrée dans le menu des applications et le type MIME `.archon`. Il demande
glibc 2.35 ou plus récente.

### Python (wheel) dans un venv

Kali et Debian protègent le Python du système (PEP 668) : `pip install` y est
refusé hors d'un environnement virtuel. Installer dans un venv :

```sh
sudo apt install python3-venv          # Kali, Debian, Ubuntu
python3 -m venv ~/.venvs/archon
~/.venvs/archon/bin/pip install https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon_engine-2.3.0-py3-none-any.whl
~/.venvs/archon/bin/archon --version
```

Sous Windows ou macOS avec Python 3.11+, la même URL fonctionne avec
`python -m pip install`. pip installe aussi Click et, avant Python 3.14,
`backports.zstd`.

### Fichier unique .pyz

Une seule application, Click inclus, à lancer avec Python 3.11+ :

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-full-2.3.0.pyz
python3 archon-full-2.3.0.pyz --version
```

Le `.pyz` n'embarque aucun module compilé : sous Python 3.14 il utilise le zstd
intégré ; avant 3.14, `backports.zstd` s'il est installé, sinon il écrit en zlib
et refuse les archives zstd avec un message explicite.

### AppImage

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-x86_64.AppImage
chmod +x ARCHON-2.3.0-x86_64.AppImage
./ARCHON-2.3.0-x86_64.AppImage                       # application de bureau
./ARCHON-2.3.0-x86_64.AppImage --cli --version       # ligne de commande
```

Sans FUSE (conteneur, système minimal) : préfixer par
`APPIMAGE_EXTRACT_AND_RUN=1`.

### Sans droits root

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-2.3.0-linux-x86_64.tar.gz
tar -xzf archon-2.3.0-linux-x86_64.tar.gz
./archon-2.3.0-linux-x86_64/install.sh              # dans ~/.local ; --prefix DIR pour changer
```

Ajouter `~/.local/bin` au `PATH` si la commande `archon` n'est pas trouvée.

### Windows

Télécharger [`ARCHON-2.3.0-windows-x64-setup.exe`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-windows-x64-setup.exe)
et le lancer, ou depuis PowerShell :

```powershell
Invoke-WebRequest -Uri https://github.com/baysiva/archon-releases/releases/download/v2.3.0/ARCHON-2.3.0-windows-x64-setup.exe -OutFile ARCHON-setup.exe
.\ARCHON-setup.exe
```

Installation par utilisateur, sans droits administrateur : menu Démarrer,
association `.archon`, « Compresser avec ARCHON » dans le menu contextuel et,
en option, la commande `archon` dans le `PATH`. L'installateur n'est pas
signé : dans SmartScreen, choisir « Informations complémentaires » puis
« Exécuter quand même ». Version portable : extraire le `.zip` et lancer
`archon-desktop.exe` (`archon.exe` pour la ligne de commande).

### macOS

Ouvrir le `.dmg` (`arm64` pour Apple Silicon, `x86_64` pour Intel) et glisser
ARCHON dans Applications. L'application n'est pas notariée : au premier
lancement, Réglages Système › Confidentialité et sécurité › « Ouvrir quand
même » (macOS 15), ou clic droit › « Ouvrir » (versions antérieures). Si macOS
indique que l'application est endommagée :

```sh
xattr -dr com.apple.quarantine /Applications/ARCHON.app
/Applications/ARCHON.app/Contents/MacOS/archon --version    # ligne de commande
```

> [!NOTE]
> Les builds macOS sont expérimentaux : ils sont produits par compilation
> croisée et n'ont pas encore été validés sur un Mac physique. Vos retours sont
> les bienvenus dans les [issues](https://github.com/baysiva/archon-releases/issues).

### Docker

```sh
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-2.3.0-docker-full-amd64.tar.gz
docker load -i archon-2.3.0-docker-full-amd64.tar.gz               # image archon:2.3.0-full
docker run -d --name archon -p 8443:8443 -v archon-data:/data archon:2.3.0-full
docker exec archon cat /data/.archon-tls/ca.pem > archon-ca.pem
curl --cacert archon-ca.pem https://localhost:8443/v1/health        # {"status": "ok", "version": "2.3.0"}
```

L'image sert l'API et l'interface web en **HTTPS sur 8443**, avec une autorité
de certification locale créée au premier démarrage. Elle tourne sans
privilèges (uid 10001) et garde ses données dans le volume `/data`. Le service
est ouvert par défaut ; avant de l'exposer, le lancer plutôt avec les clés
d'API :

```sh
docker rm -f archon
docker run -d --name archon -p 8443:8443 -v archon-data:/data -e ARCHON_AUTH=api-keys archon:2.3.0-full
docker exec archon archon service add-key alice                     # affiche la clé une seule fois
```

La ligne de commande est aussi disponible dans l'image :
`docker run -i --rm archon:2.3.0-full compress - -o - < fichier > fichier.archon`.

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
```

`archon remote` et `archon live` visent `http://127.0.0.1:8080` par défaut ;
sinon `--url` (ou `ARCHON_URL`), la clé dans `--api-key` (ou `ARCHON_API_KEY`)
et, pour l'autorité locale, `--ca-file ./donnees/.archon-tls/ca.pem`.

## Commandes

```console
┌──(kali㉿kali)-[~]
└─$ archon --help
Usage: archon [OPTIONS] COMMAND [ARGS]...

  ARCHON lossless compression and streaming.

Options:
  -V, --version  Show the version and exit.
  --help         Show this message and exit.

Commands:
  benchmark   Benchmark and verify compression/decompression.
  compare     Compare seeded data and optional FILES against stdlib...
  compress    Compress a file, directory (restores as TAR) or - (stdin).
  decompress  Decompress an archive (or - for stdin) to a file or stdout.
  desktop     Open the desktop application, optionally with PATHS queued.
  edition     Show the installed edition and the features it includes.
  index       Fully verify an archive and atomically build an optional...
  inspect     Validate and inspect a container.
  live        Live streaming: publish a stream, watch it as it is produced.
  remote      Use a remote ARCHON service (compression and verification...
  serve       Serve a player page (/), seekable media with HTTP Range...
  service     HTTP service: REST API v1, optional web UI, optional accounts.
  stream      Write decompressed bytes to stdout (errors go to stderr).
```

| Commande | Rôle |
| --- | --- |
| `compress` | Compresse un fichier, un dossier (restitué en TAR) ou `-` (stdin) |
| `decompress` | Vérifie et décompresse une archive vers un fichier ou stdout |
| `inspect` | Valide une archive et affiche ses blocs et ses tailles |
| `stream` | Écrit une plage décompressée (`--start`, `--end`) sur stdout |
| `index` | Vérifie toute l'archive et crée un index de lecture partielle (`.aidx`) |
| `serve` | Lecteur web local : page `/`, média avec HTTP Range `/media`, `/stream`, `/info` |
| `service` | Service HTTP(S) : `run`, `add-key`, `list-keys`, `revoke-key`, `tls`, `health` |
| `remote` | Client d'un service : `upload`, `download`, `list`, `link`, `delete` |
| `live` | Direct : `publish`, `watch`, `link`, `list`, `info`, `stop` |
| `benchmark` | Mesure et vérifie un aller-retour complet sur un fichier |
| `compare` | Compare ARCHON aux codecs de la bibliothèque standard |
| `desktop` | Ouvre l'application de bureau (`--self-test` : contrôle sans fenêtre) |
| `edition` | Affiche l'édition installée et ses fonctions |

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
| **core** | Compression et décompression : bibliothèque, CLI, lecteur local | [`archon_core-2.3.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon_core-2.3.0-py3-none-any.whl) | [`archon-core-2.3.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-core-2.3.0.pyz) |
| **transfer** | + service HTTP(S), client, comptes, quotas, liens signés, interface web | [`archon_transfer-2.3.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon_transfer-2.3.0-py3-none-any.whl) | [`archon-transfer-2.3.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-transfer-2.3.0.pyz) |
| **live** | + streaming en direct : canaux, spectateurs tardifs, reprise, enregistrement | [`archon_live-2.3.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon_live-2.3.0-py3-none-any.whl) | [`archon-live-2.3.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-live-2.3.0.pyz) |
| **full** | + application de bureau, outils comparatifs, image Docker HTTPS | [`archon_engine-2.3.0-py3-none-any.whl`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon_engine-2.3.0-py3-none-any.whl) | [`archon-full-2.3.0.pyz`](https://github.com/baysiva/archon-releases/releases/download/v2.3.0/archon-full-2.3.0.pyz) |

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
curl -LO https://github.com/baysiva/archon-releases/releases/download/v2.3.0/SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt                  # Linux
shasum -a 256 ARCHON-2.3.0-macos-arm64.dmg                    # macOS : comparer avec SHA256SUMS.txt
```

```powershell
Get-FileHash .\ARCHON-2.3.0-windows-x64-setup.exe -Algorithm SHA256   # Windows
```

## Configuration requise

| Plateforme | Minimum |
| --- | --- |
| Linux (`.deb`, AppImage, `.tar.gz`) | x86_64 ou arm64, glibc 2.35+ : Kali Rolling, Debian 12+, Ubuntu 22.04+ |
| Windows | Windows 10 ou 11, x64 |
| macOS | 10.15+ sur Intel, 11+ sur Apple Silicon |
| Python (`.whl`, `.pyz`) | Python 3.11+ ; zstd intégré à partir de 3.14 |
| Docker | amd64 ; port 8443 |

## Désinstallation

```sh
sudo apt remove archon                                    # paquet .deb
./archon-2.3.0-linux-x86_64/install.sh --uninstall        # archive .tar.gz
rm -rf ~/.venvs/archon                                    # venv Python
docker rm -f archon && docker volume rm archon-data       # Docker (supprime aussi les données)
```

Windows : Paramètres › Applications › ARCHON › Désinstaller. macOS : placer
ARCHON dans la corbeille.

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
