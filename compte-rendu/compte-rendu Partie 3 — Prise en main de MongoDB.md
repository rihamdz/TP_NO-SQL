# TP1 — Partie 3 : Prise en main de MongoDB 2

## Introduction

Dans cette dernière partie, j’utilise MongoDB Compass pour interroger la collection `films` de la base `lesfilms`. Le but est de manipuler les filtres, les projections et les tableaux de documents.

## Importation

J’ai importé le fichier `films.json` avec MongoDB Database Tools depuis le terminal Windows :

```bash
mongoimport --db lesfilms --collection films --file "C:\Users\kaddo\Downloads\films.json" --jsonArray
```

L’option `--jsonArray` indique que le fichier contient un tableau JSON. Je sélectionne ensuite la base dans Compass avec `use lesfilms`.

## Requêtes

### Q1 — Vérifier l’importation

```javascript
db.films.countDocuments({})
```

Je compte les documents de la collection avec `countDocuments()`. Le résultat est 278, ce qui confirme l’importation.

### Q2 — Observer la structure d’un document

```javascript
db.films.findOne()
```

Avec `findOne()`, je récupère un seul film pour observer sa structure. Un film contient des champs simples, un objet `director` et des tableaux `actors` et `grades`. Chaque grade contient une note numérique et une lettre.

### Q3 — Afficher les films d’action

```javascript
db.films.find({genre: "Action"})
```

Je filtre sur le champ `genre`. Parmi les films affichés, je retrouve Kill Bill : Volume 1, Gladiator et Matrix. Le shell propose `it` pour afficher la suite.

### Q4 — Compter les films d’action

```javascript
db.films.countDocuments({genre: "Action"})
```

Je reprends le même filtre avec `countDocuments()`. J’obtiens 36 films d’action.

### Q5 — Films d’action produits en France

```javascript
db.films.find({genre: "Action", country: "FR"})
```

Je combine les conditions `genre` et `country` (ET implicite). Les trois titres visibles à la Q9 sont L’Homme de Rio, Nikita et Les tontons flingueurs.

### Q6 — Films d’action français en 1963

```javascript
db.films.find({genre: "Action", country: "FR", year: 1963})
```

J’ajoute la condition `year: 1963`. Le film correspondant est Les tontons flingueurs, identifié également dans les données sources. Le début du résultat copié est tronqué.

### Q7 — Afficher les films sans les grades

```javascript
db.films.find({genre: "Action", country: "FR"}, {grades: 0})
```

J’utilise le deuxième paramètre de `find()` pour exclure le champ `grades` avec la valeur 0. Les autres champs restent affichés.

### Q8 — Afficher les films sans identifiant

```javascript
db.films.find({genre: "Action", country: "FR"}, {_id: 0})
```

Avec `_id: 0`, je masque l’identifiant du film. Les identifiants imbriqués des réalisateurs ne sont pas supprimés.

### Q9 — Afficher les titres et les grades

```javascript
db.films.find({genre: "Action", country: "FR"}, {title: 1, grades: 1, _id: 0})
```

Je sélectionne `title` et `grades` avec la valeur 1 et je masque `_id`. J’obtiens les trois films français avec leurs notes.

### Q10 — Au moins une note supérieure à 10

```javascript
db.films.find({genre: "Action", country: "FR", "grades.note": {$gt: 10}}, {title: 1, grades: 1, _id: 0})
```

Avec `$gt: 10`, je sélectionne les films ayant au moins une note supérieure à 10. Les trois films sont retournés, même L’Homme de Rio qui possède une note de 4.

### Q11 — Toutes les notes supérieures à 10

```javascript
db.films.find({genre: "Action", country: "FR", "grades.0": {$exists: true}, "grades.note": {$not: {$lte: 10}}}, {title: 1, grades: 1, _id: 0})
```

Pour imposer que toutes les notes soient supérieures à 10, je vérifie que le tableau est non vide et qu’aucune note n’est inférieure ou égale à 10. D’après les notes affichées à la Q9, Nikita et Les tontons flingueurs devraient correspondre. Cette commande reste à exécuter. Je retiens 10 plutôt que 40, car l’énoncé mentionne les deux seuils mais demande principalement 10.

### Q12 — Afficher les différents genres

```javascript
db.films.distinct("genre")
```

J’utilise `distinct()` pour obtenir les genres sans doublons. Je trouve 22 valeurs, dont certaines existent en français et en anglais (Drama et Drame, par exemple).

### Q13 — Afficher les différents grades

```javascript
db.films.distinct("grades.grade")
```

J’applique `distinct()` au champ imbriqué `grades.grade`. J’obtiens les lettres A, B, C, D, E et F.

### Q14 — Films avec au moins un des trois artistes

```javascript
db.films.find({"actors._id": {$in: ["artist:4", "artist:18", "artist:11"]}})
db.films.countDocuments({"actors._id": {$exists: true}})
```

J’utilise `$in` pour rechercher les trois identifiants dans `actors._id`. Aucun document n’est affiché. La vérification avec `$exists` retourne 0 : aucun film ne contient ce champ dans les acteurs. Je ne peux donc pas identifier ces artistes à partir de leurs identifiants dans cette collection.

### Q15 — Films sans résumé

```javascript
db.films.find({summary: {$exists: false}})
```

Je recherche les documents où le champ `summary` est absent avec `$exists: false`. Aucun document n’est affiché. Cette requête ne teste pas les résumés vides ou nuls.

### Q16 — Films avec Leonardo DiCaprio en 1997

```javascript
db.films.find({actors: {$elemMatch: {first_name: "Leonardo", last_name: "DiCaprio"}}, year: 1997})
```

J’utilise `$elemMatch` pour que le prénom et le nom correspondent au même acteur, puis je filtre sur 1997. Le résultat correspond à Titanic (également visible à la Q17).

### Q17 — Films avec Leonardo DiCaprio ou sortis en 1997

```javascript
db.films.find({$or: [{actors: {$elemMatch: {first_name: "Leonardo", last_name: "DiCaprio"}}}, {year: 1997}]})
```

Avec `$or`, je sélectionne les films qui satisfont au moins une des deux conditions. Je retrouve notamment Jackie Brown et Titanic pour 1997, ainsi que The Revenant (2015) pour Leonardo DiCaprio.

## Conclusion

Cette partie m’a permis de comprendre la différence entre filtrer les documents et choisir les champs à afficher. J’ai également appris à interroger des tableaux de documents et à combiner plusieurs conditions. Il me reste à vérifier le résultat de la Q11 dans Compass.

