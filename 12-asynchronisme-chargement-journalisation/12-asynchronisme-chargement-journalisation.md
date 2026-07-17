# Cours 12 — Asynchronisme, chargement et journalisation

Jusqu’à maintenant, toutes les opérations de notre service semblent immédiates.

Quand la page demande les tickets, le service renvoie directement sa liste :

```csharp
public IReadOnlyList<Ticket> GetAll()
{
    return tickets;
}
```

Quand l’utilisateur ferme un ticket, la méthode modifie immédiatement un objet en mémoire :

```csharp
public bool Close(int ticketId)
{
    var ticket = FindById(ticketId);

    if (ticket is null)
    {
        return false;
    }

    ticket.IsClosed = true;
    return true;
}
```

Cette rapidité vient du fait que notre service travaille avec une simple liste déjà présente dans la mémoire du serveur.

Une application réelle doit cependant effectuer des opérations plus lentes :

```text
interroger une base de données ;
appeler une API ;
lire un fichier ;
envoyer un courrier électronique ;
télécharger une pièce jointe ;
contacter un autre serveur.
```

Ces opérations peuvent prendre quelques millisecondes, plusieurs secondes ou même échouer.

Notre interface doit donc apprendre à :

```text
attendre sans bloquer inutilement l’application ;
indiquer qu’un chargement est en cours ;
empêcher les doubles clics ;
gérer les erreurs ;
enregistrer des informations techniques dans les logs.
```

C’est le rôle de la programmation asynchrone.

---

# 1. Une opération synchrone

Une méthode synchrone exécute son travail avant de rendre le contrôle à la méthode qui l’a appelée.

Prenons :

```csharp
private void CloseTicket(Ticket ticket)
{
    TicketService.Close(ticket.Id);

    notificationMessage =
        "Le ticket a été fermé.";
}
```

Le déroulement est linéaire :

```text
Appeler Close
       ↓
Attendre sa fin
       ↓
Préparer la notification
       ↓
Terminer la méthode
```

Tant que `Close` travaille uniquement en mémoire, cette attente est presque imperceptible.

Imaginons maintenant que le service doive contacter une base de données pendant trois secondes.

Si nous bloquons le thread pendant toute cette attente, ce thread reste immobilisé alors qu’il ne réalise aucun calcul utile. Il attend simplement une réponse extérieure.

C’est un peu comme un employé qui dépose un dossier au service voisin, puis reste debout devant la porte pendant trois secondes sans rien faire.

Une approche asynchrone lui permet plutôt de dire :

> Prévenez-moi lorsque le dossier sera prêt. En attendant, je rends la main.

---

# 2. Qu’est-ce qu’une opération asynchrone ?

Une opération asynchrone peut commencer maintenant et se terminer plus tard.

Elle est représentée en .NET par un objet appelé :

```text
Task
```

Le mot anglais signifie :

> tâche

Une `Task` ne représente pas nécessairement un nouveau thread. Elle représente surtout une opération dont la fin peut être observée.

```text
Task
├── opération encore en cours
├── opération terminée avec succès
├── opération terminée avec un résultat
├── opération terminée avec une erreur
└── opération annulée
```

La programmation asynchrone fondée sur `Task` permet au code de rendre le contrôle à son appelant lorsqu’il atteint une attente incomplète, puis de reprendre lorsque l’opération est terminée. Le mot-clé `async` ne crée pas automatiquement un thread d’arrière-plan.

---

# 3. `Task` et `Task<T>`

Une méthode asynchrone qui ne produit aucun résultat particulier retourne généralement :

```csharp
Task
```

Par exemple :

```csharp
public async Task SaveAsync()
{
    await SomeOperationAsync();
}
```

Nous voulons seulement savoir quand l’enregistrement est terminé.

Une méthode qui produit un résultat retourne :

```csharp
Task<T>
```

Le `T` représente le type du futur résultat.

Par exemple :

```csharp
public async Task<Ticket> CreateAsync()
{
    // ...
}
```

Cette méthode produira plus tard un objet `Ticket`.

Autre exemple :

```csharp
public async Task<bool> DeleteAsync(int ticketId)
{
    // ...
}
```

Cette méthode produira plus tard une valeur booléenne.

Nous pouvons lire ces types ainsi :

```text
Task
→ une opération qui se terminera plus tard

Task<Ticket>
→ une opération qui produira plus tard un Ticket

Task<bool>
→ une opération qui produira plus tard true ou false

Task<IReadOnlyList<Ticket>>
→ une opération qui produira plus tard une liste de tickets
```

Les méthodes asynchrones qui ne renvoient pas de valeur métier utilisent normalement `Task`, tandis que celles qui produisent un résultat utilisent `Task<TResult>`.

---

# 4. Le rôle de `async`

Une méthode utilisant `await` doit généralement être déclarée avec :

```csharp
async
```

Exemple :

```csharp
public async Task<Ticket> CreateAsync()
{
    await SimulateLatencyAsync();

    return new Ticket();
}
```

Le mot `async` indique au compilateur :

> Cette méthode peut contenir un ou plusieurs points d’attente avec `await`.

Il permet également au compilateur de transformer la méthode afin que son exécution puisse être interrompue puis reprise.

Mais ajouter seulement `async` ne rend pas magiquement une méthode non bloquante.

Cette méthode reste essentiellement synchrone :

```csharp
public async Task DoSomethingAsync()
{
    var result = 10 + 20;
}
```

Elle ne contient aucun `await`.

Le compilateur produira même un avertissement, car le mot `async` n’apporte ici rien d’utile.

---

# 5. Le rôle de `await`

![Fonctionnement de async et await en C#](ressources/async-await-flux.png)

Prenons :

```csharp
var tickets =
    await TicketService.GetAllAsync();
```

La méthode `GetAllAsync` retourne immédiatement un objet représentant l’opération :

```text
Task<IReadOnlyList<Ticket>>
```

Le mot :

```csharp
await
```

signifie :

> Attends que cette tâche soit terminée avant de continuer cette méthode.

Mais cette attente ne bloque pas nécessairement le thread.

Lorsque l’opération n’est pas encore terminée, `await` suspend la méthode actuelle et rend le contrôle à son appelant. Lorsque l’opération se termine, l’exécution reprend après le `await`.

Le déroulement ressemble à ceci :

```text
Début de LoadTicketsAsync
        ↓
Appel de GetAllAsync
        ↓
La tâche n’est pas terminée
        ↓
await suspend LoadTicketsAsync
        ↓
Le contrôle est rendu à Blazor
        ↓
La tâche se termine
        ↓
LoadTicketsAsync reprend
        ↓
La variable tickets reçoit le résultat
```

---

# 6. `await` ne signifie pas « lancer en parallèle »

Il ne faut pas confondre plusieurs concepts.

```text
Asynchrone
→ ne pas bloquer inutilement pendant une attente

Parallèle
→ effectuer plusieurs calculs au même moment

Thread d’arrière-plan
→ exécuter du travail sur un autre thread
```

Une opération réseau ou une lecture de base de données est souvent une opération d’entrée-sortie.

Pendant une grande partie de son temps, le programme attend une réponse extérieure. Il n’est pas nécessaire de réserver un thread uniquement pour cette attente.

À l’inverse, un calcul très lourd utilisant intensivement le processeur peut nécessiter une autre stratégie.

Dans ce chapitre, nous nous intéressons principalement aux opérations d’entrée-sortie que nous rencontrerons avec une API ou une base de données.

---

# 7. Une analogie avec le restaurant

Imaginons un serveur dans un restaurant.

Une approche bloquante fonctionnerait ainsi :

```text
Le serveur prend une commande.
Il reste devant la cuisine.
Il attend que le plat soit prêt.
Il apporte le plat.
Il prend seulement ensuite la commande suivante.
```

Une approche asynchrone ressemble plutôt à ceci :

```text
Le serveur prend une commande.
Il transmet la commande à la cuisine.
Il sert d’autres tables pendant la préparation.
La cuisine signale que le plat est prêt.
Le serveur reprend cette commande.
```

La cuisine continue son travail.

Le serveur n’a pas créé un clone de lui-même. Il a simplement évité de rester inutilement bloqué.

Dans notre application :

```text
serveur du restaurant
→ code de l’application

commande en cuisine
→ opération de base de données ou appel HTTP

notification du plat prêt
→ fin de la Task
```

---

# 8. Les méthodes à ne pas utiliser pour attendre

Nous pourrions être tentés d’écrire :

```csharp
var tickets =
    TicketService.GetAllAsync().Result;
```

ou :

```csharp
TicketService.GetAllAsync().Wait();
```

Ces méthodes forcent une attente bloquante.

De même :

```csharp
Thread.Sleep(2000);
```

immobilise le thread pendant deux secondes.

Dans les composants Blazor, Microsoft déconseille notamment les appels bloquants comme :

```text
.Result
.Wait()
.WaitAll()
.Thread.Sleep()
.GetAwaiter().GetResult()
```

car ils empêchent l’application de reprendre son travail normalement pendant l’attente.

Nous utiliserons plutôt :

```csharp
await TicketService.GetAllAsync();
```

et, pour simuler une attente :

```csharp
await Task.Delay(600);
```

---

# 9. Pourquoi les méthodes se terminent-elles par `Async` ?

Nous allons renommer :

```csharp
GetAll
```

en :

```csharp
GetAllAsync
```

et :

```csharp
Create
```

en :

```csharp
CreateAsync
```

Le suffixe `Async` est une convention de nommage.

Il indique immédiatement au développeur :

> Cette méthode retourne une tâche et doit probablement être attendue.

Comparons :

```csharp
TicketService.Delete(ticketId);
```

et :

```csharp
await TicketService.DeleteAsync(ticketId);
```

La seconde forme indique clairement que l’opération peut ne pas être immédiate.

Cette convention rend également les erreurs de lecture plus faciles à détecter.

---

# 10. Transformer l’interface du service

Ouvre :

```text
Services/ITicketService.cs
```

Remplace son contenu par :

```csharp
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Services;

public interface ITicketService
{
    Task<IReadOnlyList<Ticket>> GetAllAsync(
        CancellationToken cancellationToken = default);

    Task<Ticket> CreateAsync(
        string title,
        string description,
        TicketPriority priority,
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

Toutes les opérations sont maintenant asynchrones.

---

# 11. Pourquoi ajouter un `CancellationToken` ?

Chaque méthode reçoit également :

```csharp
CancellationToken cancellationToken = default
```

Un `CancellationToken` permet à l’appelant de signaler :

> Le résultat de cette opération ne m’intéresse plus. Essaie de l’arrêter proprement.

Imaginons qu’un utilisateur quitte la page pendant le chargement.

Il peut devenir inutile de poursuivre une requête lente uniquement pour mettre à jour un composant qui n’est plus affiché.

Le token permet de propager une demande d’annulation jusqu’aux opérations compatibles :

```text
Composant
    ↓ token
Service
    ↓ token
API ou base de données
```

La valeur :

```csharp
default
```

signifie que l’appelant n’est pas obligé de fournir un token pour le moment.

Nous préparerons ainsi notre service pour le futur sans encore construire toute la gestion de l’annulation dans la page.

---

# 12. Injecter un logger dans le service

Nous voulons également observer ce que fait le service.

Modifie le début de `InMemoryTicketService` :

```csharp
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Services;

public sealed class InMemoryTicketService
    : ITicketService
{
    private readonly ILogger<InMemoryTicketService> logger;

    public InMemoryTicketService(
        ILogger<InMemoryTicketService> logger)
    {
        this.logger = logger;
    }

    // ...
}
```

Le service dépend maintenant de :

```csharp
ILogger<InMemoryTicketService>
```

`ILogger` est l’outil de journalisation fourni par .NET.

Le type générique :

```csharp
<InMemoryTicketService>
```

donne une catégorie au logger.

Les messages pourront donc être associés à :

```text
MiniHelpDesk.Services.InMemoryTicketService
```

Nous n’avons pas besoin d’enregistrer manuellement `ILogger` dans `Program.cs`. `WebApplication.CreateBuilder` configure déjà le système de journalisation et plusieurs fournisseurs par défaut, notamment la console et la sortie de débogage.

---

# 13. Simuler une opération lente

Notre service travaille encore uniquement en mémoire.

Pour observer le chargement, nous allons simuler une latence.

Ajoute cette méthode :

```csharp
private static Task SimulateLatencyAsync(
    CancellationToken cancellationToken)
{
    return Task.Delay(
        TimeSpan.FromMilliseconds(600),
        cancellationToken);
}
```

`Task.Delay` crée une tâche qui se termine après le délai demandé.

Contrairement à :

```csharp
Thread.Sleep(600);
```

`Task.Delay` n’immobilise pas inutilement le thread pendant l’attente.

La durée de 600 millisecondes est volontairement visible, tout en restant courte.

```text
600 millisecondes
= 0,6 seconde
```

Cette attente est purement pédagogique.

Quand nous utiliserons une vraie base de données ou une API, nous supprimerons cette simulation. La latence proviendra alors de l’opération réelle.

---

# 14. Retourner une copie de la liste

Nous allons également éviter de renvoyer directement les objets internes du service.

Ajoute cette méthode :

```csharp
private static Ticket CopyTicket(Ticket source)
{
    return new Ticket
    {
        Id = source.Id,
        Title = source.Title,
        Description = source.Description,
        Priority = source.Priority,
        IsClosed = source.IsClosed
    };
}
```

Puis cette méthode :

```csharp
private List<Ticket> CreateSnapshot()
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

Un **snapshot** est une photographie de l’état actuel des données.

Le composant reçoit donc des copies :

```text
Collection interne du service
        ↓ copies
Liste affichée par le composant
```

Le composant ne peut plus modifier accidentellement les objets internes du service en écrivant directement :

```csharp
ticket.IsClosed = true;
```

Pour modifier l’état réel, il doit appeler :

```csharp
TicketService.CloseAsync(...)
```

Cela renforce la séparation entre l’interface et le stockage.

---

# 15. La méthode `GetAllAsync`

Ajoute :

```csharp
public async Task<IReadOnlyList<Ticket>> GetAllAsync(
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    var snapshot = CreateSnapshot();

    logger.LogInformation(
        "Lecture de {TicketCount} tickets.",
        snapshot.Count);

    return snapshot;
}
```

La méthode retourne :

```text
Task<IReadOnlyList<Ticket>>
```

Après le délai simulé, elle crée une copie de la collection.

Elle écrit ensuite un message dans les logs :

```csharp
logger.LogInformation(
    "Lecture de {TicketCount} tickets.",
    snapshot.Count);
```

Si la liste contient trois tickets, la console pourra afficher un message proche de :

```text
Lecture de 3 tickets.
```

---

# 16. Le journal structuré

Nous aurions pu écrire :

```csharp
logger.LogInformation(
    $"Lecture de {snapshot.Count} tickets.");
```

Mais nous préférons :

```csharp
logger.LogInformation(
    "Lecture de {TicketCount} tickets.",
    snapshot.Count);
```

La partie :

```text
{TicketCount}
```

est un emplacement structuré.

Le système de journalisation reçoit séparément :

```text
le modèle du message ;
le nom TicketCount ;
la valeur numérique.
```

Un fournisseur de logs peut donc enregistrer `TicketCount` comme une véritable donnée interrogeable, plutôt que comme un simple morceau de texte. Microsoft recommande d’utiliser des modèles de message nommés pour permettre la journalisation structurée.

---

# 17. La création asynchrone

Remplace la méthode de création par :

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

    logger.LogInformation(
        "Ticket {TicketId} créé avec la priorité {Priority}.",
        ticket.Id,
        ticket.Priority);

    return CopyTicket(ticket);
}
```

Le service conserve l’objet interne dans sa collection.

Il renvoie une copie au composant :

```csharp
return CopyTicket(ticket);
```

La page peut ainsi afficher les informations du ticket créé sans recevoir la référence interne du service.

---

# 18. La fermeture asynchrone

Ajoute :

```csharp
public async Task<bool> CloseAsync(
    int ticketId,
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    var ticket = FindById(ticketId);

    if (ticket is null)
    {
        logger.LogWarning(
            "Fermeture impossible : ticket {TicketId} introuvable.",
            ticketId);

        return false;
    }

    ticket.IsClosed = true;

    logger.LogInformation(
        "Ticket {TicketId} fermé.",
        ticketId);

    return true;
}
```

Nous utilisons deux niveaux de log.

```csharp
LogInformation
```

indique une opération normale importante.

```csharp
LogWarning
```

indique une situation inhabituelle qui n’empêche pas nécessairement l’application de continuer.

---

# 19. La réouverture asynchrone

```csharp
public async Task<bool> ReopenAsync(
    int ticketId,
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    var ticket = FindById(ticketId);

    if (ticket is null)
    {
        logger.LogWarning(
            "Réouverture impossible : ticket {TicketId} introuvable.",
            ticketId);

        return false;
    }

    ticket.IsClosed = false;

    logger.LogInformation(
        "Ticket {TicketId} rouvert.",
        ticketId);

    return true;
}
```

---

# 20. La suppression asynchrone

```csharp
public async Task<bool> DeleteAsync(
    int ticketId,
    CancellationToken cancellationToken = default)
{
    await SimulateLatencyAsync(cancellationToken);

    var ticket = FindById(ticketId);

    if (ticket is null)
    {
        logger.LogWarning(
            "Suppression impossible : ticket {TicketId} introuvable.",
            ticketId);

        return false;
    }

    tickets.Remove(ticket);

    logger.LogInformation(
        "Ticket {TicketId} supprimé.",
        ticketId);

    return true;
}
```

---

# 21. Le fichier complet `InMemoryTicketService.cs`

Le service complet devient :

```csharp
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Services;

public sealed class InMemoryTicketService
    : ITicketService
{
    private readonly ILogger<InMemoryTicketService> logger;

    private readonly List<Ticket> tickets =
    [
        new Ticket
        {
            Id = 1,
            Title = "Imprimante bloquée",
            Description =
                "L’imprimante du deuxième étage ne répond plus.",
            Priority = TicketPriority.Normal,
            IsClosed = false
        },
        new Ticket
        {
            Id = 2,
            Title = "Mot de passe oublié",
            Description =
                "L’utilisateur ne peut plus ouvrir sa session.",
            Priority = TicketPriority.High,
            IsClosed = true
        }
    ];

    private int nextTicketId = 3;

    public InMemoryTicketService(
        ILogger<InMemoryTicketService> logger)
    {
        this.logger = logger;
    }

    public async Task<IReadOnlyList<Ticket>> GetAllAsync(
        CancellationToken cancellationToken = default)
    {
        await SimulateLatencyAsync(cancellationToken);

        var snapshot = CreateSnapshot();

        logger.LogInformation(
            "Lecture de {TicketCount} tickets.",
            snapshot.Count);

        return snapshot;
    }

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

        logger.LogInformation(
            "Ticket {TicketId} créé avec la priorité {Priority}.",
            ticket.Id,
            ticket.Priority);

        return CopyTicket(ticket);
    }

    public async Task<bool> CloseAsync(
        int ticketId,
        CancellationToken cancellationToken = default)
    {
        await SimulateLatencyAsync(cancellationToken);

        var ticket = FindById(ticketId);

        if (ticket is null)
        {
            logger.LogWarning(
                "Fermeture impossible : " +
                "ticket {TicketId} introuvable.",
                ticketId);

            return false;
        }

        ticket.IsClosed = true;

        logger.LogInformation(
            "Ticket {TicketId} fermé.",
            ticketId);

        return true;
    }

    public async Task<bool> ReopenAsync(
        int ticketId,
        CancellationToken cancellationToken = default)
    {
        await SimulateLatencyAsync(cancellationToken);

        var ticket = FindById(ticketId);

        if (ticket is null)
        {
            logger.LogWarning(
                "Réouverture impossible : " +
                "ticket {TicketId} introuvable.",
                ticketId);

            return false;
        }

        ticket.IsClosed = false;

        logger.LogInformation(
            "Ticket {TicketId} rouvert.",
            ticketId);

        return true;
    }

    public async Task<bool> DeleteAsync(
        int ticketId,
        CancellationToken cancellationToken = default)
    {
        await SimulateLatencyAsync(cancellationToken);

        var ticket = FindById(ticketId);

        if (ticket is null)
        {
            logger.LogWarning(
                "Suppression impossible : " +
                "ticket {TicketId} introuvable.",
                ticketId);

            return false;
        }

        tickets.Remove(ticket);

        logger.LogInformation(
            "Ticket {TicketId} supprimé.",
            ticketId);

        return true;
    }

    private Ticket? FindById(int ticketId)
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

    private List<Ticket> CreateSnapshot()
    {
        var snapshot =
            new List<Ticket>(tickets.Count);

        foreach (var ticket in tickets)
        {
            snapshot.Add(CopyTicket(ticket));
        }

        return snapshot;
    }

    private static Ticket CopyTicket(Ticket source)
    {
        return new Ticket
        {
            Id = source.Id,
            Title = source.Title,
            Description = source.Description,
            Priority = source.Priority,
            IsClosed = source.IsClosed
        };
    }

    private static Task SimulateLatencyAsync(
        CancellationToken cancellationToken)
    {
        return Task.Delay(
            TimeSpan.FromMilliseconds(600),
            cancellationToken);
    }

    private static void ValidateCreation(
        string title,
        string description,
        TicketPriority priority)
    {
        if (title.Length is < 5 or > 100)
        {
            throw new ArgumentException(
                "Le titre doit contenir " +
                "entre 5 et 100 caractères.",
                nameof(title));
        }

        if (description.Length is < 10 or > 500)
        {
            throw new ArgumentException(
                "La description doit contenir " +
                "entre 10 et 500 caractères.",
                nameof(description));
        }

        if (!Enum.IsDefined(
            typeof(TicketPriority),
            priority))
        {
            throw new ArgumentOutOfRangeException(
                nameof(priority),
                "La priorité n’est pas valide.");
        }
    }
}
```

---

# 22. Les niveaux de journalisation

![Journalisation structurée et niveaux de logs](ressources/journalisation-structuree-niveaux.png)

`ILogger` propose plusieurs niveaux.

Du plus détaillé au plus grave, nous trouvons notamment :

```text
Trace
Debug
Information
Warning
Error
Critical
```

Nous pouvons les comprendre ainsi :

```text
Trace
→ détails extrêmement fins

Debug
→ informations utiles au développement

Information
→ déroulement normal de l’application

Warning
→ situation inhabituelle, mais gérable

Error
→ opération ayant échoué

Critical
→ défaillance très grave de l’application
```

Nous utilisons :

```csharp
logger.LogInformation(...)
```

pour une création normale.

Nous utilisons :

```csharp
logger.LogWarning(...)
```

lorsqu’un identifiant demandé est introuvable.

Nous utiliserons :

```csharp
logger.LogError(...)
```

lorsqu’une véritable exception empêche une opération de réussir.

---

# 23. Configurer les niveaux dans `appsettings`

Ouvre :

```text
appsettings.Development.json
```

Il contient probablement déjà une configuration proche de :

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

Nous pouvons ajouter une ligne spécifique à notre application :

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "MiniHelpDesk": "Information"
    }
  }
}
```

La catégorie :

```text
MiniHelpDesk
```

couvre les loggers dont le nom commence par cet espace de noms.

La configuration des niveaux de log est habituellement placée dans la section `Logging` des fichiers `appsettings.{Environment}.json`.

---

# 24. Où les logs apparaissent-ils ?

Lance l’application avec :

```bash
dotnet watch
```

Lorsque la page charge les tickets, tu verras dans le terminal un message proche de :

```text
info:
MiniHelpDesk.Services.InMemoryTicketService

Lecture de 2 tickets.
```

Quand un ticket est créé :

```text
Ticket 3 créé avec la priorité High.
```

En développement, les modèles ASP.NET Core configurent notamment les fournisseurs Console et Debug. Les logs peuvent donc apparaître dans le terminal, dans la sortie de débogage de Visual Studio ou dans la fenêtre du serveur ASP.NET Core.

---

# 25. Les logs ne sont pas des messages utilisateur

Il faut séparer deux publics.

L’utilisateur doit voir :

```text
Le ticket a été créé.
```

Le développeur ou l’exploitant doit voir dans les logs :

```text
Ticket 3 créé avec la priorité High.
```

En cas d’erreur, l’utilisateur ne doit pas recevoir :

```text
System.Net.Http.HttpRequestException:
Connection refused at Socket.ConnectAsync...
```

Ce message est technique et peut même révéler des détails sensibles.

Nous affichons plutôt :

```text
Impossible de créer le ticket.
Réessayez dans quelques instants.
```

Puis nous enregistrons l’exception complète dans les logs.

```text
Interface
→ message clair et non technique

Logs
→ détails nécessaires au diagnostic
```

---

# 26. Charger les données au démarrage du composant

Notre page appelait jusqu’ici le service directement pendant le rendu :

```csharp
var allTickets = TicketService.GetAll();
```

Ce n’est plus possible avec une méthode asynchrone.

Nous ne pouvons pas écrire :

```razor
@{
    var tickets =
        await TicketService.GetAllAsync();
}
```

de cette manière dans le rendu ordinaire.

Nous allons charger les tickets pendant l’initialisation du composant.

Blazor possède pour cela une méthode de cycle de vie :

```csharp
OnInitializedAsync
```

Elle est appelée lors de l’initialisation de l’instance du composant. Si elle retourne une tâche incomplète, Blazor attend la tâche et rend de nouveau le composant après sa fin.

---

# 27. Qu’est-ce que le cycle de vie ?

Un composant traverse plusieurs étapes :

```text
Création de l’instance
        ↓
Injection des dépendances
        ↓
Initialisation
        ↓
Réception des paramètres
        ↓
Rendu
        ↓
Gestion des événements
        ↓
Nouveaux rendus éventuels
        ↓
Destruction
```

Blazor fournit des méthodes que nous pouvons redéfinir pour intervenir à certains moments.

Par exemple :

```csharp
OnInitialized()
```

pour une initialisation synchrone ;

```csharp
OnInitializedAsync()
```

pour une initialisation asynchrone ;

```csharp
OnParametersSetAsync()
```

lorsque des paramètres sont reçus ;

```csharp
OnAfterRenderAsync()
```

après un rendu.

Pour charger les tickets une première fois, `OnInitializedAsync` est le choix naturel.

---

# 28. Ajouter le logger à la page

En haut de `Tickets.razor`, ajoute :

```razor
@inject ITicketService TicketService
@inject ILogger<Tickets> Logger
```

Le premier service gère les tickets.

Le second enregistre les événements techniques de la page.

Nous avons donc deux dépendances :

```text
Tickets.razor
├── ITicketService
└── ILogger<Tickets>
```

---

# 29. Le nouvel état de la page

Dans le bloc `@code`, ajoute :

```csharp
private List<Ticket> tickets = [];

private bool isLoading = true;
private bool isBusy;

private string? loadError;
```

La variable :

```csharp
tickets
```

contient le snapshot actuellement affiché.

La variable :

```csharp
isLoading
```

indique que le chargement initial est en cours.

La variable :

```csharp
isBusy
```

indique qu’une opération de création, fermeture, réouverture ou suppression est en cours.

La variable :

```csharp
loadError
```

contient un message si le chargement initial échoue.

Notre page peut maintenant se trouver dans plusieurs états :

```text
Chargement
Erreur de chargement
Données disponibles
Opération en cours
```

---

# 30. Initialiser le composant

Ajoute :

```csharp
protected override async Task OnInitializedAsync()
{
    await LoadTicketsAsync();
}
```

Le mot :

```csharp
override
```

indique que nous redéfinissons une méthode fournie par `ComponentBase`.

Le mot :

```csharp
protected
```

signifie que cette méthode est accessible à la classe et à ses éventuelles classes dérivées, mais pas comme une méthode publique ordinaire.

La méthode appelle :

```csharp
LoadTicketsAsync()
```

et attend sa fin.

---

# 31. Charger les tickets

Ajoute :

```csharp
private async Task LoadTicketsAsync()
{
    isLoading = true;
    loadError = null;

    try
    {
        await RefreshTicketsAsync();

        Logger.LogInformation(
            "Page des tickets chargée avec {TicketCount} tickets.",
            tickets.Count);
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Impossible de charger les tickets.");

        loadError =
            "Impossible de charger les tickets. " +
            "Réessayez dans quelques instants.";
    }
    finally
    {
        isLoading = false;
    }
}
```

La structure :

```csharp
try
catch
finally
```

permet de gérer les erreurs.

Le bloc `try` contient l’opération normale.

Le bloc `catch` est exécuté si une exception se produit.

Le bloc `finally` est exécuté dans les deux cas.

```text
Succès :
try → finally

Échec :
try → catch → finally
```

Ainsi :

```csharp
isLoading = false;
```

est toujours exécuté.

---

# 32. Actualiser le snapshot

Ajoute :

```csharp
private async Task RefreshTicketsAsync()
{
    var loadedTickets =
        await TicketService.GetAllAsync();

    tickets =
        new List<Ticket>(loadedTickets);
}
```

Le service retourne une liste en lecture seule.

La page crée sa propre liste locale :

```csharp
new List<Ticket>(loadedTickets)
```

Cette liste représente ce que l’interface connaît actuellement.

Après une modification du service, nous rappellerons `RefreshTicketsAsync` pour récupérer un nouveau snapshot.

---

# 33. L’état doit rester valide avant `await`

Regardons le début de `LoadTicketsAsync` :

```csharp
isLoading = true;
loadError = null;

await RefreshTicketsAsync();
```

Nous plaçons le composant dans un état cohérent **avant** le premier `await`.

Pendant que la tâche est incomplète, Blazor peut avoir l’occasion de rendre le composant.

Il doit donc déjà savoir :

```text
Le chargement est en cours.
Il n’existe pas encore d’erreur.
La liste peut être vide.
```

La documentation Blazor demande qu’une méthode de cycle de vie asynchrone laisse le composant dans un état valide pour le rendu avant de retourner une tâche incomplète.

---

# 34. Afficher le chargement

![Cycle de chargement d’un composant Blazor](ressources/cycle-chargement-composant.png)

Au début du markup de `Tickets.razor`, calcule les valeurs à partir de la liste locale :

```razor
@{
    var visibleTickets =
        GetVisibleTickets(tickets);

    var pageHeading =
        $"Tickets ({tickets.Count})";
}
```

Puis, après le titre, ajoute :

```razor
@if (isLoading)
{
    <section
        class="loading-panel"
        role="status"
        aria-live="polite">

        <p>Chargement des tickets…</p>
    </section>
}
else if (loadError is not null)
{
    <section
        class="error-panel"
        role="alert">

        <p>@loadError</p>

        <button
            type="button"
            @onclick="LoadTicketsAsync">

            Réessayer
        </button>
    </section>
}
else
{
    @* Le formulaire, la recherche et la liste vont ici. *@
}
```

Lorsque `isLoading` vaut `true`, la page n’essaie pas d’afficher le formulaire ou la liste.

Elle indique clairement :

```text
Chargement des tickets…
```

Si le chargement échoue, elle affiche le message et un bouton permettant de réessayer.

---

# 35. Une nuance liée au prérendu

Notre Blazor Web App utilise normalement le prérendu serveur par défaut.

Lors d’un chargement complet de la page, `OnInitializedAsync` peut être appelé deux fois :

```text
une fois pendant le prérendu statique ;
une fois lorsque le composant devient interactif.
```

Tu peux donc voir certains logs apparaître deux fois lors d’un rafraîchissement complet. Ce comportement est prévu par le modèle de prérendu. Les navigations internes interactives ne suivent pas nécessairement le même trajet.

Nous ne corrigeons pas encore cette double exécution.

Les solutions possibles impliquent notamment :

```text
la persistance de l’état du prérendu ;
le streaming du rendu ;
la désactivation ciblée du prérendu.
```

Nous les étudierons avec les modes de rendu.

Pour notre service en mémoire, la double lecture ne modifie aucune donnée.

---

# 36. Transformer la création en méthode asynchrone

Dans `EditForm`, remplace :

```razor
OnValidSubmit="AddTicket"
```

par :

```razor
OnValidSubmit="AddTicketAsync"
```

Puis crée :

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
        var ticket =
            await TicketService.CreateAsync(
                newTicket.Title,
                newTicket.Description,
                newTicket.Priority!.Value);

        await RefreshTicketsAsync();

        searchText = "";
        newTicket = new NewTicketFormModel();

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été ajouté.";
    }
    catch (ArgumentException exception)
    {
        Logger.LogWarning(
            exception,
            "Création refusée en raison de données invalides.");

        notificationMessage =
            "Le ticket n’a pas été créé, " +
            "car certaines données sont invalides.";
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Erreur pendant la création d’un ticket.");

        notificationMessage =
            "Impossible de créer le ticket. " +
            "Réessayez dans quelques instants.";
    }
    finally
    {
        isBusy = false;
    }
}
```

Le formulaire effectue déjà sa validation normale.

Le `catch` d’`ArgumentException` protège néanmoins la page si les règles du service refusent encore les données.

Le second `catch` gère une erreur technique inattendue.

---

# 37. Désactiver le bouton pendant l’opération

Modifie le bouton du formulaire :

```razor
<button
    type="submit"
    class="add-button"
    disabled="@isBusy">

    @if (isBusy)
    {
        <span>Traitement en cours…</span>
    }
    else
    {
        <span>Ajouter le ticket</span>
    }
</button>
```

La variable :

```csharp
isBusy
```

empêche l’utilisateur d’envoyer immédiatement plusieurs fois la même opération.

Le texte du bouton indique également que l’application travaille.

```text
Avant le clic :
Ajouter le ticket

Pendant l’opération :
Traitement en cours…
```

Le bouton `Effacer` devrait lui aussi être désactivé :

```razor
<button
    type="button"
    class="secondary-button"
    disabled="@isBusy"
    @onclick="ResetNewTicketForm">

    Effacer
</button>
```

---

# 38. Transformer la fermeture

Remplace la méthode synchrone par :

```csharp
private async Task CloseTicketAsync(
    Ticket ticket)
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
            await TicketService.CloseAsync(ticket.Id);

        if (!wasClosed)
        {
            notificationMessage =
                "Le ticket demandé est introuvable.";

            return;
        }

        await RefreshTicketsAsync();

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été fermé.";
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Erreur pendant la fermeture du ticket {TicketId}.",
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

Le `return` situé dans le bloc `try` n’empêche pas le `finally` de s’exécuter.

Même si le ticket est introuvable :

```csharp
isBusy = false;
```

sera bien exécuté.

---

# 39. Transformer la réouverture

```csharp
private async Task ReopenTicketAsync(
    Ticket ticket)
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
            await TicketService.ReopenAsync(ticket.Id);

        if (!wasReopened)
        {
            notificationMessage =
                "Le ticket demandé est introuvable.";

            return;
        }

        await RefreshTicketsAsync();

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été rouvert.";
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Erreur pendant la réouverture du ticket {TicketId}.",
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

---

# 40. Transformer la suppression

```csharp
private async Task DeleteTicketAsync(
    Ticket ticket)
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
            await TicketService.DeleteAsync(ticket.Id);

        if (!wasDeleted)
        {
            notificationMessage =
                "Le ticket demandé est introuvable.";

            return;
        }

        await RefreshTicketsAsync();

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été supprimé.";
    }
    catch (Exception exception)
    {
        Logger.LogError(
            exception,
            "Erreur pendant la suppression du ticket {TicketId}.",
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

# 41. Mettre à jour les callbacks du parent

Dans la boucle de `Tickets.razor`, remplace :

```razor
<TicketCard
    Ticket="ticket"
    OnClose="CloseTicket"
    OnReopen="ReopenTicket"
    OnDelete="DeleteTicket" />
```

par :

```razor
<TicketCard
    @key="ticket.Id"
    Ticket="ticket"
    IsBusy="isBusy"
    OnClose="CloseTicketAsync"
    OnReopen="ReopenTicketAsync"
    OnDelete="DeleteTicketAsync" />
```

`EventCallback<Ticket>` accepte une méthode retournant :

```csharp
Task
```

Blazor peut donc attendre correctement la fin de l’opération avant de considérer l’événement terminé. Lorsqu’un gestionnaire d’événement retourne une tâche incomplète, Blazor attend son achèvement puis rend de nouveau le composant.

---

# 42. Désactiver les boutons de `TicketCard`

Dans `TicketCard.razor`, ajoute ce paramètre :

```csharp
[Parameter]
public bool IsBusy { get; set; }
```

Puis ajoute :

```razor
disabled="@IsBusy"
```

à chacun des boutons.

Exemple :

```razor
<button
    type="button"
    disabled="@IsBusy"
    @onclick="RequestCloseAsync">

    Fermer
</button>
```

Même modification pour :

```text
Rouvrir
Supprimer
```

Pendant une opération, tous les boutons sont désactivés.

Notre solution est volontairement simple : une seule opération peut être en cours sur toute la page.

Plus tard, nous pourrions gérer un état séparé pour chaque ticket afin de ne désactiver que la carte concernée.

---

# 43. Ne jamais utiliser `async void`

Nos méthodes utilisent :

```csharp
private async Task AddTicketAsync()
```

et non :

```csharp
private async void AddTicketAsync()
```

Une méthode `async void` ne peut pas être attendue par son appelant.

Les exceptions qu’elle produit sont également beaucoup plus difficiles à suivre et à gérer.

Dans les composants Blazor, les gestionnaires asynchrones doivent normalement retourner `Task`. Microsoft déconseille `async void` pour les gestionnaires Blazor, car le framework ne peut pas suivre leur fin ni traiter correctement leurs exceptions.

La règle est :

```text
Méthode synchrone sans résultat
→ void

Méthode asynchrone sans résultat métier
→ Task

Méthode asynchrone avec résultat
→ Task<T>
```

---

# 44. Pourquoi attraper les exceptions dans la page ?

En Interactive Server, une exception non gérée dans un gestionnaire d’événement ou dans une méthode de cycle de vie peut interrompre le circuit Blazor.

Le framework considère qu’après une exception non gérée, l’état du circuit peut être incohérent et son fonctionnement ne peut plus être garanti.

C’est pourquoi nous entourons les opérations susceptibles d’échouer :

```csharp
try
{
    await TicketService.CreateAsync(...);
}
catch (Exception exception)
{
    Logger.LogError(exception, ...);
    notificationMessage = "...";
}
```

Cela ne signifie pas qu’il faut attraper silencieusement toutes les exceptions partout.

Nous devons :

```text
gérer les erreurs auxquelles l’interface peut raisonnablement réagir ;
journaliser les détails techniques ;
afficher un message sûr à l’utilisateur ;
laisser remonter les erreurs impossibles à traiter correctement.
```

---

# 45. Le contexte de synchronisation Blazor

En Interactive Server, Blazor organise l’exécution d’un circuit comme s’il possédait un seul fil logique.

Deux circuits d’utilisateurs différents peuvent fonctionner en parallèle, mais Blazor évite que deux morceaux de code d’un même circuit modifient simultanément son état comme s’ils s’exécutaient exactement au même moment.

Une méthode asynchrone peut toutefois être interrompue à un `await`.

Pendant cette attente, un autre événement du même circuit peut être traité avant que la première méthode ne reprenne.

C’est pourquoi nous définissons :

```csharp
isBusy = true;
```

avant le premier `await`.

Une deuxième action voit alors cet état :

```csharp
if (isBusy)
{
    return;
}
```

Nous évitons ainsi de lancer plusieurs modifications en concurrence dans notre page.

---

# 46. Ajouter les styles de chargement

Dans `Tickets.razor.css`, ajoute :

```css
.loading-panel,
.error-panel {
    max-width: 42rem;
    margin-bottom: 1.5rem;
    padding: 1rem;
    border-radius: 0.5rem;
}

.loading-panel {
    border: 1px solid #8aa9c7;
    background: #f1f7fc;
}

.error-panel {
    border: 1px solid #b42318;
    background: #fff2f0;
}

.error-panel button {
    padding: 0.5rem 0.85rem;
    border: 1px solid #777;
    border-radius: 0.35rem;
    background: white;
    cursor: pointer;
}

button:disabled {
    cursor: not-allowed;
    opacity: 0.55;
}
```

La couleur aide à distinguer les états, mais les textes restent indispensables.

L’utilisateur ne doit pas être obligé de reconnaître une couleur pour comprendre qu’une erreur s’est produite.

---

# 47. Le début final de `Tickets.razor`

Le début du composant devient :

```razor
@page "/tickets"

@inject ITicketService TicketService
@inject ILogger<Tickets> Logger

@{
    var visibleTickets =
        GetVisibleTickets(tickets);

    var pageHeading =
        $"Tickets ({tickets.Count})";
}

<PageTitle>@pageHeading</PageTitle>

<h1>@pageHeading</h1>

@if (isLoading)
{
    <section
        class="loading-panel"
        role="status"
        aria-live="polite">

        <p>Chargement des tickets…</p>
    </section>
}
else if (loadError is not null)
{
    <section
        class="error-panel"
        role="alert">

        <p>@loadError</p>

        <button
            type="button"
            @onclick="LoadTicketsAsync">

            Réessayer
        </button>
    </section>
}
else
{
    @if (!string.IsNullOrWhiteSpace(
        notificationMessage))
    {
        <p class="notification" role="status">
            @notificationMessage
        </p>
    }

    @* La recherche, le formulaire
       et la liste des cartes sont placés ici. *@
}
```

Tout le contenu interactif normal de la page doit être placé à l’intérieur du dernier bloc `else`.

---

# 48. Le bloc `@code` principal final

La partie principale du bloc devient :

```csharp
@code {
    private List<Ticket> tickets = [];

    private string notificationMessage = "";
    private string searchText = "";
    private string? loadError;

    private bool isLoading = true;
    private bool isBusy;

    private NewTicketFormModel newTicket = new();

    protected override async Task OnInitializedAsync()
    {
        await LoadTicketsAsync();
    }

    private async Task LoadTicketsAsync()
    {
        isLoading = true;
        loadError = null;

        try
        {
            await RefreshTicketsAsync();

            Logger.LogInformation(
                "Page des tickets chargée " +
                "avec {TicketCount} tickets.",
                tickets.Count);
        }
        catch (Exception exception)
        {
            Logger.LogError(
                exception,
                "Impossible de charger les tickets.");

            loadError =
                "Impossible de charger les tickets. " +
                "Réessayez dans quelques instants.";
        }
        finally
        {
            isLoading = false;
        }
    }

    private async Task RefreshTicketsAsync()
    {
        var loadedTickets =
            await TicketService.GetAllAsync();

        tickets =
            new List<Ticket>(loadedTickets);
    }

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
            var ticket =
                await TicketService.CreateAsync(
                    newTicket.Title,
                    newTicket.Description,
                    newTicket.Priority!.Value);

            await RefreshTicketsAsync();

            searchText = "";
            newTicket =
                new NewTicketFormModel();

            notificationMessage =
                $"Le ticket « {ticket.Title} » " +
                "a été ajouté.";
        }
        catch (ArgumentException exception)
        {
            Logger.LogWarning(
                exception,
                "Création refusée en raison " +
                "de données invalides.");

            notificationMessage =
                "Le ticket n’a pas été créé, " +
                "car certaines données sont invalides.";
        }
        catch (Exception exception)
        {
            Logger.LogError(
                exception,
                "Erreur pendant la création d’un ticket.");

            notificationMessage =
                "Impossible de créer le ticket. " +
                "Réessayez dans quelques instants.";
        }
        finally
        {
            isBusy = false;
        }
    }

    private async Task CloseTicketAsync(
        Ticket ticket)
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
                await TicketService.CloseAsync(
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
                "Erreur pendant la fermeture " +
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

    private async Task ReopenTicketAsync(
        Ticket ticket)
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
                await TicketService.ReopenAsync(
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
                "Erreur pendant la réouverture " +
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

    private async Task DeleteTicketAsync(
        Ticket ticket)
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
                await TicketService.DeleteAsync(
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
                "Erreur pendant la suppression " +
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

    private void HandleInvalidSubmit()
    {
        notificationMessage =
            "Le ticket n’a pas été créé. " +
            "Corrigez les champs signalés.";
    }

    private void ResetNewTicketForm()
    {
        if (isBusy)
        {
            return;
        }

        newTicket =
            new NewTicketFormModel();

        notificationMessage = "";
    }

    private List<Ticket> GetVisibleTickets(
        IReadOnlyList<Ticket> allTickets)
    {
        if (string.IsNullOrWhiteSpace(searchText))
        {
            return new List<Ticket>(allTickets);
        }

        var visibleTickets = new List<Ticket>();
        var textToFind = searchText.Trim();

        foreach (var ticket in allTickets)
        {
            var titleMatches =
                ticket.Title.Contains(
                    textToFind,
                    StringComparison.OrdinalIgnoreCase);

            var descriptionMatches =
                ticket.Description.Contains(
                    textToFind,
                    StringComparison.OrdinalIgnoreCase);

            if (titleMatches || descriptionMatches)
            {
                visibleTickets.Add(ticket);
            }
        }

        return visibleTickets;
    }

    private static int CountClosedTickets(
        IReadOnlyList<Ticket> allTickets)
    {
        var count = 0;

        foreach (var ticket in allTickets)
        {
            if (ticket.IsClosed)
            {
                count++;
            }
        }

        return count;
    }
}
```

---

# 49. Tester le comportement

Lance :

```bash
dotnet watch
```

Ouvre `/tickets`.

Tu dois observer un délai lors du chargement.

Dans le terminal, tu dois voir un message indiquant le nombre de tickets lus.

Crée ensuite un ticket.

Pendant environ 600 millisecondes :

```text
le bouton est désactivé ;
le texte indique qu’un traitement est en cours ;
les autres actions sont désactivées.
```

Après la création :

```text
le formulaire est vidé ;
la liste est rechargée ;
le nouveau ticket apparaît ;
une notification est affichée ;
un log est écrit dans le terminal.
```

Ferme ensuite un ticket.

Le service attend, modifie sa collection, puis la page récupère un nouveau snapshot.

---

# 50. Simuler une erreur

Pour vérifier la gestion des erreurs, tu peux ajouter temporairement au début de `GetAllAsync` :

```csharp
throw new InvalidOperationException(
    "Erreur simulée.");
```

Actualise la page.

L’utilisateur doit voir :

```text
Impossible de charger les tickets.
Réessayez dans quelques instants.
```

Le terminal doit contenir l’exception complète.

Retire ensuite immédiatement cette instruction.

L’objectif de ce test est de vérifier que :

```text
l’utilisateur reçoit un message acceptable ;
le développeur reçoit les détails techniques ;
le circuit reste utilisable grâce au try-catch.
```

---

# 51. Ce que notre service ne fait toujours pas

Malgré les méthodes asynchrones, notre service utilise encore :

```text
une simple List<Ticket> ;
une latence simulée ;
aucune véritable base de données ;
aucune communication HTTP ;
aucune persistance après un nouveau circuit.
```

Il est important de ne pas confondre :

```text
méthode asynchrone
```

avec :

```text
véritable stockage distant
```

Nous avons préparé la forme du code.

Au prochain chapitre, nous remplacerons l’accès direct au service par une API HTTP.

La méthode :

```csharp
await TicketService.GetAllAsync();
```

deviendra conceptuellement :

```text
Composant
    ↓
Client HTTP
    ↓
API
    ↓
Service serveur
    ↓
Données
```

---

# 52. La nouvelle architecture

Notre trajet actuel est :

```text
Tickets.razor
      ↓ await
ITicketService
      ↓
InMemoryTicketService
      ↓ délai simulé
Liste en mémoire
```

L’interface représente désormais explicitement les moments d’attente :

```text
Avant l’opération
→ interface normale

Pendant l’opération
→ chargement ou boutons désactivés

Après un succès
→ données actualisées et notification

Après une erreur
→ message utilisateur et log technique
```

---

# 53. Ce qu’il faut retenir

Une opération asynchrone est représentée par une `Task`.

```csharp
Task
```

représente une opération sans résultat métier particulier.

```csharp
Task<T>
```

représente une opération qui produira un résultat de type `T`.

Le mot `async` permet à une méthode d’utiliser `await`.

Le mot `await` suspend la méthode jusqu’à la fin de la tâche sans bloquer inutilement le thread.

Une méthode asynchrone doit normalement se terminer par `Async`.

```csharp
GetAllAsync
CreateAsync
DeleteAsync
```

Les gestionnaires Blazor asynchrones doivent retourner `Task`, et non `async void`.

Nous évitons les attentes bloquantes :

```text
.Result
.Wait()
Thread.Sleep()
```

`OnInitializedAsync` permet de charger des données pendant l’initialisation du composant.

Une page asynchrone doit représenter au minimum :

```text
le chargement ;
la réussite ;
l’échec.
```

La variable `isBusy` permet d’éviter plusieurs opérations simultanées provoquées par des doubles clics.

`ILogger<T>` permet de créer des journaux associés à une catégorie.

Les messages structurés utilisent des emplacements nommés :

```csharp
logger.LogInformation(
    "Ticket {TicketId} créé.",
    ticket.Id);
```

Les détails techniques appartiennent aux logs.

Les messages simples et sûrs appartiennent à l’interface utilisateur.

Une exception non gérée peut interrompre un circuit Interactive Server. Les opérations extérieures susceptibles d’échouer doivent donc disposer d’une gestion d’erreur adaptée.

La phrase essentielle du chapitre est :

> **La programmation asynchrone permet à Blazor d’attendre une opération lente sans bloquer inutilement son exécution. Pendant cette attente, le composant doit rester dans un état cohérent, informer l’utilisateur et journaliser correctement les éventuelles erreurs.**
