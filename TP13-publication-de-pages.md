### Publier la documentation du projet

En parallèle au déploiement de sysinfo on va créer un job permettant de mettre à disposition la documentation du projet.

Voici les commandes à utiliser pour générer la documentation : 
```
pip install -r requirements.txt
mkdocs build
```

Il faut aussi au préalable paramétrer les "Pages" sur GitHub :
- Aller dans les settings du repo
- Onglet Pages
- Build and deployment / Source : selectionner "Github Actions"

### Proposition de solution
- [TP13.yml](./src/TP13/TP13.yml)
