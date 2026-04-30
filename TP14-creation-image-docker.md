# Créer et publier une image docker

* Ajouter le fichier [Dockerfile](./src/TP14/Dockerfile) au projet
* Reprendre le workflow CI du [TP10-CI](./src/TP10/TP10-CI.yml) et en supprimer les jobs de run (C-run)
* Ajouter un workflow de CD permettant de builder une image docker et la pousser dans la registry Github. On se basera sur les tags

### Proposition de solution
- [TP14-CD.yml](./src/TP14/TP14-CD.yml)
