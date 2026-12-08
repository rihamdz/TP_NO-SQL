# Installation et configuration de MongoDB

Pour réaliser ce TP, j'ai installé MongoDB Community Server 9.0 ainsi que MongoDB Compass sous Windows.

J'ai ensuite établi une connexion au serveur local à l'aide de l'adresse mongodb://localhost:27017.

Pour importer les données, j'ai téléchargé MongoDB Database Tools (version 100.20.1), qui contient notamment les utilitaires mongoimport et mongorestore.
 # Partie 1 — Prise en main de Redis

## 1. Présentation

Redis est un système de gestion de bases de données NoSQL de type clé-valeur. Il permet d'associer une clé unique à une valeur pouvant prendre différentes formes : chaîne de caractères, liste, ensemble, ensemble ordonné ou table de hachage.

Redis stocke principalement les données en mémoire vive, ce qui permet un accès rapide aux informations. Il est notamment utilisé pour la mise en cache, la gestion des sessions et les applications en temps réel.

Il appartient à l'une des quatre familles de bases de données NoSQL :

- Clé-valeur : Redis.
- Documentaire : MongoDB et CouchDB.
- Colonnes larges : Cassandra.
- Graphes : Neo4j.

Dans cette partie, je vais  tester les commandes présentées dans les trois vidéos du cours.
### 1.2. Installation et démarrage de Redis

 j'ai utilisé WSL2 (Windows Subsystem for Linux) avec la distribution Ubuntu afin d'exécuter Redis dans un environnement Linux.

J'ai installé Redis à l'aide des commandes suivantes :

```bash
sudo apt update
sudo apt install redis-server -y
```

J'ai ensuite vérifié la version installée :

```bash
redis-server --version
```

La version obtenue est Redis 7.0.15.

Pour démarrer le serveur et me connecter à celui-ci, j'ai exécuté les commandes suivantes :

```bash
sudo service redis-server start
redis-cli
```

Le client se connecte au serveur local à l'adresse 127.0.0.1 sur le port 6379.

Enfin, j'ai testé la connexion à l'aide de la commande `PING`. Le serveur a renvoyé `PONG`, ce qui confirme son bon fonctionnement.
![alt text](/TP1/captures/capture1.png)
*Figure : démarrage du serveur Redis et vérification de la connexion.*

### 1.3. Manipulation des clés et des valeurs

Pour commencer, j'ai testé les opérations de création, de lecture, de modification et de suppression d'une clé dans Redis.

```redis
SET demo "Bonjour"
GET demo
SET demo "Bonsoir"
GET demo
DEL demo
GET demo
```

J'ai créé la clé `demo` avec la valeur « Bonjour », puis récupéré sa valeur avec la commande `GET`. J'ai ensuite modifié cette valeur en utilisant de nouveau la commande `SET`.

La commande `DEL` a renvoyé la valeur 1, indiquant que la clé a bien été supprimée. La dernière commande `GET` a renvoyé `(nil)`, ce qui confirme que la clé n'existe plus.

![alt text](/TP1/captures/capture2.png)

*Figure : réalisation des opérations CRUD dans Redis.*

### 1.4. Manipulation des compteurs

Pour simuler le comptage des visiteurs d'un site web, j'ai créé une clé `visiteurs` initialisée à 0.

```redis
SET visiteurs 0
INCR visiteurs
INCR visiteurs
INCR visiteurs
GET visiteurs
DECR visiteurs
GET visiteurs
```

J'ai utilisé la commande `INCR` pour incrémenter le compteur et la commande `DECR` pour le décrémenter. Après trois incrémentations et une décrémentation, j'ai obtenu une valeur finale de 2.

Ces opérations sont atomiques, ce qui permet d'éviter les pertes de mises à jour lorsque plusieurs clients incrémentent simultanément le même compteur.

![alt text](/TP1/captures/capture3.png)


*Figure : incrémentation et décrémentation d'un compteur dans Redis.*

### 1.5. Gestion de la durée de vie des clés

J'ai créé une clé `maCle` afin de tester le mécanisme d'expiration proposé par Redis.

```redis
SET maCle "maValeur"
TTL maCle
EXPIRE maCle 60
TTL maCle
GET maCle
```

La première commande `TTL` a renvoyé -1, car aucune durée de vie n'était définie. J'ai ensuite fixé une durée de vie de 60 secondes avec la commande `EXPIRE`.

En consultant de nouveau le TTL, j'ai obtenu 51 secondes restantes.

Après expiration, j'ai exécuté les commandes suivantes :

```redis
TTL maCle
GET maCle
```

Les résultats -2 et `(nil)` confirment que Redis a automatiquement supprimé la clé.

Ce mécanisme est notamment utile pour gérer les données temporaires et les sessions utilisateurs.

![alt text](/TP1/captures/capture4.png)
*Figure : définition et vérification de la durée de vie d'une clé.*

### 1.6. Manipulation des listes (Lists)

J'ai créé une liste `mesCours` contenant différents noms de cours.

```redis
RPUSH mesCours "BDA"
RPUSH mesCours "Services Web"
LRANGE mesCours 0 -1
```

La commande `RPUSH` permet d'ajouter des éléments à la fin de la liste, tandis que `LRANGE` permet d'afficher son contenu.

J'ai ensuite testé les commandes suivantes :

```redis
GET mesCours
TYPE mesCours
```

La commande `GET` a renvoyé une erreur `WRONGTYPE`, car elle ne permet pas de lire une liste. La commande `TYPE` a confirmé que `mesCours` est de type `list`.

Pour manipuler les deux extrémités de la liste, j'ai exécuté :

```redis
LPUSH mesCours "Algorithmique"
LRANGE mesCours 0 -1
LPOP mesCours
LRANGE mesCours 0 -1
RPUSH mesCours "Services Web"
LRANGE mesCours 0 -1
LLEN mesCours
RPOP mesCours
LRANGE mesCours 0 -1
```

J'ai constaté que les listes Redis conservent l'ordre des éléments et acceptent les doublons. Après l'ajout d'un deuxième élément « Services Web », la taille de la liste est passée à 3.

Après la dernière suppression, la liste contient de nouveau les deux éléments « BDA » et « Services Web ».

![alt text](/TP1/captures/capture5.png)

*Figure : manipulation d'une liste dans Redis.*

### 1.7. Manipulation des ensembles (Sets)

J'ai créé un ensemble `utilisateurs` à l'aide de la commande `SADD`.

```redis
SADD utilisateurs "Augustin"
SADD utilisateurs "Ines"
SADD utilisateurs "Samir"
SADD utilisateurs "Marc"
SADD utilisateurs "Marc"
SMEMBERS utilisateurs
SCARD utilisateurs
```

Lors du deuxième ajout de Marc, Redis a renvoyé 0. J'ai ainsi constaté que, contrairement aux listes, les ensembles n'acceptent pas les doublons. La commande `SCARD` a confirmé la présence de quatre éléments distincts.

J'ai ensuite créé un deuxième ensemble afin de tester les opérations ensemblistes.

```redis
SADD autresUtilisateurs "Antoine" "Philippe" "Samir"
SMEMBERS autresUtilisateurs
SUNION utilisateurs autresUtilisateurs
SINTER utilisateurs autresUtilisateurs
SDIFF utilisateurs autresUtilisateurs
```

L'union a renvoyé six utilisateurs distincts, l'intersection a renvoyé uniquement Samir et la différence a renvoyé Ines, Augustin et Marc.
![alt text](/TP1/captures/capture6.png)
*Figure : manipulation des ensembles et opérations ensemblistes dans Redis.*

### 1.8. Manipulation des ensembles triés (Sorted Sets)

J'ai créé un ensemble trié `score4` afin d'associer chaque étudiant à une note.

```redis
ZADD score4 19 Augustin
ZADD score4 18 Ines
ZADD score4 14 Samir
ZADD score4 12 Marc
ZADD score4 8 Philippe
```

J'ai ensuite affiché les éléments dans l'ordre croissant et décroissant de leurs scores.

```redis
ZRANGE score4 0 -1
ZRANGE score4 0 -1 WITHSCORES
ZRANGE score4 0 1
ZREVRANGE score4 0 -1 WITHSCORES
```

L'option `WITHSCORES` permet d'afficher les scores associés aux éléments.

J'ai également testé la récupération du rang et la modification d'un score.

```redis
ZRANK score4 Augustin
ZREVRANK score4 Augustin
ZSCORE score4 Samir
ZADD score4 20 Samir
ZREVRANGE score4 0 -1 WITHSCORES
ZCARD score4
```

Après avoir modifié la note de Samir de 14 à 20, j'ai constaté qu'il est passé en première position du classement décroissant. Le nombre d'éléments est resté égal à 5.

Les ensembles triés permettent donc de maintenir automatiquement un classement selon des scores.

*Figure : manipulation des ensembles triés dans Redis.*

### 1.8. Manipulation des ensembles triés (Sorted Sets)

J'ai créé un ensemble trié `score4` afin d'associer chaque étudiant à une note.

```redis
ZADD score4 19 Augustin
ZADD score4 18 Ines
ZADD score4 14 Samir
ZADD score4 12 Marc
ZADD score4 8 Philippe
```

J'ai ensuite affiché les éléments dans l'ordre croissant et décroissant de leurs scores.

```redis
ZRANGE score4 0 -1
ZRANGE score4 0 -1 WITHSCORES
ZRANGE score4 0 1
ZREVRANGE score4 0 -1 WITHSCORES
```

L'option `WITHSCORES` permet d'afficher les scores associés aux éléments.

J'ai également testé la récupération du rang et la modification d'un score.

```redis
ZRANK score4 Augustin
ZREVRANK score4 Augustin
ZSCORE score4 Samir
ZADD score4 20 Samir
ZREVRANGE score4 0 -1 WITHSCORES
ZCARD score4
```

Après avoir modifié la note de Samir de 14 à 20, j'ai constaté qu'il est passé en première position du classement décroissant. Le nombre d'éléments est resté égal à 5.

Les ensembles triés permettent donc de maintenir automatiquement un classement selon des scores.

### 1.9. Manipulation des tables de hachage (Hashes)

J'ai utilisé les Hashes pour représenter des utilisateurs possédant plusieurs attributs.

```redis
HSET user:11 username Youssef
HSET user:11 age 31
HSET user:11 email youssef@mail.fr
HGETALL user:11
TYPE user:11
```

J'ai ensuite créé un deuxième utilisateur en renseignant plusieurs champs dans une seule commande.

```redis
HSET user:4 username Augustin age 5 email augustin@mail.fr
HGETALL user:4
```

Pour modifier et consulter les attributs de cet utilisateur, j'ai exécuté les commandes suivantes :

```redis
HINCRBY user:4 age 4
HGET user:4 age
HGET user:4 username
HVALS user:4
HKEYS user:4
HLEN user:4
HGETALL user:4
```

La commande `HINCRBY` a permis de modifier l'âge d'Augustin de 5 à 9.

Enfin, j'ai testé la flexibilité du schéma en ajoutant un nouveau champ à un seul utilisateur.

```redis
HSET user:11 ville Paris
HGETALL user:11
HGETALL user:4
HGET user:4 ville
```

J'ai constaté que Youssef possède désormais quatre champs, tandis qu'Augustin en possède toujours trois. La dernière commande a renvoyé `(nil)`, car le champ `ville` n'existe pas pour cet utilisateur.

Contrairement aux bases relationnelles classiques, les Hashes Redis ne nécessitent donc pas de schéma fixe.

### 1.10. Mécanisme Publish/Subscribe (Pub/Sub)

Pour tester le mécanisme Pub/Sub, j'ai ouvert deux terminaux connectés au même serveur Redis. Le premier joue le rôle d'abonné et le deuxième celui d'éditeur.

Dans le premier terminal, j'ai exécuté :

```redis
SUBSCRIBE mescours user:1
```

Dans le deuxième terminal, j'ai publié les messages suivants :

```redis
PUBLISH mescours "Un nouveau cours sur MongoDB"
PUBLISH user:1 "Bonjour user 1"
```

J'ai constaté que les deux messages ont été reçus dans le premier terminal.

J'ai également testé une publication en l'absence d'abonné. La commande `PUBLISH` a renvoyé 0, ce qui montre que Redis Pub/Sub ne conserve pas les messages pour les futurs abonnés.

Ce mécanisme permet ainsi de transmettre des messages en temps réel entre plusieurs clients.

![alt text](/TP1/captures/capture7.png)

![alt text](/TP1/captures/capture8.png)

*Figure : communication entre deux clients Redis avec Pub/Sub.*

### 1.11. Abonnement par motif (PSUBSCRIBE)

J'ai ensuite testé l'abonnement à plusieurs canaux à l'aide d'un motif.

Dans le premier terminal, j'ai exécuté :

```redis
PSUBSCRIBE mes*
```

Dans le deuxième terminal, j'ai publié trois messages sur différents canaux.

```redis
PUBLISH mescours "Nouveau cours"
PUBLISH mesnotes "Une nouvelle note est arrivée"
PUBLISH notes "Nouvelle note"
```

J'ai constaté que seuls les messages publiés sur les canaux `mescours` et `mesnotes` ont été reçus. La publication sur le canal `notes` a renvoyé 0, car son nom ne correspond pas au motif `mes*`.

La commande `PSUBSCRIBE` permet donc de s'abonner à plusieurs canaux sans préciser individuellement leurs noms.
![alt text](/TP1/captures/capture9.png)
*Figure : abonnement par motif dans Redis.*

### 1.12. Gestion des bases de données Redis

J'ai commencé par afficher les clés présentes dans la base de données par défaut.

```redis
KEYS *
DBSIZE
```

J'ai obtenu sept clés dans la base 0.

J'ai ensuite sélectionné la base 1 afin de vérifier son contenu.

```redis
SELECT 1
KEYS *
DBSIZE
SET visiteurs 100
GET visiteurs
```

Cette base était initialement vide. J'y ai créé une clé `visiteurs` avec la valeur 100.

```redis
SELECT 0
GET visiteurs
KEYS *
SELECT 1
GET visiteurs
SELECT 0
```

En changeant de base, j'ai constaté que la clé `visiteurs` possède la valeur 2 dans la base 0 et la valeur 100 dans la base 1.

Cette manipulation montre que les bases logiques Redis disposent d'espaces de clés distincts au sein d'un même serveur.

![alt text](/TP1/captures/capture10.png)

*Figure : sélection et manipulation des bases de données Redis.*

### 1.13. Persistance des données

J'ai consulté la configuration de Redis afin d'identifier le mécanisme de persistance utilisé.

```redis
CONFIG GET save
CONFIG GET appendonly
CONFIG GET dir
CONFIG GET dbfilename
```

J'ai constaté que Redis utilise la persistance RDB et que le fichier de sauvegarde se trouve dans `/var/lib/redis/dump.rdb`.

J'ai ensuite créé une clé et déclenché une sauvegarde manuelle.

```redis
SET testPersistance "Donnee sauvegardee"
SAVE
LASTSAVE
```

Après avoir redémarré le serveur Redis, j'ai vérifié la présence des données.

```redis
GET testPersistance
GET visiteurs
KEYS *
```

J'ai retrouvé les données sauvegardées avant le redémarrage, ce qui confirme le fonctionnement de la persistance RDB.

![alt text](/TP1/captures/capture11.png)

### Conclusion de la partie Redis

Ce TP m'a permis de découvrir Redis, une base de données NoSQL appartenant à la famille clé-valeur. J'ai manipulé différentes structures de données, testé la gestion des données temporaires, la communication Pub/Sub ainsi que la persistance des données.

J'ai également constaté que Redis permet de manipuler des données sans imposer de schéma fixe.
