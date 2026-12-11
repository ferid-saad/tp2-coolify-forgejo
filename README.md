# TP2 : Déploiement d'un Portfolio Next.js avec Coolify et Forgejo

**Étudiant :** Ferid Saad
**Formation :** Master DevOps & Cloud, ISET Tozeur

## Environnement
- VM : Ubuntu 24.04 (2 vCPU, 4 Go RAM, 20 Go disque)
- IP de la VM : 192.168.56.10
- Outils : Coolify, Forgejo, Traefik, Docker

## Partie A : Installation de Coolify

Installation via le script officiel sur la VM Ubuntu 24.04 (192.168.50.88).
Dashboard accessible sur http://192.168.50.88:8000, serveur localhost en état
Reachable, proxy Traefik démarré.

![Dashboard Coolify](captures/coolify-dashboard.png)
## Partie B : Forgejo et dépôt du portfolio

### B.2 Configuration initiale
| Champ | Valeur |
|---|---|
| Base de données | SQLite3 |
| Domaine du serveur | 192.168.50.88 |
| URL de base | http://192.168.50.88:3001/ |
| Compte administrateur | ferid |

### B.3 Dépôt du portfolio
Dépôt public `portfolio` créé sur Forgejo, code poussé avec :
`git remote add forgejo http://192.168.50.88:3001/<utilisateur>/portfolio.git`
`git push -u forgejo main`

![Dépôt Forgejo](captures/forgejo-repo.png)

## Partie C : Déploiement du portfolio
## Partie D : Webhook, rollback et supervision
## Partie E : Comparaison PaaS (Coolify) vs IaC (TP1)
## Difficultés rencontrées# tp2-coolify-forgejo
