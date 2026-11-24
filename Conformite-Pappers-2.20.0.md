# Conformité à Pappers API 2.20.0

Audit documentaire du 24 novembre 2026, sur le [code du SDK](https://github.com/ritoon/sdk-papers/tree/8d589245d0efb318675eadc03720c630d39c1eb3). Référence : [documentation officielle](https://www.pappers.fr/api/documentation) et [contrat OpenAPI 2.20.0](https://www.pappers.fr/api_v2.yaml?20260928).

**Légende : ✅ complet · 🟡 partiel · ❌ absent.**

« Complet » signifie que l'opération, ses paramètres et sa réponse métier documentés sont couverts par l'interface du SDK. « Partiel » signifie qu'une méthode existe avec un périmètre réduit. « Absent » signifie qu'aucune méthode ou réception de webhook n'est implémentée. Ces statuts évaluent la couverture du contrat par le code ; ils ne constituent pas une certification Pappers ni une validation sur un compte réel. Les erreurs HTTP sont exposées de façon générique via `APIError`.

Les rubriques, intitulés et opérations suivent l'ordre de la documentation affichée. Les trois webhooks sont inclus, comme dans celle-ci ; ils ne sont pas des routes à appeler chez Pappers.

## Fiche entreprise

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| 🟡 partiel | Récupère l'ensemble des informations disponibles sur une entreprise. | `GET /entreprise` | `Company` : SIREN/SIRET ; projection limitée des réponses. Options, établissements multiples, statuts RCS/RNE, dates de radiation et procédures collectives absents. | [Référence](https://www.pappers.fr/api/documentation#operation/entreprise) |

## Fiche association

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ❌ absent | Récupère l'ensemble des informations disponibles sur une association. | `GET /association` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/association) |

## Recherche

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ❌ absent | Recherche les entreprises qui correspondent à des critères. | `GET /recherche` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche) |
| ❌ absent | Recherche les dirigeants qui correspondent à des critères. | `GET /recherche-dirigeants` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche-dirigeants) |
| ❌ absent | Recherche les bénéficiaires effectifs qui correspondent à des critères. | `GET /recherche-beneficiaires` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche-beneficiaires) |
| ❌ absent | Recherche les documents qui correspondent à des critères. | `GET /recherche-documents` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche-documents) |
| ❌ absent | Recherche les publications BODACC qui correspondent à des critères. | `GET /recherche-publications` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche-publications) |

## Suggestions / Autocomplete

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| 🟡 partiel | Recherche les entreprises qui correspondent à un début de recherche textuelle (type autocomplete). | `GET /suggestions` | `Suggestions` : q et longueur ; cibles fixées à nom_entreprise,siren,siret. Autres cibles et champs de réponse absents ; clé obligatoire et recherche limitée à 2–200 caractères par le SDK. | [Référence](https://www.pappers.fr/api/documentation#operation/suggestions) |

## Comptes annuels

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ❌ absent | Récupère les comptes annuels publiés d'une entreprise. | `GET /entreprise/comptes` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/comptes-annuels) |

## Cartographie

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ❌ absent | Récupère les données permettant d'établir une cartographie d'une entreprise. | `GET /entreprise/cartographie` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/cartographie) |

## Documents

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ❌ absent | Télécharge un document PDF ou XLSX à partir de son token. | `GET /document/telechargement` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/document-telechargement) |
| ❌ absent | Télécharge l'extrait Pappers d'une entreprise à partir de son SIREN ou SIRET. | `GET /document/extrait_pappers` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/document-extrait-pappers) |
| ❌ absent | Télécharge l'extrait INPI d'une entreprise à partir de son SIREN ou SIRET. | `GET /document/extrait_inpi` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/document-extrait-inpi) |
| ❌ absent | Télécharge l'avis de situation INSEE d'une entreprise à partir de son SIREN ou SIRET. | `GET /document/avis_situation_insee` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/document-avis-situation-insee) |
| ❌ absent | Télécharge les derniers statuts disponibles d'une entreprise à partir de son SIREN ou SIRET. | `GET /document/statuts` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/document-status) |
| ❌ absent | Télécharge la déclaration des bénéficiaires effectifs d'une entreprise à partir de son SIREN. | `GET /document/declaration_beneficiaires_effectifs` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/document-beneficiaires-effectifs) |
| ❌ absent | Télécharge le rapport financier d'une entreprise à partir de son SIREN. | `GET /document/rapport_financier` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/document-scoring-financier) |
| ❌ absent | Télécharge le rapport non financier d'une entreprise à partir de son SIREN. | `GET /document/rapport_non_financier` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/document-scoring-non-financier) |

## Conformité

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ❌ absent | Vérifie le statut de personne politiquement exposée et la présence de sanctions internationales pour une personne physique. | `GET /conformite/personne_physique` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/conformite) |

## Suivi utilisation

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ✅ complet | Récupère le suivi d'utilisation des crédit. | `GET /suivi-jetons` | `Usage` : les trois compteurs documentés sont exposés. `Ping` réutilise cette opération. | [Référence](https://www.pappers.fr/api/documentation#operation/suivi-jetons) |

## Surveillance

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ❌ absent | Webhook entreprise | `WEBHOOK webhook_entreprise` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/webhook_entreprise) |
| ❌ absent | Webhook dirigeant | `WEBHOOK webhook_dirigeant` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/webhook_dirigeant) |
| ❌ absent | Ajoute une (ou plusieurs) entreprise(s) à une liste d'entreprises. | `POST /liste` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/surveillance-entreprise) |
| ❌ absent | Ajoute un (ou plusieurs) dirigeant(s) à une liste de dirigeants. | `POST /liste/` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/surveillance-dirigeant) |
| ❌ absent | Supprime une (ou plusieurs) notification(s) d'une liste. | `DELETE /liste/` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/surveillance-notifications-delete) |
| ❌ absent | Ajoute des informations à une (ou plusieurs) notification(s). | `POST /liste-informations` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/surveillance-liste-informations) |

## Veille

| Conformité | Nom officiel | Endpoint / événement | Implémentation et limites | Documentation officielle |
|---|---|---|---|---|
| ❌ absent | Webhook | `WEBHOOK veille_evenement` | Aucune implémentation. | [Référence](https://www.pappers.fr/api/documentation#operation/veille_evenement) |

## Bilan et preuves

24 opérations HTTP : **1 complète, 2 partielles, 21 absentes**. Trois webhooks supplémentaires : **3 absents**.

Authentification par en-tête `api-key`, URL `/v2`, paramètres encodés, délais et erreurs : présents. Validation : `go test ./...` réussi et exemple Go de recherche compilé le 24 novembre 2026. Les tests utilisent des transports simulés ; aucune requête métier réelle n'a été effectuée pour cet audit. Les DTO sont volontairement des projections : une réponse ignorée par le décodeur ne devient pas accessible à l'appelant.

Sources de preuve : [client.go](https://github.com/ritoon/sdk-papers/blob/8d589245d0efb318675eadc03720c630d39c1eb3/client.go), [types.go](https://github.com/ritoon/sdk-papers/blob/8d589245d0efb318675eadc03720c630d39c1eb3/types.go), [tests](https://github.com/ritoon/sdk-papers/blob/8d589245d0efb318675eadc03720c630d39c1eb3/client_test.go).

Pour le besoin de suivi d'entreprise, les écarts prioritaires sont la recherche multicritère et l'exposition de `statut_rcs`, `statut_rne`, des dates de radiation et des procédures collectives. Voir [les exemples](Exemples-recherche-et-statut-entreprise).
