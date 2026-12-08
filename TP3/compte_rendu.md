

TP3 — Le partitionnement sous MongoDB
1. Objectif du TP
L'objectif de ce TP est de mettre en place un cluster MongoDB utilisant le partitionnement des données (sharding).

Contrairement à la réplication étudiée dans le TP précédent, le partitionnement permet de répartir les données entre plusieurs serveurs afin de distribuer la charge de travail et le stockage.

Le cluster étudié est composé d'un serveur de configuration, d'un routeur mongos et de deux shards.

2. Préparation de l'environnement
Avant de commencer les manipulations, j'ai arrêté les instances MongoDB utilisées dans le TP précédent et vérifié les ports disponibles.

J'ai ensuite vérifié les versions des outils nécessaires :

Mongos : 9.0.8
Python : 3.12.9
PyMongo : 4.20.2
J'ai également créé le répertoire TP3-MongoDB pour séparer les fichiers de stockage de ce TP de ceux des TP précédents.

3. Démarrage et initialisation du serveur de configuration
J'ai démarré le serveur de configuration sur le port 27019 avec le Replica Set nommé replicaconfig et le répertoire de stockage configsvrdb.

Le serveur de configuration permet de conserver les métadonnées du cluster, notamment les informations concernant la répartition des données entre les shards.

Après le démarrage du serveur, je me suis connectée à celui-ci depuis MongoDB Compass afin d'initialiser son Replica Set avec la commande rs.initiate().

L'initialisation a réussi avec un résultat ok: 1.

La commande rs.status() a permis de vérifier que le serveur possède le rôle PRIMARY et qu'il est disponible (health: 1).

Enfin, la commande db.hello().isWritablePrimary a retourné true, ce qui confirme que le serveur est opérationnel.

4. Démarrage du routeur Mongos
J'ai démarré le routeur Mongos en lui indiquant l'adresse du serveur de configuration replicaconfig/localhost:27019.

Le routeur Mongos sert d'intermédiaire entre le client et les différents shards. Il utilise les métadonnées du serveur de configuration pour déterminer vers quel shard envoyer les requêtes.

Problème rencontré
Lors de la connexion depuis MongoDB Compass, la commande sh.status() retournait une erreur indiquant que la connexion ne se faisait pas vers un routeur Mongos.

Après vérification des processus Windows, j'ai constaté que l'ancien serveur MongoDB utilisé dans le TP1 était toujours actif.

J'ai donc arrêté le service MongoDB depuis PowerShell en mode administrateur, puis je me suis reconnectée au routeur avec l'adresse 127.0.0.1:27017.

Vérification
La commande db.hello().msg a retourné isdbgrid, ce qui confirme que la connexion se fait bien vers Mongos.

La commande sh.status() montre qu'un routeur est actif et que le balancer est activé. La liste des shards est encore vide, car aucun serveur de stockage n'a été ajouté au cluster.


5. Création et initialisation des shards
J'ai démarré deux serveurs MongoDB destinés au stockage des données :

Le premier serveur sur le port 20004, avec le Replica Set replicashard1 et le répertoire serv1.
Le deuxième serveur sur le port 20005, avec le Replica Set replicashard2 et le répertoire serv2.
L'option --shardsvr permet de définir ces serveurs comme des serveurs de partitionnement.

Je me suis ensuite connectée à chaque serveur depuis MongoDB Compass pour initialiser son Replica Set avec la commande rs.initiate().

Les deux initialisations ont retourné ok: 1. La commande db.hello().isWritablePrimary a retourné true sur les deux serveurs.

6. Ajout des shards au cluster
Après avoir initialisé les deux Replica Sets, je me suis connectée au routeur Mongos pour ajouter les deux shards au cluster avec la commande sh.addShard().

Les deux commandes ont retourné ok: 1, ce qui confirme que les serveurs ont été ajoutés correctement.

J'ai ensuite utilisé les commandes sh.status() et db.adminCommand({ listShards: 1 }) pour vérifier la configuration du cluster.

Les résultats montrent la présence des deux shards :

replicashard1 : localhost:20004
replicashard2 : localhost:20005
Le balancer est également activé. Son rôle est de répartir les données entre les shards lorsque cela est nécessaire.

Pour le moment, aucune migration n'a été effectuée, car nous n'avons pas encore créé de collection partitionnée ni inséré de films.

Le cluster est maintenant prêt pour le partitionnement des données.

7. Partitionnement de la collection films
J'ai activé le partitionnement sur la base de données mabasefilms avec la commande sh.enableSharding().

J'ai ensuite partitionné la collection films en utilisant l'attribut titre comme clé de partitionnement.

Le choix de { titre: 1 } correspond à un partitionnement par intervalles de valeurs.

Les deux commandes ont retourné ok: 1, ce qui confirme que le partitionnement a réussi.

La commande sh.status() montre que MongoDB a créé un premier chunk sur le shard replicashard2. Ce chunk couvre toutes les valeurs possibles du titre, de MinKey à MaxKey.

La commande db.films.getIndexes() montre également la présence de deux index :

_id_ : index créé par défaut.
titre_1 : index utilisé pour le partitionnement.
Avant l'exécution du programme Python, j'ai vérifié le nombre de documents présents dans la collection. Le résultat est égal à 0.

La collection est donc prête pour l'insertion des films et l'observation de leur répartition entre les shards.

8. Insertion des films avec Python
J'ai lancé le programme monappunparun.py fourni par l'enseignant.

Ce programme utilise la bibliothèque PyMongo pour se connecter au routeur Mongos et tenter d’insérer un million de films dans la collection mabasefilms.films.

Les insertions sont réalisées document par document avec la méthode insert_one().

Pendant l'exécution du programme, j'ai utilisé la commande db.films.countDocuments({}) pour suivre l'évolution du nombre de documents.

Vérification	Nombre de documents
Avant insertion	0
Première vérification	3052
Deuxième vérification	3863
Troisième vérification	4673
L'augmentation progressive du nombre de documents confirme que les insertions fonctionnent correctement.


9. Observation de la répartition des données
Pendant l'exécution du programme Python, j'ai effectué plusieurs vérifications du nombre de documents présents dans la collection.

Vérification	Nombre de documents
Avant insertion	0
Première vérification	3052
Deuxième vérification	3863
Troisième vérification	4673
Dernière vérification	17613
J'ai interrompu le programme avant la fin de l'insertion du million de films.

Pour observer la répartition des données, j'ai utilisé la commande db.films.getShardDistribution().

Les résultats obtenus sont les suivants :

Shard	Nombre de films	Pourcentage
replicashard1	0	0 %
replicashard2	17613	100 %
Le volume total des données est de 2,18 Mio, avec une taille moyenne de 130 octets par document.

10. Division et migration des chunks
Avant la migration, les 17 613 films étaient stockés sur replicashard2. Le balancer était activé, mais aucune migration automatique n'avait été observée.

Pour observer concrètement la migration, j'ai divisé manuellement le chunk initial avec la commande suivante :

sh.splitAt("mabasefilms.films", { titre: "Les Portes du Vent" })
La commande a retourné ok: 1. Les deux chunks obtenus étaient encore sur le deuxième shard.

J'ai ensuite déplacé le chunk contenant la valeur Les Portes du Vent vers le premier shard :

sh.moveChunk("mabasefilms.films", { titre: "Les Portes du Vent" }, "replicashard1")
La migration a réussi (ok: 1) en 909 ms.

11. Vérification après la migration
La commande sh.status() indique une migration réussie et un chunk sur chaque shard.

Shard	Nombre de films avant	Nombre de films après	Chunks après
replicashard1	0	5928	1
replicashard2	17613	11685	1
Total	17613	17613	2
Le premier shard contient désormais les titres compris entre Les Portes du Vent (inclus) et MaxKey. Le deuxième conserve les titres compris entre MinKey et Les Portes du Vent (exclu).

Juste après la migration, getShardDistribution() affichait 23 541 documents. En consultant sh.status(), j'ai constaté que 5 928 documents orphelins étaient encore présents sur le shard d'origine, en attente de nettoyage. Les nombres du tableau correspondent aux documents appartenant réellement à chaque shard (numOwnedDocuments).

L'historique config.changelog confirme le déplacement de replicashard2 vers replicashard1 avec la mention success.

Enfin, db.films.countDocuments({}) a retourné 17 613. Le nombre de documents de la collection est donc resté identique après la migration.

Conclusion
Ce TP m'a permis de comprendre le fonctionnement du partitionnement dans MongoDB et de mettre en place un cluster composé d'un serveur de configuration, d'un routeur Mongos et de deux shards.

J'ai utilisé le titre comme clé de partitionnement, inséré des films avec Python, puis divisé et déplacé un chunk manuellement. Les données sont désormais réparties entre les deux shards, sans perte de documents.



0