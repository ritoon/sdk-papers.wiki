# Sécurité du jeton et données de test

## Utilisation du SDK

Le SDK transmet le jeton Pappers dans l’en-tête `api-key`. Avec le transport par défaut, les requêtes visent `https://api.pappers.fr/v2` et les redirections sont refusées. Le SDK ne place pas le jeton dans les URL ni dans ses erreurs retournées.

`WithDoer` reçoit la requête authentifiée, y compris `api-key`. Ce callback et tout transport personnalisé sont du code de confiance : ils peuvent lire le jeton et sont responsables de son utilisation. Ne pas journaliser les en-têtes ni les requêtes/réponses complètes. Masquer `api-key` et éviter les captures de données réelles. L’exemple du README ne journalise que méthode, chemin sans paramètres et durée.

## Prévention dans le dépôt

Les exemples et fixtures doivent rester synthétiques. Ne pas copier de réponse Pappers réelle, de données clients ou de jeton valide dans le dépôt.

`.env` et `.env.*` sont ignorés, y compris dans les sous-dossiers. `.env.example` reste autorisé, uniquement avec des valeurs factices. `.gitignore` ne protège pas un fichier déjà suivi.

La CI lance Gitleaks v8.24.3 sur tout l’historique accessible (`fetch-depth: 0`, `--log-opts="--all"`), avec masquage intégral des valeurs détectées. Une détection fait échouer le job. Aucune exclusion globale des tests n’est appliquée.

Depuis un clone complet, contrôle local équivalent :

```bash
go install github.com/zricethezav/gitleaks/v8@v8.24.3
"$(go env GOPATH)/bin/gitleaks" git --redact=100 --log-opts="--all" .
```

Pour examiner aussi les fichiers avant commit :

```bash
"$(go env GOPATH)/bin/gitleaks" dir --redact=100 .
```

Pour un clone superficiel, récupérer d’abord l’historique avec `git fetch --unshallow`. Le scanner ne garantit ni l’absence de tous les secrets ni la détection des données personnelles et métier : la revue des exemples reste indispensable. Les faux positifs nécessitent des exceptions ciblées et justifiées en revue.

## Validation du 24 novembre 2026

- Audit initial : aucune clé réelle ni donnée client identifiable repérée dans les fichiers et les deux commits alors accessibles localement.
- Tests Go, analyse `go vet` et tests avec détecteur de courses réussis pour la clarification de `WithDoer`.
- Scans Gitleaks de l’historique et des fichiers sans détection.
- Vérification dans un dépôt temporaire : un jeton synthétique ajouté puis supprimé est détecté, le scanner termine avec le code 1 et le jeton n’apparaît pas dans la sortie.
- Exclusions `.env` et exception `.env.example` vérifiées, y compris dans un sous-dossier.

## Suivi

Les PR #4 et #5 ont été fusionnées après réussite de leurs contrôles CI ; les issues #2 et #3 sont closes.

- [Issue #2](https://github.com/ritoon/sdk-papers/issues/2) — [PR #4](https://github.com/ritoon/sdk-papers/pull/4) : contrat de confidentialité de `WithDoer`.
- [Issue #3](https://github.com/ritoon/sdk-papers/issues/3) — [PR #5](https://github.com/ritoon/sdk-papers/pull/5) : prévention des commits de secrets.
- [Documentation de Gitleaks v8.24.3](https://github.com/gitleaks/gitleaks/blob/v8.24.3/README.md).
