# POC-OpenAlex-CNRS-Affiliations

Ce projet est un POC (proof of concept) destiné à vérifier et corriger les affiliations d'OpenAlex qui sont liées au CNRS.  

- La 1ère étape est d'extraire uniquement les affiliations relatives au CNRS.
- La 2ème étape consiste à nettoyer et harmoniser les affiliations afin d'en réduire le nombre, puis de détecter les unités CNRS à l'aide d'un web service.
- La 3ème étape compare les affiliations avec les résultats du web service afin d'établir un **score de fiabilité**. L'objectif étant de réduire la part de vérifications manuelles à effectuer.
- La 4ème et dernière étape est de proposer une manière de valider ou corriger les identifications d'OpenAlex le plus simplement possible.

Le tout étant réalisé à partir du seul outil Lodex.


## Évaluation comparative des loaders (2ème étape)

Dans le cadre de ce proof of concept (POC), plusieurs loaders ont été testés afin d’évaluer leur efficacité pour nettoyer, normaliser et enrichir les affiliations issues d’OpenAlex avec des identifiants **RNSR**.  
L’objectif est de mesurer :  
- le nombre d’**affiliations totales** (avant traitement),  
- le nombre d’**affiliations uniques** (après normalisation/dédoublonnage),  
- le nombre de **RNSR différents** détectés,  
- le nombre d’**affiliations avec RNSR**,  
- le nombre d’**affiliations sans RNSR**.  

Le corpus étudié correspond à l’ensemble des publications recensées par OpenAlex en 2023 comportant au moins une affiliation identifiée comme CNRS, soit **115 932** publications.

## Résultats

| Loader | Affiliations totales | Affiliations uniques | RNSR différents | Affiliations avec RNSR | Sans RNSR |
|--------|----------------------|----------------------|-----------------|------------------------|-----------|
| A      | 165 448              | 77 434               | 1 532           | 60 937                 | 16 497    |
| B      | 169 162              | 66 021               | 1 534           | 51 422                 | 14 599    |
| C      | 169 162              | 65 781               | 1 532           | 49 455                 | 16 326    |
| D      | 169 162              | 60 171               | 1 535           | 44 710                 | 15 461    |
| E      | 169 162              | 64 288               | 1 527           | 49 703                 | 14 585    |
| F      | 169 162              | 61 027               | 1 528           | 47 038                 | 13 989    |
| G      | 169 162              | 57 219               | 1 518           | 43 776                 | 13 443    |
| H      | 169 162              | 50 924               | 1 511           | 38 155                 | 12 769    |


### Loader A

Le 1er essai souffre d'un premier problème. Pour ne pas avoir à traiter des affiliations plusieurs fois inutilement une méthode avait été choisie.  

Une affiliation peut renvoyer plusieurs institutions, par exemple dans *GANIL, IN2P3, CNRS* Openalex va identifier le laboratoire, l'institut et le CNRS; créant 3 objets institutions distincts.  
Puisque seul le laboratoire nous intéresse, les objets ont été filtrés par ceux qui ont le plus de "parents". Le Ganil a son institut et le CNRS, l'institut n'a que le CNRS comme parent et le CNRS n'en n'a pas.  

La méthode était donc de conserver l'institution avec le champ lineage le plus rempli (utilisation de `maxBy`).

La limite de cette méthode est que lorsqu'une affiliation renvoit **plusieurs laboratoires**, là aussi seul celui qui a le plus de parents était conservé. Ce qui explique que c'est le seul test avec le moins d'affiliations totales.  

Pour ce qui concerne le nombre d'affiliations uniques, la normalisation avait été peu étudiée. A ce stade il s'agissait surtout de pouvoir attribuer des scores et de proposer une méhode de traitement.

### Loader B

Ce loader prend en compte le 1er problème évoqué, afin de ne pas perdre de laboratoires on filtre désormais les objets institutions de façon plus précise.  

Si une affiliation a permis de déduire plusieurs institutions dans une même notice **et si** des institutions sont le CNRS et/ou l'un de ses dix instituts, on supprime ces dernières.  

```js
.groupBy('raw') \
  .map(groupedInstitutions => \
    _.filter(groupedInstitutions, institution => \
      _.size(groupedInstitutions) === 1 \
        ? true \
        : !_.includes(env("excludedRors"), institution.ror) \
    ) \
  )
```

Pour la normalisation, et par rapport au loader A, des règles ont été ajoutées pour traiter les chaînes encodées en HTML entities (`universit&#x00E9; => université`)

```js
.replace(/&#x([0-9A-F]+);|&#([0-9]+);/gi, (match, hex, dec) => \
        String.fromCharCode(hex ? parseInt(hex, 16) : parseInt(dec, 10)) \
    ) \
```

### Loader C

Troisième test avec l'ajout de la fonction `lowercase` dans le but d'uniformiser les formes d'écritures des codes laboratoires.  

Ils apparaissent avec et sans espaces (UAR076 et UAR 076), `lowercase` permet de toujours séparer les lettres des nombres par un espace.  

Cependant d'autres chaînes ont été modifiées comme *IN2P3* en *I N 2 P 3* ce qui impacte fortement les résultats du web service qui détecte les rnsr.  

Ce test n'est donc pas concluant.

### Loader D 

En parallèle avait été testé l'utilisation de `lowercase` mais aussi la suppression des codes postaux, des termes comme *cedex* ou *cp* ainsi que les suites de 5 chiffres.  
Le web service reconnaît des noms de structures, dès lors que l'on introduit des adresses, villes, pays cela devient plus compliqué de détecter une structure dans une longue chaîne. On a donc tenté de réduire ces chaînes.

```js
.lowerCase() \
.replace(/\b(?:f|cedex|cp|bp)\s*\d{5}\b/g, ' ') \
.replace(/\b\d{5}\b/g, ' ') \
```

La suppression des codes postaux a permis d'harmoniser de nombreuses affiliations, on passe à 60 171 ! Mais il reste le problème causé par l'usage de `lowerCase`. Et la combinaison de ces 3 fonctions a entraînné des harmonisations "abusives".

### Loader E 

On retire donc `lowercase` de l'équation et on met à la place une fonction qui permet de normaliser des chaînes semblables à l'oeil humain mais différentes pour la machine.

```js
.thru(str => str.normalize("NFKC")) 
```

Cette fonction permet d'harmoniser différents types d'encodages, auparavant des espaces ou accents pouvaient ne pas être reconnus comme semblables, ce n'est désormais plus le cas.

### Loader F

La dernière itération reprend donc l'ensemble des fonctions concluantes avec quelques ajouts dûs à des observations.  

Il restait des termes parasites à l'harmonisation mais aussi à la détection comme *France* ou *boite postale*. Aussi on supprime ceux-ci (France est retiré uniquement quand c'est le dernier mot de la chaîne par précaution)

```js
[assign]
path = rawAffiliationStringsNormalized
value = get("authorships") \
  .split("@@@") \
  .nth(0) \
  .replace(/&#x([0-9A-F]+);|&#([0-9]+);/gi, (match, hex, dec) => \
    String.fromCharCode(hex ? parseInt(hex, 16) : parseInt(dec, 10)) \
  ) \
  .thru(str => str.normalize("NFKC")) \
  .deburr() \
  .toLower() \
  .replace(/[^a-z0-9 ]/g, ' ') \
  .replace(/\b(?:f|cedex|cp|bp|case postale|boite postale|boite courrier)(?:\s*\d{1,5})?\b/gi, ' ') \
  .replace(/\b\d{5}\b/g, ' ') \
  .replace(/\bfrance\s*$/g, ' ') \
  .replace(/\s+/g, ' ') \
  .trim()
```

---

### Loader G

```js
[assign]
path = rawAffiliationStringsNormalized
value = get("authorships") \
  .split("@@@") \
  .nth(0) \
  .replace(/&#x([0-9A-F]+);|&#([0-9]+);/gi, (match, hex, dec) => \
    String.fromCharCode(hex ? parseInt(hex, 16) : parseInt(dec, 10)) \
  ) \
  .thru(str => str.normalize("NFKC")) \
  .deburr() \
  .toLower() \
  .replace(/^\d+/, "") \
  .replace(/[^a-z0-9 ]/g, ' ') \
  .replace(/\b(?:f|cedex|cp|cs|bp|case postale|boite postale|boite courrier)(?:\s*\d{1,5})?\b/gi, ' ') \
  .replace(/\b\d{5}\b/g, ' ') \
  .replace(/\bfrance\s*$/g, ' ') \
  .replace(/universite|university/gi, "univ") \
  .replace(/boulevard/gi, "bd") \
  .replace(/avenue/gi, "av") \
  .replace(/batiments?/gi, "bat") \
  .thru(str => _.replace(str, /umr\s*(\d+)/i, "umr$1")) \
  .replace(/\s+/g, ' ') \
  .replace(/\b(\w+)\s+\1\b/gi, "$1") \
  .trim()
```

-  `.replace(/^\d+/, "")` => enlèves les chiffres en début de chaîne. De nombresues chaînes conservent sans doute l'ordre des affiliations et apparaissent comme *"1cnrs"* ou *"2laboratoire"*...
- Ajout de *"cs"* dans la regex qui supprimme les codes postaux
- Remplacement des termes *"universite"*, *"university"*, *"boulevard"*, *"avenue"*, *"batiment(s)"* par leurs abréviations.
- `.thru(str => _.replace(str, /umr\s*(\d+)/i, "umr$1"))` => unformise les types d'écriture des UMR. Désormais il n'y a plus d'espaces, là où c'était le cas, entre *"UMR"* et les chiffres.
- `.replace(/\b(\w+)\s+\1\b/gi, "$1")` La supression des codes postaux a engendré des répétitions sur les villes. Par ex *"univ paris cd 75000 paris"* est devenu *"univ paris paris"*. Cette regex enlève donc la 2ème occurence d'un terme lorsque celui-ci se repète consécutivement deux fois ou plus.

### Loader H

A ce stade, il reste encore de nombreuses chaînes dont la composition est identique, mais pas l'ordre.  

Par exemple :  
- cnrs inria irisa univ rennes
- cnrs irisa inria univ rennes
- cnrs irisa univ rennes inria
- cnrs univ rennes irisa inria
- inria cnrs irisa univ rennes
- ...

Afin de regrouper ces affiliations on va réaliser plusieurs opérations :

```js
value = get("rawAffiliationStringsNormalized") \
    .words() \
    .sort() \
    .join("") \
    .concat( \
        _.last( \
            _.split(self.authorships,"@@@"))) \
    .join("")
```

Tout d'abord, on découpe les chaînes en mots :  

```json
[
  ["cnrs", "inria", "irisa", "univ", "rennes"],
  ["cnrs", "irisa", "inria", "univ", "rennes"],
  ["cnrs", "irisa", "univ", "rennes", "inria"],
  ["cnrs", "univ", "rennes", "irisa", "inria"],
  ["inria", "cnrs", "irisa", "univ", "rennes"]
]
```

On trie ensuite les tableaux par ordre alphabétique :  

```json
[
  ["cnrs", "inria", "irisa", "rennes", "univ"],
  ["cnrs", "inria", "irisa", "rennes", "univ"],
  ["cnrs", "inria", "irisa", "rennes", "univ"],
  ["cnrs", "inria", "irisa", "rennes", "univ"],
  ["cnrs", "inria", "irisa", "rennes", "univ"]
]
```

On recrée les chaînes en y adjoignant le ROR (pour être sûr de ne pas trop homogénéiser les données OpenAlex) :

```json
[
  "cnrsinriairisarennesunivhttps://ror.org/00myn0z94",
  "cnrsinriairisarennesunivhttps://ror.org/00myn0z94",
  "cnrsinriairisarennesunivhttps://ror.org/00myn0z94",
  "cnrsinriairisarennesunivhttps://ror.org/00myn0z94",
  "cnrsinriairisarennesunivhttps://ror.org/00myn0z94"
]
```

Enfin on pratique une nouvelle agrégation à partir des ces chaînes.

### Réorganisation des données normalisées

Afin de faciliter le traitement des affiliations il convient de réorganiser le jeu de données. Celui-ci se présente sous cette forme simplifiée :  

| idOpenAlex | rawAffiliationStringsNormalized   |
|------------|-----------------------------------|
| Notice 1   | laboratoire A ; laboratoire B     |
| Notice 2   | laboratoire B ; laboratoire C     |

On utilise l'instruction `[exploding]` pour démultiplier ou éclater les valeurs issues des tableaux en autant de lignes.  

:point_down:  

| rawAffiliationStringsNormalized | idOpenAlex |
|---------------------------------|------------|
| laboratoire A                   | Notice 1   |
| laboratoire B                   | Notice 1   |
| laboratoire B                   | Notice 2   |
| laboratoire C                   | Notice 2   |  

  

On applique ensuite l'instruction `[aggregate]` qui va fusionner les lignes pour obtenir ce résultat :  

| rawAffiliationStringsNormalized | idOpenAlex        |
|---------------------------------|-------------------|
| laboratoire A                   | Notice 1          |
| laboratoire B                   | Notice 1, Notice 2|
| laboratoire C                   | Notice 2          |

Chaque ligne du dataset correspond désormais à une affiliation normalisée et, pour chaque affiliation, sont renseignées toutes les notices dans laquelle elle apparaît.




>
```js
[sort]
path = rawAffiliationStringsNormalized

[assign]
path = uri
value = fix("").uniqueId().padStart(6, "0")
```