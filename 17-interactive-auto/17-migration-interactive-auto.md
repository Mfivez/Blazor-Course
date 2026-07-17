# Cours 17 — Migrer la page des tickets vers Interactive Auto

Dans le chapitre précédent, nous avons compris ce que fait Interactive Auto en théorie.

Lors de la première utilisation, la page peut devenir interactive sur le serveur pendant que les ressources WebAssembly sont téléchargées. Lors d’une utilisation ultérieure, son code peut être exécuté directement dans le navigateur.

Nous allons maintenant appliquer ce principe à la vraie page `/tickets`.

Le résultat attendu est le suivant :

```text
Première visite

Tickets.razor
    ↓ exécuté sur le serveur
ServerTicketClient
    ↓
ITicketService
    ↓
Base SQLite
```

Puis, lorsque WebAssembly est disponible :

```text
Visite ultérieure

Tickets.razor
    ↓ exécuté dans le navigateur
HttpTicketClient
    ↓ HTTP
API sécurisée
    ↓
ITicketService
    ↓
Base SQLite
```

Le composant restera presque identique dans les deux situations.

C’est le conteneur d’injection de dépendances de chaque environnement qui lui donnera une implémentation différente de `ITicketClient`.

Les composants Interactive WebAssembly et Interactive Auto doivent être compilés dans un projet `.Client`, car le résultat de ce projet est téléchargé et exécuté dans le navigateur.

---

# 1. Pourquoi la migration est plus complexe qu’un simple `@rendermode`

Nous ne pouvons pas simplement ajouter :

```razor
@rendermode InteractiveAuto
```

à la page actuelle.

`Tickets.razor` se trouve dans le projet serveur. Son assembly n’est pas intégré au paquet WebAssembly téléchargé par le navigateur.

De plus, la page dépend de plusieurs types :

```text
TicketDto
CreateTicketRequest
TicketPriority
TicketOperationResult
ITicketClient
```

Ces types doivent être disponibles :

* dans le projet serveur ;
* dans le projet client ;
* sans obliger le navigateur à télécharger les classes liées à SQLite ou à l’authentification serveur.

Nous allons donc obtenir trois projets :

```text
MiniHelpDesk
│
├── MiniHelpDesk
│   Projet serveur ASP.NET Core
│
├── MiniHelpDesk.Client
│   Composants exécutables dans le navigateur
│
└── MiniHelpDesk.Shared
    Contrats utilisables des deux côtés
```

Cette séparation répond à trois responsabilités distinctes :

```text
MiniHelpDesk
→ héberger l’application, l’API et la base

MiniHelpDesk.Client
→ exécuter les composants WebAssembly

MiniHelpDesk.Shared
→ transporter les types communs
```

---

# 2. Sauvegarder l’état actuel

Avant de modifier la structure, vérifie que le projet compile :

```bash
dotnet build
```

Si tu utilises Git, crée un point de sauvegarde :

```bash
git add .
git commit -m "Before Interactive Auto migration"
```

Cette migration implique des déplacements de fichiers et des changements de namespaces. Un point de retour évite de transformer une petite faute de chemin en après-midi archéologique.

---

# 3. Créer une solution

![Architecture de projets pour Interactive Auto](ressources/architecture-projets-interactive-auto.png)

Jusqu’ici, nous travaillions éventuellement avec un seul fichier `.csproj`.

Place-toi dans le dossier parent de `MiniHelpDesk`.

La structure actuelle ressemble probablement à :

```text
CoursBlazor
└── MiniHelpDesk
    └── MiniHelpDesk.csproj
```

Exécute :

```bash
dotnet new sln -n MiniHelpDesk
```

Puis ajoute le projet serveur :

```bash
dotnet sln MiniHelpDesk.sln add \
    MiniHelpDesk/MiniHelpDesk.csproj
```

Sous PowerShell, tu peux écrire la commande sur une seule ligne :

```powershell
dotnet sln MiniHelpDesk.sln add MiniHelpDesk/MiniHelpDesk.csproj
```

La solution permettra de compiler les trois projets ensemble.

---

# 4. Créer le projet partagé

Depuis le dossier parent, exécute :

```bash
dotnet new classlib \
    -o MiniHelpDesk.Shared \
    -f net10.0
```

Supprime le fichier généré :

```text
MiniHelpDesk.Shared/Class1.cs
```

Le projet partagé ne sera ni un serveur ni une application navigateur. Ce sera une bibliothèque contenant des types C# communs.

Ajoute-le à la solution :

```bash
dotnet sln MiniHelpDesk.sln add \
    MiniHelpDesk.Shared/MiniHelpDesk.Shared.csproj
```

---

# 5. Créer le projet WebAssembly

Exécute :

```bash
dotnet new blazorwasm \
    -o MiniHelpDesk.Client \
    -f net10.0 \
    --empty
```

Puis ajoute-le à la solution :

```bash
dotnet sln MiniHelpDesk.sln add \
    MiniHelpDesk.Client/MiniHelpDesk.Client.csproj
```

Le modèle `blazorwasm` crée initialement une application WebAssembly autonome. Nous allons la convertir en partie cliente d’une Blazor Web App.

---

# 6. Adapter le fichier `.Client.csproj`

Ouvre :

```text
MiniHelpDesk.Client/MiniHelpDesk.Client.csproj
```

Dans le premier `PropertyGroup`, ajoute :

```xml
<NoDefaultLaunchSettingsFile>true</NoDefaultLaunchSettingsFile>

<StaticWebAssetProjectMode>
  Default
</StaticWebAssetProjectMode>
```

La propriété `StaticWebAssetProjectMode` est indispensable dans le projet `.Client` d’une Blazor Web App. Elle indique que ce projet fait partie de l’application hôte et ne doit pas se comporter comme une application WebAssembly autonome.

Le début du fichier doit ressembler à ceci :

```xml
<Project Sdk="Microsoft.NET.Sdk.BlazorWebAssembly">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>

    <NoDefaultLaunchSettingsFile>
      true
    </NoDefaultLaunchSettingsFile>

    <StaticWebAssetProjectMode>
      Default
    </StaticWebAssetProjectMode>
  </PropertyGroup>

</Project>
```

Ne retire pas la référence au package :

```xml
Microsoft.AspNetCore.Components.WebAssembly
```

En revanche, supprime le package de serveur de développement autonome :

```bash
dotnet remove \
    MiniHelpDesk.Client/MiniHelpDesk.Client.csproj \
    package \
    Microsoft.AspNetCore.Components.WebAssembly.DevServer
```

Le projet `.Client` ne sera pas lancé séparément. C’est le projet serveur `MiniHelpDesk` qui hébergera ses ressources. La conversion officielle d’un projet WebAssembly hébergé vers une Blazor Web App demande également le retrait du DevServer et l’utilisation de `StaticWebAssetProjectMode`.

---

# 7. Retirer les éléments d’application autonome

Dans `MiniHelpDesk.Client`, supprime les éléments suivants s’ils ont été générés :

```text
App.razor
Layout/
Pages/
wwwroot/index.html
Properties/launchSettings.json
```

Nous recréerons uniquement les dossiers dont notre client a besoin.

Le composant racine `App.razor` reste dans le projet serveur.

Le fichier HTML racine est lui aussi fourni par le serveur.

Le projet `.Client` contient surtout :

```text
MiniHelpDesk.Client
├── Components
├── Models
├── Program.cs
├── _Imports.razor
└── MiniHelpDesk.Client.csproj
```

Contrairement à une application WebAssembly autonome, la partie cliente d’une Blazor Web App ne crée pas son propre composant racine dans `Program.cs`. Elle fournit des assemblies que l’hôte active lorsque des composants CSR ou Auto sont nécessaires.

---

# 8. Ajouter les références entre projets

Le projet client et le projet serveur doivent utiliser la bibliothèque partagée.

Exécute :

```bash
dotnet add \
    MiniHelpDesk.Client/MiniHelpDesk.Client.csproj \
    reference \
    MiniHelpDesk.Shared/MiniHelpDesk.Shared.csproj
```

Puis :

```bash
dotnet add \
    MiniHelpDesk/MiniHelpDesk.csproj \
    reference \
    MiniHelpDesk.Shared/MiniHelpDesk.Shared.csproj
```

Le projet serveur doit également référencer le projet client :

```bash
dotnet add \
    MiniHelpDesk/MiniHelpDesk.csproj \
    reference \
    MiniHelpDesk.Client/MiniHelpDesk.Client.csproj
```

Les dépendances deviennent :

```text
MiniHelpDesk
├── référence MiniHelpDesk.Shared
└── référence MiniHelpDesk.Client

MiniHelpDesk.Client
└── référence MiniHelpDesk.Shared
```

Le projet client ne référence jamais le projet serveur.

Sinon, le navigateur serait invité à télécharger des éléments comme :

```text
DbContext
SQLite
services serveur
endpoints ASP.NET Core
configuration privée
```

Ce serait techniquement incorrect et architecturalement assez sportif.

---

# 9. Déplacer les contrats partagés

Déplace les fichiers suivants vers le projet partagé :

```text
MiniHelpDesk.Shared
├── Clients
│   └── ITicketClient.cs
│
├── Contracts
│   ├── CreateTicketRequest.cs
│   └── TicketDto.cs
│
└── Models
    ├── TicketOperationResult.cs
    └── TicketPriority.cs
```

Modifie leurs namespaces.

Pour `TicketDto.cs` :

```csharp
using MiniHelpDesk.Shared.Models;

namespace MiniHelpDesk.Shared.Contracts;

public sealed class TicketDto
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public string Description { get; set; } = "";

    public TicketPriority Priority { get; set; }

    public bool IsClosed { get; set; }

    public string OwnerName { get; set; } = "";
}
```

Pour `CreateTicketRequest.cs` :

```csharp
using System.ComponentModel.DataAnnotations;
using MiniHelpDesk.Shared.Models;

namespace MiniHelpDesk.Shared.Contracts;

public sealed class CreateTicketRequest
{
    [Required(
        ErrorMessage = "Le titre est obligatoire.")]

    [StringLength(
        100,
        MinimumLength = 5,
        ErrorMessage =
            "Le titre doit contenir " +
            "entre 5 et 100 caractères.")]

    public string Title { get; set; } = "";

    [Required(
        ErrorMessage =
            "La description est obligatoire.")]

    [StringLength(
        500,
        MinimumLength = 10,
        ErrorMessage =
            "La description doit contenir " +
            "entre 10 et 500 caractères.")]

    public string Description { get; set; } = "";

    [Required(
        ErrorMessage =
            "Sélectionnez une priorité.")]

    public TicketPriority? Priority
    {
        get;
        set;
    }
}
```

Pour l’interface cliente :

```csharp
using MiniHelpDesk.Shared.Contracts;
using MiniHelpDesk.Shared.Models;

namespace MiniHelpDesk.Shared.Clients;

public interface ITicketClient
{
    Task<IReadOnlyList<TicketDto>>
        GetAllAsync(
            CancellationToken cancellationToken =
                default);

    Task<TicketDto> CreateAsync(
        CreateTicketRequest request,
        CancellationToken cancellationToken =
            default);

    Task<TicketOperationResult> CloseAsync(
        int ticketId,
        CancellationToken cancellationToken =
            default);

    Task<TicketOperationResult> ReopenAsync(
        int ticketId,
        CancellationToken cancellationToken =
            default);

    Task<TicketOperationResult> DeleteAsync(
        int ticketId,
        CancellationToken cancellationToken =
            default);
}
```

Supprime les anciennes copies du projet serveur après avoir corrigé leurs références.

Une même classe ne doit pas exister à la fois dans deux namespaces différents, au risque de créer des erreurs subtiles où deux types portent le même nom sans être réellement compatibles.

---

# 10. Ce qui reste uniquement sur le serveur

Les éléments suivants restent dans `MiniHelpDesk` :

```text
Models/Ticket.cs
Data/HelpDeskDbContext.cs
Data/HelpDeskDatabaseSeeder.cs

Services/ITicketService.cs
Services/DatabaseTicketService.cs

Security/TicketAccessContext.cs
Security/DemoUsers.cs
Security/AccountEndpoints.cs

Api/TicketApi.cs

Clients/ServerTicketClient.cs
```

La classe métier `Ticket` doit maintenant importer l’énumération partagée :

```csharp
using MiniHelpDesk.Shared.Models;

namespace MiniHelpDesk.Models;

public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public string Description { get; set; } = "";

    public TicketPriority Priority { get; set; }

    public bool IsClosed { get; set; }

    public DateTime CreatedAtUtc { get; set; }

    public string OwnerId { get; set; } = "";

    public string OwnerName { get; set; } = "";
}
```

Le serveur conserve les données sensibles et le fonctionnement métier.

Le projet partagé ne contient que des contrats pouvant être envoyés au navigateur.

---

# 11. Déplacer le modèle du formulaire

Déplace :

```text
NewTicketFormModel.cs
```

vers :

```text
MiniHelpDesk.Client/Models/NewTicketFormModel.cs
```

Son namespace devient :

```csharp
using System.ComponentModel.DataAnnotations;
using MiniHelpDesk.Shared.Models;

namespace MiniHelpDesk.Client.Models;

public sealed class NewTicketFormModel
{
    // Mêmes propriétés et annotations
    // que dans la version précédente.
}
```

Ce modèle appartient à l’interface.

L’API ne le reçoit jamais directement. Elle reçoit :

```text
CreateTicketRequest
```

Le formulaire et le contrat réseau restent donc deux concepts séparés.

---

# 12. Déplacer les composants

Déplace :

```text
MiniHelpDesk/Components/Pages/Tickets.razor
MiniHelpDesk/Components/Pages/Tickets.razor.css
```

vers :

```text
MiniHelpDesk.Client/Pages/Tickets.razor
MiniHelpDesk.Client/Pages/Tickets.razor.css
```

Déplace également :

```text
MiniHelpDesk/Components/Tickets/TicketCard.razor
MiniHelpDesk/Components/Tickets/TicketCard.razor.css
```

vers :

```text
MiniHelpDesk.Client/Components/Tickets/TicketCard.razor
MiniHelpDesk.Client/Components/Tickets/TicketCard.razor.css
```

Supprime bien les anciennes copies du projet serveur.

Deux composants routables possédant tous les deux :

```razor
@page "/tickets"
```

provoqueraient une route ambiguë.

Les composants WebAssembly ou Auto doivent résider dans `.Client`, tandis que les pages purement serveur peuvent rester dans le projet principal.

---

# 13. Le fichier `_Imports.razor` du client

Crée ou remplace :

```text
MiniHelpDesk.Client/_Imports.razor
```

par :

```razor
@using System.Net
@using System.Net.Http
@using System.Net.Http.Json

@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Components
@using Microsoft.AspNetCore.Components.Authorization
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Web

@using MiniHelpDesk.Client.Models
@using MiniHelpDesk.Client.Components.Tickets

@using MiniHelpDesk.Shared.Clients
@using MiniHelpDesk.Shared.Contracts
@using MiniHelpDesk.Shared.Models

@using static
    Microsoft.AspNetCore.Components.Web.RenderMode
```

Chaque projet compile ses propres composants. Il possède donc son propre `_Imports.razor`.

---

# 14. Rendre la page Auto

Au début de `MiniHelpDesk.Client/Pages/Tickets.razor`, utilise :

```razor
@page "/tickets"

@attribute [Authorize]

@rendermode InteractiveAuto

@inject ITicketClient TicketClient
@inject ILogger<Tickets> Logger
```

Ajoute sous le titre une indication temporaire :

```razor
<p class="renderer-information">
    Renderer actuel :
    <strong>@RendererInfo.Name</strong>

    —

    Interactif :
    <strong>
        @(RendererInfo.IsInteractive
            ? "oui"
            : "non")
    </strong>
</p>
```

Cette zone nous permettra de voir :

```text
Static
Server
WebAssembly
```

selon le moment et la visite.

La page elle-même ne contient aucune dépendance directe envers :

```text
HttpClient
DbContext
HttpContext
SQLite
ClaimsPrincipal
```

Elle dépend uniquement de :

```text
ITicketClient
```

Elle est donc compatible avec les deux environnements.

---

# 15. Adapter `TicketCard`

Le composant déplacé utilise toujours :

```csharp
TicketDto
EventCallback<TicketDto>
TicketPriority
```

Ces types viennent désormais de `MiniHelpDesk.Shared`.

Son code métier ne doit pas dépendre du renderer.

Il se contente :

* d’afficher le DTO ;
* de déclencher des callbacks ;
* de recevoir `IsBusy`.

Le parent `Tickets.razor` et les cartes font partie du même arbre interactif Auto. Leurs `EventCallback` restent donc valides.

Nous n’essayons pas de faire de `TicketCard` une frontière de rendu différente de son parent.

---

# 16. Configurer le projet serveur pour WebAssembly

Dans le `Program.cs` serveur, la configuration Razor doit activer les deux moteurs :

```csharp
builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents()
    .AddInteractiveWebAssemblyComponents()
    .AddAuthenticationStateSerialization();
```

`AddAuthenticationStateSerialization` transfère vers le client une représentation de l’état d’authentification produit par le serveur.

Par défaut, Blazor sérialise notamment le nom et les rôles nécessaires à l’affichage client. Le projet `.Client` devra effectuer l’opération inverse.

Conserve également :

```csharp
builder.Services
    .AddCascadingAuthenticationState();
```

Le serveur utilise toujours l’état d’authentification dans les composants rendus sur le serveur.

---

# 17. Configurer la découverte du projet client

La fin de `Program.cs` devient :

```csharp
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode()
    .AddInteractiveWebAssemblyRenderMode()
    .AddAdditionalAssemblies(
        typeof(
            MiniHelpDesk.Client._Imports)
        .Assembly);
```

Les deux appels :

```csharp
.AddInteractiveServerRenderMode()
.AddInteractiveWebAssemblyRenderMode()
```

activent respectivement les renderers Server et WebAssembly.

Auto peut alors choisir entre eux.

`AddAdditionalAssemblies` permet au serveur de découvrir les composants routables compilés dans le projet client. Les applications créées par le modèle Auto utilisent cette même association entre le projet hôte et l’assembly `.Client`.

---

# 18. Enregistrer le client serveur

Dans le conteneur du projet principal, conserve :

```csharp
builder.Services.AddScoped<
    ITicketClient,
    ServerTicketClient>();
```

N’enregistre plus `HttpTicketClient` dans le projet serveur.

Pendant le prérendu et l’exécution Interactive Server, la page demande :

```text
ITicketClient
```

et reçoit :

```text
ServerTicketClient
```

Le trajet est direct :

```text
Tickets.razor côté serveur
        ↓
ServerTicketClient
        ↓
ITicketService
        ↓
SQLite
```

Aucune requête HTTP interne n’est nécessaire dans ce mode.

---

# 19. Le `Program.cs` du client

Remplace le contenu de :

```text
MiniHelpDesk.Client/Program.cs
```

par :

```csharp
using Microsoft.AspNetCore.Components.Authorization;
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;

using MiniHelpDesk.Client.Clients;
using MiniHelpDesk.Shared.Clients;

var builder =
    WebAssemblyHostBuilder.CreateDefault(args);

builder.Services.AddAuthorizationCore();

builder.Services
    .AddCascadingAuthenticationState();

builder.Services
    .AddAuthenticationStateDeserialization();

builder.Services.AddScoped(
    _ => new HttpClient
    {
        BaseAddress =
            new Uri(
                builder.HostEnvironment.BaseAddress)
    });

builder.Services.AddScoped<
    ITicketClient,
    HttpTicketClient>();

await builder.Build().RunAsync();
```

Nous ne trouvons pas :

```csharp
builder.RootComponents.Add<App>("#app");
```

Le projet client n’est pas une application autonome possédant sa propre racine HTML.

Il démarre le runtime WebAssembly et enregistre les services utilisés par les composants clients. La conversion officielle d’une application WebAssembly vers une Blazor Web App retire justement l’enregistrement autonome du composant racine.

---

# 20. L’état d’authentification côté client

Le serveur utilise :

```csharp
.AddAuthenticationStateSerialization()
```

Le client utilise :

```csharp
.AddAuthenticationStateDeserialization()
```

Le trajet devient :

```text
Cookie vérifié sur le serveur
        ↓
ClaimsPrincipal serveur
        ↓ sérialisation
État de composant persistant
        ↓
Runtime WebAssembly
        ↓ désérialisation
AuthenticationStateProvider client
```

Le composant client peut donc utiliser :

```razor
@attribute [Authorize]
```

et :

```razor
<AuthorizeView>
```

L’état d’authentification client reflète l’identité serveur, mais il reste une information destinée à l’interface. Il ne devient jamais une preuve de sécurité pour l’API. Le code exécuté dans le navigateur peut être altéré.

Une nuance importante : l’état d’authentification désérialisé est normalement fixe pendant la durée de vie de l’application WebAssembly. Notre connexion et notre déconnexion provoquent un chargement complet de la page, ce qui recrée l’application cliente avec un état à jour.

---

# 21. Créer le client HTTP WebAssembly

Crée :

```text
MiniHelpDesk.Client/Clients/HttpTicketClient.cs
```

Ajoute les imports :

```csharp
using System.Net;
using System.Net.Http.Json;

using Microsoft.AspNetCore.Components.Forms;
using Microsoft.AspNetCore.Components.WebAssembly.Http;

using MiniHelpDesk.Shared.Clients;
using MiniHelpDesk.Shared.Contracts;
using MiniHelpDesk.Shared.Models;
```

Puis la classe :

```csharp
namespace MiniHelpDesk.Client.Clients;

public sealed class HttpTicketClient
    : ITicketClient
{
    private const string AntiforgeryHeader =
        "RequestVerificationToken";

    private readonly HttpClient httpClient;

    private readonly AntiforgeryStateProvider
        antiforgeryStateProvider;

    public HttpTicketClient(
        HttpClient httpClient,
        AntiforgeryStateProvider
            antiforgeryStateProvider)
    {
        this.httpClient = httpClient;

        this.antiforgeryStateProvider =
            antiforgeryStateProvider;
    }

    public async Task<IReadOnlyList<TicketDto>>
        GetAllAsync(
            CancellationToken cancellationToken =
                default)
    {
        using var request =
            CreateRequest(
                HttpMethod.Get,
                "api/tickets",
                includeAntiforgery: false);

        using var response =
            await httpClient.SendAsync(
                request,
                cancellationToken);

        response.EnsureSuccessStatusCode();

        return await response.Content
                .ReadFromJsonAsync<
                    List<TicketDto>>(
                    cancellationToken:
                        cancellationToken)
            ?? [];
    }

    public async Task<TicketDto> CreateAsync(
        CreateTicketRequest ticket,
        CancellationToken cancellationToken =
            default)
    {
        using var request =
            CreateRequest(
                HttpMethod.Post,
                "api/tickets",
                includeAntiforgery: true);

        request.Content =
            JsonContent.Create(ticket);

        using var response =
            await httpClient.SendAsync(
                request,
                cancellationToken);

        response.EnsureSuccessStatusCode();

        return await response.Content
                .ReadFromJsonAsync<TicketDto>(
                    cancellationToken:
                        cancellationToken)
            ?? throw new InvalidOperationException(
                "L’API n’a renvoyé aucun ticket.");
    }

    public Task<TicketOperationResult>
        CloseAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        return SendActionAsync(
            HttpMethod.Put,
            $"api/tickets/{ticketId}/close",
            cancellationToken);
    }

    public Task<TicketOperationResult>
        ReopenAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        return SendActionAsync(
            HttpMethod.Put,
            $"api/tickets/{ticketId}/reopen",
            cancellationToken);
    }

    public Task<TicketOperationResult>
        DeleteAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        return SendActionAsync(
            HttpMethod.Delete,
            $"api/tickets/{ticketId}",
            cancellationToken);
    }

    private async Task<TicketOperationResult>
        SendActionAsync(
            HttpMethod method,
            string requestUri,
            CancellationToken cancellationToken)
    {
        using var request =
            CreateRequest(
                method,
                requestUri,
                includeAntiforgery: true);

        using var response =
            await httpClient.SendAsync(
                request,
                cancellationToken);

        if (response.IsSuccessStatusCode)
        {
            return TicketOperationResult.Succeeded;
        }

        if (response.StatusCode ==
            HttpStatusCode.NotFound)
        {
            return TicketOperationResult.NotFound;
        }

        if (response.StatusCode ==
            HttpStatusCode.Forbidden)
        {
            return TicketOperationResult.Forbidden;
        }

        response.EnsureSuccessStatusCode();

        throw new InvalidOperationException(
            "Réponse HTTP inattendue.");
    }

    private HttpRequestMessage CreateRequest(
        HttpMethod method,
        string requestUri,
        bool includeAntiforgery)
    {
        var request =
            new HttpRequestMessage(
                method,
                requestUri);

        request.SetBrowserRequestCredentials(
            BrowserRequestCredentials.Include);

        request.Headers.Add(
            "X-Requested-With",
            "XMLHttpRequest");

        if (includeAntiforgery)
        {
            AddAntiforgeryHeader(request);
        }

        return request;
    }

    private void AddAntiforgeryHeader(
        HttpRequestMessage request)
    {
        var token =
            antiforgeryStateProvider
                .GetAntiforgeryToken();

        if (string.IsNullOrWhiteSpace(
            token?.RequestToken))
        {
            throw new InvalidOperationException(
                "Aucun jeton antiforgery " +
                "n’est disponible.");
        }

        request.Headers.Add(
            AntiforgeryHeader,
            token.RequestToken);
    }
}
```

`AntiforgeryStateProvider` expose le jeton associé à la session courante. Blazor conserve ce jeton dans l’état du composant afin qu’il soit accessible aux composants interactifs, y compris lorsqu’ils n’ont plus accès à la requête HTTP originale.

`SetBrowserRequestCredentials(Include)` demande explicitement au navigateur d’inclure les cookies dans les appels HTTP. C’est le navigateur qui envoie le cookie `HttpOnly` ; le code WebAssembly n’a pas besoin de le lire et ne peut normalement pas le faire. La documentation des appels d’API Blazor montre cette configuration des credentials du navigateur pour les requêtes authentifiées.

---

# 22. Pourquoi ajouter un jeton antiforgery ?

![Protection antiforgery d’un client WebAssembly](ressources/antiforgery-client-webassembly.png)

Notre authentification utilise un cookie.

Le navigateur attache automatiquement ce cookie aux requêtes adressées au site.

Cette commodité crée un risque : un autre site pourrait tenter de provoquer une action en profitant de la session déjà ouverte de l’utilisateur.

Le jeton antiforgery ajoute une seconde valeur que l’attaquant ne peut pas simplement provoquer par l’envoi automatique du cookie.

Le client envoie donc :

```text
Cookie d’authentification
+
en-tête RequestVerificationToken
```

Les API utilisant l’authentification par cookie doivent tenir compte du risque CSRF. La documentation Blazor montre l’ajout du `RequestToken` dans un en-tête `RequestVerificationToken` pour les appels HTTP.

---

# 23. Configurer l’en-tête côté serveur

Dans le `Program.cs` serveur, ajoute :

```csharp
builder.Services.AddAntiforgery(
    options =>
    {
        options.HeaderName =
            "RequestVerificationToken";
    });
```

Place cette configuration avant :

```csharp
var app = builder.Build();
```

Conserve l’ordre :

```csharp
app.UseAuthentication();
app.UseAuthorization();
app.UseAntiforgery();
```

Lorsque l’antiforgery middleware est configuré manuellement, il doit être placé après l’authentification et l’autorisation.

---

# 24. Valider le jeton dans l’API

Les endpoints JSON de notre API doivent vérifier explicitement le jeton pour les opérations qui modifient l’état.

Ajoute dans `TicketApi.cs` :

```csharp
using Microsoft.AspNetCore.Antiforgery;
```

Puis cette méthode :

```csharp
private static async Task<IResult?>
    ValidateAntiforgeryAsync(
        HttpContext httpContext,
        IAntiforgery antiforgery)
{
    try
    {
        await antiforgery
            .ValidateRequestAsync(
                httpContext);

        return null;
    }
    catch (
        AntiforgeryValidationException)
    {
        return Results.BadRequest(
            new
            {
                error =
                    "Jeton antiforgery " +
                    "absent ou invalide."
            });
    }
}
```

`ValidateRequestAsync` lève une `AntiforgeryValidationException` lorsque la requête ne contient pas un jeton valide.

Au début de l’endpoint de création, ajoute les deux paramètres :

```csharp
HttpContext httpContext,
IAntiforgery antiforgery,
```

puis :

```csharp
var antiforgeryError =
    await ValidateAntiforgeryAsync(
        httpContext,
        antiforgery);

if (antiforgeryError is not null)
{
    return antiforgeryError;
}
```

Fais la même chose pour :

```text
CloseAsync
ReopenAsync
DeleteAsync
```

Nous ne demandons pas de jeton pour :

```text
GET /api/tickets
```

car cette opération ne doit pas modifier l’état.

Pour `DELETE`, une validation explicite est particulièrement utile : les parcours automatiques de l’antiforgery middleware ne couvrent pas nécessairement tous les verbes de la même manière, tandis que `IAntiforgery.ValidateRequestAsync` permet une vérification explicite.

---

# 25. L’endpoint de création adapté

La signature devient par exemple :

```csharp
private static async Task<IResult>
    CreateAsync(
        CreateTicketRequest request,
        ClaimsPrincipal user,
        ITicketService ticketService,
        HttpContext httpContext,
        IAntiforgery antiforgery,
        CancellationToken cancellationToken)
{
    var antiforgeryError =
        await ValidateAntiforgeryAsync(
            httpContext,
            antiforgery);

    if (antiforgeryError is not null)
    {
        return antiforgeryError;
    }

    var access =
        user.ToTicketAccessContext();

    var ticket =
        await ticketService.CreateAsync(
            request.Title,
            request.Description,
            request.Priority!.Value,
            access,
            cancellationToken);

    return Results.Created(
        $"/api/tickets/{ticket.Id}",
        ToDto(ticket));
}
```

L’autorisation et l’antiforgery ne répondent pas à la même menace :

```text
Autorisation
→ cet utilisateur a-t-il le droit ?

Antiforgery
→ la requête provient-elle d’un parcours
  légitime de notre application ?
```

Les deux sont nécessaires dans une application authentifiée par cookie.

---

# 26. Vérifier le lien CSS dans `App.razor`

Le projet serveur doit conserver une référence à son bundle CSS :

```razor
<link
    rel="stylesheet"
    href="@Assets["MiniHelpDesk.styles.css"]" />
```

Grâce à :

```xml
<StaticWebAssetProjectMode>
  Default
</StaticWebAssetProjectMode>
```

les feuilles CSS isolées du projet client sont intégrées au bundle géré par l’hôte.

Tu ne dois normalement pas ajouter manuellement :

```text
MiniHelpDesk.Client.styles.css
```

Le mode de projet statique du `.Client` est précisément prévu pour que ses ressources se comportent comme une partie de l’application hôte.

---

# 27. Corriger les namespaces du serveur

Le projet serveur doit désormais importer les namespaces partagés.

Par exemple, dans `TicketApi.cs` :

```csharp
using MiniHelpDesk.Shared.Contracts;
using MiniHelpDesk.Shared.Models;
```

Dans `ITicketService.cs` :

```csharp
using MiniHelpDesk.Shared.Models;
```

Dans `ServerTicketClient.cs` :

```csharp
using MiniHelpDesk.Shared.Clients;
using MiniHelpDesk.Shared.Contracts;
using MiniHelpDesk.Shared.Models;
```

La page client ne doit jamais importer :

```csharp
MiniHelpDesk.Services
MiniHelpDesk.Data
MiniHelpDesk.Security
```

Si elle le fait, cela signifie probablement qu’une responsabilité serveur a franchi la frontière vers le navigateur.

---

# 28. Compiler toute la solution

Depuis le dossier contenant la solution, exécute :

```bash
dotnet clean MiniHelpDesk.sln
```

Puis :

```bash
dotnet build MiniHelpDesk.sln
```

Les erreurs les plus probables à cette étape sont :

```text
ancien namespace encore utilisé ;

fichier non supprimé dans le serveur ;

référence Shared oubliée ;

référence Client oubliée ;

classe HttpTicketClient encore présente
dans le projet serveur ;

deux routes /tickets.
```

Corrige-les une par une.

Une migration de structure est rarement difficile conceptuellement. Elle est surtout championne du monde du namespace oublié dans un coin.

---

# 29. Lancer uniquement le projet serveur

Exécute :

```bash
dotnet watch \
    --project MiniHelpDesk/MiniHelpDesk.csproj
```

Il ne faut pas lancer directement :

```text
MiniHelpDesk.Client
```

Le projet serveur :

* héberge l’application ;
* sert les ressources WebAssembly ;
* expose l’API ;
* gère les cookies ;
* ouvre SQLite.

Le `.Client` fournit son code au serveur pendant la compilation et la publication.

---

# 30. Tester la première visite

Ouvre une fenêtre privée du navigateur afin de partir avec un cache vide.

Connecte-toi en tant qu’Alice.

Ouvre :

```text
/tickets
```

Tu peux d’abord observer :

```text
Renderer actuel : Static
Interactif : non
```

pendant le prérendu.

Puis la page devient interactive sur le serveur :

```text
Renderer actuel : Server
Interactif : oui
```

Dans cette phase :

```text
Tickets.razor
    ↓
ServerTicketClient
    ↓
ITicketService
```

Les requêtes CRUD vers `/api/tickets` ne sont pas nécessaires pour le fonctionnement du composant serveur.

Interactive Auto utilise normalement Interactive Server lors de la première activation pendant que le bundle WebAssembly est téléchargé.

---

# 31. Observer le téléchargement WebAssembly

Ouvre les outils de développement, puis l’onglet réseau.

Recherche :

```text
_framework
```

Tu dois voir des ressources WebAssembly et .NET téléchargées par le navigateur.

Le projet `.Client` fournit le runtime et les assemblies nécessaires au renderer WebAssembly.

Attends que les téléchargements soient terminés.

Navigue vers l’accueil, puis reviens à `/tickets`, ou effectue une nouvelle visite.

La page peut maintenant afficher :

```text
Renderer actuel : WebAssembly
Interactif : oui
```

---

# 32. Observer les appels API côté navigateur

Quand le renderer est WebAssembly, charge ou modifie les tickets.

Cette fois, l’onglet réseau doit montrer :

```text
GET    /api/tickets
POST   /api/tickets
PUT    /api/tickets/{id}/close
DELETE /api/tickets/{id}
```

Le trajet est désormais :

```text
Tickets.razor dans le navigateur
        ↓
HttpTicketClient
        ↓ HTTP + cookie + antiforgery
TicketApi
        ↓
DatabaseTicketService
        ↓
SQLite
```

Le même composant fonctionne donc avec une infrastructure différente, sans tester lui-même :

```csharp
if (jeSuisDansLeNavigateur)
```

L’injection de dépendances effectue le choix.

---

# 33. Tester l’authentification en WebAssembly

Alice doit toujours voir uniquement ses propres tickets.

Le client WebAssembly connaît un état d’authentification suffisant pour adapter l’interface.

Mais l’API reçoit également le cookie et reconstruit l’identité côté serveur.

La véritable filtration continue à être appliquée dans :

```csharp
DatabaseTicketService.GetVisibleAsync
```

Si un utilisateur modifie le code WebAssembly ou construit sa propre requête, l’API refait toutes les vérifications. Le code d’autorisation client ne peut pas être considéré comme fiable.

---

# 34. Tester une requête sans antiforgery

En étant connecté, ouvre la console du navigateur et envoie volontairement :

```javascript
await fetch(
    "/api/tickets/1/close",
    {
        method: "PUT",
        credentials: "include"
    });
```

Le cookie est transmis, mais aucun en-tête antiforgery n’est présent.

La réponse doit être :

```text
400 Bad Request
```

En passant par `HttpTicketClient`, la requête légitime contient :

```text
RequestVerificationToken
```

et peut être traitée.

---

# 35. Tester un accès interdit

Connecte-toi comme Alice.

Essaie d’appeler l’identifiant d’un ticket appartenant à Bob.

Même avec :

* un cookie valide ;
* un jeton antiforgery valide ;

le serveur doit répondre :

```text
403 Forbidden
```

Le jeton antiforgery ne donne aucun droit supplémentaire.

Il prouve seulement que la requête possède le contexte attendu.

La vérification de propriété reste indépendante :

```csharp
ticket.OwnerId == access.UserId
```

---

# 36. La connexion et la déconnexion doivent recharger l’application

Notre formulaire de connexion provoque une véritable navigation HTTP.

La déconnexion aussi.

C’est souhaitable, car une nouvelle application WebAssembly est créée avec le nouvel état d’authentification.

Le client ne doit pas simplement modifier localement :

```text
Utilisateur = Alice
```

sans que le serveur ait réellement créé ou supprimé le cookie.

Le serveur demeure l’autorité sur l’identité.

---

# 37. Ce qui est réellement automatique

![Première visite et visites suivantes en Interactive Auto](ressources/fonctionnement-interactive-auto.png)

Interactive Auto choisit le renderer.

Mais il ne rend pas automatiquement compatible tout le code de l’application.

Nous avons dû préparer :

```text
un projet .Client ;

des contrats partagés ;

un composant compatible navigateur ;

une implémentation serveur ;

une implémentation HTTP cliente ;

une API sécurisée ;

le transfert de l’état d’authentification ;

l’antiforgery ;

les ressources statiques clientes.
```

Auto automatise le choix du moteur.

Il n’automatise pas l’architecture nécessaire pour que les deux moteurs puissent exécuter correctement le même composant.

---

# 38. Ce qui s’exécute où

## Toujours sur le serveur

```text
Program.cs serveur
TicketApi
DatabaseTicketService
HelpDeskDbContext
SQLite
AccountEndpoints
validation des cookies
autorisation réelle
contrôle des propriétaires
```

## Serveur ou navigateur selon Auto

```text
Tickets.razor
TicketCard.razor
NewTicketFormModel
recherche locale
état isBusy
messages d’interface
validation interactive
```

## Partagé comme types

```text
TicketDto
CreateTicketRequest
TicketPriority
TicketOperationResult
ITicketClient
```

## Uniquement dans le navigateur

```text
HttpTicketClient
HttpClient WebAssembly
envoi des requêtes fetch
lecture du jeton antiforgery client
```

## Uniquement pendant l’exécution serveur

```text
ServerTicketClient
AuthenticationStateProvider serveur
appel direct à ITicketService
```

---

# 39. L’architecture finale du chapitre

```text
                         MiniHelpDesk.Shared
                  ┌─────────────┴─────────────┐
                  │                           │
          MiniHelpDesk                  MiniHelpDesk.Client
          serveur                       navigateur
                  │                           │
       ServerTicketClient              HttpTicketClient
                  │                           │
                  │                     HTTP + JSON
                  │                           │
                  └──────────┐       ┌────────┘
                             ↓       ↓
                           TicketApi
                              ↓
                       ITicketService
                              ↓
                   DatabaseTicketService
                              ↓
                         EF Core
                              ↓
                           SQLite
```

`Tickets.razor` se trouve dans `MiniHelpDesk.Client`.

Lorsqu’il est prérendu ou exécuté en Interactive Server, le conteneur serveur lui fournit `ServerTicketClient`.

Lorsqu’il est exécuté en WebAssembly, le conteneur client lui fournit `HttpTicketClient`.

```text
Même interface
Même composant
Deux implémentations
Deux lieux d’exécution
```

C’est une application Blazor réellement hybride.

---

# 40. Problèmes fréquents

## Le serveur ne trouve pas `/tickets`

Vérifie :

```csharp
.AddAdditionalAssemblies(
    typeof(MiniHelpDesk.Client._Imports)
        .Assembly)
```

et la référence du projet serveur vers `.Client`.

## La page fonctionne sur le serveur, mais échoue en WebAssembly

Un service a probablement été enregistré uniquement dans le projet serveur.

Vérifie le `Program.cs` client.

## `ITicketClient` est introuvable

Vérifie la référence vers `MiniHelpDesk.Shared` et son namespace :

```csharp
MiniHelpDesk.Shared.Clients
```

## Le navigateur reçoit `401`

Vérifie que :

* l’utilisateur est connecté ;
* le cookie est envoyé ;
* `SetBrowserRequestCredentials` est utilisé ;
* l’API possède `RequireAuthorization`.

## Le navigateur reçoit `400`

Vérifie l’en-tête :

```text
RequestVerificationToken
```

et la présence d’un jeton dans `AntiforgeryStateProvider`.

## Les styles ont disparu

Vérifie :

```xml
<StaticWebAssetProjectMode>
  Default
</StaticWebAssetProjectMode>
```

et le lien vers :

```text
MiniHelpDesk.styles.css
```

dans `App.razor`.

## Le projet signale deux routes `/tickets`

Une ancienne copie de `Tickets.razor` existe encore dans le projet serveur.

---

# 41. Ce qu’il faut retenir

Interactive Auto exige un projet `.Client`.

Les composants Auto doivent être compilés depuis ce projet afin d’être inclus dans le paquet WebAssembly.

Le serveur et le navigateur disposent de deux conteneurs d’injection de dépendances distincts.

Le même composant peut demander :

```csharp
ITicketClient
```

et recevoir :

```text
ServerTicketClient
```

sur le serveur, ou :

```text
HttpTicketClient
```

dans le navigateur.

Les DTO, les contrats de requête, les énumérations et l’interface cliente sont placés dans un projet partagé.

Les classes suivantes restent exclusivement côté serveur :

```text
DbContext
entités internes
services métier
gestion des cookies
contrôles d’autorisation
```

L’état d’authentification est sérialisé par le serveur puis désérialisé dans le client pour adapter l’interface.

Cet état client ne constitue jamais une preuve de sécurité.

Les appels WebAssembly utilisent l’API sécurisée.

Le navigateur transmet le cookie d’authentification, tandis que le client ajoute un jeton antiforgery aux opérations de modification.

Le serveur vérifie séparément :

```text
l’identité ;
le jeton antiforgery ;
le rôle ;
la propriété de la ressource ;
la validité des données.
```

La phrase essentielle du chapitre est :

> **Interactive Auto permet au même composant de fonctionner d’abord sur le serveur puis dans le navigateur, à condition que ses dépendances soient abstraites et qu’une implémentation adaptée soit enregistrée dans chacun des deux environnements.**
