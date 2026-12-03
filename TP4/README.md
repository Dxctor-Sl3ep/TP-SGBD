# TP4 — Optimiser les requêtes et organiser le stockage PostgreSQL

## Prérequis

TP1 à TP3 sont terminés. PostgreSQL et pgAdmin sont disponibles, la base `nova_services` et les rôles sont configurés.

## Objectifs

- Mesurer l’effet d’un index sur une requête sélective.
- Lire un plan avec `EXPLAIN (ANALYZE, BUFFERS)` et distinguer coût, temps et blocs lus.
- Comparer un index simple à un index composé adapté à un filtre et à un tri.
- Observer les tailles et les coûts d’entretien des index.
- Créer un tablespace PostgreSQL dans un volume Docker, y déplacer des objets, puis les replacer.

## Fichiers du TP

| Fichier | Rôle |
|---|---|
| [`TP4 — Optimiser les requêtes et organiser le stockage PostgreSQL.pdf`](./TP4%20%E2%80%94%20Optimiser%20les%20requ%C3%AAtes%20et%20organiser%20le%20stockage%20PostgreSQL.pdf) | Sujet du TP |
| [`Question.md`](./Question.md) | Réponses au mini-exercice et aux questions |
| [`images/`](./images/) | Captures des résultats et des plans |

## Environnement et précautions

Les requêtes SQL se font dans pgAdmin avec le compte `nova_admin`, dans la base `nova_services`, avec **Auto commit activé**. Le TP utilise la table de test distincte `atelier_perf.commandes` et ne modifie pas les tables `ventes`. Avant de commencer, vérifiez la connexion dans le Query Tool :

```sql
SELECT current_database(), current_user;
```

Le résultat doit être `nova_services` et `nova_admin`. Les requêtes de création de schéma, de table et de données sont à exécuter **une seule fois**. Ne relancez pas l’insertion si la table contient déjà les 200 000 commandes.

Les commandes Docker utilisent le fichier [`../environnement/compose.yaml`](../environnement/compose.yaml) et doivent être lancées depuis la racine avec `--env-file .env -f environnement/compose.yaml`. Si le terminal est dans `TP4`, revenez à la racine avec `cd ..`.

## 1. Démarrer et vérifier les services

```bash
docker compose --env-file .env -f environnement/compose.yaml up -d
docker compose --env-file .env -f environnement/compose.yaml ps
```

Dans le Query Tool de `nova_services`, vérifiez également la version du serveur :

```sql
SELECT
    current_database() AS base,
    session_user AS compte,
    version() AS version_postgresql;
```

## 2. Créer le schéma et la table de test

Exécutez ces instructions une seule fois dans `nova_services` :

```sql
CREATE SCHEMA atelier_perf;
```

```sql
CREATE TABLE atelier_perf.commandes (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  client_id INTEGER NOT NULL,
  date_commande TIMESTAMP NOT NULL,
  statut VARCHAR(20) NOT NULL,
  montant NUMERIC(10, 2) NOT NULL,
  commentaire TEXT NOT NULL,
  CONSTRAINT perf_montant_positif CHECK (montant >= 0),
  CONSTRAINT perf_statut_valide
    CHECK (statut IN ('en_attente', 'validee', 'expediee'))
);
```

La clé primaire crée automatiquement un index unique sur `id`. Cet index existe avant la création des index du TP.

## 3. Générer et vérifier les commandes

L’insertion suivante crée 200 000 lignes réparties entre 1 000 clients. Ne l’exécutez pas une seconde fois :

```sql
INSERT INTO atelier_perf.commandes (
    client_id, date_commande, statut, montant, commentaire
)
SELECT
    (g % 1000) + 1,
    TIMESTAMP '2026-01-01 00:00:00'
        + (g % 365) * INTERVAL '1 day'
        + (g % 86400) * INTERVAL '1 second',
    CASE
        WHEN g % 3 = 0 THEN 'en_attente'
        WHEN g % 3 = 1 THEN 'validee'
        ELSE 'expediee'
    END,
    ((g % 50000) + 100)::NUMERIC / 100,
    repeat('Commande fictive pour le TP. ', 5)
FROM generate_series(1, 200000) AS serie(g);
```

Contrôlez le nombre de commandes et de clients :

```sql
SELECT
    COUNT(*) AS nombre_commandes,
    COUNT(DISTINCT client_id) AS nombre_clients
FROM atelier_perf.commandes;
```

Résultat attendu : **200000** commandes et **1000** clients.

📸 **Capture 1 — obligatoire :** les deux nombres attendus.

Vérifiez aussi le nombre de commandes du client 42 :

```sql
SELECT COUNT(*) AS commandes_client_42
FROM atelier_perf.commandes
WHERE client_id = 42;
```

Résultat attendu : **200**.

![200 000 commandes et 1 000 clients](images/2000000commandes.png)

## 4. Mesurer les tailles initiales

Actualisez d’abord les statistiques, puis relevez la taille de la table, de ses index et de l’ensemble :

```sql
ANALYZE atelier_perf.commandes;
```

```sql
SELECT
    pg_size_pretty(pg_table_size('atelier_perf.commandes')) AS taille_table,
    pg_size_pretty(pg_indexes_size('atelier_perf.commandes')) AS taille_index,
    pg_size_pretty(pg_total_relation_size('atelier_perf.commandes')) AS taille_totale;
```

📸 **Capture 2 — obligatoire :** les trois tailles avant la création des index de recherche. La clé primaire possède déjà son index.

La capture disponible montre environ **43 MB** pour la table, **4408 kB** pour les index présents à ce stade et **48 MB** au total. Ces tailles peuvent varier selon la version et l’environnement.

![Tailles initiales de la table et de son index de clé primaire](images/taille-initiatives.png)

## 5. Mesurer la recherche sans index sur `client_id`

Exécutez une première fois la requête pour préparer le cache, puis trois fois pour relever les temps mesurés :

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, client_id, date_commande, montant
FROM atelier_perf.commandes
WHERE client_id = 42;
```

Avant la création de l’index, un parcours séquentiel (`Seq Scan`, éventuellement parallèle) est attendu. Relevez le type de parcours, le filtre, les lignes retournées, les buffers et le `Execution Time`.

📸 **Capture 3 — obligatoire :** le plan avant index avec `Execution Time` visible.

| Mesure | Sans index |
|---|---:|
| Exécution 1 | … ms |
| Exécution 2 | … ms |
| Exécution 3 | … ms |
| Médiane | … ms |

La capture disponible montre un `Parallel Seq Scan`, 200 lignes retournées et un temps ponctuel de **6.682 ms**. Il s’agit d’une exécution, pas de la médiane des trois mesures.

![Plan de la recherche avant index](images/buffer.png)

## 6. Créer et vérifier l’index simple

```sql
CREATE INDEX idx_perf_commandes_client
ON atelier_perf.commandes (client_id);

ANALYZE atelier_perf.commandes;
```

Vérifiez les index créés :

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'atelier_perf'
  AND tablename = 'commandes'
ORDER BY indexname;
```

La table doit avoir l’index de clé primaire et `idx_perf_commandes_client`.

📸 **Capture 4 :** la liste des index.

![Index de clé primaire et index simple sur client_id](images/etape6x2.png)

## 7. Mesurer la recherche avec l’index simple

Relancez exactement la requête de l’étape 5 : une exécution de préparation, puis trois mesures.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, client_id, date_commande, montant
FROM atelier_perf.commandes
WHERE client_id = 42;
```

Le plan doit maintenant utiliser l’index, souvent via `Bitmap Index Scan` et `Bitmap Heap Scan`, ou via `Index Scan`.

📸 **Capture 5 — obligatoire :** le plan après index avec `Execution Time` visible.

| Indicateur | Avant | Après |
|---|---:|---:|
| Médiane | … ms | … ms |
| Type de parcours | Seq Scan | Bitmap/Index Scan |
| Lignes retournées | 200 | 200 |
| Blocs consultés | … | … |

Facteur d’accélération : **médiane avant / médiane après**. Utilisez les médianes des trois mesures, et non une seule exécution.

La capture après index montre un parcours bitmap et un `Execution Time` ponctuel de **0.308 ms**.

![Plan de la recherche après création de l’index simple](images/index-perf-commandes-client.png)

## 8. Comparer le tri avec un index composé

Avec l’index simple, lancez la recherche des cinq commandes les plus récentes du client 42 :

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, client_id, date_commande, montant
FROM atelier_perf.commandes
WHERE client_id = 42
  AND date_commande >= TIMESTAMP '2026-07-01'
ORDER BY date_commande DESC
LIMIT 5;
```

Avec l’index simple, PostgreSQL peut retrouver les lignes du client, mais doit encore les trier par date.

📸 **Capture 6 — obligatoire :** le plan montrant le nœud `Sort`.

La capture disponible montre le tri et un `Execution Time` ponctuel de **0.255 ms**.

![Plan avec tri utilisant l’index simple](images/commande-client-42.png)

Créez un index composé dont l’ordre des colonnes correspond au filtre et au tri :

```sql
CREATE INDEX idx_perf_commandes_client_date
ON atelier_perf.commandes (client_id, date_commande DESC);

ANALYZE atelier_perf.commandes;
```

Relancez la requête précédente avec le même protocole de mesure. Le plan attendu utilise `idx_perf_commandes_client_date` et ne contient plus de nœud `Sort`.

📸 **Capture 7 — obligatoire :** le plan sans `Sort`, avec `Index Scan` sur l’index composé.

La capture disponible montre l’index composé et un temps ponctuel de **0.045 ms**. Le changement de plan est pertinent même si le gain de temps mesuré reste sensible au cache et à la charge de la machine.

![Plan sans tri utilisant l’index composé](images/Screen7.png)

## 9. Observer une requête qui lit toute la table

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT SUM(montant)
FROM atelier_perf.commandes;
```

Un parcours séquentiel est attendu : cette agrégation doit traiter toutes les lignes. Les index sur `client_id` ne permettent pas d’éviter la lecture de l’ensemble des montants.

📸 **Capture 8 — conseillée :** le `Seq Scan` et le temps d’exécution.

La capture montre un parcours séquentiel parallèle et un temps ponctuel de **11.836 ms**.

![La somme de toutes les commandes utilise un parcours séquentiel](images/SaqScan-malgre-index.png)

## 10. Mesurer le coût en espace des index

Listez la taille de chaque index :

```sql
SELECT
    indexrelname AS index_nom,
    pg_size_pretty(pg_relation_size(indexrelid)) AS taille
FROM pg_stat_user_indexes
WHERE schemaname = 'atelier_perf'
  AND relname = 'commandes'
ORDER BY pg_relation_size(indexrelid) DESC;
```

Puis relevez de nouveau les tailles globales :

```sql
SELECT
    pg_size_pretty(pg_table_size('atelier_perf.commandes')) AS taille_table,
    pg_size_pretty(pg_indexes_size('atelier_perf.commandes')) AS taille_index,
    pg_size_pretty(pg_total_relation_size('atelier_perf.commandes')) AS taille_totale;
```

📸 **Capture 9 — obligatoire :** la taille de chaque index et les tailles totales, à comparer avec la capture 2.

Les captures fournies montrent environ **6184 kB** pour l’index composé, **4408 kB** pour la clé primaire et **1352 kB** pour l’index simple. La taille totale est d’environ **12 MB** d’index et **55 MB** au total.

![Tailles des index de commandes](images/index-taille.png)

![Comparaison des tailles globales après création des index](images/comparaison-taille1.png)

## 11. Vérifier la maintenance

Vérifiez que l’autovacuum est activé :

```sql
SHOW autovacuum;
```

La valeur attendue est `on`. Exécutez ensuite `VACUUM (ANALYZE)` seul, hors transaction :

```sql
VACUUM (ANALYZE) atelier_perf.commandes;
```

Ne l’incluez pas dans un bloc `BEGIN` / `COMMIT`.

## 12. Préparer le volume Docker du tablespace

Le fichier [`../environnement/compose.yaml`](../environnement/compose.yaml) doit monter le volume nommé `postgres_tablespace` dans le service `postgres` à l’emplacement exact `/var/lib/postgresql/tablespaces/atelier`. Vérifiez que cette ligne est présente avant de redémarrer les services :

```yaml
services:
  postgres:
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - postgres_tablespace:/var/lib/postgresql/tablespaces/atelier
```

Le volume doit aussi être déclaré dans la section `volumes:` à la fin du fichier. Depuis la racine du dépôt, recréez le service et vérifiez son état :

```bash
docker compose --env-file .env -f environnement/compose.yaml up -d
docker compose --env-file .env -f environnement/compose.yaml ps
```

Donnez au répertoire monté les droits attendus par PostgreSQL :

```bash
docker compose --env-file .env -f environnement/compose.yaml exec -u root postgres \
  chown postgres:postgres /var/lib/postgresql/tablespaces/atelier
docker compose --env-file .env -f environnement/compose.yaml exec -u root postgres \
  chmod 700 /var/lib/postgresql/tablespaces/atelier
```

Le conteneur peut être recréé ; les données du TP restent dans le volume `postgres_data`. Reconnectez le serveur dans pgAdmin si nécessaire.

## 13. Créer le tablespace

Dans le Query Tool de `nova_services`, avec Auto commit activé, exécutez seule cette commande :

```sql
CREATE TABLESPACE tp4_stockage
OWNER nova_admin
LOCATION '/var/lib/postgresql/tablespaces/atelier';
```

Vérifiez le nom et l’emplacement :

```sql
SELECT
    spcname AS tablespace,
    pg_tablespace_location(oid) AS emplacement
FROM pg_tablespace
WHERE spcname = 'tp4_stockage';
```

📸 **Capture 10 :** `tp4_stockage` et `/var/lib/postgresql/tablespaces/atelier`.

![Tablespace tp4_stockage et son emplacement](images/path-tp4.png)

## 14. Déplacer l’index composé et la table

Déplacez d’abord l’index composé :

```sql
ALTER INDEX atelier_perf.idx_perf_commandes_client_date
SET TABLESPACE tp4_stockage;
```

Vérifiez son emplacement :

```sql
SELECT
    c.relname AS objet,
    t.spcname AS tablespace,
    pg_relation_filepath(c.oid) AS chemin_relatif
FROM pg_class AS c
JOIN pg_namespace AS n ON n.oid = c.relnamespace
LEFT JOIN pg_tablespace AS t ON t.oid = c.reltablespace
WHERE n.nspname = 'atelier_perf'
  AND c.relname = 'idx_perf_commandes_client_date';
```

Déplacez ensuite la table :

```sql
ALTER TABLE atelier_perf.commandes
SET TABLESPACE tp4_stockage;
```

Les index sont des objets distincts : déplacer la table ne déplace pas automatiquement ses index. Vérifiez le tablespace effectif de la table et de chacun de ses index :

```sql
SELECT
    c.relname AS objet,
    CASE c.relkind
        WHEN 'r' THEN 'table'
        WHEN 'i' THEN 'index'
    END AS type_objet,
    t.spcname AS tablespace_effectif
FROM pg_class AS c
JOIN pg_namespace AS n ON n.oid = c.relnamespace
JOIN pg_database AS d ON d.datname = current_database()
JOIN pg_tablespace AS t
  ON t.oid = CASE
      WHEN c.reltablespace = 0 THEN d.dattablespace
      ELSE c.reltablespace
  END
WHERE n.nspname = 'atelier_perf'
  AND c.relkind IN ('r', 'i')
ORDER BY type_objet, objet;
```

📸 **Capture 11 — obligatoire :** la table et l’index composé dans `tp4_stockage`, l’index simple et la clé primaire dans `pg_default`.

![Table et index composé dans tp4_stockage, autres index dans pg_default](images/tp4-et-pg_default.png)

## 15. Vérifier les données après déplacement

Exécutez ces contrôles séparément si pgAdmin n’affiche que le dernier résultat :

```sql
SELECT COUNT(*) FROM atelier_perf.commandes;
```

Résultat attendu : **200000**.

```sql
SELECT COUNT(*)
FROM atelier_perf.commandes
WHERE client_id = 42;
```

Résultat attendu : **200**.

Relancez aussi la requête des cinq dernières commandes avec `EXPLAIN (ANALYZE, BUFFERS)`. L’index composé doit toujours être utilisable.

📸 **Capture 12 — conseillée :** le plan confirmant l’utilisation de l’index après déplacement. Aucune capture correspondante n’est présente dans le dossier `images/`.

## 16. Replacer les objets et supprimer le tablespace

Replacez la table puis l’index composé dans `pg_default` :

```sql
ALTER TABLE atelier_perf.commandes
SET TABLESPACE pg_default;
```

```sql
ALTER INDEX atelier_perf.idx_perf_commandes_client_date
SET TABLESPACE pg_default;
```

Supprimez le tablespace :

```sql
DROP TABLESPACE tp4_stockage;
```

Vérifiez qu’il n’existe plus :

```sql
SELECT spcname
FROM pg_tablespace
WHERE spcname = 'tp4_stockage';
```

Le résultat doit contenir **zéro ligne**. Relancez également la requête de l’étape 14 : la table et tous les index doivent être en `pg_default`.

📸 **Capture 13 — obligatoire :** le résultat vide de la vérification.

![Vérification que tp4_stockage a été supprimé](images/drop-table-tp4.png)

Si `DROP TABLESPACE` répond `not empty`, un objet se trouve encore dans le tablespace : replacez-le dans `pg_default`, puis recommencez la suppression.

## Mini-exercice et questions

Les propositions pour le mini-exercice sur le choix du stockage et les réponses aux questions du TP se trouvent dans [`Question.md`](./Question.md).

## Captures et livrables

Les captures sont intégrées aux étapes correspondantes. Les temps affichés dans les images sont des observations ponctuelles : consignez vos propres trois mesures et leurs médianes dans les tableaux avant de conclure.
