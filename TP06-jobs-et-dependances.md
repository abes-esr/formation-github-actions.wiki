# Jobs et Dependances

Compléter le workflow du [TP05](./src/TP05/TP05.yml)

* Ajouter un job permettant de vérifier au préalable la syntaxe du code source en C. si erreurs, pas de compilation :
`make lint`
* Ajouter un job permettant de tester que le script Python s'exécute correctement :
`python script/mysystem/mysystem.py`

Attention aux dépendances nécessaires (ifaddr, psutil)

### Proposition de solution
- [TP06.yml](./src/TP06/TP06.yml)
