# TP2 : Déploiement d'un portfolio Next.js avec Coolify et Forgejo

**Étudiant :** Ferid Saad
**Formation :** Master DevOps & Cloud, ISET Tozeur

## Sommaire

1. [Objectif](#objectif)
2. [Outils](#outils)
3. [Architecture](#architecture)
4. [Environnement](#environnement)
5. [Partie A : Installation de Coolify](#partie-a--installation-de-coolify)
6. [Partie B : Forgejo et dépôt du portfolio](#partie-b--forgejo-et-dépôt-du-portfolio)
7. [Partie C : Déploiement du portfolio](#partie-c--déploiement-du-portfolio)
8. [Partie D : Redéploiement automatique, rollback et supervision](#partie-d--redéploiement-automatique-rollback-et-supervision)
9. [Partie E : Comparaison PaaS et IaC](#partie-e--comparaison-paas-et-iac)
10. [Difficultés rencontrées](#difficultés-rencontrées)
11. [Structure du dépôt](#structure-du-dépôt)
12. [Conclusion](#conclusion)

## Objectif

Déployer un portfolio Next.js dans une machine virtuelle locale avec **Coolify**
(PaaS auto-hébergé) et **Forgejo** (forge Git auto-hébergée), sans domaine DNS ni
compte GitHub pour l'application. Mettre en place un webhook pour que chaque
`git push` redéploie automatiquement le site, puis pratiquer le rollback et
comparer l'approche PaaS à l'approche IaC du TP1.

## Outils

| Outil | Rôle dans le TP |
|---|---|
| Forgejo | Dépôt Git du portfolio, émet le webhook à chaque push |
| Coolify | Clone, construit, déploie et expose l'application |
| Traefik (intégré à Coolify) | Routage HTTP par nom d'hôte |
| Docker | Moteur de conteneurs utilisé par Coolify et Forgejo |
| Nixpacks | Build Pack utilisé pour construire l'image du portfolio |

## Architecture

```
Poste (Windows)                     VM Ubuntu 24.04 (192.168.50.88)

 git push ───────────────►  Forgejo :3001 ── webhook (POST) ──► Coolify :8000
                                                                    │
                                                              clone + build
                                                                    ▼
 navigateur ─► portfolio.coolify.local ─► Traefik :80 ─► application :3000
```

| Service | Port dans la VM |
|---|---|
| Coolify (interface) | 8000 |
| Traefik (proxy HTTP) | 80 |
| Forgejo (web) | 3001 |
| Forgejo (SSH) | 2222 |
| Application Next.js | 3000 (interne) |

## Environnement

| Élément | Valeur |
|---|---|
| VM | Ubuntu 24.04, 2 vCPU, 4 Go de RAM, 20 Go de disque |
| IP de la VM | 192.168.50.88 |
| Nom d'hôte local | `portfolio.coolify.local` (fichier `hosts` du poste) |
| Dépôt Forgejo | `http://192.168.50.88:3001/ferid/portfolio` |
| Build Pack | Nixpacks |

La VM est dédiée à Coolify : Coolify gère Docker et le proxy sur le port 80, aucun
autre service ne doit l'occuper.

Le projet déployé est une **copie** du portfolio (`portfolio-tp2`) avec son propre
historique Git, afin de ne pas modifier le projet d'origine.

## Partie A : Installation de Coolify

Installation avec le script officiel :

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
docker --version
sudo docker ps
```

Le dashboard est accessible sur `http://192.168.50.88:8000`. Le compte
administrateur est créé immédiatement, puis l'assistant configure le serveur
`localhost`. Vérifications : serveur **Reachable** et proxy Traefik démarré.

![Dashboard Coolify](captures/coolify-dashboard.png)

## Partie B : Forgejo et dépôt du portfolio

### B.1 Installation de Forgejo

Forgejo est lancé avec Docker Compose :

```bash
mkdir -p ~/forgejo && cd ~/forgejo
# docker-compose.yml fourni par l'énoncé
docker compose up -d
docker ps
```

Points importants du fichier :

- port web **3001** (le 3000 est réservé à Next.js) et SSH **2222** ;
- `FORGEJO__webhook__ALLOWED_HOST_LIST=external,private` : par défaut, Forgejo
  refuse d'envoyer un webhook vers une adresse privée. Sans ce réglage, la
  partie D échoue.

### B.2 Configuration initiale

| Champ | Valeur |
|---|---|
| Base de données | SQLite3 |
| Domaine du serveur | 192.168.50.88 |
| URL de base de Forgejo | `http://192.168.50.88:3001/` |
| Compte administrateur | `ferid` |

### B.3 Dépôt du portfolio

Dépôt public `portfolio` créé dans Forgejo (public pour que Coolify le clone sans
authentification). Le code est poussé depuis la copie du projet :

```bash
git init -b main
git add . && git commit -m "Portfolio Next.js pour le TP2 Coolify"
git remote add forgejo http://192.168.50.88:3001/ferid/portfolio.git
git push -u forgejo main
```

![Dépôt Forgejo](captures/forgejo-repo.png)

## Partie C : Déploiement du portfolio

### C.1 Nom d'hôte local

Ligne ajoutée au fichier `hosts` du **poste** (droits administrateur requis) :

```
192.168.50.88  portfolio.coolify.local
```

Test : `ping portfolio.coolify.local` répond depuis `192.168.50.88`.

### C.2 Configuration dans Coolify

| Paramètre | Valeur |
|---|---|
| Projet / environnement | `portfolio` / `production` |
| Source | Public Repository |
| URL du dépôt | `http://192.168.50.88:3001/ferid/portfolio.git` |
| Branche | `main` |
| Build Pack | Nixpacks (`NIXPACKS_NODE_VERSION=22`) |
| Ports Exposes | 3000 |
| Domaine | `http://portfolio.coolify.local` |

Points d'attention :

- l'URL du dépôt utilise l'**IP** et non un nom d'hôte, car Coolify ne connaît pas
  le fichier `hosts` du poste ;
- le domaine commence par **`http://`**, sinon Coolify tente d'obtenir un
  certificat HTTPS, impossible pour un nom `.local` ;
- la redirection HTTP vers HTTPS est désactivée.

### C.3 Vérification

```powershell
curl.exe -I http://portfolio.coolify.local    # HTTP/1.1 200 OK
```

```bash
docker ps    # le conteneur de l'application est Up
```

![Configuration Coolify](captures/coolify-config.png)
![Déploiement réussi](captures/coolify-deploy.png)
![Portfolio dans le navigateur](captures/portfolio.png)

## Partie D : Redéploiement automatique, rollback et supervision

### D.1 Côté Coolify

1. Application → **Webhooks** → **Manual Git Webhooks** → section **Gitea**
   (Forgejo est compatible).
2. Secret d'au moins 16 caractères, enregistré (non reproduit ici).
3. **Advanced** → **Auto Deploy** activé (déploiement au push par webhook).

### D.2 Côté Forgejo

Dépôt `portfolio` → **Paramètres → Webhooks → Ajouter un webhook → Forgejo** :

| Champ | Valeur |
|---|---|
| URL cible | `http://192.168.50.88:8000/webhooks/source/gitea/events/manual` |
| Méthode HTTP | POST |
| Type de contenu | `application/json` |
| Secret | identique à celui de Coolify |
| Événement | Push |
| Filtre de branche | `main` |

L'URL affichée par Coolify contient l'IP publique détectée du serveur. Elle a été
remplacée à la main par l'IP locale `192.168.50.88`, seule joignable depuis Forgejo.

Le test **Tester la livraison** renvoie un code **200**.

![Webhook Forgejo](captures/forgejo-webhook.png)

### D.3 Vérification du redéploiement automatique

Le titre de la page (`app/layout.tsx`) est modifié, puis :

```bash
git add . && git commit -m "Mise à jour du titre"
git push forgejo main
```

Sans aucune action dans Coolify, un déploiement de source **Webhook** démarre sur
le nouveau commit. Une fois terminé, le titre du site est mis à jour.

![Déploiement automatique](captures/coolify-autodeploy.png)

### D.4 Rollback

Une erreur de build est poussée volontairement. Le déploiement automatique
échoue, mais l'**ancienne version reste en ligne** (réponse 200) : Coolify ne
remplace le conteneur qu'après un build réussi. Le retour à la version
précédente s'effectue depuis Coolify (déploiements / rollback), puis le dépôt est
corrigé (`git revert`).

![Rollback](captures/coolify-rollback.png)

### D.5 Supervision

- **Runtime Logs** de l'application dans Coolify ;
- `docker ps` et `docker stats --no-stream` dans la VM ;
- métriques CPU et mémoire du conteneur dans le dashboard.

## Partie E : Comparaison PaaS et IaC

| Critère | IaC (TP1) | PaaS (Coolify, TP2) |
|---|---|---|
| Configuration | Playbooks et fichiers Nginx à écrire | Interface web, quelques champs |
| Reverse proxy | Nginx configuré à la main | Traefik intégré, routage par nom d'hôte |
| Build | Script ou pipeline à écrire | Nixpacks ou Dockerfile, géré par Coolify |
| Déploiement continu | Pipeline à construire | Webhook en quelques clics |
| Rollback | À scripter | Intégré |
| Reproductibilité | Excellente : tout est versionné dans Git | Plus faible : configuration dans l'interface |
| Flexibilité | Totale | Limitée aux options de la plateforme |
| Temps de mise en place | Long | Court |

Coolify réduit fortement le temps de mise en place et le code à maintenir.
Sa configuration est en revanche moins traçable que du code versionné : l'IaC
reste préférable pour la reproductibilité et l'audit. Les deux approches sont
complémentaires.

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Le proxy Coolify ne démarre pas (« Port 8080 is in use ») | Un service d'un TP précédent occupait le port | Arrêt du service ; la VM doit être dédiée à Coolify |
| Forgejo ne démarre pas (port 3001 alloué) | L'ancien conteneur du portfolio du TP1 utilisait le port | Arrêt du conteneur |
| `portfolio.coolify.local` non résolu | Ligne du fichier `hosts` mal enregistrée | Correction du fichier puis `ipconfig /flushdns` |
| `curl` depuis la VM : « Could not resolve host » | Le fichier `hosts` modifié est celui du poste, pas celui de la VM | Test effectué depuis le poste |
| Domaines en `https://` avec redirection | Coolify cherche un certificat, impossible en `.local` | Préfixe `http://`, redirection HTTPS désactivée |
| Premier déploiement échoué après 1 h 13 | Build Nixpacks en échec | Redéploiement réussi avec `NIXPACKS_NODE_VERSION=22` |
| Aucun déploiement après un `git push` | Aucun nouveau commit (`Everything up-to-date`) | Modification d'un fichier puis commit |
| URL de webhook avec l'IP publique | Coolify affiche l'IP détectée du serveur | URL saisie à la main avec `192.168.50.88` |

## Observations

- Premier build complet : environ 16 minutes sur la VM (2 vCPU).
- Redéploiement du même commit : 48 secondes (cache Docker).
- Coolify signale que Nixpacks est déprécié au profit de Railpack ; Nixpacks
  est conservé car il est demandé par l'énoncé et fonctionne.

## Structure du dépôt

```
tp2-coolify-forgejo/
├── README.md
├── RAPPORT.md
└── captures/
    ├── coolify-dashboard.png
    ├── forgejo-repo.png
    ├── coolify-config.png
    ├── coolify-deploy.png
    ├── portfolio.png
    ├── forgejo-webhook.png
    ├── coolify-autodeploy.png
    └── coolify-rollback.png
```

## Conclusion

Le portfolio est déployé par Coolify depuis un dépôt Forgejo auto-hébergé,
accessible sur `http://portfolio.coolify.local`, et chaque `git push` sur `main`
le redéploie automatiquement. Le rollback et la supervision ont été pratiqués, et
la comparaison avec l'IaC du TP1 montre un gain de temps important au prix d'une
moindre traçabilité de la configuration.
