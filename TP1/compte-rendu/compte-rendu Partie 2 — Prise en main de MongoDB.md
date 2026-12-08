# TP1 — Partie 2 : Prise en main de MongoDB

## 1. Introduction

Dans cette deuxième partie du TP, je découvre MongoDB, une base de données NoSQL orientée documents.

Contrairement à Redis, qui repose sur un modèle clé-valeur, MongoDB organise les données sous forme de documents regroupés dans des collections. Les documents sont stockés au format BSON et peuvent contenir des tableaux ainsi que des objets imbriqués.

L'objectif de cette partie est de découvrir le fonctionnement de MongoDB à travers des opérations de filtrage, de projection, d'agrégation, de modification et d'indexation des données.

2. Installation et configuration de l'environnement

Pour réaliser cette partie du TP, j'utilise MongoDB Server, MongoDB Compass et les MongoDB Database Tools sous Windows.

MongoDB Compass me permet de visualiser les bases de données et d'exécuter des requêtes grâce au shell intégré. La connexion au serveur local se fait sur le port 27017.
## 3. Importation de la base de données sample_mflix

Pour cette partie du TP, j'utilise le jeu de données `sample_mflix` fourni par MongoDB.

J'ai récupéré le fichier `sampledata.archive`, qui contient une sauvegarde des données au format BSON. Contrairement à un fichier JSON, cette archive nécessite l'utilisation de `mongorestore` plutôt que `mongoimport`.

J'ai exécuté la commande suivante depuis le terminal Windows :

```cmd
mongorestore --archive="C:\Users\kaddo\Downloads\sampledata.archive" --port=27017 --nsInclude="sample_mflix.*"
```

Le paramètre `--archive` permet d'indiquer le fichier à restaurer, tandis que `--nsInclude` permet de sélectionner uniquement les collections de la base `sample_mflix`.

![alt text](/TP1/captures/capture12.png.png)
La restauration s'est déroulée avec succès.

## 4. Découverte de la base de données

Après la restauration, j'ai utilisé le shell intégré à MongoDB Compass pour vérifier les données importées.

```javascript
show dbs
use sample_mflix
db
show collections
db.movies.countDocuments({})
db.movies.findOne()
```

La base `sample_mflix` contient six collections : `comments`, `embedded_movies`, `movies`, `sessions`, `theaters` et `users`.

La commande `countDocuments({})` m'a permis de vérifier que la collection `movies` contient 21 349 documents.

J'ai ensuite utilisé `findOne()` pour observer la structure d'un document. Le résultat correspond au film *The Great Train Robbery*, sorti en 1903.

J'ai constaté qu'un document MongoDB peut contenir différents types de données :

- Des chaînes de caractères, comme `title`.
- Des valeurs numériques, comme `year`.
- Des tableaux, comme `genres` et `cast`.
- Des documents imbriqués, comme `imdb` et `awards`.
- Des dates, comme `released`.
- Un identifiant unique `_id` de type ObjectId.

 ![alt text](/TP1/captures/capture13.png)

Cette structure permet de regrouper plusieurs informations liées à un film dans un même document.

## Partie 1 – Filtrer et projeter les données

### 1. Afficher cinq films sortis depuis 2015

```javascript
db.movies.find({year: {$gte: 2015}}).limit(5)
```

J'utilise `$gte` pour sélectionner les films sortis à partir de 2015 et `limit(5)` pour limiter le résultat à cinq documents.

J'obtiens notamment Jurassic World, Ex Machina et Ant-Man.

### 2. Trouver les films de genre Comedy

```javascript
db.movies.find({genres: "Comedy"})
```

Cette requête sélectionne les films dont le tableau `genres` contient la valeur `Comedy`, même s'ils appartiennent également à d'autres genres.

### 3. Afficher les films sortis entre 2000 et 2005

```javascript
db.movies.find(
    {year: {$gte: 2000, $lte: 2005}},
    {title: 1, year: 1}
).pretty()
```

J'utilise deux conditions pour définir l'intervalle et une projection pour afficher le titre et l'année. Le champ `_id` reste affiché par défaut.

### 4. Afficher les films de genres Drama et Romance

```javascript
db.movies.find(
    {genres: {$all: ["Drama", "Romance"]}},
    {title: 1, genres: 1}
)
```

L'opérateur `$all` vérifie que les deux genres sont présents dans le tableau.

### 5. Afficher les films sans champ rated

```javascript
db.movies.find(
    {rated: {$exists: false}},
    {title: 1}
)
```

L'opérateur `$exists: false` permet de rechercher les documents dans lesquels le champ `rated` est absent.

## Partie 2 – Agrégation

### 6. Afficher le nombre de films par année

```javascript
db.movies.aggregate([
    {$group: {_id: "$year", total: {$sum: 1}}},
    {$sort: {_id: 1}}
])
```

Je regroupe les films par année avec `$group`, puis je compte les documents de chaque groupe avec `$sum`. Le résultat est trié par année croissante.

### 7. Afficher la moyenne des notes IMDb par genre

```javascript
db.movies.aggregate([
    {$unwind: "$genres"},
    {$group: {_id: "$genres", moyenne: {$avg: "$imdb.rating"}}},
    {$sort: {moyenne: -1}}
])
```

J'utilise `$unwind` pour séparer les genres de chaque film, puis `$avg` pour calculer la moyenne des notes numériques par genre.

### 8. Afficher le nombre de films par pays

```javascript
db.movies.aggregate([
    {$unwind: "$countries"},
    {$group: {_id: "$countries", total: {$sum: 1}}},
    {$sort: {total: -1}}
])
```

Je sépare les pays, puis je compte les films associés à chaque pays. Le résultat est trié par ordre décroissant.

### 9. Afficher les cinq premiers réalisateurs

```javascript
db.movies.aggregate([
    {$unwind: "$directors"},
    {$group: {_id: "$directors", total: {$sum: 1}}},
    {$sort: {total: -1}},
    {$limit: 5}
])
```

Cette agrégation permet d'obtenir les cinq réalisateurs ayant le plus de films dans la collection.

### 10. Afficher les films triés par note IMDb

```javascript
db.movies.aggregate([
    {$sort: {"imdb.rating": -1}},
    {$project: {title: 1, "imdb.rating": 1}}
])
```

Je trie les films selon leur champ `imdb.rating` et je conserve uniquement le titre, la note et l'identifiant.

## Partie 3 – Mises à jour

### 11. Ajouter un champ etat

```javascript
db.movies.updateOne(
    {title: "Jaws"},
    {$set: {etat: "culte"}}
)
```

L'opérateur `$set` permet d'ajouter le champ `etat` ou de modifier sa valeur s'il existe déjà.

### 12. Incrémenter les votes IMDb de 100

```javascript
db.movies.updateOne(
    {title: "Inception"},
    {$inc: {"imdb.votes": 100}}
)
```

L'opérateur `$inc` augmente de 100 le nombre de votes IMDb du document sélectionné.

### 13. Supprimer le champ poster

```javascript
db.movies.updateMany(
    {},
    {$unset: {poster: ""}}
)
```

J'utilise `updateMany` et `$unset` pour supprimer le champ `poster` de tous les documents sans supprimer les films.

### 14. Modifier le réalisateur

```javascript
db.movies.updateOne(
    {title: "Titanic"},
    {$set: {directors: ["James Cameron"]}}
)
```

Cette commande remplace le tableau des réalisateurs du document sélectionné.

## Partie 4 – Requêtes complexes

### 15. Afficher les films les mieux notés par décennie

```javascript
db.movies.aggregate([
    {$match: {"imdb.rating": {$exists: true}}},
    {$project: {
        title: 1,
        decade: {$subtract: ["$year", {$mod: ["$year", 10]}]},
        "imdb.rating": 1
    }},
    {$group: {
        _id: "$decade",
        maxRating: {$max: "$imdb.rating"}
    }},
    {$sort: {_id: 1}}
])
```

Je calcule la décennie de chaque film avec `$mod` et `$subtract`, puis je regroupe les documents pour obtenir la valeur maximale du champ `imdb.rating`.

La requête proposée dans le sujet affiche les valeurs maximales par décennie, mais pas les titres des films correspondants. Elle ne filtre pas non plus les notes non numériques.

### 16. Afficher les films dont le titre commence par Star

```javascript
db.movies.find(
    {title: /^Star/},
    {title: 1}
)
```

J'utilise une expression régulière. Le symbole `^` indique le début de la chaîne de caractères.

### 17. Afficher les films avec plus de deux genres

```javascript
db.movies.find(
    {$where: "this.genres.length > 2"},
    {title: 1, genres: 1}
)
```

L'opérateur `$where` permet d'utiliser une expression JavaScript pour vérifier la taille du tableau `genres`.

### 18. Afficher les films de Christopher Nolan

```javascript
db.movies.find(
    {directors: "Christopher Nolan"},
    {title: 1, year: 1, "imdb.rating": 1}
)
```

Je sélectionne les documents dont le tableau `directors` contient Christopher Nolan et j'affiche les informations demandées.

## Partie 5 – Indexation

### 19. Créer un index sur year

```javascript
db.movies.createIndex({year: 1})
```

Cette commande crée un index ascendant sur le champ `year` afin d'optimiser les recherches utilisant ce champ.

### 20. Vérifier les index existants

```javascript
db.movies.getIndexes()
```

Cette commande permet de consulter les index présents dans la collection.

### 21. Comparer les requêtes avec et sans index

Avec index :

```javascript
db.movies.find({year: 1995}).explain("executionStats")
```

Sans index :

```javascript
db.movies.find({year: 1995})
    .hint({$natural: 1})
    .explain("executionStats")
```

J'utilise `explain("executionStats")` pour analyser les performances des requêtes. Le paramètre `hint` permet de forcer un parcours de la collection sans utiliser d'index.

Je compare principalement `totalDocsExamined` et `executionTimeMillis`.

### 22. Supprimer l'index sur year

```javascript
db.movies.dropIndex({year: 1})
```

Cette commande supprime l'index créé précédemment sans supprimer les documents.

### 23. Créer un index composé

```javascript
db.movies.createIndex({year: 1, "imdb.rating": -1})
```

Je crée un index composé sur l'année en ordre croissant et la note IMDb en ordre décroissant.

Cet index peut optimiser certaines requêtes combinant ces deux champs.