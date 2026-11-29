# Questions et exercices

## Questions intégrées au TP

### Question 1 — Un conteneur démarré garantit-il que son service est prêt à recevoir des connexions ?

Non. Le conteneur peut être démarré alors que PostgreSQL initialise encore ses fichiers et n'accepte pas encore de connexions. 

### Question 2 — Pourquoi conserver `prix_unitaire` dans une ligne de commande alors que le produit possède déjà un prix ?

Pour conserver l'historique du prix payé. Le prix du catalogue peut changer, mais le montant d'une commande passée doit rester le même qu'a l'achat pour le client.

### Mini-exercice 1 — Afficher les produits dont le stock est inférieur à 35

```sql
SELECT nom, prix, stock
FROM ventes.produits
WHERE stock < 35
ORDER BY stock;
```

### Mini-exercice 2 — Ajouter deux claviers à la commande de Farid

```sql
INSERT INTO ventes.lignes_commande (commande_id, produit_id, quantite, prix_unitaire)
SELECT co.id, p.id, 2, 49.90
FROM ventes.commandes AS co
JOIN ventes.clients AS cl ON cl.id = co.client_id
CROSS JOIN ventes.produits AS p
WHERE cl.email = 'farid@example.com'
  AND p.nom = 'Clavier';
```

### Question 3 — Pourquoi une base contenant quelques lignes occupe-t-elle davantage que la seule taille du texte saisi ?

PostgreSQL stocke aussi des informations de gestion : métadonnées, en-têtes de lignes nécessaires notamment au MVCC... Les journaux WAL peuvent également occuper de l'espace disque.

### Question 4 — Quelle commande valide une modification dans une transaction ?

`COMMIT;` valide les modifications de la transaction.

## Questions de compréhension

### 1. Quelle différence existe entre PostgreSQL et pgAdmin ?

PostgreSQL est le serveur de base de données : il stocke les données et exécute les requêtes. 
pgAdmin est un client graphique d'administration, il ne stocke pas les données métier.

### 2. Quelle différence existe entre une base, un schéma et une table ?

La base de données est le conteneur global. Un schéma est un espace de noms qui organise les objets dans cette base, par exemple `ventes`. Une table contient les données organisées en lignes et en colonnes.

### 3. Pourquoi pgAdmin utilise-t-il `postgres` comme adresse du serveur ?

pgAdmin et PostgreSQL tournent dans des conteneurs distincts. Dans le conteneur pgAdmin, `localhost` désigne pgAdmin lui-même. `postgres` est le nom du service PostgreSQL sur le réseau Docker ; le DNS interne de Docker le redirige vers le bon conteneur.

### 4. À quoi sert une clé primaire ?

Elle identifie chaque ligne de manière unique et ne peut pas être `NULL`. Et peut également servire de clé étrangère sur une autre table.

### 5. Quel problème une clé étrangère permet-elle d'éviter ?

Elle empêche de créer une référence vers une ligne inexistante, dans notre cas elle empêche aussi de supprimer un client encore référencé par une commande.

### 6. Pourquoi associer `NOT NULL` et `CHECK` sur le prix ?

`NOT NULL` interdit l'absence de prix. `CHECK (prix >= 0)` interdit les prix négatifs.

### 7. Pourquoi conserver le prix de vente dans la ligne de commande ?

Pour garder le prix historique payé lors de la commande, même si le prix du produit dans le catalogue change ensuite.

### 8. Quelle différence existe entre `COMMIT` et `ROLLBACK` ?

`COMMIT` valide définitivement les changements de la transaction. `ROLLBACK` annule les changements effectués depuis le début de la transaction (`BEGIN`).

### 9. Pourquoi les données survivent-elles à la recréation des conteneurs ?

Les données PostgreSQL sont stockées dans le volume Docker nommé `postgres_data`, qui est indépendant du cycle de vie du conteneur. `docker compose down` supprime les conteneurs, mais pas ce volume ; le conteneur recréé peut donc réutiliser les mêmes données.

### 10. Pourquoi un volume Docker ne remplace-t-il pas une sauvegarde ?

Le volume reste sur la même machine et peut être perdu ou altéré avec elle. Il ne protège pas contre une suppression accidentelle, une corruption, une erreur humaine, une panne du disque ou le vol de la machine. Une sauvegarde est une copie indépendante et restaurable, idéalement conservée sur un autre support ou dans un autre emplacement.
