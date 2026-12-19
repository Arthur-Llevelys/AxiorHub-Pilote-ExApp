# AxiorHub Pilote ExApp

**Français** · [English](README.en.md)

Application Nextcloud **autonome** : le moteur AxiorHub Pilote — logiciel juridique destiné aux avocats français — livré dans un conteneur
géré par Nextcloud (AppAPI). Installation depuis la boutique Nextcloud, une seule connexion (le compte Nextcloud), mises à jour depuis la
boutique, données dans un volume persistant.

> **Version de développement 0.1.85 — pour des tests seulement, pas encore pour la production.** Le contrat AppAPI est testé, mais
> l'installation réelle par HaRP et la migration depuis une installation serveur restent à qualifier (voir « État » ci-dessous). Pour le
> travail du cabinet, utilisez d'ici là la [version serveur d'AxiorHub](https://github.com/Arthur-Llevelys/AxiorHub-Pilote) et
> l'application [AxiorHub Pilote pour Nextcloud](https://github.com/Arthur-Llevelys/AxiorHub-Pilote-Nextcloud).

## Ce que fait l'ExApp

- Nextcloud installe, démarre, met à jour et supprime le conteneur AxiorHub (AppAPI, démon HaRP).
- L'entrée **AxiorHub Pilote** du menu supérieur de Nextcloud affiche l'interface d'AxiorHub (Aujourd'hui, dossiers, courriels, agenda,
  Produire, Corporate, Pilote…), servie sur le domaine de Nextcloud (`/exapps/axiorhub/`) : aucun mot de passe AxiorHub, aucune liaison
  de compte, aucun cookie tiers.
- **Droits par groupes Nextcloud** : `axiorhub-avocats` et `axiorhub-collaborateurs` → avocat, `axiorhub-assistants` → assistant,
  administrateurs de Nextcloud → administrateur. Sans groupe : aucun accès. Les droits par rôle sont ceux de la distribution autonome
  d'AxiorHub (contrôlés à chaque requête).
- Fichiers des dossiers et agendas lus et déposés **au nom d'un utilisateur de service** Nextcloud (`axiorhub` par défaut), sans mot de
  passe d'application.
- Travaux, veille de la messagerie et passages de l'agent tournent dans le conteneur, surveillés et relancés.

## Architecture

```
Navigateur ── session Nextcloud ──> Apache + Nextcloud ──/exapps/axiorhub/──> HaRP ──tunnel FRP──> conteneur AxiorHub
                                                                                                   ├─ passerelle AppAPI (socket /tmp/exapp.sock)
                                                                                                   ├─ interface AxiorHub (moteur existant)
                                                                                                   ├─ travaux · veille IMAP · passages
                                                                                                   └─ volume persistant (état, index, configuration)
Conteneur ──> Nextcloud (OCS, WebDAV, CalDAV avec les en-têtes AppAPI) · Ollama ou IA externe pseudonymisée · messagerie IMAP/SMTP
```

**Un seul code moteur.** Ce dépôt contient le **conditionnement** : manifeste `appinfo/info.xml`, `Dockerfile`, script HaRP `start.sh`,
paquet de la boutique, tests, documentation. Le code de la passerelle et du mode ExApp fait partie du moteur
([`agent/exapp5642.py`](https://github.com/Arthur-Llevelys/AxiorHub-Pilote/blob/main/agent/exapp5642.py), point d'entrée `exapp.py`) et
est testé par sa suite (classe `ExApp` de `tests/test_v5642.py`). L'image est construite depuis le tag publié du moteur indiqué dans
`ENGINE_VERSION` (actuellement 5.6.126).

## Prérequis

| Élément | Exigence |
|---|---|
| Nextcloud | 32 à 35, application **AppAPI** activée |
| Démon de déploiement | **HaRP** configuré par l'administrateur (voir [docs/INSTALLATION.md](docs/INSTALLATION.md)) ; « Test deploy » réussi |
| Docker | Docker Engine 25 ou plus sur le serveur Nextcloud (ou sur une machine joignable par HaRP) |
| Mémoire, disque | 8 Go au moins sans IA locale ; environ 2 Go pour l'image |
| IA | Ollama (serveur ou machine du cabinet) ou IA externe, toujours pseudonymisée |
| Comptes | groupes `axiorhub-avocats`, `axiorhub-collaborateurs`, `axiorhub-assistants` ; utilisateur de service `axiorhub` ; paramètres IMAP |


## Installation (complet)

**Tutoriel — Installer AxiorHub Pilote ExApp et la publier sur la boutique Nextcloud**

Rédigé le 19 décembre 2026, d'après le dépôt AxiorHub-Pilote-ExApp (version 0.1.85, moteur 5.6.126) et la documentation officielle de la boutique (« App Developer Guide », AppStore 5.2.1). Vérifié ce jour : l'image ghcr.io/arthur-llevelys/axiorhub-exapp:0.1.85 est publique ; les deux paquets de la boutique sont en ligne dans la version v5.6.126 et conformes (un seul dossier de tête, appinfo/info.xml).

À savoir avant de commencer. L'ExApp est encore une version de développement : son installation réelle par HaRP n'a jamais été essayée (lot L2 « à qualifier »). Installez-la d'abord sur un serveur d'essai (partie A), et ne la publiez qu'ensuite (partie B). Le travail du cabinet reste sur la version serveur d'AxiorHub.

Cas décrit : Nextcloud installé directement sur le serveur (Apache, sans Docker), Docker installé à côté pour les ExApps. Le guide complet est dans le dépôt : docs/INSTALLATION.md.

**A1. Prérequis**

Nextcloud 32 à 35, compte administrateur, application AppAPI activée (Applications › AppAPI).
Docker Engine 25 ou plus : docker --version.
8 Go de mémoire au moins (sans IA locale), 2 Go de disque pour l'image.
Une IA : Ollama joignable depuis un conteneur Docker (adresse du réseau du cabinet, jamais 127.0.0.1), ou une IA externe pseudonymisée réglée ensuite dans AxiorHub.

**A2. Installer HaRP (le mandataire qui pilote Docker pour Nextcloud)**

sudo mkdir -p /opt/appapi-harp/certs
sudo docker run \
  -e HP_SHARED_KEY="une_cle_longue_et_secrete" \
  -e NC_INSTANCE_URL="https://cloud.votre-cabinet.fr" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/appapi-harp/certs:/certs \
  --name appapi-harp -h appapi-harp \
  --restart unless-stopped \
  -p 127.0.0.1:8780:8780 -p 127.0.0.1:8782:8782 \
  -d ghcr.io/nextcloud/nextcloud-appapi-harp:release

Puis redirigez /exapps/ d'Apache vers HaRP (section « Configuring Your Reverse Proxy » du README de HaRP, https://github.com/nextcloud/HaRP) et rechargez Apache : sudo systemctl reload apache2.

**A3. Enregistrer le démon dans Nextcloud**

Paramètres d'administration › AppAPI › Enregistrer un démon, modèle « HaRP Proxy (Host) » : hôte HaRP 127.0.0.1:8780, la même clé partagée, l'adresse de Nextcloud, serveur FRP 127.0.0.1:8782. Cliquez Check connection, Register, puis dans le menu ⋯ du démon Test deploy : il doit réussir avant de continuer.

**A4. Préparer les comptes**

Groupes axiorhub-avocats, axiorhub-collaborateurs, axiorhub-assistants ; ajoutez-y les membres (un compte sans l'un de ces groupes n'a aucun accès ; les administrateurs de Nextcloud sont administrateurs d'AxiorHub).
Utilisateur de service axiorhub, à qui vous partagez le dossier des dossiers clients (par exemple /Dossiers).

**A5. Installer l'ExApp**

Tant qu'elle n'est pas dans la boutique, en ligne de commande sur le serveur :

cd /chemin/vers/nextcloud
sudo -u www-data php occ app_api:app:register axiorhub <nom-du-démon> \
  --info-xml https://github.com/Arthur-Llevelys/AxiorHub-Pilote-ExApp/raw/v0.1.85/appinfo/info.xml \
  --env AXIORHUB_SERVICE_USER=axiorhub \
  --env AXIORHUB_NEXTCLOUD_ROOT=/Dossiers \
  --env AXIORHUB_OLLAMA_URL=http://192.168.1.20:11434 \
  --wait-finish

Remplacez <nom-du-démon> par le nom donné en A3 et l'adresse d'Ollama par la vôtre. Une fois l'ExApp dans la boutique : Applications › AxiorHub Pilote › Télécharger et activer.

**A6. Premier réglage et vérifications**

Ouvrez AxiorHub Pilote dans le menu supérieur de Nextcloud ; Paramètres › Connexions : messagerie, IA, agendas (chacun a son bouton de test). Commencez en mode observation, puis brouillons.
En cas de difficulté : « Heartbeat check failed » → redirection /exapps/, clé partagée et « Test deploy » ; « Accès non autorisé » → groupes ; journaux : sudo docker logs nc_app_axiorhub.
Notez ce qui fonctionne et ce qui coince : c'est la qualification qui manque à l'ExApp (lot QF de la 5.6.127).
A7. Mettre à jour, sauvegarder, désinstaller
Mise à jour : Applications › Mises à jour, ou sudo -u www-data php occ app_api:app:update axiorhub.
Sauvegarde : le volume Docker nc_app_axiorhub_data (copie chiffrée, hors du serveur).
Désinstallation : sudo -u www-data php occ app_api:app:unregister axiorhub — jamais --rm-data sans sauvegarde (efface toutes les données d'AxiorHub).

## Installation (résumé)

1. Installer HaRP et enregistrer le démon (Paramètres d'administration › AppAPI), puis « Test deploy ».
2. Créer les groupes et l'utilisateur de service ; partager le dossier des dossiers clients avec lui (`/Dossiers`).
3. Boutique : **Applications › AxiorHub Pilote › Télécharger et activer** — ou, avant la publication sur la boutique :

   ```bash
   sudo -u www-data php occ app_api:app:register axiorhub <nom-du-démon> \
     --info-xml https://github.com/Arthur-Llevelys/AxiorHub-Pilote-ExApp/raw/v0.1.85/appinfo/info.xml \
     --env AXIORHUB_OLLAMA_URL=http://192.168.1.20:11434 --wait-finish
   ```

4. Ouvrir **AxiorHub Pilote** dans le menu supérieur, puis **Paramètres › Connexions** : messagerie, IA, agendas ; commencer en mode
   observation.

Guide complet : [docs/INSTALLATION.md](docs/INSTALLATION.md).

## État de la version 0.1.85

| Lot du cahier des charges | État |
|---|---|
| L1 — mode ExApp du moteur (5.6.42) | **Fait** : stockage dans le volume, authentification déléguée, rôles par groupes, Nextcloud par AppAPI, superviseur commun avec la version poste ; tests du moteur verts. |
| L2 — image et passerelle | **Fait, à qualifier** : `Dockerfile`, `start.sh`, cycle de vie, en-têtes, contrôles du dépôt. L'installation réelle par HaRP n'a pas encore été essayée (aucun Docker sur la machine de développement). |
| L3 — intégration Nextcloud | **En partie** : menu supérieur, page, rôles, utilisateur de service. Restent : actions au nom de l'utilisateur connecté (et non de l'utilisateur de service), notifications Nextcloud, page d'administration. |
| L4 — migration depuis la version serveur | **À faire** (commande d'export et d'import). |
| L5 — sécurité, sauvegarde, performance | **À faire** : revue, procédure de sauvegarde du volume, mesures. |
| L6 — publication | **À faire** : image sur ghcr.io, certificat de l'identifiant `axiorhub`, boutique. |

## Construire

```bash
docker build -t ghcr.io/arthur-llevelys/axiorhub-exapp:0.1.85 .
python3 scripts/build-appstore-package.py dist/axiorhub-0.1.85.tar.gz   # paquet de la boutique (dossier appinfo)
python3 -m unittest discover -s tests                                   # contrôles du dépôt
```

La recette GitHub (`.github/workflows/exapp.yml`) exécute les contrôles et construit l'image à chaque envoi ; elle publie l'image sur
ghcr.io pour un tag `v*`.

## Licence et auteur

AGPL-3.0-or-later. Auteur : Timo RAINIO. Le script `start.sh` reprend le modèle de référence de Nextcloud (AGPL-3.0-or-later,
Nextcloud GmbH and Nextcloud contributors).
