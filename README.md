# TP-SGBD — Travaux pratiques PostgreSQL

Ce dépôt regroupe quatre travaux pratiques progressifs autour de PostgreSQL, pgAdmin et Docker Compose : création et administration d’une base, gestion des rôles, sauvegarde/restauration, optimisation des requêtes et organisation du stockage.

## Parcours des TP

Effectuez les TP dans l’ordre. Chaque guide détaille les objectifs, les prérequis, les commandes, les résultats attendus et les preuves à fournir.

| TP | Sujet | Prérequis | Guide |
|---|---|---|---|
| TP1 | Découvrir PostgreSQL et administrer une première base de données | Docker, Docker Compose et navigateur | [README TP1](./TP1/README.md) |
| TP2 | Sécuriser les accès à PostgreSQL avec les rôles et les permissions | TP1 terminé | [README TP2](./TP2/README.md) |
| TP3 | Sauvegarder, restaurer et préparer la reprise d’une base PostgreSQL | TP1 et TP2 terminés | [README TP3](./TP3/README.md) |
| TP4 | Optimiser les requêtes et organiser le stockage PostgreSQL | TP1 à TP3 terminés | [README TP4](./TP4/README.md) |

Les réponses aux questions et mini-exercices sont dans des fichiers séparés :

- [Questions et exercices du TP1](./TP1/Questions-Exercices.md)
- [Questions du TP2](./TP2/Questions.md)
- [Questions du TP3](./TP3/Questions.md)
- [Questions et mini-exercice du TP4](./TP4/Question.md)

## Environnement commun

Le point d’entrée Compose [`compose.yaml`](./compose.yaml) est à la racine du dépôt. Il inclut la définition des services de [`environnement/compose.yaml`](./environnement/compose.yaml) et charge automatiquement le fichier `.env`, également situé à la racine. Cette inclusion requiert Docker Compose v2.20 ou ultérieur. Depuis la racine, démarrez et vérifiez les services avec :

```bash
docker compose up -d
docker compose ps
```

Le serveur PostgreSQL est accessible par le service `postgres` sur le réseau Docker. pgAdmin est disponible dans un navigateur à l’adresse [http://localhost:8085](http://localhost:8085). Les identifiants locaux sont définis dans le fichier `.env` à la racine.

Les TP utilisent généralement la base `nova_services` et le compte d’administration `nova_admin`. Vérifiez toujours la base et le compte actifs avant une requête :

```sql
SELECT current_database(), session_user, current_user;
```

Ne partagez pas `.env`, les mots de passe ou les captures qui les révèlent. N’ajoutez pas `-v` à la commande `docker compose down` : cela supprimerait les données des volumes.

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| [`TP1/`](./TP1/) | Guides, questions et captures du premier TP |
| [`compose.yaml`](./compose.yaml) | Point d’entrée Compose utilisable depuis la racine |
| [`environnement/`](./environnement/) | Définition des services, scripts SQL et sauvegardes locales |
| `.env` | Variables locales à créer ; ne pas versionner ni partager |
| [`.gitignore`](./.gitignore) | Exclut notamment `.env`, les sauvegardes et les fichiers temporaires |
| [`TP2/`](./TP2/) | Guide de gestion des rôles, questions et captures |
| [`TP3/`](./TP3/) | Guide de sauvegarde et de restauration, questions et captures |
| [`TP4/`](./TP4/) | Guide d’optimisation et de tablespaces, questions et captures |

Chaque guide suit la même structure générale : prérequis, objectifs, fichiers du TP, environnement et précautions, étapes numérotées, puis captures et livrables. Les captures déjà disponibles sont intégrées aux guides ; les tableaux indiquent les preuves qui restent à produire.

## Arrêter les services

Pour arrêter les conteneurs sans supprimer les données, depuis la racine du dépôt :

```bash
docker compose stop
```

Pour les redémarrer :

```bash
docker compose start
docker compose ps
```
