# Tests et intégration continue

Mise à jour du 24 novembre 2026 — [PR #6](https://github.com/ritoon/sdk-papers/pull/6).

## Couverture mesurée

La couverture passe de **91,2 % à 99,02 %** : **101 instructions sur 102**, affichées `99.0%` par Go. Cette mesure porte sur les instructions du SDK, pas sur la proportion de l’API Pappers implémentée ; voir la [couverture fonctionnelle du contrat](Conformite-Pappers-2.20.0).

Les tests couvrent notamment :

- la propagation des erreurs HTTP depuis `Company` et `Suggestions` ;
- le rejet d’un établissement absent ou d’un SIRET incohérent ;
- la normalisation des délais réseau et l’annulation pendant la lecture ;
- les erreurs de lecture, la fermeture du corps et la non-divulgation du jeton dans les erreurs ;
- les types JSON incorrects, les indicateurs de cessation et les limites de validation des recherches.

La seule instruction non exécutée correspond à l’échec de construction d’une requête avec une URL invalide. Les méthodes publiques emploient des chemins fixes et encodent les paramètres, ce qui ne permet pas de provoquer ce cas via l’interface publique.

Les transports sont simulés et les réponses synthétiques : les tests ne consomment aucun crédit Pappers et ne prouvent pas la compatibilité avec un compte réel. La couverture des instructions ne mesure pas toutes les combinaisons de branches.

## Contrôles CI

À chaque pull request et à chaque push sur `main`, le [workflow CI](https://github.com/ritoon/sdk-papers/blob/main/.github/workflows/ci.yml) exécute :

| Contrôle | Politique |
|---|---|
| Versions Go | `1.24.x` et version `stable` |
| Formatage | `gofmt`, aucun fichier non formaté accepté |
| Analyse statique | `go vet ./...` |
| Tests | `-race -count=1`, couverture atomique de tous les paquets |
| Couverture minimale | Échec sous **99 %**, comparaison des compteurs sans arrondi préalable |
| Rapport | Profil `coverage.out` joint aux artefacts de chaque version Go |
| Secrets | Gitleaks 8.24.3, historique Git accessible, sortie expurgée |

Le seuil est contrôlé par [scripts/check-coverage.sh](https://github.com/ritoon/sdk-papers/blob/main/scripts/check-coverage.sh). Un profil vide ou invalide échoue également. Les profils de contrôle au-dessus, au seuil, sous le seuil, vide et invalide ont été vérifiés localement.

Un contrôle en échec fait échouer la CI ; l’interdiction de fusion dépend en complément des règles de protection de branche configurées dans GitHub.

## Reproduire les vérifications

Depuis la racine du dépôt :

```sh
gofmt -l .
go vet ./...
go test -race -count=1 -covermode=atomic -coverpkg=./... -coverprofile=/tmp/sdk-papers-coverage.out ./...
sh scripts/check-coverage.sh /tmp/sdk-papers-coverage.out
go tool cover -func=/tmp/sdk-papers-coverage.out
# Vue détaillée facultative dans le navigateur :
go tool cover -html=/tmp/sdk-papers-coverage.out
```

Les tests avec `-race`, `go vet`, le formatage et le seuil de couverture ont été validés localement après intégration des changements présents sur `main`.

## Validation publiée

La [PR #6](https://github.com/ritoon/sdk-papers/pull/6) a été fusionnée dans `main` au commit [`08b459d`](https://github.com/ritoon/sdk-papers/commit/08b459d633bee0dccdf6735009cad37540138179). Les trois contrôles de la [CI de la PR](https://github.com/ritoon/sdk-papers/actions/runs/45398357656) ont réussi : Go 1.24.x, Go stable et Gitleaks.
