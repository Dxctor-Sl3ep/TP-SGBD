# TP1 — Découvrir PostgreSQL et administrer une première base de données

## Prérequis

Docker avec Docker Compose, un navigateur et le fichier local `.env` à la racine du dépôt sont nécessaires. Ce premier TP ne demande pas d’avoir terminé un TP précédent.

## Objectifs

À la fin du TP, vous aurez :

- démarré PostgreSQL et pgAdmin avec Docker Compose ;
- créé la base `nova_services`, son schéma et ses tables ;
- importé les données de départ et exécuté des requêtes SQL ;
- vérifié les contraintes, les transactions et la persistance des données ;
- réalisé quelques contrôles d’administration.

## Fichiers du TP

| Fichier | Rôle |
|---|---|
| [`../environnement/compose.yaml`](../environnement/compose.yaml) | Configuration des conteneurs PostgreSQL et pgAdmin |
| `.env` (à la racine) | Identifiants locaux nécessaires au démarrage ; ne pas le transmettre |
| [`../.gitignore`](../.gitignore) | Exclut les secrets et sauvegardes locales du dépôt |
| [`../environnement/sql/01_structure.sql`](../environnement/sql/01_structure.sql) | Création du schéma, des tables et contraintes |
| [`../environnement/sql/02_donnees.sql`](../environnement/sql/02_donnees.sql) | Import des données initiales |
| [`../environnement/sql/03_requetes.sql`](../environnement/sql/03_requetes.sql) | Requêtes de consultation |
| [`Questions-Exercices.md`](./Questions-Exercices.md) | Réponses aux questions et solutions des mini-exercices |

## Environnement et précautions

Les ressources d’exécution sont regroupées dans [`../environnement/`](../environnement/) ; `.env` et `.gitignore` restent à la racine. Lancez les commandes Docker Compose depuis la racine avec `--env-file .env -f environnement/compose.yaml`. Le serveur pgAdmin est accessible à l’adresse [http://localhost:8085](http://localhost:8085) ; les identifiants sont définis dans `.env`. Ne partagez jamais ce fichier ni les mots de passe qu’il contient.

Les scripts de structure et de données sont à exécuter une seule fois dans `nova_services`. Ne supprimez pas les volumes Docker : ils contiennent les données du laboratoire.

## 1. Préparer l’environnement

Vous devez avoir Docker avec Docker Compose et un navigateur. Vérifiez Docker depuis un terminal :

```bash
docker --version
docker compose version
```

Le fichier `.env` à la racine définit les deux comptes indépendants : le compte PostgreSQL et le compte de connexion à pgAdmin. Comme `compose.yaml` se trouve dans `environnement/`, passez `--env-file .env` aux commandes Compose exécutées depuis la racine.

Vérifiez qu’il contient les variables suivantes :

```dotenv
POSTGRES_USER=nova_admin
POSTGRES_PASSWORD=remplacer_par_un_secret_postgres_unique
POSTGRES_DB=postgres

PGADMIN_DEFAULT_EMAIL=admin@nova.example.com
PGADMIN_DEFAULT_PASSWORD=remplacer_par_un_autre_secret_unique
```

Remplacez les deux valeurs d’exemple par **deux mots de passe distincts de 16 caractères minimum**. Pour simplifier la configuration, n’utilisez pas d’apostrophe dans les mots de passe. Ne publiez pas et ne remettez pas le fichier `.env`.

## 2. Démarrer les services

Depuis la racine du dépôt, démarrez les conteneurs :

```bash
docker compose --env-file .env -f environnement/compose.yaml up -d
docker compose --env-file .env -f environnement/compose.yaml ps
```

Attendez que `postgres` affiche l’état `healthy` et que `pgadmin` soit démarré. Au premier lancement, Docker doit éventuellement télécharger les images et PostgreSQL initialise son stockage.

En cas de problème, consultez les journaux :

```bash
docker compose --env-file .env -f environnement/compose.yaml logs --tail=50 postgres
docker compose --env-file .env -f environnement/compose.yaml logs --tail=50 pgadmin
```

**Démarrage des services :**

![Docker Compose : PostgreSQL healthy et pgAdmin démarré](images/compose-up-ps.png)

## 3. Ouvrir pgAdmin et enregistrer PostgreSQL

1. Ouvrez [http://localhost:8085](http://localhost:8085).
2. Connectez-vous avec `PGADMIN_DEFAULT_EMAIL` et `PGADMIN_DEFAULT_PASSWORD` définis dans `.env`.
3. Dans l’arborescence, faites un clic droit sur **Servers**, puis choisissez **Register → Server**.
4. Dans l’onglet **General**, entrez `Nova Services` comme nom.
5. Dans l’onglet **Connection**, entrez :

   | Champ | Valeur |
   |---|---|
   | Host name/address | `postgres` |
   | Port | `5432` |
   | Maintenance database | `postgres` |
   | Username | `nova_admin` |
   | Password | Valeur de `POSTGRES_PASSWORD` |

6. Cliquez sur **Save**.

Dans le conteneur pgAdmin, `localhost` désigne pgAdmin lui-même. Le nom `postgres` est le nom du service PostgreSQL sur le réseau Docker.

**Ouverture de pgAdmin :**

![Page d’accueil de pgAdmin](images/pgadmin.png)

## 4. Créer la base `nova_services`

Dans pgAdmin :

1. Faites un clic droit sur **Databases**, puis **Create → Database**.
2. Saisissez `nova_services` comme nom et choisissez `nova_admin` comme propriétaire (**Owner**).
3. Enregistrez, puis faites un clic droit sur `nova_services` et ouvrez **Query Tool**.
4. Vérifiez la base et l’utilisateur actifs :

```sql
SELECT
    current_database() AS base_actuelle,
    current_user AS utilisateur,
    version() AS version_postgresql;
```

Le résultat doit indiquer `nova_services`, `nova_admin` et PostgreSQL 17.x. Exécutez les scripts suivants dans cette base, et non dans la base `postgres`.

**Vérification de la connexion à `nova_services` :**

![Query Tool connecté à nova_services avec nova_admin](images/Querry-tool.png)

## 5. Créer le schéma et les tables

Dans le **Query Tool** de `nova_services`, ouvrez [`../environnement/sql/01_structure.sql`](../environnement/sql/01_structure.sql), copiez son contenu dans l’éditeur si nécessaire, puis exécutez le script complet.

Actualisez l’arborescence et développez **Schemas → ventes → Tables**. Quatre tables doivent apparaître :

- `clients` : clients de l’entreprise ;
- `produits` : catalogue et stock ;
- `commandes` : commandes des clients ;
- `lignes_commande` : produits présents dans les commandes.

Le script crée également les clés primaires et étrangères, les contraintes `NOT NULL`, `UNIQUE` et `CHECK`. **Ce script est prévu pour une base neuve : ne le relancez pas si les objets existent déjà.**

Les captures suivantes montrent également les quatre tables du schéma `ventes` dans le résultat d’une requête de vérification :

![Résultat listant les quatre tables du schéma ventes](images/tables.png)

![Liste détaillée des quatre tables du schéma ventes](images/liste-des-4tables.png)

## 6. Importer les données initiales

Toujours dans le Query Tool de `nova_services`, ouvrez [`../environnement/sql/02_donnees.sql`](../environnement/sql/02_donnees.sql) et exécutez-le **une seule fois**, après le script de structure.

Vérifiez les volumes de données :

```sql
SELECT 'clients' AS table_nom, COUNT(*) AS nombre FROM ventes.clients
UNION ALL
SELECT 'produits', COUNT(*) FROM ventes.produits
UNION ALL
SELECT 'commandes', COUNT(*) FROM ventes.commandes
UNION ALL
SELECT 'lignes_commande', COUNT(*) FROM ventes.lignes_commande;
```

Résultats attendus : 5 clients, 5 produits, 4 commandes et 6 lignes de commande.

## 7. Consulter les données et exécuter les requêtes

Ouvrez [`../environnement/sql/03_requetes.sql`](../environnement/sql/03_requetes.sql). Ce fichier contient des requêtes pour :

1. afficher les clients ;
2. afficher les clients de Bordeaux ;
3. trier les produits du plus cher au moins cher ;
4. afficher les commandes avec le nom du client ;
5. calculer le montant de chaque commande.

Dans pgAdmin, sélectionnez une requête à la fois, puis cliquez sur **Execute** (ou appuyez sur **F5**). Le résultat apparaît dans **Data Output**.

Avant l’ajout de Farid, les montants des quatre commandes initiales sont :

| Commande | Client | Montant |
|---:|---|---:|
| 1 | Alice Martin | 99.70 |
| 2 | Bob Bernard | 189.90 |
| 3 | Alice Martin | 114.80 |
| 4 | Charlie Robert | 79.80 |

### Mini-exercice — Produits dont le stock est inférieur à 35

Exécutez cette requête :

```sql
SELECT nom, prix, stock
FROM ventes.produits
WHERE stock < 35
ORDER BY stock;
```

Les résultats attendus sont **Ecran 24 pouces** (stock 25) et **Station USB-C** (stock 30).

![Résultat des produits dont le stock est inférieur à 35](images/stock-inferieur-35.png)

## 8. Ajouter Farid, sa commande et deux claviers

Le jeu de données initial ne contient pas Farid. Ajoutez-le avant de créer sa commande. Exécutez chaque instruction une seule fois.

### Ajouter le client

```sql
INSERT INTO ventes.clients (nom, email, ville)
VALUES ('Farid Moreau', 'farid@example.com', 'Toulouse')
RETURNING id, nom, email;
```

### Créer sa commande

```sql
INSERT INTO ventes.commandes (client_id, statut)
SELECT id, 'en_attente'
FROM ventes.clients
WHERE email = 'farid@example.com'
RETURNING id, client_id, statut;
```

Vérifiez la commande :

```sql
SELECT co.id, cl.nom, co.statut
FROM ventes.commandes AS co
JOIN ventes.clients AS cl ON cl.id = co.client_id
WHERE cl.email = 'farid@example.com';
```

### Ajouter deux claviers

```sql
INSERT INTO ventes.lignes_commande (commande_id, produit_id, quantite, prix_unitaire)
SELECT co.id, p.id, 2, 49.90
FROM ventes.commandes AS co
JOIN ventes.clients AS cl ON cl.id = co.client_id
CROSS JOIN ventes.produits AS p
WHERE cl.email = 'farid@example.com'
  AND p.nom = 'Clavier';
```

Relancez la requête de calcul des montants dans `../environnement/sql/03_requetes.sql`. La commande de Farid doit afficher **99.80**. Les cinq montants attendus sont alors 99.70, 189.90, 114.80, 79.80 et 99.80.

> **Attention :** l’adresse email du client est unique et la clé primaire de `lignes_commande` empêche d’ajouter deux fois le même produit à la même commande. Si vous avez déjà exécuté ces insertions, ne les relancez pas.

![Ajout des deux claviers à la commande de Farid](images/Ajout-clavier.png)

![Montant calculé pour les cinq commandes, dont celle de Farid](images/montant-commande.png)

## 9. Tester les contraintes d’intégrité

Dans pgAdmin, vérifiez que **Auto-commit** est activé. Exécutez chacun des tests ci-dessous séparément. Ces erreurs sont attendues : PostgreSQL doit refuser les données incorrectes.

### 9.1 Prix négatif — contrainte `produits_prix_positif`

```sql
INSERT INTO ventes.produits (nom, prix, stock)
VALUES ('Produit incorrect', -10.00, 5);
```

L’insertion doit être rejetée par le `CHECK` sur le prix.

### 9.2 Email déjà utilisé — contrainte `clients_email_unique`

```sql
INSERT INTO ventes.clients (nom, email, ville)
VALUES ('Autre Alice', 'alice@example.com', 'Lille');
```

L’insertion doit être rejetée par la contrainte `UNIQUE`.

![Refus de l’email déjà utilisé par la contrainte clients_email_unique](images/erreur-duplication.png)

### 9.3 Client inexistant — contrainte `commandes_client_fk`

```sql
INSERT INTO ventes.commandes (client_id, statut)
VALUES (999999, 'en_attente');
```

L’insertion doit être rejetée par la clé étrangère.

![Refus d’une commande associée à un client inexistant](images/client-id9999.png)

### 9.4 Suppression d’un client référencé — contrainte `commandes_client_fk`

```sql
DELETE FROM ventes.clients
WHERE email = 'alice@example.com';
```

La suppression doit être rejetée parce que des commandes référencent Alice.

![Refus de supprimer un client référencé par une commande](images/refus-suppression.png)

Pour chaque test, notez la contrainte, le problème évité et le message d’erreur principal. Choisissez deux tests à expliquer dans votre compte rendu. Si pgAdmin indique `current transaction is aborted`, exécutez `ROLLBACK;` avant de continuer et vérifiez que l’auto-commit est activé.

## 10. Annuler une modification avec `ROLLBACK`

Exécutez ces instructions dans le même Query Tool.

### Vérifier le stock initial

```sql
SELECT nom, stock
FROM ventes.produits
WHERE nom = 'Clavier';
```

Le stock initial attendu est **40**.

![Stock initial du clavier : 40](images/stock-origine.png)

### Modifier temporairement le stock

```sql
BEGIN;

UPDATE ventes.produits
SET stock = stock - 2
WHERE nom = 'Clavier';

SELECT nom, stock
FROM ventes.produits
WHERE nom = 'Clavier';
```

Dans la transaction, le stock doit être **38**.

![Stock temporaire du clavier : 38 dans la transaction](images/stock-2.png)

### Annuler et vérifier

```sql
ROLLBACK;

SELECT nom, stock
FROM ventes.produits
WHERE nom = 'Clavier';
```

Après le `ROLLBACK`, le stock doit être revenu à **40**. Ne laissez pas de transaction ouverte.

![Stock revenu à 40 après ROLLBACK](images/stock-retour-origine.png)

## 11. Réaliser les contrôles d’administration

### Lister les tables du schéma

```sql
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema = 'ventes'
  AND table_type = 'BASE TABLE'
ORDER BY table_name;
```

Quatre tables doivent apparaître.

### Consulter la taille de la base

```sql
SELECT
    current_database() AS base,
    pg_size_pretty(pg_database_size(current_database())) AS taille;
```

### Consulter la taille totale des tables

```sql
SELECT
    relname AS table_nom,
    pg_size_pretty(pg_total_relation_size(relid)) AS taille_totale
FROM pg_stat_user_tables
WHERE schemaname = 'ventes'
ORDER BY pg_total_relation_size(relid) DESC;
```

La taille totale inclut notamment les données et les index. Les valeurs peuvent varier selon l’environnement.

**Taille de la base :**

![Résultat de pg_database_size pour nova_services](images/taille-base.png)

**Taille totale des tables :**

![Résultats de pg_total_relation_size pour les tables du schéma ventes](images/taille-tables.png)

## 12. Vérifier la persistance des données

Après l’ajout de Farid, le nombre de clients doit être **6**. Vérifiez-le dans pgAdmin :

```sql
SELECT COUNT(*) AS nombre_clients
FROM ventes.clients;
```

Depuis la racine du dépôt, arrêtez et supprimez les conteneurs :

```bash
docker compose --env-file .env -f environnement/compose.yaml down
```

**N’ajoutez pas `-v`** : cette option supprimerait aussi les volumes et les données du TP.

Recréez les conteneurs et attendez que PostgreSQL soit `healthy` :

```bash
docker compose --env-file .env -f environnement/compose.yaml up -d
docker compose --env-file .env -f environnement/compose.yaml ps
```

Reconnectez-vous au serveur dans pgAdmin, ouvrez un nouveau Query Tool sur `nova_services` et relancez le comptage. Le résultat doit toujours être **6**.

**Avant l’arrêt des conteneurs :**

![Nombre de clients avant docker compose down : 6](<images/persistance 1.png>)

**Arrêt et redémarrage des conteneurs avec les volumes conservés :**

![Sortie docker compose down puis redémarrage avec PostgreSQL healthy](images/persistance-down.png)

**Après reconnexion à la base :**

![Nombre de clients après recréation des conteneurs : 6](images/persistance-3.png)

## 13. Vérification facultative avec `psql`

Depuis la racine du dépôt :

```bash
docker compose --env-file .env -f environnement/compose.yaml exec postgres psql -h 127.0.0.1 -U nova_admin -d nova_services -W
```

Saisissez le mot de passe PostgreSQL défini dans `.env`, puis exécutez :

```sql
SELECT current_database(), current_user;
SELECT COUNT(*) FROM ventes.clients;
\dt ventes.*
\q
```

`\dt` et `\q` sont des commandes propres au client `psql` ; elles ne s’exécutent pas dans le Query Tool de pgAdmin. Cette vérification est facultative.

## 14. Captures et livrables

Les captures disponibles sont intégrées aux étapes correspondantes. Ne faites pas apparaître de mot de passe, le contenu du fichier `.env` ou d’autre identifiant sensible dans une capture.

Répondez aux questions dans [`Questions-Exercices.md`](./Questions-Exercices.md). Le compte rendu doit notamment inclure les résultats, deux contraintes expliquées, les trois preuves du `ROLLBACK` et le nombre de clients avant/après redémarrage.

## 15. Dépannage

| Problème | Vérification ou solution |
|---|---|
| Le port `8085` est déjà utilisé | Modifiez le port hôte dans `../environnement/compose.yaml`, par exemple `127.0.0.1:8086:80`, puis ouvrez `http://localhost:8086`. |
| pgAdmin ne trouve pas PostgreSQL | Dans la configuration du serveur, utilisez l’hôte `postgres` et le port `5432`. |
| L’authentification PostgreSQL échoue | Utilisez le mot de passe `POSTGRES_PASSWORD`, et non le mot de passe de pgAdmin. |
| Le schéma `ventes` n’apparaît pas | Vérifiez que le Query Tool est ouvert sur `nova_services`, exécutez le script de structure une fois, puis actualisez l’arborescence. |
| `relation already exists` | Le script de structure a déjà été exécuté ; ne le relancez pas sur la même base. |
| `duplicate key value` pendant l’import | Les données ont probablement déjà été importées ; le script de données ne doit être exécuté qu’une fois. |
| `current transaction is aborted` | Exécutez `ROLLBACK;`, corrigez la cause et reprenez avec l’auto-commit activé. |
| Un changement dans `.env` ne s’applique pas | Les variables PostgreSQL initialisent le compte au premier démarrage du volume ; elles ne changent pas automatiquement un compte déjà créé. |

Ne supprimez pas les volumes pour résoudre un simple problème d’authentification.

## 16. Fin de séance et critères de réussite

Depuis la racine du dépôt, arrêtez les conteneurs sans supprimer les données :

```bash
docker compose --env-file .env -f environnement/compose.yaml stop
```

Pour reprendre plus tard :

```bash
docker compose --env-file .env -f environnement/compose.yaml start
docker compose --env-file .env -f environnement/compose.yaml ps
```