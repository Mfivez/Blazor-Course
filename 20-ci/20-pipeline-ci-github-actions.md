# Cours 20 — Construire une pipeline CI avec GitHub Actions

Nous savons désormais lancer localement :

```bash
dotnet restore MiniHelpDesk.sln
dotnet build MiniHelpDesk.sln
dotnet test MiniHelpDesk.sln
```

Mais cette vérification dépend encore du développeur.

Une personne peut :

* oublier d’exécuter les tests ;
* ne tester qu’un seul projet ;
* compiler en `Debug` mais pas en `Release` ;
* oublier une migration Entity Framework Core ;
* pousser du code mal formaté ;
* obtenir un résultat différent à cause d’un autre SDK installé.

Nous allons déplacer ces vérifications dans GitHub.

À chaque modification importante, GitHub créera une machine temporaire et exécutera automatiquement notre procédure de contrôle.

```text
Modification du code
        ↓
Push ou pull request
        ↓
GitHub Actions démarre
        ↓
Restauration
        ↓
Compilation Release
        ↓
Vérification du formatage
        ↓
Vérification des migrations
        ↓
Tests
        ↓
Couverture du code
        ↓
Succès ou échec visible
```

GitHub Actions permet de définir des processus automatisés dans des fichiers YAML placés dans le dépôt. Un workflow contient un ou plusieurs jobs, et chaque job contient des étapes exécutées sur un runner.

---

# 1. CI et CD

Deux abréviations apparaissent souvent ensemble :

```text
CI/CD
```

## CI

CI signifie :

```text
Continuous Integration
```

ou :

```text
intégration continue
```

L’idée est d’intégrer fréquemment les modifications et de les vérifier automatiquement.

Dans notre projet, la CI répondra à ces questions :

```text
La solution se restaure-t-elle ?

Compile-t-elle en Release ?

Les tests réussissent-ils ?

Le modèle EF Core correspond-il aux migrations ?

Le code respecte-t-il le format attendu ?
```

## CD

CD peut désigner :

```text
Continuous Delivery
```

ou :

```text
Continuous Deployment
```

Cette partie concerne la préparation ou l’exécution automatique du déploiement.

Dans ce chapitre, nous construisons d’abord la CI.

```text
CI
→ vérifier le logiciel

CD
→ livrer ou déployer le logiciel
```

Une compilation réussie ne doit pas automatiquement signifier que nous sommes déjà prêts à envoyer le code en production.

---

# 2. Ce qu’est un workflow

Un **workflow** est un processus automatisé défini dans un fichier YAML.

Il pourrait s’appeler :

```text
MiniHelpDesk CI
```

Le fichier sera placé ici :

```text
.github
└── workflows
    └── ci.yml
```

GitHub analyse automatiquement les fichiers YAML présents dans :

```text
.github/workflows
```

Un dépôt peut posséder plusieurs workflows :

```text
ci.yml
→ compiler et tester

security.yml
→ analyser les vulnérabilités

deploy.yml
→ déployer l’application

nightly.yml
→ vérifications nocturnes
```

---

# 3. Les cinq notions de GitHub Actions

![Anatomie d’un workflow GitHub Actions](ressources/anatomie-workflow-github-actions.png)

## L’événement

L’événement déclenche le workflow.

Exemples :

```text
push
pull_request
workflow_dispatch
schedule
release
```

## Le workflow

Le workflow est le processus complet défini dans le fichier YAML.

## Le job

Un job est un groupe d’étapes exécuté dans un même environnement.

## Le runner

Le runner est la machine qui exécute le job.

## La step

Une step, ou étape, exécute :

* une commande ;
* un script ;
* ou une action réutilisable.

```text
Événement
    ↓
Workflow
    ↓
Job
    ↓
Runner
    ↓
Steps
```

Chaque job GitHub Actions s’exécute dans sa propre machine virtuelle ou son propre conteneur. Les jobs ne partagent donc pas automatiquement leurs fichiers.

---

# 4. Une action réutilisable

Une action est un composant d’automatisation déjà préparé.

Par exemple :

```yaml
uses: actions/checkout@v6
```

récupère le contenu du dépôt sur le runner.

Cette action remplace plusieurs commandes Git manuelles.

Autre exemple :

```yaml
uses: actions/setup-dotnet@v5
```

installe ou sélectionne la version de .NET demandée.

En juillet 2026, les exemples officiels des actions utilisent notamment `actions/checkout@v6` et `actions/setup-dotnet@v5`.

Une étape contenant :

```yaml
uses:
```

utilise une action.

Une étape contenant :

```yaml
run:
```

exécute directement une commande.

---

# 5. La CI doit reproduire une procédure locale

Avant d’écrire le YAML, nous devons définir une procédure qui fonctionne déjà localement.

La mauvaise approche serait :

```text
Le workflow échoue.
Je modifie au hasard le YAML sur GitHub.
Je pousse.
J’attends.
Je recommence.
```

La bonne approche consiste à construire une série de commandes reproductibles :

```bash
dotnet tool restore

dotnet restore MiniHelpDesk.sln --locked-mode

dotnet format MiniHelpDesk.sln \
    --verify-no-changes \
    --no-restore

dotnet build MiniHelpDesk.sln \
    --configuration Release \
    --no-restore

dotnet ef migrations has-pending-model-changes \
    --project MiniHelpDesk/MiniHelpDesk.csproj \
    --startup-project MiniHelpDesk/MiniHelpDesk.csproj \
    --configuration Release \
    --no-build

dotnet test MiniHelpDesk.sln \
    --configuration Release \
    --no-build
```

La pipeline ne doit pas inventer une nouvelle manière de compiler l’application.

Elle doit automatiser une procédure que nous savons exécuter localement.

---

# 6. Fixer la famille du SDK avec `global.json`

La solution cible :

```text
.NET 10
```

Mais plusieurs SDK .NET peuvent être installés sur une machine.

Sans configuration, la commande `dotnet` peut sélectionner le SDK le plus récent disponible.

Cela peut produire :

```text
Ordinateur d’Alice
→ SDK 10.0.200

Ordinateur de Bob
→ SDK 10.0.300

GitHub runner
→ SDK 11 preview éventuellement installé
```

Nous allons ajouter un fichier :

```text
global.json
```

à la racine de la solution.

Exécute :

```bash
dotnet new globaljson \
    --sdk-version 10.0.100 \
    --roll-forward latestFeature
```

Le fichier obtenu ressemble à :

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```

`global.json` sélectionne le SDK utilisé par les commandes .NET. La politique `latestFeature` permet d’utiliser une feature band plus récente de la même famille lorsque celle-ci est disponible, ce qui convient souvent à la CI.

Nous indiquons donc :

```text
Utilise .NET 10.

Commence au minimum avec le SDK 10.0.100.

Accepte une feature band .NET 10 plus récente.
```

Le framework cible des projets reste déclaré séparément :

```xml
<TargetFramework>net10.0</TargetFramework>
```

Le SDK et le runtime cible sont liés, mais ce ne sont pas exactement la même configuration.

---

# 7. Utiliser des outils .NET locaux

Nous avons besoin de deux outils dans la CI :

```text
dotnet-ef
ReportGenerator
```

Plutôt que de les installer globalement et silencieusement sur chaque machine, nous allons créer un manifeste d’outils local au dépôt.

À la racine de la solution, exécute une seule fois :

```bash
dotnet new tool-manifest
```

Puis :

```bash
dotnet tool install \
    dotnet-ef \
    --version 10.0.9
```

Et :

```bash
dotnet tool install \
    dotnet-reportgenerator-globaltool \
    --version 5.5.10
```

Ces commandes créent :

```text
.config
└── dotnet-tools.json
```

Au 12 juillet 2026, les versions stables correspondantes sont notamment `dotnet-ef 10.0.9` et `dotnet-reportgenerator-globaltool 5.5.10`. Le manifeste enregistre leur version exacte afin que le développeur et la CI restaurent le même outil.

Ensuite, n’importe quelle machine peut exécuter :

```bash
dotnet tool restore
```

Puis :

```bash
dotnet ef --version
dotnet reportgenerator --help
```

Le manifeste doit être ajouté à Git.

---

# 8. Pourquoi fixer les versions des outils ?

Sans version enregistrée :

```text
Lundi
→ installation de ReportGenerator 5.5.10

Six mois plus tard
→ installation d’une autre version
```

Le résultat pourrait changer alors que le code du dépôt n’a pas changé.

Une CI doit limiter les variables extérieures.

```text
Même commit
+
mêmes dépendances
+
mêmes outils
+
même SDK acceptable
=
résultat aussi reproductible que possible
```

La reproductibilité parfaite est difficile, mais chaque version explicitement contrôlée réduit l’incertitude.

---

# 9. Vérifier `coverlet.collector`

La commande :

```bash
dotnet test \
    --collect:"XPlat Code Coverage"
```

utilise généralement `coverlet.collector`.

Vérifie que les deux projets de tests possèdent une référence de ce type :

```xml
<PackageReference
    Include="coverlet.collector"
    Version="10.0.1">

  <PrivateAssets>all</PrivateAssets>

  <IncludeAssets>
    runtime;
    build;
    native;
    contentfiles;
    analyzers;
    buildtransitive
  </IncludeAssets>
</PackageReference>
```

Au besoin :

```bash
dotnet add \
    MiniHelpDesk.Tests/MiniHelpDesk.Tests.csproj \
    package coverlet.collector \
    --version 10.0.1
```

```bash
dotnet add \
    MiniHelpDesk.IntegrationTests/MiniHelpDesk.IntegrationTests.csproj \
    package coverlet.collector \
    --version 10.0.1
```

Coverlet collecte notamment la couverture des lignes, branches et méthodes, puis peut produire un fichier Cobertura exploitable par ReportGenerator.

---

# 10. Créer des fichiers de verrouillage NuGet

Les fichiers projet indiquent souvent des versions directes :

```xml
<PackageReference
    Include="bunit"
    Version="..." />
```

Mais un package peut lui-même dépendre d’autres packages.

Le résultat complet forme un graphe :

```text
MiniHelpDesk.Tests
├── bUnit
│   ├── dépendance A
│   └── dépendance B
├── xUnit
└── coverlet.collector
```

Nous allons enregistrer les versions réellement résolues dans des fichiers :

```text
packages.lock.json
```

Crée à la racine :

```text
Directory.Build.props
```

Ajoute :

```xml
<Project>
  <PropertyGroup>
    <RestorePackagesWithLockFile>
      true
    </RestorePackagesWithLockFile>

    <DisableImplicitNuGetFallbackFolder>
      true
    </DisableImplicitNuGetFallbackFolder>
  </PropertyGroup>
</Project>
```

Puis exécute :

```bash
dotnet restore \
    MiniHelpDesk.sln \
    --force-evaluate
```

Chaque projet utilisant des packages peut recevoir son propre :

```text
packages.lock.json
```

Ajoute ces fichiers à Git.

Le mode verrouillé impose que la restauration corresponde au lock file et échoue lorsqu’une modification des dépendances nécessiterait sa régénération.

---

# 11. Mettre à jour un package correctement

Lorsque tu modifies volontairement une version de package, exécute :

```bash
dotnet restore \
    MiniHelpDesk.sln \
    --force-evaluate
```

Examine les changements de :

```text
packages.lock.json
```

Puis ajoute-les au commit.

En CI, nous utiliserons :

```bash
dotnet restore \
    MiniHelpDesk.sln \
    --locked-mode
```

La CI n’a pas le droit de corriger automatiquement le lock file.

Elle doit échouer et signaler que le dépôt est incohérent.

```text
Fichier projet modifié
+
lock file oublié
=
échec de la CI
```

C’est exactement le comportement recherché.

---

# 12. Préparer `.gitignore`

Ajoute à `.gitignore` :

```gitignore
# Résultats locaux
TestResults/
CoverageReport/
artifacts/

# Cache NuGet local à la CI
.nuget/packages/

# Base de développement locale
minihelpdesk.db
minihelpdesk.db-shm
minihelpdesk.db-wal
```

N’ignore surtout pas :

```text
packages.lock.json
global.json
.config/dotnet-tools.json
.github/workflows/ci.yml
Migrations/
```

Ces fichiers participent à la reproductibilité et à l’évolution contrôlée du projet.

---

# 13. Formater le code avant d’activer la vérification

La CI utilisera :

```bash
dotnet format \
    MiniHelpDesk.sln \
    --verify-no-changes
```

Cette commande ne corrige rien lorsqu’elle reçoit :

```text
--verify-no-changes
```

Elle vérifie seulement si une correction serait nécessaire et renvoie un code d’échec dans ce cas.

Avant d’ajouter la règle à la CI, exécute localement :

```bash
dotnet format MiniHelpDesk.sln
```

Puis vérifie :

```bash
git diff
```

Examine et commit les changements.

Ensuite seulement, vérifie :

```bash
dotnet format \
    MiniHelpDesk.sln \
    --verify-no-changes \
    --no-restore
```

Le contrôle doit réussir localement.

---

# 14. Créer le fichier du workflow

À la racine du dépôt, crée :

```text
.github/workflows/ci.yml
```

Commence par :

```yaml
name: MiniHelpDesk CI
```

Cette valeur sera affichée dans l’onglet GitHub Actions.

Le nom doit décrire le workflow complet, pas seulement une commande précise.

---

# 15. Définir les événements

Ajoute :

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

Le workflow s’exécutera :

```text
lors d’un push sur main ;

lorsqu’une pull request cible main ;

lorsqu’un utilisateur le déclenche manuellement.
```

Les filtres `branches` de `pull_request` portent sur la branche ciblée par la pull request. GitHub déclenche normalement cet événement lors de l’ouverture, de la réouverture ou de la mise à jour de la branche source.

Si ta branche principale s’appelle :

```text
master
```

remplace `main`.

---

# 16. Pourquoi tester les pull requests ?

Une pull request propose d’intégrer une branche dans une autre.

```text
feature/realtime-improvements
        ↓ pull request
main
```

Nous voulons connaître le résultat avant la fusion :

```text
La branche compile-t-elle ?

Les tests passent-ils ?

La migration manque-t-elle ?

Le formatage est-il correct ?
```

Le workflow produit un **status check** visible dans la pull request.

```text
Build, test and coverage
✓ Passed
```

ou :

```text
Build, test and coverage
✗ Failed
```

Les status checks indiquent l’état des processus externes comme la CI pour chaque commit et chaque pull request.

---

# 17. Donner le minimum de permissions

Ajoute :

```yaml
permissions:
  contents: read
```

GitHub crée automatiquement un jeton temporaire :

```text
GITHUB_TOKEN
```

pour chaque exécution.

Notre CI doit seulement lire le dépôt.

Elle n’a pas besoin de :

* modifier des issues ;
* publier un package ;
* créer une release ;
* écrire dans le dépôt ;
* modifier une pull request.

GitHub recommande de limiter `GITHUB_TOKEN` aux permissions minimales nécessaires. `contents: read` suffit ici pour récupérer le code.

---

# 18. Annuler les exécutions devenues inutiles

Ajoute :

```yaml
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Imaginons trois pushes rapides :

```text
Commit A
Commit B
Commit C
```

Lorsque C arrive, les résultats d’A et de B ne sont généralement plus prioritaires pour cette branche.

La configuration de concurrence regroupe les exécutions du même workflow et de la même référence, puis annule l’ancienne exécution encore active.

Cela économise :

* du temps ;
* des runners ;
* des minutes facturables éventuelles ;
* de l’attention humaine.

---

# 19. Définir les variables d’environnement

Ajoute :

```yaml
env:
  DOTNET_NOLOGO: true
  DOTNET_CLI_TELEMETRY_OPTOUT: true
  NUGET_XMLDOC_MODE: skip

  NUGET_PACKAGES:
    ${{ github.workspace }}/.nuget/packages
```

Ces variables seront disponibles dans les étapes du workflow.

`github.workspace` représente le dossier de travail du dépôt sur le runner.

Nous plaçons le cache NuGet dans le workspace afin que sa localisation soit explicite et compatible avec la mise en cache de `setup-dotnet`.

GitHub permet de définir des variables avec `env` au niveau du workflow, du job ou d’une étape.

---

# 20. Créer le job principal

Ajoute :

```yaml
jobs:
  ci:
    name: Build, test and coverage

    runs-on: ubuntu-latest

    timeout-minutes: 20
```

L’identifiant interne du job est :

```text
ci
```

Son nom visible est :

```text
Build, test and coverage
```

Il s’exécutera sur un runner Linux fourni par GitHub :

```text
ubuntu-latest
```

Le timeout évite qu’un processus bloqué ne monopolise indéfiniment la machine.

---

# 21. Pourquoi commencer avec Linux ?

Notre application cible .NET 10, ASP.NET Core et SQLite.

Ces technologies fonctionnent sur Linux.

Utiliser Linux dans la CI permet aussi de détecter certains problèmes masqués sur Windows :

```text
différence de casse des noms de fichiers ;

séparateurs de chemins ;

scripts dépendant de PowerShell classique ;

fichiers renommés seulement par la casse.
```

Exemple :

```text
TicketCard.razor
```

et :

```text
ticketcard.razor
```

peuvent être traités différemment selon le système de fichiers.

Une application multiplateforme doit idéalement être compilée régulièrement sur une plateforme autre que la machine principale du développeur.

---

# 22. Récupérer le dépôt

Première étape :

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v6
```

Le runner commence presque vide.

Cette action place le commit concerné dans :

```text
github.workspace
```

Sans elle, les commandes suivantes ne trouveraient pas :

```text
MiniHelpDesk.sln
```

`actions/checkout` récupère par défaut le commit ou la référence ayant déclenché le workflow.

---

# 23. Installer .NET 10

Ajoute :

```yaml
- name: Setup .NET
  uses: actions/setup-dotnet@v5
  with:
    dotnet-version: '10.0.x'

    cache: true

    cache-dependency-path:
      '**/packages.lock.json'
```

La valeur :

```text
10.0.x
```

demande la dernière version disponible du SDK .NET 10 dans cette gamme.

`global.json` contrôle ensuite la sélection acceptable du SDK pour les commandes.

L’action `setup-dotnet` peut également mettre en cache le dossier global des packages NuGet. Cette mise en cache utilise le contenu des `packages.lock.json` pour construire sa clé ; sans lock file, l’action échoue lorsque `cache: true` est activé.

---

# 24. Cache et restauration ne sont pas synonymes

Le cache peut déjà contenir des packages.

Mais nous exécutons tout de même :

```bash
dotnet restore
```

Le cache répond à :

> Le fichier du package est-il déjà disponible localement ?

La restauration répond à :

> Quelles dépendances ce projet doit-il utiliser et ses fichiers générés sont-ils à jour ?

```text
Cache
→ optimisation

Restore
→ étape fonctionnelle obligatoire
```

Une absence de cache doit ralentir la CI, pas la casser.

---

# 25. Afficher les informations .NET

Ajoute :

```yaml
- name: Display .NET information
  run: dotnet --info
```

Cette étape n’est pas indispensable au fonctionnement.

Elle rend toutefois les logs plus utiles.

En cas de différence entre une machine locale et la CI, nous pourrons voir :

* le SDK sélectionné ;
* le runtime ;
* le système d’exploitation ;
* l’architecture ;
* le chemin d’installation.

Un diagnostic commence souvent par :

```text
Quelle version a réellement exécuté la commande ?
```

---

# 26. Restaurer les outils locaux

Ajoute :

```yaml
- name: Restore local tools
  run: dotnet tool restore
```

Cette commande lit :

```text
.config/dotnet-tools.json
```

et rend disponibles :

```text
dotnet ef
dotnet reportgenerator
```

La CI ne décide donc pas elle-même de leur version.

Le dépôt contient cette décision.

---

# 27. Restaurer les packages en mode verrouillé

Ajoute :

```yaml
- name: Restore NuGet packages
  run: >
    dotnet restore
    MiniHelpDesk.sln
    --locked-mode
```

Le caractère YAML :

```yaml
>
```

transforme les lignes suivantes en une seule commande séparée par des espaces.

La commande réellement exécutée ressemble à :

```bash
dotnet restore MiniHelpDesk.sln --locked-mode
```

Si un `.csproj` et son `packages.lock.json` ne correspondent plus, le workflow échoue.

La CI ne modifie jamais les lock files.

---

# 28. Vérifier le formatage

Ajoute :

```yaml
- name: Verify formatting
  run: >
    dotnet format
    MiniHelpDesk.sln
    --verify-no-changes
    --no-restore
```

Nous utilisons :

```text
--no-restore
```

car la restauration vient déjà d’être effectuée.

Nous évitons ainsi de répéter implicitement le même travail.

Si un fichier nécessite une correction, la commande renvoie un code différent de zéro.

Dans un shell, ce code signifie :

```text
l’étape a échoué
```

GitHub marque alors le job comme échoué et n’exécute normalement pas les étapes ordinaires suivantes.

---

# 29. Compiler en Release

Ajoute :

```yaml
- name: Build solution
  run: >
    dotnet build
    MiniHelpDesk.sln
    --configuration Release
    --no-restore
```

Nous compilons explicitement :

```text
Release
```

Une compilation Release peut révéler des différences ou avertissements qui ne sont pas visibles dans le même contexte Debug.

Nous utilisons de nouveau :

```text
--no-restore
```

GitHub recommande la séquence explicite :

```text
dotnet restore
dotnet build --no-restore
dotnet test --no-build
```

pour éviter de répéter inutilement les opérations.

---

# 30. Transformer les avertissements en erreurs ?

Il est possible d’ajouter :

```yaml
-p:TreatWarningsAsErrors=true
```

à la compilation :

```yaml
- name: Build solution
  run: >
    dotnet build
    MiniHelpDesk.sln
    --configuration Release
    --no-restore
    -p:TreatWarningsAsErrors=true
```

Cette politique peut être utile :

```text
Avertissement nouveau
→ CI rouge
→ correction obligatoire
```

Mais il faut l’activer consciemment.

Certaines dépendances ou certains fichiers générés peuvent produire des avertissements hors de notre contrôle.

Pour commencer, conserve la compilation normale.

Une fois les avertissements existants corrigés, la politique peut être ajoutée dans :

```text
Directory.Build.props
```

afin qu’elle s’applique localement et dans la CI, plutôt qu’uniquement sur GitHub.

---

# 31. Vérifier les migrations EF Core

Ajoute :

```yaml
- name: Check EF Core migrations
  run: >
    dotnet ef migrations
    has-pending-model-changes
    --project MiniHelpDesk/MiniHelpDesk.csproj
    --startup-project
    MiniHelpDesk/MiniHelpDesk.csproj
    --configuration Release
    --no-build
```

Cette commande compare :

```text
le modèle EF Core actuel
```

avec :

```text
le snapshot de la dernière migration
```

Si un développeur ajoute :

```csharp
public string Category { get; set; } = "";
```

mais oublie :

```bash
dotnet ef migrations add AddTicketCategory
```

la CI échoue.

La commande `dotnet ef migrations has-pending-model-changes` existe précisément pour détecter ce cas et Microsoft recommande son utilisation avant le déploiement, notamment dans une pipeline CI/CD.

---

# 32. Pourquoi ne pas exécuter `database update` dans la CI ?

Notre objectif actuel est de vérifier :

```text
Une migration manque-t-elle ?
```

Nous ne voulons pas modifier la base de développement ou une base distante.

Les tests d’intégration créent déjà leur propre base SQLite temporaire.

La pipeline ne doit jamais utiliser :

```text
minihelpdesk.db
```

comme base partagée entre les exécutions.

Pour tester un script de migration complet, nous pourrions plus tard :

1. créer une base temporaire ;
2. appliquer toutes les migrations ;
3. lancer un test ;
4. détruire cette base.

Mais cette opération doit être explicitement isolée.

---

# 33. Exécuter les tests et collecter la couverture

Ajoute :

```yaml
- name: Test with coverage
  run: >
    dotnet test
    MiniHelpDesk.sln
    --configuration Release
    --no-build
    --logger
    "trx;LogFilePrefix=test-results"
    --results-directory
    "${{ github.workspace }}/TestResults"
    --collect:"XPlat Code Coverage"
```

Cette commande demande plusieurs résultats.

```text
Exécution des tests
+
fichiers TRX
+
fichiers Cobertura
```

`dotnet test` compile normalement avant d’exécuter les tests, mais nous utilisons `--no-build` parce que la compilation Release vient déjà de réussir. Sous .NET 10, `dotnet test` peut utiliser VSTest ou Microsoft Testing Platform ; VSTest reste le choix par défaut lorsqu’aucun autre runner n’est configuré dans `global.json`.

---

# 34. Le fichier TRX

TRX est un format de résultat de test.

Il contient notamment :

```text
le nom des tests ;

leur durée ;

leur statut ;

les messages d’erreur ;

les stack traces.
```

Notre commande place les fichiers dans :

```text
TestResults
```

Ils restent utiles même lorsque le test échoue.

Nous les téléverserons donc avec :

```yaml
if: ${{ always() }}
```

---

# 35. Le fichier Cobertura

Chaque projet de tests peut produire un fichier :

```text
coverage.cobertura.xml
```

Il contient des mesures comme :

```text
couverture des lignes ;

couverture des branches ;

couverture des méthodes.
```

Le XML est destiné aux outils.

Il n’est pas très agréable à lire directement.

Nous utiliserons ReportGenerator pour créer un rapport HTML. Microsoft présente Coverlet pour la collecte Cobertura et ReportGenerator pour la transformation en rapport lisible.

---

# 36. Générer le rapport HTML

Ajoute :

```yaml
- name: Generate coverage report
  if: ${{ always() }}

  shell: bash

  run: |
    if find TestResults \
        -name coverage.cobertura.xml \
        -print -quit \
        | grep -q .;
    then
      dotnet reportgenerator \
        "-reports:${{ github.workspace }}/TestResults/**/coverage.cobertura.xml" \
        "-targetdir:${{ github.workspace }}/CoverageReport" \
        "-reporttypes:Html;TextSummary"
    else
      echo "No coverage files were produced."
    fi
```

Cette étape s’exécute même si les tests ont échoué.

Elle vérifie d’abord qu’au moins un fichier de couverture existe.

Si oui, elle génère :

```text
CoverageReport
├── index.html
├── Summary.txt
├── fichiers HTML par assembly
└── ressources du rapport
```

Le rapport HTML permet de parcourir le code et de voir quelles lignes ont ou non été exécutées.

---

# 37. Ajouter le résumé à la page du job

Ajoute :

```yaml
- name: Add coverage summary
  if: ${{ always() }}

  shell: bash

  run: |
    if [ -f CoverageReport/Summary.txt ]; then
      echo "## Code coverage" \
        >> "$GITHUB_STEP_SUMMARY"

      cat CoverageReport/Summary.txt \
        >> "$GITHUB_STEP_SUMMARY"
    fi
```

GitHub fournit :

```text
GITHUB_STEP_SUMMARY
```

comme fichier spécial.

Le texte Markdown ajouté à ce fichier apparaît directement sur la page récapitulative du job.

Nous évitons ainsi d’ouvrir tous les logs pour connaître les grandes lignes de la couverture.

---

# 38. Conserver les résultats de tests

Ajoute :

```yaml
- name: Upload test results
  if: ${{ always() }}

  uses: actions/upload-artifact@v4

  with:
    name: test-results

    path: TestResults

    if-no-files-found: warn

    retention-days: 14
```

Un **artifact** GitHub Actions est un ensemble de fichiers conservé après l’exécution du job.

Nous pourrons télécharger :

```text
test-results
```

depuis la page de l’exécution.

GitHub recommande notamment les artifacts pour conserver les résultats de tests, logs, rapports de couverture et sorties de compilation. `upload-artifact@v4` permet aussi de définir une durée de conservation.

---

# 39. Conserver le rapport de couverture

Ajoute :

```yaml
- name: Upload coverage report
  if: ${{ always() }}

  uses: actions/upload-artifact@v4

  with:
    name: coverage-report

    path: CoverageReport

    if-no-files-found: ignore

    retention-days: 14
```

Après téléchargement, ouvre :

```text
index.html
```

dans le dossier du rapport.

Les artifacts ne sont pas destinés à remplacer Git.

Nous ne commitons pas les rapports générés à chaque exécution.

```text
Code source
→ Git

Résultats d’une exécution
→ artifact GitHub Actions
```

---

# 40. Le workflow complet

![Pipeline CI .NET complète de MiniHelpDesk](ressources/pipeline-ci-dotnet.png)

Le fichier final :

```yaml
name: MiniHelpDesk CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  DOTNET_NOLOGO: true
  DOTNET_CLI_TELEMETRY_OPTOUT: true
  NUGET_XMLDOC_MODE: skip

  NUGET_PACKAGES:
    ${{ github.workspace }}/.nuget/packages

jobs:
  ci:
    name: Build, test and coverage

    runs-on: ubuntu-latest

    timeout-minutes: 20

    steps:
      - name: Checkout repository
        uses: actions/checkout@v6

      - name: Setup .NET
        uses: actions/setup-dotnet@v5
        with:
          dotnet-version: '10.0.x'
          cache: true

          cache-dependency-path:
            '**/packages.lock.json'

      - name: Display .NET information
        run: dotnet --info

      - name: Restore local tools
        run: dotnet tool restore

      - name: Restore NuGet packages
        run: >
          dotnet restore
          MiniHelpDesk.sln
          --locked-mode

      - name: Verify formatting
        run: >
          dotnet format
          MiniHelpDesk.sln
          --verify-no-changes
          --no-restore

      - name: Build solution
        run: >
          dotnet build
          MiniHelpDesk.sln
          --configuration Release
          --no-restore

      - name: Check EF Core migrations
        run: >
          dotnet ef migrations
          has-pending-model-changes
          --project
          MiniHelpDesk/MiniHelpDesk.csproj
          --startup-project
          MiniHelpDesk/MiniHelpDesk.csproj
          --configuration Release
          --no-build

      - name: Test with coverage
        run: >
          dotnet test
          MiniHelpDesk.sln
          --configuration Release
          --no-build
          --logger
          "trx;LogFilePrefix=test-results"
          --results-directory
          "${{ github.workspace }}/TestResults"
          --collect:"XPlat Code Coverage"

      - name: Generate coverage report
        if: ${{ always() }}
        shell: bash

        run: |
          if find TestResults \
              -name coverage.cobertura.xml \
              -print -quit \
              | grep -q .;
          then
            dotnet reportgenerator \
              "-reports:${{ github.workspace }}/TestResults/**/coverage.cobertura.xml" \
              "-targetdir:${{ github.workspace }}/CoverageReport" \
              "-reporttypes:Html;TextSummary"
          else
            echo "No coverage files were produced."
          fi

      - name: Add coverage summary
        if: ${{ always() }}
        shell: bash

        run: |
          if [ -f CoverageReport/Summary.txt ]; then
            echo "## Code coverage" \
              >> "$GITHUB_STEP_SUMMARY"

            cat CoverageReport/Summary.txt \
              >> "$GITHUB_STEP_SUMMARY"
          fi

      - name: Upload test results
        if: ${{ always() }}
        uses: actions/upload-artifact@v4

        with:
          name: test-results
          path: TestResults
          if-no-files-found: warn
          retention-days: 14

      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4

        with:
          name: coverage-report
          path: CoverageReport
          if-no-files-found: ignore
          retention-days: 14
```

---

# 41. Vérifier le YAML avant le push

YAML dépend fortement de l’indentation.

Cette structure est correcte :

```yaml
jobs:
  ci:
    steps:
      - name: Build
        run: dotnet build
```

Celle-ci ne l’est pas :

```yaml
jobs:
ci:
steps:
- name: Build
```

Utilise des espaces, pas des tabulations.

Les chaînes contenant certains caractères particuliers peuvent être entourées de guillemets.

GitHub signale un fichier de workflow invalide, mais l’échec arrive après le push. Il est donc utile que l’éditeur fournisse une validation YAML.

---

# 42. Exécuter toute la procédure localement

Avant de pousser :

```bash
dotnet tool restore
```

```bash
dotnet restore \
    MiniHelpDesk.sln \
    --locked-mode
```

```bash
dotnet format \
    MiniHelpDesk.sln \
    --verify-no-changes \
    --no-restore
```

```bash
dotnet build \
    MiniHelpDesk.sln \
    --configuration Release \
    --no-restore
```

```bash
dotnet ef migrations \
    has-pending-model-changes \
    --project \
    MiniHelpDesk/MiniHelpDesk.csproj \
    --startup-project \
    MiniHelpDesk/MiniHelpDesk.csproj \
    --configuration Release \
    --no-build
```

```bash
dotnet test \
    MiniHelpDesk.sln \
    --configuration Release \
    --no-build
```

La CI ne doit pas être le premier endroit où ces commandes sont découvertes.

---

# 43. Ajouter les fichiers à Git

Vérifie :

```bash
git status
```

Tu dois retrouver notamment :

```text
global.json

Directory.Build.props

.config/dotnet-tools.json

packages.lock.json
dans les projets concernés

.github/workflows/ci.yml
```

Puis :

```bash
git add .
```

```bash
git commit \
    -m "Add continuous integration workflow"
```

Et :

```bash
git push
```

---

# 44. Lire la première exécution

Dans GitHub :

```text
Repository
→ Actions
→ MiniHelpDesk CI
→ exécution la plus récente
```

Le job affiche chaque étape :

```text
Checkout repository

Setup .NET

Display .NET information

Restore local tools

Restore NuGet packages

Verify formatting

Build solution

Check EF Core migrations

Test with coverage

Generate coverage report

Upload test results

Upload coverage report
```

En cas d’échec, ouvre l’étape rouge.

Les logs GitHub permettent d’identifier la step fautive, sa durée et sa sortie complète.

---

# 45. Comprendre la propagation d’un échec

Une commande shell retourne un code.

Convention habituelle :

```text
0
→ réussite

autre valeur
→ échec
```

Exemple :

```text
dotnet test
→ un test échoue
→ code différent de zéro
→ step rouge
→ job rouge
→ workflow rouge
```

Les étapes suivantes sont normalement ignorées.

Nos uploads utilisent cependant :

```yaml
if: ${{ always() }}
```

Ils peuvent donc encore récupérer les diagnostics produits avant l’échec.

C’est particulièrement utile lorsqu’un test échoue seulement sur le runner.

---

# 46. Tester volontairement la protection

Modifie temporairement un test :

```csharp
Assert.Equal(
    TicketOperationResult.Succeeded,
    result);
```

alors que le résultat réel attendu est :

```csharp
TicketOperationResult.Forbidden
```

Pousse cette modification dans une branche.

La CI doit échouer à :

```text
Test with coverage
```

Corrige ensuite l’assertion.

Le nouveau push déclenche une nouvelle exécution.

Cette expérience confirme que le workflow ne se contente pas d’être décoratif.

---

# 47. Tester l’oubli d’une migration

Ajoute temporairement à `Ticket` :

```csharp
public string Category { get; set; } = "";
```

Compile localement sans créer de migration.

La step :

```text
Check EF Core migrations
```

doit échouer.

Retire ensuite la propriété, ou crée correctement la migration :

```bash
dotnet ef migrations add \
    AddTicketCategory \
    --project \
    MiniHelpDesk/MiniHelpDesk.csproj \
    --startup-project \
    MiniHelpDesk/MiniHelpDesk.csproj
```

Ce contrôle protège une erreur particulièrement désagréable :

```text
Le code attend une colonne
mais
la base déployée ne sait pas la créer.
```

---

# 48. Protéger la branche principale

Une CI informative peut afficher un échec tout en permettant quand même la fusion.

Pour la transformer en véritable garde-fou, configure une règle de branche ou un ruleset.

Dans GitHub, selon l’interface disponible :

```text
Repository
→ Settings
→ Rules
→ Rulesets
```

ou :

```text
Repository
→ Settings
→ Branches
```

Crée une règle visant :

```text
main
```

Active :

```text
Require a pull request before merging

Require status checks to pass
```

Sélectionne le check :

```text
Build, test and coverage
```

Les règles de protection peuvent empêcher la fusion tant que les status checks requis n’ont pas réussi. GitHub recommande aussi des noms de jobs uniques pour éviter des checks ambigus.

---

# 49. Le nom du job devient une interface

Nous avons écrit :

```yaml
name: Build, test and coverage
```

Ce nom peut devenir un check obligatoire de la branche.

Le renommer plus tard en :

```text
CI Validation
```

peut nécessiter de mettre à jour la règle GitHub.

Il faut donc traiter le nom d’un job requis comme une petite interface publique de l’automatisation.

Évite aussi d’utiliser le même nom de job dans plusieurs workflows, car GitHub pourrait présenter des checks difficiles à distinguer.

---

# 50. Sécurité des actions utilisées

Une ligne comme :

```yaml
uses: some-owner/some-action@v1
```

exécute du code provenant d’un autre dépôt.

Nous devons donc choisir les actions avec soin.

Notre workflow utilise uniquement des actions officielles GitHub :

```text
actions/checkout

actions/setup-dotnet

actions/upload-artifact
```

Pour un niveau de protection supérieur, GitHub recommande de verrouiller une action sur le SHA complet d’un commit, car un tag comme `v6` peut théoriquement être déplacé alors qu’un SHA complet est immuable.

Exemple conceptuel :

```yaml
uses: actions/checkout@<SHA_COMPLET>
```

Pour un cours, les tags majeurs rendent la configuration plus lisible.

Dans un dépôt sensible, une politique d’organisation peut imposer des SHA complets, souvent mis à jour automatiquement par Dependabot.

---

# 51. Ne pas utiliser `pull_request_target` pour compiler le code proposé

Notre workflow utilise :

```yaml
pull_request:
```

Ne le remplace pas sans réflexion par :

```yaml
pull_request_target:
```

`pull_request_target` s’exécute avec le contexte de confiance de la branche cible et peut recevoir des permissions ou secrets plus élevés.

Récupérer puis exécuter du code non fiable dans ce contexte peut compromettre le dépôt.

GitHub recommande d’éviter `pull_request_target` lorsqu’un workflow doit checkout et exécuter le contenu non fiable d’une pull request.

Pour compiler et tester du code proposé :

```yaml
pull_request:
```

est le choix naturel.

---

# 52. Ne pas injecter directement des textes non fiables dans le shell

Un titre de pull request, un nom de branche ou un commentaire peut contenir des caractères interprétés par le shell.

Cette construction est dangereuse :

```yaml
run: echo "${{ github.event.pull_request.title }}"
```

Un attaquant peut contrôler une partie de cette valeur.

Il vaut mieux transmettre la donnée par une variable d’environnement, puis laisser le shell lire cette variable comme une valeur.

GitHub considère les données provenant de nombreux champs du contexte comme potentiellement non fiables et avertit contre les injections de scripts.

Notre workflow actuel n’insère aucune donnée utilisateur dans ses commandes.

---

# 53. Les secrets n’ont rien à faire dans cette CI

Notre job :

* compile ;
* teste ;
* lit une base SQLite en mémoire ;
* ne déploie rien ;
* ne contacte aucune ressource privée.

Il n’a donc besoin d’aucun secret applicatif.

Nous ne devons pas ajouter :

```yaml
env:
  DATABASE_PASSWORD: ...
```

ou :

```yaml
env:
  PRIVATE_API_KEY: ...
```

Les tests doivent utiliser des dépendances locales et contrôlées.

Les secrets deviendront pertinents lors du déploiement, mais nous chercherons alors à utiliser une identité fédérée comme OIDC plutôt qu’un mot de passe permanent lorsque la plateforme le permet.

---

# 54. Une CI doit partir d’un environnement propre

Sur un ordinateur de développement, plusieurs éléments peuvent masquer un problème :

```text
package déjà présent dans le cache ;

outil installé globalement ;

ancienne compilation dans bin ;

fichier de base déjà créé ;

variable d’environnement oubliée ;

SDK supplémentaire installé.
```

Le runner GitHub démarre dans un environnement bien plus propre.

C’est pourquoi cette phrase apparaît souvent :

> Ça fonctionne sur ma machine.

La CI répond poliment :

> Fascinant. Voyons si cela fonctionne sur une autre.

---

# 55. Ajouter un badge au README

Une fois le workflow fonctionnel, GitHub peut générer un badge de statut.

Dans GitHub :

```text
Actions
→ MiniHelpDesk CI
→ menu du workflow
→ Create status badge
```

Ajoute le Markdown fourni dans :

```text
README.md
```

Le badge indique par exemple :

```text
MiniHelpDesk CI — passing
```

GitHub permet de générer ce badge depuis l’interface du workflow ou à partir du nom de son fichier.

Le badge est informatif.

Il ne remplace pas la protection de branche.

---

# 56. Ajouter une matrice multiplateforme

Notre workflow principal utilise Linux.

Nous pourrions aussi tester plusieurs systèmes :

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest
      - macos-latest

runs-on: ${{ matrix.os }}
```

GitHub créerait trois exécutions du job.

```text
Linux
Windows
macOS
```

Cette stratégie augmente la confiance multiplateforme, mais aussi :

* la durée totale consommée ;
* le nombre d’artifacts ;
* la complexité des scripts ;
* le coût éventuel.

Pour une application serveur destinée à Linux, une CI Linux unique peut être suffisante au début.

Une matrice devient pertinente si nous affirmons officiellement que la procédure de développement ou de build fonctionne sur plusieurs systèmes.

`setup-dotnet` prend en charge les stratégies de matrice et l’installation de différentes versions du SDK.

---

# 57. Plusieurs jobs ou un seul ?

Notre workflow utilise un seul job :

```text
Build, test and coverage
```

Avantages :

* une seule restauration ;
* une seule compilation ;
* les fichiers restent disponibles ;
* le workflow est facile à lire.

Nous pourrions séparer :

```text
quality
tests
publish
```

Mais chaque job démarre dans un environnement indépendant.

Il faudrait donc :

* refaire le checkout ;
* réinstaller .NET ;
* restaurer les dépendances ;
* ou partager des artifacts.

La séparation est utile lorsque :

* les jobs peuvent fonctionner en parallèle ;
* leurs responsabilités sont clairement distinctes ;
* leurs permissions diffèrent ;
* l’un dépend des résultats d’un autre.

Pour notre première CI, un job unique constitue une bonne base.

---

# 58. Pourquoi la couverture ne bloque-t-elle pas encore la CI ?

Nous générons un rapport, mais nous n’imposons aucun seuil.

Une couverture de :

```text
42 %
```

n’échoue pas automatiquement.

Un seuil pourrait être :

```text
80 % de lignes
70 % de branches
```

Mais un nombre arbitraire peut produire de mauvais comportements :

```text
tests superficiels uniquement
pour gagner des pourcentages ;

tests de getters sans intérêt ;

ignorance des scénarios de sécurité importants.
```

Nous utiliserons d’abord la couverture comme instrument d’observation.

Après avoir établi une base réaliste, nous pourrons imposer un seuil empêchant une diminution importante.

---

# 59. Tests instables et CI

Un test qui réussit parfois et échoue parfois est appelé :

```text
flaky test
```

Causes fréquentes :

* dépendance à l’heure ;
* ordre d’exécution ;
* port réseau partagé ;
* temporisation fixe ;
* données globales mutables ;
* concurrence mal contrôlée ;
* service externe instable.

Il ne faut pas résoudre systématiquement ce problème avec :

```text
Relancer jusqu’à ce que cela passe.
```

Une relance automatique peut masquer une vraie course critique.

La bonne réponse consiste à identifier la dépendance non déterministe et à isoler le test.

Notre architecture utilise déjà :

* SQLite en mémoire ;
* fakes ;
* IDs et utilisateurs préparés ;
* aucune API Internet ;
* `WaitForAssertion` plutôt que `Task.Delay`.

Ces choix rendent les tests plus stables.

---

# 60. Ce que la CI ne vérifie pas encore

Notre pipeline ne vérifie pas encore :

```text
un véritable navigateur ;

le comportement JavaScript ;

la reconnexion SignalR réelle ;

les performances ;

l’accessibilité complète ;

les vulnérabilités avec CodeQL ;

les packages vulnérables ;

le déploiement ;

le démarrage de l’application publiée ;

les migrations sur une copie d’une vraie base.
```

Une CI évolue progressivement.

Nous avons commencé par les garanties les plus fondamentales :

```text
restauration reproductible ;

formatage ;

compilation ;

migrations présentes ;

tests automatisés ;

rapport de couverture.
```

---

# 61. Le trajet complet d’une pull request

![Trajet d’une pull request protégée par la CI](ressources/trajet-pull-request-ci.png)

Un développeur crée une branche :

```text
feature/ticket-category
```

Il ajoute une propriété et sa migration.

Il pousse la branche et ouvre une pull request vers `main`.

GitHub déclenche :

```text
MiniHelpDesk CI
```

Le runner récupère le commit.

Il sélectionne .NET 10.

Il restaure les outils et packages verrouillés.

Il vérifie le formatage.

Il compile la solution en Release.

Il compare le modèle EF Core aux migrations.

Il exécute les tests.

Il produit les résultats et la couverture.

Le job réussit.

La règle de branche autorise alors la fusion.

```text
Branche de travail
        ↓
Pull request
        ↓
CI verte
        ↓
Revue humaine
        ↓
Fusion dans main
```

La CI ne remplace pas la revue humaine.

Elle retire simplement une partie des vérifications répétitives de ses épaules.

---

# 62. La nouvelle architecture de développement

```text
DÉVELOPPEUR

Modifie le code
    ↓
Exécute les tests localement
    ↓
Commit
    ↓
Push
```

```text
GITHUB

Déclenche le workflow
    ↓
Runner propre
    ↓
Restore
    ↓
Format
    ↓
Build Release
    ↓
Check migrations
    ↓
Tests
    ↓
Coverage
    ↓
Status check
```

```text
DÉPÔT PROTÉGÉ

Échec
→ fusion bloquée

Succès
→ revue et fusion possibles
```

---

# 63. Ce qu’il faut retenir

L’intégration continue exécute automatiquement les contrôles du projet à chaque modification importante.

Un workflow GitHub Actions est un fichier YAML placé dans :

```text
.github/workflows
```

Un événement déclenche le workflow.

Un workflow contient des jobs.

Un job s’exécute sur un runner.

Un job contient des steps.

```yaml
uses:
```

exécute une action réutilisable.

```yaml
run:
```

exécute une commande.

`global.json` contrôle la famille du SDK .NET utilisée.

Le manifeste :

```text
.config/dotnet-tools.json
```

verrouille les outils comme `dotnet-ef` et ReportGenerator.

Les fichiers :

```text
packages.lock.json
```

enregistrent les dépendances NuGet résolues.

La CI restaure avec :

```bash
dotnet restore --locked-mode
```

Elle compile explicitement en Release :

```bash
dotnet build \
    --configuration Release \
    --no-restore
```

Elle vérifie le formatage avec :

```bash
dotnet format \
    --verify-no-changes
```

Elle détecte une migration oubliée avec :

```bash
dotnet ef migrations \
    has-pending-model-changes
```

Elle exécute les tests et collecte la couverture avec :

```bash
dotnet test \
    --collect:"XPlat Code Coverage"
```

Les fichiers TRX et le rapport HTML sont conservés comme artifacts.

```yaml
if: ${{ always() }}
```

permet de téléverser les diagnostics même après un échec.

```yaml
permissions:
  contents: read
```

applique le principe du moindre privilège au jeton GitHub.

La protection de branche peut rendre le status check obligatoire avant une fusion.

Enfin, une CI ne remplace ni les tests manuels, ni la revue humaine, ni la sécurité du serveur.

Elle garantit simplement qu’aucune modification ne peut prétendre être saine sans repasser automatiquement par les mêmes contrôles.

La phrase essentielle du chapitre est :

> **Une pipeline CI transforme les commandes de vérification du projet en un contrat automatique : chaque commit doit pouvoir être restauré, compilé, testé et analysé depuis une machine propre avant d’être considéré comme intégrable.**
