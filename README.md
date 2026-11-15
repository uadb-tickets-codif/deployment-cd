# deployment-cd

Déploiement de la plateforme **UADB Services** (tickets de restauration et codification) : pile Docker Compose, pipeline Jenkins de déploiement continu et configuration de Jenkins.

Projet de l'examen pratique DevOps, Master 2 SI-SR, UADB, 2026-2027.

## Architecture multi-dépôts

| Dépôt | Rôle | Image Docker Hub |
|---|---|---|
| [backend-ci](https://github.com/uadb-tickets-codif/backend-ci) | API NestJS, CI backend | `groupe9/backend` |
| [frontend-ci](https://github.com/uadb-tickets-codif/frontend-ci) | Interface Next.js, CI frontend | `groupe9/frontend` |
| **deployment-cd** (ce dépôt) | Compose, Jenkins, CD | n/a |

### Flux de déploiement

```mermaid
flowchart LR
  A[Push sur develop<br/>backend-ci ou frontend-ci] --> B[Pipeline CI Jenkins<br/>build, tests, scans]
  B --> C[(Docker Hub<br/>groupe9/backend et frontend)]
  B --> D[Déclenche le job deployment-cd<br/>avec le tag construit]
  D --> E[Pull des images]
  E --> F[Mise à jour sans interruption]
  F --> G[Health check et notification]
```

1. Un push sur `backend-ci` ou `frontend-ci` lance son pipeline, qui publie l'image avec un tag versionné (`1.0.<n° de build>`).
2. À la fin du pipeline, Jenkins déclenche automatiquement le job `deployment-cd` avec ce tag.
3. Le job récupère les images, met à jour les services sans interruption, vérifie la santé de la pile et notifie.

Le job `deployment-cd` peut aussi être lancé à la main (*Build with Parameters*) pour choisir les tags à déployer, ou se déclenche à un changement de ce dépôt (polling).

## Architecture de la pile

```mermaid
flowchart LR
  U[Navigateur] -->|3000| P[proxy nginx]
  U -->|3001| P
  P -->|3000| F[frontend Next.js]
  P -->|3001| B[backend NestJS]
  F -->|API_URL via proxy| P
  B --> D[(postgres 16)]
  B --> V1[[uploads_data]]
  D --> V2[[postgres_data]]
```

| Service | Image | Rôle | Exposition |
|---|---|---|---|
| `proxy` | `uadb-proxy:local` (nginx, configuration intégrée) | Point d'entrée unique, répartit entre les répliques | Ports **3000** (frontend) et **3001** (API) |
| `frontend` | `groupe9/frontend:<tag>` | Interface web | Interne |
| `backend` | `groupe9/backend:<tag>` | API REST | Interne |
| `postgres` | `postgres:16-alpine` | Base de données | Interne |

Volumes nommés : `postgres_data` (base) et `uploads_data` (pièces téléversées). Ils survivent à tout redéploiement. Réseau : `uadb-net`. Nom du projet Compose : `uadb-services`.

Le backend et le frontend ne publient aucun port : seul le proxy est exposé, ce qui permet de faire coexister deux répliques pendant une mise à jour.

## Contenu du dépôt

```text
docker-compose.yml      Pile applicative
.env                    Variables de démonstration
.env.example            Modèle des variables
nginx/
  Dockerfile            Image du proxy (configuration copiée dans l'image)
  default.conf          Configuration nginx
jenkins/
  Dockerfile            Image Jenkins (Docker CLI, Compose, Node 22)
  docker-compose.yml    Lancement de Jenkins
Jenkinsfile             Pipeline CD
```

## Variables d'environnement

Le `.env` contient uniquement des **valeurs de démonstration**, car le dépôt est public. Les vrais secrets (token Docker Hub, jeton Slack) ne sont jamais dans Git : ils sont stockés dans les *Credentials* de Jenkins.

| Variable | Rôle |
|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Base de données (mot de passe sans caractère spécial, il est intégré à l'URL de connexion) |
| `JWT_SECRET` | Clé de signature des jetons (obligatoire : le déploiement s'arrête si elle manque) |
| `BACKEND_IMAGE`, `FRONTEND_IMAGE` | Noms des images (`groupe9/backend`, `groupe9/frontend`) |
| `BACKEND_TAG`, `FRONTEND_TAG` | Versions déployées (`latest` par défaut) |

## Déploiement manuel

```sh
docker compose pull
docker compose up -d
docker compose ps
```

Choisir les versions :

```sh
BACKEND_TAG=1.0.4 FRONTEND_TAG=latest docker compose up -d
```

L'application est ensuite disponible sur `http://localhost:3000` (interface) et `http://localhost:3001/api` (documentation Swagger de l'API).

**Arrêt** : `docker compose down`. N'ajoutez **jamais** l'option `-v` : elle supprime les volumes et efface les données.

## Pipeline CD (Jenkinsfile)

Paramètres : `BACKEND_TAG` et `FRONTEND_TAG`.

| Étape | Rôle |
|---|---|
| Checkout | Récupération du dépôt |
| Vérification de la configuration | `docker compose config` (variables obligatoires présentes) |
| Récupération des images | `docker compose pull --ignore-buildable` |
| Base de données | Démarrage de PostgreSQL et attente de son état `healthy` |
| Backend : mise à jour sans interruption | Voir ci-dessous |
| Proxy | Reconstruit **seulement** si `nginx/` a changé |
| Frontend : mise à jour sans interruption | Voir ci-dessous |
| Health check | Appel de `/health` de l'API et de la page d'accueil, état des conteneurs et des versions |

Notification : la console Jenkins affiche une ligne `NOTIFICATION` (succès ou échec), et un message Slack est envoyé lorsque le credential `slack-token` est configuré.

### Mise à jour sans interruption

Pour le backend et le frontend, le pipeline applique la même séquence :

1. Si l'image demandée est déjà celle qui tourne, il ne fait rien.
2. Sinon, il démarre **une seconde réplique** avec la nouvelle version (`--scale service=2 --no-recreate`).
3. Il attend que la nouvelle réplique soit `healthy`. Si elle ne l'est pas, il la supprime et **l'ancienne version reste en service** (retour arrière automatique, le build échoue).
4. Il laisse quelques secondes au proxy pour découvrir les deux répliques (nginx re-résout les noms toutes les 2 secondes).
5. Il arrête puis supprime l'ancienne réplique.

Preuve : une boucle de requêtes lancée pendant le déploiement ne doit signaler aucune erreur.

### Limites connues

- Les migrations Prisma s'exécutent pendant que l'ancienne version tourne encore : elles doivent rester **compatibles avec l'ancien code** (ajouter une colonne plutôt que la renommer).
- Pendant les quelques secondes de coexistence du frontend, une page chargée depuis l'ancienne version peut réclamer un fichier statique qui n'existe que dans la nouvelle : un rechargement de la page règle le cas.
- Le proxy est un point unique : sa propre mise à jour recrée son conteneur, avec quelques secondes d'interruption. Elle n'a lieu que lorsque `nginx/` change.
- Jenkins pilote le Docker de la machine par le socket, en `root` : choix adapté à un projet pédagogique, à remplacer par un agent dédié en production.

## Jenkins

Jenkins tourne dans un conteneur, défini dans `jenkins/`.

```sh
cd jenkins
docker compose up -d --build
```

Accès : `http://localhost:8081` (le port 8080 est parfois occupé par WSL sous Windows). Le volume `jenkins_home` conserve la configuration.

| Élément | Valeur |
|---|---|
| Image | `jenkins/jenkins:lts-jdk21` complétée avec Docker CLI, Compose et Node 22 |
| Plugins | Git, GitHub, Pipeline, Docker Pipeline, Pipeline Stage View, Slack Notification |
| Credential `dockerhub-creds` | Utilisateur Docker Hub et token d'accès, pour publier les images |
| Credential `slack-token` | Jeton du bot Slack (facultatif) |
| Déclenchement | *Poll SCM* toutes les 2 minutes ; webhook GitHub possible via un tunnel (ngrok) |

Jobs : `backend-ci` et `frontend-ci` (*Multibranch Pipeline*), `deployment-cd` (*Pipeline from SCM*, branche `develop`).

## Sauvegarde et persistance

Sauvegarde de la base :

```sh
docker exec uadb-services-postgres-1 pg_dump -U uadb -d uadb -f /tmp/backup.sql
docker cp uadb-services-postgres-1:/tmp/backup.sql ./backup-uadb.sql
```

Ne jamais commiter ce fichier. Vérification de la persistance : créer des données (compte étudiant, recharge), redéployer avec `docker compose down` puis `up -d`, et constater que les données sont toujours présentes (`docker volume ls` montre `postgres_data` et `uploads_data`).

## Dépannage

| Symptôme | Cause et solution |
|---|---|
| `JWT_SECRET manquant` | Fichier `.env` absent ou incomplet : le recréer à partir de `.env.example` |
| Variables vides dans Jenkins | `.env` ignoré par un `.gitignore` : il doit être versionné |
| `error mounting ... not a directory` | Un montage de fichier relatif ne marche pas depuis Jenkins (le démon Docker est sur l'hôte) : la configuration nginx est donc copiée dans une image |
| `port is already allocated` | Un autre service utilise 3000 ou 3001 : l'arrêter |
| Jenkins répond autre chose sur 8080 | `wslrelay` occupe ce port : utiliser 8081 |
| Nouvelle réplique `unhealthy` | `docker compose logs backend` : souvent une migration ou la variable `DATABASE_URL` |

## Branches et contributions

`main` (stable), `develop` (intégration), `feature/<tâche>`. Toute modification passe par une Pull Request relue par un autre membre.

## Équipe

| Membre | Rôle |
|---|---|
| Mouhamadou Lamine COLY | Scrum master, Jenkins, pipeline CD, coordination |
| Ibrahima WATT | Docker Compose, proxy, mise à jour sans interruption, sécurité |
| Serigne Ismaila SOUANE | Backend : authentification, tickets |
| Ibrahima SYLLA | Backend : codification |
| Mamadou WADE | Frontend |
