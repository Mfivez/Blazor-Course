# Cours 11 — Services et injection de dépendances

Notre composant `Tickets.razor` possède actuellement la liste complète des tickets :

```csharp
private List<Ticket> tickets =
[
    // ...
];
```

Il crée les tickets, les ferme, les rouvre, les supprime et génère les identifiants.

La page possède donc deux responsabilités très différentes.

Elle gère l’interface :

```text
afficher le formulaire ;
afficher la recherche ;
afficher les cartes ;
afficher les notifications.
```

Mais elle gère aussi les données et les opérations métier :

```text
conserver les tickets ;
créer les identifiants ;
ajouter un ticket ;
fermer un ticket ;
supprimer un ticket.
```

Cette organisation commence à poser problème.

Une page Blazor devrait principalement s’occuper de l’interface. La gestion des tickets doit être confiée à un autre objet, spécialisé dans cette responsabilité.

Nous allons créer cet objet et l’appeler :

```text
TicketService
```

Puis nous demanderons à .NET de le fournir automatiquement à notre composant grâce à l’**injection de dépendances**.

---

# 1. Qu’est-ce qu’un service ?

Dans une application .NET, un service est généralement un objet qui fournit des fonctionnalités à d’autres objets.

Il ne faut pas nécessairement comprendre ici « service web » ou « programme distant ».

Notre `TicketService` sera une simple classe C# exécutée dans la même application que nos composants. La documentation ASP.NET Core définit elle aussi un service comme un objet fournissant une fonctionnalité à d’autres objets, sans que ce service soit obligatoirement un service web.

Notre service sera responsable de ces opérations :

```text
Donner la liste des tickets
Créer un ticket
Fermer un ticket
Rouvrir un ticket
Supprimer un ticket
```

La page utilisera le service sans avoir besoin de savoir exactement où les tickets sont enregistrés.

Pour le moment, ils resteront en mémoire.

Plus tard, nous pourrons remplacer cette implémentation par une version utilisant une base de données.

---

# 2. Pourquoi sortir la liste du composant ?

Actuellement, la liste appartient à l’instance de `Tickets.razor`.

```text
Composant Tickets
└── liste des tickets
```

Lorsque le composant est détruit, sa liste disparaît également.

Par exemple, si tu navigues vers la page d’accueil puis reviens vers `/tickets`, Blazor peut créer une nouvelle instance de la page. La liste est alors reconstruite avec ses valeurs initiales.

Nous allons déplacer cette liste dans un service :

```text
Service TicketService
└── liste des tickets

Composant Tickets
└── utilise TicketService
```

Le composant pourra être détruit puis recréé sans que le service soit nécessairement recréé au même moment.

La durée exacte pendant laquelle le service existe dépendra de sa **durée de vie**, que nous choisirons lors de son enregistrement.

---

# 3. Qu’est-ce qu’une dépendance ?

Un objet possède une dépendance lorsqu’il a besoin d’un autre objet pour accomplir son travail.

Notre page aura besoin du service pour obtenir les tickets.

Nous pouvons donc dire :

> `Tickets.razor` dépend de `TicketService`.

On peut représenter cette relation ainsi :

```text
Tickets.razor
      ↓ dépend de
TicketService
```

Autre exemple : un service d’envoi d’e-mails pourrait dépendre d’un système de journalisation.

```text
EmailService
      ↓ dépend de
ILogger
```

Une dépendance n’est donc pas nécessairement une mauvaise chose. Une application est naturellement composée d’objets qui collaborent.

La question importante est plutôt :

> Qui crée ces objets et comment sont-ils fournis à ceux qui en ont besoin ?

---

# 4. La création directe d’une dépendance

Nous pourrions écrire dans `Tickets.razor` :

```csharp
private InMemoryTicketService ticketService =
    new InMemoryTicketService();
```

Le composant créerait lui-même son service avec :

```csharp
new InMemoryTicketService()
```

Cette solution fonctionnerait techniquement, mais elle créerait plusieurs problèmes.

Le composant serait directement lié à la classe concrète :

```text
InMemoryTicketService
```

Il choisirait lui-même son implémentation.

Si nous voulions plus tard utiliser :

```text
DatabaseTicketService
```

il faudrait modifier le composant.

Le composant serait également responsable de la création du service et, dans certains cas, de sa destruction.

Enfin, chaque composant faisant :

```csharp
new InMemoryTicketService()
```

créerait sa propre instance et donc potentiellement sa propre liste.

Nous voulons plutôt que le composant exprime seulement son besoin :

> J’ai besoin d’un objet capable de gérer les tickets.

Puis l’application décidera quel objet concret lui fournir.

---

# 5. Le principe de l’injection de dépendances

![Injection de dépendances avec un contrat et un conteneur](ressources/injection-dependances-conteneur.png)

L’**injection de dépendances**, souvent abrégée DI pour *Dependency Injection*, consiste à fournir automatiquement à un objet les dépendances dont il a besoin.

Le composant ne construit plus lui-même le service.

```text
Sans injection :

Tickets.razor
      ↓ crée avec new
InMemoryTicketService


Avec injection :

Tickets.razor
      ↓ demande ITicketService
Conteneur de services
      ↓ fournit
InMemoryTicketService
```

ASP.NET Core possède un système d’injection de dépendances intégré. Les services sont enregistrés dans un emplacement central, puis ils peuvent être injectés dans les composants Razor et les autres objets de l’application.

---

# 6. Le conteneur de services

Dans `Program.cs`, nous avons déjà utilisé :

```csharp
builder.Services
```

Cette propriété représente la collection dans laquelle nous décrivons les services disponibles.

Nous allons lui dire :

```text
Quand un objet demande ITicketService,
fournis-lui une instance de InMemoryTicketService.
```

La collection `builder.Services` est une `IServiceCollection`. Elle contient les descriptions des services à construire. Lorsque l’application est construite, .NET utilise ces descriptions pour résoudre les dépendances.

On appelle souvent ce système :

```text
le conteneur DI ;
le conteneur de services ;
le fournisseur de services.
```

Nous pouvons l’imaginer comme un responsable logistique.

```text
Composant :
« J’ai besoin d’un ITicketService. »

Conteneur :
« Il est enregistré.
Je vais créer ou retrouver l’instance correspondante. »
```

---

# 7. Pourquoi utiliser une interface ?

Nous allons commencer par définir ce que le service doit savoir faire.

Dans le dossier racine de `MiniHelpDesk`, crée :

```text
Services
```

Puis crée :

```text
Services/ITicketService.cs
```

Ajoute :

```csharp
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Services;

public interface ITicketService
{
    IReadOnlyList<Ticket> GetAll();

    Ticket Create(
        string title,
        string description,
        TicketPriority priority);

    bool Close(int ticketId);

    bool Reopen(int ticketId);

    bool Delete(int ticketId);
}
```

Une **interface C#** décrit un contrat.

Elle déclare les opérations disponibles, mais elle ne contient pas encore leur fonctionnement concret.

```text
ITicketService annonce :

Je peux donner les tickets.
Je peux en créer.
Je peux les fermer.
Je peux les rouvrir.
Je peux les supprimer.
```

La lettre `I` au début du nom est une convention courante en C# :

```text
ITicketService
ILogger
IConfiguration
IEnumerable
```

Elle indique que le type est une interface.

---

# 8. Contrat et implémentation

L’interface représente le contrat :

```csharp
public interface ITicketService
{
    bool Close(int ticketId);
}
```

Une classe concrète devra ensuite expliquer comment fermer le ticket.

```csharp
public sealed class InMemoryTicketService
    : ITicketService
{
    public bool Close(int ticketId)
    {
        // Véritable fonctionnement.
    }
}
```

Nous séparons donc deux questions.

```text
ITicketService
→ Quelles opérations sont disponibles ?

InMemoryTicketService
→ Comment ces opérations fonctionnent-elles ?
```

Le composant dépendra seulement de l’interface :

```text
ITicketService
```

et non directement de :

```text
InMemoryTicketService
```

Plus tard, nous pourrons créer :

```text
DatabaseTicketService
```

qui respectera le même contrat.

Le composant n’aura pas besoin de changer si les méthodes disponibles restent identiques. Utiliser l’interface plutôt que la classe concrète facilite justement le remplacement de l’implémentation et les tests.

---

# 9. Comprendre `IReadOnlyList<Ticket>`

La première méthode retourne :

```csharp
IReadOnlyList<Ticket>
```

Le nom peut être lu ainsi :

```text
IReadOnlyList
→ interface représentant une liste en lecture seule

<Ticket>
→ cette liste contient des tickets
```

Le composant pourra donc lire :

```csharp
tickets.Count
tickets[0]
```

et parcourir la collection :

```csharp
foreach (var ticket in tickets)
```

Mais le type exposé ne propose pas directement :

```csharp
tickets.Add(...)
tickets.Remove(...)
```

Nous voulons en effet que les modifications passent par les méthodes du service :

```csharp
Create
Close
Reopen
Delete
```

Cela évite que la page modifie librement la collection interne.

Notre protection reste imparfaite, car les objets `Ticket` sont encore mutables. Nous améliorerons cette frontière plus tard avec des DTO ou des objets plus strictement encapsulés.

---

# 10. Pourquoi les méthodes utilisent-elles l’identifiant ?

La méthode de fermeture reçoit :

```csharp
bool Close(int ticketId);
```

Elle ne reçoit pas directement :

```csharp
Ticket ticket
```

Le service possède la collection.

Nous lui transmettons donc l’identité du ticket concerné :

```text
Ferme le ticket numéro 3.
```

Le service recherche lui-même l’objet correspondant.

Cette organisation deviendra naturelle avec une base de données, car les opérations sont souvent réalisées à partir d’un identifiant.

La valeur de retour est un booléen :

```text
true
→ le ticket a été trouvé et modifié

false
→ aucun ticket correspondant n’a été trouvé
```

---

# 11. Créer l’implémentation en mémoire

Dans le dossier `Services`, crée :

```text
InMemoryTicketService.cs
```

Ajoute :

```csharp
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Services;

public sealed class InMemoryTicketService
    : ITicketService
{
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

    public IReadOnlyList<Ticket> GetAll()
    {
        return tickets;
    }

    public Ticket Create(
        string title,
        string description,
        TicketPriority priority)
    {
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

        return ticket;
    }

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

    public bool Reopen(int ticketId)
    {
        var ticket = FindById(ticketId);

        if (ticket is null)
        {
            return false;
        }

        ticket.IsClosed = false;
        return true;
    }

    public bool Delete(int ticketId)
    {
        var ticket = FindById(ticketId);

        if (ticket is null)
        {
            return false;
        }

        tickets.Remove(ticket);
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

    private static void ValidateCreation(
        string title,
        string description,
        TicketPriority priority)
    {
        if (title.Length is < 5 or > 100)
        {
            throw new ArgumentException(
                "Le titre doit contenir entre 5 et 100 caractères.",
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

# 12. Comprendre la déclaration de la classe

La classe commence ainsi :

```csharp
public sealed class InMemoryTicketService
    : ITicketService
```

La partie :

```csharp
: ITicketService
```

signifie :

> Cette classe implémente le contrat `ITicketService`.

Le compilateur vérifie donc qu’elle possède toutes les méthodes annoncées par l’interface.

Si nous oublions :

```csharp
bool Delete(int ticketId)
```

le projet ne compile plus.

Le mot :

```csharp
sealed
```

indique que cette classe ne peut pas être utilisée comme classe de base pour créer une classe dérivée.

Ce n’est pas essentiel au fonctionnement du service, mais cela exprime que nous n’avons pas prévu de construire d’autres classes par héritage à partir de celle-ci.

---

# 13. La liste appartient maintenant au service

La liste est déclarée ici :

```csharp
private readonly List<Ticket> tickets = ...
```

Elle n’appartient plus à `Tickets.razor`.

Elle appartient à chaque instance de :

```text
InMemoryTicketService
```

Le mot :

```csharp
readonly
```

signifie que le champ `tickets` ne pourra pas être remplacé après la construction de l’objet.

Ceci serait refusé dans une autre méthode :

```csharp
tickets = new List<Ticket>();
```

Mais le contenu de la liste peut toujours changer :

```csharp
tickets.Add(ticket);
tickets.Remove(ticket);
```

Nous protégeons donc la référence vers la liste, pas son contenu.

---

# 14. La validation existe à deux niveaux

Le formulaire possède déjà :

```csharp
[Required]
[StringLength]
```

Pourquoi le service vérifie-t-il encore certaines règles ?

Parce que le service ne doit pas supposer qu’il sera toujours appelé depuis ce formulaire précis.

Plus tard, il pourra être utilisé par :

```text
une API ;
une autre page ;
un test ;
une tâche automatisée ;
une importation.
```

Le formulaire facilite la saisie et donne rapidement des messages à l’utilisateur.

Le service protège les conditions nécessaires à la création d’un ticket.

```text
Validation du formulaire
→ expérience utilisateur

Vérification du service
→ cohérence de l’opération
```

Pour le moment, le service lève une exception si le programme l’appelle avec des arguments incohérents.

Plus tard, nous pourrons utiliser un type de résultat explicite pour représenter les échecs attendus sans exception.

---

# 15. Enregistrer le service dans `Program.cs`

Le service existe maintenant, mais le conteneur de dépendances ne le connaît pas encore.

Ouvre :

```text
Program.cs
```

Ajoute en haut :

```csharp
using MiniHelpDesk.Services;
```

Puis ajoute l’enregistrement avant :

```csharp
var app = builder.Build();
```

Le début de `Program.cs` devient :

```csharp
using MiniHelpDesk.Components;
using MiniHelpDesk.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents();

builder.Services.AddScoped<
    ITicketService,
    InMemoryTicketService>();

var app = builder.Build();
```

La ligne importante est :

```csharp
builder.Services.AddScoped<
    ITicketService,
    InMemoryTicketService>();
```

On peut la lire ainsi :

> Lorsqu’un objet demande `ITicketService`, fournis-lui une instance de `InMemoryTicketService`, avec une durée de vie scoped.

L’enregistrement associe donc :

```text
Type demandé
ITicketService

Implémentation fournie
InMemoryTicketService

Durée de vie
Scoped
```

Les services ASP.NET Core sont normalement enregistrés dans `Program.cs` avant la construction de l’application. Le conteneur crée ensuite les dépendances demandées et gère également leur durée de vie.

---

# 16. Rendre le namespace disponible dans Razor

Ouvre :

```text
Components/_Imports.razor
```

Ajoute :

```razor
@using MiniHelpDesk.Services
```

Grâce à cette directive, les composants pourront utiliser directement :

```csharp
ITicketService
```

sans écrire :

```csharp
MiniHelpDesk.Services.ITicketService
```

---

# 17. Injecter le service dans `Tickets.razor`

Ouvre :

```text
Components/Pages/Tickets.razor
```

Ajoute en haut, après la directive `@page` :

```razor
@inject ITicketService TicketService
```

La directive `@inject` signifie :

> Demande au conteneur d’injection de dépendances un service de type `ITicketService`, puis rends-le accessible dans ce composant sous le nom `TicketService`.

Nous pouvons maintenant appeler :

```csharp
TicketService.GetAll()
TicketService.Create(...)
TicketService.Close(...)
```

Le composant ne crée jamais directement :

```csharp
new InMemoryTicketService()
```

Il demande seulement le contrat :

```text
ITicketService
```

ASP.NET Core résout la dépendance à partir de l’enregistrement effectué dans `Program.cs`. Les composants Razor peuvent demander un service avec la directive `@inject`.

---

# 18. Ce que `@inject` produit conceptuellement

Cette directive :

```razor
@inject ITicketService TicketService
```

peut être imaginée comme une propriété ajoutée à la classe du composant :

```csharp
[Inject]
public ITicketService TicketService
{
    get;
    set;
}
```

Blazor crée l’instance du composant.

Puis il demande au conteneur :

> Quelle instance dois-je placer dans cette propriété ?

Le conteneur regarde ses enregistrements :

```text
ITicketService
→ InMemoryTicketService
→ Scoped
```

Il fournit alors l’instance appropriée.

---

# 19. Lire les tickets depuis le service

Au début de `Tickets.razor`, nous avions :

```razor
@{
    var visibleTickets = GetVisibleTickets();
    var pageHeading = $"Tickets ({tickets.Count})";
}
```

Remplace ce bloc par :

```razor
@{
    var allTickets = TicketService.GetAll();
    var visibleTickets =
        GetVisibleTickets(allTickets);

    var pageHeading =
        $"Tickets ({allTickets.Count})";
}
```

La page obtient maintenant les données depuis le service :

```csharp
TicketService.GetAll()
```

Nous utilisons une variable locale :

```csharp
allTickets
```

qui représente la liste complète pendant ce rendu.

```text
TicketService
      ↓ GetAll()
allTickets
      ↓ filtrage
visibleTickets
      ↓ affichage
TicketCard
```

---

# 20. Retirer l’ancienne liste de la page

Dans le bloc `@code`, supprime complètement :

```csharp
private int nextTicketId = 3;
```

et :

```csharp
private List<Ticket> tickets =
[
    // ...
];
```

Ces données appartiennent désormais au service.

La page conserve seulement son état d’interface :

```csharp
private string notificationMessage = "";
private string searchText = "";

private NewTicketFormModel newTicket = new();
```

Cette distinction est importante.

```text
État métier placé dans le service :
tickets
nextTicketId

État visuel placé dans le composant :
texte de recherche
notification
formulaire en cours de saisie
```

Le formulaire en cours appartient encore à la page, car il représente ce que l’utilisateur est actuellement en train d’écrire.

---

# 21. Modifier la création

Remplace la méthode `AddTicket` par :

```csharp
private void AddTicket()
{
    var ticket = TicketService.Create(
        newTicket.Title,
        newTicket.Description,
        newTicket.Priority!.Value);

    searchText = "";
    newTicket = new NewTicketFormModel();

    notificationMessage =
        $"Le ticket « {ticket.Title} » a été ajouté.";
}
```

La page ne construit plus elle-même l’objet métier.

Elle transmet les valeurs au service :

```csharp
TicketService.Create(...)
```

Le service :

1. nettoie les valeurs ;
2. vérifie ses règles ;
3. crée l’identifiant ;
4. construit l’objet ;
5. ajoute l’objet à sa collection ;
6. renvoie le ticket créé.

La page s’occupe ensuite uniquement de l’interface :

```text
vider la recherche ;
réinitialiser le formulaire ;
afficher une notification.
```

---

# 22. Modifier la fermeture

Remplace :

```csharp
private void CloseTicket(Ticket ticket)
{
    ticket.IsClosed = true;

    notificationMessage =
        $"Le ticket « {ticket.Title} » a été fermé.";
}
```

par :

```csharp
private void CloseTicket(Ticket ticket)
{
    var wasClosed =
        TicketService.Close(ticket.Id);

    if (wasClosed)
    {
        notificationMessage =
            $"Le ticket « {ticket.Title} » a été fermé.";
    }
    else
    {
        notificationMessage =
            "Le ticket demandé est introuvable.";
    }
}
```

La page ne modifie plus directement :

```csharp
ticket.IsClosed
```

Elle demande au service :

```text
Ferme le ticket portant cet identifiant.
```

Le service renvoie `true` ou `false`.

La page transforme ensuite ce résultat en un message adapté à l’utilisateur.

---

# 23. Modifier la réouverture

```csharp
private void ReopenTicket(Ticket ticket)
{
    var wasReopened =
        TicketService.Reopen(ticket.Id);

    if (wasReopened)
    {
        notificationMessage =
            $"Le ticket « {ticket.Title} » a été rouvert.";
    }
    else
    {
        notificationMessage =
            "Le ticket demandé est introuvable.";
    }
}
```

La structure est identique :

```text
La page reçoit l’événement.
Elle demande l’opération au service.
Elle affiche le résultat.
```

---

# 24. Modifier la suppression

```csharp
private void DeleteTicket(Ticket ticket)
{
    var wasDeleted =
        TicketService.Delete(ticket.Id);

    if (wasDeleted)
    {
        notificationMessage =
            $"Le ticket « {ticket.Title} » a été supprimé.";
    }
    else
    {
        notificationMessage =
            "Le ticket demandé est introuvable.";
    }
}
```

La collection n’est plus directement accessible depuis la page avec :

```csharp
tickets.Remove(ticket);
```

La modification passe par :

```csharp
TicketService.Delete(ticket.Id);
```

---

# 25. Adapter le filtrage

La méthode de filtrage doit maintenant recevoir la collection à examiner.

Remplace-la par :

```csharp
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
        var titleMatches = ticket.Title.Contains(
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
```

La méthode ne va pas elle-même chercher le service.

Elle reçoit la liste à filtrer :

```csharp
IReadOnlyList<Ticket> allTickets
```

Cela la rend plus simple à comprendre et plus facile à tester.

---

# 26. Adapter le comptage

Remplace :

```csharp
private int CountClosedTickets()
```

par :

```csharp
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
```

Dans le markup, remplace :

```razor
@CountClosedTickets()
```

par :

```razor
@CountClosedTickets(allTickets)
```

et remplace les autres références à :

```razor
tickets.Count
```

par :

```razor
allTickets.Count
```

---

# 27. La nouvelle répartition des responsabilités

Avant :

```text
Tickets.razor
├── conserve la collection
├── génère les identifiants
├── crée les objets
├── ferme les tickets
├── supprime les tickets
├── gère la recherche
├── gère le formulaire
└── affiche l’interface
```

Après :

```text
InMemoryTicketService
├── conserve la collection
├── génère les identifiants
├── crée les tickets
├── ferme les tickets
├── rouvre les tickets
└── supprime les tickets

Tickets.razor
├── injecte ITicketService
├── demande les données
├── gère la recherche
├── gère le formulaire
├── transforme les résultats en notifications
└── affiche l’interface

TicketCard.razor
├── présente un ticket
└── signale les actions
```

Chaque partie possède maintenant une mission plus précise.

---

# 28. Le trajet complet d’une création

L’utilisateur remplit le formulaire.

Les valeurs sont conservées dans :

```csharp
newTicket
```

Il soumet le formulaire.

`EditForm` valide les données.

`OnValidSubmit` appelle :

```csharp
AddTicket()
```

La page appelle :

```csharp
TicketService.Create(...)
```

Le service construit l’objet et l’ajoute à sa liste.

Il renvoie le ticket créé.

La page réinitialise son formulaire et prépare une notification.

Blazor rend de nouveau le composant.

La page appelle :

```csharp
TicketService.GetAll()
```

La liste contient maintenant le nouvel objet.

Une nouvelle `TicketCard` est produite.

```text
Formulaire
    ↓
Tickets.razor
    ↓
ITicketService
    ↓
InMemoryTicketService
    ↓
Collection modifiée
    ↓
Nouveau rendu
    ↓
Nouvelle TicketCard
```

---

# 29. Nous avons injecté une interface, pas la classe

Le composant contient :

```razor
@inject ITicketService TicketService
```

Il ne contient pas :

```razor
@inject InMemoryTicketService TicketService
```

Cette distinction est essentielle.

Le composant connaît le contrat :

```text
ITicketService
```

mais ignore le détail de stockage.

Aujourd’hui, `Program.cs` contient :

```csharp
builder.Services.AddScoped<
    ITicketService,
    InMemoryTicketService>();
```

Plus tard, nous pourrons remplacer uniquement cet enregistrement :

```csharp
builder.Services.AddScoped<
    ITicketService,
    DatabaseTicketService>();
```

La page continuera à demander :

```csharp
ITicketService
```

Elle ne sera pas obligée de connaître la nouvelle classe.

---

# 30. L’inversion de contrôle

Sans injection, le composant contrôle la création de sa dépendance :

```csharp
new InMemoryTicketService();
```

Avec l’injection, il ne la contrôle plus.

Il annonce seulement son besoin :

```razor
@inject ITicketService TicketService
```

Le conteneur contrôle :

* la classe concrète utilisée ;
* le moment de sa création ;
* sa durée de vie ;
* sa destruction éventuelle.

On parle parfois d’**inversion de contrôle**.

Le contrôle de la création est déplacé du composant vers l’infrastructure.

```text
Avant :
le composant contrôle la création

Après :
le conteneur contrôle la création
```

---

# 31. La durée de vie d’un service

![Comparaison des durées de vie des services](ressources/durees-vie-services.png)

Lors de l’enregistrement, nous avons utilisé :

```csharp
AddScoped
```

ASP.NET Core propose principalement trois durées de vie :

```text
Transient
Scoped
Singleton
```

La durée de vie détermine quand une nouvelle instance du service est créée et quels consommateurs reçoivent la même instance. .NET fournit les méthodes `AddTransient`, `AddScoped` et `AddSingleton` pour enregistrer ces trois durées.

Pour comprendre leur différence, imaginons que chaque instance de notre service possède sa propre liste.

```text
Instance A
└── sa liste de tickets

Instance B
└── une autre liste de tickets
```

La durée de vie détermine qui reçoit l’instance A et quand l’instance B est créée.

---

# 32. La durée de vie Transient

Un service transient est enregistré ainsi :

```csharp
builder.Services.AddTransient<
    ITicketService,
    InMemoryTicketService>();
```

Le conteneur crée une nouvelle instance chaque fois que le service est résolu.

```text
Première demande
→ instance A

Deuxième demande
→ instance B

Troisième demande
→ instance C
```

Chaque instance de `InMemoryTicketService` posséderait sa propre liste.

La documentation .NET indique qu’un service transient reçoit une nouvelle instance chaque fois qu’un consommateur l’obtient depuis le conteneur.

Dans un composant donné, le service injecté reste le même pendant la durée de vie de cette instance du composant.

Mais si le composant est détruit puis recréé, il demande de nouveau le service et peut recevoir une nouvelle instance.

Avec notre service en mémoire, cela signifierait que les tickets se réinitialiseraient très facilement.

Transient convient surtout aux services :

```text
légers à créer ;
sans état à conserver ;
utilisés pour une opération courte.
```

Notre liste de tickets ne correspond pas bien à ce besoin.

---

# 33. La durée de vie Scoped

Nous avons choisi :

```csharp
builder.Services.AddScoped<
    ITicketService,
    InMemoryTicketService>();
```

Un service scoped possède une instance par **portée**.

Dans une application MVC ou Razor Pages traditionnelle, une portée correspond généralement à une requête HTTP.

Dans une application Blazor interactive côté serveur, une portée scoped correspond normalement à la durée du **circuit Blazor** de l’utilisateur.

---

# 34. Qu’est-ce qu’un circuit Blazor ?

En Interactive Server, Blazor maintient sur le serveur un contexte lié à l’utilisateur.

Ce contexte contient notamment :

```text
les instances des composants ;
leur dernier rendu ;
les valeurs de leurs champs ;
les services scoped de cet utilisateur.
```

Ce contexte est appelé un **circuit**.

```text
Navigateur d’Alice
       ↕ connexion interactive
Circuit d’Alice sur le serveur
├── composants d’Alice
├── état d’Alice
└── services scoped d’Alice
```

Un autre utilisateur possède normalement un autre circuit :

```text
Navigateur de Bob
       ↕
Circuit de Bob
├── composants de Bob
├── état de Bob
└── services scoped de Bob
```

Dans Blazor côté serveur, les valeurs des composants et les données contenues dans les services scoped font partie de l’état conservé dans le circuit.

---

# 35. Effet du Scoped dans notre application

Alice ouvre `MiniHelpDesk`.

Le conteneur crée :

```text
InMemoryTicketService A
```

Elle ajoute un ticket.

La liste de l’instance A contient maintenant trois tickets.

Alice navigue vers l’accueil puis revient vers `/tickets`.

La page `Tickets.razor` peut être recréée, mais elle se trouve toujours dans le même circuit.

Elle reçoit donc la même instance scoped :

```text
InMemoryTicketService A
```

Le troisième ticket est toujours présent.

```text
Première page Tickets
      ↓
Service A

Navigation vers Accueil

Nouvelle page Tickets
      ↓
Toujours Service A
```

C’est précisément le comportement que nous recherchons pour cette étape du cours.

---

# 36. Tester le comportement Scoped

Lance :

```bash
dotnet watch
```

Puis effectue cette expérience.

Ouvre `/tickets`.

Crée un ticket :

```text
Titre :
Clavier défectueux
```

Navigue ensuite vers la page d’accueil avec le menu.

Retourne vers la page des tickets.

Le ticket doit toujours être présent, car la nouvelle page reçoit normalement le même service scoped du circuit.

Actualise maintenant complètement le navigateur avec le bouton de rafraîchissement.

La liste revient normalement à son état initial.

Un rafraîchissement complet crée un nouveau circuit et donc une nouvelle instance scoped. La documentation Blazor indique notamment qu’un rechargement, un nouvel onglet ou une nouvelle fenêtre produit un nouveau contexte scoped côté serveur.

---

# 37. Scoped ne signifie pas persistant

Notre service conserve mieux les données que le composant, mais il ne remplace toujours pas une base de données.

Les tickets sont perdus lorsque :

```text
l’utilisateur actualise complètement la page ;
le circuit est abandonné ;
le serveur redémarre ;
l’application est arrêtée ;
une nouvelle instance du service est créée.
```

La persistance d’état n’est pas automatique. Les données importantes doivent être enregistrées explicitement dans un stockage durable, par exemple une base de données.

Notre service actuel est donc un outil pédagogique.

```text
Service scoped en mémoire
→ état temporaire d’un utilisateur

Base de données
→ état durable partagé et persistant
```

---

# 38. La durée de vie Singleton

Un singleton est enregistré ainsi :

```csharp
builder.Services.AddSingleton<
    ITicketService,
    InMemoryTicketService>();
```

Le conteneur crée une seule instance pour l’ensemble de l’application serveur.

```text
Application
└── une seule instance de TicketService
```

Tous les composants et tous les utilisateurs qui demandent le service reçoivent cette même instance.

```text
Alice ──┐
Bob ────┼──→ TicketService unique
Chloé ──┘
```

La documentation .NET indique que toutes les demandes d’un singleton reçoivent la même instance jusqu’à l’arrêt de l’application. Un singleton partagé doit également être conçu pour supporter des accès concurrents.

---

# 39. Que produirait Singleton pour nos tickets ?

Avec :

```csharp
AddSingleton<ITicketService, InMemoryTicketService>()
```

Alice créerait un ticket.

Bob verrait le même ticket, car tous les utilisateurs consulteraient la même liste en mémoire.

```text
Liste globale
├── tickets créés par Alice
├── tickets créés par Bob
└── tickets créés par Chloé
```

Cela pourrait sembler utile si nous voulons une liste commune.

Mais notre implémentation actuelle n’est pas prête pour cette situation.

Plusieurs utilisateurs pourraient modifier la même `List<Ticket>` presque simultanément.

Il faudrait gérer :

* la sécurité entre utilisateurs ;
* les accès concurrents ;
* la synchronisation ;
* les organisations différentes ;
* les autorisations ;
* la persistance ;
* la notification des autres composants.

Un service singleton contenant un état mutable partagé doit être conçu avec une grande attention à la sécurité des accès concurrents. La documentation exige notamment que les services singleton soient thread-safe.

Nous conservons donc `Scoped`.

---

# 40. Tableau comparatif

| Durée       | Création des instances                         | Effet avec notre service                         |
| ----------- | ---------------------------------------------- | ------------------------------------------------ |
| `Transient` | Nouvelle instance à chaque résolution          | La liste est souvent recréée                     |
| `Scoped`    | Une instance par circuit en Interactive Server | Liste propre à l’utilisateur pendant son circuit |
| `Singleton` | Une instance pour toute l’application          | Liste partagée entre tous les utilisateurs       |

Pour notre étape actuelle :

```text
Scoped
```

est le choix le plus pédagogique.

Il permet de conserver la liste pendant la navigation de l’utilisateur sans la partager globalement avec tous les autres utilisateurs.

---

# 41. Scoped dans Blazor WebAssembly

La signification de `Scoped` change lorsque le code fonctionne dans le navigateur.

Une application Blazor WebAssembly ne possède actuellement pas le même concept de portées DI multiples que le serveur.

Dans le navigateur, un service enregistré comme scoped se comporte donc comme un singleton pour l’instance de l’application cliente.

```text
Blazor Interactive Server :
Scoped = une instance par circuit

Blazor WebAssembly :
Scoped ≈ une instance pour l’application
dans cet onglet ou cette exécution cliente
```

Cette différence deviendra très importante lorsque nous ajouterons le projet `.Client` et comparerons les modes de rendu.

---

# 42. Peut-on injecter un service dans un autre service ?

Oui.

Imaginons que `InMemoryTicketService` ait besoin d’un journal.

Nous pourrions lui injecter :

```csharp
ILogger<InMemoryTicketService>
```

avec un constructeur :

```csharp
public sealed class InMemoryTicketService(
    ILogger<InMemoryTicketService> logger)
    : ITicketService
{
    // ...
}
```

Le conteneur constaterait que `InMemoryTicketService` dépend lui-même d’un logger.

Il résoudrait automatiquement l’ensemble :

```text
Tickets.razor
      ↓ demande ITicketService
InMemoryTicketService
      ↓ demande ILogger
Logger fourni par .NET
```

Le conteneur peut ainsi construire tout un **graphe de dépendances** : chaque dépendance peut elle-même posséder d’autres dépendances.

Nous ajouterons réellement la journalisation dans un prochain chapitre.

---

# 43. Une règle importante sur les durées de vie

Un objet possédant une longue durée de vie ne doit pas conserver directement un objet dont la durée de vie est plus courte.

Par exemple, un singleton ne devrait pas recevoir directement un service scoped dans son constructeur :

```text
Singleton
└── conserve Scoped
```

Le singleton survivrait au contexte dans lequel le scoped devait normalement exister.

Le système de développement ASP.NET Core détecte normalement plusieurs de ces erreurs de portée. La documentation .NET autorise en revanche un service scoped ou transient à utiliser un singleton, ainsi qu’un service scoped ou transient à utiliser un autre scoped.

Nous retiendrons pour commencer :

```text
Un singleton ne doit pas capturer
directement un service scoped.
```

---

# 44. Le conteneur gère également la destruction

Certains services utilisent des ressources devant être libérées :

```text
connexion ;
fichier ;
flux ;
ressource native.
```

Ces objets peuvent implémenter :

```csharp
IDisposable
```

ou :

```csharp
IAsyncDisposable
```

Lorsqu’un service est créé et géré par le conteneur, le conteneur se charge normalement de le détruire au moment approprié.

Le composant qui reçoit le service ne doit donc pas appeler lui-même :

```csharp
TicketService.Dispose();
```

Le consommateur ne possède pas le cycle de vie de la dépendance : le conteneur la crée et la détruit selon l’enregistrement.

---

# 45. L’injection ne rend pas automatiquement le service réactif

Notre page appelle le service pendant son rendu :

```csharp
TicketService.GetAll()
```

Lorsque la page elle-même appelle :

```csharp
TicketService.Delete(...)
```

l’action provient d’un événement Blazor. La page est donc rendue de nouveau et affiche la nouvelle liste.

Mais imaginons qu’un autre composant modifie le même service sans que `Tickets.razor` le sache.

Notre service ne possède actuellement aucun système de notification.

L’injection de dépendances permet de partager ou de fournir une instance. Elle ne dit pas automatiquement aux composants :

> La collection vient de changer, affiche-toi de nouveau.

Nous devrons ajouter un mécanisme comme :

```text
un événement C# ;
un service d’état observable ;
SignalR ;
une nouvelle requête ;
une notification explicite.
```

Nous rencontrerons ce besoin dans le chapitre consacré au temps réel.

---

# 46. Le code final de `ITicketService.cs`

```csharp
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Services;

public interface ITicketService
{
    IReadOnlyList<Ticket> GetAll();

    Ticket Create(
        string title,
        string description,
        TicketPriority priority);

    bool Close(int ticketId);

    bool Reopen(int ticketId);

    bool Delete(int ticketId);
}
```

---

# 47. Le code final de `Program.cs`

La partie importante devient :

```csharp
using MiniHelpDesk.Components;
using MiniHelpDesk.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents();

builder.Services.AddScoped<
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

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.Run();
```

L’ordre logique est :

```text
Créer le builder
      ↓
Enregistrer Blazor
      ↓
Enregistrer TicketService
      ↓
Construire l’application
      ↓
Configurer le pipeline
      ↓
Démarrer
```

---

# 48. Le code principal final de `Tickets.razor`

Le markup du formulaire et des cartes reste identique. Les parties liées aux données deviennent :

```razor
@page "/tickets"

@inject ITicketService TicketService

@{
    var allTickets = TicketService.GetAll();

    var visibleTickets =
        GetVisibleTickets(allTickets);

    var pageHeading =
        $"Tickets ({allTickets.Count})";
}
```

Dans l’affichage :

```razor
@if (allTickets.Count == 0)
{
    <p>Aucun ticket disponible.</p>
}
else if (visibleTickets.Count == 0)
{
    <p>
        Aucun ticket ne correspond
        à la recherche « @searchText ».
    </p>
}
else
{
    <p>
        Tickets fermés :
        @CountClosedTickets(allTickets)
        sur
        @allTickets.Count
    </p>

    <ul class="ticket-list">
        @foreach (var ticket in visibleTickets)
        {
            <li>
                <TicketCard
                    @key="ticket.Id"
                    Ticket="ticket"
                    OnClose="CloseTicket"
                    OnReopen="ReopenTicket"
                    OnDelete="DeleteTicket" />
            </li>
        }
    </ul>
}
```

Le bloc `@code` devient :

```razor
@code {
    private string notificationMessage = "";
    private string searchText = "";

    private NewTicketFormModel newTicket = new();

    private void AddTicket()
    {
        var ticket = TicketService.Create(
            newTicket.Title,
            newTicket.Description,
            newTicket.Priority!.Value);

        searchText = "";
        newTicket = new NewTicketFormModel();

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été ajouté.";
    }

    private void HandleInvalidSubmit()
    {
        notificationMessage =
            "Le ticket n’a pas été créé. " +
            "Corrigez les champs signalés.";
    }

    private void ResetNewTicketForm()
    {
        newTicket = new NewTicketFormModel();
        notificationMessage = "";
    }

    private void CloseTicket(Ticket ticket)
    {
        var wasClosed =
            TicketService.Close(ticket.Id);

        notificationMessage = wasClosed
            ? $"Le ticket « {ticket.Title} » a été fermé."
            : "Le ticket demandé est introuvable.";
    }

    private void ReopenTicket(Ticket ticket)
    {
        var wasReopened =
            TicketService.Reopen(ticket.Id);

        notificationMessage = wasReopened
            ? $"Le ticket « {ticket.Title} » a été rouvert."
            : "Le ticket demandé est introuvable.";
    }

    private void DeleteTicket(Ticket ticket)
    {
        var wasDeleted =
            TicketService.Delete(ticket.Id);

        notificationMessage = wasDeleted
            ? $"Le ticket « {ticket.Title} » a été supprimé."
            : "Le ticket demandé est introuvable.";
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
            var titleMatches = ticket.Title.Contains(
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

# 49. La nouvelle architecture

![Architecture après extraction du service de tickets](ressources/architecture-service-tickets.png)

Notre application ressemble maintenant à ceci :

```text
MiniHelpDesk
│
├── Models
│   ├── Ticket.cs
│   ├── TicketPriority.cs
│   └── NewTicketFormModel.cs
│
├── Services
│   ├── ITicketService.cs
│   └── InMemoryTicketService.cs
│
├── Components
│   ├── Pages
│   │   └── Tickets.razor
│   │
│   └── Tickets
│       └── TicketCard.razor
│
└── Program.cs
```

Le trajet d’une action est maintenant plus structuré :

```text
TicketCard
    ↓ EventCallback
Tickets.razor
    ↓ ITicketService
InMemoryTicketService
    ↓
Collection de tickets
```

Et lors du rendu :

```text
InMemoryTicketService
    ↓ GetAll()
Tickets.razor
    ↓ paramètres
TicketCard
    ↓
HTML visible
```

---

# 50. Ce qu’il faut retenir

Un service est un objet spécialisé fournissant des fonctionnalités à d’autres objets.

Une dépendance est un objet dont un composant ou un service a besoin pour accomplir son travail.

L’injection de dépendances permet au conteneur .NET de créer et fournir ces objets.

Les services sont enregistrés dans :

```csharp
builder.Services
```

Une interface décrit un contrat :

```csharp
ITicketService
```

Une classe concrète implémente ce contrat :

```csharp
InMemoryTicketService
```

Le composant demande l’interface :

```razor
@inject ITicketService TicketService
```

Le conteneur fournit l’implémentation enregistrée :

```csharp
builder.Services.AddScoped<
    ITicketService,
    InMemoryTicketService>();
```

`Transient` crée régulièrement de nouvelles instances.

`Scoped` conserve une instance pendant une portée. En Interactive Server, cette portée correspond généralement au circuit de l’utilisateur.

`Singleton` fournit une même instance à toute l’application et donc potentiellement à tous les utilisateurs du serveur.

Notre service utilise `Scoped` afin de conserver temporairement les tickets pendant le circuit d’un utilisateur sans partager cette liste globale entre tous les utilisateurs.

Déplacer la liste dans un service ne rend pas les données persistantes. Un rafraîchissement complet, un nouveau circuit ou un redémarrage du serveur recrée encore la liste.

La phrase essentielle de ce chapitre est :

> **L’injection de dépendances permet à un composant de demander un contrat comme `ITicketService` sans créer lui-même sa dépendance. Le conteneur .NET choisit l’implémentation, construit l’objet et contrôle sa durée de vie.**
