# Cours 19 — Tester automatiquement le service, l’API et les composants Blazor

Jusqu’à présent, nous avons testé l’application manuellement.

À chaque modification, nous démarrions le serveur, ouvrions le navigateur, remplissions un formulaire, cliquions sur des boutons et observions le résultat.

Cette méthode reste utile. Un humain doit vérifier que l’application est agréable et compréhensible.

Mais elle possède une limite évidente.

Notre application contient maintenant :

* plusieurs profils utilisateurs ;
* des règles de propriété ;
* une base SQLite ;
* une API ;
* des composants Server et WebAssembly ;
* des notifications temps réel ;
* plusieurs résultats possibles : succès, refus, ressource absente.

Tester manuellement toutes ces combinaisons après chaque modification devient lent et peu fiable.

Nous allons donc apprendre à demander à un programme de vérifier automatiquement le comportement de notre programme.

---

# 1. Qu’est-ce qu’un test automatisé ?

Un test automatisé est du code qui :

1. prépare une situation ;
2. exécute une partie de l’application ;
3. vérifie automatiquement le résultat obtenu.

Prenons une règle de notre HelpDesk :

> Alice ne doit pas pouvoir fermer le ticket de Bob.

Un test peut créer un ticket appartenant à Bob, appeler le service avec l’identité d’Alice, puis vérifier que le résultat est bien :

```csharp id="7s5qni"
TicketOperationResult.Forbidden
```

Le test échoue si une future modification permet accidentellement à Alice de fermer ce ticket.

```text id="8g2t7z"
Aujourd’hui
→ le test passe

Un développeur modifie l’autorisation

Demain
→ le test échoue
→ la régression est détectée
```

Une **régression** est un comportement qui fonctionnait auparavant et qui a été cassé par une modification ultérieure.

---

# 2. Un test ne prouve pas que l’application est parfaite

Un test vérifie uniquement le scénario que nous avons écrit.

Si nous testons :

```text id="xq6tw9"
Alice ne peut pas fermer le ticket de Bob
```

nous ne prouvons pas automatiquement que :

```text id="fatlc4"
Alice ne peut pas supprimer le ticket de Bob ;

Bob ne peut pas lire les tickets d’Alice ;

un utilisateur anonyme ne peut pas appeler l’API ;

un agent peut bien gérer tous les tickets.
```

Chaque comportement important doit être identifié puis couvert par un ou plusieurs tests.

Les tests augmentent fortement notre confiance. Ils ne constituent pas une démonstration mathématique que l’application ne contient aucune erreur.

---

# 3. Les trois niveaux que nous allons utiliser

Nous allons construire trois catégories de tests.

## Les tests ciblés du service

Ils appellent directement :

```text id="uqnqf2"
DatabaseTicketService
```

avec une base SQLite temporaire.

Ils vérifient notamment :

* la création d’un ticket ;
* l’attribution du propriétaire ;
* le filtrage par utilisateur ;
* le refus d’une modification interdite.

Comme ces tests utilisent réellement EF Core et SQLite, ils sont plus précisément des **tests ciblés d’intégration du service** que des tests unitaires complètement isolés.

---

## Les tests de composants

Ils utilisent :

```text id="n0j4gy"
bUnit
```

pour rendre les composants Blazor en mémoire.

Ils vérifient par exemple :

* ce que `TicketCard` affiche ;
* quel callback est déclenché ;
* si les boutons sont désactivés ;
* si `Tickets.razor` charge et affiche les données ;
* si la soumission du formulaire appelle le client.

Microsoft ne fournit pas son propre framework spécialisé de tests de composants Blazor. La documentation ASP.NET Core recommande le projet communautaire bUnit, tout en précisant qu’il est tiers et n’est pas maintenu par Microsoft.

---

## Les tests d’intégration de l’API

Ils démarrent l’application ASP.NET Core dans un serveur de test en mémoire.

Un véritable `HttpClient` de test envoie ensuite :

```text id="i6k501"
GET /api/tickets
```

Nous vérifions :

* le pipeline HTTP ;
* l’authentification ;
* l’autorisation ;
* le routage ;
* l’API ;
* le service ;
* EF Core ;
* la sérialisation JSON.

`WebApplicationFactory<TEntryPoint>` est l’outil ASP.NET Core utilisé pour créer ce serveur de test et un client HTTP associé.

---

# 4. Tests unitaires, tests d’intégration et tests de bout en bout

Ces termes sont parfois employés de façon approximative. Voici une distinction utile.

## Test unitaire

Un test unitaire vérifie une petite unité de code en l’isolant autant que possible.

```text id="9nhhao"
Une méthode
Une classe
Une règle de calcul
```

Ses dépendances extérieures sont généralement remplacées par des objets contrôlés par le test.

Il doit être :

* rapide ;
* déterministe ;
* indépendant du réseau ;
* indépendant d’une base réelle.

---

## Test d’intégration

Un test d’intégration vérifie que plusieurs composants collaborent correctement.

```text id="a9ffxk"
API
+
authentification
+
service
+
EF Core
+
base de test
```

Il est plus lent et demande davantage d’infrastructure.

La documentation ASP.NET Core recommande de réserver les tests d’intégration aux scénarios d’infrastructure importants et de préférer un test unitaire lorsqu’un comportement peut être vérifié de façon isolée.

---

## Test de bout en bout

Un test de bout en bout, souvent appelé :

```text id="yxk8no"
end-to-end
```

ou :

```text id="l4p941"
E2E
```

ouvre généralement un véritable navigateur automatisé.

Il peut simuler ce parcours :

```text id="b5vupv"
ouvrir le site ;
se connecter ;
remplir le formulaire ;
cliquer sur Ajouter ;
vérifier la nouvelle carte ;
se déconnecter.
```

Playwright est souvent utilisé pour ce niveau.

Nous n’allons pas encore automatiser un navigateur. Ce sera un chapitre séparé, car les tests E2E possèdent leurs propres contraintes de démarrage, de sélecteurs et de synchronisation.

---

# 5. La pyramide des tests

![Pyramide des tests d’une application Blazor](ressources/pyramide-tests-blazor.png)

Une stratégie habituelle ressemble à une pyramide.

```text id="sj96qz"
              /\
             /  \
            / E2E\
           /------\
          / Tests  \
         /d’intégrat.\
        /------------\
       / Tests ciblés \
      / et composants  \
     /__________________\
```

La base contient beaucoup de tests rapides.

Le sommet contient moins de tests complets, car ils sont plus lents et plus fragiles.

Nous voulons surtout :

```text id="fll0pc"
beaucoup de vérifications rapides des règles ;

quelques tests d’intégration des frontières critiques ;

quelques parcours E2E représentant les usages principaux.
```

---

# 6. La structure Arrange, Act, Assert

![Anatomie d’un test automatisé avec Arrange Act Assert](ressources/anatomie-bon-test.png)

Un test est généralement organisé en trois phases.

```text id="mz7ms5"
Arrange
Act
Assert
```

On abrège souvent cette structure :

```text id="m87j1i"
AAA
```

## Arrange

Nous préparons le scénario.

```csharp id="lky59w"
var alice = new TicketAccessContext(
    UserId: "user-alice",
    DisplayName: "Alice Martin",
    CanManageAll: false);
```

## Act

Nous exécutons l’action étudiée.

```csharp id="840yjf"
var result =
    await service.CloseAsync(
        bobTicketId,
        alice);
```

## Assert

Nous vérifions le résultat.

```csharp id="tfeoxa"
Assert.Equal(
    TicketOperationResult.Forbidden,
    result);
```

Cette structure rend le test facile à lire comme une petite histoire.

---

# 7. Nommer un test

Nous utiliserons une convention comme :

```text id="b8pjz8"
Méthode_Scénario_RésultatAttendu
```

Exemple :

```csharp id="gbexwg"
CloseAsync_TicketOwnedByAnotherUser_ReturnsForbidden
```

Le nom indique immédiatement :

* la méthode testée ;
* la situation ;
* le résultat attendu.

Un test appelé :

```csharp id="u9v03j"
Test1
```

ne fournit presque aucune information lorsqu’il échoue dans un pipeline automatisé.

---

# 8. Créer le projet de tests ciblés et de composants

Place-toi dans le dossier contenant :

```text id="r69996"
MiniHelpDesk.sln
```

Crée un projet xUnit :

```bash id="gdd7h3"
dotnet new xunit \
    -o MiniHelpDesk.Tests \
    -f net10.0
```

Ajoute-le à la solution :

```bash id="7ihvvt"
dotnet sln MiniHelpDesk.sln add \
    MiniHelpDesk.Tests/MiniHelpDesk.Tests.csproj
```

Ajoute bUnit :

```bash id="ko5mbf"
dotnet add \
    MiniHelpDesk.Tests/MiniHelpDesk.Tests.csproj \
    package bunit
```

Ajoute également SQLite explicitement au projet de tests :

```bash id="g35t1m"
dotnet add \
    MiniHelpDesk.Tests/MiniHelpDesk.Tests.csproj \
    package Microsoft.EntityFrameworkCore.Sqlite
```

Le projet devra pouvoir compiler des fichiers et des composants Razor. Modifie la première ligne de :

```text id="4wd7xg"
MiniHelpDesk.Tests.csproj
```

pour utiliser :

```xml id="yui0mu"
<Project Sdk="Microsoft.NET.Sdk.Razor">
```

bUnit recommande précisément le SDK Razor pour les projets qui testent des composants, ainsi qu’un framework général comme xUnit pour découvrir et exécuter les tests.

---

# 9. Ajouter les références du projet de tests

Le projet doit accéder :

* aux composants du projet client ;
* au service et au contexte du serveur ;
* aux contrats partagés.

Exécute :

```bash id="0xmrzt"
dotnet add \
    MiniHelpDesk.Tests/MiniHelpDesk.Tests.csproj \
    reference \
    MiniHelpDesk/MiniHelpDesk.csproj
```

```bash id="34z6h2"
dotnet add \
    MiniHelpDesk.Tests/MiniHelpDesk.Tests.csproj \
    reference \
    MiniHelpDesk.Client/MiniHelpDesk.Client.csproj
```

```bash id="27xzls"
dotnet add \
    MiniHelpDesk.Tests/MiniHelpDesk.Tests.csproj \
    reference \
    MiniHelpDesk.Shared/MiniHelpDesk.Shared.csproj
```

La structure devient :

```text id="hjj3ro"
MiniHelpDesk.Tests
├── référence MiniHelpDesk
├── référence MiniHelpDesk.Client
└── référence MiniHelpDesk.Shared
```

Supprime le fichier de test généré automatiquement :

```text id="q3w6tz"
UnitTest1.cs
```

---

# 10. Créer `_Imports.razor` dans le projet de tests

Crée :

```text id="e5rm88"
MiniHelpDesk.Tests/_Imports.razor
```

Ajoute :

```razor id="og6se8"
@using Bunit
@using Xunit

@using Microsoft.AspNetCore.Components
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.Extensions.DependencyInjection

@using MiniHelpDesk.Client.Components.Tickets
@using MiniHelpDesk.Client.Pages

@using MiniHelpDesk.Shared.Clients
@using MiniHelpDesk.Shared.Contracts
@using MiniHelpDesk.Shared.Models
@using MiniHelpDesk.Shared.Realtime
```

bUnit permet d’écrire les tests en `.cs` ou en `.razor`. Nous utiliserons surtout des fichiers C#, mais `_Imports.razor` préparera le projet pour les deux styles.

---

# 11. Ne jamais utiliser la base de développement dans les tests

Nos tests ne doivent pas utiliser :

```text id="6yfez0"
minihelpdesk.db
```

Sinon, ils pourraient :

* supprimer les tickets du développeur ;
* dépendre de données laissées par un test précédent ;
* échouer selon l’état local de la machine ;
* modifier une véritable base par accident.

Nous allons créer une base SQLite en mémoire.

```text id="mfe3yv"
Data Source=:memory:
```

Cette base :

* possède un vrai moteur SQLite ;
* applique les requêtes relationnelles ;
* vit uniquement pendant le test ;
* disparaît après la fermeture de sa connexion.

Elle est plus représentative qu’une simple liste, tout en restant isolée.

---

# 12. Créer une factory de contexte pour les tests

Dans :

```text id="87iuxl"
MiniHelpDesk.Tests/Infrastructure
```

crée :

```text id="ayx6t0"
TestDbContextFactory.cs
```

Ajoute :

```csharp id="yzwk9w"
using Microsoft.EntityFrameworkCore;
using MiniHelpDesk.Data;

namespace MiniHelpDesk.Tests.Infrastructure;

internal sealed class TestDbContextFactory
    : IDbContextFactory<HelpDeskDbContext>
{
    private readonly DbContextOptions<
        HelpDeskDbContext> options;

    public TestDbContextFactory(
        DbContextOptions<
            HelpDeskDbContext> options)
    {
        this.options = options;
    }

    public HelpDeskDbContext
        CreateDbContext()
    {
        return new HelpDeskDbContext(
            options);
    }

    public Task<HelpDeskDbContext>
        CreateDbContextAsync(
            CancellationToken cancellationToken =
                default)
    {
        return Task.FromResult(
            CreateDbContext());
    }
}
```

Notre service de production dépend de :

```csharp id="ex2o3p"
IDbContextFactory<HelpDeskDbContext>
```

Le test fournit donc une implémentation de cette même interface.

Le service ne sait pas qu’il utilise une base temporaire.

---

# 13. Créer l’environnement SQLite temporaire

Crée :

```text id="dfmxnl"
MiniHelpDesk.Tests/Infrastructure/SqliteTestDatabase.cs
```

Ajoute :

```csharp id="gauux5"
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using MiniHelpDesk.Data;
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Tests.Infrastructure;

internal sealed class SqliteTestDatabase
    : IAsyncDisposable
{
    private readonly SqliteConnection connection;

    public SqliteTestDatabase()
    {
        connection =
            new SqliteConnection(
                "Data Source=:memory:");

        connection.Open();

        var options =
            new DbContextOptionsBuilder<
                HelpDeskDbContext>()
                .UseSqlite(connection)
                .Options;

        Factory =
            new TestDbContextFactory(
                options);

        using var database =
            Factory.CreateDbContext();

        database.Database.EnsureCreated();
    }

    public IDbContextFactory<
        HelpDeskDbContext> Factory
    {
        get;
    }

    public async Task SeedAsync(
        params Ticket[] tickets)
    {
        await using var database =
            await Factory
                .CreateDbContextAsync();

        database.Tickets.AddRange(
            tickets);

        await database.SaveChangesAsync();
    }

    public async ValueTask DisposeAsync()
    {
        await connection.DisposeAsync();
    }
}
```

La connexion reste ouverte pendant toute la durée du test.

C’est nécessaire pour une base SQLite `:memory:` : fermer la connexion détruit la base.

Chaque test créera sa propre instance de `SqliteTestDatabase`.

Les tests restent ainsi indépendants.

---

# 14. Créer un faux publisher temps réel

Notre `DatabaseTicketService` dépend de :

```text id="yczmlb"
ITicketChangePublisher
```

Le test ne doit pas ouvrir un véritable hub SignalR.

Nous allons remplacer cette dépendance par un faux objet contrôlé.

Crée :

```text id="7v8vbs"
MiniHelpDesk.Tests/Fakes/FakeTicketChangePublisher.cs
```

Ajoute :

```csharp id="04wuq5"
using MiniHelpDesk.Realtime;

namespace MiniHelpDesk.Tests.Fakes;

internal sealed class
    FakeTicketChangePublisher
    : ITicketChangePublisher
{
    public int PublishCount
    {
        get;
        private set;
    }

    public event Func<Task>? Changed;

    public async Task PublishAsync()
    {
        PublishCount++;

        var handlers = Changed;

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

Cet objet ne communique avec aucun réseau.

Il nous permet néanmoins de vérifier :

> Le service a-t-il demandé une publication après une modification réussie ?

On appelle souvent ce type d’objet un **fake**.

Il possède une implémentation simplifiée mais fonctionnelle du contrat.

---

# 15. Créer le premier test du service

Crée :

```text id="76dcfd"
MiniHelpDesk.Tests/Services/DatabaseTicketServiceTests.cs
```

Ajoute les imports :

```csharp id="anllh8"
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging.Abstractions;
using MiniHelpDesk.Security;
using MiniHelpDesk.Services;
using MiniHelpDesk.Shared.Models;
using MiniHelpDesk.Tests.Fakes;
using MiniHelpDesk.Tests.Infrastructure;
```

Puis le premier test :

```csharp id="btad9v"
namespace MiniHelpDesk.Tests.Services;

public sealed class DatabaseTicketServiceTests
{
    [Fact]
    public async Task
        CreateAsync_ValidData_PersistsOwnerAndPublishes()
    {
        // Arrange
        await using var testDatabase =
            new SqliteTestDatabase();

        var publisher =
            new FakeTicketChangePublisher();

        var service =
            new DatabaseTicketService(
                testDatabase.Factory,
                publisher,
                NullLogger<
                    DatabaseTicketService>
                    .Instance);

        var alice =
            new TicketAccessContext(
                UserId: "user-alice",
                DisplayName: "Alice Martin",
                CanManageAll: false);

        // Act
        var created =
            await service.CreateAsync(
                title:
                    "Connexion VPN impossible",
                description:
                    "La connexion échoue " +
                    "après le mot de passe.",
                priority:
                    TicketPriority.High,
                access:
                    alice);

        // Assert
        Assert.True(created.Id > 0);

        Assert.Equal(
            "user-alice",
            created.OwnerId);

        Assert.Equal(
            "Alice Martin",
            created.OwnerName);

        Assert.Equal(
            1,
            publisher.PublishCount);

        await using var verificationContext =
            await testDatabase.Factory
                .CreateDbContextAsync();

        var persisted =
            await verificationContext.Tickets
                .SingleAsync();

        Assert.Equal(
            created.Id,
            persisted.Id);

        Assert.Equal(
            "user-alice",
            persisted.OwnerId);

        Assert.False(
            persisted.IsClosed);
    }
}
```

---

# 16. Lire le test comme une histoire

## Arrange

Nous créons :

* une base temporaire ;
* un faux publisher ;
* le service ;
* le contexte d’Alice.

## Act

Nous appelons :

```csharp id="1av7rw"
service.CreateAsync(...)
```

## Assert

Nous vérifions :

* que l’identifiant a été généré ;
* que le propriétaire est Alice ;
* qu’une notification a été publiée ;
* que la ligne existe réellement dans SQLite.

Le test ne se contente donc pas d’examiner l’objet retourné.

Il ouvre un nouveau `DbContext` pour vérifier ce qui a réellement été enregistré.

---

# 17. Tester le filtrage d’un utilisateur ordinaire

Ajoute dans la même classe :

```csharp id="c017dz"
[Fact]
public async Task
    GetVisibleAsync_NormalUser_ReturnsOnlyOwnedTickets()
{
    // Arrange
    await using var testDatabase =
        new SqliteTestDatabase();

    await testDatabase.SeedAsync(
        CreateTicket(
            title: "Ticket Alice",
            ownerId: "user-alice",
            ownerName: "Alice Martin"),

        CreateTicket(
            title: "Ticket Bob",
            ownerId: "user-bob",
            ownerName: "Bob Durand"));

    var service =
        CreateService(
            testDatabase);

    var alice =
        new TicketAccessContext(
            UserId: "user-alice",
            DisplayName: "Alice Martin",
            CanManageAll: false);

    // Act
    var result =
        await service.GetVisibleAsync(
            alice);

    // Assert
    var ticket =
        Assert.Single(result);

    Assert.Equal(
        "Ticket Alice",
        ticket.Title);

    Assert.Equal(
        "user-alice",
        ticket.OwnerId);
}
```

Ajoute ces méthodes d’assistance à la classe :

```csharp id="kb6t0g"
private static DatabaseTicketService
    CreateService(
        SqliteTestDatabase testDatabase,
        FakeTicketChangePublisher?
            publisher = null)
{
    return new DatabaseTicketService(
        testDatabase.Factory,
        publisher
            ?? new FakeTicketChangePublisher(),
        NullLogger<
            DatabaseTicketService>.Instance);
}

private static Ticket CreateTicket(
    string title,
    string ownerId,
    string ownerName)
{
    return new Ticket
    {
        Title = title,
        Description =
            "Description suffisamment longue.",
        Priority = TicketPriority.Normal,
        IsClosed = false,
        CreatedAtUtc = DateTime.UtcNow,
        OwnerId = ownerId,
        OwnerName = ownerName
    };
}
```

Le test vérifie la règle de sécurité directement au niveau du service.

---

# 18. Tester le rôle Agent

Ajoute :

```csharp id="djtwq6"
[Fact]
public async Task
    GetVisibleAsync_Agent_ReturnsAllTickets()
{
    // Arrange
    await using var testDatabase =
        new SqliteTestDatabase();

    await testDatabase.SeedAsync(
        CreateTicket(
            "Ticket Alice",
            "user-alice",
            "Alice Martin"),

        CreateTicket(
            "Ticket Bob",
            "user-bob",
            "Bob Durand"));

    var service =
        CreateService(
            testDatabase);

    var agent =
        new TicketAccessContext(
            UserId: "agent-anne",
            DisplayName: "Anne Bernard",
            CanManageAll: true);

    // Act
    var result =
        await service.GetVisibleAsync(
            agent);

    // Assert
    Assert.Equal(
        2,
        result.Count);
}
```

Alice ne voit que ses données.

Anne voit toutes les données parce que :

```csharp id="3ekx9r"
CanManageAll = true
```

---

# 19. Tester un accès interdit

Ajoute :

```csharp id="8da9fk"
[Fact]
public async Task
    CloseAsync_TicketOwnedByAnotherUser_ReturnsForbidden()
{
    // Arrange
    await using var testDatabase =
        new SqliteTestDatabase();

    var bobTicket =
        CreateTicket(
            "Ticket Bob",
            "user-bob",
            "Bob Durand");

    await testDatabase.SeedAsync(
        bobTicket);

    var publisher =
        new FakeTicketChangePublisher();

    var service =
        CreateService(
            testDatabase,
            publisher);

    var alice =
        new TicketAccessContext(
            UserId: "user-alice",
            DisplayName: "Alice Martin",
            CanManageAll: false);

    // Act
    var result =
        await service.CloseAsync(
            bobTicket.Id,
            alice);

    // Assert
    Assert.Equal(
        TicketOperationResult.Forbidden,
        result);

    Assert.Equal(
        0,
        publisher.PublishCount);

    await using var verificationContext =
        await testDatabase.Factory
            .CreateDbContextAsync();

    var persisted =
        await verificationContext.Tickets
            .SingleAsync();

    Assert.False(
        persisted.IsClosed);
}
```

Ce test vérifie trois conséquences.

La méthode renvoie `Forbidden`.

Aucune notification n’est publiée.

La base n’a pas été modifiée.

Un bon test ne se contente pas toujours d’un seul `Assert`. Il vérifie les conséquences importantes du scénario.

---

# 20. Qu’est-ce qu’un mock, un stub et un fake ?

Ces termes sont parfois utilisés de façon interchangeable, mais une distinction pratique peut aider.

## Stub

Un stub fournit des réponses préparées.

```text id="w40gex"
Quand GetAllAsync est appelé,
renvoie ces deux tickets.
```

## Fake

Un fake possède une implémentation simplifiée.

Notre `FakeTicketChangePublisher` compte les publications et peut appeler ses abonnés.

## Mock

Un mock est généralement utilisé pour vérifier des interactions.

```text id="pdu4ht"
PublishAsync a-t-elle été appelée exactement une fois ?
```

Certaines bibliothèques comme Moq ou NSubstitute créent ces objets dynamiquement.

Nous écrivons ici de petits fakes à la main.

Ils sont faciles à lire et évitent d’introduire immédiatement une nouvelle syntaxe de mocking.

---

# 21. Tester les composants avec bUnit

bUnit crée un environnement de rendu Blazor en mémoire.

Il ne lance pas Chrome ou Edge.

Il produit un DOM de test que nous pouvons interroger.

```text id="yuuck0"
Composant Razor
    ↓
Renderer bUnit
    ↓
Markup et DOM de test
    ↓
Assertions
```

Nous pouvons ensuite :

* rechercher un élément CSS ;
* lire son texte ;
* cliquer sur un bouton ;
* modifier un champ ;
* soumettre un formulaire ;
* examiner les composants enfants.

bUnit fournit notamment une méthode `Render<TComponent>` et un constructeur typé pour transmettre les paramètres du composant.

---

# 22. Tester l’affichage de `TicketCard`

Crée :

```text id="m5t0wk"
MiniHelpDesk.Tests/Components/TicketCardTests.cs
```

Ajoute :

```csharp id="c1ayuf"
using Bunit;
using MiniHelpDesk.Client.Components.Tickets;
using MiniHelpDesk.Shared.Contracts;
using MiniHelpDesk.Shared.Models;

namespace MiniHelpDesk.Tests.Components;

public sealed class TicketCardTests
    : BunitContext
{
    [Fact]
    public void
        Render_OpenHighPriorityTicket_DisplaysExpectedInformation()
    {
        // Arrange
        var ticket = CreateTicket();

        // Act
        var component =
            Render<TicketCard>(
                parameters =>
                    parameters
                        .Add(
                            item => item.Ticket,
                            ticket));

        // Assert
        Assert.Equal(
            "Connexion VPN impossible",
            component.Find("h2")
                .TextContent.Trim());

        Assert.Contains(
            "Haute",
            component.Markup);

        Assert.Contains(
            "Alice Martin",
            component.Markup);

        Assert.Contains(
            "Ouvert",
            component.Markup);

        Assert.Contains(
            component.FindAll("button"),
            button =>
                button.TextContent
                    .Contains(
                        "Fermer",
                        StringComparison.Ordinal));
    }

    private static TicketDto
        CreateTicket()
    {
        return new TicketDto
        {
            Id = 12,
            Title =
                "Connexion VPN impossible",
            Description =
                "La connexion échoue après " +
                "le mot de passe.",
            Priority =
                TicketPriority.High,
            IsClosed = false,
            OwnerName = "Alice Martin"
        };
    }
}
```

Le composant reçoit un `TicketDto` exactement comme dans l’application.

Nous vérifions le contenu visible plutôt que ses méthodes privées.

Un test de composant doit généralement s’intéresser à son **comportement observable**.

---

# 23. Tester un `EventCallback`

Ajoute :

```csharp id="xi3gfn"
[Fact]
public void
    ClickClose_InvokesOnCloseWithDisplayedTicket()
{
    // Arrange
    var ticket = CreateTicket();

    TicketDto? receivedTicket =
        null;

    Action<TicketDto> handler =
        value =>
        {
            receivedTicket = value;
        };

    var component =
        Render<TicketCard>(
            parameters =>
                parameters
                    .Add(
                        item => item.Ticket,
                        ticket)
                    .Add(
                        item => item.OnClose,
                        handler));

    var closeButton =
        component.FindAll("button")
            .Single(
                button =>
                    button.TextContent
                        .Contains(
                            "Fermer",
                            StringComparison.Ordinal));

    // Act
    closeButton.Click();

    // Assert
    Assert.Same(
        ticket,
        receivedTicket);
}
```

bUnit transforme automatiquement le délégué :

```csharp id="uyq5zj"
Action<TicketDto>
```

en un `EventCallback<TicketDto>` compatible avec le paramètre du composant.

Le test vérifie que l’enfant transmet exactement le ticket affiché.

---

# 24. Tester l’état occupé

Ajoute :

```csharp id="n18kwy"
[Fact]
public void
    Render_WhenBusy_DisablesEveryActionButton()
{
    // Arrange
    var ticket = CreateTicket();

    // Act
    var component =
        Render<TicketCard>(
            parameters =>
                parameters
                    .Add(
                        item => item.Ticket,
                        ticket)
                    .Add(
                        item => item.IsBusy,
                        true));

    // Assert
    var buttons =
        component.FindAll("button");

    Assert.NotEmpty(buttons);

    Assert.All(
        buttons,
        button =>
            Assert.True(
                button.HasAttribute(
                    "disabled")));
}
```

Nous ne vérifions pas la classe CSS ou l’implémentation interne.

Nous vérifions la conséquence utile pour l’utilisateur :

> Aucun bouton d’action ne peut être activé pendant l’opération.

---

# 25. Préparer les fakes de la page `Tickets`

La page dépend de :

```text id="h8vr67"
ITicketClient
ITicketRealtimeClient
ILogger<Tickets>
```

Nous allons remplacer les deux premières dépendances.

Crée :

```text id="d6ob0h"
MiniHelpDesk.Tests/Fakes/FakeTicketClient.cs
```

Ajoute :

```csharp id="8x8gnf"
using MiniHelpDesk.Shared.Clients;
using MiniHelpDesk.Shared.Contracts;
using MiniHelpDesk.Shared.Models;

namespace MiniHelpDesk.Tests.Fakes;

internal sealed class FakeTicketClient
    : ITicketClient
{
    private int nextId = 100;

    public List<TicketDto> Tickets
    {
        get;
    } = [];

    public List<CreateTicketRequest>
        CreateRequests
    {
        get;
    } = [];

    public int GetAllCallCount
    {
        get;
        private set;
    }

    public Task<IReadOnlyList<TicketDto>>
        GetAllAsync(
            CancellationToken cancellationToken =
                default)
    {
        GetAllCallCount++;

        IReadOnlyList<TicketDto> result =
            Tickets
                .Select(Copy)
                .ToList();

        return Task.FromResult(result);
    }

    public Task<TicketDto> CreateAsync(
        CreateTicketRequest request,
        CancellationToken cancellationToken =
            default)
    {
        CreateRequests.Add(request);

        var ticket = new TicketDto
        {
            Id = nextId++,
            Title = request.Title.Trim(),
            Description =
                request.Description.Trim(),
            Priority =
                request.Priority
                ?? TicketPriority.Normal,
            IsClosed = false,
            OwnerName = "Alice Martin"
        };

        Tickets.Add(ticket);

        return Task.FromResult(
            Copy(ticket));
    }

    public Task<TicketOperationResult>
        CloseAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        var ticket =
            Tickets.SingleOrDefault(
                item => item.Id == ticketId);

        if (ticket is null)
        {
            return Task.FromResult(
                TicketOperationResult.NotFound);
        }

        ticket.IsClosed = true;

        return Task.FromResult(
            TicketOperationResult.Succeeded);
    }

    public Task<TicketOperationResult>
        ReopenAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        var ticket =
            Tickets.SingleOrDefault(
                item => item.Id == ticketId);

        if (ticket is null)
        {
            return Task.FromResult(
                TicketOperationResult.NotFound);
        }

        ticket.IsClosed = false;

        return Task.FromResult(
            TicketOperationResult.Succeeded);
    }

    public Task<TicketOperationResult>
        DeleteAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        var ticket =
            Tickets.SingleOrDefault(
                item => item.Id == ticketId);

        if (ticket is null)
        {
            return Task.FromResult(
                TicketOperationResult.NotFound);
        }

        Tickets.Remove(ticket);

        return Task.FromResult(
            TicketOperationResult.Succeeded);
    }

    private static TicketDto Copy(
        TicketDto source)
    {
        return new TicketDto
        {
            Id = source.Id,
            Title = source.Title,
            Description =
                source.Description,
            Priority = source.Priority,
            IsClosed = source.IsClosed,
            OwnerName = source.OwnerName
        };
    }
}
```

---

# 26. Créer le faux client temps réel

Crée :

```text id="qgwpu4"
MiniHelpDesk.Tests/Fakes/FakeTicketRealtimeClient.cs
```

Ajoute :

```csharp id="ii8rmu"
using MiniHelpDesk.Shared.Realtime;

namespace MiniHelpDesk.Tests.Fakes;

internal sealed class
    FakeTicketRealtimeClient
    : ITicketRealtimeClient
{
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
        State =
            RealtimeConnectionState.Connected;

        await InvokeAsync(
            StateChanged);
    }

    public async Task StopAsync(
        CancellationToken cancellationToken =
            default)
    {
        State =
            RealtimeConnectionState.Disconnected;

        await InvokeAsync(
            StateChanged);
    }

    public Task PublishTicketsChangedAsync()
    {
        return InvokeAsync(
            TicketsChanged);
    }

    private static async Task InvokeAsync(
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

Le test pourra lui demander :

```csharp id="lqhgew"
await realtime
    .PublishTicketsChangedAsync();
```

afin de simuler une notification extérieure.

---

# 27. Configurer bUnit pour la page

Crée :

```text id="bl22hj"
MiniHelpDesk.Tests/Components/TicketsPageTests.cs
```

Ajoute :

```csharp id="ofirvr"
using Bunit;
using Microsoft.Extensions.DependencyInjection;
using MiniHelpDesk.Client.Pages;
using MiniHelpDesk.Shared.Clients;
using MiniHelpDesk.Shared.Contracts;
using MiniHelpDesk.Shared.Models;
using MiniHelpDesk.Shared.Realtime;
using MiniHelpDesk.Tests.Fakes;

namespace MiniHelpDesk.Tests.Components;

public sealed class TicketsPageTests
    : BunitContext
{
    private readonly FakeTicketClient
        ticketClient = new();

    private readonly
        FakeTicketRealtimeClient
        realtimeClient = new();

    public TicketsPageTests()
    {
        Services.AddLogging();

        Services.AddSingleton<
            ITicketClient>(
            ticketClient);

        Services.AddSingleton<
            ITicketRealtimeClient>(
            realtimeClient);

        var authorization =
            AddAuthorization();

        authorization.SetAuthorized(
            "Alice Martin");
    }
}
```

`AddAuthorization` installe les doubles de test bUnit pour l’état d’authentification et permet de choisir un utilisateur autorisé.

Même si l’attribut `[Authorize]` est surtout appliqué par le routeur, cette configuration rapproche le test du contexte réel de la page.

---

# 28. Tester le chargement de la page

Ajoute dans la classe :

```csharp id="jjx2e5"
[Fact]
public void
    Render_LoadsAndDisplaysTickets()
{
    // Arrange
    ticketClient.Tickets.AddRange(
    [
        CreateTicket(
            1,
            "Imprimante bloquée"),

        CreateTicket(
            2,
            "Mot de passe oublié")
    ]);

    // Act
    var component =
        Render<Tickets>();

    // Assert
    component.WaitForAssertion(
        () =>
        {
            Assert.Contains(
                "Imprimante bloquée",
                component.Markup);

            Assert.Contains(
                "Mot de passe oublié",
                component.Markup);

            Assert.Equal(
                2,
                component.FindAll(
                    "article.ticket")
                    .Count);
        });
}
```

Ajoute cette méthode :

```csharp id="t89njp"
private static TicketDto CreateTicket(
    int id,
    string title)
{
    return new TicketDto
    {
        Id = id,
        Title = title,
        Description =
            "Description suffisamment longue.",
        Priority = TicketPriority.Normal,
        IsClosed = false,
        OwnerName = "Alice Martin"
    };
}
```

La page charge ses données dans une méthode asynchrone.

Le test utilise donc :

```csharp id="n83wfp"
WaitForAssertion
```

bUnit réessaie l’assertion après chaque nouveau rendu jusqu’à sa réussite ou jusqu’au délai maximal. Cette méthode est conçue pour les composants dont l’affichage change après une opération asynchrone.

---

# 29. Tester la création par le formulaire

Ajoute :

```csharp id="kiog8l"
[Fact]
public void
    SubmitValidForm_CreatesAndDisplaysTicket()
{
    // Arrange
    var component =
        Render<Tickets>();

    component.WaitForAssertion(
        () =>
            Assert.NotNull(
                component.Find(
                    "#new-ticket-title")));

    // Act
    component.Find(
            "#new-ticket-title")
        .Change(
            "Clavier défectueux");

    component.Find(
            "#new-ticket-description")
        .Change(
            "Plusieurs touches " +
            "ne répondent plus.");

    component.Find(
            "#new-ticket-priority")
        .Change(
            TicketPriority.High
                .ToString());

    component.Find("form")
        .Submit();

    // Assert
    component.WaitForAssertion(
        () =>
        {
            var request =
                Assert.Single(
                    ticketClient
                        .CreateRequests);

            Assert.Equal(
                "Clavier défectueux",
                request.Title);

            Assert.Contains(
                "Clavier défectueux",
                component.Markup);
        });
}
```

Le test simule :

* une modification du titre ;
* une modification de la description ;
* un choix de priorité ;
* la soumission du formulaire.

Aucun navigateur réel n’est démarré.

Le composant reçoit néanmoins les événements Blazor et exécute sa logique.

---

# 30. Tester la notification temps réel

Ajoute :

```csharp id="tp9x6h"
[Fact]
public async Task
    RealtimeNotification_ReloadsDisplayedTickets()
{
    // Arrange
    ticketClient.Tickets.Add(
        CreateTicket(
            1,
            "Premier ticket"));

    var component =
        Render<Tickets>();

    component.WaitForAssertion(
        () =>
            Assert.Contains(
                "Premier ticket",
                component.Markup));

    ticketClient.Tickets.Add(
        CreateTicket(
            2,
            "Ticket ajouté ailleurs"));

    // Act
    await realtimeClient
        .PublishTicketsChangedAsync();

    // Assert
    component.WaitForAssertion(
        () =>
            Assert.Contains(
                "Ticket ajouté ailleurs",
                component.Markup));

    Assert.True(
        ticketClient.GetAllCallCount >= 2);
}
```

Le test reproduit ce scénario :

```text id="zc3ukx"
Page chargée
        ↓
Nouvelle donnée ajoutée dans la source fake
        ↓
Notification temps réel
        ↓
La page rappelle GetAllAsync
        ↓
Nouvelle carte affichée
```

Nous vérifions ainsi l’intégration entre :

* `ITicketRealtimeClient` ;
* `Tickets.razor` ;
* `ITicketClient`.

---

# 31. Nettoyer les composants après les tests

`Tickets.razor` implémente :

```csharp id="72ku13"
IAsyncDisposable
```

bUnit détruit normalement les composants lorsque le `BunitContext` est détruit.

Il est aussi possible d’attendre explicitement la destruction asynchrone avec :

```csharp id="v3sn6m"
await DisposeComponentsAsync();
```

bUnit appelle alors les méthodes `Dispose` ou `DisposeAsync` des composants rendus et de leurs enfants.

Dans nos tests actuels, la destruction automatique de `BunitContext` suffit.

Pour un test vérifiant précisément le désabonnement temps réel, nous utiliserions explicitement `DisposeComponentsAsync`.

---

# 32. Créer le projet de tests d’intégration

Nous allons séparer les tests HTTP des tests précédents.

La documentation ASP.NET Core recommande cette séparation afin que l’infrastructure des tests d’intégration ne se mélange pas aux tests unitaires rapides.

Crée :

```bash id="3pd5mv"
dotnet new xunit \
    -o MiniHelpDesk.IntegrationTests \
    -f net10.0
```

Ajoute le projet à la solution :

```bash id="qz8sa9"
dotnet sln MiniHelpDesk.sln add \
    MiniHelpDesk.IntegrationTests/MiniHelpDesk.IntegrationTests.csproj
```

Ajoute le package :

```bash id="a1aupc"
dotnet add \
    MiniHelpDesk.IntegrationTests/MiniHelpDesk.IntegrationTests.csproj \
    package Microsoft.AspNetCore.Mvc.Testing
```

Ajoute également SQLite :

```bash id="r4rhz9"
dotnet add \
    MiniHelpDesk.IntegrationTests/MiniHelpDesk.IntegrationTests.csproj \
    package Microsoft.EntityFrameworkCore.Sqlite
```

Puis les références :

```bash id="qsy7hj"
dotnet add \
    MiniHelpDesk.IntegrationTests/MiniHelpDesk.IntegrationTests.csproj \
    reference \
    MiniHelpDesk/MiniHelpDesk.csproj
```

```bash id="uqou6x"
dotnet add \
    MiniHelpDesk.IntegrationTests/MiniHelpDesk.IntegrationTests.csproj \
    reference \
    MiniHelpDesk.Shared/MiniHelpDesk.Shared.csproj
```

Supprime le fichier `UnitTest1.cs`.

---

# 33. Exposer la classe `Program`

Notre `Program.cs` utilise des instructions de niveau supérieur.

La classe `Program` générée est donc implicite.

`WebApplicationFactory<Program>` doit pouvoir y accéder depuis le projet de tests.

Ajoute tout à la fin du `Program.cs` serveur, après :

```csharp id="2ce2rg"
app.Run();
```

cette déclaration :

```csharp id="pk89fs"
public partial class Program
{
}
```

ASP.NET Core recommande notamment cette technique pour exposer le point d’entrée aux tests d’intégration utilisant `WebApplicationFactory`.

Cette classe partielle ne modifie pas le démarrage normal de l’application.

---

# 34. Créer une authentification de test

Nos endpoints exigent une identité.

Nous ne voulons pas que chaque test remplisse le formulaire de démonstration et manipule de vrais cookies.

Le serveur de test utilisera un schéma d’authentification contrôlé par un en-tête :

```text id="rqobki"
X-Test-User: alice
```

Crée :

```text id="4btjr0"
MiniHelpDesk.IntegrationTests/Infrastructure/TestAuthHandler.cs
```

Ajoute :

```csharp id="ry4k0m"
using System.Security.Claims;
using System.Text.Encodings.Web;

using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Options;

namespace MiniHelpDesk.IntegrationTests.Infrastructure;

internal sealed class TestAuthHandler
    : AuthenticationHandler<
        AuthenticationSchemeOptions>
{
    public const string Scheme =
        "Test";

    public const string HeaderName =
        "X-Test-User";

    public TestAuthHandler(
        IOptionsMonitor<
            AuthenticationSchemeOptions>
                options,
        ILoggerFactory logger,
        UrlEncoder encoder)
        : base(
            options,
            logger,
            encoder)
    {
    }

    protected override Task<
        AuthenticateResult>
        HandleAuthenticateAsync()
    {
        var key =
            Request.Headers[
                HeaderName]
                .ToString();

        if (string.IsNullOrWhiteSpace(
            key))
        {
            return Task.FromResult(
                AuthenticateResult
                    .NoResult());
        }

        var profile = key switch
        {
            "alice" => new
            {
                Id = "user-alice",
                Name = "Alice Martin",
                Role = "User"
            },

            "bob" => new
            {
                Id = "user-bob",
                Name = "Bob Durand",
                Role = "User"
            },

            "anne" => new
            {
                Id = "agent-anne",
                Name = "Anne Bernard",
                Role = "Agent"
            },

            _ => null
        };

        if (profile is null)
        {
            return Task.FromResult(
                AuthenticateResult.Fail(
                    "Profil de test inconnu."));
        }

        var claims =
            new List<Claim>
            {
                new(
                    ClaimTypes.NameIdentifier,
                    profile.Id),

                new(
                    ClaimTypes.Name,
                    profile.Name),

                new(
                    ClaimTypes.Role,
                    profile.Role)
            };

        var identity =
            new ClaimsIdentity(
                claims,
                Scheme);

        var principal =
            new ClaimsPrincipal(
                identity);

        var ticket =
            new AuthenticationTicket(
                principal,
                Scheme);

        return Task.FromResult(
            AuthenticateResult.Success(
                ticket));
    }
}
```

Cette authentification n’existe que dans le projet de tests.

Elle ne doit jamais être enregistrée dans la véritable application de production.

---

# 35. Créer la factory de l’application

Crée :

```text id="63c4ho"
MiniHelpDesk.IntegrationTests/Infrastructure/MiniHelpDeskWebApplicationFactory.cs
```

Ajoute :

```csharp id="ld46uv"
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection.Extensions;

using MiniHelpDesk.Data;
using MiniHelpDesk.Models;
using MiniHelpDesk.Shared.Models;

namespace MiniHelpDesk.IntegrationTests.Infrastructure;

public sealed class
    MiniHelpDeskWebApplicationFactory
    : WebApplicationFactory<Program>
{
    private readonly SqliteConnection
        connection;

    public MiniHelpDeskWebApplicationFactory()
    {
        connection =
            new SqliteConnection(
                "Data Source=:memory:");

        connection.Open();
    }

    protected override void ConfigureWebHost(
        IWebHostBuilder builder)
    {
        builder.UseEnvironment(
            "Testing");

        builder.ConfigureServices(
            services =>
            {
                services.RemoveAll<
                    IDbContextFactory<
                        HelpDeskDbContext>>();

                services.RemoveAll<
                    DbContextOptions<
                        HelpDeskDbContext>>();

                services.AddDbContextFactory<
                    HelpDeskDbContext>(
                    options =>
                        options.UseSqlite(
                            connection));

                services
                    .AddAuthentication(
                        options =>
                        {
                            options
                                .DefaultAuthenticateScheme =
                                    TestAuthHandler
                                        .Scheme;

                            options
                                .DefaultChallengeScheme =
                                    TestAuthHandler
                                        .Scheme;

                            options
                                .DefaultForbidScheme =
                                    TestAuthHandler
                                        .Scheme;
                        })
                    .AddScheme<
                        AuthenticationSchemeOptions,
                        TestAuthHandler>(
                        TestAuthHandler.Scheme,
                        _ =>
                        {
                        });
            });
    }

    public async Task ResetDatabaseAsync()
    {
        await using var scope =
            Services.CreateAsyncScope();

        var factory =
            scope.ServiceProvider
                .GetRequiredService<
                    IDbContextFactory<
                        HelpDeskDbContext>>();

        await using var database =
            await factory
                .CreateDbContextAsync();

        await database.Database
            .EnsureCreatedAsync();

        await database.Tickets
            .ExecuteDeleteAsync();

        database.Tickets.AddRange(
            new Ticket
            {
                Title =
                    "Ticket appartenant à Alice",
                Description =
                    "Description du ticket " +
                    "appartenant à Alice.",
                Priority =
                    TicketPriority.Normal,
                IsClosed = false,
                CreatedAtUtc =
                    DateTime.UtcNow,
                OwnerId =
                    "user-alice",
                OwnerName =
                    "Alice Martin"
            },

            new Ticket
            {
                Title =
                    "Ticket appartenant à Bob",
                Description =
                    "Description du ticket " +
                    "appartenant à Bob.",
                Priority =
                    TicketPriority.High,
                IsClosed = false,
                CreatedAtUtc =
                    DateTime.UtcNow,
                OwnerId =
                    "user-bob",
                OwnerName =
                    "Bob Durand"
            });

        await database
            .SaveChangesAsync();
    }

    protected override void Dispose(
        bool disposing)
    {
        base.Dispose(disposing);

        if (disposing)
        {
            connection.Dispose();
        }
    }
}
```

La factory remplace uniquement les dépendances extérieures dangereuses pour les tests :

* la base de production ;
* l’authentification par cookie.

Le reste du pipeline reste celui de l’application réelle.

---

# 36. Pourquoi utiliser SQLite et non une liste dans le test API ?

Nous voulons vérifier l’intégration réelle entre :

```text id="r5x631"
endpoint ;
service ;
requête EF Core ;
filtre OwnerId ;
sérialisation.
```

Une fausse liste ne vérifierait pas la traduction de la requête EF Core.

La base SQLite en mémoire apporte davantage de fidélité sans toucher au fichier de développement.

---

# 37. Tester l’accès anonyme

Crée :

```text id="dlgwto"
MiniHelpDesk.IntegrationTests/Api/TicketApiTests.cs
```

Ajoute :

```csharp id="w2t7y6"
using System.Net;
using System.Net.Http.Json;

using Microsoft.AspNetCore.Mvc.Testing;

using MiniHelpDesk.IntegrationTests.Infrastructure;
using MiniHelpDesk.Shared.Contracts;

namespace MiniHelpDesk.IntegrationTests.Api;

public sealed class TicketApiTests
    : IClassFixture<
        MiniHelpDeskWebApplicationFactory>
{
    private readonly
        MiniHelpDeskWebApplicationFactory
            factory;

    public TicketApiTests(
        MiniHelpDeskWebApplicationFactory
            factory)
    {
        this.factory = factory;
    }

    [Fact]
    public async Task
        GetTickets_AnonymousUser_ReturnsUnauthorized()
    {
        // Arrange
        await factory.ResetDatabaseAsync();

        using var client =
            factory.CreateClient(
                new WebApplicationFactoryClientOptions
                {
                    BaseAddress =
                        new Uri(
                            "https://localhost"),

                    AllowAutoRedirect = false
                });

        // Act
        using var response =
            await client.GetAsync(
                "/api/tickets/");

        // Assert
        Assert.Equal(
            HttpStatusCode.Unauthorized,
            response.StatusCode);
    }
}
```

Ce test traverse :

* le routage ;
* l’authentification ;
* `RequireAuthorization`.

Il vérifie qu’un visiteur sans identité ne reçoit pas les données.

---

# 38. Tester le filtrage d’Alice

Ajoute :

```csharp id="v7gpmf"
[Fact]
public async Task
    GetTickets_Alice_ReturnsOnlyAliceTickets()
{
    // Arrange
    await factory.ResetDatabaseAsync();

    using var client =
        factory.CreateClient(
            new WebApplicationFactoryClientOptions
            {
                BaseAddress =
                    new Uri(
                        "https://localhost"),

                AllowAutoRedirect = false
            });

    client.DefaultRequestHeaders.Add(
        TestAuthHandler.HeaderName,
        "alice");

    // Act
    using var response =
        await client.GetAsync(
            "/api/tickets/");

    // Assert
    response.EnsureSuccessStatusCode();

    var tickets =
        await response.Content
            .ReadFromJsonAsync<
                List<TicketDto>>();

    var ticket =
        Assert.Single(
            tickets!);

    Assert.Equal(
        "Ticket appartenant à Alice",
        ticket.Title);

    Assert.Equal(
        "Alice Martin",
        ticket.OwnerName);
}
```

Ce test vérifie une chaîne complète :

```text id="wxv5cn"
En-tête de test
        ↓
ClaimsPrincipal Alice
        ↓
TicketAccessContext
        ↓
filtre EF Core OwnerId
        ↓
TicketDto
        ↓
JSON
```

---

# 39. Tester le rôle Agent

Ajoute :

```csharp id="16iik8"
[Fact]
public async Task
    GetTickets_Agent_ReturnsEveryTicket()
{
    // Arrange
    await factory.ResetDatabaseAsync();

    using var client =
        factory.CreateClient(
            new WebApplicationFactoryClientOptions
            {
                BaseAddress =
                    new Uri(
                        "https://localhost"),

                AllowAutoRedirect = false
            });

    client.DefaultRequestHeaders.Add(
        TestAuthHandler.HeaderName,
        "anne");

    // Act
    var tickets =
        await client.GetFromJsonAsync<
            List<TicketDto>>(
                "/api/tickets/");

    // Assert
    Assert.NotNull(tickets);

    Assert.Equal(
        2,
        tickets.Count);
}
```

Nous avons maintenant trois scénarios API importants :

```text id="3cgbgk"
Anonyme
→ 401

Alice
→ uniquement ses tickets

Agent
→ tous les tickets
```

---

# 40. Pourquoi ne testons-nous pas encore le `POST` de l’API ?

Nos endpoints de modification exigent un jeton antiforgery en plus de l’authentification.

Nous pourrions écrire un test qui :

1. charge une page ;
2. récupère les cookies antiforgery ;
3. extrait ou obtient le jeton de requête ;
4. se connecte ;
5. transmet le jeton dans l’en-tête ;
6. envoie le JSON.

Ce test serait utile, mais il introduirait plusieurs mécanismes supplémentaires dans un chapitre déjà dense.

Nous ne désactivons pas l’antiforgery uniquement pour rendre le test facile.

Cela créerait un test vert pour un pipeline différent du pipeline sécurisé réel.

Nous commencerons par les endpoints `GET`, puis nous ajouterons les parcours antiforgery aux tests HTTP lors du chapitre consacré au durcissement de sécurité.

---

# 41. Exécuter tous les tests

Depuis le dossier de solution :

```bash id="t2l3hz"
dotnet test MiniHelpDesk.sln
```

`dotnet test` compile les projets de tests, découvre les tests et les exécute avec la plateforme configurée. Avec le SDK .NET 10, VSTest reste le runner par défaut, tandis que Microsoft Testing Platform peut être activé explicitement.

Tu dois obtenir un résultat proche de :

```text id="gmgdxh"
Passed!  - Failed: 0
```

---

# 42. Exécuter seulement une catégorie de tests

Pour exécuter un projet précis :

```bash id="hvo0gm"
dotnet test \
    MiniHelpDesk.Tests/MiniHelpDesk.Tests.csproj
```

Pour les tests d’intégration :

```bash id="8q7cl5"
dotnet test \
    MiniHelpDesk.IntegrationTests/MiniHelpDesk.IntegrationTests.csproj
```

Pour filtrer selon le nom :

```bash id="t3rulz"
dotnet test \
    --filter \
    "FullyQualifiedName~TicketCardTests"
```

Cela accélère le cycle lorsqu’on travaille sur une zone précise.

---

# 43. Collecter la couverture de code

La couverture de code mesure quelles lignes, branches ou méthodes ont été exécutées pendant les tests.

Elle ne mesure pas automatiquement la qualité des tests.

Un test peut exécuter une ligne sans vérifier correctement son résultat.

Mais la couverture aide à repérer les zones jamais exercées.

Le modèle xUnit intègre généralement `coverlet.collector`. Nous pouvons exécuter :

```bash id="wkdp63"
dotnet test MiniHelpDesk.sln \
    --collect:"XPlat Code Coverage"
```

Un fichier :

```text id="oc72br"
coverage.cobertura.xml
```

est alors produit sous `TestResults`.

La commande `XPlat Code Coverage` et le format Cobertura sont documentés par .NET pour la collecte multiplateforme avec Coverlet.

---

# 44. Une couverture de 100 % ne garantit rien

Imaginons :

```csharp id="4ks71p"
var result =
    await service.CloseAsync(
        ticketId,
        alice);
```

Un test appelle cette ligne, mais ne vérifie pas `result`.

La ligne est couverte.

Pourtant, le test ne détectera pas nécessairement que la méthode renvoie une mauvaise valeur.

La couverture répond à :

> Ce code a-t-il été exécuté ?

Elle ne répond pas à :

> Le comportement a-t-il été correctement vérifié ?

Nous cherchons donc :

```text id="809pj3"
une couverture raisonnable
+
des assertions pertinentes
+
des scénarios métier importants.
```

---

# 45. Les qualités d’un bon test

## Il est déterministe

Le même code doit produire le même résultat.

Évite de dépendre :

* de l’heure locale exacte ;
* d’un service Internet ;
* de l’ordre d’exécution des tests ;
* de données créées par un autre test.

---

## Il est isolé

Un test prépare ses propres données.

Il ne suppose pas qu’un autre test a déjà créé Alice.

---

## Il est lisible

Le test doit expliquer la règle métier.

```csharp id="abiz73"
CloseAsync_TicketOwnedByAnotherUser_ReturnsForbidden
```

est presque une phrase de documentation.

---

## Il est rapide

Les développeurs doivent pouvoir exécuter régulièrement les tests.

Une suite prenant quarante minutes ne sera pas lancée après chaque petite modification.

---

## Il teste un comportement, pas une implémentation accidentelle

Un test ne devrait pas échouer uniquement parce que nous avons renommé une méthode privée sans modifier le comportement visible.

---

# 46. Ce qu’il faut tester en priorité

Pour notre HelpDesk, les risques principaux se trouvent dans :

```text id="9a4m1q"
l’autorisation ;

la propriété des tickets ;

la création et la persistance ;

les codes HTTP ;

les formulaires ;

les callbacks ;

le temps réel ;

la séparation utilisateur/agent.
```

Voici une liste de prochains scénarios pertinents :

```text id="0v46y9"
Un agent peut fermer le ticket de Bob.

Alice peut fermer son propre ticket.

Une suppression réussie publie une notification.

Une ressource absente renvoie NotFound.

Un formulaire invalide n’appelle pas CreateAsync.

Une erreur du client affiche un message sûr.

La destruction de Tickets désabonne le temps réel.

L’API refuse un POST sans jeton antiforgery.

L’API accepte un POST authentifié avec un jeton valide.

Bob reçoit 403 lorsqu’il modifie un ticket d’Alice.
```

Nous n’avons pas besoin d’écrire cent tests le premier jour.

Nous protégeons d’abord les règles dont la rupture serait la plus grave.

---

# 47. Ne pas tester le framework à notre place

Il est inutile d’écrire un test uniquement pour prouver que :

```text id="raodze"
List<T>.Add ajoute un élément ;

String.Trim retire les espaces ;

EF Core sait exécuter SaveChangesAsync ;

Blazor sait appeler un EventCallback.
```

Ces bibliothèques possèdent déjà leurs propres tests.

Nous testons leur **utilisation dans notre application**.

Par exemple :

```text id="ajhz4w"
Le service attribue-t-il le propriétaire
avant SaveChangesAsync ?

Le composant transmet-il le bon ticket
dans EventCallback ?

L’API applique-t-elle RequireAuthorization ?
```

---

# 48. Ne pas utiliser `Task.Delay` pour attendre un composant

Ce test serait fragile :

```csharp id="uxkdow"
await Task.Delay(500);

Assert.Contains(
    "Ticket",
    component.Markup);
```

Sur une machine rapide, 500 millisecondes sont inutiles.

Sur une machine lente, elles peuvent être insuffisantes.

bUnit fournit :

```csharp id="2lvtmd"
WaitForState
WaitForAssertion
```

Ces méthodes réagissent aux nouveaux rendus et s’arrêtent dès que la condition attendue est satisfaite.

Nous attendons un état logique, pas une durée arbitraire.

---

# 49. Pourquoi les tests nous ont forcés à améliorer l’architecture

Notre application est testable parce qu’elle dépend d’abstractions :

```text id="bfelac"
ITicketClient
ITicketService
ITicketRealtimeClient
ITicketChangePublisher
IDbContextFactory
```

Nous pouvons remplacer chaque dépendance par une version de test.

Si `Tickets.razor` créait directement :

```csharp id="oi7u6v"
new HttpTicketClient(...)
```

le test devrait réellement démarrer un serveur HTTP.

Si `DatabaseTicketService` ouvrait directement :

```text id="u7v4hc"
minihelpdesk.db
```

chaque test risquerait de toucher la base locale.

L’injection de dépendances ne sert donc pas seulement à organiser le code.

Elle permet aussi de contrôler l’environnement des tests.

---

# 50. La structure finale des projets

```text id="65e87s"
MiniHelpDesk.sln
│
├── MiniHelpDesk
│   Serveur, API, EF Core
│
├── MiniHelpDesk.Client
│   Composants Blazor et clients WebAssembly
│
├── MiniHelpDesk.Shared
│   Contrats partagés
│
├── MiniHelpDesk.Tests
│   Tests du service et des composants
│
└── MiniHelpDesk.IntegrationTests
    Tests HTTP de l’application complète
```

Dans `MiniHelpDesk.Tests` :

```text id="njfruv"
Infrastructure
├── SqliteTestDatabase
└── TestDbContextFactory

Fakes
├── FakeTicketChangePublisher
├── FakeTicketClient
└── FakeTicketRealtimeClient

Services
└── DatabaseTicketServiceTests

Components
├── TicketCardTests
└── TicketsPageTests
```

Dans `MiniHelpDesk.IntegrationTests` :

```text id="chn902"
Infrastructure
├── TestAuthHandler
└── MiniHelpDeskWebApplicationFactory

Api
└── TicketApiTests
```

---

# 51. Le trajet d’un test de composant

![Comparaison d’un test bUnit et d’un test API](ressources/bunit-vs-test-integration-api.png)

```text id="21s3gj"
Test xUnit
    ↓
BunitContext
    ↓
Tickets.razor
    ↓
FakeTicketClient
    ↓
Markup de test
    ↓
Assertions
```

Aucun navigateur.

Aucun serveur.

Aucune vraie base.

Ce test est rapide et ciblé.

---

# 52. Le trajet d’un test d’intégration

```text id="nygl6c"
Test xUnit
    ↓
WebApplicationFactory
    ↓
TestServer ASP.NET Core
    ↓
authentification de test
    ↓
TicketApi
    ↓
DatabaseTicketService
    ↓
SQLite en mémoire
    ↓
réponse JSON
    ↓
assertions
```

Le test est plus lent, mais il vérifie toute la chaîne HTTP.

---

# 53. Ce qu’il faut retenir

Un test automatisé prépare une situation, exécute une action et vérifie son résultat.

La structure habituelle est :

```text id="n4p476"
Arrange
Act
Assert
```

Un test unitaire isole une petite unité de code.

Un test de composant vérifie le rendu et les interactions d’un composant Blazor.

Un test d’intégration vérifie la collaboration de plusieurs couches réelles.

bUnit permet de rendre des composants Blazor en mémoire, de rechercher leurs éléments et de déclencher leurs événements.

Les dépendances des composants sont remplacées par des fakes enregistrés dans le conteneur de test.

Une base SQLite en mémoire permet de tester EF Core sans toucher à la base de développement.

`WebApplicationFactory<Program>` démarre l’application dans un serveur de test.

Une authentification de test permet de simuler Alice ou Anne sans affaiblir le mécanisme utilisé en production.

Les tests doivent être :

```text id="c2gi19"
indépendants ;
déterministes ;
lisibles ;
rapides ;
centrés sur un comportement.
```

La couverture de code indique ce qui a été exécuté, mais ne garantit pas la pertinence des assertions.

Enfin, les tests protègent particulièrement bien les règles qui ne sont pas toujours visibles dans l’interface :

```text id="xrdb8p"
autorisation ;
propriété ;
persistance ;
codes HTTP ;
désabonnements ;
gestion des erreurs.
```

La phrase essentielle du chapitre est :

> **Un bon test ne cherche pas à reproduire toute l’application : il construit le plus petit environnement capable de vérifier une règle importante, puis échoue clairement dès que cette règle est cassée.**
