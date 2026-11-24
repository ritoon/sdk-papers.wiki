# Rechercher une entreprise et vérifier son statut

Référence : [Pappers API 2.20.0](https://www.pappers.fr/api/documentation), consultée le 24 novembre 2026. Exemples pour le [SDK audité](https://github.com/ritoon/sdk-papers/tree/8d589245d0efb318675eadc03720c630d39c1eb3). Aucun appel réel consommant des crédits n'a été exécuté. Les SIREN d'exemple ne préjugent pas du statut actuel des entreprises.

## 1. Rechercher une entreprise avec le SDK Go

`Suggestions` permet une autocomplétion par nom ou début de SIREN/SIRET. Elle ne remplace pas une recherche exhaustive ou multicritère. Une même entreprise peut apparaître dans plusieurs listes : dédupliquer par SIREN pour une sélection d'entreprises, puis faire choisir l'entreprise à l'utilisateur.

```go
package main

import (
    "context"
    "fmt"
    "log"
    "os"

    papers "github.com/ritoon/sdk-papers"
)

func main() {
    client := papers.New(os.Getenv("PAPPERS_API_TOKEN"))
    result, err := client.Suggestions(context.Background(), "googl", 10)
    if err != nil { log.Fatal(err) }
    seen := make(map[string]bool)
    for _, list := range [][]papers.Company{result.Names, result.SIRENs, result.SIRETs} {
        for _, company := range list {
            if seen[company.SIREN] { continue }
            seen[company.SIREN] = true
            name := "Nom indisponible"
            if company.Name != nil { name = *company.Name }
            fmt.Println(company.SIREN, name)
        }
    }
}
```

Source : [Suggestions / Autocomplete](https://www.pappers.fr/api/documentation#operation/suggestions). Le SDK impose une clé, une recherche de 2 à 200 caractères et une longueur de 1 à 100.

Pour la recherche multicritère, `/recherche` n'est pas encore implémenté dans le SDK. Exemple HTTP direct (nécessite `curl` et `jq`, clé dans l'environnement ; ne pas activer la trace shell) :

```sh
curl --fail-with-body --silent --show-error --max-time 25 --get \
  'https://api.pappers.fr/v2/recherche' \
  --header "api-key: ${PAPPERS_API_TOKEN:?variable requise}" \
  --data-urlencode 'q=google' \
  --data-urlencode 'page=1' \
  --data-urlencode 'par_page=10' | jq .
```

Consulter les filtres et la pagination dans [Recherche](https://www.pappers.fr/api/documentation#operation/recherche). Une première page ou une liste de suggestions vide ne prouve pas qu'une entreprise n'existe pas.

## 2. Ce que le SDK sait afficher aujourd'hui

Après sélection d'un SIREN, `Company` relit la fiche entreprise. Fragment à placer dans le `main` précédent :

```go
company, err := client.Company(context.Background(), "443061841")
if err != nil { log.Fatal(err) }
switch {
case company.Ceased == nil:
    fmt.Println("Activité inconnue")
case *company.Ceased:
    fmt.Println("Entreprise sans activité selon entreprise_cessee ; radiation à vérifier")
default:
    fmt.Println("Entreprise en activité selon entreprise_cessee ; statut RCS/RNE à vérifier")
}
```

**`Ceased` ne permet pas de conclure « radiée », « en cours de radiation » ou « en cours de dépôt ».** Le DTO actuel ne conserve ni `statut_rcs`, ni `statut_rne`, ni les procédures collectives. Ces champs reçus sont ignorés lors du décodage.

## 3. Vérifier une radiation avec la réponse officielle

En attendant une extension du SDK, cet appel HTTP direct récupère les champs documentés de la fiche. Il ne demande aucun enrichissement optionnel ; l'appel peut néanmoins consommer les crédits prévus par votre offre.

```sh
curl --fail-with-body --silent --show-error --max-time 25 --get \
  'https://api.pappers.fr/v2/entreprise' \
  --header "api-key: ${PAPPERS_API_TOKEN:?variable requise}" \
  --data-urlencode 'siren=443061841' \
  --output entreprise.json &&
jq '{siren, nom_entreprise, entreprise_cessee, statut_consolide,
     statut_rcs, date_radiation_rcs, statut_rne, date_radiation_rne,
     procedure_collective_existe, procedure_collective_en_cours,
     procedures_collectives, publications_bodacc,
     derniere_mise_a_jour_sirene, derniere_mise_a_jour_rcs}' entreprise.json
```

Source des champs : [Fiche entreprise](https://www.pappers.fr/api/documentation#operation/entreprise).

| Situation recherchée | Lecture des données | Conclusion à afficher |
|---|---|---|
| Radiée du RCS | `statut_rcs == "Radié"`, avec `date_radiation_rcs` si renseignée | « Radiée du RCS », avec date et date de mise à jour |
| Radiée du RNE | `statut_rne == "Radié"`, avec `date_radiation_rne` si renseignée | « Radiée du RNE », avec date |
| Plus en activité | `entreprise_cessee == true` | « Sans activité » ; ne pas transformer en radiation |
| Situation consolidée | `statut_consolide` : `actif`, `inactif`, `cessé` | Conserver le libellé, distinct du statut de chaque registre |
| En cours de radiation | Aucun statut dédié dans les valeurs documentées RCS/RNE | « En cours de radiation : non déterminable par ces champs » |
| En cours de dépôt d'immatriculation | Aucun statut dédié documenté | « Dépôt en cours : non déterminable » ; `Non inscrit` et HTTP 404 ne prouvent pas un dépôt |
| Dépôt de bilan, si c'est le sens de « dépôt » | Examiner `procedure_collective_en_cours`, puis les procédures, leur nature et les publications datées | Afficher la procédure publiée ; un booléen ne prouve pas un dépôt de bilan en attente |

Les valeurs documentées des statuts RCS/RNE sont `Inscrit`, `Non inscrit`, `Radié` (ou une donnée absente/nulle). Afficher les deux registres séparément s'ils divergent. Une date absente reste inconnue. Une dissolution, une liquidation ou une annonce ne doit pas être automatiquement convertie en radiation en cours.

Exemple de restitution prudente à partir du fichier précédent :

```sh
jq '{siren,
  radiation_rcs: (if .statut_rcs == "Radié" then "Radiée du RCS"
    elif .statut_rcs == null then "Statut RCS inconnu"
    else .statut_rcs end),
  radiation_rne: (if .statut_rne == "Radié" then "Radiée du RNE"
    elif .statut_rne == null then "Statut RNE inconnu"
    else .statut_rne end),
  date_radiation_rcs, date_radiation_rne,
  depot_en_cours: "Non déterminable",
  radiation_en_cours: "Non déterminable"}' entreprise.json
```

Pour une formalité en attente non publiée, il faut une source de suivi de cette formalité. Pour les événements déjà publiés, les publications BODACC et les webhooks de surveillance peuvent aider au suivi, mais les webhooks ne sont pas implémentés dans ce SDK. Toujours conserver la source, la date de consultation et la date des événements.

## 4. Erreurs et limites

Une erreur 401 indique un problème de clé ; 402/403 un accès ou des crédits à vérifier ; 429 une limitation. Un 404 signifie que l'appel n'a pas trouvé la fiche dans son périmètre, sans renseigner un état de formalité. La documentation prévoit notamment `autoriser_absence_insee` pour certains cas, option non exposée par le SDK. Une erreur réseau ou des données manquantes doivent produire « inconnu », jamais « radiée ».

Voir le [tableau de conformité](Conformite-Pappers-2.20.0) pour les fonctionnalités réellement implémentées.
