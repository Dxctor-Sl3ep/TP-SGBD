# TP2 — Sécuriser les accès à PostgreSQL avec les rôles et les permissions

## Prérequis

Le TP1 doit être terminé : PostgreSQL et pgAdmin sont disponibles, `nova_services` existe et le schéma `ventes` contient ses quatre tables.

## Objectifs

À la fin du TP, vous aurez :

- créé deux rôles de groupe et deux comptes de connexion ;
- attribué à Alice un accès en lecture seule et à l’application des droits d’écriture ciblés ;
- vérifié les autorisations et les refus avec des connexions distinctes ;
- contrôlé les privilèges effectifs et testé la désactivation temporaire d’Alice.

## Fichiers du TP

| Fichier | Rôle |
|---|---|
| [`TP2 — Sécuriser les accès à PostgreSQL avec les rôles et les permissions.pdf`](./TP2%20%E2%80%94%20S%C3%A9curiser%20les%20acc%C3%A8s%20%C3%A0%20PostgreSQL%20avec%20les%20r%C3%B4les%20et%20les%20permissions.pdf) | Sujet du TP |
| [`images/`](./images/) | Captures d’écran disponibles |

## Environnement et précautions

Les commandes Docker utilisent le fichier [`../environnement/compose.yaml`](../environnement/compose.yaml) et doivent être lancées depuis la racine avec `--env-file .env -f environnement/compose.yaml`. Les requêtes d’administration s’exécutent dans le Query Tool de `nova_services` avec `nova_admin` et Auto commit activé. Utilisez des connexions pgAdmin distinctes pour `alice_analyste` et `nova_app`, et vérifiez toujours `session_user` avant les tests.

Définissez les mots de passe dans pgAdmin ; ne les inscrivez pas dans les scripts, les README ou les captures.

## 1. Vérifier la connexion d’administration

Démarrez les services depuis la racine du dépôt si nécessaire. Si votre terminal est dans `TP2`, revenez à la racine avec `cd ..` :

```bash
docker compose --env-file .env -f environnement/compose.yaml up -d
docker compose --env-file .env -f environnement/compose.yaml ps
```

Dans pgAdmin, ouvrez le **Query Tool** de `nova_services` sur le serveur **Nova Services**, connecté avec `nova_admin`. Activez **Auto commit?** via la flèche à côté du bouton d’exécution, puis vérifiez la session :

```sql
SELECT
    current_database() AS base,
    session_user AS compte_connecte,
    current_user AS role_actif;
```

La base doit être `nova_services` et les deux rôles doivent être `nova_admin`.

![Vérification de la session d'administration](images/nova-admin.png)

## 2. Créer les rôles et les comptes

Exécutez une seule fois les commandes suivantes dans le Query Tool de `nova_admin` :

```sql
CREATE ROLE nova_lecture NOLOGIN;
CREATE ROLE nova_application NOLOGIN;

CREATE ROLE alice_analyste LOGIN INHERIT
    NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS;
CREATE ROLE nova_app LOGIN INHERIT
    NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS;
```

Définissez ensuite un mot de passe unique pour chaque compte dans pgAdmin : actualisez **Login/Group Roles**, ouvrez les propriétés du rôle, puis saisissez le mot de passe dans **Definition → Password**. Ne mettez aucun mot de passe dans un script, le README ou une capture.

Attribuez les comptes aux groupes :

```sql
GRANT nova_lecture TO alice_analyste;
GRANT nova_application TO nova_app;
```

Vérifiez les appartenances :

```sql
SELECT groupe.rolname AS groupe, membre.rolname AS membre
FROM pg_auth_members AS appartenance
JOIN pg_roles AS groupe ON groupe.oid = appartenance.roleid
JOIN pg_roles AS membre ON membre.oid = appartenance.member
WHERE groupe.rolname IN ('nova_lecture', 'nova_application')
ORDER BY groupe.rolname, membre.rolname;
```

Résultat attendu : `nova_lecture` / `alice_analyste` et `nova_application` / `nova_app`.

![Création des rôles et comptes](images/Creation-roles.png)

![Attribution des comptes aux rôles de groupe](images/attribution-roles.png)

## 3. Accorder uniquement les droits nécessaires

Toujours avec `nova_admin`, retirez les droits par défaut de `PUBLIC`, puis attribuez les permissions demandées :

```sql
REVOKE ALL PRIVILEGES ON DATABASE nova_services FROM PUBLIC;
REVOKE ALL PRIVILEGES ON SCHEMA ventes FROM PUBLIC;
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
REVOKE ALL PRIVILEGES ON ALL TABLES IN SCHEMA ventes FROM PUBLIC;

GRANT CONNECT ON DATABASE nova_services TO nova_lecture, nova_application;
GRANT USAGE ON SCHEMA ventes TO nova_lecture, nova_application;

GRANT SELECT ON TABLE
    ventes.clients,
    ventes.produits,
    ventes.commandes,
    ventes.lignes_commande
TO nova_lecture, nova_application;

GRANT INSERT ON TABLE
    ventes.clients,
    ventes.commandes,
    ventes.lignes_commande
TO nova_application;

GRANT UPDATE (stock) ON TABLE ventes.produits TO nova_application;
GRANT UPDATE (statut) ON TABLE ventes.commandes TO nova_application;
```

Les permissions attendues sont :

| Compte | Lecture | Écriture autorisée |
|---|---|---|
| `alice_analyste` | `SELECT` sur les quatre tables | Aucune |
| `nova_app` | `SELECT` sur les quatre tables | `INSERT` sur clients, commandes et lignes de commande ; `UPDATE` uniquement sur `produits.stock` et `commandes.statut` |

Aucun de ces comptes ne doit pouvoir supprimer des lignes ni créer ou supprimer les tables du schéma `ventes`.

## 4. Enregistrer les connexions de test dans pgAdmin

Dans pgAdmin, clic droit sur **Servers → Register → Server** et créez ces deux connexions :

| Champ | Nova — Alice | Nova — Application |
|---|---|---|
| Name | `Nova — Alice` | `Nova — Application` |
| Host name/address | `postgres` | `postgres` |
| Port | `5432` | `5432` |
| Maintenance database | `nova_services` | `nova_services` |
| Username | `alice_analyste` | `nova_app` |
| Password | Mot de passe propre à Alice | Mot de passe propre à l’application |

Ouvrez le Query Tool de `nova_services` pour chaque connexion, puis vérifiez l’identité :

```sql
SELECT current_database(), session_user, current_user;
```

Vérifiez toujours `session_user` avant les tests : une opération exécutée par erreur sous `nova_admin` ne prouve pas les droits du compte testé.

![Session connectée comme Alice](images/alice.png)

![Session connectée comme nova_app](images/nova-app.png)

## 5. Tester les droits d’Alice

Dans le Query Tool de **Nova — Alice**, exécutez les requêtes séparément.

### Lecture autorisée

```sql
SELECT id, nom, email, ville
FROM ventes.clients
ORDER BY id;
```

La lecture doit réussir. Cette capture montre le résultat obtenu avec le compte Alice :

![Lecture des clients autorisée pour Alice](images/select-alice.png)

### Écritures refusées

```sql
UPDATE ventes.produits
SET stock = stock
WHERE FALSE;
```

Résultat attendu : `permission denied for table produits`.

![Mise à jour des produits refusée pour Alice](images/permission-denied-alice.png)

```sql
INSERT INTO ventes.clients (nom, email, ville)
SELECT 'Test Alice', 'test-alice@example.com', 'Bordeaux'
WHERE FALSE;
```

Résultat attendu : refus d’accès à la table `clients`.

![Insertion dans clients refusée pour Alice](images/alice-refus2.png)

Vérification complémentaire, sans capture obligatoire :

```sql
DELETE FROM ventes.commandes
WHERE FALSE;
```

La suppression doit également être refusée. La clause `WHERE FALSE` évite de modifier des lignes, mais PostgreSQL vérifie tout de même les permissions de l’opération.

![Suppression dans commandes refusée pour Alice](images/alice-peut-pas-supp.png)

## 6. Tester les droits de l’application

Dans **Nova — Application**, exécutez chaque bloc séparément.

### Tester un `INSERT` sans conserver la ligne

```sql
BEGIN;

INSERT INTO ventes.clients (nom, email, ville)
VALUES ('Client Test TP2', 'client-test-tp2@example.com', 'Bordeaux')
RETURNING id, nom, email;
```

L’insertion doit réussir dans la transaction. Annulez-la et confirmez que la ligne n’existe pas :

```sql
ROLLBACK;

SELECT *
FROM ventes.clients
WHERE email = 'client-test-tp2@example.com';
```

La requête de vérification doit retourner zéro ligne. La capture disponible montre l’insertion avant son annulation ; elle ne prouve pas à elle seule le `ROLLBACK`.

![Insertion de test dans la transaction de l'application](images/test-application.png)

### Mettre à jour le stock, puis annuler

```sql
BEGIN;

UPDATE ventes.produits
SET stock = stock + 1
WHERE nom = 'Clavier'
RETURNING id, nom, stock;
```

Le stock doit atteindre **41** dans la transaction. Faites immédiatement `ROLLBACK;` :

```sql
ROLLBACK;
```

**La capture obligatoire montrant le stock à 41 n’est pas présente dans le dossier** : prenez-la avant d’annuler la transaction.

### Vérifier les droits limités et les refus

Cette mise à jour est permise, même si aucune ligne n’est modifiée :

```sql
UPDATE ventes.commandes
SET statut = statut
WHERE FALSE;
```

La mise à jour d’une autre colonne est interdite :

```sql
UPDATE ventes.produits
SET prix = prix
WHERE FALSE;
```

Résultat attendu : `permission denied for table produits`.

![Modification du prix refusée pour l'application](images/refus-application.png)

La suppression doit aussi être refusée :

```sql
DELETE FROM ventes.commandes
WHERE FALSE;
```

![Suppression dans commandes refusée pour l'application](images/refus2-app.png)

## 7. Vérifier la protection du schéma

Avec `nova_admin`, créez une table de test :

```sql
CREATE TABLE ventes.tp2_test_suppression (
    id INTEGER PRIMARY KEY
);
```

Avec `nova_app`, essayez de la supprimer :

```sql
DROP TABLE ventes.tp2_test_suppression;
```

La suppression doit échouer : `nova_app` n’est pas propriétaire de la table. Essayez également de créer une table :

```sql
CREATE TABLE ventes.tp2_creation_interdite (
    id INTEGER
);
```

Résultat attendu : `permission denied for schema ventes`.

![Création de la table de test par nova_admin](images/creation-table-admin.png)

![Suppression de la table de test par nova_admin](images/drop-autorise-admin.png)

Nettoyez ensuite la table de test avec `nova_admin` :

```sql
DROP TABLE ventes.tp2_test_suppression;
```

## 8. Retirer puis rétablir un privilège (facultatif)

Avec `nova_admin`, retirez temporairement le droit de mise à jour du stock :

```sql
REVOKE UPDATE (stock) ON TABLE ventes.produits FROM nova_application;
```

Avec `nova_app`, la mise à jour suivante doit échouer :

```sql
UPDATE ventes.produits
SET stock = stock
WHERE FALSE;
```

Rétablissez **obligatoirement** le droit avec `nova_admin`, puis vérifiez que `nova_app` peut de nouveau exécuter la mise à jour :

```sql
GRANT UPDATE (stock) ON TABLE ventes.produits TO nova_application;
```

![Rétablissement du droit de mise à jour du stock](images/grant-succes-admin.png)

## 9. Vérifier les permissions effectives

Avec `nova_admin`, vérifiez les droits d’Alice :

```sql
SELECT
    has_database_privilege('alice_analyste', 'nova_services', 'CONNECT') AS alice_connexion,
    has_schema_privilege('alice_analyste', 'ventes', 'USAGE') AS alice_schema,
    has_table_privilege('alice_analyste', 'ventes.clients', 'SELECT') AS alice_lecture,
    has_table_privilege('alice_analyste', 'ventes.clients', 'INSERT') AS alice_insertion;
```

Résultat attendu : `true, true, true, false`.

![Permissions effectives d'Alice](images/permission1.png)

Vérifiez les droits ciblés de l’application :

```sql
SELECT
    has_column_privilege('nova_app', 'ventes.produits', 'stock', 'UPDATE') AS modification_stock,
    has_column_privilege('nova_app', 'ventes.produits', 'prix', 'UPDATE') AS modification_prix,
    has_table_privilege('nova_app', 'ventes.commandes', 'DELETE') AS suppression_commandes;
```

Résultat attendu : `true, false, false`. **La capture disponible `permission2.png` affiche `false, false, false`** : elle ne correspond pas au résultat attendu et ne doit pas servir de preuve finale. Après avoir rétabli le droit de mise à jour du stock à l’étape précédente, relancez cette requête et refaites la capture si la première valeur reste `false`.

![Capture existante des permissions de l'application, à refaire si nécessaire](images/permission2.png)

## 10. Désactiver puis réactiver Alice

Avec `nova_admin`, désactivez temporairement les nouvelles connexions d’Alice :

```sql
ALTER ROLE alice_analyste NOLOGIN;
```

Depuis la racine du dépôt, lancez :

```bash
docker compose --env-file .env -f environnement/compose.yaml exec postgres psql -h 127.0.0.1 -U alice_analyste -d nova_services -W
```

Saisissez le mot de passe d’Alice à l’invite. La connexion doit être refusée avec un message indiquant que le rôle n’est pas autorisé à se connecter. Ne laissez apparaître aucun mot de passe dans la capture.

Avec `nova_admin`, terminez les sessions existantes d’Alice, puis réactivez-la immédiatement :

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE usename = 'alice_analyste'
  AND pid <> pg_backend_pid();

ALTER ROLE alice_analyste LOGIN;
```

Reconnectez **Nova — Alice** dans pgAdmin et vérifiez de nouveau qu’elle peut lire `ventes.clients`.

![Désactivation du compte Alice](images/desactiver-alice.png)

La capture de terminal existante (`alice-refus-docker.png`) contient des éléments du prompt local. Avant de la partager, recadrez ou masquez le nom d’utilisateur et le chemin affichés ; refaites la capture si nécessaire. Une preuve après réactivation est également conseillée.

## 11. Matrice récapitulative

| Opération | Alice | Application |
|---|---|---|
| Connexion à `nova_services` | Autorisée, sauf pendant `NOLOGIN` | Autorisée |
| `SELECT` sur les quatre tables | Autorisé | Autorisé |
| `INSERT` clients, commandes, lignes de commande | Refusé | Autorisé |
| `UPDATE ventes.produits.stock` | Refusé | Autorisé |
| `UPDATE ventes.commandes.statut` | Refusé | Autorisé |
| `UPDATE` d’une autre colonne | Refusé | Refusé |
| `DELETE` | Refusé | Refusé |
| Créer une table dans `ventes` | Refusé | Refusé |
| Supprimer une table dont le compte n’est pas propriétaire | Refusé | Refusé |

## 12. Captures et livrables

Les captures déjà disponibles sont intégrées aux étapes correspondantes. Les preuves obligatoires à fournir sont :

| Preuve | Capture disponible |
|---|---|
| Lecture autorisée pour Alice | Oui : résultat du `SELECT` avec Alice |
| Écriture refusée pour Alice | Oui : refus de mise à jour et refus d’insertion |
| Modification du stock autorisée pour l’application (stock à 41 dans une transaction) | À réaliser : annuler ensuite la transaction avec `ROLLBACK` |
| Modification du prix refusée pour l’application | Oui |
| Connexion refusée après désactivation d’Alice | Capture existante à recadrer ou anonymiser avant partage |

Les captures des appartenances, des identités de connexion, des privilèges effectifs et de la protection du schéma complètent la matrice. Vérifiez aussi que la capture des permissions de l’application affiche bien `true, false, false`.

## 13. Dépannage

| Problème | Vérification ou solution |
|---|---|
| `fe_sendauth: no password supplied` | Le champ **Password** du serveur pgAdmin est vide ou le mot de passe n’a pas été défini pour le rôle PostgreSQL. Vérifiez les propriétés du compte et la fiche de connexion. |
| Connexion refusée pour le mauvais compte | Vérifiez le nom du serveur dans pgAdmin et `session_user`. Alice doit utiliser `alice_analyste`, l’application `nova_app`, jamais `nova_admin`. |
| pgAdmin ne trouve pas PostgreSQL | Pour les connexions créées dans pgAdmin, utilisez l’hôte `postgres` et le port `5432`. |
| Une opération interdite réussit | Vérifiez `session_user` et `current_user` : vous êtes probablement connecté comme `nova_admin` ou avec un rôle inattendu. |
| `current transaction is aborted` | Exécutez `ROLLBACK;` seul, puis reprenez avec l’auto-commit activé. |
| Un rôle existe déjà | Les commandes `CREATE ROLE` ne sont à lancer qu’une seule fois. Ne supprimez pas les rôles sans vérifier leurs dépendances. |
| La vérification du stock retourne `false` | Avec `nova_admin`, rétablissez `GRANT UPDATE (stock) ...`, puis relancez la requête de permissions effectives. |

