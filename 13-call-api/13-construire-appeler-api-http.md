# Cours 13 — Construire et appeler une API HTTP

Jusqu’à présent, notre composant appelle directement le service :

```text
Tickets.razor
      ↓ appel C#
ITicketService
      ↓
InMemoryTicketService
      ↓
Liste en mémoire
```

Par exemple :

```csharp
await TicketService.GetAllAsync();
```

Tout se déroule à l’intérieur du même processus .NET. Aucune requête HTTP n’est envoyée.

Cette architecture convient à un composant exécuté sur le serveur. Mais elle pose un problème pour le futur.

Lorsque notre composant fonctionnera en WebAssembly, son code s’exécutera dans le navigateur de l’utilisateur. Le navigateur ne pourra pas injecter directement un service serveur ni accéder à la mémoire de l’application.

Nous aurons besoin d’une frontière accessible par le réseau :

```text
Composant Blazor
      ↓ requête HTTP
API ASP.NET Core
      ↓ appel C#
ITicketService
      ↓
Données
```

C’est cette API que nous allons construire.

---

# 1. Qu’est-ce qu’une API ?

API signifie :

```text
Application Programming Interface
```

Une API est une interface destinée à permettre la communication entre des programmes.

Dans notre cas, l’API proposera des adresses comme :

```text
GET    /api/tickets
POST   /api/tickets
PUT    /api/tickets/3/close
PUT    /api/tickets/3/reopen
DELETE /api/tickets/3
```

Chaque adresse correspond à une opération.

Le navigateur ou un autre programme peut envoyer une requête à l’une de ces adresses.

L’API reçoit la demande, vérifie les données, appelle le service, puis produit une réponse HTTP.

```text
Client
  ↓ requête
Endpoint de l’API
  ↓
Service métier
  ↓
Réponse de l’API
  ↓
Client
```

Un **endpoint** est un point d’entrée HTTP précis de l’application.

Par exemple :

```text
GET /api/tickets
```

est un endpoint permettant d’obtenir les tickets.

ASP.NET Core permet notamment de créer ces endpoints avec les **Minimal APIs**, une manière légère de relier des routes HTTP à des méthodes C#. Les groupes de routes créés avec `MapGroup` permettent de partager un préfixe commun et d’éviter de répéter `/api/tickets` sur chaque endpoint.

---

# 2. Les verbes HTTP

![Verbes et réponses d’une API HTTP de tickets](ressources/fondamentaux-api-http.png)

Une requête HTTP contient un verbe indiquant l’intention générale.

## `GET`

```text
GET /api/tickets
```

signifie :

> Donne-moi les tickets.

`GET` sert principalement à lire une ressource.

Il ne devrait normalement pas modifier les données.

---

## `POST`

```text
POST /api/tickets
```

signifie ici :

> Crée un nouveau ticket à partir des données envoyées.

Le corps de la requête contiendra les informations du ticket.

---

## `PUT`

```text
PUT /api/tickets/3/close
```

demande ici une modification de l’état du ticket numéro 3.

Dans une API strictement REST, `PUT` est souvent utilisé pour remplacer ou définir l’état d’une ressource de manière idempotente.

Le mot **idempotent** signifie qu’exécuter plusieurs fois la même requête produit le même état final.

Fermer deux fois un ticket déjà fermé ne devrait pas créer deux fermetures différentes :

```text
Première requête
→ ticket fermé

Deuxième requête identique
→ ticket toujours fermé
```

---

## `DELETE`

```text
DELETE /api/tickets/3
```

signifie :

> Supprime le ticket numéro 3.

---

# 3. Les réponses HTTP

L’API ne renvoie pas seulement des données. Elle renvoie aussi un code de statut.

Nous utiliserons notamment :

```text
200 OK
→ la lecture a réussi

201 Created
→ une ressource a été créée

204 No Content
→ l’opération a réussi, sans contenu à renvoyer

400 Bad Request
→ les données envoyées sont invalides

404 Not Found
→ le ticket demandé n’existe pas

500 Internal Server Error
→ une erreur inattendue s’est produite
```

Une Minimal API peut renvoyer un objet C# qui sera sérialisé en JSON, ou un résultat explicite comme `Results.Ok`, `Results.Created`, `Results.NoContent` ou `Results.NotFound`.

---

# 4. Qu’est-ce que JSON ?

JSON est un format texte utilisé pour échanger des données.

JSON signifie :

```text
JavaScript Object Notation
```

Malgré son nom, JSON est utilisé par presque tous les langages modernes, dont C#.

Un ticket peut être représenté ainsi :

```json
{
  "id": 1,
  "title": "Imprimante bloquée",
  "description": "L’imprimante ne répond plus.",
  "priority": 1,
  "isClosed": false
}
```

Le client reçoit ce texte, puis le transforme en objet C#.

Dans l’autre direction, le client transforme un objet C# en JSON avant de l’envoyer.

```text
Objet C#
   ↓ sérialisation
JSON

JSON
   ↓ désérialisation
Objet C#
```

La **sérialisation** transforme un objet en une forme transportable.

La **désérialisation** reconstruit l’objet à partir des données reçues.

---

# 5. Pourquoi ne pas exposer directement `Ticket` ?

Notre classe `Ticket` appartient au fonctionnement interne du serveur.

Elle représente actuellement la donnée stockée par `InMemoryTicketService`.

Nous pourrions la renvoyer directement par l’API, mais cela créerait un couplage fort entre :

```text
le stockage interne du serveur ;
le contrat HTTP ;
l’interface Blazor.
```

Si nous ajoutons plus tard une propriété interne comme :

```csharp
public string InternalAuditComment { get; set; }
```

nous ne voulons pas qu’elle soit automatiquement envoyée à tous les clients.

Nous allons donc créer des objets spécialement destinés aux échanges HTTP.

On les appelle souvent des :

```text
DTO
```

DTO signifie :

```text
Data Transfer Object
```

c’est-à-dire :

> objet de transfert de données.

---

# 6. Les différents modèles de l’application

Notre projet possédera maintenant quatre représentations différentes.

```text
NewTicketFormModel
→ état temporaire du formulaire Blazor

CreateTicketRequest
→ données envoyées dans la requête HTTP

Ticket
→ modèle interne utilisé par le service serveur

TicketDto
→ données renvoyées par l’API
```

À première vue, cela peut sembler répétitif.

Mais chaque objet représente une frontière différente.

```text
Interface
   ↓
NewTicketFormModel
   ↓ transformation
CreateTicketRequest
   ↓ HTTP
API
   ↓ transformation
Ticket
   ↓ transformation
TicketDto
   ↓ HTTP
Interface
```

Cette séparation évite qu’un changement interne soit automatiquement exposé sur le réseau.

---

# 7. Créer le dossier `Contracts`

À la racine du projet, crée :

```text
Contracts
```

La structure devient :

```text
MiniHelpDesk
├── Api
├── Components
├── Contracts
├── Models
├── Services
└── Program.cs
```

Le dossier `Contracts` contiendra les objets constituant le contrat HTTP.

Crée :

```text
Contracts/TicketDto.cs
```

avec :

```csharp
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Contracts;

public sealed class TicketDto
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public string Description { get; set; } = "";

    public TicketPriority Priority { get; set; }

    public bool IsClosed { get; set; }
}
```

Ce DTO contient uniquement les informations que l’API accepte de renvoyer.

---

# 8. Créer la requête de création

Crée :

```text
Contracts/CreateTicketRequest.cs
```

Ajoute :

```csharp
using System.ComponentModel.DataAnnotations;
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Contracts;

public sealed class CreateTicketRequest
{
    [Required(
        ErrorMessage = "Le titre est obligatoire.")]

    [StringLength(
        100,
        MinimumLength = 5,
        ErrorMessage =
            "Le titre doit contenir entre 5 et 100 caractères.")]

    public string Title { get; set; } = "";

    [Required(
        ErrorMessage = "La description est obligatoire.")]

    [StringLength(
        500,
        MinimumLength = 10,
        ErrorMessage =
            "La description doit contenir entre 10 et 500 caractères.")]

    public string Description { get; set; } = "";

    [Required(
        ErrorMessage = "Sélectionnez une priorité.")]

    public TicketPriority? Priority { get; set; }
}
```

Les règles ressemblent à celles du formulaire.

Cette répétition est volontaire.

```text
NewTicketFormModel
→ protège et guide l’interface

CreateTicketRequest
→ valide la frontière HTTP
```

Un client peut appeler directement l’API sans utiliser notre formulaire. L’API doit donc appliquer ses propres règles.

---

# 9. Activer la validation des Minimal APIs

.NET 10 fournit une validation intégrée pour les paramètres des Minimal APIs. Lorsqu’elle est activée, ASP.NET Core examine les annotations comme `[Required]` et `[StringLength]`. Si la validation échoue, le runtime renvoie automatiquement une réponse `400 Bad Request` contenant les détails des erreurs, sans appeler le gestionnaire de l’endpoint.

Dans le terminal, depuis la racine du projet, exécute :

```bash
dotnet add package Microsoft.Extensions.Validation
```

Puis ouvre `Program.cs` et ajoute :

```csharp
builder.Services.AddValidation();
```

Place cette ligne avant :

```csharp
var app = builder.Build();
```

Notre API validera ainsi automatiquement `CreateTicketRequest`.

---

# 10. Un changement important de durée de vie

Notre service est actuellement enregistré ainsi :

```csharp
builder.Services.AddScoped<
    ITicketService,
    InMemoryTicketService>();
```

Cela fonctionnait lorsque le composant appelait directement le service dans son circuit Blazor.

Mais l’API fonctionne avec des requêtes HTTP indépendantes.

Chaque requête HTTP possède sa propre portée :

```text
GET /api/tickets
→ portée HTTP A

POST /api/tickets
→ portée HTTP B

GET /api/tickets
→ portée HTTP C
```

Si `InMemoryTicketService` reste scoped, chaque requête peut recevoir une nouvelle instance contenant sa propre liste initiale.

Le résultat serait assez comique, mais pas très utile :

```text
POST crée un ticket dans l’instance B

GET suivant utilise l’instance C

Le ticket créé a disparu
```

Pour notre stockage temporaire en mémoire, nous allons donc utiliser une seule instance partagée par toute l’application :

```csharp
builder.Services.AddSingleton<
    ITicketService,
    InMemoryTicketService>();
```

Attention : cela signifie que tous les utilisateurs de l’API partageront la même liste.

Ce n’est pas notre architecture finale.

Quand nous utiliserons une base de données, le service pourra redevenir scoped et les données persistantes seront conservées par la base.

---

# 11. Le problème des accès simultanés

Un singleton peut être utilisé par plusieurs requêtes au même moment.

Imaginons :

```text
Alice crée un ticket
Bob supprime un ticket
Chloé charge la liste
```

Ces opérations peuvent arriver presque simultanément sur le serveur.

Une `List<Ticket>` n’est pas conçue pour être librement modifiée par plusieurs threads sans coordination.

Nous devons protéger les portions de code qui accèdent à la liste partagée.

Ajoute dans `InMemoryTicketService` :

```csharp
private readonly object syncRoot = new();
```

Le mot `syncRoot` désigne ici l’objet utilisé pour synchroniser les accès.

Nous utiliserons ensuite :

```csharp
lock (syncRoot)
{
    // Accès à la liste partagée.
}
```

Un bloc `lock` garantit qu’un seul thread à la fois peut entrer dans cette zone pour le même objet de verrouillage.

```text
Requête A entre dans lock
Requête B doit attendre
Requête A sort
Requête B peut entrer
```

Il ne faut pas placer un `await` à l’intérieur du `lock`.

Nous effectuons donc la latence asynchrone avant d’entrer dans la section protégée.

---

# 12. Adapter `GetAllAsync`

La méthode devient :

```csharp
public async Task<IReadOnlyList<Ticket>> GetAllAsync(
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    List<Ticket> snapshot;

    lock (syncRoot)
    {
        snapshot = CreateSnapshotUnsafe();
    }

    logger.LogInformation(
        "Lecture de {TicketCount} tickets.",
        snapshot.Count);

    return snapshot;
}
```

La méthode appelée :

```csharp
CreateSnapshotUnsafe()
```

porte le suffixe `Unsafe` pour rappeler qu’elle doit être appelée uniquement lorsque le verrou est déjà acquis.

```csharp
private List<Ticket> CreateSnapshotUnsafe()
{
    var snapshot =
        new List<Ticket>(tickets.Count);

    foreach (var ticket in tickets)
    {
        snapshot.Add(CopyTicket(ticket));
    }

    return snapshot;
}
```

---

# 13. Adapter la création

La méthode devient :

```csharp
public async Task<Ticket> CreateAsync(
    string title,
    string description,
    TicketPriority priority,
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    var normalizedTitle = title.Trim();
    var normalizedDescription = description.Trim();

    ValidateCreation(
        normalizedTitle,
        normalizedDescription,
        priority);

    Ticket createdTicket;

    lock (syncRoot)
    {
        var ticket = new Ticket
        {
            Id = nextTicketId,
            Title = normalizedTitle,
            Description = normalizedDescription,
            Priority = priority,
            IsClosed = false
        };

        tickets.Add(ticket);
        nextTicketId++;

        createdTicket = CopyTicket(ticket);
    }

    logger.LogInformation(
        "Ticket {TicketId} créé avec la priorité {Priority}.",
        createdTicket.Id,
        createdTicket.Priority);

    return createdTicket;
}
```

La création de l’identifiant et l’ajout à la liste se trouvent dans le même verrou.

Cela évite que deux requêtes lisent simultanément la même valeur de :

```csharp
nextTicketId
```

---

# 14. Adapter les changements d’état

La fermeture devient :

```csharp
public async Task<bool> CloseAsync(
    int ticketId,
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    var wasClosed = false;

    lock (syncRoot)
    {
        var ticket = FindByIdUnsafe(ticketId);

        if (ticket is not null)
        {
            ticket.IsClosed = true;
            wasClosed = true;
        }
    }

    if (wasClosed)
    {
        logger.LogInformation(
            "Ticket {TicketId} fermé.",
            ticketId);
    }
    else
    {
        logger.LogWarning(
            "Fermeture impossible : " +
            "ticket {TicketId} introuvable.",
            ticketId);
    }

    return wasClosed;
}
```

La réouverture suit le même principe :

```csharp
public async Task<bool> ReopenAsync(
    int ticketId,
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    var wasReopened = false;

    lock (syncRoot)
    {
        var ticket = FindByIdUnsafe(ticketId);

        if (ticket is not null)
        {
            ticket.IsClosed = false;
            wasReopened = true;
        }
    }

    if (wasReopened)
    {
        logger.LogInformation(
            "Ticket {TicketId} rouvert.",
            ticketId);
    }
    else
    {
        logger.LogWarning(
            "Réouverture impossible : " +
            "ticket {TicketId} introuvable.",
            ticketId);
    }

    return wasReopened;
}
```

La suppression devient :

```csharp
public async Task<bool> DeleteAsync(
    int ticketId,
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    var wasDeleted = false;

    lock (syncRoot)
    {
        var ticket = FindByIdUnsafe(ticketId);

        if (ticket is not null)
        {
            tickets.Remove(ticket);
            wasDeleted = true;
        }
    }

    if (wasDeleted)
    {
        logger.LogInformation(
            "Ticket {TicketId} supprimé.",
            ticketId);
    }
    else
    {
        logger.LogWarning(
            "Suppression impossible : " +
            "ticket {TicketId} introuvable.",
            ticketId);
    }

    return wasDeleted;
}
```

Et la recherche interne devient :

```csharp
private Ticket? FindByIdUnsafe(int ticketId)
{
    foreach (var ticket in tickets)
    {
        if (ticket.Id == ticketId)
        {
            return ticket;
        }
    }

    return null;
}
```

---

# 15. Créer le fichier de l’API

Crée un dossier :

```text
Api
```

Puis crée :

```text
Api/TicketApi.cs
```

Ajoute :

```csharp
using MiniHelpDesk.Contracts;
using MiniHelpDesk.Models;
using MiniHelpDesk.Services;

namespace MiniHelpDesk.Api;

public static class TicketApi
{
    public static RouteGroupBuilder MapTicketApi(
        this IEndpointRouteBuilder endpoints)
    {
        var group = endpoints
            .MapGroup("/api/tickets")
            .WithTags("Tickets");

        group.MapGet("/", GetAllAsync);

        group.MapPost("/", CreateAsync);

        group.MapPut(
            "/{id:int}/close",
            CloseAsync);

        group.MapPut(
            "/{id:int}/reopen",
            ReopenAsync);

        group.MapDelete(
            "/{id:int}",
            DeleteAsync);

        return group;
    }

    private static async Task<IResult> GetAllAsync(
        ITicketService ticketService,
        CancellationToken cancellationToken)
    {
        var tickets =
            await ticketService.GetAllAsync(
                cancellationToken);

        var response = new List<TicketDto>();

        foreach (var ticket in tickets)
        {
            response.Add(ToDto(ticket));
        }

        return Results.Ok(response);
    }

    private static async Task<IResult> CreateAsync(
        CreateTicketRequest request,
        ITicketService ticketService,
        CancellationToken cancellationToken)
    {
        var ticket =
            await ticketService.CreateAsync(
                request.Title,
                request.Description,
                request.Priority!.Value,
                cancellationToken);

        var response = ToDto(ticket);

        return Results.Created(
            $"/api/tickets/{response.Id}",
            response);
    }

    private static async Task<IResult> CloseAsync(
        int id,
        ITicketService ticketService,
        CancellationToken cancellationToken)
    {
        var wasClosed =
            await ticketService.CloseAsync(
                id,
                cancellationToken);

        return wasClosed
            ? Results.NoContent()
            : Results.NotFound();
    }

    private static async Task<IResult> ReopenAsync(
        int id,
        ITicketService ticketService,
        CancellationToken cancellationToken)
    {
        var wasReopened =
            await ticketService.ReopenAsync(
                id,
                cancellationToken);

        return wasReopened
            ? Results.NoContent()
            : Results.NotFound();
    }

    private static async Task<IResult> DeleteAsync(
        int id,
        ITicketService ticketService,
        CancellationToken cancellationToken)
    {
        var wasDeleted =
            await ticketService.DeleteAsync(
                id,
                cancellationToken);

        return wasDeleted
            ? Results.NoContent()
            : Results.NotFound();
    }

    private static TicketDto ToDto(Ticket ticket)
    {
        return new TicketDto
        {
            Id = ticket.Id,
            Title = ticket.Title,
            Description = ticket.Description,
            Priority = ticket.Priority,
            IsClosed = ticket.IsClosed
        };
    }
}
```

---

# 16. Comment les paramètres des endpoints sont-ils remplis ?

Prenons :

```csharp
private static async Task<IResult> CloseAsync(
    int id,
    ITicketService ticketService,
    CancellationToken cancellationToken)
```

ASP.NET Core détermine automatiquement l’origine de chaque paramètre.

```text
id
→ provient de l’adresse /{id:int}/close

ticketService
→ provient de l’injection de dépendances

cancellationToken
→ provient de la requête HTTP en cours
```

Pour la création :

```csharp
CreateTicketRequest request
```

est un type complexe utilisé par un endpoint `POST`.

ASP.NET Core reconstruit donc cet objet à partir du JSON contenu dans le corps de la requête.

Ce processus s’appelle la **liaison des paramètres**, ou *parameter binding*. Les Minimal APIs peuvent notamment alimenter leurs paramètres à partir de la route, de la query string, des en-têtes, du corps JSON et des services enregistrés dans le conteneur.

---

# 17. Relier l’API dans `Program.cs`

Ajoute en haut :

```csharp
using MiniHelpDesk.Api;
```

Puis remplace l’enregistrement scoped par :

```csharp
builder.Services.AddSingleton<
    ITicketService,
    InMemoryTicketService>();
```

Ajoute également :

```csharp
builder.Services.AddValidation();
```

Après la construction de l’application, ajoute :

```csharp
app.MapTicketApi();
```

avant :

```csharp
app.MapRazorComponents<App>()
```

La partie principale devient :

```csharp
using MiniHelpDesk.Api;
using MiniHelpDesk.Components;
using MiniHelpDesk.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents();

builder.Services.AddValidation();

builder.Services.AddSingleton<
    ITicketService,
    InMemoryTicketService>();

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseAntiforgery();

app.MapStaticAssets();

app.MapTicketApi();

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.Run();
```

L’application possède maintenant deux types de points d’entrée :

```text
Pages Blazor
→ /tickets

API HTTP
→ /api/tickets
```

---

# 18. Tester le premier endpoint dans le navigateur

Lance :

```bash
dotnet watch
```

Puis ouvre :

```text
https://localhost:TON_PORT/api/tickets
```

Le navigateur doit afficher du JSON ressemblant à :

```json
[
  {
    "id": 1,
    "title": "Imprimante bloquée",
    "description": "L’imprimante du deuxième étage ne répond plus.",
    "priority": 1,
    "isClosed": false
  },
  {
    "id": 2,
    "title": "Mot de passe oublié",
    "description": "L’utilisateur ne peut plus ouvrir sa session.",
    "priority": 2,
    "isClosed": true
  }
]
```

Tu viens d’appeler :

```text
GET /api/tickets
```

Le trajet a été :

```text
Navigateur
    ↓ GET
TicketApi.GetAllAsync
    ↓
ITicketService.GetAllAsync
    ↓
InMemoryTicketService
    ↓
TicketDto
    ↓ JSON
Navigateur
```

---

# 19. Créer un fichier de test HTTP

À la racine du projet, crée :

```text
MiniHelpDesk.http
```

Ajoute :

```http
@baseUrl = https://localhost:TON_PORT

### Lire les tickets

GET {{baseUrl}}/api/tickets


### Créer un ticket valide

POST {{baseUrl}}/api/tickets
Content-Type: application/json

{
  "title": "Connexion VPN impossible",
  "description": "La connexion échoue après la saisie du mot de passe.",
  "priority": 2
}


### Créer un ticket invalide

POST {{baseUrl}}/api/tickets
Content-Type: application/json

{
  "title": "Bug",
  "description": "",
  "priority": null
}


### Fermer le ticket 1

PUT {{baseUrl}}/api/tickets/1/close


### Rouvrir le ticket 1

PUT {{baseUrl}}/api/tickets/1/reopen


### Supprimer le ticket 2

DELETE {{baseUrl}}/api/tickets/2
```

Remplace :

```text
TON_PORT
```

par le port réel.

Si ton éditeur sait exécuter les fichiers `.http`, tu pourras envoyer chaque requête séparément.

La requête invalide doit recevoir un statut :

```text
400 Bad Request
```

et des détails de validation.

---

# 20. Le client HTTP de l’interface

Notre API existe, mais `Tickets.razor` appelle encore directement :

```csharp
ITicketService
```

Nous allons créer un objet spécialisé dans la communication HTTP.

Crée un dossier :

```text
Clients
```

Puis :

```text
Clients/ITicketApiClient.cs
```

Ajoute :

```csharp
using MiniHelpDesk.Contracts;

namespace MiniHelpDesk.Clients;

public interface ITicketApiClient
{
    Task<IReadOnlyList<TicketDto>> GetAllAsync(
        CancellationToken cancellationToken = default);

    Task<TicketDto> CreateAsync(
        CreateTicketRequest request,
        CancellationToken cancellationToken = default);

    Task<bool> CloseAsync(
        int ticketId,
        CancellationToken cancellationToken = default);

    Task<bool> ReopenAsync(
        int ticketId,
        CancellationToken cancellationToken = default);

    Task<bool> DeleteAsync(
        int ticketId,
        CancellationToken cancellationToken = default);
}
```

Cette interface ressemble à `ITicketService`, mais son rôle est différent.

```text
ITicketService
→ opérations métier à l’intérieur du serveur

ITicketApiClient
→ appels HTTP effectués vers l’API
```

---

# 21. Créer `TicketApiClient`

Crée :

```text
Clients/TicketApiClient.cs
```

Ajoute :

```csharp
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Components;
using MiniHelpDesk.Contracts;

namespace MiniHelpDesk.Clients;

public sealed class TicketApiClient
    : ITicketApiClient
{
    private readonly HttpClient httpClient;

    public TicketApiClient(
        HttpClient httpClient,
        NavigationManager navigationManager)
    {
        httpClient.BaseAddress =
            new Uri(navigationManager.BaseUri);

        this.httpClient = httpClient;
    }

    public async Task<IReadOnlyList<TicketDto>> GetAllAsync(
        CancellationToken cancellationToken = default)
    {
        var tickets =
            await httpClient.GetFromJsonAsync<
                List<TicketDto>>(
                    "api/tickets",
                    cancellationToken);

        return tickets ?? [];
    }

    public async Task<TicketDto> CreateAsync(
        CreateTicketRequest request,
        CancellationToken cancellationToken = default)
    {
        using var response =
            await httpClient.PostAsJsonAsync(
                "api/tickets",
                request,
                cancellationToken);

        response.EnsureSuccessStatusCode();

        var createdTicket =
            await response.Content.ReadFromJsonAsync<
                TicketDto>(
                    cancellationToken:
                        cancellationToken);

        return createdTicket
            ?? throw new InvalidOperationException(
                "L’API n’a renvoyé aucun ticket.");
    }

    public Task<bool> CloseAsync(
        int ticketId,
        CancellationToken cancellationToken = default)
    {
        return SendActionAsync(
            HttpMethod.Put,
            $"api/tickets/{ticketId}/close",
            cancellationToken);
    }

    public Task<bool> ReopenAsync(
        int ticketId,
        CancellationToken cancellationToken = default)
    {
        return SendActionAsync(
            HttpMethod.Put,
            $"api/tickets/{ticketId}/reopen",
            cancellationToken);
    }

    public async Task<bool> DeleteAsync(
        int ticketId,
        CancellationToken cancellationToken = default)
    {
        using var response =
            await httpClient.DeleteAsync(
                $"api/tickets/{ticketId}",
                cancellationToken);

        if (response.StatusCode ==
            HttpStatusCode.NotFound)
        {
            return false;
        }

        response.EnsureSuccessStatusCode();
        return true;
    }

    private async Task<bool> SendActionAsync(
        HttpMethod method,
        string requestUri,
        CancellationToken cancellationToken)
    {
        using var request =
            new HttpRequestMessage(
                method,
                requestUri);

        using var response =
            await httpClient.SendAsync(
                request,
                cancellationToken);

        if (response.StatusCode ==
            HttpStatusCode.NotFound)
        {
            return false;
        }

        response.EnsureSuccessStatusCode();
        return true;
    }
}
```

---

# 22. Qu’est-ce que `HttpClient` ?

`HttpClient` est la classe .NET utilisée pour envoyer des requêtes HTTP et recevoir leurs réponses.

Elle propose notamment :

```csharp
GetAsync
PostAsync
PutAsync
DeleteAsync
SendAsync
```

Le namespace :

```csharp
System.Net.Http.Json
```

ajoute des méthodes pratiques comme :

```csharp
GetFromJsonAsync
PostAsJsonAsync
ReadFromJsonAsync
```

Elles s’occupent de la sérialisation et de la désérialisation JSON.

Dans un composant exécuté côté serveur, Microsoft recommande généralement de créer les instances de `HttpClient` avec l’infrastructure `IHttpClientFactory`. Cette infrastructure centralise la configuration des clients, gère la durée de vie de leurs gestionnaires réseau et fournit une journalisation des requêtes sortantes.

---

# 23. Pourquoi utiliser `NavigationManager.BaseUri` ?

Notre client utilise des chemins relatifs :

```csharp
"api/tickets"
```

Mais `HttpClient` doit connaître l’adresse complète du serveur.

`NavigationManager.BaseUri` contient l’adresse de base de l’application Blazor, par exemple :

```text
https://localhost:7123/
```

Le constructeur configure donc :

```csharp
httpClient.BaseAddress =
    new Uri(navigationManager.BaseUri);
```

L’appel :

```csharp
GetFromJsonAsync("api/tickets")
```

devient ainsi :

```text
https://localhost:7123/api/tickets
```

---

# 24. Enregistrer le client HTTP

Dans `Program.cs`, ajoute :

```csharp
using MiniHelpDesk.Clients;
```

Puis ajoute :

```csharp
builder.Services.AddHttpClient<
    ITicketApiClient,
    TicketApiClient>();
```

Place cet enregistrement avant :

```csharp
var app = builder.Build();
```

Le conteneur sait maintenant que :

```text
Quand un composant demande ITicketApiClient,
il doit construire TicketApiClient
avec un HttpClient géré par la factory.
```

La configuration principale devient :

```csharp
builder.Services.AddValidation();

builder.Services.AddSingleton<
    ITicketService,
    InMemoryTicketService>();

builder.Services.AddHttpClient<
    ITicketApiClient,
    TicketApiClient>();
```

---

# 25. Rendre les nouveaux namespaces disponibles

Dans :

```text
Components/_Imports.razor
```

ajoute :

```razor
@using MiniHelpDesk.Clients
@using MiniHelpDesk.Contracts
```

Les composants pourront maintenant utiliser :

```csharp
ITicketApiClient
TicketDto
CreateTicketRequest
```

---

# 26. Modifier `TicketCard`

`TicketCard` ne doit plus recevoir un objet interne `Ticket`.

Il reçoit maintenant un objet transporté par l’API :

```csharp
[Parameter, EditorRequired]
public TicketDto Ticket { get; set; } = default!;
```

Les callbacks deviennent :

```csharp
[Parameter]
public EventCallback<TicketDto> OnClose { get; set; }

[Parameter]
public EventCallback<TicketDto> OnReopen { get; set; }

[Parameter]
public EventCallback<TicketDto> OnDelete { get; set; }
```

Le reste du markup ne change presque pas, car `TicketDto` possède les mêmes propriétés visibles :

```text
Id
Title
Description
Priority
IsClosed
```

---

# 27. Modifier l’injection de la page

Dans `Tickets.razor`, remplace :

```razor
@inject ITicketService TicketService
```

par :

```razor
@inject ITicketApiClient TicketApiClient
```

La page ne connaît désormais plus directement le service métier.

Elle ne connaît que le client HTTP.

La liste locale devient :

```csharp
private List<TicketDto> tickets = [];
```

---

# 28. Charger depuis l’API

Modifie `RefreshTicketsAsync` :

```csharp
private async Task RefreshTicketsAsync()
{
    var loadedTickets =
        await TicketApiClient.GetAllAsync();

    tickets =
        new List<TicketDto>(loadedTickets);
}
```

Le trajet n’est plus un simple appel de méthode interne.

```text
Tickets.razor
      ↓
TicketApiClient
      ↓ requête HTTP GET
/api/tickets
      ↓
TicketApi
      ↓
ITicketService
      ↓
JSON
      ↓
TicketApiClient
      ↓
Tickets.razor
```

---

# 29. Créer avec l’API

Modifie `AddTicketAsync` :

```csharp
private async Task AddTicketAsync()
{
    if (isBusy)
    {
        return;
    }

    isBusy = true;
    notificationMessage = "";

    try
    {
        var request =
            new CreateTicketRequest
            {
                Title = newTicket.Title,
                Description =
                    newTicket.Description,
                Priority =
                    newTicket.Priority
            };

        var ticket =
            await TicketApiClient.CreateAsync(
                request);

        await RefreshTicketsAsync();

        searchText = "";
        newTicket =
            new NewTicketFormModel();

        notificationMessage =
            $"Le ticket « {ticket.Title} » " +
            "a été ajouté.";
    }
    catch (HttpRequestException exception)
    {
        Logger.LogError(
            exception,
            "Erreur HTTP pendant la création " +
            "d’un ticket.");

        notificationMessage =
            "Impossible de créer le ticket. " +
            "L’API n’a pas accepté la requête.";
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Erreur pendant la création " +
            "d’un ticket.");

        notificationMessage =
            "Impossible de créer le ticket.";
    }
    finally
    {
        isBusy = false;
    }
}
```

La page transforme le modèle de formulaire :

```csharp
NewTicketFormModel
```

en contrat HTTP :

```csharp
CreateTicketRequest
```

Puis le client transforme cet objet en JSON.

---

# 30. Modifier les actions

La fermeture devient :

```csharp
private async Task CloseTicketAsync(
    TicketDto ticket)
{
    if (isBusy)
    {
        return;
    }

    isBusy = true;
    notificationMessage = "";

    try
    {
        var wasClosed =
            await TicketApiClient.CloseAsync(
                ticket.Id);

        if (!wasClosed)
        {
            notificationMessage =
                "Le ticket demandé est introuvable.";

            return;
        }

        await RefreshTicketsAsync();

        notificationMessage =
            $"Le ticket « {ticket.Title} » " +
            "a été fermé.";
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Erreur HTTP pendant la fermeture " +
            "du ticket {TicketId}.",
            ticket.Id);

        notificationMessage =
            "Impossible de fermer le ticket.";
    }
    finally
    {
        isBusy = false;
    }
}
```

La réouverture :

```csharp
private async Task ReopenTicketAsync(
    TicketDto ticket)
{
    if (isBusy)
    {
        return;
    }

    isBusy = true;
    notificationMessage = "";

    try
    {
        var wasReopened =
            await TicketApiClient.ReopenAsync(
                ticket.Id);

        if (!wasReopened)
        {
            notificationMessage =
                "Le ticket demandé est introuvable.";

            return;
        }

        await RefreshTicketsAsync();

        notificationMessage =
            $"Le ticket « {ticket.Title} » " +
            "a été rouvert.";
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Erreur HTTP pendant la réouverture " +
            "du ticket {TicketId}.",
            ticket.Id);

        notificationMessage =
            "Impossible de rouvrir le ticket.";
    }
    finally
    {
        isBusy = false;
    }
}
```

La suppression :

```csharp
private async Task DeleteTicketAsync(
    TicketDto ticket)
{
    if (isBusy)
    {
        return;
    }

    isBusy = true;
    notificationMessage = "";

    try
    {
        var wasDeleted =
            await TicketApiClient.DeleteAsync(
                ticket.Id);

        if (!wasDeleted)
        {
            notificationMessage =
                "Le ticket demandé est introuvable.";

            return;
        }

        await RefreshTicketsAsync();

        notificationMessage =
            $"Le ticket « {ticket.Title} » " +
            "a été supprimé.";
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Erreur HTTP pendant la suppression " +
            "du ticket {TicketId}.",
            ticket.Id);

        notificationMessage =
            "Impossible de supprimer le ticket.";
    }
    finally
    {
        isBusy = false;
    }
}
```

---

# 31. Adapter les méthodes de filtrage

La signature devient :

```csharp
private List<TicketDto> GetVisibleTickets(
    IReadOnlyList<TicketDto> allTickets)
```

et la méthode de comptage :

```csharp
private static int CountClosedTickets(
    IReadOnlyList<TicketDto> allTickets)
```

Le fonctionnement interne reste identique.

---

# 32. Où l’appel HTTP s’exécute-t-il actuellement ?

![Architecture Blazor avec client et API HTTP](ressources/architecture-appel-api.png)

Voici une nuance essentielle.

Notre composant utilise encore :

```text
Interactive Server
```

Cela signifie que `Tickets.razor` s’exécute sur le serveur.

Par conséquent, `TicketApiClient` s’exécute lui aussi sur le serveur.

Le trajet réel est actuellement :

```text
Navigateur
    ↓ événement Blazor
Composant sur le serveur
    ↓ requête HTTP
API du même serveur
    ↓
Service
    ↓ réponse HTTP
Composant sur le serveur
    ↓ mise à jour Blazor
Navigateur
```

Le navigateur n’envoie donc pas directement la requête API dans cette version.

Le serveur envoie une requête HTTP vers sa propre application.

Cela peut sembler détouré — et ça l’est un peu. Nous construisons volontairement cette frontière afin de préparer le futur mode WebAssembly.

---

# 33. Ce qui changera avec WebAssembly

Lorsque le composant s’exécutera dans le navigateur, le trajet deviendra :

```text
Composant WebAssembly dans le navigateur
    ↓ requête HTTP directe
API sur le serveur
    ↓
Service
    ↓
JSON
    ↓
Composant WebAssembly
```

Le contrat HTTP ne changera pas.

Les adresses resteront :

```text
/api/tickets
/api/tickets/{id}/close
```

Les DTO resteront les mêmes.

L’implémentation cliente pourra elle aussi conserver les mêmes méthodes :

```csharp
GetAllAsync
CreateAsync
CloseAsync
```

C’est précisément l’intérêt d’avoir introduit :

```text
ITicketApiClient
```

Notre composant dépend d’une abstraction de communication plutôt que du stockage serveur.

---

# 34. Même origine et CORS

Notre page et notre API utilisent actuellement la même origine :

```text
https://localhost:7123
```

Une **origine** est principalement définie par :

```text
le protocole ;
le nom d’hôte ;
le port.
```

La page :

```text
https://localhost:7123/tickets
```

et l’API :

```text
https://localhost:7123/api/tickets
```

partagent la même origine.

Nous n’avons donc pas besoin de configurer CORS.

CORS devient nécessaire lorsqu’un navigateur doit appeler une API située sur une origine différente, par exemple :

```text
Application :
https://helpdesk.example.com

API :
https://api.example.net
```

Nous traiterons ce sujet lorsque nous séparerons réellement le client et le serveur.

---

# 35. Observer les requêtes

Lance l’application et ouvre les outils de développement du navigateur.

Dans notre mode Interactive Server, tu ne verras pas nécessairement les requêtes `/api/tickets` dans l’onglet réseau du navigateur.

Pourquoi ?

Parce qu’elles sont envoyées par le serveur via son propre `HttpClient`.

Tu peux toutefois les observer dans les logs générés par `IHttpClientFactory`.

Le terminal peut afficher des catégories proches de :

```text
System.Net.Http.HttpClient
```

ainsi que les requêtes sortantes et leurs codes de réponse.

Plus tard, lorsque le composant fonctionnera en WebAssembly, les requêtes apparaîtront directement dans l’onglet réseau du navigateur.

---

# 36. L’architecture obtenue

Notre application possède maintenant une séparation claire.

```text
INTERFACE

Tickets.razor
TicketCard.razor
NewTicketFormModel

        ↓ ITicketApiClient

COMMUNICATION HTTP

TicketApiClient
CreateTicketRequest
TicketDto

        ↓ HTTP / JSON

API

TicketApi
Endpoints Minimal API

        ↓ ITicketService

MÉTIER ET STOCKAGE

InMemoryTicketService
Ticket
```

La page ne connaît plus :

```text
la liste interne ;
la génération des identifiants ;
la classe concrète du service ;
la manière dont le serveur stocke les tickets.
```

Elle connaît seulement le contrat HTTP représenté par `ITicketApiClient`.

---

# 37. Tester l’ensemble

Effectue cette séquence.

Commence par ouvrir directement :

```text
/api/tickets
```

Vérifie que les deux tickets initiaux apparaissent en JSON.

Ouvre ensuite :

```text
/tickets
```

La page doit afficher les mêmes tickets.

Crée un ticket depuis le formulaire.

La page envoie un `POST`, puis recharge la liste avec un `GET`.

Retourne vers :

```text
/api/tickets
```

Le nouveau ticket doit apparaître dans le JSON.

Ferme un ticket depuis l’interface.

La page envoie un `PUT`, puis un nouveau `GET`.

Supprime enfin un ticket.

L’endpoint `DELETE` doit répondre avec `204 No Content`, puis le ticket doit disparaître de la liste.

---

# 38. Tester la validation de l’API

Utilise le fichier `.http` pour envoyer :

```json
{
  "title": "Bug",
  "description": "",
  "priority": null
}
```

La réponse doit avoir le statut :

```text
400 Bad Request
```

Le gestionnaire `CreateAsync` de `TicketApi` ne doit pas être appelé.

La validation s’effectue avant lui.

Notre formulaire Blazor refuserait déjà ces valeurs, mais l’API les refuse également lorsqu’elles proviennent d’un autre client.

C’est une règle essentielle :

> Une API valide toujours ses propres entrées, même lorsqu’une interface cliente effectue déjà une validation.

---

# 39. Ce que nous ne faisons pas encore

L’API est fonctionnelle, mais elle reste volontairement simple.

Elle ne possède pas encore :

```text
d’authentification ;
d’autorisation ;
de pagination ;
de tri serveur ;
de véritable base de données ;
de gestion de concurrence métier ;
de versionnement ;
de documentation OpenAPI ;
de stratégie de résilience HTTP ;
de limitation de débit.
```

Le stockage reste en mémoire.

Tous les utilisateurs partagent maintenant la même liste singleton.

Un redémarrage complet du serveur efface toujours les données.

Nous remplacerons bientôt cette liste par une base de données.

---

# 40. Le trajet complet d’une création

![Trajet complet de création d’un ticket via API](ressources/trajet-creation-ticket-api.png)

L’utilisateur remplit le formulaire.

`EditForm` valide `NewTicketFormModel`.

La page construit :

```csharp
CreateTicketRequest
```

`TicketApiClient` transforme cet objet en JSON.

Il envoie :

```text
POST /api/tickets
```

ASP.NET Core lit le JSON et construit un nouvel objet `CreateTicketRequest`.

La validation de l’API examine ses annotations.

L’endpoint appelle `ITicketService.CreateAsync`.

Le service construit un objet interne `Ticket`.

L’endpoint le transforme en `TicketDto`.

ASP.NET Core transforme le DTO en JSON et renvoie :

```text
201 Created
```

Le client désérialise le JSON en `TicketDto`.

La page recharge ensuite les tickets avec un `GET`.

```text
Formulaire
   ↓
NewTicketFormModel
   ↓
CreateTicketRequest
   ↓ sérialisation
JSON
   ↓ HTTP POST
Minimal API
   ↓ validation
ITicketService
   ↓
Ticket
   ↓
TicketDto
   ↓ sérialisation
JSON
   ↓ HTTP 201
TicketApiClient
   ↓
TicketDto
   ↓
Interface actualisée
```

---

# 41. Ce qu’il faut retenir

Une API est une interface permettant à des programmes de communiquer.

Un endpoint associe une méthode HTTP et une route à un traitement C#.

```text
GET /api/tickets
```

Un DTO décrit les données échangées, sans exposer automatiquement le modèle interne du serveur.

```text
Ticket
→ modèle serveur

TicketDto
→ réponse HTTP
```

`CreateTicketRequest` représente le corps JSON d’une demande de création.

Les Minimal APIs peuvent remplir automatiquement les paramètres depuis :

```text
la route ;
le corps JSON ;
l’injection de dépendances ;
le contexte de la requête.
```

`MapGroup` permet de regrouper plusieurs endpoints partageant le préfixe :

```text
/api/tickets
```

La validation de .NET 10 s’active avec :

```csharp
builder.Services.AddValidation();
```

Une requête invalide reçoit automatiquement :

```text
400 Bad Request
```

`HttpClient` envoie les requêtes HTTP.

`IHttpClientFactory` permet de configurer et de gérer proprement les instances de `HttpClient`.

Les méthodes :

```csharp
GetFromJsonAsync
PostAsJsonAsync
ReadFromJsonAsync
```

simplifient les échanges JSON.

Notre composant Interactive Server appelle actuellement l’API depuis le serveur. Plus tard, un composant WebAssembly l’appellera directement depuis le navigateur.

La phrase essentielle du chapitre est :

> **L’API crée une frontière HTTP entre l’interface et le serveur : le client envoie des requêtes et du JSON, l’API valide ces données, appelle le service métier, puis renvoie des DTO accompagnés de codes de statut HTTP.**
