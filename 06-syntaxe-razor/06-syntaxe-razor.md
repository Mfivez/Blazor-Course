# Cours 6 — Comprendre la syntaxe Razor

Dans le chapitre précédent, nous avons créé notre première Blazor Web App. Notre page `Tickets.razor` affiche maintenant deux tickets conservés dans une liste C#.

Le fichier contient déjà du HTML, du C#, une condition et une boucle :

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

Ce code fonctionne, mais il est important de ne pas simplement retenir que « Razor utilise des `@` ».

Nous allons comprendre comment Razor lit réellement le fichier, comment il sait s’il doit interpréter une ligne comme du HTML ou comme du C#, et comment il transforme les données du composant en interface.

---

# 1. Razor relie le HTML et le C#

Razor est une syntaxe qui permet d’incorporer du code C# dans du balisage HTML.

Un fichier Razor contient donc généralement deux langages principaux :

```text
HTML
→ décrit l’interface

C#
→ décrit les données et les traitements
```

Razor organise le passage de l’un à l’autre.

Dans notre page, cette ligne est du HTML :

```razor
<h1>Tickets</h1>
```

Cette ligne contient à la fois du HTML et une expression C# :

```razor
<p>Nombre de tickets : @tickets.Count</p>
```

Enfin, ce bloc est principalement du C# :

```razor
@code {
    private List<Ticket> tickets = [];
}
```

Les composants Blazor sont habituellement écrits dans des fichiers `.razor` combinant du HTML et du C#. Pendant la compilation, chacun de ces composants devient une classe C# dérivée de l’infrastructure de composants de Blazor.

---

# 2. Les trois grandes zones d’un composant

Un composant Razor est souvent organisé en trois parties.

La première contient les **directives** :

```razor
@page "/tickets"
```

La deuxième contient le **markup**, c’est-à-dire l’interface :

```razor
<h1>Tickets</h1>

<p>Nombre de tickets : @tickets.Count</p>
```

La troisième contient les membres C# du composant :

```razor
@code {
    private List<Ticket> tickets = [];
}
```

Nous pouvons visualiser le fichier ainsi :

```text
Tickets.razor
│
├── Directives
│   @page
│
├── Interface
│   HTML et expressions Razor
│
└── Code du composant
    variables, propriétés et méthodes C#
```

Ce découpage n’est pas imposé de manière absolue, mais il rend les composants beaucoup plus faciles à lire.

---

![Les trois zones principales d’un composant Razor](ressources/trois-zones-composant-razor.png)

# 3. Les directives Razor

Une directive donne une instruction générale au compilateur Razor.

Elle ne représente pas directement un élément visible dans la page.

Prenons :

```razor
@page "/tickets"
```

Cette directive signifie :

> Transforme ce composant en page accessible à l’adresse `/tickets`.

Elle modifie donc la manière dont le composant fonctionne.

D’autres directives courantes sont :

```razor
@using MiniHelpDesk.Models
```

qui rend un namespace accessible au composant ;

```razor
@inject ITicketService TicketService
```

qui permet de recevoir un service ;

```razor
@rendermode InteractiveServer
```

qui sélectionne un mode de rendu ;

et :

```razor
@implements IDisposable
```

qui indique que la classe générée implémente une interface C#.

Les directives Razor commencent généralement par `@` et sont habituellement placées en haut du fichier. `@page` rend un composant routable, tandis que d’autres directives influencent sa compilation ou son fonctionnement.

Nous n’utiliserons pas toutes ces directives immédiatement. Pour le moment, notre page n’a besoin que de :

```razor
@page "/tickets"
```

Le namespace de `Ticket` est déjà importé globalement dans `_Imports.razor`.

---

# 4. Le caractère `@` marque souvent le passage vers C#

Lorsque Razor lit le fichier, son langage par défaut dans la partie visuelle est le HTML.

Il considère donc ceci comme du balisage ordinaire :

```razor
<p>Bonjour</p>
```

Quand il rencontre :

```razor
@tickets.Count
```

le caractère `@` lui indique :

> Ce qui suit doit être interprété comme du C#.

On peut représenter cette transition ainsi :

```text
HTML
  ↓ rencontre @
C#
```

Dans :

```razor
<p>Nombre de tickets : @tickets.Count</p>
```

Razor lit d’abord :

```html
<p>Nombre de tickets :
```

comme du HTML.

Puis il rencontre :

```razor
@tickets.Count
```

et évalue cette expression en C#.

Enfin, il reprend la lecture du HTML avec :

```html
</p>
```

Le symbole `@` est le principal caractère de transition entre HTML et C# dans la syntaxe Razor.

---

# 5. Une expression Razor implicite

Cette écriture :

```razor
@tickets.Count
```

est appelée une **expression Razor implicite**.

Elle commence par `@`, suivi directement d’une expression C#.

Une expression est un morceau de code qui produit une valeur.

Par exemple :

```razor
@ticket.Title
```

produit le titre du ticket.

```razor
@tickets.Count
```

produit le nombre d’éléments de la liste.

```razor
@DateTime.Now
```

produit la date et l’heure actuelles.

```razor
@ticket.Title.Length
```

produit le nombre de caractères du titre.

Nous pouvons tester cette dernière expression dans notre page :

```razor
<li>
    @ticket.Title
    — @ticket.Title.Length caractères
</li>
```

Pour le titre :

```text
Imprimante bloquée
```

Blazor affichera par exemple :

```text
Imprimante bloquée — 19 caractères
```

Une expression implicite commence par `@` et continue tant que Razor peut déterminer clairement où l’expression C# se termine.

---

# 6. Une expression n’est pas une instruction complète

Dans le markup, nous écrivons :

```razor
@ticket.Title
```

et non :

```razor
@ticket.Title;
```

La première écriture demande :

> Évalue la propriété `Title` et affiche son résultat.

Le point-virgule n’est pas nécessaire parce que nous ne sommes pas en train d’écrire une instruction C# complète dans un bloc de code. Nous insérons simplement la valeur d’une expression dans l’interface.

En revanche, dans `@code`, nous écrivons :

```csharp
ticket.IsClosed = true;
```

Cette fois, il s’agit d’une instruction C# complète. Elle se termine donc par un point-virgule.

Nous pouvons retenir :

```text
Dans le markup :
@ticket.Title

Dans un bloc C# :
message = ticket.Title;
```

---

# 7. Les expressions Razor explicites

Il arrive que Razor ne sache pas exactement où une expression s’arrête.

Dans ce cas, nous pouvons entourer l’expression avec des parenthèses :

```razor
@(expressionCSharp)
```

C’est une **expression Razor explicite**.

Supposons que nous voulions fabriquer une référence de ticket sous cette forme :

```text
REF-0001
```

Nous pouvons écrire :

```razor
<p>
    Référence : REF-@(ticket.Id.ToString("D4"))
</p>
```

La partie :

```csharp
ticket.Id.ToString("D4")
```

transforme l’identifiant numérique en texte sur quatre chiffres.

Si l’identifiant vaut `1`, le résultat est :

```text
0001
```

La totalité affichée devient :

```text
Référence : REF-0001
```

Les parenthèses indiquent clairement à Razor que toute cette opération appartient à l’expression C# :

```razor
@(ticket.Id.ToString("D4"))
```

Les expressions explicites utilisent la syntaxe `@(...)`. Tout le contenu situé entre les parenthèses est évalué, puis son résultat est inséré dans la sortie. Elles sont notamment utiles lorsqu’une expression est complexe ou immédiatement accolée à du texte.

---

# 8. Exemple implicite et exemple explicite

Une expression simple peut rester implicite :

```razor
<p>@ticket.Title</p>
```

Une expression plus complète peut être explicite :

```razor
<p>REF-@(ticket.Id.ToString("D4"))</p>
```

La règle n’est pas :

> Il faut toujours utiliser des parenthèses pour les méthodes.

Ceci est parfaitement valide :

```razor
<p>@ticket.Title.ToUpper()</p>
```

Mais les parenthèses Razor deviennent utiles lorsque la fin de l’expression pourrait être ambiguë ou quand nous voulons délimiter précisément l’opération :

```razor
<p>Référence-@(ticket.Id)-HelpDesk</p>
```

---

![Passage du HTML aux expressions et instructions C# avec Razor](ressources/passage-html-csharp-razor.png)

# 9. L’interpolation de chaînes reste du C#

Nous avons déjà utilisé cette syntaxe en C# :

```csharp
$"Bonjour {name}"
```

Elle fonctionne également dans une expression Razor explicite.

Par exemple :

```razor
<p>
    @($"Le ticket {ticket.Id} s’appelle {ticket.Title}.")
</p>
```

Si l’objet contient :

```text
Id = 1
Title = "Imprimante bloquée"
```

la page affiche :

```text
Le ticket 1 s’appelle Imprimante bloquée.
```

Razor ne remplace pas les règles de C#. Il nous permet d’utiliser du C# à l’intérieur du markup.

---

# 10. Le bloc `@code`

Descendons maintenant au bas de notre composant :

```razor
@code {
    private List<Ticket> tickets =
    [
        ...
    ];
}
```

Le bloc `@code` ajoute des membres à la classe C# générée pour le composant.

Il peut contenir :

* des champs ;
* des propriétés ;
* des méthodes ;
* des méthodes de cycle de vie ;
* certaines déclarations de types.

Dans notre cas :

```csharp
private List<Ticket> tickets
```

est un champ privé de la classe du composant.

Plus tard, nous pourrons ajouter une méthode :

```razor
@code {
    private void CloseTicket(Ticket ticket)
    {
        ticket.IsClosed = true;
    }
}
```

Le markup pourra l’utiliser parce qu’il appartient à la même classe :

```razor
<button @onclick="() => CloseTicket(ticket)">
    Fermer
</button>
```

`@code` est la syntaxe recommandée dans les composants `.razor` pour ajouter des champs, des propriétés et des méthodes à la classe générée. Plusieurs blocs `@code` sont techniquement autorisés, mais un composant reste généralement plus lisible avec un seul bloc principal.

---

# 11. `@code` et `@{ }` ne jouent pas le même rôle

Razor possède également une syntaxe appelée **bloc de code** :

```razor
@{
    var pageHeading = $"Tickets ({tickets.Count})";
}
```

Ce bloc exécute du code pendant la construction du rendu.

La variable :

```csharp
pageHeading
```

est une variable locale disponible dans cette partie du rendu.

Nous pouvons l’utiliser juste après :

```razor
@{
    var pageHeading = $"Tickets ({tickets.Count})";
}

<h1>@pageHeading</h1>
```

Si la liste contient deux tickets, le titre devient :

```text
Tickets (2)
```

La différence est importante.

```text
@code
→ ajoute des membres à la classe du composant

@{ }
→ exécute du code localement pendant le rendu
```

Comparons :

```razor
@{
    var heading = "Tickets";
}
```

`heading` est une variable locale au rendu.

Alors que :

```razor
@code {
    private string heading = "Tickets";
}
```

`heading` est un champ appartenant à l’instance du composant.

Les blocs de code Razor commencent par `@{` et contiennent du C# qui n’est pas directement affiché. Une valeur calculée dans le bloc peut ensuite être affichée par une expression Razor.

---

# 12. Ajouter un titre calculé à notre page

Modifie le début de `Tickets.razor` :

```razor
@page "/tickets"

@{
    var pageHeading = $"Tickets ({tickets.Count})";
}

<PageTitle>@pageHeading</PageTitle>

<h1>@pageHeading</h1>
```

Le nombre de tickets apparaît maintenant dans le titre :

```text
Tickets (2)
```

Il apparaît également dans le titre de l’onglet grâce à :

```razor
<PageTitle>@pageHeading</PageTitle>
```

Nous utilisons donc la même valeur calculée à deux endroits.

Dans une application plus importante, nous éviterons de placer beaucoup de logique dans les blocs `@{ }`. Un composant devient difficile à lire lorsque son markup contient trop de calculs.

Ici, le bloc reste volontairement simple afin de comprendre la syntaxe.

---

# 13. Le passage inverse : du C# vers le HTML

Dans cette condition :

```razor
@if (ticket.IsClosed)
{
    <strong>— Fermé</strong>
}
```

Razor commence dans le HTML.

Le symbole `@` provoque le passage en C# :

```razor
@if (ticket.IsClosed)
```

Une fois à l’intérieur des accolades, Razor est dans un contexte de code C#.

Mais lorsqu’il rencontre :

```razor
<strong>
```

il reconnaît une balise HTML et repasse automatiquement au markup.

Le trajet est donc :

```text
HTML
 ↓ @if
C#
 ↓ <strong>
HTML
```

C’est l’une des forces de Razor : les passages entre C# et HTML deviennent relativement naturels.

---

# 14. Les conditions `@if`, `else if` et `else`

Une condition permet de décider quel contenu afficher.

Notre page utilise déjà :

```razor
@if (ticket.IsClosed)
{
    <strong>— Fermé</strong>
}
else
{
    <span>— Ouvert</span>
}
```

Quand `ticket.IsClosed` vaut `true`, le premier bloc est rendu.

Quand il vaut `false`, le bloc `else` est rendu.

Remarque importante : nous écrivons :

```razor
@if
```

mais seulement :

```razor
else
```

Nous ne mettons pas un second `@` devant `else`.

Razor sait que `else` continue la structure C# commencée par `@if`.

Les structures conditionnelles Razor suivent la syntaxe C# : `@if` ouvre la transition depuis le markup, puis `else if` et `else` continuent la même structure sans nouveau caractère `@`.

---

# 15. Afficher un résumé adapté au nombre de tickets

Nous pouvons utiliser `else if` pour adapter une phrase au contenu de la liste.

Ajoute ceci sous le titre :

```razor
@if (tickets.Count == 0)
{
    <p>Aucun ticket disponible.</p>
}
else if (tickets.Count == 1)
{
    <p>Un ticket est disponible.</p>
}
else
{
    <p>@tickets.Count tickets sont disponibles.</p>
}
```

Avec nos deux tickets, le résultat est :

```text
2 tickets sont disponibles.
```

Si nous supprimons temporairement un ticket de la liste, la page affiche :

```text
Un ticket est disponible.
```

Si la liste devient vide :

```csharp
private List<Ticket> tickets = [];
```

la page affiche :

```text
Aucun ticket disponible.
```

La structure de l’interface dépend donc directement de l’état C# du composant.

---

# 16. Éviter d’afficher une liste vide

Si la liste ne contient aucun ticket, il n’est pas très utile de produire une balise `<ul>` vide.

Nous pouvons donc entourer la liste d’une condition :

```razor
@if (tickets.Count > 0)
{
    <ul>
        @foreach (var ticket in tickets)
        {
            <li>@ticket.Title</li>
        }
    </ul>
}
```

Quand la liste contient des éléments, Blazor produit le `<ul>`.

Quand elle est vide, ce bloc ne produit aucun élément HTML.

C’est une distinction importante :

> Razor ne se contente pas de cacher visuellement un élément. Il peut décider de ne pas le produire du tout.

---

# 17. La boucle `@foreach`

Notre boucle actuelle est :

```razor
@foreach (var ticket in tickets)
{
    <li>@ticket.Title</li>
}
```

Elle signifie :

> Pour chaque objet de la liste `tickets`, place l’objet actuel dans une variable appelée `ticket`, puis produis le contenu du bloc.

Si la liste contient deux objets, le bloc s’exécute deux fois.

Premier passage :

```text
ticket
→ objet "Imprimante bloquée"
```

Deuxième passage :

```text
ticket
→ objet "Mot de passe oublié"
```

Chaque passage produit un élément `<li>`.

Le résultat HTML ressemble donc à :

```html
<ul>
    <li>Imprimante bloquée</li>
    <li>Mot de passe oublié</li>
</ul>
```

Razor prend en charge les structures de boucle C# comme `foreach`, `for`, `while` et `do while`. Pour parcourir une collection d’objets sans avoir besoin de leur position numérique, `foreach` est généralement la forme la plus naturelle.

---

# 18. La boucle `@for`

Nous pourrions parcourir la même liste avec une boucle `for` :

```razor
@for (var index = 0; index < tickets.Count; index++)
{
    var ticket = tickets[index];

    <p>
        Ticket numéro @(index + 1) :
        @ticket.Title
    </p>
}
```

La variable `index` commence à zéro.

Lors du premier passage :

```text
index = 0
```

L’objet utilisé est :

```csharp
tickets[0]
```

Lors du second passage :

```text
index = 1
```

L’objet utilisé est :

```csharp
tickets[1]
```

Nous affichons :

```razor
@(index + 1)
```

parce que nous voulons montrer à l’utilisateur une numérotation commençant à `1`, même si les positions internes de la liste commencent à `0`.

Le résultat est :

```text
Ticket numéro 1 : Imprimante bloquée
Ticket numéro 2 : Mot de passe oublié
```

Pour notre interface finale, nous conserverons `foreach`, car nous n’avons pas réellement besoin de l’index.

---

# 19. Déclarer une variable dans une boucle

À l’intérieur d’une structure C#, nous pouvons déclarer une variable locale.

```razor
@foreach (var ticket in tickets)
{
    var statusLabel = ticket.IsClosed
        ? "Fermé"
        : "Ouvert";

    <li>
        @ticket.Title — @statusLabel
    </li>
}
```

La variable `statusLabel` n’existe que pendant le passage actuel de la boucle.

Le symbole :

```csharp
condition ? valeurSiVrai : valeurSiFaux
```

est appelé l’opérateur conditionnel.

Ici :

```csharp
ticket.IsClosed ? "Fermé" : "Ouvert"
```

signifie :

> Si `IsClosed` est vrai, utilise `"Fermé"`. Sinon, utilise `"Ouvert"`.

Cette forme est compacte, mais une condition `if` reste souvent plus facile à lire lorsqu’on débute.

Nous conserverons donc notre version explicite :

```razor
@if (ticket.IsClosed)
{
    <strong>Fermé</strong>
}
else
{
    <span>Ouvert</span>
}
```

---

![Conditions, boucles et attributs C# dans le markup Razor](ressources/conditions-boucles-markup-razor.png)

# 20. Utiliser du C# dans un attribut HTML

Razor ne sert pas uniquement à produire le texte situé entre les balises.

Nous pouvons également utiliser une expression C# dans un attribut HTML.

Par exemple :

```razor
<li class="@GetTicketCssClass(ticket)">
```

La méthode C# renverra le nom d’une classe CSS différente selon l’état du ticket.

Ajoute cette méthode dans `@code` :

```csharp
private static string GetTicketCssClass(Ticket ticket)
{
    if (ticket.IsClosed)
    {
        return "ticket ticket-closed";
    }

    return "ticket ticket-open";
}
```

Pour un ticket fermé, Razor produit :

```html
<li class="ticket ticket-closed">
```

Pour un ticket ouvert :

```html
<li class="ticket ticket-open">
```

L’expression :

```razor
@GetTicketCssClass(ticket)
```

est donc évaluée avant que l’attribut `class` soit produit.

---

# 21. Ajouter une feuille de style propre à la page

Dans le dossier :

```text
Components/Pages
```

crée un fichier appelé :

```text
Tickets.razor.css
```

Le nom doit correspondre exactement à celui du composant :

```text
Tickets.razor
Tickets.razor.css
```

Ajoute :

```css
.ticket-list {
    display: grid;
    gap: 1rem;
    padding: 0;
    list-style: none;
}

.ticket {
    padding: 1rem;
    border: 1px solid #d7d7d7;
    border-radius: 0.5rem;
}

.ticket h2 {
    margin-top: 0;
    font-size: 1.1rem;
}

.ticket-open {
    border-left: 0.4rem solid #247a3c;
}

.ticket-closed {
    border-left: 0.4rem solid #666;
    opacity: 0.75;
}

.ticket-reference {
    margin-bottom: 0.5rem;
    color: #555;
}
```

Puis modifie la liste :

```razor
<ul class="ticket-list">
    @foreach (var ticket in tickets)
    {
        <li class="@GetTicketCssClass(ticket)">
            <h2>@ticket.Title</h2>

            <p class="ticket-reference">
                Référence :
                REF-@(ticket.Id.ToString("D4"))
            </p>

            @if (ticket.IsClosed)
            {
                <strong>Fermé</strong>
            }
            else
            {
                <span>Ouvert</span>
            }
        </li>
    }
</ul>
```

Le markup décide maintenant quelles classes CSS utiliser, et la feuille CSS décide de leur apparence.

---

# 22. Appeler une méthode depuis le markup

Cette expression :

```razor
@GetTicketCssClass(ticket)
```

appelle une méthode C#.

Elle ressemble à :

```razor
@ticket.Title
```

mais au lieu de lire une propriété, elle exécute une méthode qui renvoie une valeur.

Prenons :

```csharp
private static string GetTicketCssClass(Ticket ticket)
```

La méthode reçoit un objet `Ticket`.

Elle renvoie une valeur de type `string`.

Razor insère cette chaîne dans l’attribut HTML :

```razor
class="@GetTicketCssClass(ticket)"
```

La méthode est exécutée chaque fois que le composant produit son rendu. Elle doit donc rester rapide et ne pas effectuer directement une opération lente comme une requête réseau ou un accès à une base de données.

Les composants produisent une représentation interne de l’interface appelée arbre de rendu. Blazor utilise ensuite cette représentation pour déterminer les mises à jour nécessaires. Un composant peut être rendu à nouveau lorsque son état ou ses paramètres changent, notamment après un événement.

---

# 23. Calculer le nombre de tickets fermés

Nous voulons maintenant afficher :

```text
1 ticket fermé sur 2
```

Nous pourrions faire le calcul directement dans le markup avec un bloc `@{ }`, mais cela rendrait progressivement la page difficile à lire.

Créons plutôt une méthode dans `@code` :

```csharp
private int CountClosedTickets()
{
    var count = 0;

    foreach (var ticket in tickets)
    {
        if (ticket.IsClosed)
        {
            count++;
        }
    }

    return count;
}
```

Puis ajoutons dans l’interface :

```razor
<p>
    Tickets fermés :
    @CountClosedTickets()
    sur
    @tickets.Count
</p>
```

Blazor appelle la méthode, récupère le nombre et l’insère dans le paragraphe.

Avec notre liste actuelle, la page affiche :

```text
Tickets fermés : 1 sur 2
```

Cette méthode est volontairement écrite avec une boucle claire. Plus tard, nous découvrirons LINQ, qui permettrait d’écrire le même calcul de manière plus concise.

---

# 24. L’encodage HTML automatique

Supposons qu’un utilisateur donne à son ticket ce titre :

```text
<strong>Ticket urgent</strong>
```

Si nous affichons :

```razor
@ticket.Title
```

Razor traite normalement cette valeur comme du texte.

Il ne transforme pas automatiquement la chaîne en véritable balise `<strong>`.

L’utilisateur verra donc le texte :

```text
<strong>Ticket urgent</strong>
```

au lieu de voir du contenu interprété comme HTML.

Cette protection s’appelle l’**encodage HTML**.

Elle évite notamment qu’une chaîne de caractères provenant d’un utilisateur soit automatiquement interprétée comme du code HTML ou JavaScript.

Les expressions Razor produisant des chaînes sont encodées avant leur affichage. Il existe des mécanismes permettant de rendre volontairement du HTML brut, mais ils doivent être manipulés avec beaucoup de prudence lorsque le contenu peut provenir d’un utilisateur.

Pour notre HelpDesk, retiens simplement :

> Continue à afficher les titres avec `@ticket.Title`. Ne cherche pas à les transformer en HTML brut.

Nous étudierons précisément les risques XSS dans le chapitre sur la sécurité.

---

# 25. Les commentaires C#

Dans le bloc `@code`, nous pouvons écrire un commentaire sur une seule ligne :

```csharp
// Liste temporaire conservée en mémoire.
private List<Ticket> tickets = [];
```

Le compilateur ignore tout ce qui suit `//` sur cette ligne.

Nous pouvons également écrire un commentaire sur plusieurs lignes :

```csharp
/*
 Cette liste sera remplacée plus tard
 par un service puis une base de données.
*/
private List<Ticket> tickets = [];
```

Ces commentaires expliquent le code aux développeurs. Ils ne sont pas affichés dans la page.

---

# 26. Les commentaires Razor

Razor possède sa propre syntaxe de commentaires :

```razor
@*
    Cette partie n’est pas envoyée au navigateur.
*@
```

Nous pouvons commenter temporairement un bloc complet :

```razor
@*
<p>
    Ce paragraphe ne sera pas rendu.
</p>
*@
```

Le commentaire Razor est supprimé avant la production du résultat envoyé au navigateur.

C’est utile pour documenter le composant ou désactiver temporairement une partie du markup.

---

# 27. Les commentaires HTML

Le HTML possède également ses commentaires :

```html
<!-- Ce commentaire appartient au HTML. -->
```

La différence est importante.

Un commentaire HTML peut être envoyé au navigateur et rester visible dans le code source ou les outils de développement :

```html
<!-- Ancienne version du menu -->
```

Un commentaire Razor :

```razor
@* Ancienne version du menu *@
```

est supprimé avant l’envoi.

Nous ne devons donc jamais placer un secret dans un commentaire HTML :

```html
<!-- Mot de passe administrateur : secret123 -->
```

Un commentaire n’est pas un mécanisme de sécurité.

---

# 28. Afficher réellement le caractère `@`

Comme `@` possède une signification spéciale pour Razor, il faut parfois l’échapper.

Pour afficher :

```text
@agent
```

nous pouvons écrire :

```razor
<p>Identifiant : @@agent</p>
```

Razor transforme les deux caractères `@@` en un seul `@` visible.

Les adresses électroniques sont généralement reconnues correctement :

```razor
<p>support@minihelpdesk.local</p>
```

Razor ne tente normalement pas d’interpréter le `@` d’une adresse électronique comme le début d’une expression.

---

# 29. Les attributs directifs

Nous avons vu les directives placées en haut du fichier :

```razor
@page
@using
@rendermode
```

Razor possède aussi des **attributs directifs**, placés sur les éléments HTML ou les composants.

Par exemple :

```razor
<button @onclick="CloseTicket">
```

Ici, `@onclick` n’est pas un attribut HTML ordinaire.

Il indique à Blazor :

> Relie l’événement de clic du bouton à une méthode C#.

Autre exemple :

```razor
<input @bind="title" />
```

`@bind` indique à Blazor :

> Relie la valeur du champ à la variable C# `title`.

Les directives modifient généralement le composant dans son ensemble, tandis que les attributs directifs modifient le fonctionnement d’un élément ou d’un composant particulier. `@onclick` et `@bind` seront au centre des deux prochains chapitres.

---

# 30. Ce que Razor produit réellement

Prenons ce code :

```razor
@if (ticket.IsClosed)
{
    <strong>Fermé</strong>
}
else
{
    <span>Ouvert</span>
}
```

Razor ne conserve pas cette syntaxe telle quelle dans le navigateur.

Il l’utilise pour construire une représentation de l’interface.

Si le ticket est fermé, le résultat contient conceptuellement :

```html
<strong>Fermé</strong>
```

S’il est ouvert :

```html
<span>Ouvert</span>
```

Le navigateur ne reçoit pas le bloc C# `if`.

La décision a été prise par le composant.

Nous pouvons représenter le trajet ainsi :

```text
Code Razor
    ↓
Compilation en composant C#
    ↓
Exécution du composant
    ↓
Construction de l’interface
    ↓
Mise à jour du navigateur
```

Les composants Razor construisent un arbre de rendu en mémoire représentant les éléments et composants de l’interface. Blazor s’appuie sur cet arbre pour mettre à jour l’interface de manière ciblée.

---

# 31. Le code final de `Tickets.razor`

À la fin du chapitre, ton fichier peut contenir cette version :

```razor
@page "/tickets"

@{
    var pageHeading = $"Tickets ({tickets.Count})";
}

<PageTitle>@pageHeading</PageTitle>

<h1>@pageHeading</h1>

@if (tickets.Count == 0)
{
    <p>Aucun ticket disponible.</p>
}
else if (tickets.Count == 1)
{
    <p>Un ticket est disponible.</p>
}
else
{
    <p>@tickets.Count tickets sont disponibles.</p>
}

@if (tickets.Count > 0)
{
    <p>
        Tickets fermés :
        @CountClosedTickets()
        sur
        @tickets.Count
    </p>

    <ul class="ticket-list">
        @foreach (var ticket in tickets)
        {
            <li class="@GetTicketCssClass(ticket)">
                <h2>@ticket.Title</h2>

                <p class="ticket-reference">
                    Référence :
                    REF-@(ticket.Id.ToString("D4"))
                </p>

                @if (ticket.IsClosed)
                {
                    <strong>Fermé</strong>
                }
                else
                {
                    <span>Ouvert</span>
                }
            </li>
        }
    </ul>
}

@*
    La liste est encore conservée directement
    dans le composant. Nous la déplacerons
    plus tard dans un service.
*@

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

    private int CountClosedTickets()
    {
        var count = 0;

        foreach (var ticket in tickets)
        {
            if (ticket.IsClosed)
            {
                count++;
            }
        }

        return count;
    }

    private static string GetTicketCssClass(Ticket ticket)
    {
        if (ticket.IsClosed)
        {
            return "ticket ticket-closed";
        }

        return "ticket ticket-open";
    }
}
```

---

# 32. Le code final de `Tickets.razor.css`

```css
.ticket-list {
    display: grid;
    gap: 1rem;
    padding: 0;
    list-style: none;
}

.ticket {
    padding: 1rem;
    border: 1px solid #d7d7d7;
    border-radius: 0.5rem;
}

.ticket h2 {
    margin-top: 0;
    font-size: 1.1rem;
}

.ticket-open {
    border-left: 0.4rem solid #247a3c;
}

.ticket-closed {
    border-left: 0.4rem solid #666;
    opacity: 0.75;
}

.ticket-reference {
    margin-bottom: 0.5rem;
    color: #555;
}
```

---

# 33. La carte mentale de Razor

Quand tu lis un fichier `.razor`, pose-toi cette question :

> À cet endroit précis, suis-je dans le HTML ou dans le C# ?

Regardons :

```razor
<p>@ticket.Title</p>
```

```text
<p>             → HTML
@ticket.Title   → C#
</p>            → HTML
```

Puis :

```razor
@if (ticket.IsClosed)
{
    <strong>Fermé</strong>
}
```

```text
@if (...)                → passage au C#
{                         → bloc C#
<strong>                 → retour automatique au HTML
Fermé                     → contenu HTML
</strong>                 → HTML
}                         → fin du bloc C#
```

Enfin :

```razor
@code {
    private int count;
}
```

```text
@code
→ ajoute du C# à la classe du composant
```

---

# 34. Ce qu’il faut retenir

Razor combine du HTML et du C# dans les fichiers `.razor`.

Le HTML reste le langage par défaut dans la partie visuelle du composant.

Le caractère `@` indique généralement un passage vers C#.

Une expression implicite s’écrit :

```razor
@ticket.Title
```

Une expression explicite s’écrit :

```razor
@(ticket.Id.ToString("D4"))
```

Le bloc :

```razor
@code {
}
```

contient les champs, propriétés et méthodes de la classe du composant.

Le bloc :

```razor
@{
}
```

exécute du code localement pendant le rendu.

Les conditions Razor utilisent :

```razor
@if
else if
else
```

Les collections sont généralement parcourues avec :

```razor
@foreach
```

Une expression C# peut produire du texte, mais également la valeur d’un attribut HTML :

```razor
class="@GetTicketCssClass(ticket)"
```

Les chaînes affichées par Razor sont normalement encodées afin de ne pas être interprétées automatiquement comme du HTML.

Les commentaires Razor utilisent :

```razor
@* commentaire *@
```

Les attributs directifs comme `@onclick` et `@bind` relient les éléments de l’interface au fonctionnement de Blazor.

La phrase essentielle du chapitre est :

> **Razor lit principalement du HTML, puis utilise le caractère `@` pour entrer dans le monde C#. Il évalue les expressions, exécute les conditions et les boucles, puis transforme le résultat en interface pour le navigateur.**
