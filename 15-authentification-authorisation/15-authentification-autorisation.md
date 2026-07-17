# Cours 15 — Authentification, autorisation et propriété des tickets

Notre base de données est maintenant partagée.

Lorsque plusieurs personnes ouvrent l’application, elles consultent toutes le même fichier SQLite :

```text
minihelpdesk.db
```

Pour le moment, l’application ne sait pourtant pas qui utilise le HelpDesk.

Elle ne peut pas répondre à des questions aussi élémentaires que :

```text
Qui vient de créer ce ticket ?

Cette personne a-t-elle le droit de le consulter ?

Peut-elle le supprimer ?

Est-elle une utilisatrice ordinaire ou une agente du support ?
```

Sans identité, tous les visiteurs sont traités de la même manière.

Nous allons donc ajouter trois mécanismes distincts :

```text
Authentification
→ déterminer qui est l’utilisateur

Autorisation
→ déterminer ce qu’il a le droit de faire

Contrôle de propriété
→ déterminer s’il possède le ticket concerné
```

ASP.NET Core distingue précisément ces deux premières notions : l’authentification établit l’identité de l’utilisateur, tandis que l’autorisation décide s’il peut accéder à une ressource.

---

# 1. Authentification et autorisation ne sont pas la même chose

![Authentification, autorisation, réponses 401 et 403](ressources/authentification-autorisation-401-403.png)

Imaginons qu’Alice arrive devant la porte du service informatique.

Le gardien lui demande une pièce d’identité.

Alice présente une preuve qui permet d’établir :

```text
Cette personne est Alice Martin.
```

C’est l’authentification.

Une fois son identité connue, Alice demande l’accès à la salle des serveurs.

Le système vérifie alors :

```text
Alice est bien identifiée,
mais possède-t-elle l’autorisation
d’entrer dans cette salle ?
```

C’est l’autorisation.

Elle peut donc être :

```text
authentifiée
mais
non autorisée pour une action précise.
```

Dans notre application :

```text
Alice est connectée.
→ authentifiée

Alice peut consulter ses propres tickets.
→ autorisée

Alice essaie de supprimer le ticket de Bob.
→ authentifiée, mais non autorisée
```

---

# 2. Les réponses HTTP 401 et 403

Ces deux situations correspondent à des réponses HTTP différentes.

## `401 Unauthorized`

Malgré son nom anglais un peu trompeur, le statut :

```text
401 Unauthorized
```

signifie généralement :

> Le client n’a pas fourni une identité authentifiée acceptable.

Par exemple, un visiteur anonyme appelle :

```text
GET /api/tickets
```

alors que l’endpoint exige une connexion.

L’API répond :

```text
401
```

## `403 Forbidden`

Le statut :

```text
403 Forbidden
```

signifie :

> L’utilisateur est authentifié, mais il ne possède pas le droit nécessaire.

Par exemple, Alice tente de fermer un ticket appartenant à Bob.

```text
Alice est connue
mais
la ressource ne lui appartient pas.
```

L’API répond :

```text
403
```

ASP.NET Core distingue l’action de challenge, utilisée pour un utilisateur non authentifié, de l’action forbid, utilisée pour un utilisateur authentifié mais insuffisamment autorisé.

---

# 3. La connexion que nous allons construire

![Flux de connexion par cookie dans Blazor](ressources/flux-connexion-cookie.png)

Une véritable application utiliserait généralement :

```text
ASP.NET Core Identity ;

Microsoft Entra ID ;

un fournisseur OpenID Connect ;

un annuaire d’entreprise ;

une authentification multifacteur.
```

Ces systèmes gèrent notamment :

```text
les mots de passe hachés ;

la récupération de compte ;

le verrouillage après plusieurs échecs ;

la confirmation des adresses électroniques ;

les jetons de sécurité ;

l’authentification multifacteur.
```

Nous ne voulons pas introduire toutes ces notions en même temps.

Nous allons donc créer trois profils de démonstration :

```text
Alice Martin
→ utilisatrice ordinaire

Bob Durand
→ utilisateur ordinaire

Anne Bernard
→ agente du support
```

La page de connexion permettra de choisir l’un de ces profils.

**Aucun mot de passe ne sera vérifié.**

N’importe quel visiteur pourra choisir n’importe quel profil. Ce mécanisme sert uniquement à apprendre le fonctionnement de l’authentification ASP.NET Core.

Il ne doit jamais être présenté comme une authentification de production.

La documentation officielle utilise elle-même des comptes codés en dur dans certains exemples consacrés à l’authentification par cookie, tout en précisant qu’une application réelle doit vérifier les utilisateurs dans un véritable stockage d’identités.

---

# 4. Comment fonctionnera la connexion ?

Lorsque l’utilisateur sélectionnera Alice, le navigateur enverra un formulaire au serveur.

```text
Navigateur
    ↓ POST /account/login
Serveur
    ↓ reconnaît le profil Alice
Crée une identité avec des claims
    ↓
Crée un cookie d’authentification
    ↓
Navigateur conserve le cookie
```

Lors des requêtes suivantes, le navigateur renverra automatiquement ce cookie au même site.

```text
Navigateur
    ↓ Cookie MiniHelpDesk.Auth
Serveur
    ↓ déchiffre et vérifie le cookie
Reconstruit l’identité d’Alice
```

Le cookie d’authentification ASP.NET Core contient une représentation protégée de l’identité et des claims de l’utilisateur. `SignInAsync` crée ce cookie et l’ajoute à la réponse HTTP actuelle.

---

# 5. Qu’est-ce qu’un claim ?

Un **claim** est une information affirmée à propos d’une identité.

Il s’agit essentiellement d’une paire :

```text
type
+
valeur
```

Exemples :

```text
NameIdentifier = user-alice

Name = Alice Martin

Role = User
```

Nous pouvons les lire ainsi :

```text
L’identifiant stable de cette personne
est user-alice.

Son nom d’affichage
est Alice Martin.

Son rôle dans cette application
est User.
```

Un claim décrit principalement ce qu’est le sujet. L’application peut ensuite examiner ces claims afin de prendre des décisions d’autorisation.

---

# 6. `ClaimsIdentity` et `ClaimsPrincipal`

ASP.NET Core organise les claims dans une identité :

```text
ClaimsIdentity
├── NameIdentifier
├── Name
└── Role
```

Une ou plusieurs identités sont ensuite regroupées dans un :

```text
ClaimsPrincipal
```

Nous pouvons simplifier ainsi :

```text
Claim
→ une information

ClaimsIdentity
→ un ensemble d’informations formant une identité

ClaimsPrincipal
→ l’utilisateur représenté dans l’application
```

Dans les endpoints HTTP, l’utilisateur courant est accessible à travers :

```csharp
HttpContext.User
```

Cette propriété est un `ClaimsPrincipal`.

---

# 7. Créer le dossier de sécurité

À la racine du projet, crée :

```text
Security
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
├── Security
├── Services
└── Program.cs
```

---

# 8. Déclarer les rôles

Crée :

```text
Security/AppRoles.cs
```

Ajoute :

```csharp
namespace MiniHelpDesk.Security;

public static class AppRoles
{
    public const string User = "User";

    public const string Agent = "Agent";
}
```

Nous évitons ainsi d’écrire des chaînes libres partout :

```csharp
"Agent"
```

Nous utiliserons :

```csharp
AppRoles.Agent
```

Une faute comme :

```csharp
"Agnet"
```

devient moins probable.

Les rôles sont représentés par des claims particuliers, et ASP.NET Core permet notamment de les tester avec `ClaimsPrincipal.IsInRole`.

---

# 9. Créer les utilisateurs de démonstration

Crée :

```text
Security/DemoUsers.cs
```

Ajoute :

```csharp
namespace MiniHelpDesk.Security;

public sealed record DemoUserAccount(
    string Key,
    string Id,
    string DisplayName,
    string Role);

public static class DemoUsers
{
    private static readonly IReadOnlyList<
        DemoUserAccount> accounts =
    [
        new DemoUserAccount(
            Key: "alice",
            Id: "user-alice",
            DisplayName: "Alice Martin",
            Role: AppRoles.User),

        new DemoUserAccount(
            Key: "bob",
            Id: "user-bob",
            DisplayName: "Bob Durand",
            Role: AppRoles.User),

        new DemoUserAccount(
            Key: "anne",
            Id: "agent-anne",
            DisplayName: "Anne Bernard",
            Role: AppRoles.Agent)
    ];

    public static IReadOnlyList<
        DemoUserAccount> All
        => accounts;

    public static bool TryGet(
        string key,
        out DemoUserAccount? account)
    {
        foreach (var candidate in accounts)
        {
            if (string.Equals(
                candidate.Key,
                key,
                StringComparison.OrdinalIgnoreCase))
            {
                account = candidate;
                return true;
            }
        }

        account = null;
        return false;
    }
}
```

Un `record` est un type C# particulièrement adapté aux petites données descriptives.

Chaque compte possède :

```text
Key
→ valeur utilisée par le formulaire

Id
→ identifiant stable utilisé par la base

DisplayName
→ nom présenté dans l’interface

Role
→ User ou Agent
```

---

# 10. Les données du formulaire de connexion

Crée :

```text
Security/DemoLoginRequest.cs
```

Ajoute :

```csharp
namespace MiniHelpDesk.Security;

public sealed class DemoLoginRequest
{
    public string UserKey { get; set; } = "";

    public string? ReturnUrl { get; set; }
}
```

Crée également :

```text
Security/LogoutRequest.cs
```

avec :

```csharp
namespace MiniHelpDesk.Security;

public sealed class LogoutRequest
{
    public string? ReturnUrl { get; set; }
}
```

`ReturnUrl` représente la page vers laquelle l’utilisateur doit être renvoyé après la connexion ou la déconnexion.

---

# 11. Créer les endpoints de compte

Crée :

```text
Security/AccountEndpoints.cs
```

Ajoute :

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Mvc;

namespace MiniHelpDesk.Security;

public static class AccountEndpoints
{
    public static IEndpointRouteBuilder
        MapAccountEndpoints(
            this IEndpointRouteBuilder endpoints)
    {
        var group =
            endpoints.MapGroup("/account");

        group.MapPost(
                "/login",
                LoginAsync)
            .AllowAnonymous();

        group.MapPost(
                "/logout",
                LogoutAsync)
            .RequireAuthorization();

        return endpoints;
    }

    private static async Task<IResult> LoginAsync(
        [FromForm] DemoLoginRequest request,
        HttpContext httpContext)
    {
        if (!DemoUsers.TryGet(
            request.UserKey,
            out var account)
            || account is null)
        {
            return Results.LocalRedirect(
                "/login?error=invalid-user");
        }

        var claims = new List<Claim>
        {
            new(
                ClaimTypes.NameIdentifier,
                account.Id),

            new(
                ClaimTypes.Name,
                account.DisplayName),

            new(
                ClaimTypes.Role,
                account.Role)
        };

        var identity = new ClaimsIdentity(
            claims,
            CookieAuthenticationDefaults
                .AuthenticationScheme);

        var principal =
            new ClaimsPrincipal(identity);

        var properties =
            new AuthenticationProperties
            {
                IsPersistent = false,

                ExpiresUtc =
                    DateTimeOffset.UtcNow
                        .AddHours(8)
            };

        await httpContext.SignInAsync(
            CookieAuthenticationDefaults
                .AuthenticationScheme,
            principal,
            properties);

        return Results.LocalRedirect(
            GetSafeReturnUrl(
                request.ReturnUrl));
    }

    private static async Task<IResult> LogoutAsync(
        [FromForm] LogoutRequest request,
        HttpContext httpContext)
    {
        await httpContext.SignOutAsync(
            CookieAuthenticationDefaults
                .AuthenticationScheme);

        return Results.LocalRedirect(
            GetSafeReturnUrl(
                request.ReturnUrl,
                defaultUrl: "/"));
    }

    private static string GetSafeReturnUrl(
        string? returnUrl,
        string defaultUrl = "/tickets")
    {
        if (string.IsNullOrWhiteSpace(
            returnUrl))
        {
            return defaultUrl;
        }

        if (!returnUrl.StartsWith(
                '/',
                StringComparison.Ordinal)
            || returnUrl.StartsWith(
                "//",
                StringComparison.Ordinal))
        {
            return defaultUrl;
        }

        return returnUrl;
    }
}
```

---

# 12. Pourquoi utiliser une requête HTTP complète pour se connecter ?

Nous ne créons pas le cookie directement dans une méthode interactive de composant comme :

```csharp
private async Task LoginAsync()
{
    await HttpContext.SignInAsync(...);
}
```

Un cookie doit être ajouté aux en-têtes d’une réponse HTTP.

Or, après le démarrage d’un circuit Interactive Server, la réponse initiale a déjà été envoyée au navigateur.

Nous utilisons donc un véritable formulaire HTML qui déclenche :

```text
POST /account/login
```

Le serveur peut alors créer une nouvelle réponse HTTP contenant le cookie, puis rediriger le navigateur vers l’application.

```text
Page de connexion
    ↓ soumission HTTP complète
Endpoint de connexion
    ↓ crée le cookie
Redirection
    ↓
Nouveau chargement avec identité
```

---

# 13. Configurer l’authentification par cookie

Ouvre `Program.cs`.

Ajoute :

```csharp
using Microsoft.AspNetCore.Authentication.Cookies;
using MiniHelpDesk.Security;
```

Après la configuration des composants Razor, ajoute :

```csharp
builder.Services
    .AddAuthentication(
        CookieAuthenticationDefaults
            .AuthenticationScheme)
    .AddCookie(
        options =>
        {
            options.LoginPath =
                "/login";

            options.AccessDeniedPath =
                "/access-denied";

            options.Cookie.Name =
                "MiniHelpDesk.Auth";

            options.Cookie.HttpOnly =
                true;

            options.Cookie.SameSite =
                SameSiteMode.Lax;

            options.Cookie.SecurePolicy =
                CookieSecurePolicy.Always;

            options.ExpireTimeSpan =
                TimeSpan.FromHours(8);

            options.SlidingExpiration =
                true;
        });
```

Cette configuration indique que le mécanisme d’authentification principal utilise un cookie.

---

# 14. Les protections du cookie

Nous avons explicitement configuré :

```csharp
options.Cookie.HttpOnly = true;
```

Cela empêche le JavaScript ordinaire de lire directement le cookie.

Cette protection réduit les possibilités de vol du cookie par du code JavaScript injecté, même si elle ne supprime évidemment pas toutes les conséquences d’une faille XSS.

Nous utilisons également :

```csharp
CookieSecurePolicy.Always
```

Le navigateur n’envoie donc le cookie que par HTTPS.

Enfin :

```csharp
SameSiteMode.Lax
```

limite certains envois automatiques du cookie depuis un autre site.

Ces protections sont importantes, mais elles ne remplacent pas la prévention CSRF pour les opérations sensibles.

---

# 15. Ajouter l’autorisation

Toujours dans `Program.cs`, ajoute :

```csharp
builder.Services.AddAuthorization(
    options =>
    {
        options.AddPolicy(
            "AgentOnly",
            policy =>
            {
                policy.RequireRole(
                    AppRoles.Agent);
            });
    });
```

Nous créons une politique appelée :

```text
AgentOnly
```

Elle exige le rôle :

```text
Agent
```

Une politique regroupe une ou plusieurs exigences d’autorisation. ASP.NET Core utilise ce modèle pour centraliser des règles plus riches qu’un simple contrôle de connexion.

---

# 16. Rendre l’état d’authentification disponible à Blazor

Ajoute :

```csharp
builder.Services
    .AddCascadingAuthenticationState();
```

Blazor pourra ainsi rendre l’identité courante disponible aux composants comme :

```text
AuthorizeView

AuthorizeRouteView

AuthenticationStateProvider
```

Les modèles Blazor sécurisés utilisent notamment `AddCascadingAuthenticationState` avec `AuthorizeRouteView` afin de distribuer l’état d’authentification dans l’arbre des composants.

---

# 17. L’ordre des middlewares

Après :

```csharp
app.UseHttpsRedirection();
```

ajoute :

```csharp
app.UseAuthentication();

app.UseAuthorization();

app.UseAntiforgery();
```

Supprime l’ancien appel isolé à `UseAntiforgery` s’il est encore situé avant ces deux middlewares.

L’ordre doit être :

```text
Authentication
        ↓
Authorization
        ↓
Antiforgery
        ↓
Endpoints
```

`UseAuthentication` reconstruit l’utilisateur courant.

`UseAuthorization` applique les règles d’accès.

`UseAntiforgery` doit être placé après l’authentification et l’autorisation lorsqu’il est configuré manuellement.

---

# 18. Mapper les endpoints de compte

Avant le mapping de l’API, ajoute :

```csharp
app.MapAccountEndpoints();
```

La fin du fichier devient :

```csharp
app.MapStaticAssets();

app.MapAccountEndpoints();

app.MapTicketApi();

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.Run();
```

---

# 19. Protéger les formulaires de connexion et de déconnexion

Nos endpoints utilisent :

```csharp
[FromForm]
```

ASP.NET Core sait donc qu’ils reçoivent des données de formulaire.

Les Minimal APIs qui acceptent des données de formulaire exigent par défaut une validation antiforgery dans les versions récentes d’ASP.NET Core. Le code de l’endpoint n’est pas exécuté si le jeton est absent ou invalide.

Nous devrons placer un jeton caché dans les formulaires :

```razor
<AntiforgeryToken />
```

Ce jeton aide à vérifier que la soumission provient réellement d’une page produite par notre application.

---

# 20. Créer la page de connexion

Dans :

```text
Components/Pages
```

crée :

```text
Login.razor
```

Ajoute :

```razor
@page "/login"

@attribute [AllowAnonymous]

<PageTitle>Connexion</PageTitle>

<h1>Connexion de démonstration</h1>

<p>
    Choisissez un profil pour comprendre
    les règles d’autorisation.
</p>

<p class="warning">
    Cette page ne vérifie aucun mot de passe.
    Elle est réservée à l’apprentissage.
</p>

@if (Error == "invalid-user")
{
    <p role="alert">
        Le profil demandé n’existe pas.
    </p>
}

<form
    method="post"
    action="/account/login"
    class="demo-accounts">

    <AntiforgeryToken />

    <input
        type="hidden"
        name="ReturnUrl"
        value="@ReturnUrl" />

    @foreach (
        var account in DemoUsers.All)
    {
        <button
            type="submit"
            name="UserKey"
            value="@account.Key">

            <strong>
                @account.DisplayName
            </strong>

            <span>
                @GetRoleLabel(
                    account.Role)
            </span>
        </button>
    }
</form>

@code {
    [SupplyParameterFromQuery]
    public string? ReturnUrl { get; set; }

    [SupplyParameterFromQuery(
        Name = "error")]
    public string? Error { get; set; }

    private static string GetRoleLabel(
        string role)
    {
        return role == AppRoles.Agent
            ? "Agente du support"
            : "Utilisateur";
    }
}
```

Ajoute au besoin dans `_Imports.razor` :

```razor
@using Microsoft.AspNetCore.Authorization
@using MiniHelpDesk.Security
```

---

# 21. Que se passe-t-il avec les trois boutons ?

Les trois boutons appartiennent au même formulaire.

Chaque bouton possède :

```razor
name="UserKey"
```

mais une valeur différente :

```text
alice
bob
anne
```

Lorsque l’utilisateur sélectionne Alice, le formulaire envoie notamment :

```text
UserKey=alice
```

Lorsque l’utilisateur sélectionne Anne :

```text
UserKey=anne
```

L’endpoint utilise cette clé pour retrouver le profil correspondant.

---

# 22. Créer la page d’accès refusé

Crée :

```text
Components/Pages/AccessDenied.razor
```

Ajoute :

```razor
@page "/access-denied"

@attribute [AllowAnonymous]

<PageTitle>Accès refusé</PageTitle>

<h1>Accès refusé</h1>

<p>
    Votre identité est connue,
    mais elle ne possède pas
    l’autorisation nécessaire.
</p>

<p>
    <a href="/">
        Revenir à l’accueil
    </a>
</p>
```

---

# 23. Protéger le routage Blazor

Ouvre :

```text
Components/Routes.razor
```

Le composant utilise probablement :

```razor
<RouteView ... />
```

Remplace-le par :

```razor
<Router
    AppAssembly="typeof(Program).Assembly">

    <Found Context="routeData">
        <AuthorizeRouteView
            RouteData="routeData"
            DefaultLayout="
                typeof(Layout.MainLayout)">

            <Authorizing>
                <p>
                    Vérification de votre identité…
                </p>
            </Authorizing>

            <NotAuthorized>
                <section role="alert">
                    <h1>
                        Connexion nécessaire
                    </h1>

                    <p>
                        Vous devez vous connecter
                        pour consulter cette page.
                    </p>

                    <a
                        href="/login?returnUrl=@Uri.EscapeDataString(
                            Navigation.ToBaseRelativePath(
                                Navigation.Uri)
                                .Insert(0, "/"))">

                        Se connecter
                    </a>
                </section>
            </NotAuthorized>
        </AuthorizeRouteView>

        <FocusOnNavigate
            RouteData="routeData"
            Selector="h1" />
    </Found>
</Router>

@code {
    [Inject]
    private NavigationManager Navigation
    {
        get;
        set;
    } = default!;
}
```

`AuthorizeRouteView` combine le routage et la vérification d’autorisation : il affiche la page demandée seulement lorsque l’utilisateur satisfait aux règles portées par cette page.

---

# 24. Protéger la page des tickets

En haut de `Tickets.razor`, ajoute :

```razor
@attribute [Authorize]
```

Le début du fichier devient :

```razor
@page "/tickets"

@attribute [Authorize]

@inject ITicketClient TicketClient
@inject ILogger<Tickets> Logger
```

La page d’accueil peut rester anonyme.

La page `/tickets` exige maintenant une identité authentifiée.

---

# 25. Afficher l’identité dans le menu

Ouvre :

```text
Components/Layout/NavMenu.razor
```

Ajoute une section utilisant `AuthorizeView` :

```razor
<AuthorizeView>
    <Authorized Context="authState">
        <div class="current-user">
            <span>
                Connecté :
                <strong>
                    @authState.User
                        .Identity?.Name
                </strong>
            </span>

            @if (
                authState.User.IsInRole(
                    AppRoles.Agent))
            {
                <span class="role-badge">
                    Agent
                </span>
            }

            <form
                method="post"
                action="/account/logout">

                <AntiforgeryToken />

                <input
                    type="hidden"
                    name="ReturnUrl"
                    value="/" />

                <button type="submit">
                    Se déconnecter
                </button>
            </form>
        </div>
    </Authorized>

    <NotAuthorized>
        <NavLink
            class="nav-link"
            href="login">

            Se connecter
        </NavLink>
    </NotAuthorized>
</AuthorizeView>
```

`AuthorizeView` adapte l’affichage en fonction de l’identité courante.

Il ne protège toutefois pas à lui seul une opération serveur.

Masquer un bouton ne suffit jamais à interdire une requête. L’API et le service doivent toujours refaire les vérifications.

---

# 26. Ajouter un propriétaire aux tickets

Ouvre :

```text
Models/Ticket.cs
```

Ajoute :

```csharp
public string OwnerId { get; set; } = "";

public string OwnerName { get; set; } = "";
```

La classe devient conceptuellement :

```text
Ticket
├── Id
├── Title
├── Description
├── Priority
├── IsClosed
├── CreatedAtUtc
├── OwnerId
└── OwnerName
```

`OwnerId` est l’identifiant stable utilisé pour les contrôles.

`OwnerName` est la valeur lisible affichée dans l’interface.

Nous ne devons pas effectuer une vérification de propriété en comparant seulement le nom visible.

Deux personnes pourraient partager le même nom, et un nom peut changer.

---

# 27. Configurer les nouvelles colonnes

Dans `HelpDeskDbContext.OnModelCreating`, ajoute :

```csharp
ticket.Property(item => item.OwnerId)
    .IsRequired()
    .HasMaxLength(100);

ticket.Property(item => item.OwnerName)
    .IsRequired()
    .HasMaxLength(200);
```

---

# 28. Modifier l’amorçage

Dans `HelpDeskDatabaseSeeder`, attribue le premier ticket à Alice :

```csharp
OwnerId = "user-alice",
OwnerName = "Alice Martin",
```

Attribue le second à Bob :

```csharp
OwnerId = "user-bob",
OwnerName = "Bob Durand",
```

Exemple :

```csharp
new Ticket
{
    Title = "Imprimante bloquée",
    Description =
        "L’imprimante du deuxième étage " +
        "ne répond plus.",
    Priority = TicketPriority.Normal,
    IsClosed = false,
    CreatedAtUtc = DateTime.UtcNow,
    OwnerId = "user-alice",
    OwnerName = "Alice Martin"
}
```

---

# 29. Créer la migration de propriété

Exécute :

```bash
dotnet ef migrations add AddTicketOwnership
```

La migration générée ajoutera probablement les colonnes avec une valeur par défaut vide pour les lignes existantes.

Dans la méthode `Up`, après les deux `AddColumn`, ajoute :

```csharp
migrationBuilder.Sql(
    """
    UPDATE Tickets
    SET
        OwnerId = 'user-alice',
        OwnerName = 'Alice Martin';
    """);

migrationBuilder.Sql(
    """
    UPDATE Tickets
    SET
        OwnerId = 'user-bob',
        OwnerName = 'Bob Durand'
    WHERE Id = 2;
    """);
```

Cette étape est une **migration de données**.

Elle ne modifie pas seulement la structure de la table ; elle attribue également une valeur cohérente aux anciennes lignes.

Applique ensuite la migration :

```bash
dotnet ef database update
```

---

# 30. Modifier le DTO

Ouvre :

```text
Contracts/TicketDto.cs
```

Ajoute :

```csharp
public string OwnerName { get; set; } = "";
```

Nous choisissons de ne pas renvoyer `OwnerId` à l’interface pour le moment.

L’identifiant interne reste utilisé par le serveur pour les vérifications.

L’interface a seulement besoin du nom d’affichage.

Dans le mapping `ToDto`, ajoute :

```csharp
OwnerName = ticket.OwnerName
```

---

# 31. Afficher le propriétaire dans la carte

Dans `TicketCard.razor`, ajoute :

```razor
<p class="ticket-owner">
    <strong>Demandeur :</strong>
    @Ticket.OwnerName
</p>
```

La carte peut maintenant afficher :

```text
Demandeur : Alice Martin
```

Ajoute éventuellement dans `TicketCard.razor.css` :

```css
.ticket-owner {
    margin-bottom: 0.5rem;
}
```

---

# 32. Représenter l’utilisateur courant pour le service

Crée :

```text
Security/TicketAccessContext.cs
```

Ajoute :

```csharp
namespace MiniHelpDesk.Security;

public sealed record TicketAccessContext(
    string UserId,
    string DisplayName,
    bool CanManageAll);
```

Cette classe contient uniquement les informations nécessaires au service de tickets.

```text
UserId
→ identité stable

DisplayName
→ nom à enregistrer sur les nouveaux tickets

CanManageAll
→ l’utilisateur est-il agent ?
```

Le service n’a ainsi pas besoin de dépendre directement de tout `ClaimsPrincipal`.

---

# 33. Transformer l’utilisateur en contexte d’accès

Crée :

```text
Security/ClaimsPrincipalExtensions.cs
```

Ajoute :

```csharp
using System.Security.Claims;

namespace MiniHelpDesk.Security;

public static class ClaimsPrincipalExtensions
{
    public static TicketAccessContext
        ToTicketAccessContext(
            this ClaimsPrincipal user)
    {
        if (user.Identity?.IsAuthenticated
            != true)
        {
            throw new InvalidOperationException(
                "L’utilisateur n’est pas authentifié.");
        }

        var userId =
            user.FindFirstValue(
                ClaimTypes.NameIdentifier)
            ?? throw new InvalidOperationException(
                "L’identité ne contient " +
                "aucun identifiant utilisateur.");

        var displayName =
            user.Identity.Name
            ?? userId;

        var canManageAll =
            user.IsInRole(
                AppRoles.Agent);

        return new TicketAccessContext(
            userId,
            displayName,
            canManageAll);
    }
}
```

---

# 34. Représenter le résultat d’une action protégée

Crée :

```text
Models/TicketOperationResult.cs
```

Ajoute :

```csharp
namespace MiniHelpDesk.Models;

public enum TicketOperationResult
{
    Succeeded,
    NotFound,
    Forbidden
}
```

Nous devons maintenant distinguer trois situations :

```text
Succeeded
→ le ticket a été modifié

NotFound
→ le ticket n’existe pas

Forbidden
→ le ticket existe,
  mais l’utilisateur ne peut pas le modifier
```

Un simple booléen ne suffisait plus.

---

# 35. Modifier le contrat du service

Ouvre `ITicketService.cs`.

Remplace son contenu par :

```csharp
using MiniHelpDesk.Models;
using MiniHelpDesk.Security;

namespace MiniHelpDesk.Services;

public interface ITicketService
{
    Task<IReadOnlyList<Ticket>>
        GetVisibleAsync(
            TicketAccessContext access,
            CancellationToken cancellationToken =
                default);

    Task<Ticket> CreateAsync(
        string title,
        string description,
        TicketPriority priority,
        TicketAccessContext access,
        CancellationToken cancellationToken =
            default);

    Task<TicketOperationResult> CloseAsync(
        int ticketId,
        TicketAccessContext access,
        CancellationToken cancellationToken =
            default);

    Task<TicketOperationResult> ReopenAsync(
        int ticketId,
        TicketAccessContext access,
        CancellationToken cancellationToken =
            default);

    Task<TicketOperationResult> DeleteAsync(
        int ticketId,
        TicketAccessContext access,
        CancellationToken cancellationToken =
            default);
}
```

Chaque opération reçoit maintenant le contexte d’accès de l’utilisateur.

---

# 36. Utiliser une factory de `DbContext`

Nous allons également corriger une subtilité importante.

Une portée DI Interactive Server peut durer pendant tout le circuit de l’utilisateur, alors qu’un `DbContext` doit rester une unité de travail courte et n’est pas thread-safe. Microsoft recommande une factory ou un contexte par opération lorsque des services utilisés par des composants Blazor serveur accèdent à EF Core.

Dans `Program.cs`, remplace :

```csharp
builder.Services.AddDbContext<
    HelpDeskDbContext>(...);
```

par :

```csharp
builder.Services.AddDbContextFactory<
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

Chaque méthode du service créera son propre contexte, l’utilisera, puis le détruira.

---

# 37. Modifier `DatabaseTicketService`

Le constructeur devient :

```csharp
private readonly IDbContextFactory<
    HelpDeskDbContext> contextFactory;

private readonly ILogger<
    DatabaseTicketService> logger;

public DatabaseTicketService(
    IDbContextFactory<
        HelpDeskDbContext> contextFactory,
    ILogger<DatabaseTicketService> logger)
{
    this.contextFactory =
        contextFactory;

    this.logger = logger;
}
```

Le service ne conserve plus un `DbContext` pendant toute sa durée de vie.

---

# 38. Charger les tickets visibles

La méthode de lecture devient :

```csharp
public async Task<IReadOnlyList<Ticket>>
    GetVisibleAsync(
        TicketAccessContext access,
        CancellationToken cancellationToken =
            default)
{
    await using var database =
        await contextFactory
            .CreateDbContextAsync(
                cancellationToken);

    IQueryable<Ticket> query =
        database.Tickets
            .AsNoTracking();

    if (!access.CanManageAll)
    {
        query = query.Where(
            ticket =>
                ticket.OwnerId ==
                access.UserId);
    }

    var tickets =
        await query
            .OrderBy(ticket => ticket.Id)
            .ToListAsync(
                cancellationToken);

    logger.LogInformation(
        "Utilisateur {UserId} : " +
        "lecture de {TicketCount} tickets.",
        access.UserId,
        tickets.Count);

    return tickets;
}
```

Pour un utilisateur ordinaire, EF Core ajoute une condition équivalente à :

```sql
WHERE OwnerId = 'user-alice'
```

Pour une agente, cette condition n’est pas ajoutée.

```text
Alice
→ voit uniquement ses tickets

Bob
→ voit uniquement ses tickets

Anne, agente
→ voit tous les tickets
```

---

# 39. Assigner le propriétaire pendant la création

La création devient :

```csharp
public async Task<Ticket> CreateAsync(
    string title,
    string description,
    TicketPriority priority,
    TicketAccessContext access,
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
        IsClosed = false,
        CreatedAtUtc = DateTime.UtcNow,
        OwnerId = access.UserId,
        OwnerName = access.DisplayName
    };

    await using var database =
        await contextFactory
            .CreateDbContextAsync(
                cancellationToken);

    database.Tickets.Add(ticket);

    await database.SaveChangesAsync(
        cancellationToken);

    return ticket;
}
```

Le client ne choisit jamais :

```text
OwnerId
OwnerName
```

Ces valeurs proviennent de l’identité authentifiée du serveur.

Cela empêche un client d’envoyer :

```json
{
  "ownerId": "agent-anne"
}
```

pour attribuer arbitrairement son ticket à une autre personne.

---

# 40. Vérifier la propriété avant une modification

La fermeture devient :

```csharp
public async Task<TicketOperationResult>
    CloseAsync(
        int ticketId,
        TicketAccessContext access,
        CancellationToken cancellationToken =
            default)
{
    await using var database =
        await contextFactory
            .CreateDbContextAsync(
                cancellationToken);

    var ticket =
        await database.Tickets
            .SingleOrDefaultAsync(
                item => item.Id == ticketId,
                cancellationToken);

    if (ticket is null)
    {
        return TicketOperationResult.NotFound;
    }

    if (!CanManage(ticket, access))
    {
        return TicketOperationResult.Forbidden;
    }

    ticket.IsClosed = true;

    await database.SaveChangesAsync(
        cancellationToken);

    return TicketOperationResult.Succeeded;
}
```

Ajoute cette méthode :

```csharp
private static bool CanManage(
    Ticket ticket,
    TicketAccessContext access)
{
    return access.CanManageAll
        || ticket.OwnerId == access.UserId;
}
```

La règle peut se lire ainsi :

```text
L’utilisateur peut modifier le ticket si :

il est agent
OU
le ticket lui appartient.
```

---

# 41. Réouverture et suppression

La réouverture suit le même modèle :

```csharp
public async Task<TicketOperationResult>
    ReopenAsync(
        int ticketId,
        TicketAccessContext access,
        CancellationToken cancellationToken =
            default)
{
    await using var database =
        await contextFactory
            .CreateDbContextAsync(
                cancellationToken);

    var ticket =
        await database.Tickets
            .SingleOrDefaultAsync(
                item => item.Id == ticketId,
                cancellationToken);

    if (ticket is null)
    {
        return TicketOperationResult.NotFound;
    }

    if (!CanManage(ticket, access))
    {
        return TicketOperationResult.Forbidden;
    }

    ticket.IsClosed = false;

    await database.SaveChangesAsync(
        cancellationToken);

    return TicketOperationResult.Succeeded;
}
```

La suppression :

```csharp
public async Task<TicketOperationResult>
    DeleteAsync(
        int ticketId,
        TicketAccessContext access,
        CancellationToken cancellationToken =
            default)
{
    await using var database =
        await contextFactory
            .CreateDbContextAsync(
                cancellationToken);

    var ticket =
        await database.Tickets
            .SingleOrDefaultAsync(
                item => item.Id == ticketId,
                cancellationToken);

    if (ticket is null)
    {
        return TicketOperationResult.NotFound;
    }

    if (!CanManage(ticket, access))
    {
        return TicketOperationResult.Forbidden;
    }

    database.Tickets.Remove(ticket);

    await database.SaveChangesAsync(
        cancellationToken);

    return TicketOperationResult.Succeeded;
}
```

Cette vérification dépend du ticket réellement chargé. Il s’agit donc d’une forme d’autorisation basée sur une ressource. ASP.NET Core recommande justement une vérification impérative après le chargement lorsqu’une décision dépend de la ressource elle-même et pas seulement d’un rôle global.

---

# 42. Protéger toute l’API

Dans `TicketApi.MapTicketApi`, ajoute :

```csharp
var group = endpoints
    .MapGroup("/api/tickets")
    .WithTags("Tickets")
    .RequireAuthorization();
```

Tous les endpoints du groupe exigent maintenant un utilisateur authentifié.

Dans ASP.NET Core 10, les endpoints API connus protégés par cookie renvoient directement `401` ou `403`, plutôt que de rediriger vers une page HTML de connexion. Ce comportement est mieux adapté aux clients programmatiques.

---

# 43. Utiliser l’identité dans l’API

Ajoute un paramètre `ClaimsPrincipal` aux endpoints.

La lecture devient :

```csharp
private static async Task<IResult> GetAllAsync(
    ClaimsPrincipal user,
    ITicketService ticketService,
    CancellationToken cancellationToken)
{
    var access =
        user.ToTicketAccessContext();

    var tickets =
        await ticketService
            .GetVisibleAsync(
                access,
                cancellationToken);

    var response =
        new List<TicketDto>();

    foreach (var ticket in tickets)
    {
        response.Add(ToDto(ticket));
    }

    return Results.Ok(response);
}
```

La création devient :

```csharp
private static async Task<IResult> CreateAsync(
    CreateTicketRequest request,
    ClaimsPrincipal user,
    ITicketService ticketService,
    CancellationToken cancellationToken)
{
    var access =
        user.ToTicketAccessContext();

    var ticket =
        await ticketService.CreateAsync(
            request.Title,
            request.Description,
            request.Priority!.Value,
            access,
            cancellationToken);

    var response = ToDto(ticket);

    return Results.Created(
        $"/api/tickets/{response.Id}",
        response);
}
```

---

# 44. Transformer les résultats protégés en réponses HTTP

Ajoute :

```csharp
private static IResult ToHttpResult(
    TicketOperationResult result)
{
    return result switch
    {
        TicketOperationResult.Succeeded
            => Results.NoContent(),

        TicketOperationResult.NotFound
            => Results.NotFound(),

        TicketOperationResult.Forbidden
            => Results.Forbid(),

        _ => Results.StatusCode(
            StatusCodes
                .Status500InternalServerError)
    };
}
```

La fermeture devient :

```csharp
private static async Task<IResult> CloseAsync(
    int id,
    ClaimsPrincipal user,
    ITicketService ticketService,
    CancellationToken cancellationToken)
{
    var access =
        user.ToTicketAccessContext();

    var result =
        await ticketService.CloseAsync(
            id,
            access,
            cancellationToken);

    return ToHttpResult(result);
}
```

Même logique pour `ReopenAsync` et `DeleteAsync`.

---

# 45. Une subtilité de notre architecture actuelle

Dans le chapitre précédent, notre composant Interactive Server appelait sa propre API avec un `HttpClient` exécuté sur le serveur.

Mais un `HttpClient` serveur ne renvoie pas automatiquement le cookie du navigateur de l’utilisateur.

```text
Cookie présent dans le navigateur
        ≠
cookie automatiquement présent
dans un appel HTTP serveur
```

Une fois l’API protégée, cet appel recevrait donc un statut `401`.

Nous allons corriger l’architecture en introduisant une abstraction indépendante du mode de rendu :

```text
ITicketClient
```

En Interactive Server, son implémentation appellera directement le service avec l’identité du circuit.

Plus tard, en WebAssembly, une autre implémentation appellera l’API depuis le navigateur.

```text
Interactive Server
→ ServerTicketClient

Interactive WebAssembly
→ HttpTicketClient
```

C’est précisément le type de différence que notre future approche hybride devra gérer.

---

# 46. Renommer le contrat client

Renomme :

```text
ITicketApiClient.cs
```

en :

```text
ITicketClient.cs
```

Son contenu devient :

```csharp
using MiniHelpDesk.Contracts;
using MiniHelpDesk.Models;

namespace MiniHelpDesk.Clients;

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

---

# 47. Créer le client Interactive Server

Crée :

```text
Clients/ServerTicketClient.cs
```

Ajoute :

```csharp
using Microsoft.AspNetCore.Components.Authorization;
using MiniHelpDesk.Contracts;
using MiniHelpDesk.Models;
using MiniHelpDesk.Security;
using MiniHelpDesk.Services;

namespace MiniHelpDesk.Clients;

public sealed class ServerTicketClient
    : ITicketClient
{
    private readonly ITicketService ticketService;

    private readonly AuthenticationStateProvider
        authenticationStateProvider;

    public ServerTicketClient(
        ITicketService ticketService,
        AuthenticationStateProvider
            authenticationStateProvider)
    {
        this.ticketService =
            ticketService;

        this.authenticationStateProvider =
            authenticationStateProvider;
    }

    public async Task<IReadOnlyList<TicketDto>>
        GetAllAsync(
            CancellationToken cancellationToken =
                default)
    {
        var access =
            await GetAccessContextAsync();

        var tickets =
            await ticketService.GetVisibleAsync(
                access,
                cancellationToken);

        var response =
            new List<TicketDto>();

        foreach (var ticket in tickets)
        {
            response.Add(ToDto(ticket));
        }

        return response;
    }

    public async Task<TicketDto> CreateAsync(
        CreateTicketRequest request,
        CancellationToken cancellationToken =
            default)
    {
        var access =
            await GetAccessContextAsync();

        var ticket =
            await ticketService.CreateAsync(
                request.Title,
                request.Description,
                request.Priority!.Value,
                access,
                cancellationToken);

        return ToDto(ticket);
    }

    public async Task<TicketOperationResult>
        CloseAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        var access =
            await GetAccessContextAsync();

        return await ticketService.CloseAsync(
            ticketId,
            access,
            cancellationToken);
    }

    public async Task<TicketOperationResult>
        ReopenAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        var access =
            await GetAccessContextAsync();

        return await ticketService.ReopenAsync(
            ticketId,
            access,
            cancellationToken);
    }

    public async Task<TicketOperationResult>
        DeleteAsync(
            int ticketId,
            CancellationToken cancellationToken =
                default)
    {
        var access =
            await GetAccessContextAsync();

        return await ticketService.DeleteAsync(
            ticketId,
            access,
            cancellationToken);
    }

    private async Task<TicketAccessContext>
        GetAccessContextAsync()
    {
        var authenticationState =
            await authenticationStateProvider
                .GetAuthenticationStateAsync();

        return authenticationState.User
            .ToTicketAccessContext();
    }

    private static TicketDto ToDto(
        Ticket ticket)
    {
        return new TicketDto
        {
            Id = ticket.Id,
            Title = ticket.Title,
            Description = ticket.Description,
            Priority = ticket.Priority,
            IsClosed = ticket.IsClosed,
            OwnerName = ticket.OwnerName
        };
    }
}
```

`AuthenticationStateProvider` permet d’obtenir l’état d’authentification et le `ClaimsPrincipal` du circuit actuel.

---

# 48. Conserver le client HTTP pour WebAssembly

Renomme l’ancienne classe :

```text
TicketApiClient
```

en :

```text
HttpTicketClient
```

Elle implémente maintenant :

```csharp
ITicketClient
```

Ses actions doivent distinguer :

```text
204 → Succeeded
404 → NotFound
403 → Forbidden
```

Exemple :

```csharp
private static TicketOperationResult
    GetOperationResult(
        HttpResponseMessage response)
{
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
```

Nous ne l’enregistrons pas encore comme implémentation active.

Il servira lorsque le composant sera déplacé dans le projet `.Client`.

---

# 49. Enregistrer le client serveur

Dans `Program.cs`, remplace l’ancien enregistrement HTTP par :

```csharp
builder.Services.AddScoped<
    ITicketClient,
    ServerTicketClient>();
```

L’application Interactive Server utilise maintenant :

```text
ITicketClient
    ↓
ServerTicketClient
    ↓
ITicketService
```

L’API reste disponible et protégée pour les futurs clients HTTP.

---

# 50. Adapter la page

Dans `Tickets.razor`, utilise :

```razor
@inject ITicketClient TicketClient
```

Les méthodes utilisent maintenant :

```csharp
TicketClient.GetAllAsync()
TicketClient.CreateAsync()
TicketClient.CloseAsync()
```

Les actions doivent examiner le résultat :

```csharp
var result =
    await TicketClient.CloseAsync(
        ticket.Id);

notificationMessage =
    result switch
    {
        TicketOperationResult.Succeeded
            => $"Le ticket « {ticket.Title} » " +
               "a été fermé.",

        TicketOperationResult.NotFound
            => "Le ticket demandé est introuvable.",

        TicketOperationResult.Forbidden
            => "Vous n’avez pas le droit " +
               "de fermer ce ticket.",

        _ => "Une erreur inattendue " +
             "s’est produite."
    };
```

Même logique pour la réouverture et la suppression.

---

# 51. Tester avec Alice

Démarre l’application :

```bash
dotnet watch
```

Ouvre :

```text
/tickets
```

Comme tu n’es pas connecté, Blazor affiche le contenu `NotAuthorized`.

Sélectionne :

```text
Se connecter
```

Puis choisis :

```text
Alice Martin
```

Le navigateur envoie le formulaire, reçoit le cookie et recharge l’application.

Alice doit voir uniquement le ticket qui lui appartient :

```text
Imprimante bloquée
```

Elle peut créer un nouveau ticket.

Le service lui attribue automatiquement :

```text
OwnerId = user-alice
OwnerName = Alice Martin
```

---

# 52. Tester avec Bob

Déconnecte-toi puis sélectionne Bob.

Bob doit voir :

```text
Mot de passe oublié
```

Il ne doit pas voir le ticket d’Alice dans la liste.

Cette filtration ne se produit pas uniquement dans l’interface.

Elle est appliquée dans la requête EF Core :

```csharp
ticket.OwnerId == access.UserId
```

Même si Bob modifie son navigateur, le serveur ne lui renvoie pas les tickets d’Alice.

---

# 53. Tester avec l’agente

Déconnecte-toi puis sélectionne :

```text
Anne Bernard
```

Anne possède le rôle :

```text
Agent
```

La propriété :

```csharp
access.CanManageAll
```

vaut donc `true`.

La requête n’applique pas le filtre de propriétaire.

Anne voit les tickets d’Alice et de Bob.

Elle peut les fermer, les rouvrir ou les supprimer.

---

# 54. Tester un accès interdit

Connecte-toi comme Alice.

Dans les outils de développement du navigateur, tu peux envoyer une requête visant le ticket de Bob :

```javascript
await fetch(
    "/api/tickets/2/close",
    {
        method: "PUT"
    });
```

L’API connaît Alice grâce au cookie.

Elle trouve le ticket 2.

Mais :

```text
ticket.OwnerId = user-bob

access.UserId = user-alice

access.CanManageAll = false
```

La vérification échoue.

L’API répond :

```text
403 Forbidden
```

Cette situation illustre une vulnérabilité fréquente appelée IDOR lorsque le serveur se contente de recevoir un identifiant sans vérifier le droit d’accès à la ressource.

Notre API ne considère jamais que connaître l’identifiant suffit.

---

# 55. `AuthorizeView` ne protège pas le serveur

![Vérification serveur de l’autorisation et de la propriété](ressources/securite-action-ticket-serveur.png)

Imaginons que nous cachions le bouton de suppression pour les utilisateurs ordinaires :

```razor
<AuthorizeView Roles="Agent">
    <button>
        Supprimer
    </button>
</AuthorizeView>
```

L’interface serait plus restrictive.

Mais Alice pourrait toujours fabriquer manuellement :

```text
DELETE /api/tickets/2
```

C’est pourquoi nous conservons la véritable vérification dans :

```csharp
DatabaseTicketService.DeleteAsync
```

```text
AuthorizeView
→ améliore l’interface

RequireAuthorization
→ exige une identité

CanManage
→ protège la ressource réelle
```

La sécurité doit se trouver au niveau du serveur, pas seulement dans l’affichage.

---

# 56. Limites de notre connexion de démonstration

Notre mécanisme permet d’étudier :

```text
les cookies ;

les claims ;

les rôles ;

les pages protégées ;

les endpoints protégés ;

la propriété des ressources ;

les réponses 401 et 403.
```

Mais il ne vérifie aucune preuve secrète.

Il ne gère pas :

```text
les mots de passe ;

le hachage des mots de passe ;

les comptes enregistrés ;

les échecs de connexion ;

le verrouillage ;

la récupération de compte ;

la confirmation d’adresse ;

l’authentification multifacteur ;

un fournisseur d’identité externe.
```

Une véritable application utilisera plutôt ASP.NET Core Identity, Microsoft Entra ID ou un fournisseur OpenID Connect.

---

# 57. Une limite de sécurité encore à traiter

L’API utilise maintenant un cookie d’authentification.

Or, le navigateur envoie automatiquement les cookies au site concerné.

Les endpoints qui modifient les données doivent donc également être protégés contre les attaques CSRF.

Nos formulaires de connexion et de déconnexion possèdent déjà :

```razor
<AntiforgeryToken />
```

Les futurs appels JSON depuis WebAssembly devront eux aussi transmettre un jeton antiforgery dans un en-tête prévu à cet effet.

Nous consacrerons une partie spécifique à :

```text
CSRF ;

XSS ;

stockage des jetons ;

validation des requêtes ;

en-têtes de sécurité.
```

L’authentification répond à la question « qui ? ». Elle ne protège pas automatiquement contre toutes les autres catégories d’attaques.

---

# 58. La nouvelle architecture

Notre application fonctionne maintenant ainsi :

```text
NAVIGATEUR

Cookie d’authentification
        ↓

BLAZOR INTERACTIVE SERVER

AuthorizeRouteView
AuthorizeView
ServerTicketClient
AuthenticationStateProvider
        ↓

IDENTITÉ

ClaimsPrincipal
├── NameIdentifier
├── Name
└── Role
        ↓

SERVICE

TicketAccessContext
        ↓

BASE DE DONNÉES

Ticket
├── OwnerId
└── OwnerName
```

Pour l’API :

```text
Requête HTTP
    ↓ Cookie
UseAuthentication
    ↓ ClaimsPrincipal
RequireAuthorization
    ↓ TicketAccessContext
DatabaseTicketService
    ↓ contrôle de propriété
SQLite
```

---

# 59. Ce qu’il faut retenir

L’authentification détermine l’identité de l’utilisateur.

L’autorisation détermine ce qu’il a le droit de faire.

Un utilisateur peut être authentifié mais non autorisé.

```text
401
→ identité absente ou invalide

403
→ identité connue,
  mais droit insuffisant
```

Un claim est une information à propos de l’identité.

```text
NameIdentifier
Name
Role
```

L’authentification par cookie conserve une représentation protégée de l’identité dans le navigateur.

`SignInAsync` crée le cookie dans une réponse HTTP.

`UseAuthentication` reconstruit l’utilisateur courant.

`UseAuthorization` applique les règles d’accès.

`AddCascadingAuthenticationState` rend l’identité disponible dans les composants Blazor.

`AuthorizeRouteView` protège les pages portant :

```razor
@attribute [Authorize]
```

`AuthorizeView` adapte l’interface, mais ne remplace jamais une vérification serveur.

```csharp
.RequireAuthorization()
```

protège un endpoint API.

Une vérification de rôle répond à une règle globale :

```text
L’utilisateur est-il agent ?
```

Une vérification basée sur la ressource répond à une règle dépendant du ticket :

```text
Ce ticket appartient-il
à cet utilisateur ?
```

Le serveur attribue lui-même le propriétaire pendant la création.

Le client ne choisit jamais librement :

```text
OwnerId
```

Le service filtre les tickets et protège chaque modification.

La phrase essentielle du chapitre est :

> **L’authentification établit l’identité de l’utilisateur, mais seule l’autorisation appliquée côté serveur décide s’il peut consulter ou modifier un ticket précis. Masquer un bouton ne protège rien : la véritable règle doit être vérifiée au niveau de la ressource.**
