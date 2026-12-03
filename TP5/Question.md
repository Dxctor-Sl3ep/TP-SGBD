# TP5 — Questions et exercices

## Questions de compréhension

### 1. Pourquoi utiliser un compte de supervision dédié ?

Le compte dédié applique le principe du moindre privilège.

### 2. Quelle différence existe entre `idle` et `idle in transaction` ?

`idle` signifie que la session attend une commande sans transaction ouverte. `idle in transaction` signifie qu’une transaction est ouverte, mais qu’aucune commande ne s’exécute.

### 3. Une session active consomme-t-elle nécessairement du processeur ?

Non. Une session active peut attendre un verrou, exécuter `pg_sleep` ou attendre une entrée/sortie, sans consommer de CPU pendant cette attente.

### 4. Comment identifier la session qui bloque une autre session ?

Appelez `pg_blocking_pids(pid)` pour la session bloquée afin d’obtenir les PID des sessions qui la bloquent.

### 5. Pourquoi la session B attend-elle alors que son `UPDATE` est simple ?

La ligne du Clavier est verrouillée par la transaction A, qui n’est pas terminée.

### 6. Pourquoi faut-il annuler les transactions A et B pour conserver le stock initial ?

A et B ont chacune ajouté 1 au stock, mais sans valider leur transaction avec `COMMIT`. Un `ROLLBACK` dans A puis dans B annule ces modifications et ramène le stock à sa valeur initiale (40).

### 7. Quelle différence existe entre `lock_timeout` et `statement_timeout` ?

`lock_timeout` limite le temps d’attente pour obtenir un verrou. `statement_timeout` limite la durée totale d’exécution d’une commande.

### 8. Une annulation de requête ferme-t-elle automatiquement la session ?

Non. `pg_cancel_backend` annule la requête en cours, mais laisse la session ouverte.

### 9. Pourquoi plusieurs alertes peuvent-elles correspondre au même incident ?

Un seul blocage peut produire plusieurs symptômes : B est bloquée, son `UPDATE` reste actif plus de 10 secondes, et A demeure inactive dans une transaction ouverte plus de 30 secondes.

### 10. Pourquoi faut-il surveiller aussi les sauvegardes et l’espace libre ?

Ces éléments ne sont pas visibles dans `pg_stat_activity`, mais leur absence peut avoir de graves conséquences. Une sauvegarde trop ancienne peut dépasser le RPO, et un disque plein peut arrêter la base.