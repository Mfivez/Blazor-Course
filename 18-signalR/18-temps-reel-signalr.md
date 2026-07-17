# Cours 18 — Mettre à jour les tickets en temps réel avec SignalR

Notre application partage désormais une véritable base de données.

Alice peut créer un ticket pendant qu’Anne, l’agente du support, consulte la liste dans une autre fenêtre.

Pourtant, la page d’Anne ne change pas immédiatement.

Elle possède un instantané des tickets chargé lors du dernier appel :

```text id="tt8n7g"
GET /api/tickets
```

Pour voir le nouveau ticket, Anne doit actuellement :

* actualiser la page ;
* revenir sur la page ;
* ou effectuer une action provoquant un nouveau chargement.

Nous voulons obtenir ce comportement :

```text id="5a9b3u"
Alice crée un ticket
        ↓
Le serveur enregistre le ticket
        ↓
Le serveur prévient les clients connectés
        ↓
Chaque client recharge les tickets qu’il a le droit de voir
        ↓
L’interface est actualisée
```

Nous allons utiliser **ASP.NET Core SignalR**.

SignalR est une bibliothèque permettant au serveur d’envoyer immédiatement des messages aux clients connectés. Il gère la connexion et choisit normalement le meilleur transport disponible, en privilégiant WebSockets puis, si nécessaire, Server-Sent Events ou Long Polling.

---

# 1. Le problème du rafraîchissement périodique

Sans technologie temps réel, une page pourrait demander régulièrement :

```text id="s1v85l"
Quelque chose a-t-il changé ?
```

Par exemple, toutes les cinq secondes :

```text id="6f1ytu"
12:00:00 → GET /api/tickets
12:00:05 → GET /api/tickets
12:00:10 → GET /api/tickets
12:00:15 → GET /api/tickets
```

Cette technique s’appelle souvent le **polling**.

Elle fonctionne, mais possède deux défauts.

Si rien ne change, les requêtes sont inutiles.

Si un changement se produit juste après une requête, l’utilisateur doit attendre la suivante.

```text id="dp9lxt"
12:00:01 → ticket créé

12:00:05 → prochain rafraîchissement

Attente visible : presque quatre secondes
```

Avec SignalR, le serveur peut prévenir immédiatement les clients :

```text id="l68u0r"
Le serveur :
« La collection des tickets a changé. »
```

Les clients concernés peuvent ensuite recharger leurs données.

---

# 2. SignalR n’est pas la base de données

![Architecture SignalR métier pour les tickets](ressources/architecture-signalr-tickets.png)

SignalR ne remplace pas :

* SQLite ;
* Entity Framework Core ;
* l’API ;
* l’autorisation ;
* la validation.

La base reste la source de vérité.

```text id="lfrd20"
SQLite
→ contient l’état réel des tickets
```

SignalR transporte seulement une notification :

```text id="skw63d"
Les tickets ont changé.
```

Le client recharge ensuite son propre état depuis une source sécurisée.

```text id="ev7sk1"
Notification SignalR
        ↓
ITicketClient.GetAllAsync()
        ↓
API ou service serveur
        ↓
Base SQLite
```

Cette distinction est importante.

Une notification peut être perdue pendant une coupure réseau. La reconnexion doit donc permettre de relire l’état réel depuis la base.

---

# 3. Blazor Interactive Server utilise déjà SignalR

Il existe maintenant deux utilisations différentes de SignalR dans notre application.

## SignalR utilisé par Blazor

Interactive Server utilise déjà une connexion SignalR interne pour transmettre :

```text id="zfab3g"
les clics du navigateur ;
les modifications des champs ;
les différences de rendu ;
les appels JavaScript.
```

Cette connexion appartient à l’infrastructure Blazor.

## Notre SignalR métier

Nous allons créer un hub spécifique :

```text id="8fkn3r"
TicketHub
```

Son rôle sera d’envoyer une notification métier :

```text id="b9fhtf"
TicketsChanged
```

Cette notification sera surtout utilisée par les composants exécutés en WebAssembly.

Pour les composants exécutés sur le serveur, nous éviterons d’ouvrir une seconde connexion vers le même serveur : ils utiliseront un événement .NET interne.

Notre architecture hybride sera donc :

```text id="z9ai87"
Interactive Server
→ notification interne dans le processus

Interactive WebAssembly
→ notification SignalR par le réseau
```

Le composant `Tickets.razor` ne connaîtra pas cette différence.

Il dépendra d’une abstraction commune.

---

# 4. Qu’est-ce qu’une connexion persistante ?

Une requête HTTP traditionnelle possède un cycle court :

```text id="p4bg2y"
Client envoie une requête
        ↓
Serveur répond
        ↓
Échange terminé
```

SignalR maintient une relation plus durable :

```text id="jek46r"
Client
   ↕
connexion SignalR
   ↕
Serveur
```

Le serveur peut donc envoyer un message sans attendre une nouvelle requête métier du client.

SignalR préfère généralement WebSockets lorsque le client et le serveur le permettent. Il peut utiliser Server-Sent Events ou Long Polling comme solutions de repli.

---

# 5. Qu’est-ce que WebSocket ?

WebSocket est un protocole permettant une communication bidirectionnelle durable.

Avec HTTP traditionnel :

```text id="wvn4in"
Le client parle en premier.
Le serveur répond.
```

Avec WebSocket :

```text id="zh7i31"
Le client peut envoyer un message.

Le serveur peut envoyer un message.

La connexion reste ouverte.
```

SignalR masque une grande partie de cette complexité.

Notre code ne devra pas manipuler directement des trames WebSocket.

Il appellera simplement :

```csharp id="eyur2c"
Clients.All.TicketsChanged();
```

SignalR se chargera du transport.

---

# 6. Qu’est-ce qu’un hub ?

SignalR utilise une abstraction appelée :

```text id="rxjyex"
Hub
```

Un hub est un point de communication entre le serveur et les clients.

```text id="kk9vm4"
Clients connectés
      ↕
TicketHub
      ↕
Application serveur
```

Un hub permet notamment :

* aux clients d’appeler des méthodes serveur ;
* au serveur d’appeler des méthodes sur les clients ;
* d’envoyer un message à tous les clients ;
* d’envoyer un message à un utilisateur ;
* d’utiliser des groupes.

SignalR décrit le hub comme une abstraction de haut niveau permettant aux clients et au serveur d’appeler des méthodes de part et d’autre de la connexion.

Dans notre cas, les clients n’auront besoin d’appeler aucune méthode métier sur le hub.

La création et les modifications continueront à passer par :

```text id="9n67rr"
ITicketClient
API HTTP
DatabaseTicketService
```

Le hub servira uniquement au serveur pour annoncer un changement.

---

# 7. Pourquoi ne pas envoyer directement le ticket par SignalR ?

Nous pourrions envoyer :

```json id="85cbxi"
{
  "id": 14,
  "title": "VPN inaccessible",
  "ownerName": "Alice Martin"
}
```

à tous les clients connectés.

Cela poserait plusieurs problèmes.

Bob ne doit pas recevoir les tickets d’Alice.

Un utilisateur ordinaire ne doit pas recevoir toutes les informations vues par une agente.

Les règles d’autorisation devraient être reproduites dans le système de diffusion.

Nous allons donc envoyer un message minimal :

```text id="ruo7sn"
TicketsChanged
```

Ce message ne contient :

* aucun titre ;
* aucun identifiant ;
* aucun propriétaire ;
* aucune description.

Chaque client recharge ensuite sa propre vue sécurisée.

```text id="gjz51c"
Alice reçoit « TicketsChanged »
→ recharge seulement ses tickets

Bob reçoit « TicketsChanged »
→ recharge seulement ses tickets

Anne reçoit « TicketsChanged »
→ recharge tous les tickets
```

Le signal est partagé, mais les données restent filtrées par le serveur.

---

# 8. Créer les contrats temps réel partagés

Dans le projet :

```text id="pgtbaa"
MiniHelpDesk.Shared
```

crée un dossier :

```text id="25puhd"
Realtime
```

Nous allons y placer les types disponibles côté serveur et côté navigateur.

---

# 9. Décrire l’état de la connexion

Crée :

```text id="nj2bi4"
MiniHelpDesk.Shared/Realtime/RealtimeConnectionState.cs
```

Ajoute :

```csharp id="g0biqj"
namespace MiniHelpDesk.Shared.Realtime;

public enum RealtimeConnectionState
{
    Disconnected,
    Connecting,
    Connected,
    Reconnecting
}
```

Notre interface pourra afficher quatre états :

```text id="fr66j2"
Disconnected
→ aucune connexion active

Connecting
→ ouverture en cours

Connected
→ système temps réel opérationnel

Reconnecting
→ connexion perdue,
  tentative de reconnexion
```

---

# 10. Décrire la méthode appelée sur les clients

Crée :

```text id="y92ke4"
MiniHelpDesk.Shared/Realtime/ITicketHubClient.cs
```

Ajoute :

```csharp id="mq1hi5"
namespace MiniHelpDesk.Shared.Realtime;

public interface ITicketHubClient
{
    Task TicketsChanged();
}
```

Cette interface décrit ce que le serveur peut demander à un client SignalR :

```text id="dpuguc"
Exécute la méthode TicketsChanged.
```

Nous utilisons un hub fortement typé.

Cela évite d’écrire partout une chaîne libre comme :

```csharp id="0dj4td"
"TicketsChagned"
```

Une faute dans une chaîne ne serait détectée qu’à l’exécution.

Avec `Hub<ITicketHubClient>`, le compilateur vérifie les méthodes disponibles. Les hubs fortement typés réduisent précisément les erreurs liées aux noms de méthodes écrits sous forme de chaînes.

---

# 11. Créer l’abstraction utilisée par la page

Crée :

```text id="nbc91l"
MiniHelpDesk.Shared/Realtime/ITicketRealtimeClient.cs
```

Ajoute :

```csharp id="vfo418"
namespace MiniHelpDesk.Shared.Realtime;

public interface ITicketRealtimeClient
{
    RealtimeConnectionState State
    {
        get;
    }

    event Func<Task>? TicketsChanged;

    event Func<Task>? StateChanged;

    Task StartAsync(
        CancellationToken cancellationToken =
            default);

    Task StopAsync(
        CancellationToken cancellationToken =
            default);
}
```

Le composant pourra :

* démarrer le système temps réel ;
* connaître son état ;
* être averti d’un changement ;
* être averti d’une reconnexion ;
* arrêter proprement l’abonnement.

Il ne saura pas si la notification provient :

```text id="ph6on5"
d’un événement .NET interne
ou
d’une connexion SignalR.
```

---

# 12. Créer le hub serveur

Dans le projet serveur, crée :

```text id="68asqs"
MiniHelpDesk/Hubs
```

Puis :

```text id="b6r6e5"
MiniHelpDesk/Hubs/TicketHub.cs
```

Ajoute :

```csharp id="8zkwqh"
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.SignalR;
using MiniHelpDesk.Shared.Realtime;

namespace MiniHelpDesk.Hubs;

[Authorize]
public sealed class TicketHub
    : Hub<ITicketHubClient>
{
    private readonly ILogger<TicketHub> logger;

    public TicketHub(
        ILogger<TicketHub> logger)
    {
        this.logger = logger;
    }

    public override async Task OnConnectedAsync()
    {
        logger.LogInformation(
            "Connexion temps réel ouverte " +
            "pour {UserName}.",
            Context.User?.Identity?.Name
                ?? "utilisateur inconnu");

        await base.OnConnectedAsync();
    }

    public override async Task OnDisconnectedAsync(
        Exception? exception)
    {
        if (exception is null)
        {
            logger.LogInformation(
                "Connexion temps réel fermée " +
                "pour {UserName}.",
                Context.User?.Identity?.Name
                    ?? "utilisateur inconnu");
        }
        else
        {
            logger.LogWarning(
                exception,
                "Connexion temps réel perdue " +
                "pour {UserName}.",
                Context.User?.Identity?.Name
                    ?? "utilisateur inconnu");
        }

        await base.OnDisconnectedAsync(
            exception);
    }
}
```

L’attribut :

```csharp id="mcm5k1"
[Authorize]
```

empêche un visiteur anonyme d’ouvrir le hub.

SignalR utilise l’authentification ASP.NET Core et rend l’utilisateur courant accessible sur la connexion. Avec l’authentification par cookie dans une application navigateur de même origine, la session peut être associée à la connexion SignalR.

---

# 13. Le hub ne conserve pas l’état métier

Nous ne placerons jamais ceci dans le hub :

```csharp id="z8g6un"
private List<Ticket> tickets = [];
```

Les instances de hub sont temporaires.

SignalR crée une nouvelle instance pour traiter les appels, et la documentation déconseille de stocker l’état de l’application dans les propriétés d’un hub.

L’état réel reste dans :

```text id="zxhu7o"
SQLite
```

Le hub est seulement un canal de communication.

---

# 14. Envoyer depuis l’extérieur du hub

Le changement d’un ticket se produit dans :

```text id="c82yqt"
DatabaseTicketService
```

et non dans `TicketHub`.

Nous devons donc envoyer un message SignalR depuis un autre service.

ASP.NET Core fournit pour cela :

```text id="rnbgxc"
IHubContext
```

`IHubContext` permet d’envoyer des messages aux clients depuis n’importe quel service injecté, sans créer manuellement une instance de hub.

Nous allons encapsuler ce fonctionnement dans un publisher.

---

# 15. Créer l’interface du publisher

Crée :

```text id="pf7x2n"
MiniHelpDesk/Realtime/ITicketChangePublisher.cs
```

Ajoute :

```csharp id="a9mwlr"
namespace MiniHelpDesk.Realtime;

public interface ITicketChangePublisher
{
    event Func<Task>? Changed;

    Task PublishAsync();
}
```

L’événement :

```csharp id="hfox42"
Changed
```

sera utilisé par les composants exécutés sur le serveur.

La méthode :

```csharp id="prlnv2"
PublishAsync()
```

préviendra :

* les abonnés internes ;
* les clients SignalR.

---

# 16. Créer `TicketChangePublisher`

Crée :

```text id="m131oe"
MiniHelpDesk/Realtime/TicketChangePublisher.cs
```

Ajoute :

```csharp id="uj5f60"
using Microsoft.AspNetCore.SignalR;
using MiniHelpDesk.Hubs;
using MiniHelpDesk.Shared.Realtime;

namespace MiniHelpDesk.Realtime;

public sealed class TicketChangePublisher
    : ITicketChangePublisher
{
    private readonly IHubContext<
        TicketHub,
        ITicketHubClient> hubContext;

    private readonly ILogger<
        TicketChangePublisher> logger;

    public TicketChangePublisher(
        IHubContext<
            TicketHub,
            ITicketHubClient> hubContext,
        ILogger<
            TicketChangePublisher> logger)
    {
        this.hubContext = hubContext;
        this.logger = logger;
    }

    public event Func<Task>? Changed;

    public async Task PublishAsync()
    {
        await NotifyLocalSubscribersAsync();

        try
        {
            await hubContext.Clients
                .All
                .TicketsChanged();
        }
        catch (Exception exception)
        {
            logger.LogError(
                exception,
                "Impossible d’envoyer " +
                "la notification SignalR.");
        }
    }

    private async Task
        NotifyLocalSubscribersAsync()
    {
        var handlers = Changed;

        if (handlers is null)
        {
            return;
        }

        foreach (
            Func<Task> handler
            in handlers.GetInvocationList())
        {
            try
            {
                await handler();
            }
            catch (Exception exception)
            {
                logger.LogError(
                    exception,
                    "Un abonné local n’a pas pu " +
                    "traiter la notification.");
            }
        }
    }
}
```

Le publisher envoie d’abord un événement interne.

Ensuite, il appelle :

```csharp id="u42dvi"
hubContext.Clients
    .All
    .TicketsChanged();
```

Tous les clients SignalR authentifiés reçoivent le signal.

Les éventuelles erreurs de notification sont journalisées, mais elles ne doivent pas annuler une modification déjà enregistrée dans SQLite.

Le temps réel est un confort de synchronisation.

La base reste l’autorité.

---

# 17. Pourquoi notifier tous les clients ?

Nous envoyons le message à :

```csharp id="f1tk6g"
Clients.All
```

Cela signifie que tous les clients connectés au hub reçoivent le signal.

Mais nous n’envoyons aucune donnée sensible.

Un client qui n’a pas accès au ticket recharge simplement sa vue et obtient la même liste qu’avant.

Plus tard, nous pourrions réduire le nombre de notifications avec :

```text id="dj41fr"
des groupes par organisation ;
des groupes par équipe ;
des notifications par utilisateur.
```

Ces groupes seraient une optimisation de diffusion.

Ils ne remplaceraient toujours pas les contrôles d’autorisation de l’API et du service.

---

# 18. Enregistrer SignalR et le publisher

Dans le `Program.cs` serveur, ajoute :

```csharp id="uwwnzd"
using MiniHelpDesk.Hubs;
using MiniHelpDesk.Realtime;
using MiniHelpDesk.Shared.Realtime;
```

Puis, avant `builder.Build()`, ajoute :

```csharp id="y9cvj0"
builder.Services.AddSignalR();

builder.Services.AddSingleton<
    ITicketChangePublisher,
    TicketChangePublisher>();

builder.Services.AddTransient<
    ITicketRealtimeClient,
    ServerTicketRealtimeClient>();
```

`AddSignalR` enregistre les services du serveur SignalR.

Le publisher est singleton parce qu’il doit représenter un point de diffusion commun à toute l’application.

Le client temps réel serveur est transient afin que chaque page obtienne son propre abonnement.

---

# 19. Mapper le hub

Après les middlewares d’authentification et d’autorisation, ajoute :

```csharp id="q1pcbx"
app.MapHub<TicketHub>(
        "/hubs/tickets")
    .RequireAuthorization();
```

La route SignalR devient :

```text id="oqcl61"
/hubs/tickets
```

Nous exigeons explicitement une identité authentifiée.

Le hub porte déjà `[Authorize]`, mais cette configuration rend également la protection visible au niveau du mapping.

---

# 20. Publier après une modification de la base

Ouvre :

```text id="ix6u2x"
DatabaseTicketService.cs
```

Ajoute au constructeur :

```csharp id="mq188o"
private readonly ITicketChangePublisher
    changePublisher;
```

Puis :

```csharp id="u51s2c"
public DatabaseTicketService(
    IDbContextFactory<
        HelpDeskDbContext> contextFactory,
    ITicketChangePublisher changePublisher,
    ILogger<DatabaseTicketService> logger)
{
    this.contextFactory =
        contextFactory;

    this.changePublisher =
        changePublisher;

    this.logger = logger;
}
```

---

# 21. Publier après une création

Après :

```csharp id="fj125n"
await database.SaveChangesAsync(
    cancellationToken);
```

ajoute :

```csharp id="0mrw26"
await changePublisher.PublishAsync();
```

La fin de `CreateAsync` devient :

```csharp id="an94wl"
await database.SaveChangesAsync(
    cancellationToken);

await changePublisher.PublishAsync();

logger.LogInformation(
    "Ticket {TicketId} enregistré.",
    ticket.Id);

return ticket;
```

Il faut publier **après** l’enregistrement.

Sinon, un client pourrait recharger la liste avant que la transaction ne soit réellement validée.

---

# 22. Publier seulement lorsqu’un état change

Dans `CloseAsync`, ajoute une vérification :

```csharp id="84jjso"
if (ticket.IsClosed)
{
    return TicketOperationResult.Succeeded;
}
```

Puis :

```csharp id="4fsz7j"
ticket.IsClosed = true;

await database.SaveChangesAsync(
    cancellationToken);

await changePublisher.PublishAsync();
```

Même logique pour `ReopenAsync` :

```csharp id="o6r40i"
if (!ticket.IsClosed)
{
    return TicketOperationResult.Succeeded;
}
```

La suppression et la création publient toujours un changement lorsqu’elles réussissent.

Nous évitons ainsi d’envoyer un signal lorsque la base possède déjà l’état demandé.

---

# 23. Le client temps réel côté serveur

Crée :

```text id="upjvn3"
MiniHelpDesk/Realtime/ServerTicketRealtimeClient.cs
```

Ajoute :

```csharp id="yrg708"
using MiniHelpDesk.Shared.Realtime;

namespace MiniHelpDesk.Realtime;

public sealed class ServerTicketRealtimeClient
    : ITicketRealtimeClient,
      IAsyncDisposable
{
    private readonly ITicketChangePublisher
        changePublisher;

    private bool isStarted;

    public ServerTicketRealtimeClient(
        ITicketChangePublisher
            changePublisher)
    {
        this.changePublisher =
            changePublisher;
    }

    public RealtimeConnectionState State
    {
        get;
        private set;
    } =
        RealtimeConnectionState.Disconnected;

    public event Func<Task>? TicketsChanged;

    public event Func<Task>? StateChanged;

    public async Task StartAsync(
        CancellationToken cancellationToken =
            default)
    {
        if (isStarted)
        {
            return;
        }

        State =
            RealtimeConnectionState.Connecting;

        await InvokeHandlersAsync(
            StateChanged);

        changePublisher.Changed +=
            HandleTicketsChangedAsync;

        isStarted = true;

        State =
            RealtimeConnectionState.Connected;

        await InvokeHandlersAsync(
            StateChanged);
    }

    public async Task StopAsync(
        CancellationToken cancellationToken =
            default)
    {
        if (!isStarted)
        {
            return;
        }

        changePublisher.Changed -=
            HandleTicketsChangedAsync;

        isStarted = false;

        State =
            RealtimeConnectionState.Disconnected;

        await InvokeHandlersAsync(
            StateChanged);
    }

    public async ValueTask DisposeAsync()
    {
        await StopAsync();
    }

    private Task HandleTicketsChangedAsync()
    {
        return InvokeHandlersAsync(
            TicketsChanged);
    }

    private static async Task
        InvokeHandlersAsync(
            Func<Task>? handlers)
    {
        if (handlers is null)
        {
            return;
        }

        foreach (
            Func<Task> handler
            in handlers.GetInvocationList())
        {
            await handler();
        }
    }
}
```

Cette implémentation n’ouvre aucune connexion réseau supplémentaire.

Elle s’abonne directement au publisher singleton :

```text id="72cz5i"
DatabaseTicketService
        ↓
TicketChangePublisher
        ↓ événement C#
ServerTicketRealtimeClient
        ↓
Tickets.razor
```

---

# 24. Installer le client SignalR dans `.Client`

Depuis le dossier de solution, exécute :

```bash id="9pdcee"
dotnet add \
    MiniHelpDesk.Client/MiniHelpDesk.Client.csproj \
    package \
    Microsoft.AspNetCore.SignalR.Client
```

Ce package fournit notamment :

```text id="mrlnpc"
HubConnection ;
HubConnectionBuilder ;
WithUrl ;
WithAutomaticReconnect.
```

Le client .NET SignalR permet à une application .NET, y compris WebAssembly, de communiquer avec un hub ASP.NET Core SignalR.

---

# 25. Créer le client SignalR WebAssembly

Crée :

```text id="z1qa1l"
MiniHelpDesk.Client/Realtime/SignalRTicketRealtimeClient.cs
```

Ajoute :

```csharp id="0kv6r2"
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.SignalR.Client;
using MiniHelpDesk.Shared.Realtime;

namespace MiniHelpDesk.Client.Realtime;

public sealed class SignalRTicketRealtimeClient
    : ITicketRealtimeClient,
      IAsyncDisposable
{
    private readonly NavigationManager
        navigationManager;

    private HubConnection? connection;

    private IDisposable? notificationSubscription;

    public SignalRTicketRealtimeClient(
        NavigationManager navigationManager)
    {
        this.navigationManager =
            navigationManager;
    }

    public RealtimeConnectionState State
    {
        get;
        private set;
    } =
        RealtimeConnectionState.Disconnected;

    public event Func<Task>? TicketsChanged;

    public event Func<Task>? StateChanged;

    public async Task StartAsync(
        CancellationToken cancellationToken =
            default)
    {
        if (connection is not null)
        {
            return;
        }

        State =
            RealtimeConnectionState.Connecting;

        await InvokeHandlersAsync(
            StateChanged);

        var hubUri =
            new Uri(
                new Uri(
                    navigationManager.BaseUri),
                "hubs/tickets");

        connection =
            new HubConnectionBuilder()
                .WithUrl(hubUri)
                .WithAutomaticReconnect()
                .Build();

        notificationSubscription =
            connection.On(
                nameof(
                    ITicketHubClient
                        .TicketsChanged),
                HandleTicketsChangedAsync);

        connection.Reconnecting +=
            HandleReconnectingAsync;

        connection.Reconnected +=
            HandleReconnectedAsync;

        connection.Closed +=
            HandleClosedAsync;

        try
        {
            await connection.StartAsync(
                cancellationToken);

            State =
                RealtimeConnectionState.Connected;

            await InvokeHandlersAsync(
                StateChanged);
        }
        catch
        {
            State =
                RealtimeConnectionState
                    .Disconnected;

            await InvokeHandlersAsync(
                StateChanged);

            await connection.DisposeAsync();

            connection = null;

            throw;
        }
    }

    public async Task StopAsync(
        CancellationToken cancellationToken =
            default)
    {
        var currentConnection = connection;

        if (currentConnection is null)
        {
            return;
        }

        connection = null;

        notificationSubscription?.Dispose();
        notificationSubscription = null;

        try
        {
            await currentConnection.StopAsync(
                cancellationToken);
        }
        finally
        {
            await currentConnection
                .DisposeAsync();

            State =
                RealtimeConnectionState
                    .Disconnected;

            await InvokeHandlersAsync(
                StateChanged);
        }
    }

    public async ValueTask DisposeAsync()
    {
        await StopAsync();
    }

    private Task
        HandleTicketsChangedAsync()
    {
        return InvokeHandlersAsync(
            TicketsChanged);
    }

    private async Task
        HandleReconnectingAsync(
            Exception? exception)
    {
        State =
            RealtimeConnectionState
                .Reconnecting;

        await InvokeHandlersAsync(
            StateChanged);
    }

    private async Task
        HandleReconnectedAsync(
            string? connectionId)
    {
        State =
            RealtimeConnectionState
                .Connected;

        await InvokeHandlersAsync(
            StateChanged);

        await InvokeHandlersAsync(
            TicketsChanged);
    }

    private async Task
        HandleClosedAsync(
            Exception? exception)
    {
        State =
            RealtimeConnectionState
                .Disconnected;

        await InvokeHandlersAsync(
            StateChanged);
    }

    private static async Task
        InvokeHandlersAsync(
            Func<Task>? handlers)
    {
        if (handlers is null)
        {
            return;
        }

        foreach (
            Func<Task> handler
            in handlers.GetInvocationList())
        {
            await handler();
        }
    }
}
```

---

# 26. La reconnexion automatique

![Cycle de connexion et reconnexion SignalR](ressources/cycle-reconnexion-signalr.png)

Cette ligne :

```csharp id="3wmlgt"
.WithAutomaticReconnect()
```

demande au client de tenter une reconnexion lorsqu’une connexion établie est perdue.

Avec la stratégie par défaut, le client tente normalement une reconnexion après environ :

```text id="bcjq4a"
0 seconde ;
2 secondes ;
10 secondes ;
30 secondes.
```

Après ces tentatives, la connexion passe à l’état fermé si aucune reconnexion n’a réussi.

Pendant la reconnexion :

```text id="nsrknq"
State = Reconnecting
```

Lorsqu’elle réussit :

```text id="0vlkmw"
State = Connected
```

Nous déclenchons également :

```csharp id="v4p6yg"
TicketsChanged
```

après la reconnexion.

Le composant recharge ainsi la base pour récupérer d’éventuelles modifications manquées pendant la coupure.

---

# 27. L’authentification du hub en WebAssembly

Le hub utilise :

```csharp id="ja1p3j"
[Authorize]
```

La connexion est ouverte vers la même origine que l’application :

```text id="vh0wpu"
https://localhost:PORT/hubs/tickets
```

Le navigateur possède déjà le cookie d’authentification créé lors de la connexion.

Le serveur utilise cette identité pour accepter ou refuser la connexion SignalR.

SignalR s’intègre au système d’authentification ASP.NET Core, et les données de l’utilisateur sont disponibles sur la connexion du hub.

Le hub ne fait toutefois confiance à aucune information envoyée arbitrairement par le composant.

L’identité est reconstruite côté serveur à partir du mécanisme d’authentification.

---

# 28. Enregistrer le client WebAssembly

Dans :

```text id="60k2x6"
MiniHelpDesk.Client/Program.cs
```

ajoute :

```csharp id="oef2hj"
using MiniHelpDesk.Client.Realtime;
using MiniHelpDesk.Shared.Realtime;
```

Puis :

```csharp id="nuvjqt"
builder.Services.AddTransient<
    ITicketRealtimeClient,
    SignalRTicketRealtimeClient>();
```

Le conteneur client sait maintenant que :

```text id="itfa6d"
ITicketRealtimeClient
→ SignalRTicketRealtimeClient
```

Sur le serveur :

```text id="t4ipfy"
ITicketRealtimeClient
→ ServerTicketRealtimeClient
```

---

# 29. Le même composant, deux transports

![Deux clients SignalR selon l’environnement d’exécution](ressources/clients-signalr-server-webassembly.png)

`Tickets.razor` demandera :

```razor id="975ehv"
@inject ITicketRealtimeClient
    RealtimeClient
```

Lorsqu’il fonctionne en Interactive Server :

```text id="ll5hlm"
RealtimeClient
→ ServerTicketRealtimeClient
→ événement interne
```

Lorsqu’il fonctionne en WebAssembly :

```text id="k9uyye"
RealtimeClient
→ SignalRTicketRealtimeClient
→ connexion au hub
```

Le composant n’a pas besoin de tester :

```csharp id="vakbmn"
if (RendererInfo.Name == "Server")
```

Le choix appartient aux conteneurs DI.

---

# 30. Adapter `Tickets.razor`

Au début de :

```text id="wu7w5l"
MiniHelpDesk.Client/Pages/Tickets.razor
```

ajoute :

```razor id="nb9jyz"
@implements IAsyncDisposable

@inject ITicketRealtimeClient
    RealtimeClient
```

Le composant doit arrêter ses abonnements lorsqu’il disparaît.

---

# 31. Afficher l’état du temps réel

Sous l’information du renderer, ajoute :

```razor id="5t4gxi"
<p
    class="realtime-status"
    aria-live="polite">

    Temps réel :
    <strong>
        @GetRealtimeStateLabel()
    </strong>

    @if (
        lastRealtimeRefreshUtc
        is not null)
    {
        <span>
            — dernière synchronisation :
            @lastRealtimeRefreshUtc.Value
                .ToString("HH:mm:ss")
            UTC
        </span>
    }
</p>

@if (
    realtimeError
    is not null)
{
    <p
        class="realtime-error"
        role="alert">

        @realtimeError
    </p>
}
```

L’utilisateur peut désormais distinguer :

```text id="6ln6ju"
connexion en cours ;
connexion active ;
reconnexion ;
connexion interrompue.
```

---

# 32. Ajouter l’état du composant

Dans `@code`, ajoute :

```csharp id="s5xetk"
private string? realtimeError;

private DateTimeOffset?
    lastRealtimeRefreshUtc;

private bool isDisposed;
```

---

# 33. Pourquoi démarrer dans `OnAfterRenderAsync` ?

Nous ne démarrons pas la connexion dans :

```csharp id="bv0u5l"
OnInitializedAsync
```

La page utilise le prérendu.

Pendant le prérendu, le composant n’est pas encore interactif.

`OnAfterRenderAsync` n’est pas appelé pendant le prérendu statique ; il intervient lorsque le composant a réellement été rendu de façon interactive. C’est donc un moment adapté pour ouvrir une connexion temps réel.

Ajoute :

```csharp id="6wb9u7"
protected override async Task
    OnAfterRenderAsync(
        bool firstRender)
{
    if (!firstRender)
    {
        return;
    }

    RealtimeClient.TicketsChanged +=
        HandleTicketsChangedAsync;

    RealtimeClient.StateChanged +=
        HandleRealtimeStateChangedAsync;

    try
    {
        await RealtimeClient.StartAsync();

        realtimeError = null;
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Impossible de démarrer " +
            "le système temps réel.");

        realtimeError =
            "La mise à jour automatique " +
            "n’est pas disponible.";
    }

    StateHasChanged();
}
```

`OnAfterRenderAsync` ne programme pas automatiquement un nouveau rendu à la fin de sa tâche, afin d’éviter une boucle infinie.

Nous appelons donc explicitement :

```csharp id="7sx0ja"
StateHasChanged();
```

après la modification de l’état visuel.

---

# 34. Recevoir une notification extérieure

Ajoute :

```csharp id="aodqhs"
private Task
    HandleTicketsChangedAsync()
{
    if (isDisposed)
    {
        return Task.CompletedTask;
    }

    _ = InvokeAsync(
        RefreshAfterNotificationAsync);

    return Task.CompletedTask;
}
```

La notification peut provenir :

* du publisher serveur ;
* du client SignalR ;
* d’un thread ou contexte extérieur au renderer.

Nous utilisons :

```csharp id="juvm49"
InvokeAsync
```

pour revenir dans le contexte de synchronisation du composant.

Microsoft recommande précisément `InvokeAsync` lorsqu’un composant doit être actualisé à partir d’un événement externe, comme un timer ou un service de notification.

---

# 35. Recharger après la notification

Ajoute :

```csharp id="1t0zwe"
private async Task
    RefreshAfterNotificationAsync()
{
    if (isDisposed)
    {
        return;
    }

    try
    {
        await RefreshTicketsAsync();

        lastRealtimeRefreshUtc =
            DateTimeOffset.UtcNow;
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Impossible d’actualiser " +
            "les tickets après " +
            "une notification.");

        realtimeError =
            "Une modification a été signalée, " +
            "mais la liste n’a pas pu " +
            "être actualisée.";
    }

    StateHasChanged();
}
```

Le signal ne contient aucune donnée métier.

Le composant recharge les tickets par son chemin habituel :

```text id="mkrq96"
Interactive Server
→ ServerTicketClient

WebAssembly
→ HttpTicketClient
```

Les autorisations restent donc appliquées.

---

# 36. Actualiser l’état de connexion

Ajoute :

```csharp id="ybf2pp"
private Task
    HandleRealtimeStateChangedAsync()
{
    if (isDisposed)
    {
        return Task.CompletedTask;
    }

    _ = InvokeAsync(
        StateHasChanged);

    return Task.CompletedTask;
}
```

Quand le client passe de :

```text id="7d5a2s"
Connected
```

à :

```text id="hxmqbn"
Reconnecting
```

l’interface est actualisée.

---

# 37. Traduire les états

Ajoute :

```csharp id="58omao"
private string
    GetRealtimeStateLabel()
{
    return RealtimeClient.State switch
    {
        RealtimeConnectionState
            .Disconnected
            => "déconnecté",

        RealtimeConnectionState
            .Connecting
            => "connexion en cours",

        RealtimeConnectionState
            .Connected
            => "connecté",

        RealtimeConnectionState
            .Reconnecting
            => "reconnexion en cours",

        _ => "état inconnu"
    };
}
```

---

# 38. Arrêter proprement les abonnements

Ajoute à la fin du composant :

```csharp id="ebqzvn"
public async ValueTask DisposeAsync()
{
    isDisposed = true;

    RealtimeClient.TicketsChanged -=
        HandleTicketsChangedAsync;

    RealtimeClient.StateChanged -=
        HandleRealtimeStateChangedAsync;

    await RealtimeClient.StopAsync();
}
```

Lorsque l’utilisateur quitte `/tickets`, le composant :

* cesse d’écouter les événements ;
* ferme sa connexion SignalR cliente en WebAssembly ;
* retire son abonnement interne en Interactive Server.

Ne pas retirer un abonnement pourrait maintenir inutilement une référence vers un ancien composant et provoquer des mises à jour après sa destruction.

---

# 39. Ajouter les styles

Dans :

```text id="xkd6hd"
Tickets.razor.css
```

ajoute :

```css id="tuz4vf"
.realtime-status {
    max-width: 42rem;
    padding: 0.65rem 0.85rem;
    border: 1px solid #8aa9c7;
    border-radius: 0.4rem;
    background: #f1f7fc;
}

.realtime-error {
    max-width: 42rem;
    padding: 0.65rem 0.85rem;
    border: 1px solid #b42318;
    border-radius: 0.4rem;
    background: #fff2f0;
}
```

---

# 40. Le trajet complet d’une création

Alice crée un ticket.

Le formulaire appelle :

```text id="yq0ju7"
ITicketClient.CreateAsync
```

## Si Alice est en Interactive Server

```text id="fyhm2k"
Tickets.razor
    ↓
ServerTicketClient
    ↓
DatabaseTicketService
    ↓
SQLite
    ↓
TicketChangePublisher
```

Le publisher :

* déclenche l’événement interne ;
* envoie `TicketsChanged` sur le hub.

Les pages Interactive Server reçoivent l’événement interne.

Les pages WebAssembly reçoivent le message SignalR.

## Si Alice est en WebAssembly

```text id="oxt1zm"
Tickets.razor
    ↓
HttpTicketClient
    ↓ HTTP POST
TicketApi
    ↓
DatabaseTicketService
    ↓
SQLite
    ↓
TicketChangePublisher
    ↓
TicketHub
```

Tous les clients connectés reçoivent ensuite le signal.

---

# 41. Deux rechargements possibles pour l’auteur du changement

Notre méthode de création recharge déjà la liste après son appel :

```csharp id="gvnph7"
await RefreshTicketsAsync();
```

Le publisher envoie ensuite une notification à tous les clients, y compris celui qui vient d’effectuer l’action.

Ce client peut donc effectuer un second rechargement.

```text id="q1qoc3"
Rechargement après succès
+
rechargement après notification
```

Ce comportement n’est pas optimal, mais il est correct :

* les lectures sont sûres ;
* l’état final converge vers la base ;
* les autres utilisateurs sont immédiatement actualisés.

Une version plus avancée pourrait ajouter :

```text id="sw69pj"
un identifiant unique de changement ;
l’identifiant du client initiateur ;
une période de regroupement ;
un debounce ;
une invalidation ciblée.
```

Nous gardons volontairement le mécanisme visible avant de l’optimiser.

---

# 42. Tester avec deux utilisateurs

Ouvre deux fenêtres privées séparées.

Dans la première :

```text id="6nl9ct"
Connecte Alice.
```

Dans la seconde :

```text id="f5961i"
Connecte Anne.
```

Ouvre `/tickets` dans les deux fenêtres.

Anne voit tous les tickets.

Alice voit uniquement les siens.

Crée un ticket avec Alice.

Sans recharger manuellement, Anne doit voir le nouveau ticket apparaître.

Bob, s’il est connecté dans une troisième fenêtre, peut recevoir le signal mais sa liste reste inchangée, car le nouveau ticket appartient à Alice.

---

# 43. Tester Server et WebAssembly ensemble

Utilise une fenêtre avec un cache vide pour obtenir d’abord :

```text id="7seznq"
Renderer : Server
```

Utilise une fenêtre ayant déjà chargé le bundle pour obtenir :

```text id="1f1htl"
Renderer : WebAssembly
```

Modifie un ticket dans l’une.

L’autre doit se mettre à jour.

Nous vérifions ainsi que :

```text id="3zu4mq"
événement interne serveur
et
hub SignalR client
```

produisent le même comportement visible.

---

# 44. Tester la reconnexion

Dans une page exécutée en WebAssembly, arrête temporairement le serveur.

Le statut doit passer vers :

```text id="56pfof"
reconnexion en cours
```

Relance rapidement le serveur.

Si la reconnexion réussit, le statut redevient :

```text id="vvv4sm"
connecté
```

Le client déclenche alors un rechargement complet des tickets afin de récupérer les changements qui auraient pu se produire pendant la coupure.

La reconnexion automatique n’est pas active par défaut dans le client SignalR ; elle doit être ajoutée avec `WithAutomaticReconnect`.

---

# 45. Si la reconnexion échoue définitivement

Après l’épuisement des tentatives, la connexion passe à :

```text id="vupxli"
déconnecté
```

Notre version affiche cet état, mais ne lance pas une nouvelle série infinie de tentatives.

L’utilisateur peut :

* actualiser la page ;
* naviguer puis revenir ;
* utiliser l’application sans actualisation temps réel si l’API reste disponible.

Une version de production pourrait ajouter un bouton :

```text id="2dh3e5"
Reconnecter
```

appelant de nouveau :

```csharp id="c8n2up"
RealtimeClient.StartAsync()
```

Il faudrait alors s’assurer que l’ancienne connexion a été correctement détruite.

---

# 46. SignalR ne garantit pas la persistance des messages

SignalR transporte des messages en temps réel.

Il ne constitue pas une file durable.

Si un client est déconnecté pendant une notification, il ne reçoit pas automatiquement l’historique complet à son retour.

C’est pour cela que nous ne transmettons pas seulement :

```text id="fwqlsf"
Le ticket 4 a été fermé.
```

en espérant que tous les clients le mémorisent.

Nous déclenchons un rechargement depuis la source de vérité :

```text id="9baf8w"
SQLite
```

La stratégie est :

```text id="trph6m"
SignalR
→ invalidation rapide

API et base
→ reconstruction fiable de l’état
```

---

# 47. Sécurité du hub

Le hub est protégé par :

```csharp id="ndjj4x"
[Authorize]
```

et :

```csharp id="hpmylg"
.RequireAuthorization()
```

Un utilisateur anonyme ne peut pas s’y connecter normalement.

Mais cette protection ne remplace pas celle des opérations métier.

Le hub n’autorise pas directement la fermeture d’un ticket.

Les modifications continuent à passer par :

```text id="ctwsih"
TicketApi
ou
ServerTicketClient
```

puis :

```text id="ccyumf"
DatabaseTicketService
```

qui vérifie :

* l’identité ;
* le rôle ;
* le propriétaire.

SignalR utilise l’authentification ASP.NET Core pour associer une identité à chaque connexion, mais les autorisations liées aux ressources doivent toujours être appliquées par le code serveur concerné.

---

# 48. SignalR et les groupes

Nous envoyons actuellement :

```csharp id="2db89i"
Clients.All.TicketsChanged()
```

Une application plus grande pourrait créer des groupes :

```text id="84glsr"
organisation-12
équipe-support
agents
user-alice
```

Le serveur pourrait envoyer une notification uniquement au groupe concerné.

```csharp id="8ozhsz"
Clients.Group("organisation-12")
```

Il faut cependant retenir :

> L’appartenance à un groupe améliore le routage des messages ; elle ne remplace pas une autorisation appliquée à la ressource.

Même si un bug place Bob dans le mauvais groupe, l’API ne doit toujours pas lui renvoyer les tickets d’Alice.

---

# 49. Le hub n’est pas une API CRUD de remplacement

Nous aurions pu créer des méthodes de hub :

```csharp id="cf1jzc"
CreateTicket
CloseTicket
DeleteTicket
```

Puis envoyer toutes les opérations par SignalR.

Nous conservons pourtant l’API HTTP.

HTTP est adapté à des opérations métier comme :

```text id="osom6a"
créer une ressource ;
modifier son état ;
renvoyer 400, 403 ou 404 ;
utiliser l’antiforgery ;
journaliser les requêtes ;
tester avec un fichier .http.
```

SignalR est ici utilisé pour la notification.

```text id="f38id2"
HTTP
→ commandes et lectures

SignalR
→ notification des changements
```

Cette séparation rend l’architecture plus facile à comprendre et à diagnostiquer.

---

# 50. Activer des logs SignalR détaillés

En cas de problème, ajoute temporairement dans :

```text id="eejijy"
appsettings.Development.json
```

les catégories :

```json id="1nvps4"
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.AspNetCore.SignalR": "Debug",
      "Microsoft.AspNetCore.Http.Connections": "Debug"
    }
  }
}
```

La catégorie :

```text id="9f8a4p"
Microsoft.AspNetCore.SignalR
```

concerne notamment les hubs et les protocoles.

La catégorie :

```text id="82s8ru"
Microsoft.AspNetCore.Http.Connections
```

concerne les transports comme WebSockets et Long Polling.

Ces logs sont très détaillés.

Ne les conserve pas nécessairement au niveau `Debug` en production.

---

# 51. Problèmes fréquents

## L’URL du hub renvoie 404

Vérifie :

```csharp id="3msgh9"
app.MapHub<TicketHub>(
    "/hubs/tickets");
```

et :

```csharp id="j4uvht"
new Uri(
    navigationManager.BaseUri,
    "hubs/tickets");
```

## La connexion renvoie 401

Vérifie que :

* l’utilisateur est connecté ;
* le hub exige le même schéma de cookie ;
* le client utilise la même origine ;
* le cookie est encore valide.

## Les clients WebAssembly se connectent, mais ne reçoivent rien

Vérifie que le nom enregistré est exactement :

```csharp id="q7r1db"
nameof(
    ITicketHubClient.TicketsChanged)
```

Le suffixe `Async` n’est pas retiré automatiquement du nom des méthodes de hub. Utiliser une interface partagée évite cette ambiguïté.

## Interactive Server reçoit plusieurs fois les notifications

Vérifie que :

```csharp id="n377u2"
StopAsync
```

désabonne bien :

```csharp id="gxh8ev"
changePublisher.Changed -=
    HandleTicketsChangedAsync;
```

## Une exception indique que le thread n’est pas associé au Dispatcher

Le callback extérieur modifie probablement le composant sans passer par :

```csharp id="2jhz75"
InvokeAsync
```

Les notifications extérieures doivent être redirigées vers le contexte de synchronisation Blazor.

---

# 52. La nouvelle architecture complète

```text id="9blj6q"
MODIFICATION D’UN TICKET

Tickets.razor
    ↓
ITicketClient
    ↓
API ou service serveur
    ↓
DatabaseTicketService
    ↓
SQLite
    ↓
TicketChangePublisher
```

Puis le publisher diffuse dans deux directions :

```text id="7tnzzv"
TicketChangePublisher
├── événement local
│   └── ServerTicketRealtimeClient
│       └── page Interactive Server
│
└── IHubContext
    └── TicketHub
        └── SignalRTicketRealtimeClient
            └── page WebAssembly
```

Enfin :

```text id="4rk6dq"
Notification
    ↓
RefreshTicketsAsync
    ↓
lecture sécurisée
    ↓
nouveau rendu
```

---

# 53. Ce qu’il faut retenir

SignalR permet au serveur d’envoyer immédiatement des messages aux clients connectés.

Il choisit normalement le meilleur transport disponible :

```text id="1o6och"
WebSockets ;
Server-Sent Events ;
Long Polling.
```

Un hub est un point de communication entre le serveur et les clients.

Le hub ne doit pas conserver l’état métier de l’application.

Pour envoyer depuis un service extérieur au hub, nous utilisons :

```csharp id="25yv4x"
IHubContext
```

Notre serveur n’envoie aucune donnée sensible par SignalR.

Il envoie seulement :

```text id="nx5izp"
TicketsChanged
```

Chaque client recharge ensuite sa vue autorisée.

En Interactive Server, nous utilisons un événement .NET interne afin d’éviter une seconde connexion au même serveur.

En WebAssembly, nous utilisons une véritable connexion SignalR.

Le même composant dépend de :

```csharp id="sphp01"
ITicketRealtimeClient
```

et reçoit une implémentation différente selon son environnement.

Le client SignalR utilise :

```csharp id="qdhyaq"
.WithAutomaticReconnect()
```

pour tenter de rétablir une connexion interrompue.

Après une reconnexion, le client recharge la base afin de récupérer les changements manqués.

Une notification provenant de l’extérieur du renderer doit utiliser :

```csharp id="pbfbsy"
InvokeAsync
```

avant de modifier l’état d’un composant.

Le composant doit retirer ses abonnements et arrêter proprement le client temps réel lorsqu’il est détruit.

SignalR n’est pas un stockage durable.

```text id="h8gny7"
SignalR
→ avertit rapidement

SQLite et l’API
→ conservent et reconstruisent l’état fiable
```

Enfin, la protection du hub ne remplace pas l’autorisation métier.

La base et le service doivent toujours vérifier :

```text id="g7jpp5"
l’identité ;
le rôle ;
le propriétaire ;
les données envoyées.
```

La phrase essentielle du chapitre est :

> **SignalR ne remplace pas l’API ni la base de données : il avertit les clients qu’un changement vient d’avoir lieu, puis chacun recharge depuis la source de vérité les données qu’il est réellement autorisé à consulter.**
