# TP2 — Questions et exercices

## Questions de compréhension

### 1. Quelle différence existe entre authentification et autorisation ?

L’**authentification** vérifie l’identité d’un compte, par exemple grâce à son nom d’utilisateur et son mot de passe. L’**autorisation** détermine les actions que ce compte peut effectuer.

### 2. Quelle différence existe entre un rôle `LOGIN` et un rôle `NOLOGIN` ?

Un rôle `LOGIN` peut ouvrir une session PostgreSQL et servir de compte de connexion. Un rôle `NOLOGIN` ne peut pas se connecter directement.

### 3. Quel est l’intérêt d’attribuer les permissions à un groupe ?

On attribue les permissions une seule fois au rôle de groupe, puis on ajoute ou retire les comptes de ce groupe. Cela simplifie l’administration, garantit des droits cohérents entre les membres et réduit les oublis lors de l’arrivée ou du départ d’une personne.

### 4. Pourquoi `CONNECT` ne suffit-il pas pour lire les tables ?

`CONNECT` autorise uniquement l’ouverture d’une connexion à la base. Pour lire une table, le compte doit aussi avoir `USAGE` sur son schéma et `SELECT` sur cette table. Les permissions s’appliquent à différents niveaux.

### 5. Quelle différence existe entre `USAGE` et `CREATE` sur un schéma ?

`USAGE` permet d’accéder aux objets du schéma lorsqu’on possède les permissions nécessaires sur ces objets. `CREATE` permet d’y créer de nouveaux objets, comme des tables.

### 6. Pourquoi limiter `UPDATE` à certaines colonnes ?

Le privilège `UPDATE` limité à des colonnes applique le principe du moindre privilège : le compte ne peut modifier que les données nécessaires à son travail.

### 7. Pourquoi les tests doivent-ils utiliser de vraies connexions ?

Une connexion distincte vérifie que le compte peut réellement s’authentifier et que les permissions effectives correspondent à son identité. Elle évite aussi de croire qu’un test prouve les droits d’Alice ou de l’application alors qu’il a été exécuté avec `nova_admin`.

### 8. Pourquoi `REVOKE` ne garantit-il pas toujours la disparition d’un accès ?

`REVOKE` retire le privilège accordé par une source donnée, mais le même droit peut encore être obtenu directement, via un autre rôle hérité, ou via `PUBLIC`.

### 9. `NOLOGIN` ferme-t-il les connexions existantes ?

Non. `NOLOGIN` empêche les nouvelles connexions, mais ne termine pas les sessions déjà ouvertes.