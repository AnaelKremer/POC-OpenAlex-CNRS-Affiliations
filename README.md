# POC-OpenAlex-CNRS-Affiliations
This project is a proof of concept (POC) aimed at verifying and correcting CNRS affiliations in the OpenAlex database.  

## Évaluation comparative des loaders

Dans le cadre de ce proof of concept (POC), plusieurs loaders ont été testés afin d’évaluer leur efficacité pour nettoyer, normaliser et enrichir les affiliations issues d’OpenAlex avec des identifiants **RNSR**.  
L’objectif est de mesurer :  
- le nombre d’**affiliations totales** (avant traitement),  
- le nombre d’**affiliations uniques** (après normalisation/dédoublonnage),  
- le nombre de **RNSR différents** détectés,  
- le nombre d’**affiliations avec RNSR**,  
- le nombre d’**affiliations sans RNSR**.  

### Résultats

| Loader | Affiliations totales | Affiliations uniques | RNSR différents | Affiliations avec RNSR | Sans RNSR |
|--------|----------------------|----------------------|-----------------|------------------------|-----------|
| A      | 165 448              | 77 434               | 1 532           | 60 937                 | 16 497    |
| B      | 169 162              | 66 021               | 1 534           | 51 422                 | 14 599    |
| C      | 169 162              | 65 781               | 1 532           | 49 455                 | 16 326    |
| D      | 169 162              | 60 171               | 1 535           | 44 710                 | 15 461    |
| E      | 169 162              | 64 288               | 1 527           | 49 703                 | 14 585    |
| F      | 169 162              | 61 027               | 1 528           | 47 038                 | 13 989    |
