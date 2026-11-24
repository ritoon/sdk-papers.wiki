# Conformité à Pappers API 2.20.0

Mise à jour du 24 novembre 2026. Référence : [documentation officielle](https://www.pappers.fr/api/documentation) et [contrat OpenAPI 2.20.0](https://www.pappers.fr/api_v2.yaml?20260928).

**La [PR #8](https://github.com/ritoon/sdk-papers/pull/8) est ouverte, non fusionnée.** Les tableaux distinguent le code de `main` ([08b459d](https://github.com/ritoon/sdk-papers/tree/08b459d633bee0dccdf6735009cad37540138179)) et le code proposé ([1786809](https://github.com/ritoon/sdk-papers/tree/17868094fa3f865f89ff4928ef7a123fd5800d92)). Les nouveaux endpoints ne sont donc pas encore disponibles sur `main`. Suivi : [issue #7](https://github.com/ritoon/sdk-papers/issues/7).

**Légende : ✅ complet · 🟡 partiel · ❌ absent.**

Pour une opération HTTP, « complet » signifie que la méthode, les paramètres et les données de réponse décrits par le contrat sont accessibles dans le SDK, sous les limites de transport ci-dessous. Cela ne signifie ni validation locale de toutes les règles métier, ni certification Pappers, ni recette sur un compte réel. Les erreurs HTTP restent exposées par `APIError`.

Pour un webhook, le statut reste **partiel** lorsque seuls les modèles et le décodage sont fournis : le serveur de réception, l'authentification de l'émetteur et la gestion des doublons restent à la charge de l'application. Les trois webhooks sont des événements entrants, pas des routes à appeler chez Pappers.

Les rubriques et opérations suivent l'ordre de la documentation officielle. La colonne « Implémentation PR #8 et limites » décrit le code proposé ; `Company` et `Suggestions` historiques conservent leur projection et leurs restrictions.

## Fiche entreprise

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| 🟡 partiel | ✅ complet | Récupère l'ensemble des informations disponibles sur une entreprise. | `GET /entreprise` | [`CompanyDetails`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_companydetails.go) : SIREN/SIRET, toutes les options et données décrites : établissements, statuts RCS/RNE, dates de radiation, procédures collectives. Succès 200 et 206 ; la projection `Company` reste inchangée. | [Référence](https://www.pappers.fr/api/documentation#operation/entreprise) |

## Fiche association

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ❌ absent | ✅ complet | Récupère l'ensemble des informations disponibles sur une association. | `GET /association` | [`AssociationDetails`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_associationdetails.go) : Identifiant RNA, SIREN ou SIRET ; réponse association typée. | [Référence](https://www.pappers.fr/api/documentation#operation/association) |

## Recherche

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ❌ absent | ✅ complet | Recherche les entreprises qui correspondent à des critères. | `GET /recherche` | [`SearchCompanies`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_searchcompanies.go) : Filtres multicritères, pagination par page ou curseur ; résultats, total et curseur suivant accessibles. Pagination pilotée par l’appelant. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche) |
| ❌ absent | ✅ complet | Recherche les dirigeants qui correspondent à des critères. | `GET /recherche-dirigeants` | [`SearchOfficers`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_searchofficers.go) : Filtres et pagination documentés ; dirigeants et entreprises associés accessibles. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche-dirigeants) |
| ❌ absent | ✅ complet | Recherche les bénéficiaires effectifs qui correspondent à des critères. | `GET /recherche-beneficiaires` | [`SearchBeneficiaries`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_searchbeneficiaries.go) : Filtres et pagination documentés ; bénéficiaires et entreprises associés accessibles. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche-beneficiaires) |
| ❌ absent | ✅ complet | Recherche les documents qui correspondent à des critères. | `GET /recherche-documents` | [`SearchDocuments`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_searchdocuments.go) : Filtres et pagination documentés ; documents et entreprise associée accessibles. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche-documents) |
| ❌ absent | ✅ complet | Recherche les publications BODACC qui correspondent à des critères. | `GET /recherche-publications` | [`SearchPublications`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_searchpublications.go) : Filtres et pagination documentés ; publications et entreprise associée accessibles. | [Référence](https://www.pappers.fr/api/documentation#operation/recherche-publications) |

## Suggestions / Autocomplete

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| 🟡 partiel | ✅ complet | Recherche les entreprises qui correspondent à un début de recherche textuelle (type autocomplete). | `GET /suggestions` | [`SuggestionsWithOptions`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_suggestionswithoptions.go) : Six cibles configurables, longueur et réponse étendue ; indicateurs de cessation booléens ou 0/1. Pas de limite locale 2–200 caractères sur cette méthode ; clé API toujours requise selon OpenAPI. | [Référence](https://www.pappers.fr/api/documentation#operation/suggestions) |

## Comptes annuels

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ❌ absent | ✅ complet | Récupère les comptes annuels publiés d'une entreprise. | `GET /entreprise/comptes` | [`AnnualAccounts`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_annualaccounts.go) : SIREN et années ; comptes par année, sections de liasses et ratios accessibles. | [Référence](https://www.pappers.fr/api/documentation#operation/comptes-annuels) |

## Cartographie

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ❌ absent | ✅ complet | Récupère les données permettant d'établir une cartographie d'une entreprise. | `GET /entreprise/cartographie` | [`CompanyNetwork`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_companynetwork.go) : SIREN et options de cartographie ; nœuds et liens accessibles. | [Référence](https://www.pappers.fr/api/documentation#operation/cartographie) |

## Documents

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ❌ absent | ✅ complet | Télécharge un document PDF ou XLSX à partir de son token. | `GET /document/telechargement` | [`DownloadDocument`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_downloaddocument.go) : Téléchargement binaire via `Response[[]byte]` ; en-têtes et contenu accessibles. Limite de 4 Mio, sans streaming. | [Référence](https://www.pappers.fr/api/documentation#operation/document-telechargement) |
| ❌ absent | ✅ complet | Télécharge l'extrait Pappers d'une entreprise à partir de son SIREN ou SIRET. | `GET /document/extrait_pappers` | [`DownloadPappersExtract`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_downloadpappersextract.go) : Téléchargement binaire via `Response[[]byte]` ; en-têtes et contenu accessibles. Limite de 4 Mio, sans streaming. | [Référence](https://www.pappers.fr/api/documentation#operation/document-extrait-pappers) |
| ❌ absent | ✅ complet | Télécharge l'extrait INPI d'une entreprise à partir de son SIREN ou SIRET. | `GET /document/extrait_inpi` | [`DownloadINPIExtract`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_downloadinpiextract.go) : Téléchargement binaire via `Response[[]byte]` ; en-têtes et contenu accessibles. Limite de 4 Mio, sans streaming. | [Référence](https://www.pappers.fr/api/documentation#operation/document-extrait-inpi) |
| ❌ absent | ✅ complet | Télécharge l'avis de situation INSEE d'une entreprise à partir de son SIREN ou SIRET. | `GET /document/avis_situation_insee` | [`DownloadINSEENotice`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_downloadinseenotice.go) : Téléchargement binaire via `Response[[]byte]` ; en-têtes et contenu accessibles. Limite de 4 Mio, sans streaming. | [Référence](https://www.pappers.fr/api/documentation#operation/document-avis-situation-insee) |
| ❌ absent | ✅ complet | Télécharge les derniers statuts disponibles d'une entreprise à partir de son SIREN ou SIRET. | `GET /document/statuts` | [`DownloadArticles`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_downloadarticles.go) : Téléchargement binaire via `Response[[]byte]` ; en-têtes et contenu accessibles. Limite de 4 Mio, sans streaming. | [Référence](https://www.pappers.fr/api/documentation#operation/document-status) |
| ❌ absent | ✅ complet | Télécharge la déclaration des bénéficiaires effectifs d'une entreprise à partir de son SIREN. | `GET /document/declaration_beneficiaires_effectifs` | [`DownloadBeneficiaryDeclaration`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_downloadbeneficiarydeclaration.go) : Téléchargement binaire via `Response[[]byte]` ; en-têtes et contenu accessibles. Limite de 4 Mio, sans streaming. | [Référence](https://www.pappers.fr/api/documentation#operation/document-beneficiaires-effectifs) |
| ❌ absent | ✅ complet | Télécharge le rapport financier d'une entreprise à partir de son SIREN. | `GET /document/rapport_financier` | [`DownloadFinancialReport`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_downloadfinancialreport.go) : Téléchargement binaire via `Response[[]byte]` ; en-têtes et contenu accessibles. Limite de 4 Mio, sans streaming. | [Référence](https://www.pappers.fr/api/documentation#operation/document-scoring-financier) |
| ❌ absent | ✅ complet | Télécharge le rapport non financier d'une entreprise à partir de son SIREN. | `GET /document/rapport_non_financier` | [`DownloadNonFinancialReport`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_downloadnonfinancialreport.go) : Téléchargement binaire via `Response[[]byte]` ; en-têtes et contenu accessibles. Limite de 4 Mio, sans streaming. | [Référence](https://www.pappers.fr/api/documentation#operation/document-scoring-non-financier) |

## Conformité

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ❌ absent | ✅ complet | Vérifie le statut de personne politiquement exposée et la présence de sanctions internationales pour une personne physique. | `GET /conformite/personne_physique` | [`CheckPersonCompliance`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_checkpersoncompliance.go) : Nom, prénom et date de naissance ; statut PPE et sanctions accessibles. Droits fournisseur et recette réelle non vérifiés. | [Référence](https://www.pappers.fr/api/documentation#operation/conformite) |

## Suivi utilisation

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ✅ complet | ✅ complet | Récupère le suivi d'utilisation des crédit. | `GET /suivi-jetons` | `Usage` : les trois compteurs documentés sont exposés. `Ping` réutilise cette opération. | [Référence](https://www.pappers.fr/api/documentation#operation/suivi-jetons) |

## Surveillance

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ❌ absent | 🟡 partiel | Webhook entreprise | `WEBHOOK webhook_entreprise` | [`DecodeCompanyWebhook`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_companywebhook.go) : événement et notifications typés ; JSON, événement attendu et présence de `donnees` contrôlés. Réception HTTP, authentification et dédoublonnage à intégrer dans l’application. | [Référence](https://www.pappers.fr/api/documentation#operation/webhook_entreprise) |
| ❌ absent | 🟡 partiel | Webhook dirigeant | `WEBHOOK webhook_dirigeant` | [`DecodeOfficerWebhook`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_officerwebhook.go) : événement et notifications typés ; JSON, événement attendu et présence de `donnees` contrôlés. Réception HTTP, authentification et dédoublonnage à intégrer dans l’application. | [Référence](https://www.pappers.fr/api/documentation#operation/webhook_dirigeant) |
| ❌ absent | ✅ complet | Ajoute une (ou plusieurs) entreprise(s) à une liste d'entreprises. | `POST /liste` | [`WatchCompanies`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_watchcompanies.go) : Identifiant de liste et tableau d’entreprises ; succès 200/201, nombre de notifications ajoutées. Écriture explicite. | [Référence](https://www.pappers.fr/api/documentation#operation/surveillance-entreprise) |
| ❌ absent | ✅ complet | Ajoute un (ou plusieurs) dirigeant(s) à une liste de dirigeants. | `POST /liste/` | [`WatchOfficers`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_watchofficers.go) : Identifiant de liste, personnes physiques ou morales ; succès 200/201. Incohérence documentaire sur le SIREN obligatoire : voir les limites ci-dessous. | [Référence](https://www.pappers.fr/api/documentation#operation/surveillance-dirigeant) |
| ❌ absent | ✅ complet | Supprime une (ou plusieurs) notification(s) d'une liste. | `DELETE /liste/` | [`DeleteNotifications`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_deletenotifications.go) : Identifiant de liste, SIREN, identifiants de notifications ou suppression totale ; nombre de suppressions accessible. Écriture explicite. | [Référence](https://www.pappers.fr/api/documentation#operation/surveillance-notifications-delete) |
| ❌ absent | ✅ complet | Ajoute des informations à une (ou plusieurs) notification(s). | `POST /liste-informations` | [`AddNotificationInformation`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_addnotificationinformation.go) : Identifiant de liste, notifications et informations ; accepte le succès 200 sans corps. Écriture explicite. | [Référence](https://www.pappers.fr/api/documentation#operation/surveillance-liste-informations) |

## Veille

| `main` | PR #8 | Nom officiel | Endpoint / événement | Implémentation PR #8 et limites | Documentation officielle |
|---|---|---|---|---|---|
| ❌ absent | 🟡 partiel | Webhook | `WEBHOOK veille_evenement` | [`DecodeMonitoringWebhook`](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_monitoringwebhook.go) : événement et notifications typés ; JSON, événement attendu et présence de `donnees` contrôlés. Réception HTTP, authentification et dédoublonnage à intégrer dans l’application. | [Référence](https://www.pappers.fr/api/documentation#operation/veille_evenement) |


## Bilan et preuves

| Périmètre | `main` (08b459d) | PR #8 (1786809, non fusionnée) |
|---|---|---|
| 24 opérations HTTP | 1 complète, 2 partielles, 21 absentes | **24 complètes au niveau du contrat exposé** |
| 3 webhooks entrants | 3 absents | **3 partiels : décodage disponible, intégration serveur restante** |
| Recette sur compte réel | Non réalisée pour cet audit | **Non réalisée** |

La PR contient **26 commits**, un pour chacune des 23 opérations HTTP ajoutées ou complétées et un pour chacun des trois webhooks. `GET /suivi-jetons`, déjà complet, reste inchangé fonctionnellement.

### Validation technique

Les trois jobs de la [CI de la PR #8](https://github.com/ritoon/sdk-papers/actions/runs/45400978376) sont **réussis** au 24 novembre 2026 :

- Go 1.24.x : formatage, régénération reproductible, `go vet`, tests avec détecteur de courses et seuil de couverture à 99 %.
- Go stable : mêmes contrôles.
- Gitleaks : analyse de l’historique sans secret détecté.

La vérification locale sur le même commit a mesuré **100 % de couverture des instructions (184/184)**. Elle a également confirmé la régénération sans différence et l’absence de détection Gitleaks dans les fichiers. La couverture des instructions ne prouve pas toutes les combinaisons de réponses du fournisseur.

Les tests utilisent des transports simulés et des données synthétiques : paramètres, corps JSON, erreurs HTTP, statuts 200/201/206, succès vide, documents binaires et décodage des événements. Aucun appel métier réel, payant ou modifiant une liste Pappers n’a été effectué.

### Limites et points restant à valider

- **Disponibilité :** fusion et éventuelle publication du SDK restent à effectuer ; les nouveaux appels sont dans la PR uniquement.
- **Transport :** délai de 25 secondes et limite de 4 Mio, y compris pour les PDF/XLSX ; pas de streaming, de retry ni de pagination automatique. Redirections refusées ; clé transmise dans `api-key`.
- **Méthodes historiques :** `Company` et `Suggestions` gardent leur comportement. Utiliser `CompanyDetails` et `SuggestionsWithOptions` pour accéder aux paramètres et réponses étendus.
- **Suggestions :** clé toujours obligatoire conformément à la sécurité héritée du contrat OpenAPI, même si le service peut autoriser un accès public. L’accès sans clé n’est pas pris en charge.
- **Validation métier :** présence des paramètres de requête marqués obligatoires contrôlée localement ; plages, combinaisons de champs et droits vérifiés par Pappers. Les options payantes ne sont pas activées automatiquement.
- **Surveillance des dirigeants :** le contrat marque `siren` obligatoire dans le corps tout en décrivant les personnes physiques par nom, prénom et naissance. Le SDK expose les deux formes ; cette incohérence requiert une recette fournisseur.
- **Webhooks :** décodeurs testés, mais réception HTTP, authentification et gestion des doublons non fournies. L’application doit limiter le corps HTTP avant de le lire et vérifier son origine ; le décodage ne constitue pas une authentification.
- **Recette réelle :** compatibilité sur compte, droits de conformité/bénéficiaires, fichiers réels et livraison de webhooks restent non validés.

### Sources du code proposé

- [Manifeste des opérations](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api/operations.json), [contrat figé](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api/pappers-2.20.0.json) et [générateur](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/scripts/generate-api.py).
- [Documentation et exemples de l’API étendue](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api/README.md).
- [Transport HTTP](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/client.go), [réponses et paramètres étendus](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_transport.go), [décodage des webhooks](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_webhook.go).
- [Tests de compatibilité et de transport](https://github.com/ritoon/sdk-papers/blob/17868094fa3f865f89ff4928ef7a123fd5800d92/api_transport_test.go), plus les fichiers `api_*_test.go` propres à chaque opération.

La recherche multicritère et l’exposition des statuts RCS/RNE, dates de radiation et procédures collectives sont désormais implémentées dans la PR. Les [exemples historiques du wiki](Exemples-recherche-et-statut-entreprise) décrivent le SDK de `main` ; utiliser la documentation de l’API étendue ci-dessus pour les nouveaux appels.
