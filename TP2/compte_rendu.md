# TP2 - Réplication et tolérance aux pannes

## Partie 1 - Réplication avec MongoDB

### 1. Principe de la réplication

La réplication consiste à conserver plusieurs copies des mêmes données sur différents serveurs. MongoDB utilise un Replica Set composé d'un Primary et de plusieurs Secondaries afin d'assurer la disponibilité des données en cas de panne.

### 2. Mise en place des serveurs

Pour simuler un système distribué sur une seule machine, j'ai créé trois répertoires de stockage : disque1, disque2 et disque3.

J'ai ensuite démarré trois instances MongoDB sur les ports 27018, 27019 et 27020, en utilisant le même nom de Replica Set : monReplicaSet.

Chaque instance possède son propre port et son propre répertoire de stockage.
### 3. Vérification du démarrage des serveurs

Après avoir démarré les trois instances MongoDB dans trois terminaux différents, j'ai vérifié que les ports 27018, 27019 et 27020 étaient bien en écoute à l'aide de la commande PowerShell suivante :

```powershell
Get-NetTCPConnection -LocalPort 27018,27019,27020 -State Listen | Select-Object LocalPort, State
```

Les trois ports sont dans l'état Listen, ce qui confirme que les trois instances MongoDB sont démarrées.

![alt text](/TP2/captures/capture1.png)

### 4. Initialisation du Replica Set

Je me suis connectée à la première instance MongoDB sur le port 27018 à l'aide de MongoDB Compass.

J'ai ensuite utilisé la commande `rs.initiate()` pour initialiser le Replica Set nommé monReplicaSet, en ajoutant la première instance comme membre.

La commande a retourné `ok: 1`, ce qui confirme que l'initialisation a réussi.

### 5. Ajout des serveurs secondaires

Après l'initialisation du Replica Set, j'ai vérifié que la première instance était devenue Primary avec la commande `db.hello().isWritablePrimary`. Le résultat obtenu est `true`.

J'ai ensuite ajouté les deux autres instances avec la commande `rs.add()`. Les deux commandes ont retourné `ok: 1`.

### 6. Vérification de l'état du Replica Set

J'ai utilisé la commande `rs.status()` pour vérifier l'état des différents membres.

| Serveur | Rôle | Health |
|---|---|---|
| localhost:27018 | PRIMARY | 1 |
| localhost:27019 | SECONDARY | 1 |
| localhost:27020 | SECONDARY | 1 |

Les trois serveurs sont accessibles (health = 1). Le serveur Primary reçoit les opérations d'écriture, tandis que les deux serveurs Secondary répliquent ses données.

Le Replica Set est donc correctement configuré.

### 7. Vérification de la configuration du Replica Set

La commande `rs.config()` permet de consulter la configuration du Replica Set.

Les trois membres possèdent une priorité de 1 et disposent chacun d'un droit de vote. Ils peuvent donc participer à une élection et devenir Primary.

La configuration indique également que les serveurs échangent des messages heartbeat toutes les deux secondes afin de vérifier leur disponibilité.

### 8. Création de la base et insertion des données

Sur le serveur Primary (port 27018), j'ai créé une base de données nommée `demo1` et une collection nommée `personne`.

J'ai ensuite inséré trois documents correspondant aux personnes Ali, Sara et Amine avec la commande `insertMany()`.

La commande `find()` permet de consulter les documents insérés. La commande `countDocuments()` retourne 3, ce qui confirme que les trois documents sont présents dans la collection.

L'objectif de cette manipulation est de vérifier par la suite que les données sont automatiquement répliquées sur les serveurs secondaires.
### 9. Vérification de la réplication sur un serveur Secondary

Je me suis connectée à la deuxième instance MongoDB sur le port 27019 à l'aide de MongoDB Compass.

La commande `db.hello().secondary` retourne `true`, ce qui confirme que cette instance est bien un serveur secondaire.

J'ai sélectionné la base `demo1` et utilisé la commande `db.getMongo().setReadPref("secondary")` pour définir la préférence de lecture sur le serveur secondaire.

La commande `show collections` affiche la collection `personne`.

En utilisant la commande `find()`, j'ai retrouvé les trois documents insérés précédemment sur le Primary, avec les mêmes identifiants.

La commande `countDocuments()` retourne également 3.
![alt text](/TP2/captures/capture2.png)
Cette manipulation confirme que les données ont été automatiquement répliquées du serveur Primary vers le serveur Secondary, sans effectuer une nouvelle insertion.

### 10. Test d'écriture sur un serveur Secondary

Pour vérifier si un serveur secondaire accepte les opérations d'écriture, j'ai essayé d'insérer une nouvelle personne nommée Karim sur l'instance MongoDB du port 27019.

La commande `insertOne()` a retourné l'erreur suivante :

`MongoServerError[NotWritablePrimary]: not primary`

J'ai ensuite vérifié le nombre de documents dans la collection. Le résultat reste égal à 3, ce qui confirme que l'insertion n'a pas été effectuée.

![alt text](/TP2/captures/capture3.png)

Cette manipulation montre que seul le serveur Primary accepte les opérations d'écriture. Les serveurs Secondary répliquent les données du Primary et peuvent être utilisés pour la lecture.

### 11. Simulation d'une panne du serveur Primary

Pour tester la tolérance aux pannes, j'ai arrêté le serveur Primary sur le port 27018 en utilisant Ctrl+C dans son terminal PowerShell.

Après quelques secondes, j'ai consulté l'état du Replica Set depuis le serveur 27019.

Les résultats montrent que le serveur 27019 est devenu Primary et que le serveur 27020 est resté Secondary.

La commande `db.hello().primary` retourne `localhost:27019`, ce qui confirme l'élection du nouveau Primary.

Le Replica Set possède trois membres votants. Après l'arrêt d'un serveur, les deux membres restants représentent toujours la majorité nécessaire pour organiser une élection.

Cette manipulation montre que MongoDB peut élire automatiquement un nouveau Primary lorsqu'un serveur devient indisponible.

Une erreur de décodage BSON est apparue lors des consultations suivantes de `rs.status()`. Cependant, la commande `db.hello().primary` a permis de confirmer le résultat de l'élection.
![alt text](/TP2/captures/capture4.png.png)

### 12. Vérification de la disponibilité des données après la panne

Après l'élection du nouveau Primary sur le port 27019, j'ai utilisé la commande `db.hello().isWritablePrimary` qui retourne `true`.

J'ai ensuite consulté la collection `personne` et retrouvé les trois documents insérés avant l'arrêt du premier serveur.

Pour vérifier que les opérations d'écriture sont de nouveau possibles, j'ai inséré une nouvelle personne nommée Nadia.

L'insertion a réussi et la commande `countDocuments()` retourne maintenant 4.

Cette manipulation montre que le Replica Set permet de rétablir les opérations de lecture et d'écriture après la panne du Primary, tout en conservant les données précédemment répliquées.

### 13. Redémarrage de l'ancien Primary

J'ai redémarré le serveur MongoDB sur le port 27018 en utilisant le même répertoire de stockage et le même nom de Replica Set.

Après le redémarrage, j'ai consulté l'état des membres avec la commande `rs.status()`.

Le serveur 27018 a rejoint automatiquement le Replica Set en tant que Secondary. Le serveur 27019 conserve son rôle de Primary et le serveur 27020 reste Secondary.

Les trois serveurs possèdent un état de santé égal à 1, ce qui indique qu'ils sont disponibles.

Il n'a pas été nécessaire de réinitialiser le Replica Set ni d'ajouter de nouveau le serveur 27018.

### 14. Vérification de la resynchronisation de l'ancien Primary

Après le redémarrage du serveur 27018, je me suis connectée à cette instance pour vérifier le contenu de la base `demo1`.

La commande `db.hello().secondary` retourne `true`, ce qui confirme que l'ancien Primary est devenu Secondary.

J'ai ensuite consulté la collection `personne`. Les quatre documents sont présents, y compris Nadia, qui a été insérée pendant l'arrêt du serveur.

La commande `countDocuments()` retourne 4.

Cette manipulation montre que MongoDB permet à un serveur de récupérer automatiquement les modifications effectuées pendant son absence et de se resynchroniser avec les autres membres du Replica Set.

### 15. Ajout d'un arbitre au Replica Set

J'ai démarré une quatrième instance MongoDB sur le port 27021 en utilisant le répertoire `arbitre1`.

Depuis le serveur Primary (port 27019), j'ai utilisé la commande `rs.addArb()` pour ajouter cette instance en tant qu'arbitre.

Lors de la première tentative, MongoDB a retourné une erreur `NewReplicaSetConfigurationIncompatible`. L'ajout de l'arbitre modifiait implicitement le niveau de confirmation des écritures par défaut.

Pour résoudre ce problème, j'ai utilisé la commande `setDefaultRWConcern` afin de définir explicitement le `writeConcern` à `majority`.

Après cette modification, l'ajout de l'arbitre a réussi.

La commande `rs.status()` montre que les quatre membres sont disponibles. Le serveur 27021 possède le rôle ARBITER.
![alt text](/TP2/captures/capture5.png)
La consultation de sa configuration permet de constater que :

- `arbiterOnly: true` : le serveur est un arbitre.
- `priority: 0` : il ne peut pas devenir Primary.
- `votes: 1` : il participe aux élections.

Contrairement aux autres membres, l'arbitre ne stocke pas de copie des données de la base. Son rôle est de participer aux élections.

Après son ajout, le Replica Set possède quatre membres votants et nécessite une majorité de trois votes. Dans cette configuration, l'ajout de l'arbitre n'augmente pas le nombre de pannes simultanées que le Replica Set peut supporter tout en conservant un Primary.

### Conclusion

Ce TP m'a permis de comprendre le fonctionnement de la réplication et de la tolérance aux pannes dans MongoDB.
