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

Pour la normalisation, et par rapport au loader A, des règles ont été ajoutées pour traiter ses chaînes encodées en HTML entities (universit&#x00E9; => université)

```js
.replace(/&#x([0-9A-F]+);|&#([0-9]+);/gi, (match, hex, dec) => \
        String.fromCharCode(hex ? parseInt(hex, 16) : parseInt(dec, 10)) \
    ) \
```

### Loader C

