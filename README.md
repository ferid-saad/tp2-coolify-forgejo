# TP2 : Déploiement d'un portfolio Next.js avec Coolify et Forgejo

**Étudiant :** Ferid Saad
**Formation :** Master DevOps & Cloud, ISET Tozeur

## Objectif

Déployer un portfolio Next.js dans une VM locale avec **Coolify** (PaaS auto-hébergé)
et **Forgejo** (forge Git auto-hébergée), sans domaine DNS ni compte GitHub pour
l'application, puis automatiser le redéploiement par webhook.

## Architecture

```
Poste (Windows)                    VM Ubuntu 24.04 (192.168.50.88)
  git push  ─────────────►  Forgejo :3001  ──webhook──►  Coolify :8000
  navigateur ─► portfolio.coolify.local ─► Traefik :80 ─► application :3000
```

| Outil | Rôle | Port |
|---|---|---|
| Coolify | Clone, construit, déploie et expose l'application | 8000 |
| Forgejo | Dépôt Git du portfolio, émet le webhook | 3001 (web), 2222 (SSH) |
| Traefik (intégré à Coolify) | Routage HTTP par nom d'hôte | 80 |
| Application Next.js | Portfolio | 3000 (interne) |

## Environnement

| Élément | Valeur |
|---|---|
| VM | Ubuntu 24.04, 2 vCPU, 4 Go de RAM, 20 Go de disque |
| IP de la VM | 192.168.50.88 |
| Nom d'hôte local | `portfolio.coolify.local` (fichier `hosts` du poste) |
| Build Pack | Nixpacks |

## Partie A : Installation de Coolify

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
```

Dashboard sur `http://192.168.50.88:8000`, compte administrateur créé,
serveur `localhost` **Reachable**, proxy Traefik démarré.

![Dashboard Coolify](captures/coolify-dashboard.png)

## Partie B : Forgejo et dépôt du portfolio

Forgejo est déployé avec Docker Compose (web sur 3001 car le 3000 est réservé à
Next.js, SSH sur 2222). La variable
`FORGEJO__webhook__ALLOWED_HOST_LIST=external,private` autorise l'envoi de
webhooks vers une adresse privée, nécessaire à la partie D.

Configuration initiale : SQLite3, domaine `192.168.50.88`, URL de base
`http://192.168.50.88:3001/`. Dépôt public `portfolio` créé puis alimenté :

```bash
git remote add forgejo http://192.168.50.88:3001/ferid/portfolio.git
git push -u forgejo main
```

![Dépôt Forgejo](captures/forgejo-repo.png)

## Partie C : Déploiement du portfolio

Déclaration du nom d'hôte dans le fichier `hosts` du poste :

```
192.168.50.88  portfolio.coolify.local
```

Configuration de l'application dans Coolify :

| Paramètre | Valeur |
|---|---|
| Source | Public Repository |
| URL du dépôt | `http://192.168.50.88:3001/ferid/portfolio.git` (par IP) |
| Branche | `main` |
| Build Pack | Nixpacks |
| Ports Exposes | 3000 |
| Domaine | `http://portfolio.coolify.local` |

Vérification : `curl.exe -I http://portfolio.coolify.local` renvoie `200 OK`.

![Configuration Coolify](captures/coolify-config.png)
![Déploiement](captures/coolify-deploy.png)
![Portfolio](captures/portfolio.png)

## Partie D : Redéploiement automatique (webhook)

*À compléter : webhook Forgejo → Coolify, test
