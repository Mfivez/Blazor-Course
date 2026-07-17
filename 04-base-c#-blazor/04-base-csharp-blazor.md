# Cours 4 — Les bases de C# nécessaires pour Blazor

Dans le chapitre précédent, nous avons placé chaque technologie au bon endroit.

Nous savons maintenant que C# est le langage, que .NET fournit l’environnement d’exécution, qu’ASP.NET Core gère la partie web et que Blazor nous permet de créer des interfaces sous forme de composants.

Nous allons maintenant apprendre à lire le code C# que l’on trouve dans un composant Blazor.

Prenons ce composant très simple :

```razor
<p>@message</p>

<input @bind="name" />

<button @onclick="SayHello">
    Dire bonjour
</button>

@code {
    private string name = "";
    private string message = "";

    private void SayHello()
    {
        message = $"Bonjour {name}";
    }
}
```

Tu en comprends déjà une grande partie. Mais pour être vraiment à l’aise, il faut comprendre précisément ce que signifient :

```csharp
private
string
void
name
message
SayHello()
```

Nous allons donc démonter ce composant pièce par pièce.

---

# 1. Une variable sert à conserver une valeur

Commençons par cette ligne :

```csharp
private string name = "";
```

Une variable est un emplacement dans lequel le programme conserve une information.

Ici, la variable s’appelle :

```text
name
```

Elle est destinée à conserver le nom saisi par l’utilisateur.

On peut imaginer une variable comme une boîte portant une étiquette.

```text
┌─────────────────────┐
│ Étiquette : name    │
│ Valeur : "Alice"    │
└─────────────────────┘
```

Lorsque l’utilisateur écrit `Alice` dans le champ, la variable contient :

```csharp
name = "Alice";
```

Quand le programme lit `name`, il récupère la valeur `Alice`.

Dans notre composant :

```razor
<input @bind="name" />
```

Blazor relie le champ de saisie à la variable `name`.

Si l’utilisateur modifie le champ, la variable change.

Si le programme modifie la variable, le champ peut également être mis à jour.

Nous étudierons précisément le binding dans un prochain chapitre. Pour le moment, retiens simplement qu’une variable conserve une valeur.

---

# 2. Le nom d’une variable

Une variable doit avoir un nom.

Dans :

```csharp
private string name = "";
```

le nom est :

```text
name
```

Dans :

```csharp
private string message = "";
```

le nom est :

```text
message
```

Un bon nom doit expliquer ce que contient la variable.

Par exemple :

```csharp
string ticketTitle;
string requesterName;
int ticketCount;
bool isClosed;
```

Ces noms sont plus faciles à comprendre que :

```csharp
string x;
string y;
int n;
bool b;
```

Dans une application réelle, le code est lu beaucoup plus souvent qu’il n’est écrit. Des noms clairs sont donc essentiels.

En C#, les variables locales et les champs privés utilisent généralement une lettre minuscule au début :

```csharp
name
message
ticketCount
```

On appelle cette convention le **camelCase**, car les mots suivants commencent par une majuscule :

```text
ticketCount
requesterName
isTicketClosed
```

---

# 3. Une variable possède un type

Regardons de nouveau :

```csharp
private string name = "";
```

Le mot :

```csharp
string
```

indique le type de la variable.

Un type précise la nature des valeurs que la variable peut contenir.

Une variable de type `string` contient du texte.

```csharp
string title = "Imprimante bloquée";
```

Une variable de type `int` contient un nombre entier.

```csharp
int ticketCount = 5;
```

Une variable de type `bool` contient une valeur vraie ou fausse.

```csharp
bool isClosed = false;
```

Le type aide C# à comprendre ce que l’on peut faire avec la valeur.

Par exemple, on peut additionner deux nombres :

```csharp
int total = 5 + 3;
```

Mais additionner directement deux valeurs booléennes n’aurait pas de sens :

```csharp
bool result = true + false;
```

C# refuse donc cette instruction.

Le système de types permet de détecter beaucoup d’erreurs avant même de démarrer l’application.

---

# 4. Les types que nous utiliserons souvent

## Le type `string`

`string` représente une chaîne de caractères, donc du texte.

```csharp
string title = "Connexion impossible";
```

Même une adresse électronique est généralement stockée comme du texte :

```csharp
string email = "alice@example.com";
```

Une chaîne de caractères est entourée de guillemets doubles :

```csharp
"Bonjour"
```

Une chaîne vide s’écrit :

```csharp
""
```

Elle existe, mais ne contient aucun caractère.

Dans notre composant :

```csharp
private string message = "";
```

la variable `message` existe dès la création du composant, mais elle est initialement vide.

---

## Le type `int`

`int` représente un nombre entier.

```csharp
int ticketCount = 3;
int priority = 2;
int ticketId = 125;
```

Un entier ne contient pas de partie décimale.

```text
3      est un entier
125    est un entier
3,5    n’est pas un entier
```

Pour les nombres décimaux, C# utilise d’autres types comme `double` ou `decimal`.

Dans notre HelpDesk, `int` sera utile pour :

* les identifiants ;
* les compteurs ;
* les numéros de page ;
* certaines priorités ;
* les quantités.

---

## Le type `bool`

`bool` représente une valeur booléenne.

Elle ne peut être que :

```csharp
true
```

ou :

```csharp
false
```

Exemple :

```csharp
bool isClosed = false;
```

Cette variable indique que le ticket n’est pas fermé.

Plus tard :

```csharp
isClosed = true;
```

Le ticket est maintenant considéré comme fermé.

Les variables booléennes commencent souvent par :

```text
is
has
can
should
```

Par exemple :

```csharp
bool isConnected;
bool hasAttachment;
bool canEdit;
bool shouldNotify;
```

Le nom forme ainsi presque une question :

```text
Is the ticket closed?
Le ticket est-il fermé ?
```

---

## Le type `DateTime`

`DateTime` permet de représenter une date et une heure.

```csharp
DateTime createdAt = DateTime.Now;
```

Dans un HelpDesk, il pourrait servir à mémoriser :

* la date de création du ticket ;
* la date de fermeture ;
* la dernière modification ;
* une échéance.

Exemple :

```csharp
DateTime createdAt = new DateTime(2026, 7, 12);
```

Nous approfondirons les dates plus tard.

---

![Variables et principaux types C# utilisés dans le HelpDesk](ressources/variables-types-csharp.png)

# 5. Donner une valeur à une variable

L’instruction :

```csharp
string name = "Alice";
```

fait deux choses.

Elle crée une variable appelée `name` :

```csharp
string name
```

Puis elle lui donne la valeur `"Alice"` :

```csharp
= "Alice"
```

Le symbole `=` signifie ici :

> attribuer une valeur

On parle d’**affectation**.

```csharp
name = "Alice";
```

signifie :

> place la valeur `"Alice"` dans la variable `name`.

Plus tard, on peut remplacer cette valeur :

```csharp
name = "Bob";
```

La variable ne contient alors plus `"Alice"`. Elle contient `"Bob"`.

```text
Avant :
name → "Alice"

Après :
name → "Bob"
```

Le signe `=` en programmation ne doit donc pas être lu exactement comme en mathématiques.

En mathématiques :

```text
x = 5
```

exprime une égalité.

En C# :

```csharp
x = 5;
```

signifie principalement :

> affecte la valeur 5 à la variable x.

---

# 6. Pourquoi les instructions se terminent-elles par `;` ?

En C#, beaucoup d’instructions se terminent par un point-virgule :

```csharp
string name = "Alice";
int count = 0;
count = count + 1;
```

Le point-virgule indique la fin de l’instruction.

On peut le comparer au point placé à la fin d’une phrase.

```text
Phrase française.
Instruction C#;
```

Les blocs comme les méthodes et les conditions utilisent des accolades et ne se terminent généralement pas eux-mêmes par un point-virgule.

```csharp
if (count == 0)
{
    message = "Aucun ticket";
}
```

---

# 7. Modifier une variable

Prenons un compteur :

```csharp
int count = 0;
```

Nous voulons ajouter un.

Nous pouvons écrire :

```csharp
count = count + 1;
```

L’ordinateur commence par lire la valeur actuelle de `count`.

Elle vaut zéro.

Il calcule :

```text
0 + 1
```

Puis il replace le résultat dans `count`.

```text
Avant : count = 0
Après : count = 1
```

C# propose une forme plus courte :

```csharp
count++;
```

Les deux écritures expriment ici la même intention.

Pour diminuer :

```csharp
count--;
```

Pour ajouter cinq :

```csharp
count += 5;
```

Cette écriture est une version courte de :

```csharp
count = count + 5;
```

---

# 8. Qu’est-ce qu’une méthode ?

Une méthode est un bloc d’instructions auquel on donne un nom.

```csharp
private void SayHello()
{
    message = $"Bonjour {name}";
}
```

Le nom de cette méthode est :

```text
SayHello
```

Quand Blazor appelle cette méthode, il exécute les instructions situées entre les accolades.

```csharp
{
    message = $"Bonjour {name}";
}
```

Une méthode permet de regrouper une action logique.

Par exemple :

```csharp
private void CloseTicket()
{
    isClosed = true;
}
```

Cette méthode exprime une intention claire :

> Fermer le ticket.

Sans méthode, on pourrait directement écrire :

```csharp
isClosed = true;
```

à plusieurs endroits de l’application.

Mais en regroupant cette action dans une méthode, le code devient plus lisible et plus facile à modifier.

---

# 9. Le nom d’une méthode

Les méthodes commencent généralement par une majuscule en C#.

```csharp
SayHello()
CreateTicket()
CloseTicket()
LoadTickets()
```

Cette convention est appelée **PascalCase**.

Dans PascalCase, chaque mot commence par une majuscule :

```text
CreateNewTicket
LoadOpenTickets
SendNotification
```

Le nom d’une méthode contient souvent un verbe, car une méthode représente une action.

```text
Create
Load
Save
Close
Delete
Validate
```

Un nom comme :

```csharp
private void Thing()
```

est peu clair.

Un nom comme :

```csharp
private void CloseTicket()
```

indique immédiatement l’intention.

---

# 10. Les parenthèses d’une méthode

Une méthode possède des parenthèses après son nom :

```csharp
SayHello()
```

Les parenthèses peuvent contenir des informations transmises à la méthode.

Par exemple :

```csharp
private void SayHello(string name)
{
    message = $"Bonjour {name}";
}
```

Cette méthode reçoit une valeur de type `string`.

On peut l’appeler ainsi :

```csharp
SayHello("Alice");
```

À l’intérieur de la méthode, `name` vaut `"Alice"`.

On peut aussi appeler :

```csharp
SayHello("Bob");
```

Cette fois, `name` vaut `"Bob"`.

La valeur reçue par la méthode est appelée un **paramètre**.

```csharp
string name
```

est le paramètre de la méthode.

Les parenthèses vides :

```csharp
SayHello()
```

signifient que la méthode ne demande aucun paramètre.

---

# 11. Qu’est-ce que `void` ?

Dans :

```csharp
private void SayHello()
```

le mot :

```csharp
void
```

indique que la méthode ne renvoie aucune valeur.

Elle exécute une action, puis se termine.

Par exemple :

```csharp
private void CloseTicket()
{
    isClosed = true;
}
```

La méthode modifie l’état du ticket, mais elle ne produit pas de résultat destiné à l’appelant.

Une méthode peut aussi renvoyer une valeur.

```csharp
private int GetTicketCount()
{
    return tickets.Count;
}
```

Ici, la méthode renvoie un entier.

Le type de retour est donc :

```csharp
int
```

Le mot `return` indique la valeur renvoyée.

Autre exemple :

```csharp
private string BuildGreeting()
{
    return "Bonjour";
}
```

Cette méthode renvoie une chaîne de caractères.

On pourrait écrire :

```csharp
message = BuildGreeting();
```

La valeur renvoyée par la méthode est placée dans `message`.

---

# 12. Qu’est-ce que `private` ?

Dans :

```csharp
private string message = "";
```

et :

```csharp
private void SayHello()
```

le mot `private` indique le niveau d’accès.

Une variable ou une méthode privée est utilisable uniquement depuis sa propre classe.

Dans un composant Razor, le markup et le bloc `@code` forment la même classe.

C’est pour cela que ceci fonctionne :

```razor
<button @onclick="SayHello">
```

même si `SayHello` est privée.

Le bouton n’est pas un programme extérieur qui tente d’accéder à la méthode.

Le markup est transformé en code appartenant à la même classe de composant.

On peut imaginer :

```text
Composant Hello
├── variable privée name
├── variable privée message
├── méthode privée SayHello
└── rendu du bouton
```

Tous ces éléments appartiennent au même composant.

Le mot `private` protège surtout la méthode contre un accès direct depuis une autre classe.

---

![Anatomie d’une méthode C#](ressources/anatomie-methode-csharp.png)

# 13. Construire une chaîne avec `$`

Dans notre méthode :

```csharp
message = $"Bonjour {name}";
```

nous utilisons une chaîne interpolée.

Le symbole `$` placé devant la chaîne permet d’insérer la valeur d’une variable entre accolades.

Si :

```csharp
name = "Alice";
```

alors :

```csharp
$"Bonjour {name}"
```

produit :

```text
Bonjour Alice
```

Autre exemple :

```csharp
int ticketCount = 5;
string message = $"Vous avez {ticketCount} tickets.";
```

Le résultat est :

```text
Vous avez 5 tickets.
```

Sans interpolation, on pourrait écrire :

```csharp
string message = "Vous avez " + ticketCount + " tickets.";
```

Cette opération utilise la concaténation, c’est-à-dire l’assemblage de plusieurs morceaux de texte.

L’interpolation est généralement plus lisible :

```csharp
$"Vous avez {ticketCount} tickets."
```

---

# 14. Les conditions

Une application doit souvent prendre une décision.

Par exemple :

> Si le ticket est fermé, affiche “Ticket fermé”. Sinon, affiche “Ticket ouvert”.

En C#, nous utilisons une condition `if`.

```csharp
if (isClosed)
{
    message = "Ticket fermé";
}
```

Le mot `if` signifie :

> si

Le code entre les accolades est exécuté uniquement si la condition est vraie.

Si :

```csharp
isClosed = true;
```

alors le message devient `"Ticket fermé"`.

Si :

```csharp
isClosed = false;
```

le bloc n’est pas exécuté.

Nous pouvons ajouter une autre possibilité avec `else`.

```csharp
if (isClosed)
{
    message = "Ticket fermé";
}
else
{
    message = "Ticket ouvert";
}
```

Le mot `else` signifie :

> sinon

Le programme choisit donc entre deux chemins.

```text
Le ticket est-il fermé ?
          │
      oui │ non
          │
          ├── "Ticket fermé"
          └── "Ticket ouvert"
```

---

# 15. Comparer des valeurs

Pour vérifier si deux valeurs sont égales, C# utilise :

```csharp
==
```

Par exemple :

```csharp
if (ticketCount == 0)
{
    message = "Aucun ticket";
}
```

Attention à la différence :

```csharp
ticketCount = 0;
```

affecte la valeur zéro à la variable.

```csharp
ticketCount == 0
```

demande si la variable vaut zéro.

On peut lire :

```text
=   affecter une valeur
==  comparer deux valeurs
```

Autres comparaisons utiles :

```csharp
ticketCount != 0
```

signifie différent de zéro.

```csharp
ticketCount > 0
```

signifie supérieur à zéro.

```csharp
ticketCount < 10
```

signifie inférieur à dix.

```csharp
ticketCount >= 5
```

signifie supérieur ou égal à cinq.

---

# 16. Utiliser une condition dans Razor

Une condition C# peut être utilisée directement dans le markup Razor.

```razor
@if (ticketCount == 0)
{
    <p>Aucun ticket.</p>
}
else
{
    <p>Vous avez @ticketCount tickets.</p>
}
```

Si `ticketCount` vaut zéro, Blazor produit :

```html
<p>Aucun ticket.</p>
```

Si `ticketCount` vaut trois, Blazor produit :

```html
<p>Vous avez 3 tickets.</p>
```

Nous retrouvons ici le rôle de Razor : permettre de mélanger une décision C# et du HTML.

---

# 17. Les opérateurs logiques

Il est parfois nécessaire de vérifier plusieurs conditions.

Supposons qu’un utilisateur puisse fermer un ticket uniquement s’il est agent et si le ticket est encore ouvert.

```csharp
if (isAgent && !isClosed)
{
    CloseTicket();
}
```

Le symbole :

```csharp
&&
```

signifie :

> et

Les deux conditions doivent être vraies.

```text
L’utilisateur est agent
ET
le ticket n’est pas fermé
```

Le symbole :

```csharp
!
```

signifie une négation.

```csharp
!isClosed
```

signifie :

> le ticket n’est pas fermé

Pour vérifier si au moins une condition est vraie, on utilise :

```csharp
||
```

Cela signifie :

> ou

Exemple :

```csharp
if (isAgent || isAdmin)
{
    canEdit = true;
}
```

L’utilisateur peut modifier le ticket s’il est agent ou administrateur.

---

![Conditions C#, branchements Razor et opérateurs logiques](ressources/conditions-operateurs-csharp-razor.png)

# 18. Une classe décrit un type d’objet

Nous allons maintenant représenter un ticket avec une classe.

```csharp
public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public bool IsClosed { get; set; }
}
```

Une classe est un plan.

Elle décrit les informations que possédera chaque ticket.

```text
Ticket
├── Id
├── Title
└── IsClosed
```

Le mot :

```csharp
public class Ticket
```

signifie que nous déclarons une classe publique appelée `Ticket`.

Les éléments situés à l’intérieur sont ici des propriétés.

---

# 19. Les propriétés

Prenons :

```csharp
public string Title { get; set; } = "";
```

Cette propriété s’appelle :

```text
Title
```

Elle contient du texte.

Les parties :

```csharp
get;
set;
```

indiquent que la valeur peut être lue et modifiée.

On peut lire la propriété :

```csharp
string currentTitle = ticket.Title;
```

On peut aussi la modifier :

```csharp
ticket.Title = "Écran noir";
```

Les propriétés publiques commencent généralement par une majuscule :

```text
Id
Title
IsClosed
CreatedAt
```

Elles utilisent donc PascalCase.

---

# 20. Créer un objet

Une classe est seulement un plan.

Pour représenter un ticket réel, nous devons créer un objet.

```csharp
Ticket ticket = new Ticket();
```

Le mot `new` demande la création d’une nouvelle instance de la classe.

Nous pouvons ensuite donner des valeurs à ses propriétés.

```csharp
ticket.Id = 1;
ticket.Title = "Imprimante bloquée";
ticket.IsClosed = false;
```

Une écriture plus compacte est fréquente :

```csharp
Ticket ticket = new Ticket
{
    Id = 1,
    Title = "Imprimante bloquée",
    IsClosed = false
};
```

Cet objet représente maintenant un ticket précis.

```text
Objet ticket
├── Id = 1
├── Title = "Imprimante bloquée"
└── IsClosed = false
```

Nous pouvons créer un autre objet :

```csharp
Ticket secondTicket = new Ticket
{
    Id = 2,
    Title = "Mot de passe oublié",
    IsClosed = true
};
```

Les deux objets suivent le même plan, mais contiennent des valeurs différentes.

---

# 21. Ajouter une méthode à une classe

Une classe peut également définir des comportements.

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

Chaque ticket possède maintenant une méthode `Close`.

Nous pouvons écrire :

```csharp
ticket.Close();
```

Après cet appel :

```csharp
ticket.IsClosed
```

vaut `true`.

L’objet modifie son propre état.

Cette approche permet de placer certaines règles directement dans les objets métier.

---

# 22. Une liste de tickets

Une application HelpDesk contient plusieurs tickets.

Nous avons donc besoin d’une collection.

Une collection est une structure capable de contenir plusieurs valeurs.

La collection la plus courante pour commencer est `List<T>`.

```csharp
List<Ticket> tickets = new List<Ticket>();
```

Cette ligne crée une liste destinée à contenir des objets `Ticket`.

La partie :

```csharp
<Ticket>
```

indique le type des éléments autorisés dans la liste.

On peut lire :

```text
List<Ticket>
= liste de tickets
```

Une écriture plus moderne et plus courte est :

```csharp
List<Ticket> tickets = new();
```

C# comprend que `new()` doit créer une `List<Ticket>` grâce au type indiqué à gauche.

---

# 23. Ajouter un élément à une liste

Pour ajouter un ticket :

```csharp
tickets.Add(ticket);
```

On peut aussi créer directement le ticket dans l’appel :

```csharp
tickets.Add(new Ticket
{
    Id = 1,
    Title = "Imprimante bloquée",
    IsClosed = false
});
```

Après plusieurs ajouts :

```csharp
tickets.Add(new Ticket
{
    Id = 1,
    Title = "Imprimante bloquée"
});

tickets.Add(new Ticket
{
    Id = 2,
    Title = "Mot de passe oublié"
});
```

la liste contient deux objets.

```text
tickets
├── Ticket 1
│   └── "Imprimante bloquée"
└── Ticket 2
    └── "Mot de passe oublié"
```

---

# 24. Initialiser directement une liste

Nous pouvons également remplir la liste dès sa création.

```csharp
private List<Ticket> tickets = new()
{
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
};
```

Une syntaxe plus récente de C# permet aussi :

```csharp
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
```

Les deux formes expriment la même idée : la liste possède déjà des éléments au démarrage.

---

# 25. Parcourir une liste avec `foreach`

Pour afficher tous les tickets, nous devons parcourir la liste.

En C#, nous pouvons utiliser :

```csharp
foreach (Ticket ticket in tickets)
{
    Console.WriteLine(ticket.Title);
}
```

Le mot `foreach` signifie approximativement :

> pour chaque élément

On peut lire ce code ainsi :

> Pour chaque objet `Ticket` présent dans la liste `tickets`, place temporairement cet objet dans une variable appelée `ticket`, puis exécute le bloc.

Si la liste contient :

```text
Imprimante bloquée
Mot de passe oublié
Écran noir
```

la boucle s’exécute trois fois.

Première exécution :

```text
ticket = "Imprimante bloquée"
```

Deuxième exécution :

```text
ticket = "Mot de passe oublié"
```

Troisième exécution :

```text
ticket = "Écran noir"
```

---

# 26. Utiliser `foreach` dans Razor

Dans un composant Blazor, nous pouvons produire du HTML pour chaque ticket.

```razor
<ul>
    @foreach (var ticket in tickets)
    {
        <li>@ticket.Title</li>
    }
</ul>
```

Le mot :

```csharp
var
```

demande à C# de déduire le type de la variable.

Comme `tickets` est une `List<Ticket>`, C# comprend que `ticket` est un objet `Ticket`.

Nous pourrions écrire :

```razor
@foreach (Ticket ticket in tickets)
```

mais `var` est souvent plus léger.

Si la liste contient deux tickets, le HTML produit ressemble à :

```html
<ul>
    <li>Imprimante bloquée</li>
    <li>Mot de passe oublié</li>
</ul>
```

---

![Relation entre classe, objets, liste de tickets et boucle foreach](ressources/classe-objet-liste-tickets.png)

# 27. La propriété `Count`

Une liste possède une propriété `Count`.

```csharp
int numberOfTickets = tickets.Count;
```

Si la liste contient trois tickets :

```csharp
tickets.Count
```

vaut `3`.

Dans Razor :

```razor
<p>Nombre de tickets : @tickets.Count</p>
```

Blazor affiche par exemple :

```text
Nombre de tickets : 3
```

Nous pouvons combiner cela avec une condition :

```razor
@if (tickets.Count == 0)
{
    <p>Aucun ticket.</p>
}
else
{
    <p>@tickets.Count tickets disponibles.</p>
}
```

---

# 28. Supprimer un élément

Pour supprimer un objet précis :

```csharp
tickets.Remove(ticket);
```

Pour supprimer tous les éléments :

```csharp
tickets.Clear();
```

Pour supprimer selon une condition :

```csharp
tickets.RemoveAll(ticket => ticket.IsClosed);
```

Cette dernière syntaxe utilise une expression lambda, que nous étudierons plus tard.

Pour commencer, retiens surtout :

```csharp
tickets.Add(ticket);
tickets.Remove(ticket);
tickets.Clear();
```

---

# 29. Trouver un ticket

Nous pouvons chercher un ticket selon son identifiant.

```csharp
Ticket? ticket = tickets.FirstOrDefault(t => t.Id == 2);
```

Cette ligne contient plusieurs notions avancées, mais observons l’idée générale.

Elle signifie :

> Cherche le premier ticket dont l’identifiant vaut 2. Si aucun ticket n’est trouvé, renvoie une valeur vide appelée `null`.

Le type est écrit :

```csharp
Ticket?
```

Le point d’interrogation signifie que la variable peut contenir :

* un objet `Ticket` ;
* ou aucune valeur.

Cette absence de valeur est représentée par :

```csharp
null
```

Nous approfondirons `null` et les expressions lambda plus tard.

Pour le moment, retiens seulement qu’une recherche peut ne rien trouver.

---

# 30. Le mot `null`

`null` signifie :

> aucune instance

Prenons :

```csharp
Ticket? selectedTicket = null;
```

La variable existe, mais elle ne désigne actuellement aucun objet `Ticket`.

Plus tard :

```csharp
selectedTicket = ticket;
```

elle peut désigner un ticket réel.

Il faut éviter de confondre plusieurs valeurs.

```csharp
string message = "";
```

contient une chaîne vide.

```csharp
string? message = null;
```

ne contient aucune chaîne.

```csharp
int count = 0;
```

contient bien un nombre : zéro.

`null` ne signifie donc pas zéro ou chaîne vide. Il signifie absence d’objet ou de valeur.

---

# 31. Un premier composant HelpDesk complet

Regroupons les notions étudiées.

```razor
@page "/simple-tickets"

<h1>Tickets</h1>

<p>Nombre de tickets : @tickets.Count</p>

@if (tickets.Count == 0)
{
    <p>Aucun ticket disponible.</p>
}
else
{
    <ul>
        @foreach (var ticket in tickets)
        {
            <li>
                @ticket.Title

                @if (ticket.IsClosed)
                {
                    <span>— Fermé</span>
                }
                else
                {
                    <button @onclick="() => CloseTicket(ticket)">
                        Fermer
                    </button>
                }
            </li>
        }
    </ul>
}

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

    private void CloseTicket(Ticket ticket)
    {
        ticket.IsClosed = true;
    }

    private class Ticket
    {
        public int Id { get; set; }

        public string Title { get; set; } = "";

        public bool IsClosed { get; set; }
    }
}
```

Ne t’inquiète pas pour cette syntaxe :

```razor
@onclick="() => CloseTicket(ticket)"
```

Nous l’étudierons dans le chapitre sur les événements.

Pour le moment, observe le fonctionnement général.

Le composant possède une liste de tickets.

```csharp
private List<Ticket> tickets
```

Chaque ticket possède :

```csharp
Id
Title
IsClosed
```

La boucle parcourt les tickets :

```razor
@foreach (var ticket in tickets)
```

Pour chaque ticket, Blazor affiche le titre.

```razor
@ticket.Title
```

Une condition vérifie si le ticket est fermé.

```razor
@if (ticket.IsClosed)
```

S’il est fermé, le texte `Fermé` est affiché.

Sinon, un bouton permet d’appeler la méthode :

```csharp
CloseTicket(ticket)
```

La méthode reçoit le ticket concerné et modifie son état :

```csharp
ticket.IsClosed = true;
```

Blazor actualise ensuite l’interface.

---

# 32. La différence entre une classe et un composant

Un composant Blazor est une classe particulière, spécialisée dans l’interface.

Une classe `Ticket` représente une donnée métier.

```csharp
public class Ticket
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
}
```

Un composant `TicketCard.razor` représente une partie visible de l’écran.

```razor
<article>
    <h2>@Ticket.Title</h2>
</article>
```

On peut résumer :

```text
Classe Ticket
= représente les données et éventuellement les règles d’un ticket

Composant TicketCard
= représente l’affichage d’un ticket dans l’interface
```

Le composant peut utiliser un objet `Ticket`, mais les deux ne jouent pas le même rôle.

---

# 33. État du composant et état du ticket

Dans ce composant :

```csharp
private List<Ticket> tickets = ...;
```

la liste appartient à l’état du composant.

Chaque objet `Ticket` possède aussi son propre état :

```csharp
ticket.Title
ticket.IsClosed
```

Quand nous écrivons :

```csharp
ticket.IsClosed = true;
```

nous modifions l’état de l’objet.

Comme cet objet est utilisé par le composant pour produire l’interface, Blazor peut ensuite afficher la nouvelle valeur.

```text
Avant :
IsClosed = false
Bouton « Fermer »

Après :
IsClosed = true
Texte « Fermé »
```

Cette relation entre état et rendu est centrale dans Blazor.

---

![Différence entre l’état du composant et l’état d’un ticket](ressources/etat-composant-etat-ticket.png)

# 34. Ce qu’il faut retenir

Une variable conserve une valeur.

```csharp
string name = "Alice";
```

Chaque variable possède un type.

```text
string  → texte
int     → nombre entier
bool    → vrai ou faux
```

Une méthode regroupe des instructions sous un nom.

```csharp
private void CloseTicket()
{
    isClosed = true;
}
```

`private` signifie que le membre est utilisé uniquement à l’intérieur de sa propre classe.

`void` signifie que la méthode ne renvoie aucune valeur.

Une condition permet de choisir entre plusieurs chemins.

```csharp
if (isClosed)
{
}
else
{
}
```

Une classe décrit une catégorie d’objets.

```csharp
public class Ticket
```

Un objet est une instance réelle de cette classe.

```csharp
Ticket ticket = new Ticket();
```

Une liste contient plusieurs objets du même type.

```csharp
List<Ticket> tickets = new();
```

Une boucle `foreach` parcourt les éléments de la liste.

```csharp
foreach (var ticket in tickets)
```

Razor permet d’utiliser ces éléments C# directement dans l’interface.

```razor
@if (...)
@foreach (...)
@ticket.Title
```

La phrase essentielle du chapitre est :

> Dans un composant Blazor, le C# sert à représenter l’état et les actions de l’interface : les variables conservent les valeurs, les méthodes décrivent les actions, les classes représentent les données et les listes permettent de manipuler plusieurs objets.
