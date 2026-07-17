# Cours 16 — Comprendre les modes de rendu Blazor et l’approche hybride

Nous arrivons maintenant à la partie que ton cursus présentait presque dès le début :

```text
Static Server
Interactive Server
Interactive WebAssembly
Interactive Auto
```

Ces termes paraissaient abstraits parce que nous n’avions pas encore construit d’application complète.

Désormais, nous savons ce qu’est :

* un composant ;
* son état ;
* un événement ;
* un service ;
* une API ;
* une base de données ;
* une identité utilisateur.

Nous pouvons donc poser la vraie question :

> Quand un utilisateur clique sur un bouton de notre composant, sur quelle machine le code C# doit-il s’exécuter ?

C’est essentiellement à cette question que répond le **mode de rendu**.

Dans une Blazor Web App, chaque composant adopte un mode qui détermine notamment où il est rendu, où son interactivité s’exécute et s’il peut réagir aux événements du navigateur. Blazor propose quatre modes principaux : Static Server, Interactive Server, Interactive WebAssembly et Interactive Auto.

---

# 1. Rendre un composant, qu’est-ce que cela signifie ?

Prenons ce composant :

```razor
<p>Compteur : @count</p>

<button @onclick="Increment">
    Ajouter
</button>

@code {
    private int count;

    private void Increment()
    {
        count++;
    }
}
```

L’état du composant contient :

```text
count = 0
```

Le markup décrit ce qui doit être affiché pour cet état :

```text
Compteur : 0
[Ajouter]
```

Le **rendu** est le processus qui transforme l’état et le markup du composant en une représentation visible dans le navigateur.

```text
État C#
   +
Markup Razor
   ↓
Rendu
   ↓
Interface visible
```

Quand `count` passe de `0` à `1`, Blazor effectue un nouveau rendu logique et actualise la partie nécessaire de l’interface.

Le mode de rendu détermine principalement **où** cette opération et cette interactivité ont lieu.

---

# 2. Trois questions différentes

Il faut distinguer trois questions qui sont souvent mélangées.

## Où le HTML initial est-il produit ?

Il peut être produit sur le serveur ou dans le navigateur.

## Où la méthode C# s’exécute-t-elle après un clic ?

Elle peut s’exécuter sur le serveur ou dans le navigateur.

## Le composant est-il interactif ?

Un composant peut être affiché sans qu’aucune méthode C# ne reste disponible après l’envoi du HTML.

Nous pouvons donc avoir :

```text
HTML produit sur le serveur
+
aucune interactivité

HTML produit sur le serveur
+
interactivité maintenue sur le serveur

HTML final géré dans le navigateur
+
interactivité dans le navigateur
```

C’est pour cela qu’il ne suffit pas de dire :

> Blazor fait du rendu serveur.

Il existe plusieurs formes de rendu serveur.

---

# 3. SSR et CSR

Nous allons rencontrer deux abréviations.

## SSR

SSR signifie :

```text
Server-Side Rendering
```

En français :

> rendu côté serveur.

Le serveur exécute le composant et produit le HTML.

```text
Composant
   ↓ exécuté sur le serveur
HTML
   ↓ envoyé
Navigateur
```

## CSR

CSR signifie :

```text
Client-Side Rendering
```

Ici, le mot **client** désigne le navigateur.

Le code exécuté dans le navigateur construit et actualise l’interface.

```text
Code téléchargé
   ↓
Navigateur
   ↓ exécute le composant
Interface
```

Interactive WebAssembly utilise le rendu client. La documentation Blazor abrège généralement ce mode en CSR et considère qu’un rendu client Blazor est interactif.

---

# 4. Le tableau général

![Comparaison des quatre modes de rendu Blazor](ressources/comparaison-modes-rendu-blazor.png)

| Mode                    | Lieu principal d’exécution                                            | Interactif |
| ----------------------- | --------------------------------------------------------------------- | ---------- |
| Static Server           | Serveur                                                               | Non        |
| Interactive Server      | Serveur                                                               | Oui        |
| Interactive WebAssembly | Navigateur                                                            | Oui        |
| Interactive Auto        | Serveur initialement, puis navigateur lors d’utilisations ultérieures | Oui        |

Le mode par défaut d’un composant dans une Blazor Web App est le rendu statique serveur lorsqu’aucun mode interactif n’est appliqué ou hérité.

---

# 5. Static Server

Commençons par le mode le plus simple.

```text
Static Server
```

Le serveur exécute le composant une fois pour produire le HTML de la réponse.

```text
Navigateur demande la page
        ↓
Serveur exécute Razor
        ↓
Serveur produit le HTML
        ↓
Navigateur affiche le HTML
        ↓
Fin de l’exécution du composant
```

Il n’existe ensuite aucun composant interactif vivant pour recevoir les clics Blazor.

Prenons :

```razor
@page "/static-counter"

<h1>Compteur statique</h1>

<p>Valeur : @count</p>

<button @onclick="Increment">
    Ajouter
</button>

@code {
    private int count;

    private void Increment()
    {
        count++;
    }
}
```

Le serveur peut produire :

```html
<h1>Compteur statique</h1>

<p>Valeur : 0</p>

<button>
    Ajouter
</button>
```

Le bouton est visible, car il s’agit d’un élément HTML.

Mais le clic ne peut pas atteindre la méthode :

```csharp
Increment()
```

Le composant n’est pas interactif.

---

# 6. Statique ne signifie pas inutile

Une page statique peut parfaitement contenir :

* des liens ;
* des images ;
* du CSS ;
* des formulaires HTML traditionnels ;
* du JavaScript classique ;
* des informations issues d’une base de données.

Elle ne peut simplement pas maintenir une interactivité Blazor fondée sur :

```razor
@onclick
@bind
EventCallback
```

après l’envoi de la réponse.

Ce mode convient bien à :

```text
une page de présentation ;
une documentation ;
une page légale ;
une page de connexion par formulaire HTTP ;
un contenu essentiellement informatif.
```

Les pages devant lire ou écrire directement des cookies dans un cycle requête-réponse sont justement un exemple de pages pouvant nécessiter le rendu statique serveur.

Notre formulaire de connexion de démonstration fonctionne d’ailleurs grâce à une véritable soumission HTTP :

```text
POST /account/login
```

Il n’a pas besoin d’une méthode interactive Blazor pour créer le cookie.

---

# 7. Interactive Server

Dans ce mode :

```razor
@rendermode InteractiveServer
```

le composant C# vit sur le serveur.

Le navigateur affiche l’interface, mais les événements sont transmis au serveur par l’infrastructure Blazor.

```text
Navigateur
    ↓ clic
Connexion interactive
    ↓
Composant sur le serveur
    ↓ Increment()
Nouvelle différence d’interface
    ↓
Navigateur
```

Le mode Interactive Server utilise le rendu interactif serveur et maintient un circuit Blazor pour l’utilisateur.

---

# 8. Où se trouve l’état en Interactive Server ?

Prenons :

```csharp
private int count;
```

La variable se trouve dans l’instance du composant conservée en mémoire sur le serveur.

```text
Serveur
└── Circuit d’Alice
    └── Composant Counter
        └── count = 4
```

Bob possède un autre circuit :

```text
Serveur
├── Circuit d’Alice
│   └── count = 4
│
└── Circuit de Bob
    └── count = 1
```

Le navigateur n’a pas besoin de posséder directement l’objet C# `Counter`.

Il envoie les événements et reçoit les modifications visuelles.

---

# 9. Avantages d’Interactive Server

Le navigateur n’a pas besoin de télécharger immédiatement l’ensemble du runtime .NET WebAssembly et des assemblies clientes.

Le code du composant reste sur le serveur.

Le composant peut facilement utiliser :

```text
des services serveur ;
une base de données ;
des fichiers privés ;
des bibliothèques non compatibles navigateur.
```

Le premier démarrage interactif peut donc être relativement léger côté client.

---

# 10. Contraintes d’Interactive Server

Chaque événement interactif dépend de la communication avec le serveur.

```text
Clic
→ réseau
→ serveur
→ réseau
→ navigateur
```

Une latence réseau élevée peut donc être perceptible.

La connexion doit également rester disponible.

Si elle est interrompue, l’interface interactive ne peut plus communiquer avec son composant serveur jusqu’à la reconnexion.

Le serveur conserve aussi l’état des circuits et des composants de chaque utilisateur, ce qui consomme des ressources côté serveur.

Le modèle .NET 10 inclut d’ailleurs un composant `ReconnectModal` pour représenter l’état de reconnexion dans les applications utilisant Interactive Server ou Interactive Auto.

---

# 11. Interactive WebAssembly

Avec :

```razor
@rendermode InteractiveWebAssembly
```

le runtime .NET et le code client nécessaire sont téléchargés dans le navigateur.

Le composant devient ensuite interactif directement sur la machine de l’utilisateur.

```text
Serveur
   ↓ télécharge les fichiers
Navigateur
├── runtime .NET WebAssembly
├── assembly du composant
├── état du composant
└── méthodes C#
```

Lors du clic :

```text
Clic
   ↓
Increment() dans le navigateur
   ↓
Nouvel affichage
```

Une opération purement locale, comme un compteur, ne nécessite alors aucun aller-retour vers le serveur.

Interactive WebAssembly correspond au rendu client et exécute le composant dans le navigateur grâce au runtime .NET WebAssembly.

---

# 12. Où se trouve l’état en WebAssembly ?

La variable :

```csharp
private int count;
```

se trouve dans la mémoire du navigateur.

```text
Navigateur d’Alice
└── count = 4
```

Le serveur ne connaît pas automatiquement cette valeur.

Si l’utilisateur actualise complètement l’application, cet état local est généralement perdu, sauf s’il est explicitement enregistré.

---

# 13. Accéder aux données en WebAssembly

Un composant WebAssembly ne doit pas ouvrir directement notre base SQLite serveur.

Il passe par l’API :

```text
Composant WebAssembly
        ↓ HTTP
/api/tickets
        ↓
TicketApi
        ↓
DatabaseTicketService
        ↓
SQLite
```

C’est précisément pour cette raison que nous avons construit :

```text
ITicketClient
HttpTicketClient
TicketApi
TicketDto
CreateTicketRequest
```

Notre architecture est maintenant prête à fournir une implémentation différente selon le lieu d’exécution.

---

# 14. Le code client n’est pas secret

Tout ce qui est nécessaire à l’exécution WebAssembly est envoyé au navigateur.

Cela inclut notamment :

* les assemblies clientes ;
* les modèles clients ;
* les composants ;
* certaines chaînes présentes dans le code ;
* les ressources publiques.

Il faut considérer ce code comme inspectable et modifiable par l’utilisateur.

Nous ne devons donc jamais y placer :

```csharp
const string DatabasePassword = "...";

const string PrivateApiKey = "...";

const string AdminSecret = "...";
```

Le code d’autorisation exécuté côté client ne peut pas être considéré comme une frontière de sécurité fiable. Les données sensibles et les règles obligatoires doivent être protégées côté serveur, généralement derrière une API sécurisée.

---

# 15. WebAssembly ne signifie pas automatiquement hors connexion

Une action locale peut continuer à fonctionner si l’application est déjà chargée.

Par exemple :

```text
compteur ;
tri local ;
validation locale ;
édition d’un brouillon.
```

Mais charger l’application hors connexion, conserver les ressources et synchroniser les données nécessite une architecture supplémentaire :

```text
PWA ;
service worker ;
cache ;
stockage local ;
stratégie de synchronisation.
```

Blazor WebAssembly rend ces scénarios possibles, mais ne les active pas automatiquement. Les fonctionnalités hors connexion font partie des scénarios PWA.

---

# 16. Interactive Auto

Interactive Auto cherche à combiner les avantages des deux modes interactifs.

```razor
@rendermode InteractiveAuto
```

Lors d’une première utilisation, le composant fonctionne normalement avec Interactive Server pendant que le bundle .NET WebAssembly est téléchargé.

Une fois les fichiers disponibles dans le cache, une navigation ou visite ultérieure peut exécuter le composant en WebAssembly.

Le trajet conceptuel est :

```text
Première utilisation

Navigateur
    ↕
Interactive Server

Pendant ce temps :
téléchargement du bundle WebAssembly
```

Puis :

```text
Utilisation ultérieure

Navigateur
└── Interactive WebAssembly
```

---

# 17. Auto ne téléporte pas l’instance vivante

Il faut éviter cette image :

```text
Le composant commence sur le serveur,
puis la même instance se déplace
dans le navigateur pendant un clic.
```

Le serveur et le navigateur ne partagent pas la même mémoire.

Une instance C# serveur ne peut pas être simplement déplacée dans le navigateur.

Il vaut mieux comprendre Interactive Auto ainsi :

> Le choix du moteur interactif peut différer entre la première utilisation et des utilisations ultérieures lorsque le bundle client est disponible.

Le composant doit donc être capable de fonctionner aussi bien dans l’environnement serveur que dans l’environnement navigateur.

---

# 18. La contrainte fondamentale d’Auto

Ce code ne convient pas à un composant Auto :

```razor
@inject HelpDeskDbContext Database
```

Pourquoi ?

Sur le serveur, le contexte peut exister.

Dans le navigateur :

```text
aucun accès direct à SQLite serveur ;
aucun DbContext serveur ;
aucune chaîne de connexion privée.
```

Le composant doit dépendre d’une abstraction disponible dans les deux environnements :

```razor
@inject ITicketClient TicketClient
```

Puis chaque environnement fournit sa propre implémentation.

```text
Serveur
→ ServerTicketClient

Navigateur
→ HttpTicketClient
```

C’est exactement l’architecture que nous avons préparée au chapitre précédent.

---

# 19. Le prérendu

![Cycle de prérendu d’un composant interactif](ressources/prerendu-composant-interactif.png)

Les modes interactifs possèdent encore une subtilité importante : le **prérendu**.

Le prérendu consiste à produire rapidement une première version statique du composant sur le serveur.

```text
Requête initiale
    ↓
Serveur produit le HTML
    ↓
Navigateur affiche rapidement le contenu
    ↓
Moteur interactif démarre
    ↓
Composant devient interactif
```

Le prérendu est activé par défaut pour Interactive Server, Interactive WebAssembly et Interactive Auto.

---

# 20. Prérendu et Static Server ne sont pas identiques

Visuellement, les deux peuvent commencer par du HTML produit sur le serveur.

Mais leur finalité est différente.

## Static Server

Le HTML statique est le résultat final.

```text
HTML affiché
→ aucune activation Blazor interactive
```

## Prérendu d’un composant interactif

Le HTML statique est une étape temporaire.

```text
HTML initial
→ moteur interactif démarre
→ composant interactif remplace ou reprend l’affichage
```

La différence essentielle est donc :

```text
Static Server
→ reste non interactif

Prérendu
→ attend l’activation du mode interactif assigné
```

---

# 21. Pourquoi prérendre ?

Sans prérendu, un composant WebAssembly pourrait laisser une zone vide ou un message de chargement jusqu’à ce que le runtime et les assemblies soient disponibles.

Le prérendu permet d’envoyer immédiatement du contenu HTML.

Il peut améliorer :

* la perception du chargement initial ;
* l’affichage avant le démarrage du runtime ;
* l’indexation de certains contenus par les moteurs de recherche.

La documentation décrit le prérendu comme la production rapide de contenu HTML côté serveur avant le rendu interactif.

---

# 22. Le double appel d’initialisation

Le prérendu peut expliquer un comportement que nous avions déjà observé.

Une méthode comme :

```csharp
protected override async Task OnInitializedAsync()
{
    await LoadTicketsAsync();
}
```

peut être appelée :

```text
une fois pendant le prérendu ;
une fois pendant l’initialisation interactive.
```

Le composant statique initial et le composant interactif ne sont pas nécessairement la même instance.

Cela peut provoquer :

```text
deux appels API ;
deux logs ;
un clignotement ;
un chargement répété.
```

`OnAfterRender` et `OnAfterRenderAsync`, en revanche, ne sont pas appelées pendant le prérendu, mais seulement une fois le composant rendu interactivement.

---

# 23. Persister l’état du prérendu

Blazor peut transférer un état calculé pendant le prérendu vers le composant interactif.

Cela permet d’éviter de refaire immédiatement une opération coûteuse.

```text
Prérendu
→ charge les tickets
→ conserve le résultat

Activation interactive
→ restaure les tickets
→ évite un second chargement
```

La fonctionnalité utilise notamment `PersistentComponentState` et, en .NET 10, l’attribut `[PersistentState]`.

Attention : lorsqu’un composant peut fonctionner côté client, les données persistées dans le HTML sont exposées au navigateur et ne doivent pas contenir d’informations sensibles. Interactive Auto doit donc être traité comme un scénario client pour cette question.

Nous n’implémentons pas cette optimisation dans ce chapitre. Il faut d’abord comprendre les frontières avant d’optimiser le chargement.

---

# 24. Désactiver le prérendu

Il est possible de désactiver le prérendu pour un composant interactif :

```razor
@rendermode @(
    new InteractiveServerRenderMode(
        prerender: false))
```

Pour WebAssembly :

```razor
@rendermode @(
    new InteractiveWebAssemblyRenderMode(
        prerender: false))
```

Cela simplifie parfois le cycle de vie, mais l’utilisateur doit attendre que le moteur interactif soit prêt avant de voir le composant.

La documentation permet de configurer le paramètre `prerender` sur les objets de mode de rendu.

La désactivation n’est donc pas une solution automatiquement meilleure.

```text
Prérendu activé
→ contenu initial rapide
→ cycle de vie plus complexe

Prérendu désactivé
→ cycle plus simple
→ attente initiale potentiellement plus visible
```

---

# 25. Le mode actuel de `MiniHelpDesk`

Nous avons créé le projet avec :

```bash
dotnet new blazor \
    -o MiniHelpDesk \
    --interactivity Server \
    --all-interactive
```

L’option :

```text
--all-interactive
```

a appliqué l’interactivité serveur globalement.

Dans `App.razor`, nous avons probablement quelque chose comme :

```razor
<HeadOutlet
    @rendermode="InteractiveServer" />

<Routes
    @rendermode="InteractiveServer" />
```

Le `Router` propage ensuite le mode de `Routes` aux pages qu’il affiche. Lorsque l’interactivité globale est utilisée, `HeadOutlet` reçoit généralement le même mode que `Routes`.

Notre application actuelle fonctionne donc principalement ainsi :

```text
App
└── Routes InteractiveServer
    └── pages
        └── composants enfants
```

Les pages héritent de ce mode.

---

# 26. Pourquoi ne suffit-il pas de retirer `@rendermode` d’une page ?

Supposons que `Tickets.razor` ne contienne aucune directive :

```razor
@rendermode
```

Elle reste néanmoins interactive parce que son parent `Routes` possède :

```razor
@rendermode="InteractiveServer"
```

Un composant sans mode explicite hérite normalement du mode de son parent.

```text
Routes
→ Interactive Server

Tickets
→ hérite Interactive Server

TicketCard
→ hérite Interactive Server
```

Cela explique pourquoi notre page fonctionnait sans directive locale.

---

# 27. Appliquer un mode à la définition d’un composant

Une page peut choisir son mode :

```razor
@page "/server-counter"

@rendermode InteractiveServer
```

Toutes les instances de cette définition utiliseront ce mode, sauf contraintes particulières d’héritage.

C’est pratique pour une page qui doit toujours s’exécuter de la même façon.

---

# 28. Appliquer un mode à une instance

Un parent peut aussi choisir le mode d’une instance particulière :

```razor
<ModeCounter
    @rendermode="InteractiveServer"
    ModeLabel="Serveur" />
```

Puis utiliser le même composant ailleurs :

```razor
<ModeCounter
    @rendermode="InteractiveWebAssembly"
    ModeLabel="WebAssembly" />
```

Le composant `ModeCounter` reste identique.

C’est le parent qui décide comment chaque instance doit être exécutée.

Blazor permet d’appliquer `@rendermode` à la définition ou à une instance d’un composant.

---

# 29. Activer les modes dans `Program.cs`

Un mode ne peut pas être utilisé uniquement parce qu’on écrit son nom dans un composant.

Il doit également être activé dans l’application.

Pour Interactive Server :

```csharp
builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents();

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();
```

Pour Interactive WebAssembly :

```csharp
builder.Services
    .AddRazorComponents()
    .AddInteractiveWebAssemblyComponents();

app.MapRazorComponents<App>()
    .AddInteractiveWebAssemblyRenderMode();
```

Pour Server, WebAssembly et Auto :

```csharp
builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents()
    .AddInteractiveWebAssemblyComponents();

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode()
    .AddInteractiveWebAssemblyRenderMode();
```

Interactive Auto utilise les infrastructures Server et WebAssembly ; les deux doivent donc être configurées.

---

# 30. Pourquoi un projet `.Client` est-il nécessaire ?

Les composants Interactive WebAssembly et Interactive Auto doivent pouvoir être téléchargés dans le navigateur.

Ils doivent donc être compilés dans un projet client :

```text
MonApplication.Client
```

La sortie de ce projet contient les assemblies et le code nécessaires au runtime navigateur.

Les composants utilisant Interactive WebAssembly ou Interactive Auto doivent être placés dans le projet `.Client`. Le modèle Blazor Web App génère automatiquement ce second projet lorsque l’interactivité WebAssembly est sélectionnée.

---

# 31. Pourquoi ne pas déplacer immédiatement tout `MiniHelpDesk` ?

Notre application contient maintenant :

* une base de données ;
* une authentification cookie ;
* une API protégée ;
* deux implémentations de `ITicketClient` ;
* des pages de connexion ;
* des composants autorisés.

Déplacer immédiatement toute l’application dans `.Client` mélangerait trop de problèmes :

```text
modes de rendu ;
partage des contrats ;
authentification cliente ;
antiforgery ;
enregistrement des services ;
chargement de l’état utilisateur.
```

Nous allons donc créer un petit laboratoire à côté de `MiniHelpDesk`.

Le fil rouge principal reste intact.

Le laboratoire permettra d’observer visuellement les quatre modes avec exactement le même composant.

Au prochain chapitre, nous migrerons une vraie partie de `MiniHelpDesk` vers `.Client`.

---

# 32. Créer le laboratoire

Place-toi dans le dossier contenant `MiniHelpDesk`, puis exécute :

```bash
dotnet new blazor \
    -o RenderModesLab \
    -f net10.0 \
    --interactivity Auto
```

Nous n’ajoutons pas :

```text
--all-interactive
```

Nous voulons choisir les modes composant par composant.

Le modèle Auto produit normalement :

```text
RenderModesLab
├── RenderModesLab.csproj
├── Program.cs
├── Components
└── RenderModesLab.Client
    ├── RenderModesLab.Client.csproj
    └── Program.cs
```

Le mode Auto produit une application serveur et un projet `.Client`.

---

# 33. Examiner le `Program.cs` serveur

Dans le projet serveur, tu dois retrouver une configuration proche de :

```csharp
builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents()
    .AddInteractiveWebAssemblyComponents();
```

Puis :

```csharp
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode()
    .AddInteractiveWebAssemblyRenderMode()
    .AddAdditionalAssemblies(
        typeof(
            RenderModesLab.Client._Imports)
        .Assembly);
```

Le nom exact du type utilisé avec `AddAdditionalAssemblies` peut varier légèrement selon le modèle.

L’idée est la suivante :

```text
Le serveur connaît ses composants
+
les composants de l’assembly client.
```

---

# 34. Examiner le `Program.cs` client

Le projet `.Client` possède son propre démarrage.

Il contient une structure proche de :

```csharp
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;

var builder =
    WebAssemblyHostBuilder.CreateDefault(args);

await builder.Build().RunAsync();
```

Ce programme démarre l’environnement .NET dans le navigateur.

Le projet serveur démarre ASP.NET Core.

Le projet client démarre le runtime WebAssembly.

```text
RenderModesLab
→ programme serveur

RenderModesLab.Client
→ programme navigateur
```

---

# 35. Créer le composant de comparaison

Dans :

```text
RenderModesLab.Client/Components
```

crée :

```text
ModeCounter.razor
```

Ajoute :

```razor
<section class="mode-card">
    <h2>@ModeLabel</h2>

    <dl>
        <dt>Renderer actuel</dt>
        <dd>@RendererInfo.Name</dd>

        <dt>Interactif maintenant</dt>
        <dd>
            @(RendererInfo.IsInteractive
                ? "Oui"
                : "Non")
        </dd>

        <dt>Mode assigné</dt>
        <dd>@GetAssignedModeName()</dd>
    </dl>

    <p role="status">
        Valeur : @count
    </p>

    <button
        type="button"
        @onclick="Increment">

        Ajouter
    </button>
</section>

@code {
    [Parameter, EditorRequired]
    public string ModeLabel
    {
        get;
        set;
    } = "";

    private int count;

    private void Increment()
    {
        count++;
    }

    private string GetAssignedModeName()
    {
        return AssignedRenderMode?
                .GetType()
                .Name
            ?? "Aucun mode interactif assigné";
    }
}
```

En .NET 10, `RendererInfo.Name` indique le renderer actuel, par exemple `Static`, `Server` ou `WebAssembly`, tandis que `RendererInfo.IsInteractive` indique si le composant est interactif au moment précis du rendu. `AssignedRenderMode` expose le mode interactif attribué au composant.

---

# 36. Ajouter les styles

Crée :

```text
ModeCounter.razor.css
```

Ajoute :

```css
.mode-card {
    display: grid;
    gap: 0.75rem;
    padding: 1rem;
    border: 1px solid #b7b7b7;
    border-radius: 0.5rem;
}

.mode-card h2 {
    margin: 0;
}

.mode-card dl {
    display: grid;
    grid-template-columns:
        minmax(9rem, auto) 1fr;
    gap: 0.4rem 1rem;
    margin: 0;
}

.mode-card dt {
    font-weight: 700;
}

.mode-card dd {
    margin: 0;
}

.mode-card button {
    width: fit-content;
    padding: 0.5rem 0.9rem;
}
```

---

# 37. Créer la page de comparaison

Dans le projet serveur :

```text
RenderModesLab/Components/Pages
```

crée :

```text
RenderModes.razor
```

Ajoute :

```razor
@page "/render-modes"

@using RenderModesLab.Client.Components

<PageTitle>Modes de rendu</PageTitle>

<h1>Comparer les modes de rendu</h1>

<p>
    Les quatre blocs utilisent exactement
    le même composant ModeCounter.
</p>

<div class="mode-grid">
    <ModeCounter
        ModeLabel="Static Server" />

    <ModeCounter
        @rendermode="InteractiveServer"
        ModeLabel="Interactive Server" />

    <ModeCounter
        @rendermode="InteractiveWebAssembly"
        ModeLabel="Interactive WebAssembly" />

    <ModeCounter
        @rendermode="InteractiveAuto"
        ModeLabel="Interactive Auto" />
</div>
```

Vérifie que `_Imports.razor` contient :

```razor
@using static
    Microsoft.AspNetCore.Components.Web.RenderMode
```

Le parent de la page reste statique.

Il crée quatre composants enfants indépendants.

Blazor autorise des composants frères utilisant des modes interactifs différents.

---

# 38. Pourquoi les paramètres fonctionnent-ils ?

Nous transmettons :

```razor
ModeLabel="Interactive Server"
```

`ModeLabel` est une chaîne de caractères.

Une chaîne peut être sérialisée en JSON.

Lorsqu’un composant statique crée une frontière interactive, les paramètres traversant cette frontière doivent être sérialisables.

```text
Parent statique
    ↓ paramètre JSON
Composant interactif
```

Les paramètres simples comme :

```text
string ;
int ;
bool ;
petits DTO sérialisables
```

conviennent.

Les paramètres représentant du code, comme un `RenderFragment`, ne peuvent pas traverser cette frontière.

---

# 39. Une limite importante avec `EventCallback`

Cette utilisation serait problématique à travers une frontière Static vers Interactive :

```razor
<ModeCounter
    @rendermode="InteractiveServer"
    OnChanged="HandleChanged" />
```

`EventCallback` représente un comportement, pas une simple donnée JSON.

Le composant interactif doit généralement gérer sa propre action ou communiquer via un service adapté à son renderer.

C’est une différence importante avec notre ancienne structure entièrement Interactive Server, où le parent et l’enfant appartenaient au même arbre interactif.

---

# 40. Lancer le laboratoire

Depuis :

```text
RenderModesLab
```

exécute :

```bash
dotnet watch
```

Ouvre :

```text
/render-modes
```

Au premier affichage, tu peux voir brièvement :

```text
Renderer actuel : Static
Interactif maintenant : Non
```

pour plusieurs composants.

C’est le prérendu.

Ensuite :

```text
Interactive Server
→ Renderer : Server
→ Interactif : Oui
```

Le composant WebAssembly devient interactif lorsque le bundle et le runtime client sont prêts :

```text
Interactive WebAssembly
→ Renderer : WebAssembly
→ Interactif : Oui
```

Le composant statique reste :

```text
Renderer : Static
Interactif : Non
```

Son bouton ne modifie pas le compteur.

---

# 41. Tester les quatre boutons

## Static Server

Clique sur `Ajouter`.

La valeur reste à zéro.

Le navigateur possède un bouton HTML, mais aucun gestionnaire interactif Blazor n’est actif.

## Interactive Server

Le clic est transmis au serveur.

La valeur augmente.

Coupe temporairement la connexion réseau : l’action ne peut plus être traitée normalement jusqu’à la reconnexion.

## Interactive WebAssembly

Une fois le runtime chargé, le compteur est exécuté localement dans le navigateur.

Le clic n’a pas besoin d’appeler notre API ni le serveur pour modifier la variable locale.

## Interactive Auto

Lors de la première utilisation, il fonctionne normalement sur le serveur.

Après téléchargement et mise en cache du bundle, recharge ou revisite la page.

Il peut alors afficher :

```text
Renderer actuel : WebAssembly
```

Le résultat exact du premier chargement dépend notamment de la disponibilité du bundle client et du cache du navigateur.

---

# 42. Observer le réseau

Ouvre les outils de développement du navigateur, puis l’onglet :

```text
Network
```

Recharge la page.

Tu peux observer des ressources sous :

```text
_framework
```

Elles appartiennent au runtime et aux assemblies nécessaires à WebAssembly.

Tu peux également observer la connexion interactive utilisée par Interactive Server.

Cette expérience rend la différence visible :

```text
Interactive Server
→ connexion persistante avec le serveur

Interactive WebAssembly
→ téléchargement du runtime
  et du code client
```

---

# 43. Tester un cache réellement vide

Pour observer la première expérience d’Interactive Auto, ouvre une fenêtre privée ou vide les données du site.

Une navigation avec les ressources déjà en cache ne reproduit pas un premier téléchargement.

Compare :

```text
Première visite avec cache vide
```

et :

```text
Visite suivante avec bundle disponible
```

C’est particulièrement important pour Auto, puisque son intérêt repose sur la disponibilité progressive de la partie WebAssembly.

---

# 44. Les règles d’imbrication

Les composants frères peuvent utiliser des modes différents :

```razor
<ServerWidget
    @rendermode="InteractiveServer" />

<WasmWidget
    @rendermode="InteractiveWebAssembly" />
```

Mais un composant déjà placé à l’intérieur d’un parent interactif ne peut pas librement changer vers un autre mode interactif.

Par exemple :

```razor
@rendermode InteractiveServer

<Child
    @rendermode="InteractiveWebAssembly" />
```

provoque une erreur.

Un composant Interactive Server ne peut pas contenir une frontière enfant Interactive WebAssembly.

La règle mentale est :

```text
Frères indépendants
→ peuvent utiliser des modes différents

Enfant d’un parent interactif
→ doit rester dans le mode interactif
  hérité de son parent
```

---

# 45. Pourquoi cette limite existe-t-elle ?

Un arbre interactif partage un renderer et un modèle d’exécution.

Dans Interactive Server :

```text
parent
+
enfants
=
même circuit serveur
```

Dans WebAssembly :

```text
parent
+
enfants
=
même runtime client
```

Permettre à un enfant arbitraire de changer de moteur au milieu de cet arbre rendrait très difficile la transmission :

* de l’état ;
* des événements ;
* des références de composants ;
* des fragments de rendu ;
* des valeurs en cascade.

Blazor place donc les frontières de mode à des endroits explicites.

---

# 46. Choisir globalement ou localement

## Interactivité globale

Dans `App.razor` :

```razor
<Routes
    @rendermode="InteractiveServer" />
```

Toutes les pages routées deviennent interactives côté serveur.

Cette configuration est simple.

Elle convient lorsque presque toute l’application utilise le même mode.

## Interactivité par page ou composant

`Routes` reste statique.

Chaque page ou composant choisit :

```razor
@rendermode InteractiveServer
```

ou :

```razor
@rendermode InteractiveWebAssembly
```

Cette configuration est plus souple.

Elle correspond mieux à une véritable approche mixte.

---

# 47. Global WebAssembly et déplacement des pages

Si toute l’application utilise Interactive WebAssembly ou Interactive Auto globalement, les pages, layouts, navigation et `Routes` doivent pouvoir être compilés dans le projet `.Client`.

Le modèle déplace alors généralement les éléments concernés vers le projet client.

Cela signifie qu’une application globale Auto demande davantage de discipline :

```text
les pages doivent être compatibles navigateur ;
les dépendances doivent exister côté client ;
les secrets doivent rester côté serveur ;
les données doivent passer par l’API.
```

---

# 48. Quelle stratégie pour `MiniHelpDesk` ?

Notre application contient plusieurs types de pages.

## Pages adaptées au rendu statique

```text
connexion ;
déconnexion ;
accès refusé ;
documentation ;
informations publiques.
```

La connexion utilise un cycle HTTP complet afin de créer un cookie.

Static Server est donc naturel pour cette partie.

## Pages adaptées à Interactive Server

```text
administration sensible ;
outils internes ;
écrans dépendant fortement de services serveur ;
fonctionnalités demandant un démarrage léger.
```

La logique et les états restent sur le serveur.

## Composants adaptés à WebAssembly

```text
recherche locale ;
tri ;
validation locale ;
éditeur de brouillon ;
calculs ne nécessitant pas le serveur.
```

## Pages adaptées à Auto

Une page comme la liste des tickets peut utiliser Auto si :

* son composant se trouve dans `.Client` ;
* elle dépend de `ITicketClient` ;
* le serveur fournit `ServerTicketClient` ;
* le client fournit `HttpTicketClient` ;
* l’authentification cliente est correctement transférée ;
* l’API protège toutes les opérations.

---

# 49. Les deux conteneurs de dépendances

Avec WebAssembly, nous avons deux applications .NET et donc deux conteneurs DI.

```text
Serveur
└── conteneur serveur

Navigateur
└── conteneur client
```

Dans le serveur :

```csharp
builder.Services.AddScoped<
    ITicketClient,
    ServerTicketClient>();
```

Dans le projet `.Client` :

```csharp
builder.Services.AddScoped<
    ITicketClient,
    HttpTicketClient>();
```

Le même composant demande :

```razor
@inject ITicketClient TicketClient
```

Mais il reçoit une implémentation différente selon l’environnement.

```text
Exécution serveur
→ ServerTicketClient

Exécution WebAssembly
→ HttpTicketClient
```

Voilà une véritable architecture hybride.

---

# 50. L’authentification dans les deux environnements

En Interactive Server, l’identité provient du circuit serveur et de l’authentification ASP.NET Core.

En WebAssembly, le composant fonctionne dans le navigateur.

Son état d’authentification doit donc être rendu disponible à la partie cliente.

Blazor fournit des mécanismes de sérialisation côté serveur et de désérialisation côté client de l’état d’authentification. Cet état client sert à adapter l’interface, mais il ne doit jamais devenir la seule source de décision de sécurité.

L’API continue à vérifier le cookie et les autorisations pour chaque opération.

---

# 51. La sécurité ne change pas selon le mode

Supposons que le composant WebAssembly cache le bouton `Supprimer`.

Un utilisateur peut modifier le code client ou fabriquer une requête HTTP.

La véritable protection reste :

```text
RequireAuthorization
+
identité vérifiée
+
contrôle du propriétaire
+
rôle Agent
```

Le mode WebAssembly déplace l’exécution de l’interface.

Il ne déplace jamais la confiance vers le navigateur.

---

# 52. Comparaison détaillée

| Critère                                  | Static             | Server                        | WebAssembly                       | Auto                          |
| ---------------------------------------- | ------------------ | ----------------------------- | --------------------------------- | ----------------------------- |
| C# interactif                            | Aucun              | Serveur                       | Navigateur                        | Serveur ou navigateur         |
| Premier HTML                             | Serveur            | Serveur par prérendu          | Serveur par prérendu              | Serveur par prérendu          |
| Bundle Wasm                              | Non                | Non requis                    | Oui                               | Oui                           |
| Connexion interactive persistante        | Non                | Oui                           | Non pour les actions locales      | Oui lorsque Server            |
| Accès direct aux services serveur        | Pendant la requête | Oui                           | Non                               | Seulement lorsque Server      |
| API nécessaire pour les données clientes | Pas forcément      | Pas forcément                 | Oui                               | Oui pour compatibilité client |
| Code client inspectable                  | HTML envoyé        | Peu de logique métier envoyée | Oui                               | Oui pour la partie cliente    |
| Charge d’état sur le serveur             | Faible             | Plus importante               | Plus faible                       | Variable                      |
| Démarrage initial                        | Léger              | Généralement léger            | Bundle plus important             | Serveur initialement          |
| Fonctionnement local                     | Non interactif     | Dépend du réseau              | Possible pour les actions locales | Dépend du renderer actuel     |

---

# 53. Le mode parfait n’existe pas

Static Server est excellent lorsqu’aucune interactivité Blazor n’est nécessaire.

Interactive Server est très pratique lorsque l’application doit démarrer rapidement et rester proche des services serveur.

Interactive WebAssembly est intéressant lorsque l’interface doit effectuer beaucoup d’actions localement.

Interactive Auto réduit certains compromis, mais augmente la complexité de conception :

```text
deux environnements ;
deux conteneurs DI ;
services disponibles des deux côtés ;
sécurité de l’API ;
état du prérendu ;
bundle client ;
cache.
```

Auto n’est donc pas automatiquement le « meilleur » mode.

C’est le mode le plus flexible, mais aussi souvent le plus exigeant.

---

# 54. Comment choisir pour un composant ?

![Architecture et arbre de décision des modes de rendu](ressources/choix-placement-composant.png)

Pose quatre questions.

## Le composant a-t-il réellement besoin d’interactivité ?

Si non :

```text
Static Server
```

## Utilise-t-il directement des ressources uniquement disponibles sur le serveur ?

Si oui :

```text
Interactive Server
```

ou refactorisation vers une API.

## Effectue-t-il beaucoup d’actions purement locales ?

Si oui :

```text
Interactive WebAssembly
```

peut être pertinent.

## Peut-il fonctionner correctement dans les deux environnements ?

Si oui :

```text
Interactive Auto
```

peut être envisagé.

---

# 55. Une mauvaise raison de choisir WebAssembly

Cette phrase est insuffisante :

> WebAssembly est moderne, donc utilisons-le partout.

Le choix doit répondre à un besoin réel.

Pour un simple bouton ouvrant une fiche, le téléchargement du runtime WebAssembly peut être inutile.

Pour un éditeur complexe effectuant de nombreuses transformations locales, il peut devenir intéressant.

Le mode est une décision architecturale, pas une décoration placée devant le composant.

---

# 56. Une mauvaise raison de choisir Server

Cette phrase est elle aussi insuffisante :

> Server est plus simple, donc utilisons-le toujours.

Une application utilisée depuis des réseaux lents ou instables peut souffrir de la dépendance permanente à la connexion.

Un très grand nombre d’utilisateurs simultanés peut également augmenter la quantité d’état et de connexions que le serveur doit conserver.

Le mode Server est puissant, mais il possède un coût opérationnel.

---

# 57. La signification correcte de l’approche hybride

Dans le contexte de ton cursus, une approche hybride signifie probablement :

> Utiliser dans la même Blazor Web App plusieurs stratégies de rendu, selon les besoins des pages ou des composants.

Par exemple :

```text
Accueil public
→ Static Server

Connexion
→ Static Server

Administration
→ Interactive Server

Éditeur de brouillon
→ Interactive WebAssembly

Liste de tickets compatible client
→ Interactive Auto
```

Le système de composants reste Blazor.

Le langage reste principalement C# et Razor.

Mais le lieu d’exécution change.

---

# 58. Ne pas confondre avec Blazor Hybrid natif

Microsoft utilise également le nom :

```text
Blazor Hybrid
```

pour des applications natives utilisant notamment :

```text
.NET MAUI ;
WPF ;
Windows Forms ;
BlazorWebView.
```

Dans ce cas, les composants Razor sont hébergés dans une application native installée sur Windows, Android, iOS ou macOS.

Cela n’est pas ce que démontre actuellement notre `MiniHelpDesk`.

Notre sujet est :

```text
Blazor Web App
+
modes de rendu mixtes
```

et non :

```text
.NET MAUI Blazor Hybrid
```

---

# 59. Ce qu’il faut retenir

Un mode de rendu détermine où un composant est rendu, où son code interactif s’exécute et s’il peut répondre aux événements Blazor.

```text
Static Server
→ HTML produit sur le serveur
→ aucune interactivité Blazor persistante

Interactive Server
→ composant et état sur le serveur
→ événements transmis par le réseau

Interactive WebAssembly
→ runtime et composant dans le navigateur
→ événements locaux exécutés côté client

Interactive Auto
→ serveur initialement
→ WebAssembly lors d’utilisations ultérieures
  lorsque le bundle est disponible
```

Le prérendu n’est pas un cinquième mode.

C’est une étape initiale statique appliquée par défaut aux modes interactifs.

```text
Prérendu
→ HTML initial rapide

Interactivité
→ activation ultérieure du renderer
```

Une application peut appliquer un mode :

```text
à toute l’application ;
à une page ;
à une définition de composant ;
à une instance précise.
```

L’interactivité globale se configure notamment sur :

```razor
<Routes @rendermode="..." />

<HeadOutlet @rendermode="..." />
```

Interactive WebAssembly et Interactive Auto nécessitent un projet `.Client`.

Les composants concernés doivent pouvoir fonctionner dans le navigateur.

Un composant Auto ne doit donc pas dépendre directement :

```text
d’un DbContext ;
d’un secret ;
d’un fichier serveur ;
d’une bibliothèque uniquement serveur.
```

Il doit passer par des abstractions comme :

```text
ITicketClient
```

avec une implémentation serveur et une implémentation HTTP cliente.

Les paramètres traversant une frontière Static vers Interactive doivent être sérialisables.

Un enfant ne peut pas adopter un autre mode interactif que son parent interactif.

Les composants frères peuvent en revanche utiliser des modes différents.

Enfin, le navigateur n’est jamais une frontière de sécurité fiable.

Même en Interactive WebAssembly ou Auto, l’API doit vérifier :

```text
l’authentification ;
les rôles ;
la propriété du ticket ;
la validité des données.
```

La phrase essentielle du chapitre est :

> **L’approche hybride Blazor ne consiste pas à choisir un mode unique pour toute l’application, mais à placer chaque composant dans l’environnement d’exécution le plus adapté, tout en conservant la sécurité et les données sensibles sur le serveur.**
