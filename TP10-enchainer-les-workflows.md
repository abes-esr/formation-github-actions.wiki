# Enchainer les workflows


Reprendre le workflow du [TP09](./src/TP09/TP09.yml) et le splitter en deux workflows :
- un qui fera uniquement la CI (lint, compilation et run)
- un second qui s'appuira sur le résultat de 1er pour faire le déploiement

On conserve les conditions d'excécution du workflow du TP09.

### Proposition de solution
- [TP10-CI.yml](./src/TP10/TP10-CI.yml)
- [TP10-CD.yml](./src/TP10/TP10-CD.yml)