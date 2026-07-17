# Cours 5 — Créons notre première application Blazor

Jusqu’à maintenant, nous avons surtout étudié les fondations.

Nous savons ce qu’est Blazor, pourquoi il a été créé, comment un navigateur communique avec un serveur et comment C#, .NET, ASP.NET Core et Razor s’articulent.

Il est temps de construire quelque chose.

Nous allons créer une petite application appelée :

```text
MiniHelpDesk
```

Elle sera volontairement très simple au départ. Elle ne possédera ni base de données, ni authentification, ni API, ni intelligence artificielle.

Elle affichera seulement une page d’accueil et une liste de tickets enregistrée directement dans le code.

Cette simplicité est importante. Elle va nous permettre d’observer le fonctionnement de Blazor sans mélanger trop de notions.

À partir de maintenant, chaque nouveau chapitre modifiera ce même projet.

---

# 1. Ce que nous allons construire aujourd’hui

À la fin de ce chapitre, notre application possédera deux pages.

La première sera la page d’accueil :

```text
/
```

La seconde affichera les tickets :

```text
/tickets
```

Le menu permettra de passer de l’une à l’autre.

La page des tickets affichera deux incidents fictifs :

```text
Imprimante bloquée
Mot de passe oublié
```

Nous n’ajouterons pas encore de boutons ou de champs de saisie. Nous commencerons par afficher des données, puis nous ajouterons l’interactivité dans les chapitres suivants.

Le résultat conceptuel sera le suivant :

```text
MiniHelpDesk
│
├── Accueil
│
└── Tickets
    ├── Imprimante bloquée
    └── Mot de passe oublié
```

---

# 2. Les outils que nous allons utiliser

Nous allons créer le projet avec le terminal et les commandes .NET.

Cela ne signifie pas que Visual Studio est inutile. Tu peux parfaitement ouvrir et modifier le projet avec Visual Studio ou Visual Studio Code.

Nous utilisons le terminal parce qu’il nous permet de voir clairement les actions réalisées :

```text
Créer le projet
Compiler le projet
Démarrer le projet
Arrêter le projet
```

Les commandes seront les mêmes sous Windows, macOS et Linux.

Sous Windows, tu peux utiliser :

```text
PowerShell
Terminal Windows
Terminal intégré de Visual Studio
Terminal intégré de Visual Studio Code
```

Le terminal est simplement une fenêtre dans laquelle nous écrivons des instructions textuelles à destination de l’ordinateur.

---

# 3. Vérifier que le SDK .NET est installé

Ouvre un terminal et écris :

```bash
dotnet --version
```

Puis appuie sur Entrée.

La commande demande :

> Quelle version du SDK .NET est actuellement utilisée ?

Tu devrais obtenir un nombre ressemblant à ceci :

```text
10.0.100
```

ou :

```text
10.0.2xx
```

Le nombre exact peut varier.

Ce qui nous intéresse surtout est le début :

```text
10.0
```

Cela signifie que le SDK .NET 10 est disponible.

Notre cursus utilise des projets ciblant :

```text
net10.0
```

Il est donc préférable d’utiliser le SDK .NET 10 pour obtenir une structure comparable.

## Si la commande n’est pas reconnue

Tu pourrais obtenir un message semblable à :

```text
'dotnet' n’est pas reconnu en tant que commande
```

ou :

```text
dotnet: command not found
```

Cela signifie généralement que le SDK .NET n’est pas installé, ou que le système ne sait pas où le trouver.

Il faut dans ce cas installer le **SDK**, et pas uniquement le runtime.

Rappelle-toi la différence :

```text
Runtime .NET
= permet principalement d’exécuter une application

SDK .NET
= permet de créer, compiler, tester et exécuter
  une application pendant son développement
```

Après l’installation, ferme puis rouvre le terminal avant de relancer :

```bash
dotnet --version
```

---

# 4. Choisir l’emplacement du projet

Le projet doit être créé dans un dossier de travail.

Par exemple, tu peux créer un dossier appelé :

```text
CoursBlazor
```

Sous Windows, il pourrait se trouver ici :

```text
C:\Projets\CoursBlazor
```

Sous macOS ou Linux :

```text
~/Projets/CoursBlazor
```

Déplace-toi dans ce dossier avec la commande `cd`.

Exemple sous Windows :

```powershell
cd C:\Projets\CoursBlazor
```

Exemple sous macOS ou Linux :

```bash
cd ~/Projets/CoursBlazor
```

`cd` signifie :

```text
change directory
```

Autrement dit :

> change de dossier courant.

Le terminal travaille toujours depuis un emplacement précis. Lorsque nous créerons notre projet, il sera placé dans l’emplacement actuel.

---

# 5. Créer le projet Blazor

Exécute maintenant cette commande :

```bash
dotnet new blazor -o MiniHelpDesk --interactivity Server --all-interactive
```

Prenons le temps de lire chaque partie.

## `dotnet`

```bash
dotnet
```

indique que nous voulons utiliser les outils du SDK .NET.

## `new`

```bash
new
```

signifie que nous voulons créer un nouvel élément à partir d’un modèle.

## `blazor`

```bash
blazor
```

est le nom du modèle **Blazor Web App**.

Un modèle est une structure de départ préparée par .NET. Il évite de créer manuellement tous les fichiers techniques nécessaires.

Le modèle Blazor Web App est le modèle recommandé pour les nouveaux développements Blazor avec .NET moderne. Il peut prendre en charge le rendu serveur et, lorsqu’on l’active, le rendu WebAssembly.

## `-o MiniHelpDesk`

```bash
-o MiniHelpDesk
```

demande de placer le projet dans un nouveau dossier appelé `MiniHelpDesk`.

L’option `-o` est une forme courte de :

```text
--output
```

C’est-à-dire :

> dossier de sortie.

## `--interactivity Server`

```bash
--interactivity Server
```

indique que l’interactivité de notre première application sera exécutée sur le serveur.

Nous étudierons ce fonctionnement en profondeur plus tard.

Pour l’instant, cela signifie que lorsque nous ajouterons des boutons et des champs interactifs, leurs méthodes C# pourront être exécutées sur le serveur.

Le modèle accepte notamment les options `None`, `Server`, `WebAssembly` et `Auto`. `Server` est le choix par défaut.

## `--all-interactive`

```bash
--all-interactive
```

demande de rendre globalement les pages interactives.

Sans cette option, nous pourrions choisir le mode page par page ou composant par composant.

Nous utilisons l’interactivité globale au début du cours afin de nous concentrer sur Razor, les événements et les composants sans devoir répéter immédiatement une directive de mode de rendu dans chaque page.

Plus tard, quand nous étudierons l’approche hybride, nous modifierons cette configuration afin de choisir les modes plus précisément.

La commande entière peut donc se lire ainsi :

> Utilise .NET pour créer une Blazor Web App appelée `MiniHelpDesk`, configurée avec l’interactivité serveur pour l’ensemble de l’application.

---

![Commandes pour créer et lancer une première application Blazor](ressources/creation-lancement-application-blazor.png)

# 6. Observer le résultat de la création

Après quelques instants, le terminal devrait afficher un message indiquant que le projet a été créé.

Tu verras probablement aussi une étape appelée :

```text
Restore
```

ou :

```text
Restauration
```

La restauration consiste à télécharger ou retrouver les dépendances nécessaires au projet.

Une dépendance est un ensemble de fonctionnalités externes utilisé par notre application.

Après la commande, ton dossier doit ressembler à ceci :

```text
CoursBlazor
└── MiniHelpDesk
    ├── Components
    ├── Properties
    ├── wwwroot
    ├── appsettings.json
    ├── MiniHelpDesk.csproj
    └── Program.cs
```

La structure exacte peut légèrement varier selon la version précise du SDK, car les modèles évoluent avec .NET. Les rôles essentiels des fichiers restent cependant les mêmes.

---

# 7. Entrer dans le dossier du projet

Le terminal se trouve encore dans le dossier parent.

Entre dans `MiniHelpDesk` :

```bash
cd MiniHelpDesk
```

Tu peux vérifier le contenu du dossier.

Sous Windows PowerShell :

```powershell
dir
```

Sous macOS ou Linux :

```bash
ls
```

Tu dois notamment retrouver :

```text
Program.cs
MiniHelpDesk.csproj
Components
wwwroot
```

Le terminal est maintenant placé à la racine du projet.

C’est depuis cet emplacement que nous allons le compiler et le démarrer.

---

# 8. Démarrer l’application

Exécute :

```bash
dotnet run
```

Le terminal devrait afficher des informations ressemblant à ceci :

```text
Building...
Now listening on: https://localhost:7001
Now listening on: http://localhost:5001
Application started.
```

Les numéros exacts seront probablement différents sur ton ordinateur.

La première ligne importante est :

```text
Building...
```

Cela signifie que .NET compile le projet.

Il transforme notamment :

* les fichiers C# ;
* les fichiers Razor ;
* la configuration du projet ;

en éléments exécutables.

La seconde information importante est l’adresse :

```text
https://localhost:7001
```

Copie l’adresse affichée par ton terminal et ouvre-la dans le navigateur.

---

# 9. Que signifie `localhost` ?

L’adresse peut ressembler à :

```text
https://localhost:7123
```

Décomposons-la.

```text
https
```

est le protocole sécurisé utilisé pour communiquer avec l’application.

```text
localhost
```

désigne ton propre ordinateur.

Quand tu utilises `localhost`, le navigateur ne contacte pas un serveur distant sur Internet. Il contacte un programme actuellement exécuté sur ta machine.

On peut traduire mentalement :

```text
localhost
= cet ordinateur
```

La partie située après les deux-points :

```text
:7123
```

est le **port**.

---

# 10. Qu’est-ce qu’un port ?

Un ordinateur peut faire fonctionner plusieurs programmes réseau en même temps.

Par exemple :

```text
Une application web
Une base de données
Un serveur de messagerie
Un autre projet web
```

Tous utilisent la même machine, mais ils doivent pouvoir être distingués.

Le port joue le rôle d’un numéro de porte.

Imaginons un immeuble :

```text
Adresse de l’immeuble : localhost

Porte 5001 : première application
Porte 7123 : MiniHelpDesk
Porte 8080 : autre service
```

L’adresse :

```text
https://localhost:7123
```

signifie donc :

> Contacte de manière sécurisée l’application qui écoute sur la porte numéro 7123 de mon ordinateur.

Ton numéro de port peut être différent de celui montré dans ce cours. Utilise toujours celui affiché par ton propre terminal.

---

# 11. Ce qui vient de se produire

Lorsque tu as exécuté :

```bash
dotnet run
```

.NET a lu :

```text
MiniHelpDesk.csproj
```

Il a compilé le projet.

Il a ensuite exécuté :

```text
Program.cs
```

`Program.cs` a préparé puis démarré l’application ASP.NET Core.

L’application a commencé à écouter sur une adresse locale.

Lorsque tu as ouvert cette adresse, le navigateur a envoyé une requête HTTP à l’application.

L’application a sélectionné la page d’accueil et a renvoyé le contenu nécessaire.

```text
dotnet run
    ↓
Compilation
    ↓
Exécution de Program.cs
    ↓
Démarrage du serveur local
    ↓
Le navigateur demande /
    ↓
Blazor sélectionne la page d’accueil
    ↓
La page est affichée
```

Tu viens donc de créer et d’exécuter une véritable application web.

---

# 12. Arrêter l’application

Reviens dans le terminal.

Pour arrêter le serveur, utilise généralement :

```text
Ctrl + C
```

Cela signifie qu’il faut maintenir la touche `Ctrl`, puis appuyer sur `C`.

Le terminal reprend alors le contrôle.

L’application n’est plus accessible tant que tu ne relances pas :

```bash
dotnet run
```

Il faut distinguer :

```text
Fermer l’onglet du navigateur
```

et :

```text
Arrêter le serveur
```

Fermer l’onglet ne met pas nécessairement fin à l’application.

Le programme continue à fonctionner dans le terminal jusqu’à son arrêt.

---

# 13. Ouvrir le projet dans un éditeur

Tu peux maintenant ouvrir le dossier `MiniHelpDesk` avec ton environnement de développement.

Avec Visual Studio, ouvre le fichier :

```text
MiniHelpDesk.csproj
```

ou le dossier du projet.

Avec Visual Studio Code, depuis le terminal placé dans le projet, tu peux utiliser :

```bash
code .
```

si la commande `code` est installée.

Le point :

```text
.
```

signifie :

> le dossier actuel.

La commande demande donc à Visual Studio Code d’ouvrir le dossier dans lequel se trouve le terminal.

---

# 14. Observer la structure créée

Dans l’explorateur de fichiers de ton éditeur, tu dois voir une structure proche de celle-ci :

```text
MiniHelpDesk
│
├── Components
│   ├── Layout
│   │   ├── MainLayout.razor
│   │   ├── MainLayout.razor.css
│   │   ├── NavMenu.razor
│   │   └── NavMenu.razor.css
│   │
│   ├── Pages
│   │   ├── Home.razor
│   │   ├── Counter.razor
│   │   └── Weather.razor
│   │
│   ├── App.razor
│   ├── Routes.razor
│   └── _Imports.razor
│
├── Properties
│   └── launchSettings.json
│
├── wwwroot
│   └── ...
│
├── appsettings.json
├── appsettings.Development.json
├── MiniHelpDesk.csproj
└── Program.cs
```

Le modèle .NET 10 peut aussi inclure un composant de reconnexion et ses fichiers associés. Il sert à informer l’utilisateur lorsqu’une application interactive serveur perd sa connexion avec le serveur. Nous l’étudierons beaucoup plus tard.

Le projet place normalement les composants serveur dans `Components`, les pages routables dans `Components/Pages` et les éléments de disposition dans `Components/Layout`.

---

![Structure et responsabilités des fichiers d’un projet Blazor Web App](ressources/structure-projet-blazor-web-app.png)

# 15. Commencer par `Program.cs`

Ouvre :

```text
Program.cs
```

Tu verras un code ressemblant à ceci :

```csharp
using MiniHelpDesk.Components;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents();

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

Le contenu exact peut varier légèrement, mais le trajet général reste stable.

Ne cherche pas encore à mémoriser toutes les instructions.

Lis simplement le fichier en trois temps.

## Premier temps : préparer les services

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddRazorComponents()
    .AddInteractiveServerComponents();
```

Cette partie prépare l’application et active les fonctionnalités nécessaires aux composants Razor et à l’interactivité serveur.

## Deuxième temps : construire et configurer l’application

```csharp
var app = builder.Build();
```

Puis :

```csharp
app.UseHttpsRedirection();
app.UseAntiforgery();
app.MapStaticAssets();
```

Cette partie configure la manière dont les requêtes sont traitées.

Nous reviendrons sur chaque mécanisme lorsque nous en aurons besoin.

## Troisième temps : relier Blazor et démarrer

```csharp
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.Run();
```

Cette partie indique que :

* `App` est le composant racine ;
* le mode interactif serveur est disponible ;
* l’application doit commencer à écouter les requêtes.

Tu peux pour le moment résumer `Program.cs` ainsi :

> Prépare les fonctionnalités, construit l’application, configure son fonctionnement et démarre le serveur.

---

![Pipeline de démarrage de la Blazor Web App dans Program.cs](ressources/demarrage-program-csharp.png)

# 16. Ouvrir `App.razor`

Ouvre maintenant :

```text
Components/App.razor
```

Ce composant représente l’enveloppe HTML générale.

Tu y trouveras notamment des éléments comme :

```razor
<!DOCTYPE html>
<html lang="en">
```

ou peut-être une langue différente selon le modèle.

Comme notre application sera en français, remplace :

```razor
<html lang="en">
```

par :

```razor
<html lang="fr">
```

Cette information aide notamment les outils d’accessibilité et les moteurs qui analysent le document.

Plus bas, tu trouveras probablement :

```razor
<HeadOutlet @rendermode="InteractiveServer" />
```

et :

```razor
<Routes @rendermode="InteractiveServer" />
```

La forme exacte peut varier.

Grâce à l’option :

```bash
--all-interactive
```

le modèle applique l’interactivité serveur à un niveau élevé de l’application.

Cela nous évitera pour le moment d’ajouter un mode à chaque page.

Nous approfondirons ces lignes lorsque nous étudierons les modes de rendu.

Pour l’instant, retiens ceci :

```text
App.razor
= enveloppe HTML générale de l’application
```

---

# 17. Ouvrir `Routes.razor`

Ouvre :

```text
Components/Routes.razor
```

Tu devrais voir un composant `Router`.

Son travail consiste à observer l’adresse demandée et à sélectionner la page correspondante.

```text
Adresse /
→ Home.razor

Adresse /counter
→ Counter.razor

Adresse /weather
→ Weather.razor
```

Une page devient accessible par une adresse grâce à la directive :

```razor
@page
```

Lors de la compilation, Blazor transforme cette directive en information de route. Au démarrage, le routeur recherche les composants qui possèdent une route et affiche celui qui correspond à l’URL actuelle.

Pour le moment, résume `Routes.razor` ainsi :

> C’est le composant qui choisit la page à afficher en fonction de l’adresse.

---

# 18. Modifier la page d’accueil

Ouvre :

```text
Components/Pages/Home.razor
```

Son contenu peut ressembler à ceci :

```razor
@page "/"

<PageTitle>Home</PageTitle>

<h1>Hello, world!</h1>

Welcome to your new app.
```

Remplace-le par :

```razor
@page "/"

<PageTitle>Mini HelpDesk</PageTitle>

<h1>Mini HelpDesk</h1>

<p>
    Cette application va nous permettre
    d’apprendre Blazor progressivement.
</p>

<p>
    Nous allons construire ensemble
    un petit système de gestion de tickets.
</p>
```

Enregistre le fichier.

Redémarre ensuite le projet :

```bash
dotnet run
```

Ouvre l’adresse affichée par le terminal.

Tu dois maintenant voir :

```text
Mini HelpDesk

Cette application va nous permettre
d’apprendre Blazor progressivement.
```

---

# 19. Comprendre notre première modification

La première ligne est :

```razor
@page "/"
```

Elle indique que ce composant correspond à la racine de l’application.

L’adresse :

```text
https://localhost:7123/
```

se termine par :

```text
/
```

Le routeur cherche donc un composant correspondant à cette route et trouve `Home.razor`.

La ligne :

```razor
<PageTitle>Mini HelpDesk</PageTitle>
```

modifie le texte affiché dans l’onglet du navigateur.

La ligne :

```razor
<h1>Mini HelpDesk</h1>
```

produit le titre principal de la page.

Les balises :

```razor
<p>
```

produisent des paragraphes.

Cette première page ne contient encore aucune variable C# et aucun comportement interactif. C’est un composant Razor constitué principalement de HTML.

---

# 20. Créer notre première page

Nous allons maintenant créer une page nous-mêmes.

Dans le dossier :

```text
Components/Pages
```

crée un nouveau fichier appelé :

```text
Tickets.razor
```

Respecte bien la majuscule.

Le nom d’un composant Razor doit normalement commencer par une majuscule.

Place ce contenu dans le fichier :

```razor
@page "/tickets"

<PageTitle>Tickets</PageTitle>

<h1>Tickets</h1>

<p>
    Aucun ticket n’a encore été ajouté.
</p>
```

Enregistre le fichier.

Si l’application est toujours lancée, ouvre directement :

```text
https://localhost:TON_PORT/tickets
```

Remplace `TON_PORT` par le numéro affiché dans ton terminal.

Par exemple :

```text
https://localhost:7123/tickets
```

Tu dois voir :

```text
Tickets

Aucun ticket n’a encore été ajouté.
```

---

# 21. Comment Blazor a-t-il trouvé cette page ?

Nous n’avons pas modifié `Routes.razor`.

Nous n’avons pas ajouté manuellement `Tickets.razor` dans une liste de pages.

La directive :

```razor
@page "/tickets"
```

a suffi.

Pendant la compilation, Blazor repère les composants possédant `@page`.

Il construit conceptuellement une table de routage :

```text
Route         Composant

/             Home.razor
/counter      Counter.razor
/weather      Weather.razor
/tickets      Tickets.razor
```

Quand le navigateur demande :

```text
/tickets
```

le routeur sélectionne :

```text
Tickets.razor
```

C’est le mécanisme de routage.

---

# 22. Ajouter la page au menu

Notre page existe, mais aucun lien visible ne permet encore de l’ouvrir.

Ouvre :

```text
Components/Layout/NavMenu.razor
```

Tu trouveras plusieurs composants `NavLink`.

Ajoute le bloc suivant à proximité des autres liens :

```razor
<div class="nav-item px-3">
    <NavLink class="nav-link" href="tickets">
        Tickets
    </NavLink>
</div>
```

Enregistre le fichier puis retourne dans le navigateur.

Le menu doit maintenant contenir un lien :

```text
Tickets
```

Clique dessus.

L’adresse du navigateur devient :

```text
/tickets
```

et Blazor affiche `Tickets.razor`.

---

# 23. Le rôle de `NavLink`

`NavLink` est un composant Blazor représentant un lien de navigation.

```razor
<NavLink href="tickets">
    Tickets
</NavLink>
```

La propriété :

```razor
href="tickets"
```

indique la destination.

Le texte situé entre les deux balises est ce que l’utilisateur voit.

```text
Tickets
```

`NavLink` possède également la capacité de détecter que sa destination correspond à la page actuelle.

Il peut alors recevoir automatiquement un style actif.

C’est ce qui permet au menu de signaler visuellement :

> Tu te trouves actuellement sur la page Tickets.

---

# 24. Le rôle du layout

Regarde l’écran.

Lorsque tu passes de l’accueil aux tickets, le menu et la structure générale restent en place.

Seule la zone centrale change.

Cela est rendu possible par :

```text
MainLayout.razor
```

Ouvre :

```text
Components/Layout/MainLayout.razor
```

Tu y trouveras notamment une zone contenant :

```razor
@Body
```

`@Body` représente l’emplacement dans lequel la page sélectionnée est insérée.

Quand la route est `/`, `@Body` contient le résultat de `Home.razor`.

Quand la route est `/tickets`, `@Body` contient le résultat de `Tickets.razor`.

```text
MainLayout
├── Menu permanent
├── En-tête permanent
└── @Body
    └── page actuellement sélectionnée
```

Le layout évite de recopier le menu et la structure commune dans chaque page.

---

![Parcours de l’URL vers la page, le layout et la navigation Blazor](ressources/url-route-page-layout-navigation.png)

# 25. Créer le modèle `Ticket`

Notre page affiche pour le moment :

```text
Aucun ticket n’a encore été ajouté.
```

Nous allons maintenant créer deux tickets fictifs.

Commence par créer un dossier à la racine du projet :

```text
Models
```

La structure devient :

```text
MiniHelpDesk
├── Components
├── Models
├── wwwroot
├── Program.cs
└── ...
```

Dans `Models`, crée un fichier appelé :

```text
Ticket.cs
```

Ajoute ce code :

```csharp
namespace MiniHelpDesk.Models;

public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public bool IsClosed { get; set; }
}
```

---

# 26. Comprendre le namespace

La première ligne est :

```csharp
namespace MiniHelpDesk.Models;
```

Un namespace est un espace de noms.

Il permet d’organiser les classes et d’éviter les confusions entre des classes portant le même nom.

On peut le comparer à une adresse.

```text
Nom de la classe :
Ticket

Adresse complète :
MiniHelpDesk.Models.Ticket
```

Le dossier et le namespace sont souvent organisés de manière similaire, même si C# ne les oblige pas techniquement à être identiques.

Notre classe `Ticket` appartient donc à la zone logique :

```text
MiniHelpDesk.Models
```

---

# 27. Comprendre la classe `Ticket`

La classe contient trois propriétés.

```csharp
public int Id { get; set; }
```

`Id` est l’identifiant numérique du ticket.

```csharp
public string Title { get; set; } = "";
```

`Title` contient son titre.

```csharp
public bool IsClosed { get; set; }
```

`IsClosed` indique si le ticket est fermé.

Un objet concret pourrait donc représenter :

```text
Id       = 1
Title    = "Imprimante bloquée"
IsClosed = false
```

La classe ne représente pas encore un ticket précis. Elle définit le plan commun de tous les tickets.

---

# 28. Rendre le modèle accessible aux composants

Ouvre :

```text
Components/_Imports.razor
```

Ajoute cette ligne :

```razor
@using MiniHelpDesk.Models
```

Le fichier `_Imports.razor` fournit des directives communes aux composants situés dans sa zone.

Grâce à cette ligne, nos pages pourront écrire simplement :

```csharp
Ticket
```

au lieu d’écrire le nom complet :

```csharp
MiniHelpDesk.Models.Ticket
```

C’est un confort de lecture.

---

# 29. Ajouter les tickets à la page

Retourne dans :

```text
Components/Pages/Tickets.razor
```

Remplace tout le contenu par :

```razor
@page "/tickets"

<PageTitle>Tickets</PageTitle>

<h1>Tickets</h1>

<p>
    Nombre de tickets : @tickets.Count
</p>

<ul>
    @foreach (var ticket in tickets)
    {
        <li>
            @ticket.Title
        </li>
    }
</ul>

@code {
    private List<Ticket> tickets =
    [
        new Ticket
        {
            Id = 1,
            Title = "Imprimante bloquée",
            IsClosed = false
        },
        new Ticket
        {
            Id = 2,
            Title = "Mot de passe oublié",
            IsClosed = true
        }
    ];
}
```

Enregistre le fichier et ouvre la page `/tickets`.

Tu dois voir quelque chose ressemblant à :

```text
Tickets

Nombre de tickets : 2

• Imprimante bloquée
• Mot de passe oublié
```

---

# 30. Comprendre le code de la page

La variable principale est :

```csharp
private List<Ticket> tickets
```

Elle signifie :

> Ce composant possède une liste privée contenant des objets `Ticket`.

La liste est initialisée avec deux objets.

```csharp
new Ticket
{
    Id = 1,
    Title = "Imprimante bloquée",
    IsClosed = false
}
```

Le premier objet représente un ticket ouvert.

Le second :

```csharp
new Ticket
{
    Id = 2,
    Title = "Mot de passe oublié",
    IsClosed = true
}
```

représente un ticket fermé.

La liste fait partie de l’état du composant `Tickets`.

---

# 31. Afficher le nombre de tickets

Cette expression :

```razor
@tickets.Count
```

lit la propriété `Count` de la liste.

Comme la liste contient deux objets, Blazor affiche :

```text
2
```

La ligne complète :

```razor
<p>
    Nombre de tickets : @tickets.Count
</p>
```

produit donc un paragraphe HTML contenant :

```text
Nombre de tickets : 2
```

Razor nous permet d’insérer directement une valeur C# dans le HTML.

---

# 32. Parcourir la liste

La boucle :

```razor
@foreach (var ticket in tickets)
```

signifie :

> Pour chaque ticket contenu dans la liste `tickets`, exécute le contenu du bloc.

Lors du premier passage, `ticket` représente :

```text
Imprimante bloquée
```

Lors du second passage, il représente :

```text
Mot de passe oublié
```

À chaque passage, Blazor produit :

```razor
<li>
    @ticket.Title
</li>
```

Le navigateur reçoit donc conceptuellement :

```html
<ul>
    <li>Imprimante bloquée</li>
    <li>Mot de passe oublié</li>
</ul>
```

---

# 33. Afficher l’état du ticket

Nous allons maintenant utiliser la propriété `IsClosed`.

Modifie la boucle ainsi :

```razor
<ul>
    @foreach (var ticket in tickets)
    {
        <li>
            @ticket.Title

            @if (ticket.IsClosed)
            {
                <strong>— Fermé</strong>
            }
            else
            {
                <span>— Ouvert</span>
            }
        </li>
    }
</ul>
```

Le résultat devient :

```text
Imprimante bloquée — Ouvert
Mot de passe oublié — Fermé
```

La condition :

```razor
@if (ticket.IsClosed)
```

vérifie la valeur booléenne.

Pour le premier ticket :

```csharp
IsClosed = false
```

Blazor exécute le bloc `else`.

Pour le second :

```csharp
IsClosed = true
```

Blazor exécute le premier bloc.

Nous utilisons donc déjà trois capacités essentielles de Razor :

```text
Afficher une valeur C#
Parcourir une liste
Choisir du HTML selon une condition
```

---

# 34. La structure finale obtenue

Notre projet contient maintenant :

```text
MiniHelpDesk
│
├── Components
│   ├── Layout
│   │   ├── MainLayout.razor
│   │   └── NavMenu.razor
│   │
│   ├── Pages
│   │   ├── Home.razor
│   │   ├── Tickets.razor
│   │   ├── Counter.razor
│   │   └── Weather.razor
│   │
│   ├── App.razor
│   ├── Routes.razor
│   └── _Imports.razor
│
├── Models
│   └── Ticket.cs
│
├── wwwroot
├── MiniHelpDesk.csproj
└── Program.cs
```

Les rôles sont maintenant concrets.

```text
Program.cs
→ démarre et configure l’application

App.razor
→ fournit l’enveloppe générale

Routes.razor
→ choisit la page selon l’adresse

MainLayout.razor
→ fournit la structure commune

NavMenu.razor
→ permet la navigation

Home.razor
→ représente la page d’accueil

Tickets.razor
→ affiche notre liste

Ticket.cs
→ décrit les données d’un ticket

_Imports.razor
→ rend certains namespaces disponibles

wwwroot
→ contient les ressources publiques
```

---

# 35. Utiliser `dotnet watch`

Pendant le développement, tu peux remplacer :

```bash
dotnet run
```

par :

```bash
dotnet watch
```

Cette commande surveille les fichiers du projet.

Lorsque tu modifies un composant, elle peut recompiler ou actualiser automatiquement l’application.

Le mot `watch` signifie :

> surveiller.

Le cycle de travail devient alors :

```text
Démarrer dotnet watch
        ↓
Modifier un fichier
        ↓
Enregistrer
        ↓
Le projet détecte la modification
        ↓
Le navigateur est actualisé
```

Pour arrêter `dotnet watch`, utilise également :

```text
Ctrl + C
```

---

# 36. Les erreurs les plus fréquentes

## La page `/tickets` affiche une erreur 404

Vérifie que la première ligne de `Tickets.razor` est exactement :

```razor
@page "/tickets"
```

Vérifie également que le fichier se termine bien par :

```text
.razor
```

et non par :

```text
.razor.txt
```

## Le type `Ticket` n’est pas reconnu

Vérifie que `Ticket.cs` contient :

```csharp
namespace MiniHelpDesk.Models;
```

Puis vérifie que `_Imports.razor` contient :

```razor
@using MiniHelpDesk.Models
```

Si ton projet porte un autre nom, adapte le namespace.

## Les modifications n’apparaissent pas

Enregistre le fichier.

Actualise ensuite le navigateur.

Si nécessaire, arrête puis relance :

```bash
dotnet run
```

ou utilise :

```bash
dotnet watch
```

## Le port est déjà utilisé

Tu pourrais voir un message indiquant que l’adresse est déjà utilisée.

Cela signifie souvent qu’une ancienne instance de l’application fonctionne encore dans un autre terminal.

Retrouve ce terminal et utilise :

```text
Ctrl + C
```

Puis relance le projet.

## Une erreur de certificat HTTPS apparaît

En développement local, .NET utilise un certificat de développement.

Selon la configuration de la machine, il peut être nécessaire de lui faire confiance avec :

```bash
dotnet dev-certs https --trust
```

Cette commande peut demander une confirmation du système.

---

# 37. Ce que nous n’avons volontairement pas fait

Nous n’avons pas encore ajouté de formulaire.

Nous n’avons pas encore créé de bouton capable de modifier les tickets.

Nous n’avons pas encore déplacé la liste dans un service.

Nous n’avons pas encore utilisé de base de données.

Nous n’avons pas encore créé de projet `.Client`.

Ce ne sont pas des oublis.

Nous construisons l’application par couches.

Pour le moment, notre architecture est très simple :

```text
Page Tickets.razor
        ↓
Liste conservée dans le composant
        ↓
Affichage HTML
```

Cette structure ne conviendra pas à une grande application finale, mais elle est idéale pour comprendre les composants.

Lorsqu’elle commencera à poser problème, ce problème nous donnera une raison concrète d’introduire les services, l’API et la persistance.

---

# 38. Ce que tu viens réellement d’apprendre

Tu n’as pas seulement créé une liste de tickets.

Tu as créé une application ASP.NET Core hébergeant des composants Blazor.

Tu as utilisé le modèle officiel Blazor Web App.

Tu as démarré un serveur web local.

Tu as ouvert une application à travers une URL.

Tu as créé une nouvelle route avec :

```razor
@page "/tickets"
```

Tu as ajouté un lien de navigation avec `NavLink`.

Tu as créé une classe C# représentant un ticket.

Tu as importé son namespace.

Tu as créé une liste d’objets.

Tu as utilisé Razor pour afficher une propriété, parcourir une liste et choisir du HTML selon une condition.

Le trajet complet est maintenant :

```text
dotnet run
    ↓
Program.cs démarre l’application
    ↓
Le navigateur demande /tickets
    ↓
Routes.razor trouve Tickets.razor
    ↓
MainLayout fournit le cadre
    ↓
Tickets.razor parcourt la liste
    ↓
Blazor produit l’interface
    ↓
Le navigateur affiche les tickets
```

---

# 39. Le code final de `Ticket.cs`

À la fin de ce chapitre, le fichier doit contenir :

```csharp
namespace MiniHelpDesk.Models;

public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public bool IsClosed { get; set; }
}
```

---

# 40. Le code final de `Tickets.razor`

```razor
@page "/tickets"

<PageTitle>Tickets</PageTitle>

<h1>Tickets</h1>

<p>
    Nombre de tickets : @tickets.Count
</p>

<ul>
    @foreach (var ticket in tickets)
    {
        <li>
            @ticket.Title

            @if (ticket.IsClosed)
            {
                <strong>— Fermé</strong>
            }
            else
            {
                <span>— Ouvert</span>
            }
        </li>
    }
</ul>

@code {
    private List<Ticket> tickets =
    [
        new Ticket
        {
            Id = 1,
            Title = "Imprimante bloquée",
            IsClosed = false
        },
        new Ticket
        {
            Id = 2,
            Title = "Mot de passe oublié",
            IsClosed = true
        }
    ];
}
```

---

# 41. La phrase essentielle du chapitre

> Une Blazor Web App démarre dans `Program.cs`, utilise le routeur pour choisir un composant possédant une directive `@page`, puis affiche ce composant dans un layout. Les données C# du composant sont transformées en interface HTML grâce à Razor.

Notre `MiniHelpDesk` existe maintenant.

Le prochain chapitre sera consacré à la syntaxe Razor. Nous repartirons de `Tickets.razor` et nous verrons exactement comment Razor passe du HTML au C#, comment fonctionnent `@`, `@code`, `@if`, `@foreach`, les expressions et les commentaires.
