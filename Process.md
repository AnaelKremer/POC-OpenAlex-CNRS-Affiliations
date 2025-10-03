# Itérations

On part d'un dump OpenAlex à partir de l'identifiant OpenAlex du CNRS pour l'année 2023.  

Le fichier étant particulièrement volumineux, et ne pouvant être chargé en une seule fois, on le découpe en plusieurs parties.  

Loader à appliquer pou chaque fichier :


version lowerCase
```js
append = pack
label = json-lines

# load some plugins to activate some statements
[use]
plugin = basics
plugin = analytics

[unpack]

[env]
path = excludedRors
value = fix([ \
  "https://ror.org/02feahw73", \
  "https://ror.org/03fd77x13", \
  "https://ror.org/050jcm728", \
  "https://ror.org/04kdfz702", \
  "https://ror.org/02cte4b68", \
  "https://ror.org/00z54nq84", \
  "https://ror.org/00rydyx93", \
  "https://ror.org/04b0z7q78", \
  "https://ror.org/04z22qz54", \
  "https://ror.org/01q76b368", \
  "https://ror.org/00s19x989" \
])

[replace]

path = idOpenAlex
value = get("id")

path = authorships
value = get("authorships") \
  .flatMap(author => \
    _(author.affiliations) \
      .map(aff => \
        _.chain(author.institutions) \
          .filter(inst => \
            _.includes(inst.lineage, "https://openalex.org/I1294671590") \
            && _.includes(aff.institution_ids, inst.id) \
          ) \
          .map(inst => ({ \
            raw: aff.raw_affiliation_string, \
            id: inst.id, \
            display_name: inst.display_name, \
            ror: inst.ror \
          })) \
          .value() \
      ) \
      .flatten() \
      .value() \
  ) \
  .uniqWith(_.isEqual) \
  .groupBy('raw') \
  .map(groupedInstitutions => \
    _.filter(groupedInstitutions, institution => \
      _.size(groupedInstitutions) === 1 \
        ? true \
        : !_.includes(env("excludedRors"), institution.ror) \
    ) \
  ) \
  .flatten() \
  .map(obj => obj.raw +"@@@"+ obj.id +"@@@"+ obj.display_name +"@@@"+ obj.ror)

[exploding]
id = idOpenAlex
value = authorships

[replace]
path = idOpenalex
value = get("id")

path = authorships
value = get("value")

[assign]
path = rawAffiliationStringsNormalized
value = get("authorships") \
    .split("@@@") \
    .nth(0) \
    .replace(/&#x([0-9A-F]+);|&#([0-9]+);/gi, (match, hex, dec) => \
        String.fromCharCode(hex ? parseInt(hex, 16) : parseInt(dec, 10)) \
    ) \
    .deburr() \
    .toLower() \
    .lowerCase()
    .replace(/[^a-z0-9 ]/g, ' ') \
    .replace(/\s+/g, ' ') \
    .trim()

# Ensures that each object contains an identification key (required by lodex)
[swing]
test = pick(['URI', 'uri']).pickBy(_.identity).isEmpty()
[swing/identify]

# Ignore objects with duplicate URI
[dedupe]
ignore = true

# Prevent keys form containing dot path notation (which is forbidden by nodejs mongoDB driver)
[OBJFlatten]
separator = fix('.')
reverse = true

# Uncomment to see each data sent to the database
#[debug]

[assign]
path = lodexStamp.importedDate
value = fix(new Date()).thru(d => d.toDateString())
path = lodexStamp.usedParser
value = env('parser')
path = lodexStamp.uploadedFilename
value = env('source')
path = uri
value = get('uri').trim()
```

Une fois tout assemblé on exporte le corpus final en selectionnant les 3 colonnes  `idOpenalex` `authorships` et `rawAffiliationStringsNormalized`

On importe ensuite ce même fichier avec ce loader


## 1er cas

115 932
165 448 affiliations
77 434 affil

1532 rnsr trouvés
"n/a" 16 497 

## 2eme cas normalization des chaines, exploding puis aggregate

apres exploding 169 162 

apres aggregate 66 021

n/a 14 599

1534 rnsr trouvés

## 3eme cas normalization des chaines avec lowercase en plus, exploding puis aggregate

apres exploding 169 162 

apres aggregate 65 781

n/a 16 326

1532

```js
append = pack
label = json-lines

# load some plugins to activate some statements
[use]
plugin = basics
plugin = analytics

[unpack]

[replace]
path = id
value = get("rawAffiliationStringsNormalized")

path = value
value = self()

[aggregate]
path = id

[replace]

path = rawAffiliationStringsNormalized
value = get("value").map("rawAffiliationStringsNormalized").first()

path = idOpenalex
value = get("value").map("idOpenalex")

path = authorships
value = get("value").map("authorships").uniq()

# Ensures that each object contains an identification key (required by lodex)
[swing]
test = pick(['URI', 'uri']).pickBy(_.identity).isEmpty()
[swing/identify]

# Ignore objects with duplicate URI
[dedupe]
ignore = true

# Prevent keys form containing dot path notation (which is forbidden by nodejs mongoDB driver)
[OBJFlatten]
separator = fix('.')
reverse = true

# Uncomment to see each data sent to the database
#[debug]

[assign]
path = lodexStamp.importedDate
value = fix(new Date()).thru(d => d.toDateString())
path = lodexStamp.usedParser
value = env('parser')
path = lodexStamp.uploadedFilename
value = env('source')
path = uri
value = get('uri').trim()
```



## 4eme cas : ajout de lowercase plus suppression des codes postaux

60 171

```js
append = pack
label = json-lines

# load some plugins to activate some statements
[use]
plugin = basics
plugin = analytics

[unpack]

[env]
path = excludedRors
value = fix([ \
  "https://ror.org/02feahw73", \
  "https://ror.org/03fd77x13", \
  "https://ror.org/050jcm728", \
  "https://ror.org/04kdfz702", \
  "https://ror.org/02cte4b68", \
  "https://ror.org/00z54nq84", \
  "https://ror.org/00rydyx93", \
  "https://ror.org/04b0z7q78", \
  "https://ror.org/04z22qz54", \
  "https://ror.org/01q76b368", \
  "https://ror.org/00s19x989" \
])

[replace]

path = idOpenAlex
value = get("id")

path = authorships
value = get("authorships") \
  .flatMap(author => \
    _(author.affiliations) \
      .map(aff => \
        _.chain(author.institutions) \
          .filter(inst => \
            _.includes(inst.lineage, "https://openalex.org/I1294671590") \
            && _.includes(aff.institution_ids, inst.id) \
          ) \
          .map(inst => ({ \
            raw: aff.raw_affiliation_string, \
            id: inst.id, \
            display_name: inst.display_name, \
            ror: inst.ror \
          })) \
          .value() \
      ) \
      .flatten() \
      .value() \
  ) \
  .uniqWith(_.isEqual) \
  .groupBy('raw') \
  .map(groupedInstitutions => \
    _.filter(groupedInstitutions, institution => \
      _.size(groupedInstitutions) === 1 \
        ? true \
        : !_.includes(env("excludedRors"), institution.ror) \
    ) \
  ) \
  .flatten() \
  .map(obj => obj.raw +"@@@"+ obj.id +"@@@"+ obj.display_name +"@@@"+ obj.ror)

[exploding]
id = idOpenAlex
value = authorships

[replace]
path = idOpenalex
value = get("id")

path = authorships
value = get("value")

[assign]
path = rawAffiliationStringsNormalized
value = get("authorships") \
    .split("@@@") \
    .nth(0) \
    .replace(/&#x([0-9A-F]+);|&#([0-9]+);/gi, (match, hex, dec) => \
        String.fromCharCode(hex ? parseInt(hex, 16) : parseInt(dec, 10)) \
    ) \
    .deburr() \
    .toLower() \
    .lowerCase() \
    .replace(/\b(?:f|cedex|cp|bp)\s*\d{5}\b/g, ' ') \
    .replace(/\b\d{5}\b/g, ' ') \
    .replace(/[^a-z0-9 ]/g, ' ') \
    .replace(/\s+/g, ' ') \
    .trim()

# Ensures that each object contains an identification key (required by lodex)
[swing]
test = pick(['URI', 'uri']).pickBy(_.identity).isEmpty()
[swing/identify]

# Ignore objects with duplicate URI
[dedupe]
ignore = true

# Prevent keys form containing dot path notation (which is forbidden by nodejs mongoDB driver)
[OBJFlatten]
separator = fix('.')
reverse = true

# Uncomment to see each data sent to the database
#[debug]

[assign]
path = uri
value = get('uri').trim()
```




sans lowercase avec nfkc


64 288
1 527 rnsr trouvés
14 585 n/a


```js
append = pack
label = json-lines

# load some plugins to activate some statements
[use]
plugin = basics
plugin = analytics

[unpack]

[env]
path = excludedRors
value = fix([ \
  "https://ror.org/02feahw73", \
  "https://ror.org/03fd77x13", \
  "https://ror.org/050jcm728", \
  "https://ror.org/04kdfz702", \
  "https://ror.org/02cte4b68", \
  "https://ror.org/00z54nq84", \
  "https://ror.org/00rydyx93", \
  "https://ror.org/04b0z7q78", \
  "https://ror.org/04z22qz54", \
  "https://ror.org/01q76b368", \
  "https://ror.org/00s19x989" \
])

[replace]

path = idOpenAlex
value = get("id")

path = authorships
value = get("authorships") \
  .flatMap(author => \
    _(author.affiliations) \
      .map(aff => \
        _.chain(author.institutions) \
          .filter(inst => \
            _.includes(inst.lineage, "https://openalex.org/I1294671590") \
            && _.includes(aff.institution_ids, inst.id) \
          ) \
          .map(inst => ({ \
            raw: aff.raw_affiliation_string, \
            id: inst.id, \
            display_name: inst.display_name, \
            ror: inst.ror \
          })) \
          .value() \
      ) \
      .flatten() \
      .value() \
  ) \
  .uniqWith(_.isEqual) \
  .groupBy('raw') \
  .map(groupedInstitutions => \
    _.filter(groupedInstitutions, institution => \
      _.size(groupedInstitutions) === 1 \
        ? true \
        : !_.includes(env("excludedRors"), institution.ror) \
    ) \
  ) \
  .flatten() \
  .map(obj => obj.raw +"@@@"+ obj.id +"@@@"+ obj.display_name +"@@@"+ obj.ror)

[exploding]
id = idOpenAlex
value = authorships

[replace]
path = idOpenalex
value = get("id")

path = authorships
value = get("value")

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
  .replace(/\b(?:f|cedex|cp|bp)\s*\d{5}\b/g, ' ') \
  .replace(/\b\d{5}\b/g, ' ') \
  .replace(/[^a-z0-9 ]/g, ' ') \
  .replace(/\s+/g, ' ') \
  .trim()
  
# Ensures that each object contains an identification key (required by lodex)
[swing]
test = pick(['URI', 'uri']).pickBy(_.identity).isEmpty()
[swing/identify]

# Ignore objects with duplicate URI
[dedupe]
ignore = true

# Prevent keys form containing dot path notation (which is forbidden by nodejs mongoDB driver)
[OBJFlatten]
separator = fix('.')
reverse = true

# Uncomment to see each data sent to the database
#[debug]

[assign]
path = uri
value = get('uri').trim()
```


agreg sur raw+id

```js
append = pack
label = json-lines

# load some plugins to activate some statements
[use]
plugin = basics
plugin = analytics

[unpack]

[replace]
path = id
value = fix(`${self.rawAffiliationStringsNormalized} || ${_.chain(self.authorships).split('@@@').nth(1).value()}`)

path = value
value = self()

[aggregate]
path = id

[replace]

path = rawAffiliationStringsNormalized
value = get("value").map("rawAffiliationStringsNormalized").first()

path = idOpenalex
value = get("value").map("idOpenalex")

path = authorships
value = get("value") \
  .map("authorships") \
  .map(s => \
    s \
      .normalize("NFKC") \
      .replace(/\s+/g, ' ') \
      .trim() \
  ) \
  .uniq()

# Ensures that each object contains an identification key (required by lodex)
[swing]
test = pick(['URI', 'uri']).pickBy(_.identity).isEmpty()
[swing/identify]

# Ignore objects with duplicate URI
[dedupe]
ignore = true

# Prevent keys form containing dot path notation (which is forbidden by nodejs mongoDB driver)
[OBJFlatten]
separator = fix('.')
reverse = true

# Uncomment to see each data sent to the database
#[debug]

[assign]
path = lodexStamp.importedDate
value = fix(new Date()).thru(d => d.toDateString())
path = lodexStamp.usedParser
value = env('parser')
path = lodexStamp.uploadedFilename
value = env('source')
path = uri
value = get('uri').trim()
```














### 

61 027
13 989 n/a
1 528 rnsr trouvés

```js
append = pack
label = json-lines

# load some plugins to activate some statements
[use]
plugin = basics
plugin = analytics

[unpack]

[env]
path = excludedRors
value = fix([ \
  "https://ror.org/02feahw73", \
  "https://ror.org/03fd77x13", \
  "https://ror.org/050jcm728", \
  "https://ror.org/04kdfz702", \
  "https://ror.org/02cte4b68", \
  "https://ror.org/00z54nq84", \
  "https://ror.org/00rydyx93", \
  "https://ror.org/04b0z7q78", \
  "https://ror.org/04z22qz54", \
  "https://ror.org/01q76b368", \
  "https://ror.org/00s19x989" \
])

[replace]

path = idOpenAlex
value = get("id")

path = authorships
value = get("authorships") \
  .flatMap(author => \
    _(author.affiliations) \
      .map(aff => \
        _.chain(author.institutions) \
          .filter(inst => \
            _.includes(inst.lineage, "https://openalex.org/I1294671590") \
            && _.includes(aff.institution_ids, inst.id) \
          ) \
          .map(inst => ({ \
            raw: aff.raw_affiliation_string, \
            id: inst.id, \
            display_name: inst.display_name, \
            ror: inst.ror \
          })) \
          .value() \
      ) \
      .flatten() \
      .value() \
  ) \
  .uniqWith(_.isEqual) \
  .groupBy('raw') \
  .map(groupedInstitutions => \
    _.filter(groupedInstitutions, institution => \
      _.size(groupedInstitutions) === 1 \
        ? true \
        : !_.includes(env("excludedRors"), institution.ror) \
    ) \
  ) \
  .flatten() \
  .map(obj => obj.raw +"@@@"+ obj.id +"@@@"+ obj.display_name +"@@@"+ obj.ror)

[exploding]
id = idOpenAlex
value = authorships

[replace]
path = idOpenalex
value = get("id")

path = authorships
value = get("value")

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
  
# Ensures that each object contains an identification key (required by lodex)
[swing]
test = pick(['URI', 'uri']).pickBy(_.identity).isEmpty()
[swing/identify]

# Ignore objects with duplicate URI
[dedupe]
ignore = true

# Prevent keys form containing dot path notation (which is forbidden by nodejs mongoDB driver)
[OBJFlatten]
separator = fix('.')
reverse = true

# Uncomment to see each data sent to the database
#[debug]

[assign]
path = uri
value = get('uri').trim()```

--- 

### Loader G

```js
append = pack
label = json-lines

# load some plugins to activate some statements
[use]
plugin = basics
plugin = analytics

[unpack]

[exploding]
id = idOpenAlex
value = authorships

[replace]
path = idOpenalex
value = get("id")

path = authorships
value = get("value")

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

  [replace]
path = id
value = get("rawAffiliationStringsNormalized")

path = value
value = self()

[aggregate]
path = id

[replace]

path = rawAffiliationStringsNormalized
value = get("value").map("rawAffiliationStringsNormalized").first()

path = idOpenalex
value = get("value").map("idOpenalex")

path = authorships
value = get("value").map("authorships").uniq()

[sort]
path = rawAffiliationStringsNormalized

[assign]
path = uri
value = fix("").uniqueId().padStart(6, "0")

# Ensures that each object contains an identification key (required by lodex)
[swing]
test = pick(['URI', 'uri']).pickBy(_.identity).isEmpty()
[swing/identify]

# Ignore objects with duplicate URI
[dedupe]
ignore = true

# Prevent keys form containing dot path notation (which is forbidden by nodejs mongoDB driver)
[OBJFlatten]
separator = fix('.')
reverse = true

# Uncomment to see each data sent to the database
#[debug]

[assign]
path = lodexStamp.importedDate
value = fix(new Date()).thru(d => d.toDateString())
path = lodexStamp.usedParser
value = env('parser')
path = lodexStamp.uploadedFilename
value = env('source')
path = uri
value = get('uri').trim()
```