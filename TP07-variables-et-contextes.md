# Variables et contextes

Créer un nouveau workflow avec les variables suivantes :
* `GLOBAL_VAR` : accessible dans tout le workflow
* `JOB_VAR` : accessible dans un job
* `STEP_VAR` : accessible dans un step

faire une step qui affiche les valeurs des 3 variables

faire une step qui affiche les contextes `github` : 
- nom de la branch ou du tag
- le SHA1 du commit
- l'auteur du commit
- le trigger du workflow

faire une step qui affiche les contextes `runner` :
- le nom de l'OS
- l'architecture du runner

faire une step qui affiche les contextes `secrets` :
- les indentifiants de docker hub ( `DOCKERHUB_USERNAME` et `DOCKERHUB_TOKEN` )


### Proposition de solution
- [TP07.yml](./src/TP07/TP07.yml)