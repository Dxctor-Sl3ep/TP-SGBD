# TP3 — Sauvegarder, restaurer et préparer la reprise d’une base PostgreSQL

## Prérequis

TP1 et TP2 sont terminés. PostgreSQL et pgAdmin sont disponibles, `nova_services` contient le schéma `ventes` et ses quatre tables, et les rôles du TP2 sont configurés.

## Objectifs

- Définir une stratégie de sauvegarde et comprendre RPO et RTO.
- Créer et vérifier une sauvegarde logique avec `pg_dump`.
- Exporter séparément les rôles PostgreSQL.
- Simuler une suppression accidentelle sur une copie.
- Restaurer l’état sauvegardé dans une nouvelle base avec `pg_restore`.
- Vérifier les données, les relations et les permissions après restauration.
- Mesurer la durée de restauration et préparer une procédure de reprise.

## Fichiers du TP

| Fichier | Rôle |
|---|---|
| [`TP3 — Sauvegarder, restaurer et préparer la reprise d’une base PostgreSQL.pdf`](./TP3%20%E2%80%94%20Sauvegarder%2C%20restaurer%20et%20pr%C3%A9parer%20la%20reprise%20d%E2%80%99une%20base%20PostgreSQL.pdf) | Sujet du TP |
| [`Questions.md`](./Questions.md) | Réponses aux questions de compréhension |
| [`images/`](./images/) | Captures d’écran du TP |

## Environnement et précautions

Les commandes Docker utilisent le fichier [`../environnement/compose.yaml`](../environnement/compose.yaml) et doivent être lancées depuis la racine avec `--env-file .env -f environnement/compose.yaml`. Les requêtes SQL se font dans pgAdmin avec `nova_admin`. Vérifiez `current_database()` avant chaque commande : la création des bases se fait dans `postgres`, tandis que les contrôles de données se font dans la base concernée.

Ne modifiez pas `nova_services` après avoir enregistré l’état de référence. Gardez les sauvegardes et les fichiers exportés hors du dépôt et ne partagez pas de mots de passe.

## Stratégie proposée

| Élément | Choix |
|---|---|
| Objectif RPO | 24 heures maximum |
| Objectif RTO | 30 minutes pour cet environnement de laboratoire |
| Méthode | Sauvegarde logique complète de la structure, des données et des permissions de la base |
| Fréquence | Toutes les 12 heures |
| Rôles | Export séparé après une modification des comptes ou de leurs appartenances |
| Conservation | Historique de 7 jours |
| Stockage | Copie de travail locale et copie indépendante du serveur |
| Protection et contrôle | Accès limités, chiffrement adapté, surveillance des échecs et tests de restauration réguliers |

Une fréquence seule ne garantit pas le RPO si plusieurs sauvegardes échouent : il faut surveiller leur réussite et leur ancienneté, puis déclencher une alerte.

## Bases utilisées

| Base | Utilisation |
|---|---|
| `nova_services` | Base de référence ; ne pas la modifier pendant l’exercice |
| `nova_services_incident` | Copie sur laquelle ajouter une donnée puis simuler l’incident |
| `nova_services_restauree` | Base reconstruite depuis la sauvegarde |
| `postgres` | Base de maintenance utilisée pour créer les deux bases de l’exercice |

> **Important dans pgAdmin :** vérifiez l’onglet du Query Tool avant chaque requête. `CREATE DATABASE` s’exécute dans le Query Tool de `postgres`. Les contrôles de données doivent s’exécuter dans le Query Tool de la base concernée. Vérifiez au besoin avec `SELECT current_database();`.

## 1. Démarrer et vérifier l’environnement

Depuis la racine du dépôt, démarrez PostgreSQL et vérifiez les services :

```bash
docker compose --env-file .env -f environnement/compose.yaml up -d
docker compose --env-file .env -f environnement/compose.yaml ps
```

Dans pgAdmin, ouvrez le Query Tool de `nova_services` avec le compte `nova_admin` :

```sql
SELECT
    current_database() AS base,
    session_user AS compte,
    current_user AS role_actif;
```

Le résultat doit indiquer la base `nova_services` et le compte `nova_admin`. Vérifiez ensuite les rôles du TP2 :

```sql
SELECT rolname, rolcanlogin
FROM pg_roles
WHERE rolname IN (
    'nova_admin',
    'alice_analyste',
    'nova_app',
    'nova_lecture',
    'nova_application'
)
ORDER BY rolname;
```

Alice et le compte de l’application doivent pouvoir se connecter. À partir de maintenant, ne modifiez plus les données de `nova_services` jusqu’à ce que la sauvegarde soit créée.

## 2. Enregistrer l’état de référence

Exécutez les requêtes suivantes dans `nova_services`. Elles serviront à comparer la base restaurée à l’état sauvegardé.

### Nombre de lignes

```sql
SELECT 'clients' AS table_nom, COUNT(*) AS nombre
FROM ventes.clients
UNION ALL
SELECT 'produits', COUNT(*)
FROM ventes.produits
UNION ALL
SELECT 'commandes', COUNT(*)
FROM ventes.commandes
UNION ALL
SELECT 'lignes_commande', COUNT(*)
FROM ventes.lignes_commande;
```

Résultats attendus : 6 clients, 5 produits, 5 commandes et 7 lignes de commande.

📸 **Capture obligatoire 1 :** les quatre nombres de lignes de référence.

### Montant total des lignes de commande

```sql
SELECT COALESCE(SUM(quantite * prix_unitaire), 0) AS montant_total
FROM ventes.lignes_commande;
```

Résultat attendu : **583.20**.

📸 **Capture obligatoire 2 :** le montant total.

### Montant de chaque commande

```sql
SELECT
    co.id AS commande,
    cl.nom AS client,
    COALESCE(SUM(lc.quantite * lc.prix_unitaire), 0) AS montant
FROM ventes.commandes AS co
JOIN ventes.clients AS cl ON cl.id = co.client_id
LEFT JOIN ventes.lignes_commande AS lc ON lc.commande_id = co.id
GROUP BY co.id, cl.nom
ORDER BY co.id;
```

Résultats attendus : **99.70, 189.90, 114.80, 79.80 et 99.80**.

📸 **Capture obligatoire 3 :** le montant de chaque commande.

## 3. Créer la sauvegarde logique

Dans un terminal Bash ou Zsh, placez-vous à la racine du dépôt, où se trouvent `.env` et `.gitignore`.

Préparez un dossier de sauvegarde privé et vérifiez que les exports ne seront pas ajoutés au dépôt :

```bash
umask 077
mkdir -p environnement/backups
chmod 700 environnement/backups
cat .gitignore
```

Vérifiez que `.env` et `backups/` figurent dans `.gitignore`. Créez ensuite un nom daté pour l’archive :

```bash
TP3_DATE=$(date +%Y%m%d_%H%M%S)
TP3_BACKUP="environnement/backups/nova_services_${TP3_DATE}.dump"
printf '%s\n' "$TP3_BACKUP"
```

Gardez ce terminal ouvert : les variables `TP3_DATE` et `TP3_BACKUP` sont nécessaires pour les étapes suivantes. Créez l’archive au format custom. Le fichier `.partial` n’est renommé en sauvegarde qu’en cas de réussite :

```bash
if docker compose --env-file .env -f environnement/compose.yaml exec -T postgres pg_dump -U nova_admin -d nova_services --format=custom > "${TP3_BACKUP}.partial"
then
  mv "${TP3_BACKUP}.partial" "$TP3_BACKUP"
  printf 'Sauvegarde créée : %s\n' "$TP3_BACKUP"
else
  printf 'ÉCHEC : ne pas utiliser le fichier .partial.\n'
fi
```

📸 **Capture obligatoire 4 :** le message « Sauvegarde créée ».

## 4. Vérifier l’archive

Vérifiez que le fichier existe et n’est pas vide :

```bash
ls -lh "$TP3_BACKUP"
```

📸 **Capture obligatoire 5 :** le fichier de sauvegarde présent et non vide.

Affichez la liste des objets contenus dans l’archive :

```bash
docker compose --env-file .env -f environnement/compose.yaml exec -T postgres pg_restore --list < "$TP3_BACKUP"
```

Vérifiez notamment la présence du schéma `ventes`, des quatre tables, des données (`TABLE DATA`), des contraintes et des ACL.

Calculez l’empreinte, puis vérifiez-la :

```bash
sha256sum "$TP3_BACKUP" > "${TP3_BACKUP}.sha256"
sha256sum -c "${TP3_BACKUP}.sha256"
```

Sur macOS, utilisez `shasum -a 256` à la place de `sha256sum`.

📸 **Capture obligatoire 6 :** le contrôle d’empreinte avec le résultat `OK`.

Une empreinte confirme que le fichier n’a pas changé depuis son calcul ; elle ne prouve pas à elle seule qu’il est restaurable. La restauration de test, plus loin dans le TP, permet de vérifier son exploitabilité.

## 5. Exporter les rôles

`pg_dump` sauvegarde une base, mais pas les rôles globaux de l’instance. Exportez-les séparément, sans mots de passe :

```bash
TP3_GLOBALS="environnement/backups/globals_${TP3_DATE}.sql"
if docker compose --env-file .env -f environnement/compose.yaml exec -T postgres pg_dumpall -U nova_admin --globals-only --no-role-passwords > "${TP3_GLOBALS}.partial"
then
  mv "${TP3_GLOBALS}.partial" "$TP3_GLOBALS"
  printf 'Objets globaux exportés : %s\n' "$TP3_GLOBALS"
else
  printf 'ÉCHEC de l’export des objets globaux.\n'
fi
```

📸 **Capture conseillée :** le message de réussite de l’export des objets globaux.

Pour cet exercice, **ne réimportez pas** ce fichier : les rôles existent déjà sur le serveur du laboratoire. Sur une instance vierge, il faudrait préparer les rôles et les secrets de manière adaptée avant de restaurer les permissions.

## 6. Restaurer une première copie pour l’incident

Dans pgAdmin, ouvrez le Query Tool de **`postgres`**. Exécutez séparément les commandes suivantes, avec **Auto commit** activé :

```sql
CREATE DATABASE nova_services_incident
WITH OWNER = nova_admin TEMPLATE = template0;
```

Puis :

```sql
REVOKE ALL PRIVILEGES ON DATABASE nova_services_incident FROM PUBLIC;
GRANT CONNECT ON DATABASE nova_services_incident TO nova_lecture, nova_application;
```

Dans le terminal où `TP3_BACKUP` est défini, restaurez l’archive dans cette copie :

```bash
docker compose --env-file .env -f environnement/compose.yaml exec -T postgres pg_restore \
  -U nova_admin \
  --dbname=nova_services_incident \
  --single-transaction \
  --exit-on-error \
  < "$TP3_BACKUP"
echo $?
```

Le code de retour attendu est `0`.

📸 **Capture obligatoire 8 :** le code de retour `0`.

Dans pgAdmin, actualisez **Databases**, puis ouvrez le Query Tool de `nova_services_incident` et vérifiez la base active :

```sql
SELECT current_database();
```

Elle doit afficher `nova_services_incident`. Relancez dans cette base les trois requêtes de référence : leurs résultats doivent être identiques.

## 7. Ajouter une donnée postérieure à la sauvegarde

Dans le Query Tool de **`nova_services_incident`**, ajoutez un client après la sauvegarde :

```sql
INSERT INTO ventes.clients (nom, email, ville)
VALUES (
    'Client après sauvegarde',
    'apres-sauvegarde-tp3@example.com',
    'Bordeaux'
);

SELECT id, nom, email
FROM ventes.clients
WHERE email = 'apres-sauvegarde-tp3@example.com';
```

📸 **Capture obligatoire 9 :** la ligne ajoutée est visible.

Cette ligne ne pourra pas être récupérée depuis l’archive de l’étape 3 : elle a été ajoutée après la sauvegarde.

## 8. Simuler l’incident sur la copie

Dans le Query Tool de `nova_services_incident`, vérifiez la base et le compte actifs :

```sql
SELECT current_database(), current_user;
```

Ne poursuivez que si la base affichée est bien `nova_services_incident`. Le bloc suivant contient une garde contre une exécution accidentelle dans une autre base :

```sql
DO $tp3$
BEGIN
  IF current_database() <> 'nova_services_incident' THEN
    RAISE EXCEPTION 'Mauvaise base : utiliser nova_services_incident.';
  END IF;
  DELETE FROM ventes.lignes_commande;
END;
$tp3$;
```

Vérifiez le résultat :

```sql
SELECT COUNT(*) AS lignes_restantes
FROM ventes.lignes_commande;

SELECT COUNT(*) AS commandes_restantes
FROM ventes.commandes;
```

Résultats attendus : zéro ligne de commande ; les commandes restent présentes.

📸 **Capture obligatoire 10 :** `lignes_restantes = 0` et les commandes toujours présentes.

Notez l’heure de l’incident (par exemple avec `date` dans le terminal).

## 9. Restaurer dans la base de reprise

Dans le Query Tool de **`postgres`**, créez une base vierge :

```sql
CREATE DATABASE nova_services_restauree
WITH OWNER = nova_admin TEMPLATE = template0;
```

Puis configurez ses privilèges de connexion :

```sql
REVOKE ALL PRIVILEGES ON DATABASE nova_services_restauree FROM PUBLIC;
GRANT CONNECT ON DATABASE nova_services_restauree TO nova_lecture, nova_application;
```

Dans le terminal où `TP3_BACKUP` est défini, chronométrez la restauration :

```bash
TP3_RESTORE_DEBUT=$(date +%s)
if docker compose --env-file .env -f environnement/compose.yaml exec -T postgres pg_restore \
  -U nova_admin \
  --dbname=nova_services_restauree \
  --clean \
  --if-exists \
  --single-transaction \
  --exit-on-error \
  < "$TP3_BACKUP"
then
  TP3_RESTORE_FIN=$(date +%s)
  printf 'Restauration terminée en %s secondes.\n' \
    "$((TP3_RESTORE_FIN - TP3_RESTORE_DEBUT))"
else
  printf 'ÉCHEC : restauration annulée. Examiner les erreurs avant de poursuivre.\n'
fi
```

📸 **Capture obligatoire 11 :** le message « Restauration terminée en X secondes ».

## 10. Vérifier les données restaurées

Dans pgAdmin, ouvrez le Query Tool de **`nova_services_restauree`** — pas celui de `postgres` ni celui de `nova_services_incident` — et vérifiez la connexion :

```sql
SELECT current_database(), current_user;
```

La base affichée doit être `nova_services_restauree`. Relancez les trois requêtes de référence de l’étape 2.

📸 **Capture obligatoire 12 :** les nombres restaurés (6, 5, 5 et 7).

📸 **Capture obligatoire 13 :** le montant total et les montants par commande, identiques à la référence. Le nom de la base doit être visible dans l’onglet pgAdmin.

Vérifiez les références des lignes de commande :

```sql
SELECT COUNT(*) AS lignes_sans_commande
FROM ventes.lignes_commande AS lc
LEFT JOIN ventes.commandes AS co ON co.id = lc.commande_id
WHERE co.id IS NULL;

SELECT COUNT(*) AS lignes_sans_produit
FROM ventes.lignes_commande AS lc
LEFT JOIN ventes.produits AS p ON p.id = lc.produit_id
WHERE p.id IS NULL;
```

Les deux résultats doivent être `0`.

Vérifiez que le client ajouté après la sauvegarde est absent de la base restaurée :

```sql
SELECT *
FROM ventes.clients
WHERE email = 'apres-sauvegarde-tp3@example.com';
```

La requête ne doit retourner aucune ligne.

📸 **Capture obligatoire 14 :** le résultat vide, preuve que la donnée postérieure à la sauvegarde n’est pas présente.

Actualisez les statistiques :

```sql
ANALYZE;
```

## 11. Vérifier les permissions restaurées

Dans `nova_services_restauree`, connecté avec `nova_admin`, vérifiez les privilèges effectifs :

```sql
SELECT
    has_table_privilege(
        'alice_analyste', 'ventes.clients', 'SELECT'
    ) AS alice_lecture,
    has_table_privilege(
        'alice_analyste', 'ventes.clients', 'INSERT'
    ) AS alice_insertion,
    has_column_privilege(
        'nova_app', 'ventes.produits', 'stock', 'UPDATE'
    ) AS application_stock,
    has_column_privilege(
        'nova_app', 'ventes.produits', 'prix', 'UPDATE'
    ) AS application_prix;
```

Résultats attendus : `true`, `false`, `true`, `false`.

📸 **Capture obligatoire 15 :** les quatre privilèges effectifs.

Testez ensuite une vraie connexion d’Alice depuis le terminal :

```bash
docker compose --env-file .env -f environnement/compose.yaml exec postgres \
  psql -h 127.0.0.1 -U alice_analyste -d nova_services_restauree -W
```

Saisissez le mot de passe dans l’invite interactive (ne le mettez pas dans le terminal, une capture ou un fichier). Dans `psql`, vérifiez la lecture :

```sql
SELECT current_database(), current_user;
SELECT COUNT(*) FROM ventes.clients;
```

Résultat attendu : base `nova_services_restauree`, utilisateur `alice_analyste` et 6 clients.

📸 **Capture obligatoire 16 :** la connexion d’Alice et la lecture autorisée.

Vérifiez qu’Alice ne peut pas modifier le stock :

```sql
UPDATE ventes.produits
SET stock = stock + 1
WHERE nom = 'Clavier';
```

Résultat attendu : `permission denied for table produits`. Quittez ensuite `psql` :

```text
\q
```

📸 **Capture obligatoire 17 :** le refus d’écriture. Les captures 16 et 17 peuvent être réunies si elles restent lisibles. **Ne montrez aucun mot de passe.**

## 12. Procédure de reprise à rédiger

Rédigez une procédure qu’un autre administrateur pourrait appliquer. Elle doit inclure :

1. Identifier l’incident et son périmètre.
2. Suspendre les écritures si nécessaire.
3. Choisir une sauvegarde exploitable et vérifier son empreinte.
4. Vérifier les dépendances : rôles, configuration et version PostgreSQL.
5. Préparer une base de destination.
6. Restaurer la sauvegarde.
7. Contrôler les données, les contraintes et les permissions.
8. Tester les fonctions métier.
9. Faire valider la reprise.
10. Reconfigurer l’application si nécessaire et surveiller son fonctionnement.

Le RTO ne correspond pas seulement à la durée de `pg_restore` : il couvre aussi le diagnostic, le choix de l’archive, les préparatifs, les vérifications, la validation et la remise en service.

## Captures et livrables

| Capture | Preuve attendue |
|---|---|
| 1 | Nombres de lignes de référence : 6, 5, 5 et 7 |
| 2 | Montant total : 583.20 |
| 3 | Montants des cinq commandes |
| 4 | Création réussie de la sauvegarde |
| 5 | Fichier de sauvegarde présent et non vide |
| 6 | Vérification SHA-256 : `OK` |
| 8 | Code de retour `0` après la restauration dans la copie |
| 9 | Client ajouté après la sauvegarde |
| 10 | Lignes de commande supprimées dans la copie d’incident |
| 11 | Durée de restauration dans la base de reprise |
| 12 | Nombres de lignes restaurés |
| 13 | Montants restaurés identiques à la référence, avec la base visible |
| 14 | Client postérieur à la sauvegarde absent |
| 15 | Privilèges effectifs : `true, false, true, false` |
| 16 | Lecture autorisée pour Alice |
| 17 | Écriture refusée pour Alice |

La capture de l’export des rôles (étape 5) est conseillée. La liste de l’archive et les contrôles d’intégrité référentielle sont également utiles, mais facultatifs.

## Preuves en images

Les captures fournies dans [`images/`](./images/) sont intégrées ci-dessous.

### État de référence

**Résultats de référence :**

![État de référence](images/reference.png)

**Montant total :**

![Montant total des lignes de commande](images/montant-total.png)

**Montants des commandes :**

![Montant par commande et client](images/commande-client.png)

![Résultat numérique de référence](images/montant-numerique.png)

### Sauvegarde et vérification de l’archive

**Création de la sauvegarde :**

![Création de la sauvegarde](images/crea-backup.png)

**Fichier de sauvegarde présent et non vide :**

![Fichier de sauvegarde non vide](images/backup-non-vide.png)

**Vérification de l’archive :**

![Sauvegarde vérifiée](images/bonne-sauvegarde.png)

![Archive de sauvegarde fonctionnelle](images/backup-fontionnel.png)

**Contrôle SHA-256 :**

![Contrôle de l’empreinte SHA-256](images/empreinte-backup.png)

**Export des rôles :**

![Export des rôles PostgreSQL](images/export-roles.png)

### Copie d’incident et restauration

**Bases présentes dans pgAdmin :**

![Liste des bases de données](images/liste-db.png)

**Vérification de la base utilisée pour l’incident :**

![Utilisateur et base de l’incident](images/user-incident.png)

![Connexion à la base nova_services_incident](images/util-nova-srv-incident.png)

**Donnée ajoutée après la sauvegarde :**

![Client ajouté après la sauvegarde](images/apres-sauvegarde.png)

![Données après la sauvegarde](images/donnees-apres-sauvegarde.png)

**Incident simulé :**

![Lignes de commande restantes après la suppression](images/lignes-restantes.png)

**Restauration :**

![Commande de restauration](images/pg-restaure.png)

![Résultat de la restauration](images/restaure.png)

### Vérification des permissions

**Privilèges effectifs :**

![Vérification des privilèges attendus](images/true-false-true-false.png)

**Connexion d’Alice, lecture autorisée et écriture refusée :**

![Lecture autorisée et écriture refusée pour Alice](images/connexion-alice-autorisation-denied.png)

## Limites de la méthode

Une sauvegarde logique permet de reconstruire les objets et données qui existaient au moment de l’export. À elle seule, elle ne récupère pas les modifications postérieures, ne restaure pas automatiquement les rôles et secrets sur une instance vierge, et ne permet pas de revenir à n’importe quel instant entre deux sauvegardes. Une récupération à un instant précis (PITR) nécessite notamment une sauvegarde physique et l’archivage continu des journaux WAL.

Une copie conservée uniquement sur le même ordinateur ne protège pas contre la perte de cet ordinateur. Conservez une copie indépendante, protégée et régulièrement testée.