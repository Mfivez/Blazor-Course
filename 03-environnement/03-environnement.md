# Cours 3 — C#, .NET, ASP.NET Core, Razor et Blazor

Dans le chapitre précédent, nous avons suivi le trajet d’une application web entre le navigateur et le serveur.

Nous savons maintenant qu’un navigateur demande une ressource, qu’un serveur traite cette demande, puis qu’une réponse est renvoyée sous forme de HTML, de données JSON ou d’autres fichiers.

Il reste une difficulté importante : dans un projet Blazor, nous rencontrons beaucoup de noms différents.

On parle de :

![Rôle de C#, .NET, ASP.NET Core, Razor, Blazor et WebAssembly](ressources/carte-csharp-dotnet-aspnet-razor-blazor.png)

Ces mots sont liés, mais ils ne désignent pas la même chose.

L’objectif de ce chapitre est de remettre chaque élément à sa place.

---

# 1. C# est un langage de programmation

Commençons par C#.

C# se prononce généralement :

> C sharp

C# est un **langage de programmation**.

Un langage de programmation permet à un développeur d’écrire des instructions compréhensibles par un humain, puis transformables en instructions exécutables par une machine.

Voici du C# :

```csharp
string name = "Alice";
int ticketCount = 3;
bool isConnected = true;
```

Ce code déclare trois variables.

La première contient du texte :

```csharp
string name = "Alice";
```

Le mot `string` signifie que la variable contient une chaîne de caractères, donc du texte.

La deuxième contient un nombre entier :

```csharp
int ticketCount = 3;
```

Le mot `int` vient d’`integer`, qui signifie entier.

La troisième contient une valeur vraie ou fausse :

```csharp
bool isConnected = true;
```

Le mot `bool` désigne une valeur booléenne.

Une valeur booléenne ne peut avoir que deux états :

```text
true  = vrai
false = faux
```

C# fournit une syntaxe pour écrire des variables, des conditions, des boucles, des méthodes et des classes.

Mais C# n’est pas, à lui seul, un programme capable de fonctionner.

Il faut un environnement qui sache compiler et exécuter ce code.

Cet environnement est fourni par .NET.

---

# 2. Une instruction et une méthode

Avant de parler de .NET, observons un morceau de C# un peu plus complet.

```csharp
private int ticketCount = 0;

private void CreateTicket()
{
    ticketCount++;
}
```

La première ligne crée une variable :

```csharp
private int ticketCount = 0;
```

Elle signifie :

> Ce composant possède une variable privée appelée `ticketCount`, contenant un nombre entier, initialisé à zéro.

La méthode est ensuite définie ainsi :

```csharp
private void CreateTicket()
{
    ticketCount++;
}
```

Une **méthode** est un bloc d’instructions auquel on donne un nom.

Ici, la méthode s’appelle :

```text
CreateTicket
```

Quand cette méthode est exécutée, elle augmente `ticketCount` d’une unité.

Cette écriture :

```csharp
ticketCount++;
```

est une version courte de :

```csharp
ticketCount = ticketCount + 1;
```

Si `ticketCount` vaut zéro, il passe à un.

S’il vaut cinq, il passe à six.

C# nous permet donc d’exprimer la logique du programme dans une forme relativement proche du langage humain.

---

# 3. Qu’est-ce que .NET ?

.NET est une **plateforme de développement et d’exécution**.

Cette définition peut sembler abstraite. Décomposons-la.

Une plateforme comme .NET fournit notamment :

* un moteur pour exécuter du code ;
* un compilateur ;
* des bibliothèques déjà écrites ;
* des outils pour créer, tester et publier une application ;
* des frameworks spécialisés pour le Web, le bureau ou le mobile.

On peut imaginer la relation suivante :

```text
C#
= la langue dans laquelle on écrit

.NET
= l’environnement qui permet de construire et d’exécuter
  les programmes écrits dans cette langue
```

Prenons une analogie.

Imaginons que C# soit une partition musicale.

La partition décrit ce qui doit être joué, mais elle ne produit aucun son par elle-même.

.NET représente l’ensemble qui permet d’interpréter cette partition :

```text
Partition
Musiciens
Instruments
Règles d’exécution
Bibliothèque de morceaux
```

La comparaison n’est pas parfaite, mais elle permet de comprendre que C# et .NET ont des rôles différents.

C# décrit les instructions.

.NET fournit ce qui est nécessaire pour les transformer et les exécuter.

---

# 4. Le SDK .NET

Lorsque tu installes .NET pour développer, tu installes généralement le **SDK .NET**.

SDK signifie :

```text
Software Development Kit
```

On peut le traduire par :

> kit de développement logiciel

Le SDK contient les outils nécessaires pour créer une application.

Il permet notamment d’utiliser des commandes comme :

```bash
dotnet new
dotnet build
dotnet run
dotnet test
dotnet publish
```

Observons leur rôle.

La commande :

```bash
dotnet new
```

permet de créer un nouveau projet à partir d’un modèle.

La commande :

```bash
dotnet build
```

compile le projet.

La commande :

```bash
dotnet run
```

compile puis démarre l’application.

La commande :

```bash
dotnet test
```

exécute les tests automatisés.

La commande :

```bash
dotnet publish
```

prépare les fichiers destinés à être installés sur un serveur.

Le SDK est donc principalement destiné aux développeurs.

---

# 5. Le runtime .NET

Le SDK contient notamment le runtime, mais le runtime a un rôle plus précis.

Le **runtime .NET** est l’environnement qui exécute l’application une fois celle-ci compilée.

Runtime signifie approximativement :

> environnement d’exécution

Quand une application .NET fonctionne, le runtime intervient pour :

* charger le code ;
* exécuter les instructions ;
* gérer la mémoire ;
* gérer les erreurs ;
* fournir les types de base ;
* communiquer avec le système d’exploitation.

Nous pouvons représenter le trajet ainsi :

```text
Code C#
   ↓
Compilation
   ↓
Code .NET compilé
   ↓
Runtime .NET
   ↓
Exécution sur la machine
```

Le SDK sert à développer.

Le runtime sert à exécuter.

![Différence entre le SDK .NET et le runtime .NET](ressources/sdk-runtime-dotnet.png)

Le SDK contient généralement le runtime, car un développeur doit pouvoir exécuter ce qu’il construit.

---

# 6. Qu’est-ce que la compilation ?

Le processeur de l’ordinateur ne comprend pas directement du code comme :

```csharp
ticketCount++;
```

Ce code a été écrit pour être lisible par un développeur.

Il doit être transformé.

Cette transformation s’appelle la **compilation**.

Un programme appelé compilateur lit le code source et produit une autre représentation.

Dans le cas habituel de .NET, le code C# est d’abord transformé en un langage intermédiaire.

![Compilation du code C# en IL puis exécution par le runtime .NET](ressources/compilation-csharp-il-runtime.png)

On appelle souvent ce langage intermédiaire :

```text
IL
```

IL signifie :

```text
Intermediate Language
```

c’est-à-dire :

> langage intermédiaire

Le code n’est alors plus du C# lisible comme celui que tu écris, mais il n’est pas non plus encore le code machine définitif d’un processeur particulier.

Le runtime .NET sait ensuite exécuter ce code intermédiaire.

---

# 7. Pourquoi passer par un langage intermédiaire ?

Les ordinateurs peuvent utiliser des systèmes et des processeurs différents.

On peut avoir :

* Windows sur un processeur Intel ;
* Linux sur un processeur AMD ;
* macOS sur un processeur Apple ;
* un serveur utilisant une architecture ARM.

Si le compilateur C# produisait immédiatement un programme destiné à une seule machine, il faudrait produire une version différente pour chaque environnement.

Le langage intermédiaire permet de séparer partiellement le code écrit par le développeur de la machine réelle.

```text
Code C#
   ↓
Code intermédiaire .NET
   ↓
Runtime adapté à Windows, Linux ou macOS
   ↓
Instructions adaptées à la machine
```

C’est l’une des raisons pour lesquelles les applications .NET modernes peuvent fonctionner sur plusieurs systèmes.

---

# 8. Les fichiers `.dll`

Après la compilation d’un projet .NET, tu trouveras souvent des fichiers portant l’extension :

```text
.dll
```

Par exemple :

```text
HelpDesk.dll
HelpDesk.Client.dll
```

Ces fichiers sont des **assemblies .NET**.

Une assembly peut contenir :

* des classes ;
* des méthodes ;
* des composants ;
* du code intermédiaire ;
* des informations décrivant le contenu du programme.

Le mot `assembly` peut être traduit par assemblage.

Il faut toutefois éviter une confusion avec WebAssembly.

![Fichiers DLL, assemblies .NET et distinction avec WebAssembly](ressources/dll-assemblies-dotnet.png)

Les deux mots contiennent “assembly”, mais ce ne sont pas les mêmes notions.

Dans Blazor WebAssembly, les assemblies .NET de l’application peuvent être téléchargées dans le navigateur et exécutées par le runtime .NET adapté à WebAssembly.

---

# 9. Les bibliothèques .NET

.NET fournit une grande quantité de code déjà écrit.

Par exemple, lorsque nous utilisons :

```csharp
List<string> names = new();
```

nous n’avons pas besoin de programmer nous-mêmes toute la logique d’une liste.

La classe `List<T>` est fournie par les bibliothèques .NET.

Même chose pour :

```csharp
DateTime.Now
```

qui permet de récupérer la date et l’heure actuelles.

Ou pour :

```csharp
HttpClient
```

qui permet d’envoyer des requêtes HTTP.

Une **bibliothèque** est donc un ensemble de fonctionnalités réutilisables.

Sans ces bibliothèques, nous devrions recréer énormément de mécanismes élémentaires.

On peut visualiser .NET ainsi :

```text
.NET
├── Runtime
│   Exécute le code
│
├── Compilateurs et outils
│   Construisent l’application
│
└── Bibliothèques
    Fournissent du code réutilisable
```

---

# 10. Qu’est-ce qu’ASP.NET Core ?

.NET est une plateforme générale.

Elle peut servir à créer :

* une application de bureau ;
* un service ;
* une application mobile ;
* une API ;
* une application web ;
* un programme en ligne de commande.

Pour construire des applications web, .NET fournit un framework spécialisé :

```text
ASP.NET Core
```

ASP.NET Core permet notamment de :

* démarrer un serveur web ;
* recevoir des requêtes HTTP ;
* gérer des URL ;
* produire des réponses ;
* créer des API ;
* authentifier des utilisateurs ;
* gérer des cookies ;
* utiliser des services ;
* héberger une application Blazor.

Nous pouvons donc représenter la relation suivante :

```text
.NET
└── ASP.NET Core
    └── outils spécialisés pour le Web
```

ASP.NET Core est construit sur .NET.

Il utilise le runtime .NET, les bibliothèques .NET et le langage C#.

---

# 11. Un exemple ASP.NET Core minimal

Voici une application ASP.NET Core extrêmement simple :

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("/", () => "Bonjour");

app.Run();
```

Même si tu ne comprends pas encore chaque ligne, observons l’idée générale.

Cette instruction :

```csharp
var builder = WebApplication.CreateBuilder(args);
```

prépare la création de l’application web.

Cette instruction :

```csharp
var app = builder.Build();
```

construit l’application.

Cette instruction :

```csharp
app.MapGet("/", () => "Bonjour");
```

dit :

> Quand le serveur reçoit une requête HTTP GET vers `/`, réponds avec le texte “Bonjour”.

Enfin :

```csharp
app.Run();
```

démarre l’application et la met en attente de requêtes.

Le fonctionnement devient :

```text
Navigateur
    ↓ GET /
Application ASP.NET Core
    ↓
Réponse : Bonjour
```

ASP.NET Core est donc la partie qui sait communiquer avec le Web.

---

# 12. Qu’est-ce que Blazor dans cet ensemble ?

Blazor est un framework d’interface web construit sur .NET et intégré à ASP.NET Core.

Il permet de créer des interfaces avec des composants.

![Articulation entre .NET, ASP.NET Core, Blazor et Razor](ressources/articulation-aspnet-blazor-razor.png)

ASP.NET Core s’occupe de l’application web au sens large :

* serveur ;
* HTTP ;
* routage ;
* sécurité ;
* API ;
* configuration.

Blazor s’occupe plus spécifiquement de l’interface composée de composants :

* boutons ;
* formulaires ;
* pages ;
* menus ;
* listes ;
* événements ;
* mise à jour de l’écran.

Dans une application réelle, les deux travaillent ensemble.

---

# 13. Qu’est-ce que Razor ?

Razor est une syntaxe qui permet de combiner du HTML et du C#.

Prenons ce composant :

```razor
<h1>Tickets</h1>

<p>Nombre de tickets : @ticketCount</p>

<button @onclick="CreateTicket">
    Créer
</button>

@code {
    private int ticketCount = 0;

    private void CreateTicket()
    {
        ticketCount++;
    }
}
```

Le HTML contient :

```razor
<h1>Tickets</h1>
```

et :

```razor
<button>
    Créer
</button>
```

Le C# contient :

```csharp
private int ticketCount = 0;
```

et :

```csharp
private void CreateTicket()
{
    ticketCount++;
}
```

Razor permet de relier les deux.

La syntaxe :

```razor
@ticketCount
```

signifie :

> Insère ici la valeur de la variable C# `ticketCount`.

La syntaxe :

```razor
@onclick="CreateTicket"
```

signifie :

> Lorsque l’utilisateur clique sur ce bouton, demande à Blazor d’appeler la méthode C# `CreateTicket`.

Le bloc :

```razor
@code {
}
```

contient les membres C# du composant.

Il peut contenir :

* des variables ;
* des propriétés ;
* des méthodes ;
* du code d’initialisation.

---

# 14. Razor n’est pas un langage totalement séparé

Il est tentant de dire :

> Razor est un nouveau langage.

Ce n’est pas tout à fait la meilleure façon de le comprendre.

Razor est surtout une **syntaxe de modèle** qui permet de passer naturellement du HTML au C#.

Par exemple :

```razor
@if (ticketCount == 0)
{
    <p>Aucun ticket.</p>
}
else
{
    <p>@ticketCount tickets disponibles.</p>
}
```

La partie :

```csharp
if (ticketCount == 0)
```

est une condition C#.

Les balises :

```razor
<p>Aucun ticket.</p>
```

sont du HTML.

Razor organise la combinaison.

Le caractère `@` indique fréquemment que nous passons du contenu HTML vers une expression ou une instruction C#.

---

# 15. Comment un fichier `.razor` devient-il du C# ?

Un fichier `.razor` n’est pas exécuté tel quel par le processeur.

Pendant la compilation, les outils Razor transforment le composant en une classe C#.

Prenons :

```razor
<p>@message</p>

<button @onclick="SayHello">
    Dire bonjour
</button>

@code {
    private string message = "";

    private void SayHello()
    {
        message = "Bonjour";
    }
}
```

On peut imaginer qu’il devient approximativement quelque chose comme :

```csharp
public partial class HelloComponent : ComponentBase
{
    private string message = "";

    private void SayHello()
    {
        message = "Bonjour";
    }

    protected override void BuildRenderTree(...)
    {
        // Création du paragraphe
        // Affichage de message
        // Création du bouton
        // Association du clic avec SayHello
    }
}
```

Ce code est volontairement simplifié.

L’idée importante est la suivante :

> Le HTML Razor et le bloc `@code` deviennent des parties d’une même classe C#.

![Transformation d’un fichier Razor en classe C# pendant la compilation](ressources/compilation-razor-classe-csharp.png)

C’est précisément pour cela que le markup peut utiliser une méthode privée.

```razor
<button @onclick="SayHello">
```

La méthode `SayHello` appartient à la même instance de composant que le bouton décrit par le markup.

---

# 16. Qu’est-ce qu’une classe ?

Puisque nous parlons de classes, prenons le temps de définir le terme correctement.

Une classe est un plan décrivant :

* les données d’un objet ;
* les actions que cet objet peut effectuer.

Voici une classe simple :

```csharp
public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public bool IsClosed { get; set; }

    public void Close()
    {
        IsClosed = true;
    }
}
```

Cette classe indique qu’un ticket possède :

* un identifiant ;
* un titre ;
* un état ouvert ou fermé ;
* une méthode permettant de le fermer.

Nous pouvons ensuite créer un objet :

```csharp
var ticket = new Ticket();
```

Cet objet est une instance de la classe `Ticket`.

Nous pouvons lui attribuer un titre :

```csharp
ticket.Title = "Imprimante bloquée";
```

Puis fermer le ticket :

```csharp
ticket.Close();
```

Après cet appel :

```csharp
ticket.IsClosed
```

vaut `true`.

Dans Blazor, chaque composant est lui aussi représenté par une classe.

Quand Blazor affiche un composant, il crée une instance de cette classe.

![Relation entre une classe, un objet et ComponentBase](ressources/classe-objet-componentbase.png)

---

# 17. Qu’est-ce que `ComponentBase` ?

Les composants Blazor héritent généralement d’une classe fournie par Blazor :

```text
ComponentBase
```

Cette classe fournit le fonctionnement de base d’un composant.

Elle permet notamment à Blazor de gérer :

* l’initialisation ;
* les paramètres ;
* le rendu ;
* la mise à jour ;
* le cycle de vie.

Quand ton composant est transformé en classe, il ressemble conceptuellement à :

```csharp
public class TicketCounter : ComponentBase
{
}
```

Le mot `ComponentBase` signifie approximativement :

> classe de base pour les composants

Ton composant bénéficie donc d’un ensemble de comportements déjà programmés par le framework.

Tu n’as pas besoin d’écrire toi-même toute la mécanique de rendu.

---

# 18. Qu’est-ce qu’un framework ?

Nous avons utilisé plusieurs fois le mot framework.

Un framework est un ensemble structuré de code et de conventions qui organise l’application.

Une bibliothèque classique est généralement appelée par ton code.

Par exemple :

```csharp
var result = Math.Round(4.7);
```

Ton code appelle la bibliothèque `Math`.

Avec un framework, le rapport est souvent plus large : le framework contrôle une partie du fonctionnement général et appelle ton code au moment approprié.

Dans Blazor :

```razor
<button @onclick="CreateTicket">
```

tu indiques à Blazor quelle méthode utiliser.

Mais c’est Blazor qui :

* détecte l’événement ;
* appelle la méthode ;
* relance le rendu ;
* calcule les modifications ;
* actualise l’interface.

Tu ne contrôles pas manuellement chaque étape.

Le framework te demande surtout d’écrire :

* l’état ;
* le markup ;
* les comportements spécifiques.

Il prend en charge l’infrastructure générale.

---

# 19. Le cycle d’un clic dans Blazor

Reprenons ce composant :

```razor
<p>Nombre : @count</p>

<button @onclick="Increment">
    Ajouter
</button>

@code {
    private int count = 0;

    private void Increment()
    {
        count++;
    }
}
```

Au démarrage, `count` vaut zéro.

Blazor produit donc une interface ressemblant à :

```text
Nombre : 0
[Ajouter]
```

L’utilisateur clique.

Blazor détecte l’événement du bouton.

Il appelle :

```csharp
Increment();
```

La méthode exécute :

```csharp
count++;
```

La valeur passe à un.

Blazor comprend que l’état du composant a changé.

Il relance le rendu logique du composant.

Il compare l’ancienne représentation :

```text
Nombre : 0
```

avec la nouvelle :

```text
Nombre : 1
```

Il demande ensuite au navigateur de modifier la partie concernée.

Le cycle complet est donc :

![Cycle complet d’un clic et mise à jour d’un composant Blazor](ressources/cycle-clic-blazor.png)

Ce cycle est au cœur de Blazor.

---

# 20. Où le C# s’exécute-t-il ?

À ce stade, nous devons séparer deux questions.

La première est :

> Dans quel langage le composant est-il écrit ?

La réponse est :

```text
C# avec la syntaxe Razor
```

La deuxième est :

> Sur quelle machine ce code C# s’exécute-t-il ?

La réponse dépend du mode de rendu.

En Interactive Server, le code C# du composant s’exécute sur le serveur.

En Interactive WebAssembly, le code C# du composant s’exécute dans le navigateur.

![Comparaison entre Interactive Server et Interactive WebAssembly](ressources/interactive-server-webassembly.png)

Le composant peut être écrit presque de la même façon, mais l’endroit où il fonctionne change.

C’est l’une des caractéristiques majeures de Blazor.

---

# 21. Le rôle de WebAssembly dans cette architecture

Un navigateur ne sait pas naturellement exécuter directement un fichier C#.

Pour faire fonctionner .NET dans le navigateur, Blazor WebAssembly utilise un runtime .NET adapté à WebAssembly.

Nous obtenons :

```text
Code C#
    ↓ compilation
Assembly .NET
    ↓
Runtime .NET dans le navigateur
    ↓
WebAssembly
    ↓
Exécution
```

WebAssembly ne remplace donc ni C# ni .NET.

Il fournit l’environnement bas niveau permettant au runtime .NET de fonctionner dans le navigateur.

```text
C#
= le langage

.NET
= le moteur et les bibliothèques

Blazor
= le framework d’interface

Razor
= la syntaxe HTML + C#

WebAssembly
= la technologie permettant notamment à .NET
  de fonctionner dans le navigateur
```

---

# 22. Le rôle d’ASP.NET Core dans une Blazor Web App

Dans une Blazor Web App moderne, ASP.NET Core peut s’occuper de nombreux aspects.

Il peut :

* recevoir la première requête ;
* produire le HTML initial ;
* héberger les fichiers de l’application ;
* gérer l’authentification ;
* exposer des API ;
* exécuter des composants Interactive Server ;
* envoyer les fichiers nécessaires à WebAssembly ;
* communiquer avec une base de données.

Blazor n’est donc pas isolé.

Il vit dans un environnement ASP.NET Core.

![Rôle d’ASP.NET Core dans une Blazor Web App](ressources/role-aspnet-core-blazor-web-app.png)

---

# 23. Exemple complet : afficher les tickets

Imaginons ce composant :

```razor
@page "/tickets"

<h1>Mes tickets</h1>

@if (tickets.Count == 0)
{
    <p>Aucun ticket disponible.</p>
}
else
{
    <ul>
        @foreach (var ticket in tickets)
        {
            <li>@ticket.Title</li>
        }
    </ul>
}

@code {
    private List<Ticket> tickets =
    [
        new Ticket
        {
            Id = 1,
            Title = "Imprimante bloquée"
        },
        new Ticket
        {
            Id = 2,
            Title = "Mot de passe oublié"
        }
    ];
}
```

Observons le rôle de chaque technologie.

C# décrit le modèle et les données :

```csharp
private List<Ticket> tickets = ...
```

Razor permet d’écrire une condition :

```razor
@if (tickets.Count == 0)
```

et une boucle :

```razor
@foreach (var ticket in tickets)
```

Le HTML décrit la liste :

```razor
<ul>
    <li>@ticket.Title</li>
</ul>
```

Blazor exécute le composant et gère son rendu.

ASP.NET Core héberge l’application et répond aux requêtes.

.NET fournit le runtime et les bibliothèques.

Le navigateur affiche le résultat.

Voici toute la chaîne :

```text
Développeur écrit du C# et du Razor
              ↓
Les outils .NET compilent le projet
              ↓
ASP.NET Core démarre l’application web
              ↓
Blazor exécute le composant
              ↓
Le navigateur reçoit et affiche l’interface
```

---

# 24. La carte mentale définitive

Voici la relation à retenir.

```text
C#
│
│ Langage de programmation
│
└── utilisé avec .NET
        │
        │ Plateforme, runtime, outils et bibliothèques
        │
        └── contient ASP.NET Core
                │
                │ Framework web
                │
                └── contient Blazor
                        │
                        │ Framework d’interface par composants
                        │
                        └── utilise Razor
                                │
                                │ Syntaxe HTML + C#
                                │
                                └── peut utiliser WebAssembly
                                    pour exécuter .NET
                                    dans le navigateur
```

Tu peux aussi la formuler oralement ainsi :

> J’écris mon comportement avec le langage C#. Ce code fonctionne grâce à la plateforme .NET. Pour construire une application web, j’utilise ASP.NET Core. Pour construire son interface à base de composants, j’utilise Blazor. Les composants utilisent la syntaxe Razor pour mélanger HTML et C#. Lorsqu’un composant doit fonctionner directement dans le navigateur, Blazor peut utiliser un runtime .NET adapté à WebAssembly.

---

# Ce qu’il faut retenir

C# est le langage dans lequel nous écrivons nos variables, nos méthodes, nos classes et notre logique.

.NET est la plateforme qui compile et exécute ce code, tout en fournissant des outils et des bibliothèques.

Le SDK .NET sert à construire, tester et publier l’application.

Le runtime .NET sert à exécuter l’application.

ASP.NET Core est le framework .NET spécialisé dans le Web.

Blazor est le framework ASP.NET Core utilisé pour construire des interfaces avec des composants.

Razor est la syntaxe qui mélange HTML et C# dans les fichiers `.razor`.

Un composant Razor est transformé en classe C# pendant la compilation.

WebAssembly permet notamment à un runtime .NET de fonctionner dans le navigateur.

La phrase essentielle du chapitre est :

> **C# est le langage, .NET est la plateforme, ASP.NET Core gère l’application web, Blazor construit l’interface en composants, et Razor permet de relier le HTML au code C#.**

Le prochain chapitre portera sur les bases de C# réellement nécessaires pour lire et écrire un composant Blazor : variables, types, méthodes, conditions, classes, objets et listes.
