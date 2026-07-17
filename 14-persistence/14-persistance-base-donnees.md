# Cours 14 — Enregistrer les tickets dans une vraie base de données

Notre application possède maintenant une architecture relativement complète :

```text
Interface Blazor
        ↓
TicketApiClient
        ↓ HTTP et JSON
API ASP.NET Core
        ↓
ITicketService
        ↓
InMemoryTicketService
        ↓
List<Ticket>
```

Le problème se trouve tout en bas.

Les tickets sont toujours conservés dans une simple liste placée dans la mémoire du serveur :

```csharp
private readonly List<Ticket> tickets = [];
```

Cette liste disparaît lorsque l’application s’arrête.

Si nous créons un ticket, puis que nous arrêtons le serveur avec :

```text
Ctrl + C
```

et que nous redémarrons ensuite :

```bash
dotnet run
```

le ticket a disparu.

Il n’a jamais été enregistré durablement.

Nous allons remplacer cette liste par une véritable base de données SQLite en utilisant Entity Framework Core.

---

# 1. Qu’est-ce que la persistance ?

La **persistance** désigne la capacité à conserver des informations au-delà de l’exécution actuelle du programme.

Une variable ordinaire reste en mémoire :

```csharp
private List<Ticket> tickets = [];
```

Elle existe tant que l’application fonctionne.

```text
Démarrage du serveur
        ↓
Création de la liste
        ↓
Utilisation de l’application
        ↓
Arrêt du serveur
        ↓
Liste perdue
```

Une base de données conserve les informations sur un support durable, généralement un disque.

```text
Démarrage du serveur
        ↓
Lecture de la base
        ↓
Ajout ou modification des tickets
        ↓
Écriture dans la base
        ↓
Arrêt du serveur
        ↓
Données toujours présentes
```

Au redémarrage, l’application peut relire les tickets enregistrés.

---

# 2. Qu’est-ce qu’une base de données relationnelle ?

Une base de données relationnelle organise les informations en **tables**.

Nous aurons une table appelée :

```text
Tickets
```

Elle pourra être imaginée comme un tableau :

| Id | Title               | Description                             | Priority | IsClosed |
| -: | ------------------- | --------------------------------------- | -------- | -------- |
|  1 | Imprimante bloquée  | L’imprimante ne répond plus             | Normal   | false    |
|  2 | Mot de passe oublié | L’utilisateur ne peut plus se connecter | High     | true     |

Chaque ligne représente un ticket.

Chaque colonne représente une propriété.

```text
Classe C# Ticket         Table Tickets

Id                  →    colonne Id
Title               →    colonne Title
Description         →    colonne Description
Priority            →    colonne Priority
IsClosed            →    colonne IsClosed
```

Une base de données relationnelle permet ensuite d’effectuer des opérations comme :

```text
insérer une ligne ;
rechercher des lignes ;
modifier une ligne ;
supprimer une ligne ;
trier les résultats ;
relier plusieurs tables.
```

---

# 3. Qu’est-ce que SQLite ?

SQLite est un système de base de données relationnelle stockant généralement toute une base dans un fichier local.

Notre base prendra la forme d’un fichier comme :

```text
minihelpdesk.db
```

Nous choisissons SQLite parce qu’il ne demande pas d’installer et d’administrer un serveur de base de données séparé.

```text
MiniHelpDesk
├── application .NET
└── minihelpdesk.db
```

Il s’agit malgré tout d’une véritable base relationnelle. Elle utilise SQL et conserve réellement les données sur le disque.

SQLite est particulièrement pratique pour :

```text
l’apprentissage ;
le développement local ;
les démonstrations ;
les petites applications ;
certains logiciels installés localement.
```

Une application d’entreprise plus importante peut ensuite utiliser SQL Server, PostgreSQL ou un autre fournisseur. EF Core prend en charge plusieurs systèmes de base de données par l’intermédiaire de fournisseurs spécifiques.

---

# 4. Qu’est-ce qu’Entity Framework Core ?

![Persistance avec Entity Framework Core et SQLite](ressources/persistance-ef-core-sqlite.png)

Entity Framework Core, souvent abrégé :

```text
EF Core
```

est une bibliothèque .NET facilitant les échanges entre des objets C# et une base de données relationnelle.

Sans EF Core, nous pourrions devoir écrire directement du SQL :

```sql
SELECT
    Id,
    Title,
    Description,
    Priority,
    IsClosed
FROM Tickets
ORDER BY Id;
```

Avec EF Core, nous pouvons écrire du C# :

```csharp
var tickets = await database.Tickets
    .OrderBy(ticket => ticket.Id)
    .ToListAsync();
```

EF Core transforme cette requête C# en une requête adaptée à la base.

```text
Code C#
    ↓
Entity Framework Core
    ↓
Requête SQL
    ↓
SQLite
    ↓
Résultats
    ↓
Objets Ticket
```

EF Core est souvent qualifié d’**ORM**.

ORM signifie :

```text
Object-Relational Mapper
```

c’est-à-dire :

> outil de correspondance entre objets et données relationnelles.

EF Core fournit notamment la traduction de requêtes, le suivi des modifications, les mises à jour et les migrations de schéma.

---

# 5. EF Core ne supprime pas le besoin de comprendre les bases de données

EF Core nous évite d’écrire manuellement beaucoup de SQL, mais il ne transforme pas la base en détail invisible.

Nous devons toujours comprendre :

```text
ce qu’est une table ;
ce qu’est une clé primaire ;
quand une requête est exécutée ;
quelles données sont chargées ;
quand les modifications sont enregistrées ;
comment plusieurs utilisateurs modifient les mêmes données.
```

Une mauvaise requête C# peut produire une mauvaise requête SQL.

Une bonne utilisation d’EF Core demande donc de comprendre progressivement les deux mondes :

```text
objets C#
et
base de données relationnelle
```

---

# 6. Installer le fournisseur SQLite

Arrête l’application si elle fonctionne encore.

Depuis la racine du projet `MiniHelpDesk`, exécute :

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

Ce package fournit notamment la méthode :

```csharp
UseSqlite(...)
```

et la traduction entre EF Core et SQLite.

Chaque système de base de données utilise un fournisseur EF Core spécifique. Pour SQLite, le fournisseur officiel est `Microsoft.EntityFrameworkCore.Sqlite`.

Ajoute également le package de conception :

```bash
dotnet add package Microsoft.EntityFrameworkCore.Design
```

Ce second package sera utilisé par les outils qui créent les migrations. Les outils EF Core demandent que `Microsoft.EntityFrameworkCore.Design` soit référencé par le projet concerné.

---

# 7. Installer l’outil `dotnet ef`

EF Core fournit un outil en ligne de commande appelé :

```text
dotnet ef
```

Vérifie d’abord s’il est déjà installé :

```bash
dotnet ef
```

Si la commande n’existe pas, installe l’outil global :

```bash
dotnet tool install --global dotnet-ef
```

S’il existe mais qu’il est ancien, tu peux le mettre à jour :

```bash
dotnet tool update --global dotnet-ef
```

Puis vérifie de nouveau :

```bash
dotnet ef
```

Les commandes `dotnet ef` servent notamment à créer des migrations et à les appliquer à une base de données. Microsoft permet d’installer cet outil globalement ou localement au projet.

Idéalement, la version majeure de l’outil doit correspondre à celle d’EF Core utilisée par le projet.

Dans notre cours :

```text
.NET 10
EF Core 10
dotnet-ef 10
```

EF Core 10 nécessite .NET 10 pour sa compilation et son exécution.

---

# 8. Créer le dossier des données

À la racine du projet, crée :

```text
Data
```

La structure devient :

```text
MiniHelpDesk
├── Api
├── Clients
├── Components
├── Contracts
├── Data
├── Models
├── Services
└── Program.cs
```

Le dossier `Data` contiendra les éléments directement liés à la base de données :

```text
HelpDeskDbContext
configuration du modèle EF Core
amorçage des données
migrations
```

---

# 9. Qu’est-ce qu’un `DbContext` ?

Le cœur d’EF Core est une classe appelée :

```text
DbContext
```

Un `DbContext` représente une session de travail avec la base de données.

Il permet de :

```text
effectuer des requêtes ;
charger des entités ;
suivre leurs modifications ;
ajouter ou supprimer des entités ;
enregistrer les changements.
```

Le cycle normal d’un contexte ressemble à ceci :

```text
Créer le DbContext
        ↓
Lire ou ajouter des entités
        ↓
Modifier les objets
        ↓
Appeler SaveChangesAsync
        ↓
Écrire dans la base
        ↓
Détruire le DbContext
```

EF Core décrit le `DbContext` comme une unité de travail de courte durée. Il n’est pas thread-safe et ses opérations asynchrones doivent être attendues avant de réutiliser la même instance.

---

# 10. Créer `HelpDeskDbContext`

Dans `Data`, crée :

```text
HelpDeskDbContext.cs
```

Ajoute :

```csharp
using Microsoft.EntityFrameworkCore;
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Data;

public sealed class HelpDeskDbContext
    : DbContext
{
    public HelpDeskDbContext(
        DbContextOptions<HelpDeskDbContext> options)
        : base(options)
    {
    }

    public DbSet<Ticket> Tickets
        => Set<Ticket>();

    protected override void OnModelCreating(
        ModelBuilder modelBuilder)
    {
        var ticket =
            modelBuilder.Entity<Ticket>();

        ticket.ToTable("Tickets");

        ticket.HasKey(item => item.Id);

        ticket.Property(item => item.Title)
            .IsRequired()
            .HasMaxLength(100);

        ticket.Property(item => item.Description)
            .IsRequired()
            .HasMaxLength(500);

        ticket.Property(item => item.Priority)
            .HasConversion<string>()
            .IsRequired()
            .HasMaxLength(20);
    }
}
```

---

# 11. Le constructeur du contexte

Le constructeur reçoit :

```csharp
DbContextOptions<HelpDeskDbContext> options
```

Ces options contiendront notamment :

```text
le fournisseur SQLite ;
la chaîne de connexion ;
la configuration de journalisation ;
les options spécifiques à EF Core.
```

Nous les transmettons à la classe de base :

```csharp
: base(options)
```

C’est le mécanisme utilisé par `AddDbContext` pour fournir au contexte sa configuration. La documentation EF Core recommande un constructeur public recevant `DbContextOptions<TContext>` lorsque le contexte est configuré avec l’injection de dépendances.

---

# 12. Qu’est-ce qu’un `DbSet` ?

Cette propriété :

```csharp
public DbSet<Ticket> Tickets
    => Set<Ticket>();
```

représente l’ensemble des tickets connus par EF Core.

Elle joue conceptuellement le rôle de porte d’entrée vers la table :

```text
Tickets
```

Nous pourrons écrire :

```csharp
await database.Tickets.ToListAsync();
```

pour lire les tickets.

```csharp
database.Tickets.Add(ticket);
```

pour préparer une insertion.

```csharp
database.Tickets.Remove(ticket);
```

pour préparer une suppression.

Le `DbSet<Ticket>` représente donc les opérations liées aux entités `Ticket`.

---

# 13. Qu’est-ce qu’une entité ?

Une **entité** est un objet que nous voulons enregistrer dans la base.

Dans notre application :

```csharp
public class Ticket
```

est une entité EF Core.

Chaque objet `Ticket` correspondra généralement à une ligne de la table `Tickets`.

```text
Objet C#                        Ligne SQL

new Ticket                     Tickets
{                              ├── Id = 3
    Id = 3,                    ├── Title = "Écran noir"
    Title = "Écran noir",      ├── Description = "..."
    IsClosed = false           └── IsClosed = 0
}
```

---

# 14. La clé primaire

Cette configuration :

```csharp
ticket.HasKey(item => item.Id);
```

indique que la propriété :

```csharp
Id
```

est la **clé primaire**.

Une clé primaire identifie de manière unique chaque ligne de la table.

```text
Ticket 1 → Id 1
Ticket 2 → Id 2
Ticket 3 → Id 3
```

Deux tickets ne doivent pas posséder le même identifiant.

SQLite et EF Core pourront générer automatiquement la valeur numérique de `Id` lors de l’insertion.

Nous n’aurons donc plus besoin de notre variable :

```csharp
nextTicketId
```

---

# 15. La configuration des propriétés

Cette configuration :

```csharp
ticket.Property(item => item.Title)
    .IsRequired()
    .HasMaxLength(100);
```

indique que le titre :

```text
est obligatoire ;
possède une longueur maximale prévue de 100 caractères.
```

Même chose pour la description :

```csharp
ticket.Property(item => item.Description)
    .IsRequired()
    .HasMaxLength(500);
```

La validation de l’API reste nécessaire.

La configuration EF Core décrit le modèle de stockage, mais elle ne remplace pas les messages de validation compréhensibles destinés au client. De plus, tous les fournisseurs de bases de données n’appliquent pas les contraintes de longueur exactement de la même manière.

---

# 16. Enregistrer l’énumération sous forme de texte

Cette configuration :

```csharp
ticket.Property(item => item.Priority)
    .HasConversion<string>();
```

demande d’enregistrer l’énumération sous forme de texte.

Sans conversion, les valeurs pourraient être enregistrées comme des nombres :

```text
Low    → 0
Normal → 1
High   → 2
```

Avec la conversion :

```text
Low    → "Low"
Normal → "Normal"
High   → "High"
```

La base devient plus facile à lire manuellement.

Il faut cependant savoir que renommer plus tard une valeur de l’énumération nécessitera aussi de prendre en compte les anciennes valeurs déjà enregistrées.

---

# 17. Ajouter la chaîne de connexion

Ouvre :

```text
appsettings.json
```

Ajoute une section `ConnectionStrings` :

```json
{
  "ConnectionStrings": {
    "HelpDeskDatabase": "Data Source=minihelpdesk.db"
  },

  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },

  "AllowedHosts": "*"
}
```

La chaîne :

```text
Data Source=minihelpdesk.db
```

indique que SQLite doit utiliser un fichier appelé :

```text
minihelpdesk.db
```

Pour un environnement local, une chaîne SQLite basée sur un simple nom de fichier ne contient généralement pas de secret. Une base distante utilisant un nom d’utilisateur et un mot de passe devra en revanche employer un stockage sécurisé de configuration.

---

# 18. Créer les données initiales

Nous voulons retrouver les deux tickets d’exemple lors de la première création de la base.

Dans `Data`, crée :

```text
HelpDeskDatabaseSeeder.cs
```

Ajoute :

```csharp
using Microsoft.EntityFrameworkCore;
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Data;

public static class HelpDeskDatabaseSeeder
{
    public static void Seed(
        DbContext context)
    {
        var tickets =
            context.Set<Ticket>();

        if (tickets.Any())
        {
            return;
        }

        tickets.AddRange(
            CreateInitialTickets());

        context.SaveChanges();
    }

    public static async Task SeedAsync(
        DbContext context,
        CancellationToken cancellationToken)
    {
        var tickets =
            context.Set<Ticket>();

        if (await tickets.AnyAsync(
            cancellationToken))
        {
            return;
        }

        await tickets.AddRangeAsync(
            CreateInitialTickets(),
            cancellationToken);

        await context.SaveChangesAsync(
            cancellationToken);
    }

    private static Ticket[] CreateInitialTickets()
    {
        return
        [
            new Ticket
            {
                Title = "Imprimante bloquée",
                Description =
                    "L’imprimante du deuxième étage " +
                    "ne répond plus.",
                Priority =
                    TicketPriority.Normal,
                IsClosed = false
            },
            new Ticket
            {
                Title = "Mot de passe oublié",
                Description =
                    "L’utilisateur ne peut plus " +
                    "ouvrir sa session.",
                Priority =
                    TicketPriority.High,
                IsClosed = true
            }
        ];
    }
}
```

Le processus consistant à placer des données initiales dans une base s’appelle :

```text
l’amorçage
```

ou :

```text
data seeding
```

EF Core recommande actuellement `UseSeeding` et `UseAsyncSeeding` pour centraliser l’amorçage et bénéficier du verrouillage utilisé pendant les migrations. Les outils EF Core s’appuient encore sur la version synchrone, raison pour laquelle les deux versions doivent être fournies avec une logique équivalente.

---

# 19. Configurer EF Core dans `Program.cs`

Ouvre `Program.cs`.

Ajoute :

```csharp
using Microsoft.EntityFrameworkCore;
using MiniHelpDesk.Data;
```

Récupère ensuite la chaîne de connexion :

```csharp
var connectionString =
    builder.Configuration.GetConnectionString(
        "HelpDeskDatabase")
    ?? throw new InvalidOperationException(
        "La chaîne de connexion " +
        "'HelpDeskDatabase' est absente.");
```

Enregistre le contexte :

```csharp
builder.Services.AddDbContext<
    HelpDeskDbContext>(
    options =>
    {
        options
            .UseSqlite(connectionString)
            .UseSeeding(
                (context, _) =>
                {
                    HelpDeskDatabaseSeeder.Seed(
                        context);
                })
            .UseAsyncSeeding(
                (
                    context,
                    _,
                    cancellationToken) =>
                {
                    return HelpDeskDatabaseSeeder
                        .SeedAsync(
                            context,
                            cancellationToken);
                });
    });
```

`AddDbContext` enregistre par défaut le contexte avec une durée de vie scoped. Dans une application web traitant des requêtes HTTP, cela correspond naturellement à un contexte par requête et donc à une unité de travail courte.

---

# 20. Remplacer le service singleton

Supprime l’enregistrement actuel :

```csharp
builder.Services.AddSingleton<
    ITicketService,
    InMemoryTicketService>();
```

Remplace-le par :

```csharp
builder.Services.AddScoped<
    ITicketService,
    DatabaseTicketService>();
```

Nous revenons donc à une durée de vie scoped.

Pourquoi ce changement est-il maintenant correct ?

Parce que les données ne sont plus conservées dans l’instance du service.

```text
Avant :

Singleton InMemoryTicketService
└── List<Ticket> partagée


Maintenant :

Service scoped
└── DbContext scoped
    └── données stockées dans SQLite
```

Chaque requête HTTP peut utiliser un nouveau service et un nouveau contexte.

Tous accèdent néanmoins au même fichier de base de données.

---

# 21. Pourquoi ne pas injecter le `DbContext` dans le composant Blazor ?

Notre `DbContext` sera utilisé uniquement derrière l’API.

```text
Composant Blazor
    ↓ HTTP
API
    ↓ service scoped
DbContext scoped
    ↓
SQLite
```

C’est important.

Un service scoped injecté directement dans un composant Interactive Server peut vivre aussi longtemps que le circuit de l’utilisateur. Cette durée est souvent trop longue pour un `DbContext`, qui n’est pas thread-safe et est normalement conçu comme une unité de travail courte. Microsoft recommande notamment un contexte par opération ou une factory lorsque des composants Blazor serveur accèdent directement à EF Core.

Notre architecture évite ce problème :

```text
Circuit Blazor long
        ↓ HTTP
Requête API courte
        ↓
DbContext court
```

Le composant ne connaît même pas Entity Framework Core.

---

# 22. Créer `DatabaseTicketService`

Dans `Services`, crée :

```text
DatabaseTicketService.cs
```

Ajoute :

```csharp
using Microsoft.EntityFrameworkCore;
using MiniHelpDesk.Data;
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Services;

public sealed class DatabaseTicketService
    : ITicketService
{
    private readonly HelpDeskDbContext database;

    private readonly ILogger<
        DatabaseTicketService> logger;

    public DatabaseTicketService(
        HelpDeskDbContext database,
        ILogger<DatabaseTicketService> logger)
    {
        this.database = database;
        this.logger = logger;
    }

    public async Task<IReadOnlyList<Ticket>>
        GetAllAsync(
            CancellationToken cancellationToken =
                default)
    {
        var tickets =
            await database.Tickets
                .AsNoTracking()
                .OrderBy(ticket => ticket.Id)
                .ToListAsync(cancellationToken);

        logger.LogInformation(
            "Lecture de {TicketCount} tickets " +
            "depuis la base.",
            tickets.Count);

        return tickets;
    }

    public async Task<Ticket> CreateAsync(
        string title,
        string description,
        TicketPriority priority,
        CancellationToken cancellationToken =
            default)
    {
        var normalizedTitle = title.Trim();

        var normalizedDescription =
            description.Trim();

        ValidateCreation(
            normalizedTitle,
            normalizedDescription,
            priority);

        var ticket = new Ticket
        {
            Title = normalizedTitle,
            Description = normalizedDescription,
            Priority = priority,
            IsClosed = false
        };

        database.Tickets.Add(ticket);

        await database.SaveChangesAsync(
            cancellationToken);

        logger.LogInformation(
            "Ticket {TicketId} enregistré " +
            "dans la base.",
            ticket.Id);

        return ticket;
    }

    public async Task<bool> CloseAsync(
        int ticketId,
        CancellationToken cancellationToken =
            default)
    {
        var ticket =
            await database.Tickets
                .SingleOrDefaultAsync(
                    item => item.Id == ticketId,
                    cancellationToken);

        if (ticket is null)
        {
            logger.LogWarning(
                "Fermeture impossible : " +
                "ticket {TicketId} introuvable.",
                ticketId);

            return false;
        }

        ticket.IsClosed = true;

        await database.SaveChangesAsync(
            cancellationToken);

        logger.LogInformation(
            "Ticket {TicketId} fermé.",
            ticketId);

        return true;
    }

    public async Task<bool> ReopenAsync(
        int ticketId,
        CancellationToken cancellationToken =
            default)
    {
        var ticket =
            await database.Tickets
                .SingleOrDefaultAsync(
                    item => item.Id == ticketId,
                    cancellationToken);

        if (ticket is null)
        {
            logger.LogWarning(
                "Réouverture impossible : " +
                "ticket {TicketId} introuvable.",
                ticketId);

            return false;
        }

        ticket.IsClosed = false;

        await database.SaveChangesAsync(
            cancellationToken);

        logger.LogInformation(
            "Ticket {TicketId} rouvert.",
            ticketId);

        return true;
    }

    public async Task<bool> DeleteAsync(
        int ticketId,
        CancellationToken cancellationToken =
            default)
    {
        var ticket =
            await database.Tickets
                .SingleOrDefaultAsync(
                    item => item.Id == ticketId,
                    cancellationToken);

        if (ticket is null)
        {
            logger.LogWarning(
                "Suppression impossible : " +
                "ticket {TicketId} introuvable.",
                ticketId);

            return false;
        }

        database.Tickets.Remove(ticket);

        await database.SaveChangesAsync(
            cancellationToken);

        logger.LogInformation(
            "Ticket {TicketId} supprimé.",
            ticketId);

        return true;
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

# 23. Lire les tickets avec LINQ

Cette requête :

```csharp
await database.Tickets
    .AsNoTracking()
    .OrderBy(ticket => ticket.Id)
    .ToListAsync(cancellationToken);
```

utilise LINQ.

LINQ signifie :

```text
Language Integrated Query
```

Il permet d’écrire des requêtes avec la syntaxe C#.

Décomposons-la.

```csharp
database.Tickets
```

représente les tickets de la base.

```csharp
.OrderBy(ticket => ticket.Id)
```

demande de les trier selon leur identifiant.

```csharp
.ToListAsync(cancellationToken)
```

exécute réellement la requête et place les résultats dans une liste.

Avant l’appel à `ToListAsync`, EF Core construit progressivement une description de la requête.

```text
database.Tickets
        ↓
ajouter le tri
        ↓
exécuter avec ToListAsync
        ↓
SQL envoyé à SQLite
```

---

# 24. Pourquoi utiliser `AsNoTracking` ?

![Suivi et lecture seule des entités EF Core](ressources/suivi-entites-ef-core.png)

Par défaut, EF Core peut suivre les entités chargées.

Le suivi permet de détecter ensuite des modifications :

```csharp
ticket.IsClosed = true;

await database.SaveChangesAsync();
```

Pour une lecture destinée uniquement à l’affichage, nous n’avons pas besoin de modifier les objets chargés.

Nous utilisons donc :

```csharp
.AsNoTracking()
```

Cela indique :

> Charge les tickets sans les conserver dans le système de suivi des modifications de ce contexte.

Cette intention rend la requête de lecture plus claire et peut réduire le travail effectué par EF Core.

Pour fermer un ticket, nous n’utilisons pas `AsNoTracking`, car nous voulons justement que le contexte suive l’objet et détecte le changement.

---

# 25. Le suivi des modifications

Prenons :

```csharp
var ticket =
    await database.Tickets
        .SingleOrDefaultAsync(
            item => item.Id == ticketId);
```

EF Core charge le ticket et commence à le suivre.

À ce moment :

```text
Valeur d’origine :
IsClosed = false
```

Nous modifions l’objet :

```csharp
ticket.IsClosed = true;
```

Le contexte connaît maintenant :

```text
Valeur d’origine :
false

Nouvelle valeur :
true
```

Lorsque nous appelons :

```csharp
await database.SaveChangesAsync();
```

EF Core détecte la modification et produit une commande SQL équivalente à :

```sql
UPDATE Tickets
SET IsClosed = 1
WHERE Id = 3;
```

Le modèle habituel est donc :

```text
Charger une entité suivie
        ↓
Modifier l’objet C#
        ↓
SaveChangesAsync
        ↓
UPDATE dans la base
```

Le suivi et `SaveChangesAsync` constituent le fonctionnement central d’une unité de travail EF Core.

---

# 26. Créer un ticket sans choisir son identifiant

Dans `CreateAsync`, nous construisons :

```csharp
var ticket = new Ticket
{
    Title = normalizedTitle,
    Description = normalizedDescription,
    Priority = priority,
    IsClosed = false
};
```

Nous ne donnons aucune valeur à :

```csharp
Id
```

Avant l’enregistrement, il vaut donc :

```text
0
```

Nous ajoutons l’objet :

```csharp
database.Tickets.Add(ticket);
```

Puis :

```csharp
await database.SaveChangesAsync();
```

SQLite génère un nouvel identifiant.

EF Core replace ensuite cet identifiant dans l’objet C#.

```text
Avant SaveChangesAsync :
ticket.Id = 0

Après SaveChangesAsync :
ticket.Id = 3
```

L’API peut alors renvoyer l’adresse :

```text
/api/tickets/3
```

---

# 27. Supprimer l’ancien service en mémoire

Le fichier :

```text
Services/InMemoryTicketService.cs
```

n’est plus utilisé.

Tu peux le supprimer pour éviter toute confusion.

Le contrat reste :

```text
ITicketService
```

mais son implémentation active est maintenant :

```text
DatabaseTicketService
```

Nous avons remplacé l’implémentation sans modifier :

```text
TicketApi ;
TicketApiClient ;
Tickets.razor ;
TicketCard.razor.
```

C’est exactement l’avantage recherché avec l’injection de dépendances.

```text
Avant :

ITicketService
    ↓
InMemoryTicketService


Après :

ITicketService
    ↓
DatabaseTicketService
```

Le reste de l’application continue de dépendre du même contrat.

---

# 28. Le `Program.cs` final

La partie principale devient :

```csharp
using Microsoft.EntityFrameworkCore;
using MiniHelpDesk.Api;
using MiniHelpDesk.Clients;
using MiniHelpDesk.Components;
using MiniHelpDesk.Data;
using MiniHelpDesk.Services;

var builder =
    WebApplication.CreateBuilder(args);

builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents();

builder.Services.AddValidation();

var connectionString =
    builder.Configuration.GetConnectionString(
        "HelpDeskDatabase")
    ?? throw new InvalidOperationException(
        "La chaîne de connexion " +
        "'HelpDeskDatabase' est absente.");

builder.Services.AddDbContext<
    HelpDeskDbContext>(
    options =>
    {
        options
            .UseSqlite(connectionString)
            .UseSeeding(
                (context, _) =>
                {
                    HelpDeskDatabaseSeeder.Seed(
                        context);
                })
            .UseAsyncSeeding(
                (
                    context,
                    _,
                    cancellationToken) =>
                {
                    return HelpDeskDatabaseSeeder
                        .SeedAsync(
                            context,
                            cancellationToken);
                });
    });

builder.Services.AddScoped<
    ITicketService,
    DatabaseTicketService>();

builder.Services.AddHttpClient<
    ITicketApiClient,
    TicketApiClient>();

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

---

# 29. Qu’est-ce qu’une migration ?

![Cycle des migrations Entity Framework Core](ressources/migrations-ef-core.png)

Notre code décrit maintenant un modèle de données.

Mais aucun fichier SQLite n’existe encore.

EF Core doit transformer ce modèle :

```text
Ticket
├── Id
├── Title
├── Description
├── Priority
└── IsClosed
```

en un schéma de base :

```text
Table Tickets
├── colonne Id
├── colonne Title
├── colonne Description
├── colonne Priority
└── colonne IsClosed
```

Une **migration** est un ensemble d’instructions décrivant une évolution du schéma.

La première migration dira notamment :

> Crée la table Tickets avec ces colonnes.

Plus tard, si nous ajoutons :

```csharp
public DateTime CreatedAtUtc { get; set; }
```

une nouvelle migration pourra dire :

> Ajoute la colonne CreatedAtUtc à la table existante.

Les migrations permettent de faire évoluer progressivement le schéma tout en conservant les données déjà enregistrées. EF Core compare le modèle actuel à son ancien snapshot, puis génère les opérations nécessaires.

---

# 30. Créer la première migration

Dans le terminal, exécute :

```bash
dotnet ef migrations add InitialCreate
```

Le nom :

```text
InitialCreate
```

peut être lu comme :

> création initiale.

EF Core crée un dossier :

```text
Migrations
```

avec des fichiers ressemblant à :

```text
Migrations
├── 20260712150000_InitialCreate.cs
├── 20260712150000_InitialCreate.Designer.cs
└── HelpDeskDbContextModelSnapshot.cs
```

Le nom exact commence par un horodatage.

La commande officielle permettant de créer une migration est `dotnet ef migrations add <Nom>`. Les fichiers générés doivent normalement être conservés avec le code source.

---

# 31. Examiner la migration

Ouvre le fichier principal de migration.

Il contient une méthode :

```csharp
protected override void Up(
    MigrationBuilder migrationBuilder)
```

La méthode `Up` décrit le passage vers la nouvelle version.

Elle contiendra une opération proche de :

```csharp
migrationBuilder.CreateTable(
    name: "Tickets",
    columns: table => new
    {
        Id = table.Column<int>(
                type: "INTEGER",
                nullable: false)
            .Annotation(
                "Sqlite:Autoincrement",
                true),

        Title = table.Column<string>(
            type: "TEXT",
            maxLength: 100,
            nullable: false),

        // ...
    });
```

La migration possède aussi :

```csharp
protected override void Down(
    MigrationBuilder migrationBuilder)
```

Cette méthode décrit comment revenir à la version précédente.

Pour la première migration, elle supprimera généralement la table.

```text
Up
→ créer Tickets

Down
→ supprimer Tickets
```

Il est utile de lire les migrations générées avant de les appliquer, particulièrement dans un véritable projet où une erreur pourrait supprimer ou transformer des données.

---

# 32. Le snapshot du modèle

Le fichier :

```text
HelpDeskDbContextModelSnapshot.cs
```

représente la dernière version connue du modèle EF Core.

Lors de la prochaine migration, EF Core comparera :

```text
nouveau modèle C#
```

avec :

```text
ancien snapshot
```

afin de calculer les différences.

Il ne faut pas supprimer manuellement le snapshot sans comprendre les conséquences.

Si une migration vient d’être créée par erreur et n’a pas encore été appliquée, utilise plutôt :

```bash
dotnet ef migrations remove
```

Cette commande supprime correctement la dernière migration et remet le snapshot dans son état précédent.

---

# 33. Appliquer la migration

Exécute :

```bash
dotnet ef database update
```

Cette commande applique les migrations qui ne sont pas encore présentes dans la base.

EF Core crée alors :

```text
minihelpdesk.db
```

Il crée aussi une table technique :

```text
__EFMigrationsHistory
```

Cette table permet de savoir quelles migrations ont déjà été appliquées.

L’amorçage configuré avec `UseSeeding` est également exécuté pendant `dotnet ef database update`, même lorsqu’aucune nouvelle migration de modèle n’est nécessaire.

Les deux tickets initiaux sont donc insérés.

---

# 34. Vérifier les migrations appliquées

Tu peux afficher les migrations connues :

```bash
dotnet ef migrations list
```

Tu peux aussi afficher des informations sur le contexte :

```bash
dotnet ef dbcontext info
```

La commande :

```bash
dotnet ef database update
```

peut être relancée.

Si toutes les migrations ont déjà été appliquées, EF Core ne recrée pas inutilement les tables.

La commande met la base à jour jusqu’à la migration la plus récente, ou jusqu’à une migration précise lorsqu’un nom est fourni.

---

# 35. Démarrer et tester l’application

Lance :

```bash
dotnet watch
```

Ouvre :

```text
/tickets
```

Tu dois retrouver les deux tickets initiaux.

Crée ensuite :

```text
Titre :
Connexion au VPN impossible

Description :
La connexion échoue après la saisie du mot de passe.

Priorité :
Haute
```

Le ticket est envoyé à l’API.

L’API appelle `DatabaseTicketService`.

Le service ajoute l’entité au contexte et appelle :

```csharp
SaveChangesAsync
```

La ligne est écrite dans SQLite.

---

# 36. Tester la persistance

Arrête complètement le serveur :

```text
Ctrl + C
```

Puis relance :

```bash
dotnet run
```

Retourne sur :

```text
/tickets
```

Le ticket nouvellement créé doit toujours être présent.

Le trajet est maintenant :

```text
Premier démarrage
        ↓
Lecture de SQLite
        ↓
Création du ticket
        ↓
INSERT dans SQLite
        ↓
Arrêt complet du serveur
        ↓
Nouveau démarrage
        ↓
SELECT dans SQLite
        ↓
Ticket toujours présent
```

Nous avons enfin une véritable persistance.

---

# 37. Tester depuis l’API

Ouvre directement :

```text
/api/tickets
```

La réponse JSON doit contenir les mêmes tickets que la page.

Le navigateur et l’API lisent désormais la même base :

```text
Page Blazor
    ↓
TicketApiClient
    ↓
API
    ↓
DatabaseTicketService
    ↓
SQLite
```

L’arrêt et le redémarrage du serveur ne suppriment plus les informations.

---

# 38. Le trajet complet d’une création

L’utilisateur remplit le formulaire.

`EditForm` valide `NewTicketFormModel`.

La page construit un `CreateTicketRequest`.

`TicketApiClient` le transforme en JSON.

L’API valide le contrat HTTP.

`DatabaseTicketService` construit une entité `Ticket`.

Le service appelle :

```csharp
database.Tickets.Add(ticket);
```

À ce stade, l’entité est seulement marquée pour insertion.

Puis :

```csharp
await database.SaveChangesAsync();
```

EF Core produit un `INSERT` et l’envoie à SQLite.

SQLite enregistre la ligne sur le disque et génère son identifiant.

EF Core remet l’identifiant dans l’objet.

L’API transforme l’entité en `TicketDto` et renvoie une réponse `201 Created`.

```text
Formulaire
    ↓
CreateTicketRequest
    ↓ HTTP
API
    ↓
DatabaseTicketService
    ↓
DbContext
    ↓
INSERT SQL
    ↓
SQLite
    ↓
Ticket avec Id généré
    ↓
TicketDto
    ↓ HTTP 201
Interface
```

---

# 39. Le trajet complet d’une fermeture

L’utilisateur clique sur `Fermer`.

`TicketCard` déclenche son `EventCallback`.

La page appelle :

```csharp
TicketApiClient.CloseAsync(ticket.Id)
```

Le client envoie :

```text
PUT /api/tickets/3/close
```

L’API appelle :

```csharp
DatabaseTicketService.CloseAsync(3)
```

Le service charge le ticket :

```csharp
await database.Tickets
    .SingleOrDefaultAsync(
        item => item.Id == 3);
```

EF Core suit l’objet.

Le service modifie :

```csharp
ticket.IsClosed = true;
```

Puis :

```csharp
await database.SaveChangesAsync();
```

EF Core envoie un `UPDATE`.

La page recharge enfin les tickets avec un `GET`.

---

# 40. Que se passe-t-il si la base est supprimée ?

Arrête l’application.

Supprime temporairement :

```text
minihelpdesk.db
```

Puis exécute :

```bash
dotnet ef database update
```

EF Core recrée la base à partir des migrations et exécute l’amorçage.

Les deux tickets initiaux réapparaissent.

Attention : supprimer une base contenant de vraies données les détruit définitivement.

Cette expérience n’est adaptée qu’à notre environnement local d’apprentissage.

---

# 41. Faire évoluer le modèle

Ajoutons maintenant une propriété utile :

```csharp
public DateTime CreatedAtUtc { get; set; }
```

Ouvre `Ticket.cs` et ajoute :

```csharp
public DateTime CreatedAtUtc { get; set; }
```

Dans `HelpDeskDbContext`, ajoute :

```csharp
ticket.Property(item => item.CreatedAtUtc)
    .IsRequired();
```

Dans les créations du service et de l’amorceur, ajoute :

```csharp
CreatedAtUtc = DateTime.UtcNow
```

Puis crée une migration :

```bash
dotnet ef migrations add AddTicketCreationDate
```

Et applique-la :

```bash
dotnet ef database update
```

EF Core ajoute la nouvelle colonne sans reconstruire manuellement toute la base.

C’est l’intérêt des migrations : faire évoluer progressivement le schéma en conservant autant que possible les données existantes.

Cette propriété pourra être affichée dans un prochain chapitre.

---

# 42. Ne pas utiliser `EnsureCreated` avec notre stratégie de migrations

EF Core possède une méthode :

```csharp
database.Database.EnsureCreated();
```

Elle peut créer rapidement une base lorsqu’elle n’existe pas.

Mais elle ne constitue pas un remplacement des migrations pour une base dont le schéma doit évoluer au fil du projet.

Nous utilisons donc :

```text
migrations
+
dotnet ef database update
```

et non un mélange improvisé de :

```text
EnsureCreated
et
migrations
```

Notre historique de schéma reste ainsi explicite et versionné.

---

# 43. Faut-il appliquer les migrations au démarrage ?

Il serait techniquement possible d’exécuter une migration automatiquement lorsque l’application démarre.

Pour notre cours, nous utilisons volontairement :

```bash
dotnet ef database update
```

Cette méthode rend l’opération visible et compréhensible.

Dans un environnement de production, l’application ne possède pas toujours les permissions nécessaires pour modifier elle-même le schéma. Les migrations peuvent plutôt être appliquées avec :

```text
un script SQL contrôlé ;
un pipeline de déploiement ;
un bundle de migrations ;
une opération d’administration.
```

EF Core permet notamment de générer des scripts et des bundles de migrations destinés au déploiement.

---

# 44. SQLite est-il notre choix définitif ?

Pas nécessairement.

SQLite convient parfaitement à notre apprentissage parce qu’il est simple et local.

Notre architecture permet ensuite de changer de fournisseur :

```csharp
options.UseSqlite(connectionString);
```

pourrait devenir :

```csharp
options.UseSqlServer(connectionString);
```

ou une configuration PostgreSQL fournie par son package.

Le reste de l’application pourrait rester largement identique :

```text
Tickets.razor
TicketApiClient
TicketApi
ITicketService
```

Mais changer de moteur n’est pas toujours totalement transparent.

Chaque système possède :

```text
ses types ;
ses performances ;
ses limites ;
ses mécanismes de concurrence ;
ses fonctions SQL ;
ses outils d’administration.
```

L’abstraction d’EF Core réduit le couplage, sans supprimer toutes les différences entre bases.

---

# 45. La nouvelle architecture

Notre application possède maintenant les couches suivantes :

```text
INTERFACE

Tickets.razor
TicketCard.razor
EditForm

        ↓

CLIENT HTTP

TicketApiClient
TicketDto
CreateTicketRequest

        ↓ HTTP et JSON

API

TicketApi

        ↓

SERVICE MÉTIER

ITicketService
DatabaseTicketService

        ↓

ACCÈS AUX DONNÉES

HelpDeskDbContext
Entity Framework Core
Migrations

        ↓

BASE DE DONNÉES

SQLite
minihelpdesk.db
```

La responsabilité de chaque partie est plus claire.

```text
Interface
→ interaction avec l’utilisateur

Client HTTP
→ communication avec l’API

API
→ frontière réseau et codes HTTP

Service
→ opérations métier

DbContext
→ unité de travail avec la base

SQLite
→ stockage durable
```

---

# 46. Ce qu’il faut retenir

La persistance permet de conserver les données après l’arrêt de l’application.

Une base relationnelle organise les informations en tables, lignes et colonnes.

SQLite enregistre une base locale dans un fichier.

Entity Framework Core fait correspondre des objets C# avec des données relationnelles.

Une classe enregistrée par EF Core est appelée une entité.

`DbContext` représente une unité de travail avec la base.

```csharp
public DbSet<Ticket> Tickets
```

donne accès aux entités `Ticket`.

Une entité chargée normalement est suivie par le contexte.

```csharp
ticket.IsClosed = true;
await database.SaveChangesAsync();
```

produit une mise à jour dans la base.

```csharp
.AsNoTracking()
```

convient aux lectures qui ne doivent pas être modifiées dans le contexte actuel.

`AddDbContext` enregistre normalement un contexte scoped, ce qui convient à nos requêtes API courtes.

Le composant Blazor n’utilise pas directement le `DbContext`. Il passe par l’API, ce qui évite de conserver un contexte pendant toute la durée d’un circuit Interactive Server.

Une migration décrit une évolution du schéma.

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

créent et appliquent la première version de la base.

`UseSeeding` et `UseAsyncSeeding` ajoutent les données initiales.

Notre contrat `ITicketService` n’a pas changé. Seule son implémentation a été remplacée :

```text
InMemoryTicketService
        ↓ remplacé par
DatabaseTicketService
```

La phrase essentielle du chapitre est :

> **Entity Framework Core relie nos entités C# à une base relationnelle. Le `DbContext` charge et suit les objets, `SaveChangesAsync` transforme leurs modifications en commandes SQL, et les migrations font évoluer progressivement le schéma de la base.**
