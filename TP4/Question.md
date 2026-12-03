# TP4 — Questions et exercices

## Questions intégrées au TP

### 1. Pourquoi existe-t-il déjà un index avant le premier `CREATE INDEX` ?

La clé primaire crée automatiquement un index unique B-tree sur `id`.

### 2. L’index sur `client_id` évite-t-il de lire tous les montants pour `SUM(montant)` ?

Non. La somme porte sur toutes les lignes, donc un parcours séquentiel est adapté.

### 3. L’index composé peut-il aussi servir à une recherche sur `client_id` seul ?

Oui, car `client_id` est sa première colonne. L’index simple peut alors être redondant pour certains usages ; ne le supprimez qu’après analyse des requêtes et des coûts.

### 4. Pourquoi l’index simple nécessite-t-il un tri pour les dernières commandes ?

Il retrouve les lignes du client mais ne les fournit pas dans l’ordre de `date_commande`.
## Mini-exercices

### 1. Choisir un stockage

| Support | Contenu proposé | Justification |
|---|---|---|
| SSD local performant | Tables actives, index très utilisés, éventuellement WAL | Faible latence et bon débit pour les accès fréquents et les écritures |
| Disque local de grande capacité, plus lent | Archives et données peu consultées, par exemple d’anciennes commandes | Grande capacité ; la latence est moins critique pour les accès rares |
| Stockage de sauvegarde indépendant | Sauvegardes `pg_dump`, export des rôles et empreintes | Les sauvegardes doivent rester disponibles en cas de perte du serveur |

Avant de déplacer des objets, il faut connaître les disques physiques sous-jacents, tester avec une charge représentative, répéter les mesures, observer la latence et les entrées/sorties, tenir compte des caches et intégrer les tablespaces à la stratégie de sauvegarde.

## Questions de compréhension

### 1. Pourquoi l’effet des index est-il peu visible sur une petite table ?

PostgreSQL peut lire rapidement toute la table ; le coût de ce parcours est faible et les différences de temps peuvent être inférieures aux variations de mesure. Un jeu de 200 000 lignes rend les plans et les écarts plus observables.

### 2. Quelle est la différence entre `EXPLAIN` et `EXPLAIN ANALYZE` ?

`EXPLAIN` affiche le plan estimé sans exécuter la requête. `EXPLAIN ANALYZE` l’exécute et affiche notamment les temps et nombres de lignes réels.

### 3. Pourquoi le coût affiché par le plan n’est-il pas un temps en millisecondes ?

C’est une unité interne de comparaison des plans, calculée à partir des statistiques et des paramètres du planificateur. Elle ne représente pas directement la durée sur la machine.

### 4. À quoi sert `ANALYZE` ?

À collecter des statistiques sur les données afin que le planificateur estime mieux la sélectivité des filtres.

### 5. Pourquoi l’index de clé primaire ne suffit-il pas pour rechercher par client ?

Il porte sur `id`, pas sur `client_id`.

### 6. Pourquoi l’index `(client_id, date_commande DESC)` évite-t-il le tri ?

Il permet de rechercher le client et de parcourir ses dates dans l’ordre décroissant.

### 7. Pourquoi un `Seq Scan` peut-il être le meilleur plan malgré les index ?

Lire la table séquentiellement est généralement plus efficace que parcourir un index puis revisiter les lignes.

### 8. Quels sont les coûts d’un index ?

L’espace disque, la maintenance lors des `INSERT`, `UPDATE` et `DELETE`, ainsi que les ressources et verrous nécessaires à sa création.

### 9. Pourquoi répéter les mesures et utiliser la médiane ?

Les temps varient selon le cache, la charge de la machine et la mémoire disponible. Plusieurs mesures réduisent l’influence d’une valeur atypique.

### 10. Deux volumes Docker correspondent-ils nécessairement à deux disques ?

Non. Plusieurs volumes peuvent être stockés sur le même disque physique.

### 11. Déplacer une table déplace-t-il ses index ?

Non. Les index sont des objets séparés et doivent être déplacés individuellement.

### 12. Un tablespace est-il une sauvegarde ?

Non. Il fait partie de l’instance PostgreSQL. Une sauvegarde physique doit couvrir son emplacement ; une restauration logique doit tenir compte des tablespaces référencés ou replacer les objets dans un emplacement approprié.
