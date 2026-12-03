# TP5 — Superviser PostgreSQL et traiter un incident

## Prérequis

Les TP1 à TP4 sont terminés. Les services PostgreSQL et pgAdmin sont disponibles, la base `nova_services` et les rôles du TP2 sont configurés. Après le TP4, la table et les index de `atelier_perf.commandes` doivent être replacés dans `pg_default` et le tablespace `tp4_stockage` supprimé.

## Objectifs

- Observer les sessions PostgreSQL et leurs requêtes.
- Détecter une requête longue, une transaction inactive et une session bloquée.
- Identifier la session responsable d’un blocage et le résoudre sans conserver de modification accidentelle.
- Comprendre l’effet de `lock_timeout` et de `idle_in_transaction_session_timeout`.
- Consulter les statistiques de taille, de maintenance et les journaux du serveur.
- Rédiger une fiche d’incident et proposer des mesures de prévention.

## Fichiers du TP

| Fichier | Rôle |
|---|---|
| [`TP5 — Superviser PostgreSQL et traiter un incident.pdf`](./TP5%20%E2%80%94%20Superviser%20PostgreSQL%20et%20traiter%20un%20incident.pdf) | Sujet du TP |
| [`Question.md`](./Question.md) | Réponses aux questions |
| [`images/`](./images/) | Captures d’écran du TP |

## Environnement et précautions

Le TP utilise la base `nova_services` et trois sessions pgAdmin ouvertes dans des Query Tools distincts :

| Session | Compte | Connexion pgAdmin | Rôle |
|---|---|---|---|
| A | `nova_app` | `Nova-Application` | Première opération, qui conserve un verrou |
| B | `nova_app` | Un autre Query Tool de `Nova-Application` | Deuxième opération, mise en attente par A |
| C | `nova_monitor` | `Nova — Supervision` | Observation des sessions et des alertes |
| Terminal | `nova_monitor` | `psql` | Affichage continu du tableau d’alertes |

Activez **Auto commit** dans chacun des trois Query Tools. A et B doivent être deux onglets distincts, même s’ils utilisent le même serveur et le même compte.

Les commandes Docker ci-dessous sont à lancer dans un terminal **depuis la racine du dépôt** avec le point d’entrée [`../compose.yaml`](../compose.yaml), qui charge `.env` et inclut la définition des services dans [`../environnement/compose.yaml`](../environnement/compose.yaml). Les commandes commençant par `docker compose` ne sont pas des requêtes SQL : ne les saisissez ni dans pgAdmin ni à l’invite `psql`. À l’inverse, les commandes psql commençant par `\`, comme `\watch`, ne fonctionnent que dans le terminal `psql`.

Ne partagez pas les mots de passe et ne les inscrivez pas dans les scripts SQL. Les tests de blocage modifient temporairement le stock du Clavier dans une transaction ; suivez les étapes de `ROLLBACK` pour conserver la valeur initiale.

## 1. Démarrer et vérifier l’environnement

Depuis la racine du dépôt, démarrez les services et vérifiez leur état :

```bash
docker compose up -d
docker compose ps
```

Dans le Query Tool de `nova_services`, connecté avec `nova_admin`, vérifiez la base et le compte :

```sql
SELECT current_database(), current_user;
```

Vérifiez le stock initial du Clavier et notez sa valeur. Elle est normalement de **40** :

```sql
SELECT id, nom, stock
FROM ventes.produits
WHERE nom = 'Clavier';
```

![Stock initial du Clavier](images/Stock-clavier-origine.png)

Vérifiez que `nova_app` possède bien le droit de modifier la colonne `stock` :

```sql
SELECT has_column_privilege(
    'nova_app',
    'ventes.produits',
    'stock',
    'UPDATE'
) AS application_autorisee;
```

Résultat attendu : `true`.

## 2. Créer le compte de supervision

Dans le Query Tool de `nova_services` connecté avec `nova_admin`, créez le rôle une seule fois :

```sql
CREATE ROLE nova_monitor
    LOGIN INHERIT NOSUPERUSER NOCREATEDB NOCREATEROLE
    NOREPLICATION NOBYPASSRLS;
GRANT CONNECT ON DATABASE nova_services TO nova_monitor;
GRANT pg_monitor TO nova_monitor;
```

Pour définir son mot de passe dans pgAdmin, ouvrez **Login/Group Roles**, actualisez la liste, faites un clic droit sur `nova_monitor`, puis choisissez **Properties → Definition**. Saisissez un mot de passe unique et enregistrez. Ne mettez pas le mot de passe dans un script ni dans le compte rendu.

Le script à remettre pour cette étape se limite aux trois commandes SQL ci-dessus. Si le rôle existe déjà, ne relancez pas `CREATE ROLE`.

## 3. Préparer les sessions A, B et C

Dans pgAdmin, enregistrez une nouvelle connexion serveur :

1. Clic droit sur **Servers → Register → Server**.
2. Nommez-la `Nova — Supervision`.
3. Dans **Connection**, utilisez l’hôte `postgres`, le port `5432`, la base de maintenance `nova_services`, le nom d’utilisateur `nova_monitor` et le mot de passe défini à l’étape précédente.

Ouvrez ensuite trois Query Tools, en gardant **Auto commit** activé :

- **A** : serveur `Nova-Application`, base `nova_services`.
- **B** : un deuxième Query Tool sur le même serveur `Nova-Application` et la même base.
- **C** : serveur `Nova — Supervision`, base `nova_services`.

Dans chaque onglet, définissez un nom d’application différent et relevez le PID retourné.

**Session A**

```sql
SET application_name = 'tp5_session_a';
SELECT pg_backend_pid(), current_user;
```

**Session B**

```sql
SET application_name = 'tp5_session_b';
SELECT pg_backend_pid(), current_user;
```

**Session C**

```sql
SET application_name = 'tp5_supervision';
SELECT pg_backend_pid(), current_user;
```

Les trois PID doivent être différents. Notez ceux de A et de B pour le diagnostic du blocage.

![PID de la session A](images/PIDa.png)

![PID de la session B](images/PIDb.png)

![PID de la session C](images/PIDc.png)

## 4. Observer les sessions PostgreSQL

Dans la session C, affichez l’état des autres connexions à `nova_services` :

```sql
SELECT
    pid,
    usename,
    application_name,
    state,
    wait_event_type,
    wait_event,
    clock_timestamp() - xact_start AS age_transaction,
    CASE
        WHEN state = 'active'
        THEN clock_timestamp() - query_start
    END AS duree_requete_active,
    LEFT(query, 150) AS requete
FROM pg_stat_activity
WHERE datname = current_database()
  AND backend_type = 'client backend'
  AND pid <> pg_backend_pid()
ORDER BY query_start;
```

Cette vue permet notamment de distinguer une requête active d’une connexion inactive ou d’une transaction toujours ouverte. Aucune capture n’est obligatoire pour cette étape.

## 5. Vérifier la connexion psql de supervision

Dans un terminal ouvert à la racine du dépôt, vérifiez que le serveur accepte la connexion :

```bash
docker compose exec -T postgres \
  pg_isready -h 127.0.0.1 -U nova_monitor -d nova_services
```

Résultat attendu : `127.0.0.1:5432 - accepting connections`.

Ouvrez ensuite une véritable session interactive `psql` et gardez-la ouverte :

```bash
docker compose exec postgres \
  psql -h 127.0.0.1 -U nova_monitor -d nova_services -W
```

Saisissez le mot de passe de `nova_monitor` à l’invite, puis vérifiez la connexion :

```sql
SELECT current_database(), current_user;
```

Le résultat attendu est `nova_services` et `nova_monitor`. Si vous êtes à l’invite `nova_services=>`, vous êtes dans `psql` : quittez avec `\q` avant de lancer une commande Docker dans le terminal.

## 6. Afficher le tableau d’alertes en continu

Dans le terminal `psql`, désactivez le pager :

```psql
\pset pager off
```

Exécutez la requête suivante pour compter les requêtes actives de plus de 10 secondes, les sessions bloquées et les transactions inactives depuis plus de 30 secondes :

```sql
WITH sessions AS (
    SELECT
        pid,
        state,
        query_start,
        state_change,
        pg_blocking_pids(pid) AS bloqueurs
    FROM pg_stat_activity
    WHERE datname = current_database()
      AND backend_type = 'client backend'
      AND pid <> pg_backend_pid()
),
mesures AS (
    SELECT
        'Requetes actives > 10 secondes' AS indicateur,
        COUNT(*) AS nombre
    FROM sessions
    WHERE state = 'active'
      AND clock_timestamp() - query_start > INTERVAL '10 seconds'

    UNION ALL

    SELECT 'Sessions bloquees', COUNT(*)
    FROM sessions
    WHERE cardinality(bloqueurs) > 0

    UNION ALL

    SELECT 'Transactions inactives > 30 secondes', COUNT(*)
    FROM sessions
    WHERE state LIKE 'idle in transaction%'
      AND clock_timestamp() - state_change > INTERVAL '30 seconds'
)
SELECT
    indicateur,
    nombre,
    CASE WHEN nombre > 0 THEN 'ALERTE' ELSE 'OK' END AS etat
FROM mesures
ORDER BY indicateur;
```

Avant de commencer les tests, les trois indicateurs doivent être à `0 / OK`.

![Tableau d’alertes avant les tests](images/3indic-0-OK.png)

Pour actualiser le résultat toutes les cinq secondes, toujours dans `psql`, saisissez :

```psql
\watch 5
```

La commande `\watch` répète la dernière requête SQL exécutée dans `psql`. Appuyez sur **Ctrl+C** pour arrêter l’actualisation. Elle ne fonctionne pas dans pgAdmin ni comme commande du terminal.

## 7. Détecter une requête longue

Laissez le tableau d’alertes actualisé dans le terminal. Dans la session A, lancez seule la requête suivante :

```sql
SELECT pg_sleep(60);
```

Après plus de 10 secondes, le compteur **Requetes actives > 10 secondes** doit passer à `ALERTE`.

![Alerte d’une requête longue](images/Screen5.png)

Pendant l’exécution, utilisez la session C pour observer la requête A :

```sql
SELECT
    pid,
    application_name,
    state,
    wait_event_type,
    wait_event,
    clock_timestamp() - query_start AS duree,
    LEFT(query, 150) AS requete
FROM pg_stat_activity
WHERE datname = current_database()
  AND application_name = 'tp5_session_a';
```

La session doit être `active`, la requête affichée doit être `SELECT pg_sleep(60);` et sa durée doit augmenter.

![Détail de la requête longue dans pg_stat_activity](images/Screen5.png)

Attendez la fin des 60 secondes. Le compteur de requêtes actives doit revenir à `0 / OK`.

## 8. Créer un blocage entre A et B

Exécutez les opérations dans l’ordre indiqué et dans les deux onglets différents. Ne lancez pas `COMMIT` ou `ROLLBACK` dans A tant que l’étape de résolution ne le demande pas.

Dans **A**, définissez les garde-fous de la session :

```sql
SET statement_timeout = '5min';
SET idle_in_transaction_session_timeout = '10min';
```

Puis démarrez la transaction et modifiez le stock :

```sql
BEGIN;
UPDATE ventes.produits
SET stock = stock + 1
WHERE nom = 'Clavier'
RETURNING id, nom, stock;
```

Le résultat de la transaction A doit montrer le stock à **41**. Laissez cette transaction ouverte : elle conserve le verrou sur la ligne.

Dans **B**, définissez les mêmes garde-fous :

```sql
SET statement_timeout = '5min';
SET idle_in_transaction_session_timeout = '10min';
```

Démarrez ensuite la seconde mise à jour :

```sql
BEGIN;
UPDATE ventes.produits
SET stock = stock + 1
WHERE nom = 'Clavier'
RETURNING id, nom, stock;
```

La commande de B doit rester en attente du verrou détenu par A. Ne l’annulez pas.

## 9. Identifier la session responsable

Dans la session C, identifiez les deux connexions et les PID qui les bloquent :

```sql
SELECT
    pid,
    application_name,
    state,
    wait_event_type,
    wait_event,
    pg_blocking_pids(pid) AS sessions_bloquantes,
    clock_timestamp() - query_start AS age_derniere_requete,
    LEFT(query, 150) AS requete
FROM pg_stat_activity
WHERE datname = current_database()
  AND application_name IN ('tp5_session_a', 'tp5_session_b')
ORDER BY application_name;
```

Résultat attendu : A est `idle in transaction`; B est `active`, avec `wait_event_type = 'Lock'`, et `sessions_bloquantes` de B contient le PID de A.

![Session A responsable du blocage de B](images/Responsable-delai-B.png)

Dans le terminal, laissez le tableau d’alertes actualisé. Le compteur **Sessions bloquees** doit passer à `ALERTE`. La mesure des transactions inactives ne s’active qu’après 30 secondes.

Le tableau d’alertes doit montrer **Sessions bloquees** à `ALERTE`. Notez l’heure de détection.

![Alertes pendant le blocage](images/tous-alerte.png)

## 10. Résoudre le blocage et vérifier les données

Dans **A**, terminez la transaction sans conserver la modification :

```sql
ROLLBACK;
```

La mise à jour de B doit alors se terminer. Attendez son résultat, puis annulez également sa transaction dans **B** :

```sql
ROLLBACK;
```

Vérifiez le stock depuis A ; il doit être revenu à sa valeur initiale, normalement **40** :

```sql
SELECT id, nom, stock
FROM ventes.produits
WHERE nom = 'Clavier';
```

Dans C, vérifiez que les sessions ne sont plus bloquées :

```sql
SELECT
    application_name,
    state,
    pg_blocking_pids(pid) AS sessions_bloquantes
FROM pg_stat_activity
WHERE datname = current_database()
  AND application_name IN ('tp5_session_a', 'tp5_session_b');
```

Les sessions doivent être `idle` et `sessions_bloquantes` doit être vide. Le tableau d’alertes doit revenir à `OK`. Notez l’heure de résolution.

![Résolution du blocage et retour des alertes à OK](images/resolution-to.png)

## 11. Observer `lock_timeout`

Dans **A**, créez de nouveau une transaction qui conserve le verrou :

```sql
BEGIN;
UPDATE ventes.produits
SET stock = stock + 1
WHERE nom = 'Clavier';
```

Laissez A ouverte. Dans **B**, définissez un délai maximal d’attente de cinq secondes :

```sql
SET lock_timeout = '5s';
```

Exécutez ensuite dans B :

```sql
BEGIN;
UPDATE ventes.produits
SET stock = stock + 1
WHERE nom = 'Clavier';
```

Après environ cinq secondes, PostgreSQL doit interrompre la commande avec `canceling statement due to lock timeout`.

![Erreur de lock_timeout dans la session B](images/time-out-b-5s.png)

Terminez les transactions et réinitialisez le paramètre de B :

1. Dans **B** : `ROLLBACK;`
2. Dans **A** : `ROLLBACK;`
3. Dans **B** : `RESET lock_timeout;`

Après une erreur SQL dans une transaction, le `ROLLBACK` est nécessaire avant de pouvoir continuer à utiliser cette transaction.

## 12. Consulter la taille et la maintenance

Dans la session C, consultez la taille de la base :

```sql
SELECT
    current_database() AS base,
    pg_size_pretty(pg_database_size(current_database())) AS taille;
```

Consultez ensuite les estimations de lignes et les dernières opérations de maintenance :

```sql
SELECT
    schemaname,
    relname AS table_nom,
    n_live_tup AS lignes_vivantes_estimees,
    n_dead_tup AS anciennes_versions_estimees,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
WHERE schemaname IN ('ventes', 'atelier_perf')
ORDER BY schemaname, relname;
```

![Taille de la base et statistiques de maintenance](images/taille-base.png)

Dans un terminal **hors de `psql`**, consultez l’espace disque du volume et la consommation des conteneurs :

```bash
docker compose exec postgres \
  df -h /var/lib/postgresql/data
docker stats --no-stream
```

![Espace disque et statistiques Docker](images/docker-stat.png)

## 13. Consulter les journaux PostgreSQL

Dans un terminal, récupérez les 100 dernières lignes des journaux des 15 dernières minutes :

```bash
docker compose \
  logs --since=15m --tail=100 postgres
```

Repérez notamment `canceling statement due to lock timeout`. Cette erreur peut ne pas apparaître selon la configuration et la sortie des journaux ; indiquez-le dans le compte rendu si nécessaire. Ne copiez que les extraits utiles.

![Extrait des journaux PostgreSQL](images/log-tail.png)

## 14. Rédiger la fiche d’incident

Les captures de l’exercice indiquent les PID et heures suivants (horodatages du terminal `psql`, en UTC) :

| Élément | Réponse |
|---|---|
| Symptôme | La modification du stock du Clavier par l’application reste en attente |
| Détection | Alerte « Sessions bloquees » dans le tableau d’alertes, à `10:35 UTC` |
| Session affectée | PID `851`, `tp5_session_b` |
| Session responsable | PID `816`, `tp5_session_a` |
| Cause | La transaction A est restée ouverte (`idle in transaction`) et conserve un verrou sur la ligne du Clavier |
| Action | `ROLLBACK` contrôlé dans A, puis dans B |
| Vérification | Plus de session bloquante, stock revenu à sa valeur initiale, alertes à `OK` |
| Prévention | Transactions courtes, `lock_timeout` et `idle_in_transaction_session_timeout` adaptés |
| Heure de détection | `10:35 UTC` |
| Heure de résolution | `10:36 UTC` |
Le symptôme est ce que l’utilisateur ou la supervision observe : ici, la modification de B reste en attente. La cause est l’origine du problème : la transaction A, laissée ouverte, conserve le verrou. Réessayer la commande de B ne corrige pas la cause tant que la transaction A n’est pas terminée.

## 15. Proposer un plan d’actions préventif

Renseignez au moins **quatre** propositions. Le tableau suivant en fournit huit exemples :

| Risque | Action | Responsable | Indicateur | Seuil / fréquence | Procédure de réaction |
|---|---|---|---|---|---|
| Transaction laissée ouverte | Garantir `COMMIT` ou `ROLLBACK` dans tous les chemins du code et définir `idle_in_transaction_session_timeout` | Équipe développement | Sessions `idle in transaction` | > 30 s ; contrôle toutes les 5 s | Identifier le PID, contacter l’application, terminer proprement la transaction |
| Transaction trop longue | Réduire son périmètre et éviter toute attente utilisateur ou réseau pendant la transaction | Équipe développement | Âge de transaction (`xact_start`) | > 1 min | Analyser le code et découper la transaction |
| Attente excessive sur un verrou | Définir un `lock_timeout` adapté | Administrateur BDD | Sessions bloquées | ≥ 1 | Identifier le bloqueur avec `pg_blocking_pids` |
| Requête trop longue | Analyser le plan avec `EXPLAIN ANALYZE` et ajouter un index adapté si nécessaire | Administrateur BDD | Requêtes actives longues | > 10 s | Analyser et optimiser la requête ; annuler la requête si nécessaire |
| Saturation du stockage | Suivre l’espace libre et son évolution | Administrateur système | Pourcentage d’espace libre | < 20 % | Nettoyer les données temporaires ou étendre le stockage |
| Sauvegarde trop ancienne | Surveiller la dernière sauvegarde réussie et tester les restaurations | Administrateur BDD | Âge de la dernière sauvegarde | > 12 h, selon la stratégie du TP3 | Relancer la sauvegarde et diagnostiquer l’échec |
| Trop de connexions | Dimensionner et surveiller le pool de connexions | Administrateur BDD / développement | Nombre de connexions utilisées | > 80 % de `max_connections` | Identifier les clients et ajuster le pool |
| Alertes répétitives | Regrouper les événements liés et documenter une procédure de traitement | Équipe d’exploitation | Nombre d’alertes par incident | Selon la volumétrie | Traiter la cause racine plutôt que chaque alerte isolément |

Une supervision durable doit conserver un historique, détecter les pertes de collecte et notifier une personne ou une équipe. Le tableau exécuté dans `psql` pendant le TP illustre la détection, mais ne remplace pas un système de supervision persistant.

## Questions et livrables

Les réponses aux questions de compréhension sont dans [`Question.md`](./Question.md). Remettez la fiche d’incident et le plan d’actions préventif. Les images présentes dans ce guide illustrent les résultats observés pendant le TP.