# Cours 21 — Produire un artifact déployable et créer une pipeline CD sans secret Azure permanent

Notre pipeline actuelle vérifie le code :

```text
Restauration
    ↓
Formatage
    ↓
Compilation
    ↓
Vérification des migrations
    ↓
Tests
    ↓
Couverture
```

Mais le résultat disparaît avec le runner GitHub.

Nous n’avons encore rien que nous puissions prendre et déposer sur un serveur.

Nous allons désormais produire un **artifact de déploiement**.

```text
Commit Git
    ↓
Compilation et tests
    ↓
Artifact immuable
    ├── application publiée
    ├── composants WebAssembly
    ├── dépendances
    ├── bundle de migrations
    └── script de démarrage
```

Après validation humaine, un second job téléchargera exactement cet artifact et le déploiera dans Azure App Service.

```text
Artifact testé
    ↓
Approbation staging
    ↓
Authentification OIDC
    ↓
Déploiement Azure
    ↓
Migration de la base
    ↓
Démarrage
    ↓
Test de santé
```

Le principe essentiel sera :

> **Nous ne recompilons pas pendant le déploiement. Nous déployons exactement ce que la CI a construit et testé.**

---

# 1. Différence entre compilation et publication

La commande :

```bash
dotnet build
```

compile le projet pour le développement ou les tests.

Elle produit notamment des fichiers dans :

```text
bin/Release/net10.0
```

Mais cette sortie n’est pas nécessairement organisée comme un ensemble complet destiné à un serveur.

La commande :

```bash
dotnet publish
```

prépare l’application pour son hébergement.

Elle rassemble notamment :

```text
les assemblies de l’application ;
les dépendances NuGet ;
les fichiers .deps.json ;
les fichiers .runtimeconfig.json ;
les ressources statiques ;
les fichiers de configuration ;
les composants WebAssembly publiés.
```

La documentation .NET décrit précisément la sortie de `dotnet publish` comme l’ensemble officiellement prévu pour être déployé vers un système d’hébergement.

---

# 2. Framework-dependent ou self-contained

.NET propose deux stratégies principales.

## Publication dépendante du framework

```bash
dotnet publish \
    --configuration Release
```

L’artifact contient notre application et ses dépendances, mais suppose que le runtime .NET compatible existe sur le serveur.

```text
Artifact
+
runtime .NET déjà présent sur Azure
```

## Publication autonome

```bash
dotnet publish \
    --configuration Release \
    --runtime linux-x64 \
    --self-contained true
```

L’artifact contient également le runtime .NET nécessaire.

```text
Artifact
├── application
├── dépendances
└── runtime .NET
```

La publication autonome est plus volumineuse, mais dépend moins de la version installée sur l’hôte.

Pour notre premier App Service, nous utiliserons une publication dépendante du framework et sélectionnerons la pile .NET 10 dans Azure.

Le bundle de migrations sera en revanche autonome, afin de pouvoir s’exécuter sans installer le SDK EF Core sur le serveur.

---

# 3. Qu’est-ce qu’un artifact ?

Un artifact est une sortie produite par une exécution automatisée.

Exemples :

```text
un site publié ;
un fichier ZIP ;
une image de conteneur ;
un package NuGet ;
un rapport de couverture ;
un bundle de migrations.
```

Notre artifact sera un dossier :

```text
deployment
├── MiniHelpDesk.dll
├── MiniHelpDesk.deps.json
├── MiniHelpDesk.runtimeconfig.json
├── appsettings.json
├── appsettings.Staging.json
├── wwwroot
├── autres assemblies
├── efbundle
└── startup.sh
```

Il ne doit pas contenir :

```text
le code source complet ;
les projets de tests ;
les résultats de tests ;
la base de développement ;
des secrets ;
les dossiers obj.
```

---

# 4. Build once, deploy many

![Principe Build once deploy many avec un artifact immuable](ressources/build-once-deploy-many.png)

Imaginons cette mauvaise pipeline :

```text
Job CI
→ compile et teste le commit A

Job déploiement
→ récupère le dépôt
→ restaure à nouveau
→ recompile
→ déploie
```

Même si les deux jobs utilisent le même commit, plusieurs éléments peuvent différer :

```text
version d’un outil ;
configuration ;
packages restaurés ;
variable d’environnement ;
commande de publication ;
fichier généré.
```

Nous préférons :

```text
Job CI
→ compile
→ teste
→ publie
→ crée l’artifact

Job déploiement
→ télécharge l’artifact
→ déploie sans recompiler
```

C’est le principe :

```text
Build once
Deploy many
```

Le même artifact peut ensuite être promu vers :

```text
staging ;
préproduction ;
production.
```

---

# 5. Notre cible Azure

Nous utiliserons :

```text
Azure App Service sur Linux
```

App Service est un service d’hébergement géré pour les applications web.

Il s’occupera notamment :

```text
du processus hôte ;
du HTTPS ;
du redémarrage de l’application ;
de l’adresse publique ;
des logs de plateforme ;
du déploiement des fichiers.
```

Azure documente le déploiement d’applications ASP.NET Core compilées vers App Service et prend en charge les applications sur Linux ou Windows.

---

# 6. Une limite importante : notre authentification est factice

Notre page `/login` permet de sélectionner :

```text
Alice ;
Bob ;
Anne, agente du support.
```

Elle ne demande aucun mot de passe.

Nous ne devons donc pas considérer ce déploiement comme une véritable production.

Pour ce chapitre :

```text
Environnement GitHub :
staging

App Service :
démonstration ou apprentissage

Accès :
restreint autant que possible
```

Avant un véritable déploiement public, il faudra remplacer cette authentification par :

```text
ASP.NET Core Identity ;
Microsoft Entra ID ;
OpenID Connect ;
ou un autre fournisseur réel.
```

---

# 7. Une seconde limite : SQLite dans App Service

SQLite stocke ses données dans un fichier.

Sur Azure App Service Linux, le stockage persistant est enraciné dans :

```text
/home
```

Les fichiers placés ailleurs dans le système de fichiers du conteneur peuvent ne pas survivre aux redémarrages ou remplacements.

Nous placerons donc la base ici :

```text
/home/data/minihelpdesk.db
```

Cette solution convient à notre démonstration avec **une seule instance** de l’application.

Elle n’est pas adaptée à une application importante exécutée sur plusieurs instances concurrentes.

```text
SQLite locale
→ exercice et petite démonstration

Base gérée distante
→ application évolutive et réellement distribuée
```

Ne configure pas le scale-out de cet App Service tant que SQLite est utilisée.

---

# 8. Ajouter la configuration `Staging`

Dans le projet serveur, crée :

```text
MiniHelpDesk/appsettings.Staging.json
```

Ajoute :

```json
{
  "ConnectionStrings": {
    "HelpDeskDatabase": "Data Source=/home/data/minihelpdesk.db"
  },

  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning"
    }
  }
}
```

Ce fichier ne contient aucun mot de passe.

La chaîne SQLite décrit uniquement un chemin local persistant.

Lorsque :

```text
ASPNETCORE_ENVIRONMENT=Staging
```

ASP.NET Core charge successivement :

```text
appsettings.json
puis
appsettings.Staging.json
```

Les valeurs du second fichier remplacent celles du premier.

---

# 9. Ajouter un endpoint de santé

Après un déploiement, la pipeline doit pouvoir vérifier que :

```text
le processus a démarré ;
l’API répond ;
la base est accessible.
```

Dans `Program.cs`, avant `app.Run()`, ajoute :

```csharp
app.MapGet(
        "/healthz",
        async (
            IDbContextFactory<HelpDeskDbContext>
                contextFactory,
            CancellationToken cancellationToken) =>
        {
            await using var database =
                await contextFactory
                    .CreateDbContextAsync(
                        cancellationToken);

            var canConnect =
                await database.Database
                    .CanConnectAsync(
                        cancellationToken);

            if (!canConnect)
            {
                return Results.StatusCode(
                    StatusCodes
                        .Status503ServiceUnavailable);
            }

            return Results.Ok(
                new
                {
                    status = "healthy"
                });
        })
    .AllowAnonymous()
    .ExcludeFromDescription();
```

Cet endpoint ne révèle :

* aucun ticket ;
* aucun utilisateur ;
* aucune chaîne de connexion ;
* aucun détail d’infrastructure.

Une réponse réussie ressemble à :

```json
{
  "status": "healthy"
}
```

Si la base est inaccessible :

```text
503 Service Unavailable
```

---

# 10. Pourquoi le health check est-il anonyme ?

La pipeline vient de déployer l’application.

Elle n’a pas besoin de créer un cookie utilisateur uniquement pour vérifier le démarrage du serveur.

L’endpoint reste volontairement minimal.

```text
/healthz
→ état technique général

/api/tickets
→ données protégées
```

Il ne faut pas transformer `/healthz` en page de diagnostic affichant :

```text
les variables d’environnement ;
les erreurs SQL ;
les noms des tables ;
les chemins secrets.
```

Les détails appartiennent aux logs.

---

# 11. Créer un bundle de migrations

Jusqu’ici, nous utilisions :

```bash
dotnet ef database update
```

Cette commande nécessite normalement :

* le SDK .NET ;
* l’outil `dotnet-ef` ;
* le projet source ;
* les dépendances de conception.

EF Core peut produire à la place un exécutable appelé :

```text
efbundle
```

Ce fichier contient :

```text
les migrations ;
le modèle EF Core ;
le code nécessaire pour appliquer les migrations.
```

Un migration bundle peut être produit par la CI puis exécuté au moment du déploiement. Lorsqu’il est autonome, ni le SDK .NET, ni l’outil EF, ni le code source ne sont requis sur la machine cible.

La commande générale est :

```bash
dotnet ef migrations bundle
```

Pour Linux autonome :

```bash
dotnet ef migrations bundle \
    --self-contained \
    --target-runtime linux-x64
```

---

# 12. Pourquoi ne pas appeler `MigrateAsync` automatiquement dans `Program.cs` ?

Nous pourrions écrire :

```csharp
await database.Database.MigrateAsync();
```

à chaque démarrage.

Mais cela mélange deux responsabilités :

```text
Démarrer le site
et
modifier le schéma de production.
```

Une migration peut :

* prendre du temps ;
* verrouiller une table ;
* échouer ;
* supprimer des données ;
* être incompatible avec l’ancienne application.

EF Core déconseille l’usage direct des outils de développement comme stratégie non contrôlée pour les bases de production et propose notamment les bundles comme mécanisme de déploiement plus autonome.

Dans notre démonstration SQLite, le script de démarrage exécutera explicitement le bundle **avant** l’application.

Cette solution reste pédagogique. Dans une véritable architecture, la migration devrait devenir un job séparé, approuvé et exécuté une seule fois contre une base gérée.

---

# 13. Créer le script de démarrage

À la racine de la solution, crée :

```text
deployment/startup.sh
```

Ajoute :

```bash
#!/usr/bin/env bash

set -euo pipefail

cd /home/site/wwwroot

mkdir -p /home/data

chmod +x ./efbundle

echo "Applying database migrations..."

./efbundle \
  --connection \
  "Data Source=/home/data/minihelpdesk.db" \
  --no-color

echo "Starting MiniHelpDesk..."

export ASPNETCORE_URLS="http://0.0.0.0:${PORT:-8080}"

exec dotnet MiniHelpDesk.dll
```

---

# 14. Comprendre `set -euo pipefail`

```bash
set -euo pipefail
```

active plusieurs protections.

## `-e`

Le script s’arrête lorsqu’une commande échoue.

Si la migration échoue :

```text
l’application ne démarre pas.
```

C’est préférable à une application lancée avec un schéma incohérent.

## `-u`

L’utilisation d’une variable inexistante provoque une erreur.

## `pipefail`

Une erreur située dans une partie d’un pipeline shell n’est pas masquée par une commande suivante réussie.

---

# 15. Pourquoi `exec dotnet` ?

La dernière ligne utilise :

```bash
exec dotnet MiniHelpDesk.dll
```

`exec` remplace le processus du script par le processus .NET.

Le processus de l’application reçoit ainsi correctement les signaux envoyés par App Service :

```text
arrêt ;
redémarrage ;
recyclage.
```

Sans `exec`, le shell resterait inutilement le processus parent principal.

---

# 16. Que se passe-t-il aux redémarrages suivants ?

Le bundle lit la table :

```text
__EFMigrationsHistory
```

Il détermine quelles migrations ont déjà été appliquées.

```text
Première exécution
→ applique InitialCreate
→ applique AddTicketOwnership
→ démarre le site

Exécution suivante
→ aucune migration en attente
→ démarre le site
```

Le bundle peut également cibler une migration précise ou revenir vers une ancienne migration, mais une rétrogradation peut entraîner une perte de données et doit être traitée avec prudence.

---

# 17. Créer les ressources Azure

Cette partie peut être réalisée depuis Azure Cloud Shell ou depuis une machine disposant de l’Azure CLI.

Définis des variables Bash :

```bash
RESOURCE_GROUP="rg-minihelpdesk-staging"
APP_SERVICE_PLAN="asp-minihelpdesk-staging"
WEBAPP_NAME="minihelpdesk-CHOISIS-UN-NOM-UNIQUE"
LOCATION="westeurope"
```

Le nom de l’App Service doit être globalement unique, car il devient une partie de l’adresse :

```text
https://minihelpdesk-CHOISIS-UN-NOM-UNIQUE.azurewebsites.net
```

Crée le groupe de ressources :

```bash
az group create \
  --name "$RESOURCE_GROUP" \
  --location "$LOCATION"
```

Crée un plan Linux :

```bash
az appservice plan create \
  --name "$APP_SERVICE_PLAN" \
  --resource-group "$RESOURCE_GROUP" \
  --sku B1 \
  --is-linux
```

Crée l’application :

```bash
az webapp create \
  --name "$WEBAPP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --plan "$APP_SERVICE_PLAN" \
  --runtime "DOTNETCORE|10.0"
```

Tu peux vérifier les runtimes actuellement proposés par Azure avec :

```bash
az webapp list-runtimes \
  --os linux
```

---

# 18. Configurer l’environnement ASP.NET Core

Exécute :

```bash
az webapp config appsettings set \
  --name "$WEBAPP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --settings \
    ASPNETCORE_ENVIRONMENT=Staging
```

Azure App Service utilise `Production` par défaut lorsqu’aucun environnement n’est configuré. Une modification des app settings redémarre normalement l’application.

---

# 19. Configurer la commande de démarrage

Exécute :

```bash
az webapp config set \
  --name "$WEBAPP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --startup-file "bash startup.sh"
```

App Service Linux permet de définir une commande de démarrage personnalisée.

La plateforme exécutera :

```bash
bash startup.sh
```

dans le dossier publié.

Le script appliquera les migrations puis lancera l’application.

---

# 20. Tester la publication localement

Avant de modifier la CI, crée l’artifact localement :

```bash
rm -rf artifacts/deployment

mkdir -p artifacts/deployment
```

Publie l’application :

```bash
dotnet publish \
  MiniHelpDesk/MiniHelpDesk.csproj \
  --configuration Release \
  --no-restore \
  --output artifacts/deployment
```

Crée le bundle :

```bash
dotnet ef migrations bundle \
  --project \
    MiniHelpDesk/MiniHelpDesk.csproj \
  --startup-project \
    MiniHelpDesk/MiniHelpDesk.csproj \
  --configuration Release \
  --self-contained \
  --target-runtime linux-x64 \
  --output \
    artifacts/deployment/efbundle \
  --force
```

Copie le script :

```bash
cp \
  deployment/startup.sh \
  artifacts/deployment/startup.sh
```

Examine le résultat :

```bash
find artifacts/deployment \
  -maxdepth 2 \
  -type f \
  | sort
```

---

# 21. Vérifier qu’aucune base locale n’est publiée

Recherche :

```bash
find artifacts/deployment \
  -name "*.db" \
  -o -name "*.db-wal" \
  -o -name "*.db-shm"
```

La commande ne doit rien renvoyer.

La base de staging vivra dans :

```text
/home/data
```

et non dans l’artifact.

Sinon, chaque déploiement risquerait de remplacer les données par une ancienne copie.

---

# 22. Tester le bundle localement

Sur Linux, ou dans un environnement Linux compatible, rends le bundle exécutable :

```bash
chmod +x \
  artifacts/deployment/efbundle
```

Puis :

```bash
rm -f /tmp/minihelpdesk-test.db
```

```bash
artifacts/deployment/efbundle \
  --connection \
  "Data Source=/tmp/minihelpdesk-test.db"
```

Exécute-le une seconde fois :

```bash
artifacts/deployment/efbundle \
  --connection \
  "Data Source=/tmp/minihelpdesk-test.db"
```

La seconde exécution ne doit pas recréer les tables.

Elle doit reconnaître que les migrations sont déjà appliquées.

---

# 23. Créer un environnement GitHub

Dans le dépôt GitHub :

```text
Settings
→ Environments
→ New environment
```

Crée :

```text
staging
```

Un job qui référence un environnement doit respecter ses règles de protection avant de démarrer et avant d’accéder aux éléments protégés de cet environnement.

Configure, lorsque ton plan GitHub le permet :

```text
Required reviewers
→ une personne doit approuver le déploiement

Deployment branches
→ uniquement main
```

La disponibilité exacte de certaines règles dépend du plan GitHub et de la visibilité publique ou privée du dépôt.

---

# 24. Ajouter les variables de l’environnement

Dans l’environnement `staging`, ajoute les variables :

```text
AZURE_CLIENT_ID
AZURE_TENANT_ID
AZURE_SUBSCRIPTION_ID
AZURE_RESOURCE_GROUP
AZURE_WEBAPP_NAME
AZURE_WEBAPP_URL
```

Exemple :

```text
AZURE_RESOURCE_GROUP
= rg-minihelpdesk-staging

AZURE_WEBAPP_NAME
= minihelpdesk-mon-nom-unique

AZURE_WEBAPP_URL
= https://minihelpdesk-mon-nom-unique.azurewebsites.net
```

Les trois identifiants Azure ne sont pas des mots de passe :

```text
Client ID
Tenant ID
Subscription ID
```

Ils identifient les objets concernés.

La véritable autorisation viendra d’un jeton temporaire OIDC et de la relation de confiance configurée dans Azure.

---

# 25. Pourquoi ne pas utiliser un publish profile ?

Un publish profile contient des identifiants de déploiement durables.

Il est généralement enregistré comme un secret GitHub :

```text
AZURE_WEBAPP_PUBLISH_PROFILE
```

S’il est volé, il peut rester utilisable jusqu’à sa rotation ou sa révocation.

Azure recommande l’authentification OpenID Connect pour GitHub Actions, car elle repose sur des jetons de courte durée plutôt que sur une information d’identification permanente.

Nous n’enregistrerons donc pas :

```text
client secret ;
mot de passe Azure ;
publish profile.
```

---

# 26. Fonctionnement d’OIDC

![Déploiement GitHub Actions vers Azure avec OIDC](ressources/deploiement-azure-oidc.png)

GitHub agit comme fournisseur d’identité.

Lors du job de déploiement :

```text
GitHub crée un jeton OIDC signé
        ↓
Le jeton décrit :
repository
environment
workflow
commit
        ↓
Azure vérifie la relation de confiance
        ↓
Azure délivre un jeton d’accès temporaire
        ↓
Le job déploie
        ↓
Le jeton expire
```

OIDC permet ainsi à GitHub Actions d’accéder à Azure sans conserver de credentials Azure à longue durée dans GitHub.

---

# 27. Créer l’identité Microsoft Entra

Depuis Azure Cloud Shell :

```bash
ENTRA_APP_NAME="github-minihelpdesk-staging"
```

Crée l’application :

```bash
APP_JSON=$(
  az ad app create \
    --display-name "$ENTRA_APP_NAME"
)
```

Récupère son Client ID :

```bash
CLIENT_ID=$(
  echo "$APP_JSON" \
    | jq -r '.appId'
)
```

Récupère l’Object ID de l’application :

```bash
APP_OBJECT_ID=$(
  echo "$APP_JSON" \
    | jq -r '.id'
)
```

Crée le service principal :

```bash
az ad sp create \
  --id "$CLIENT_ID"
```

Puis récupère son Object ID :

```bash
SP_OBJECT_ID=$(
  az ad sp show \
    --id "$CLIENT_ID" \
    --query id \
    --output tsv
)
```

---

# 28. Accorder le minimum de permissions Azure

Récupère l’identifiant de la subscription :

```bash
SUBSCRIPTION_ID=$(
  az account show \
    --query id \
    --output tsv
)
```

Récupère l’identifiant précis de l’App Service :

```bash
WEBAPP_RESOURCE_ID=$(
  az webapp show \
    --name "$WEBAPP_NAME" \
    --resource-group "$RESOURCE_GROUP" \
    --query id \
    --output tsv
)
```

Accorde uniquement le rôle nécessaire sur cette application :

```bash
az role assignment create \
  --assignee-object-id "$SP_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Website Contributor" \
  --scope "$WEBAPP_RESOURCE_ID"
```

Azure recommande de limiter le rôle de déploiement au périmètre de l’App Service plutôt qu’à toute la subscription ou même à tout le resource group.

---

# 29. Créer la relation fédérée

Définis le dépôt :

```bash
GITHUB_OWNER="TON-COMPTE-OU-ORGANISATION"
GITHUB_REPOSITORY="TON-DEPOT"
GITHUB_ENVIRONMENT="staging"
```

Crée :

```bash
cat > credential.json <<EOF
{
  "name": "github-staging",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:${GITHUB_OWNER}/${GITHUB_REPOSITORY}:environment:${GITHUB_ENVIRONMENT}",
  "description": "Deploy MiniHelpDesk staging from GitHub Actions",
  "audiences": [
    "api://AzureADTokenExchange"
  ]
}
EOF
```

Puis :

```bash
az ad app federated-credential create \
  --id "$APP_OBJECT_ID" \
  --parameters credential.json
```

Le format d’un sujet OIDC associé à un environnement GitHub est :

```text
repo:ORGANISATION/DEPOT:environment:NOM
```

L’environnement utilisé dans le workflow doit correspondre exactement.

---

# 30. Attention au changement GitHub du 15 juillet 2026

Au 12 juillet 2026, le format précédent reste celui utilisé par défaut pour les dépôts existants.

GitHub annonce cependant que les dépôts créés après le **15 juillet 2026**, ainsi que certains dépôts renommés ou transférés après cette date, utiliseront par défaut un sujet immuable incluant les identifiants du propriétaire et du dépôt.

Le sujet peut alors ressembler conceptuellement à :

```text
repo:owner@OWNER-ID/repository@REPO-ID:environment:staging
```

Si l’authentification OIDC échoue alors que toutes les valeurs semblent correctes, vérifie le format réel du claim `sub` attendu pour le dépôt.

Le Deployment Center d’Azure peut également configurer automatiquement une identité OIDC pour App Service.

---

# 31. Enregistrer les identifiants dans GitHub

Dans les variables de l’environnement `staging`, place :

```text
AZURE_CLIENT_ID
→ valeur de CLIENT_ID

AZURE_TENANT_ID
→ tenant Azure

AZURE_SUBSCRIPTION_ID
→ valeur de SUBSCRIPTION_ID
```

Le tenant peut être obtenu avec :

```bash
az account show \
  --query tenantId \
  --output tsv
```

Aucun :

```text
AZURE_CLIENT_SECRET
```

n’est créé.

---

# 32. Donner au job le droit de demander un jeton OIDC

Le job GitHub aura besoin de :

```yaml
permissions:
  contents: read
  id-token: write
```

`id-token: write` ne permet pas directement de modifier Azure ou le dépôt.

Cette permission autorise seulement le job à demander un jeton OIDC à GitHub. Ce jeton est ensuite échangé auprès d’Azure contre un jeton d’accès temporaire.

---

# 33. Mettre à jour les versions des actions GitHub

Les versions courantes utilisées dans ce chapitre sont :

```text
actions/checkout@v7
actions/setup-dotnet@v5
actions/upload-artifact@v7
actions/download-artifact@v8
azure/login@v3
azure/webapps-deploy@v3
```

Les dépôts officiels présentent actuellement `checkout@v7`, `upload-artifact@v7`, `download-artifact@v8` et `azure/login@v3`.

La documentation Azure App Service utilise `azure/webapps-deploy@v3` pour déployer un dossier ou un package vers une Web App.

Mets donc à jour les anciennes références `upload-artifact@v4` de la pipeline précédente vers `@v7`.

---

# 34. Ajouter la création de l’artifact au job CI

À la fin du job `ci`, après les tests et les rapports, ajoute :

```yaml
      - name: Publish deployment package
        if: >
          github.event_name == 'push'
          && github.ref == 'refs/heads/main'

        shell: bash

        run: |
          rm -rf artifacts/deployment

          mkdir -p artifacts/deployment

          dotnet publish \
            MiniHelpDesk/MiniHelpDesk.csproj \
            --configuration Release \
            --no-restore \
            --output artifacts/deployment

          dotnet ef migrations bundle \
            --project MiniHelpDesk/MiniHelpDesk.csproj \
            --startup-project MiniHelpDesk/MiniHelpDesk.csproj \
            --configuration Release \
            --self-contained \
            --target-runtime linux-x64 \
            --output artifacts/deployment/efbundle \
            --force

          cp \
            deployment/startup.sh \
            artifacts/deployment/startup.sh
```

L’étape n’est exécutée que pour un push direct ou une fusion vers `main`.

Elle ne crée pas d’artifact de déploiement pour le code non fusionné d’une pull request.

---

# 35. Vérifier le contenu dans la CI

Ajoute immédiatement après :

```yaml
      - name: Inspect deployment package
        if: >
          github.event_name == 'push'
          && github.ref == 'refs/heads/main'

        shell: bash

        run: |
          test -f \
            artifacts/deployment/MiniHelpDesk.dll

          test -f \
            artifacts/deployment/efbundle

          test -f \
            artifacts/deployment/startup.sh

          if find artifacts/deployment \
              \( -name "*.db" \
              -o -name "*.db-wal" \
              -o -name "*.db-shm" \) \
              -print -quit \
              | grep -q .;
          then
            echo "A database file was found in the deployment package."
            exit 1
          fi
```

Cette étape vérifie explicitement :

```text
DLL principale présente ;
bundle présent ;
script présent ;
aucune base SQLite embarquée.
```

---

# 36. Téléverser l’artifact

Ajoute :

```yaml
      - name: Upload deployment artifact
        if: >
          github.event_name == 'push'
          && github.ref == 'refs/heads/main'

        uses: actions/upload-artifact@v7

        with:
          name: >
            minihelpdesk-deployment-${{ github.sha }}

          path: artifacts/deployment

          if-no-files-found: error

          retention-days: 14
```

L’artifact porte le SHA du commit :

```text
minihelpdesk-deployment-a17c9...
```

Il est donc possible de relier sans ambiguïté :

```text
artifact
↔ commit Git
↔ tests exécutés
↔ déploiement.
```

Les versions actuelles d’`upload-artifact` produisent aussi un digest SHA-256 de l’artifact, utile pour contrôler son intégrité.

---

# 37. Créer le job de déploiement

Sous le job `ci`, ajoute :

```yaml
  deploy-staging:
    name: Deploy staging

    if: >
      github.event_name == 'push'
      && github.ref == 'refs/heads/main'

    needs:
      - ci

    runs-on: ubuntu-latest

    timeout-minutes: 15

    environment:
      name: staging
      url: ${{ vars.AZURE_WEBAPP_URL }}

    permissions:
      contents: read
      id-token: write
```

Le job dépend de :

```yaml
needs:
  - ci
```

Il ne peut donc démarrer que si la CI entière a réussi.

La référence à :

```yaml
environment:
  name: staging
```

active les règles de l’environnement :

```text
approbation ;
restriction de branche ;
historique de déploiement.
```

---

# 38. L’approbation intervient au bon moment

Le job CI a déjà :

```text
compilé ;
testé ;
produit l’artifact.
```

Le job `deploy-staging` attend ensuite l’autorisation de l’environnement.

```text
Artifact prêt
    ↓
Déploiement en attente
    ↓
Un reviewer examine :
commit
tests
couverture
artifact
    ↓
Approve
    ↓
Le job obtient ses permissions OIDC
```

L’approbateur ne valide pas une recompilation future.

Il valide le déploiement d’un artifact déjà créé.

---

# 39. Télécharger exactement le bon artifact

Ajoute au job de déploiement :

```yaml
    steps:
      - name: Download deployment artifact
        uses: actions/download-artifact@v8

        with:
          name: >
            minihelpdesk-deployment-${{ github.sha }}

          path: deployment
```

Aucun checkout du dépôt n’est nécessaire.

Le job n’a pas besoin du code source.

Il ne reçoit que :

```text
deployment/
```

L’action `download-artifact@v8` permet de télécharger un artifact précis vers un dossier choisi.

---

# 40. Vérifier l’artifact téléchargé

Ajoute :

```yaml
      - name: Verify downloaded artifact
        shell: bash

        run: |
          test -f deployment/MiniHelpDesk.dll
          test -f deployment/efbundle
          test -f deployment/startup.sh

          echo "Deploying commit: $GITHUB_SHA"
```

Ce contrôle est simple mais évite d’appeler Azure avec un dossier incomplet.

---

# 41. Se connecter à Azure avec OIDC

Ajoute :

```yaml
      - name: Login to Azure with OIDC
        uses: azure/login@v3

        with:
          client-id: >
            ${{ vars.AZURE_CLIENT_ID }}

          tenant-id: >
            ${{ vars.AZURE_TENANT_ID }}

          subscription-id: >
            ${{ vars.AZURE_SUBSCRIPTION_ID }}
```

L’action demande un jeton OIDC à GitHub, puis l’échange contre un jeton Azure.

La configuration officielle actuelle d’`azure/login` utilise `id-token: write` et les trois identifiants `client-id`, `tenant-id` et `subscription-id`.

Il n’existe aucun champ :

```yaml
client-secret:
```

---

# 42. Déployer vers App Service

Ajoute :

```yaml
      - name: Deploy Azure Web App
        uses: azure/webapps-deploy@v3

        with:
          app-name: >
            ${{ vars.AZURE_WEBAPP_NAME }}

          package: deployment
```

L’action accepte un dossier publié comme valeur de `package` et le déploie vers l’App Service désigné.

Après le déploiement, App Service redémarre l’application.

Le script `startup.sh` :

1. crée `/home/data` ;
2. applique le bundle ;
3. démarre `MiniHelpDesk.dll`.

---

# 43. Ajouter un smoke test

Un déploiement technique réussi ne signifie pas nécessairement que l’application fonctionne.

Ajoute :

```yaml
      - name: Verify deployed application
        shell: bash

        run: |
          curl \
            --fail \
            --silent \
            --show-error \
            --retry 12 \
            --retry-delay 10 \
            --retry-all-errors \
            "${{ vars.AZURE_WEBAPP_URL }}/healthz"
```

Le test attend jusqu’à environ deux minutes si le serveur est encore en train de :

```text
redémarrer ;
appliquer les migrations ;
charger l’application.
```

Il échoue si `/healthz` ne renvoie pas un statut HTTP réussi.

---

# 44. Ajouter un résumé de déploiement

Ajoute :

```yaml
      - name: Add deployment summary
        if: ${{ success() }}

        shell: bash

        run: |
          echo "## Staging deployment" \
            >> "$GITHUB_STEP_SUMMARY"

          echo "" \
            >> "$GITHUB_STEP_SUMMARY"

          echo "- Commit: \`$GITHUB_SHA\`" \
            >> "$GITHUB_STEP_SUMMARY"

          echo "- Environment: staging" \
            >> "$GITHUB_STEP_SUMMARY"

          echo "- Application: ${{ vars.AZURE_WEBAPP_URL }}" \
            >> "$GITHUB_STEP_SUMMARY"

          echo "- Artifact: minihelpdesk-deployment-$GITHUB_SHA" \
            >> "$GITHUB_STEP_SUMMARY"
```

La page du job conserve ainsi un résumé lisible.

---

# 45. La partie finale du workflow

La structure générale devient :

```yaml
jobs:
  ci:
    name: Build, test and coverage

    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      # Checkout
      # Setup .NET
      # Restore
      # Format
      # Build
      # Check migrations
      # Test
      # Coverage
      # Publish deployment package
      # Upload deployment artifact

  deploy-staging:
    name: Deploy staging

    if: >
      github.event_name == 'push'
      && github.ref == 'refs/heads/main'

    needs:
      - ci

    runs-on: ubuntu-latest

    environment:
      name: staging
      url: ${{ vars.AZURE_WEBAPP_URL }}

    permissions:
      contents: read
      id-token: write

    steps:
      - name: Download deployment artifact
        uses: actions/download-artifact@v8
        with:
          name: >
            minihelpdesk-deployment-${{ github.sha }}
          path: deployment

      - name: Verify downloaded artifact
        run: |
          test -f deployment/MiniHelpDesk.dll
          test -f deployment/efbundle
          test -f deployment/startup.sh

      - name: Login to Azure with OIDC
        uses: azure/login@v3
        with:
          client-id: >
            ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: >
            ${{ vars.AZURE_TENANT_ID }}
          subscription-id: >
            ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Deploy Azure Web App
        uses: azure/webapps-deploy@v3
        with:
          app-name: >
            ${{ vars.AZURE_WEBAPP_NAME }}
          package: deployment

      - name: Verify deployed application
        run: |
          curl \
            --fail \
            --silent \
            --show-error \
            --retry 12 \
            --retry-delay 10 \
            --retry-all-errors \
            "${{ vars.AZURE_WEBAPP_URL }}/healthz"
```

---

# 46. Le trajet complet d’un déploiement

![Chaîne complète de déploiement vers Azure App Service](ressources/chaine-deploiement-azure.png)

Un développeur fusionne une pull request dans `main`.

GitHub déclenche le workflow.

Le job CI restaure les dépendances verrouillées.

Il vérifie le formatage.

Il compile en Release.

Il contrôle les migrations.

Il exécute tous les tests.

Il publie l’application.

Il construit le bundle EF Core.

Il assemble :

```text
minihelpdesk-deployment-COMMIT
```

Le job de déploiement est créé, mais attend l’environnement `staging`.

Un reviewer sélectionne :

```text
Review deployments
→ staging
→ Approve and deploy
```

GitHub génère un jeton OIDC.

Azure valide :

```text
le dépôt ;
l’environnement staging ;
la relation fédérée.
```

Azure fournit un jeton temporaire.

GitHub déploie le dossier publié.

App Service exécute `startup.sh`.

Le bundle met la base à jour.

L’application démarre.

La pipeline appelle `/healthz`.

Le déploiement est marqué comme réussi.

---

# 47. Que se passe-t-il si la migration échoue ?

Le script contient :

```bash
set -e
```

Lorsque :

```bash
./efbundle
```

renvoie une erreur, le script s’arrête.

Cette ligne n’est pas exécutée :

```bash
exec dotnet MiniHelpDesk.dll
```

L’application ne devient pas saine.

Le smoke test échoue.

Le workflow devient rouge.

Les logs App Service doivent ensuite être examinés pour comprendre :

```text
migration invalide ;
fichier SQLite verrouillé ;
permissions insuffisantes ;
disque indisponible ;
base corrompue.
```

---

# 48. Cette stratégie de migration est-elle réellement une stratégie de production ?

Non.

Elle constitue une première stratégie cohérente pour :

```text
une démonstration ;
une instance unique ;
une base SQLite locale ;
un environnement staging.
```

Ses limites sont importantes :

```text
le bundle est exécuté à chaque redémarrage ;

un second worker pourrait démarrer en même temps ;

la sauvegarde n’est pas automatisée ;

l’application et la migration sont encore liées
au même redémarrage ;

SQLite limite le scale-out.
```

Une véritable production devrait plutôt utiliser :

```text
une base gérée ;

un job de migration indépendant ;

une approbation spécifique des migrations ;

une sauvegarde ou un point de restauration ;

un déploiement vers un slot ;

un smoke test sur le slot ;

un échange contrôlé vers la production.
```

---

# 49. Pourquoi ne pas déployer directement vers `production` ?

Notre application possède encore :

```text
une authentification de démonstration ;

des comptes codés en dur ;

une base SQLite locale ;

aucune limitation de débit ;

aucune stratégie complète de sauvegarde ;

aucune gestion de secrets applicatifs ;

aucun slot de déploiement.
```

Le mot `production` ne doit pas être un simple nom plus impressionnant pour `staging`.

Un environnement de production doit correspondre à de véritables garanties d’exploitation.

---

# 50. Rollback de l’application

Si le nouveau code fonctionne mal, plusieurs options existent.

## Revenir par Git

Crée un revert :

```bash
git revert COMMIT_PROBLEMATIQUE
git push
```

La CI construit alors un nouvel artifact correspondant au code précédent.

## Redéployer un ancien artifact

Tant que l’artifact est conservé, il peut être téléchargé et redéployé par un workflow manuel adapté.

## Relancer une ancienne exécution

Une ancienne exécution peut parfois être relancée tant que ses artifacts et sa configuration sont encore disponibles.

Mais le rollback du code ne garantit pas la compatibilité avec la base.

---

# 51. Le rollback de base est plus difficile

Supposons que la nouvelle version ajoute :

```text
colonne Category
```

Puis que des données commencent à l’utiliser.

Revenir à l’ancienne application peut fonctionner si celle-ci ignore la colonne.

Mais une migration qui :

```text
renomme une colonne ;
supprime une table ;
transforme des données ;
modifie une contrainte.
```

peut empêcher un rollback simple.

EF Bundle accepte une migration cible, y compris une ancienne migration, mais EF Core avertit des risques de perte de données lors des rétrogradations.

En pratique, on préfère souvent :

```text
une migration compatible avec l’ancienne
et la nouvelle application ;

un correctif vers l’avant ;

une restauration depuis une sauvegarde
si la situation l’exige.
```

---

# 52. Les migrations compatibles en deux étapes

Supposons que nous voulions remplacer :

```text
OwnerName
```

par :

```text
RequesterName
```

Une migration brutale ferait :

```text
supprimer OwnerName ;
ajouter RequesterName.
```

L’ancienne application ne fonctionnerait plus immédiatement.

Une approche plus sûre :

## Déploiement 1

```text
ajouter RequesterName ;
conserver OwnerName ;
écrire dans les deux colonnes.
```

## Migration des données

```text
copier les anciennes valeurs ;
vérifier les résultats.
```

## Déploiement 2

```text
lire uniquement RequesterName.
```

## Déploiement ultérieur

```text
supprimer OwnerName.
```

On appelle parfois ce modèle :

```text
expand and contract
```

Il facilite les déploiements progressifs et les retours arrière.

---

# 53. Pourquoi l’environnement et OIDC vont bien ensemble

Notre relation fédérée utilise :

```text
repo:OWNER/REPO:environment:staging
```

Un job qui ne référence pas l’environnement `staging` ne possède pas le même claim OIDC.

```text
Job CI ordinaire
→ ne correspond pas

Pull request
→ ne correspond pas

Job utilisant staging
→ peut correspondre
```

Le reviewer, la restriction de branche et la relation Azure renforcent ensemble la chaîne de confiance.

```text
Branche main
+
environnement staging
+
approbation
+
OIDC
+
rôle Azure limité
```

GitHub recommande justement d’utiliser les règles de protection d’environnement lorsque les relations OIDC dépendent d’un environnement.

---

# 54. L’identité de déploiement ne doit pas administrer toute la subscription

Le service principal de déploiement a besoin de :

```text
déployer dans une Web App précise.
```

Il n’a pas besoin de :

```text
supprimer toutes les bases Azure ;

créer des utilisateurs Entra ;

modifier les autres groupes de ressources ;

accéder à tous les secrets Key Vault ;

administrer la subscription.
```

Nous avons donc choisi :

```text
Website Contributor
```

avec un scope limité à :

```text
l’App Service MiniHelpDesk staging.
```

Le principe est :

```text
permission minimale
+
scope minimal
+
durée minimale.
```

---

# 55. Nettoyer les ressources après l’exercice

Azure App Service peut générer des coûts tant que les ressources existent.

Pour supprimer tout le groupe de démonstration :

```bash
az group delete \
  --name "$RESOURCE_GROUP" \
  --yes \
  --no-wait
```

Cette commande supprime notamment :

```text
App Service ;
plan App Service ;
configuration ;
données SQLite placées dans ce service.
```

Ne l’exécute jamais sur un groupe contenant d’autres ressources utiles.

---

# 56. La nouvelle chaîne logicielle

```text
CODE SOURCE

Commit Git
    ↓
```

```text
INTÉGRATION CONTINUE

Restore
Format
Build
Migrations check
Tests
Coverage
Publish
Migration bundle
    ↓
```

```text
ARTIFACT

MiniHelpDesk.dll
wwwroot
efbundle
startup.sh
    ↓
```

```text
PROTECTION

GitHub environment staging
Required reviewer
Branch main
    ↓
```

```text
IDENTITÉ

GitHub OIDC
    ↓
Microsoft Entra federation
    ↓
Azure access token temporaire
    ↓
```

```text
DÉPLOIEMENT

Azure App Service
    ↓
efbundle
    ↓
SQLite /home/data
    ↓
MiniHelpDesk
    ↓
/healthz
```

---

# 57. Ce qu’il faut retenir

`dotnet build` compile le code.

`dotnet publish` produit les fichiers réellement destinés à l’hébergement.

Un artifact de déploiement doit être :

```text
complet ;
identifiable ;
immuable ;
sans secret ;
sans base de développement ;
lié à un commit testé.
```

La CI construit une seule fois.

Le job de déploiement télécharge le même artifact sans recompiler.

Un migration bundle EF Core contient les migrations et le code nécessaire pour les appliquer.

```bash
dotnet ef migrations bundle
```

peut produire un exécutable autonome Linux.

Notre script de staging exécute le bundle avant de démarrer le site.

La base SQLite est placée dans :

```text
/home/data
```

car `/home` correspond au stockage persistant de l’App Service Linux.

Cette stratégie exige une seule instance et ne constitue pas encore une architecture de production évolutive.

Un environnement GitHub peut imposer :

```text
une approbation ;
une branche autorisée ;
un historique des déploiements.
```

OIDC permet au workflow de s’authentifier auprès d’Azure sans conserver :

```text
client secret ;
mot de passe ;
publish profile.
```

Le job demande un jeton GitHub temporaire avec :

```yaml
id-token: write
```

Azure accepte ce jeton uniquement s’il correspond à la relation fédérée configurée.

L’identité Azure reçoit uniquement :

```text
Website Contributor
```

sur l’App Service concerné.

Après le déploiement, `/healthz` vérifie que l’application et la base sont accessibles.

Enfin, un rollback de fichiers est relativement simple, mais un rollback de base peut détruire des données. Les migrations doivent donc être conçues pour permettre des transitions progressives.

La phrase essentielle du chapitre est :

> **Une pipeline CD sûre ne recompile pas le code au dernier moment et ne conserve pas un mot de passe cloud : elle promeut un artifact déjà testé, franchit un environnement protégé, obtient une identité temporaire par OIDC, applique les migrations de façon visible, puis vérifie la santé de l’application déployée.**
