# Conditions d'exécution


### Ajouter un job déploiement
A partir le workflow du [TP08](./src/TP08/TP08.yml),
il faudra à mettre à disposition le binaire sysinfo dans une release Github.
On utilisera l'action **softprops/action-gh-release@v2**.
Il s'agira d'une release officielle qui ne devra pas être flaggée draft.

La mise en place de la release nécessite de fixer des permissions pour modifier les éléments de l'interface Github dans le job concerné : 

```
...
jobs:
  monjob:
    permissions:
      contents: write
      packages: write
...
```

#### Appliquer les conditions suivantes :

- le déploiement est réalisé automatiquement et uniquement sur les tags de version
- les job de vérification de syntaxe et de test d'exécution sont réalisés uniquement suite à des push de commits dans les branches de travail 

A NOTER : WORKFLOW ADOPTÉ :
- les branches de travail respectent la convention de nommage suivante : feature/\<nom de la fonctionnalité\>
- les tags de version suivent la convention de nommage suivante : v\<major\>.\<minor\>.\<patch\>


### Proposition de solution
- [TP09.yml](./src/TP09/TP09.yml)

