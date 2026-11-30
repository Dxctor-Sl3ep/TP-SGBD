### Réponses aux questions de compréhension

1. **Pourquoi un volume Docker ne constitue-t-il pas une sauvegarde ?**  
   Un volume Docker conserve les données après la recréation du conteneur, mais il conserve aussi les erreurs. Une suppression effectuée avec SQL reste supprimée et peut être répliquée ou stockée sur le volume.

2. **Quelle différence existe entre RPO et RTO ?**  
   Le RPO, ou *Recovery Point Objective*, indique la quantité maximale de données que l’on accepte de perdre, exprimée en temps. Le RTO, ou *Recovery Time Objective*, indique le délai maximal autorisé pour rétablir le service après un incident.

3. **À quoi servent pg_dump et pg_restore ?**  
   `pg_dump` crée une sauvegarde logique cohérente d’une base, contenant les objets, les données et les permissions définies dans cette base. `pg_restore` lit une archive au format custom et restaure tout ou partie de son contenu dans une base de destination.

4. **Pourquoi vérifier le code de retour d’une commande ?**  
   Le code de retour indique si la commande s’est terminée avec succès. Sans vérification, une sauvegarde partielle ou absente peut être considérée comme valide. 

5. **Une empreinte SHA-256 prouve-t-elle qu’une base sera exploitable ?**  
   Non. Une empreinte SHA-256 montre seulement que le fichier n’a pas changé depuis le calcul de cette empreinte. 

6. **Pourquoi exporter les rôles séparément ?**  
   Les rôles sont des objets globaux à l’instance PostgreSQL ; `pg_dump` ne les sauvegarde pas tous avec une base. Il faut les exporter séparément avec `pg_dumpall --roles-only` et les restaurer avant ou pendant la reprise.

7. **Pourquoi les mots de passe ont-ils été exclus de l’export pédagogique ?**  
   Les mots de passe sont des informations sensibles. Même lorsqu’ils sont hachés dans PostgreSQL, ils ne doivent pas circuler inutilement dans des fichiers d’export ou être conservés avec une archive.

8. **Pourquoi le client ajouté après la sauvegarde est-il absent de la base restaurée ?**  
   Une sauvegarde est une photographie logique de la base au moment de son exécution par `pg_dump`. Le client inséré ensuite n’a pas encore été écrit dans l’archive. Après l’incident, une restauration depuis cette archive ne peut donc pas récupérer cette modification.

9. **Pourquoi vérifier les permissions après la restauration ?**  
   Une restauration peut réussir tout en laissant des accès incorrects : rôle manquant, propriétaire erroné, ACL non appliquée ou compte de l’application mal configuré. 

10. **Pourquoi la durée de pg_restore n’est-elle qu’une partie du délai de reprise ?**  
    Le RTO comprend l’identification de l’incident, le choix de la meilleure archive, les vérifications d’intégrité et de dépendances, la préparation de la destination, la restauration, les contrôles SQL, les tests métier, la validation et la remise en service de l’application. La durée seule de `pg_restore` est donc insuffisante pour mesurer toute la reprise.

11. **Que faudrait-il ajouter pour restaurer à un instant précis ?**  
    Il faudrait une sauvegarde physique de base précédente à l’heure recherchée et une suite continue de journaux WAL archivés couvrant jusqu’à l'instant.

12. **Pourquoi une sauvegarde située uniquement sur le même ordinateur reste-t-elle insuffisante face à la perte de cet ordinateur ?**  
    Une panne matérielle, un incendie, un vol, un ransomware ou une erreur sur le système peut rendre inutilisable la machine ainsi que toutes les sauvegardes qu’elle contient. Les archives doivent donc être copiées sur un support indépendant, idéalement hors site ou sur une infrastructure distincte.