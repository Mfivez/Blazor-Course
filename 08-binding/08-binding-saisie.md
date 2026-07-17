# Cours 8 — Saisie utilisateur et liaison de données avec `@bind`

Dans le chapitre précédent, nous avons rendu notre application interactive.

L’utilisateur peut maintenant cliquer sur des boutons pour fermer, rouvrir ou supprimer un ticket. Le trajet était relativement simple : le navigateur détectait un clic, Blazor appelait une méthode C#, la méthode modifiait l’état du composant, puis l’interface était actualisée.

Nous allons maintenant traiter une interaction différente : la saisie de texte.

Notre objectif est d’ajouter deux champs à la page :

```text
Un champ de recherche
→ l’utilisateur saisit quelques lettres
→ la liste se filtre immédiatement

Un champ de création
→ l’utilisateur saisit le titre d’un incident
→ il clique sur Ajouter
→ un nouveau ticket apparaît
```

Cela va nous amener à comprendre une notion fondamentale de Blazor : la **liaison de données**, appelée **data binding** en anglais.

---

# 1. Le problème à résoudre

Supposons que nous ajoutions ce champ HTML à notre page :

```razor
<input type="text" />
```

Le navigateur affiche une zone dans laquelle l’utilisateur peut écrire.

Il peut par exemple saisir :

```text
Connexion impossible
```

Mais notre composant C# ne connaît pas encore cette valeur.

Le texte existe seulement dans l’élément HTML du navigateur.

Nous avons donc deux mondes :

```text
Navigateur
└── champ contenant "Connexion impossible"

Composant C#
└── aucune variable ne contient encore ce texte
```

Pour créer un ticket, notre méthode C# doit pouvoir récupérer la valeur saisie.

Nous allons donc ajouter une variable :

```csharp
private string newTicketTitle = "";
```

Nous devons maintenant créer une relation entre cette variable et le champ HTML.

C’est précisément le rôle du binding.

---

# 2. Une liaison dans un seul sens

Commençons par écrire :

```razor
<input
    type="text"
    value="@newTicketTitle" />
```

L’attribut HTML :

```razor
value="@newTicketTitle"
```

indique que la valeur initiale du champ doit provenir de la variable C#.

Si nous déclarons :

```csharp
private string newTicketTitle = "Imprimante bloquée";
```

le navigateur affiche :

```text
┌────────────────────────────┐
│ Imprimante bloquée         │
└────────────────────────────┘
```

Nous avons donc une première direction :

```text
Variable C#
    ↓
Champ HTML
```

Le composant fournit une valeur au navigateur.

Cependant, si l’utilisateur remplace le texte par :

```text
Écran noir
```

la variable C# n’est pas automatiquement mise à jour.

Le champ visible contient `Écran noir`, mais le composant peut toujours conserver :

```csharp
newTicketTitle == "Imprimante bloquée"
```

La liaison est donc incomplète.

```text
C# → navigateur
```

fonctionne, mais :

```text
navigateur → C#
```

ne fonctionne pas encore.

On parle ici d’une **liaison dans un seul sens**.

---

# 3. Récupérer manuellement la nouvelle valeur

Nous pouvons écouter l’événement de modification du champ :

```razor
<input
    type="text"
    value="@newTicketTitle"
    @onchange="HandleTitleChange" />
```

Puis ajouter cette méthode :

```csharp
private void HandleTitleChange(ChangeEventArgs eventArgs)
{
    newTicketTitle =
        eventArgs.Value?.ToString() ?? "";
}
```

Décomposons ce code.

L’événement :

```razor
@onchange
```

se produit lorsque la valeur du champ est validée ou modifiée, généralement lorsque l’utilisateur quitte le champ après l’avoir changé.

Blazor appelle alors :

```csharp
HandleTitleChange
```

et lui transmet un objet de type :

```csharp
ChangeEventArgs
```

Cet objet contient des informations sur la modification.

La nouvelle valeur se trouve dans :

```csharp
eventArgs.Value
```

Nous la transformons en texte :

```csharp
eventArgs.Value?.ToString()
```

Puis nous utilisons :

```csharp
?? ""
```

pour obtenir une chaîne vide dans le cas où aucune valeur ne serait disponible.

Le trajet complet devient :

```text
L’utilisateur écrit
       ↓
Le navigateur modifie le champ
       ↓
L’événement onchange se produit
       ↓
Blazor appelle HandleTitleChange
       ↓
La méthode récupère eventArgs.Value
       ↓
newTicketTitle est mise à jour
```

Cette écriture permet de comprendre le mécanisme, mais elle est assez longue pour une opération très fréquente.

Blazor fournit donc une syntaxe plus courte : `@bind`.

---

# 4. La directive `@bind`

Remplaçons le champ précédent par :

```razor
<input
    type="text"
    @bind="newTicketTitle" />
```

Cette ligne indique à Blazor :

> Relie la valeur de ce champ à la variable `newTicketTitle`.

Cette liaison fonctionne dans les deux directions.

```text
Variable C#
    ↓
Valeur affichée dans le champ

Valeur saisie dans le champ
    ↓
Variable C#
```

On parle donc d’une **liaison bidirectionnelle**, ou **two-way binding**.

Conceptuellement, cette syntaxe :

```razor
<input @bind="newTicketTitle" />
```

prend en charge à la fois la valeur affichée par l’élément et l’événement qui remet la nouvelle valeur dans la variable. La liaison `@bind` utilise par défaut l’événement DOM `change`, appelé `onchange` dans Razor.

Nous n’avons plus besoin d’écrire manuellement :

```razor
value="@newTicketTitle"
@onchange="HandleTitleChange"
```

ni de conserver la méthode :

```csharp
HandleTitleChange
```

Blazor prend en charge cette mécanique.

---

![Fonctionnement de la liaison bidirectionnelle avec @bind](ressources/liaison-donnees-bind.png)

# 5. Observer le binding dans le projet

Avant de modifier définitivement la page, ajoutons un petit exemple temporaire sous le titre :

```razor
<label for="binding-test">
    Texte de test
</label>

<input
    id="binding-test"
    type="text"
    @bind="newTicketTitle" />

<p>
    Valeur C# :
    <strong>@newTicketTitle</strong>
</p>
```

Dans `@code`, ajoute :

```csharp
private string newTicketTitle = "";
```

Lance l’application avec :

```bash
dotnet watch
```

Puis ouvre la page `/tickets`.

Écris dans le champ :

```text
Écran noir
```

Pendant que le curseur reste dans le champ, le paragraphe ne change probablement pas immédiatement.

Clique ensuite ailleurs dans la page.

Le paragraphe devient :

```text
Valeur C# : Écran noir
```

Pourquoi la mise à jour attend-elle que le champ perde le focus ?

Parce que `@bind` utilise par défaut l’événement :

```text
onchange
```

Pour un champ texte, cet événement se produit généralement lorsque la modification est validée, notamment lorsque l’utilisateur quitte le champ.

---

# 6. Qu’est-ce que le focus ?

Le **focus** désigne l’élément qui reçoit actuellement les actions du clavier.

Quand tu cliques dans un champ texte, le curseur apparaît à l’intérieur.

```text
┌────────────────────────────┐
│ Écran noir|                │
└────────────────────────────┘
              ↑
           curseur
```

Ce champ possède alors le focus.

Lorsque tu cliques sur un bouton ou dans un autre champ, le premier élément perd le focus.

```text
Champ sélectionné
→ possède le focus

L’utilisateur clique ailleurs
→ perd le focus
```

L’événement `onchange` d’un champ texte se produit généralement à ce moment-là si sa valeur a été modifiée.

Pour certains besoins, ce comportement est suffisant.

Pour une recherche instantanée, nous voulons cependant connaître la valeur après chaque modification du champ.

---

# 7. L’événement `oninput`

Le navigateur possède un autre événement :

```text
input
```

Dans Razor, nous l’écrivons :

```razor
oninput
```

Cet événement est déclenché lorsque la valeur visible du champ change.

Pour un champ texte, cela se produit généralement à chaque caractère saisi ou supprimé.

Nous pouvons demander à `@bind` d’utiliser cet événement :

```razor
<input
    type="text"
    @bind="newTicketTitle"
    @bind:event="oninput" />
```

La directive :

```razor
@bind:event="oninput"
```

modifie l’événement utilisé par le binding.

Le trajet devient maintenant :

```text
L’utilisateur écrit E
→ newTicketTitle vaut "E"

Il écrit c
→ newTicketTitle vaut "Ec"

Il écrit r
→ newTicketTitle vaut "Ecr"

Il écrit a
→ newTicketTitle vaut "Ecra"

Il écrit n
→ newTicketTitle vaut "Ecran"
```

La documentation distingue bien les deux comportements : `@bind` utilise `onchange` par défaut, tandis que `@bind:event="oninput"` met la valeur à jour à chaque événement `input`, donc pendant la modification du champ.

Modifie notre exemple temporaire :

```razor
<input
    id="binding-test"
    type="text"
    @bind="newTicketTitle"
    @bind:event="oninput" />
```

Le paragraphe est maintenant actualisé pendant la saisie :

```text
Valeur C# : É
Valeur C# : Éc
Valeur C# : Écr
Valeur C# : Écra
Valeur C# : Écran
```

---

# 8. Le trajet d’une touche en Interactive Server

Notre projet utilise actuellement Interactive Server.

Lorsque l’utilisateur saisit un caractère, voici ce qui se produit de manière simplifiée :

```text
1. L’utilisateur appuie sur une touche

2. Le navigateur modifie la valeur visible du champ

3. L’événement input est déclenché

4. Blazor transmet la nouvelle valeur au serveur

5. La variable newTicketTitle est modifiée sur le serveur

6. Blazor relance le rendu du composant

7. Le paragraphe utilisant newTicketTitle est recalculé

8. Les modifications nécessaires sont envoyées au navigateur
```

Avec :

```razor
@bind:event="oninput"
```

ce cycle peut se produire à chaque modification du champ.

Cela est pratique pour une recherche instantanée, mais cela signifie également davantage de communications entre le navigateur et le serveur en mode Interactive Server.

Nous n’avons pas besoin de nous inquiéter de cette charge pour notre petit exercice. Il faut simplement comprendre que `oninput` est plus fréquent que `onchange`.

---

# 9. Ajouter le véritable champ de recherche

Nous allons maintenant supprimer l’exemple temporaire et créer une zone réellement utile.

Dans le bloc `@code`, ajoute :

```csharp
private string searchText = "";
```

Puis ajoute cette section sous la notification :

```razor
<section
    class="ticket-tools"
    aria-labelledby="ticket-tools-title">

    <h2 id="ticket-tools-title">
        Rechercher et créer
    </h2>

    <div class="form-field">
        <label for="ticket-search">
            Rechercher un ticket
        </label>

        <input
            id="ticket-search"
            type="search"
            placeholder="Exemple : imprimante"
            @bind="searchText"
            @bind:event="oninput" />
    </div>
</section>
```

Le type HTML :

```html
type="search"
```

indique qu’il s’agit d’un champ de recherche.

Il se comporte principalement comme un champ texte, mais son rôle est plus explicite pour le navigateur et pour certains outils d’assistance.

La balise :

```razor
<label for="ticket-search">
```

est associée au champ possédant :

```razor
id="ticket-search"
```

Cette association permet notamment à l’utilisateur de cliquer sur le texte du label pour sélectionner le champ. Elle aide également les technologies d’assistance à comprendre la fonction du champ.

---

# 10. Calculer la liste visible

Nous ne voulons pas supprimer les tickets qui ne correspondent pas à la recherche.

Nous voulons seulement décider quels tickets doivent être affichés.

Ajoute cette méthode dans `@code` :

```csharp
private List<Ticket> GetVisibleTickets()
{
    if (string.IsNullOrWhiteSpace(searchText))
    {
        return new List<Ticket>(tickets);
    }

    var visibleTickets = new List<Ticket>();
    var textToFind = searchText.Trim();

    foreach (var ticket in tickets)
    {
        if (ticket.Title.Contains(
            textToFind,
            StringComparison.OrdinalIgnoreCase))
        {
            visibleTickets.Add(ticket);
        }
    }

    return visibleTickets;
}
```

Cette méthode commence par vérifier si la recherche est vide :

```csharp
if (string.IsNullOrWhiteSpace(searchText))
```

Si elle est vide, tous les tickets doivent être affichés.

Nous retournons donc une nouvelle liste contenant les tickets actuels :

```csharp
return new List<Ticket>(tickets);
```

Si l’utilisateur a saisi du texte, nous créons une liste vide :

```csharp
var visibleTickets = new List<Ticket>();
```

Puis nous parcourons tous les tickets.

```csharp
foreach (var ticket in tickets)
```

Pour chaque ticket, nous vérifions si son titre contient le texte recherché :

```csharp
ticket.Title.Contains(
    textToFind,
    StringComparison.OrdinalIgnoreCase)
```

`Contains` signifie :

> contient

La partie :

```csharp
StringComparison.OrdinalIgnoreCase
```

demande d’ignorer la différence entre les majuscules et les minuscules.

Ainsi, les recherches suivantes peuvent retrouver `Imprimante bloquée` :

```text
imprimante
Imprimante
IMPRIMANTE
```

Quand le titre correspond, nous ajoutons le ticket à la liste visible :

```csharp
visibleTickets.Add(ticket);
```

La méthode retourne finalement cette liste.

---

# 11. Utiliser la liste filtrée dans Razor

Au début de `Tickets.razor`, modifie le bloc de calcul :

```razor
@{
    var visibleTickets = GetVisibleTickets();
    var pageHeading = $"Tickets ({tickets.Count})";
}
```

Nous possédons maintenant deux listes conceptuellement différentes :

```text
tickets
→ tous les tickets du composant

visibleTickets
→ les tickets correspondant à la recherche actuelle
```

La recherche ne modifie pas la liste originale.

Elle modifie seulement ce que la page décide d’afficher.

Dans la boucle, remplace :

```razor
@foreach (var ticket in tickets)
```

par :

```razor
@foreach (var ticket in visibleTickets)
```

À chaque caractère saisi dans le champ :

1. `searchText` est mise à jour ;
2. le composant est rendu de nouveau ;
3. `GetVisibleTickets()` est appelée ;
4. `visibleTickets` contient les nouvelles correspondances ;
5. la boucle produit la nouvelle liste.

Les gestionnaires d’événements et les liaisons interactives entraînent normalement un nouveau rendu de l’interface, sans qu’il soit nécessaire d’appeler manuellement `StateHasChanged`.

---

# 12. Afficher un message de recherche

Ajoute sous le champ :

```razor
@if (!string.IsNullOrWhiteSpace(searchText))
{
    <p class="search-summary" role="status">
        @visibleTickets.Count résultat(s)
        pour « @searchText ».
    </p>
}
```

Supposons que l’utilisateur écrive :

```text
mot
```

La page affiche :

```text
1 résultat(s) pour « mot ».
```

La valeur visible vient directement de la variable :

```razor
@searchText
```

et le nombre vient de :

```razor
@visibleTickets.Count
```

Nous retrouvons donc tout le cycle du binding :

```text
Saisie dans le navigateur
        ↓
searchText en C#
        ↓
GetVisibleTickets()
        ↓
visibleTickets
        ↓
nouvelle interface
```

---

![Trajet complet d’une recherche et mise à jour de la liste filtrée](ressources/trajet-recherche-tickets.png)

# 13. Distinguer une liste vide d’une recherche sans résultat

Notre page doit maintenant gérer deux situations différentes.

La première :

```text
Aucun ticket n’existe dans l’application
```

La deuxième :

```text
Des tickets existent,
mais aucun ne correspond à la recherche
```

Modifie la zone d’affichage :

```razor
@if (tickets.Count == 0)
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
        @CountClosedTickets()
        sur
        @tickets.Count
    </p>

    <ul class="ticket-list">
        @foreach (var ticket in visibleTickets)
        {
            ...
        }
    </ul>
}
```

Cette distinction améliore la compréhension de l’interface.

Si aucun ticket n’existe, l’utilisateur doit probablement en créer un.

Si aucun ticket ne correspond à la recherche, il peut modifier ou effacer son texte de recherche.

---

# 14. Ajouter le champ de création

Nous allons maintenant ajouter un second champ dans la section `ticket-tools`.

Dans le bloc `@code`, conserve :

```csharp
private string newTicketTitle = "";
```

Puis ajoute sous le champ de recherche :

```razor
<div class="form-field">
    <label for="new-ticket-title">
        Titre du nouveau ticket
    </label>

    <input
        id="new-ticket-title"
        type="text"
        maxlength="100"
        placeholder="Décrivez brièvement le problème"
        @bind="newTicketTitle"
        @bind:event="oninput" />

    <p
        id="new-ticket-title-help"
        class="field-help">

        @newTicketTitle.Length
        caractère(s) sur 100
    </p>
</div>
```

Nous utilisons de nouveau :

```razor
@bind:event="oninput"
```

car nous voulons actualiser le compteur de caractères pendant la saisie.

Si l’utilisateur écrit :

```text
Écran noir
```

la propriété :

```csharp
newTicketTitle.Length
```

vaut `10`, espace compris.

La page affiche donc :

```text
10 caractère(s) sur 100
```

L’attribut :

```html
maxlength="100"
```

indique au navigateur que le champ ne doit pas accepter plus de cent caractères dans une utilisation normale.

Nous le considérons ici comme une aide d’interface. Plus tard, notre formulaire et notre serveur appliqueront également de véritables règles de validation.

---

# 15. Ajouter le bouton de création

Sous le champ, ajoute :

```razor
<button
    type="button"
    class="add-button"
    disabled="@string.IsNullOrWhiteSpace(newTicketTitle)"
    @onclick="AddTicket">

    Ajouter le ticket
</button>
```

Le bouton utilise une méthode que nous allons créer :

```razor
@onclick="AddTicket"
```

Il possède également un attribut :

```razor
disabled="@string.IsNullOrWhiteSpace(newTicketTitle)"
```

La méthode :

```csharp
string.IsNullOrWhiteSpace(newTicketTitle)
```

renvoie `true` si la chaîne est :

* vide ;
* nulle ;
* composée uniquement d’espaces.

Lorsque le résultat vaut `true`, le bouton est désactivé.

```text
Champ vide
→ bouton désactivé

Texte saisi
→ bouton activé
```

Comme la variable est mise à jour à chaque saisie grâce à `oninput`, l’état du bouton change immédiatement.

Le bouton devient donc un autre reflet de la variable C#.

```text
newTicketTitle
       ↓
texte du champ
compteur de caractères
état activé ou désactivé du bouton
```

Une seule valeur C# influence plusieurs parties de l’interface.

---

# 16. Créer l’identifiant suivant

Nos deux tickets existants utilisent les identifiants :

```text
1
2
```

Le prochain ticket doit recevoir l’identifiant `3`.

Ajoute dans `@code` :

```csharp
private int nextTicketId = 3;
```

Cette variable conserve le prochain identifiant disponible.

À chaque création, nous utiliserons sa valeur, puis nous l’augmenterons.

```text
Avant la création :
nextTicketId = 3

Ticket créé :
Id = 3

Après la création :
nextTicketId = 4
```

Cette gestion est suffisante pour notre liste temporaire en mémoire.

Une véritable base de données pourra générer les identifiants plus tard.

---

# 17. La méthode `AddTicket`

Ajoute cette méthode :

```csharp
private void AddTicket()
{
    var title = newTicketTitle.Trim();

    if (string.IsNullOrWhiteSpace(title))
    {
        notificationMessage =
            "Veuillez saisir un titre.";

        return;
    }

    var ticket = new Ticket
    {
        Id = nextTicketId,
        Title = title,
        IsClosed = false
    };

    tickets.Add(ticket);

    nextTicketId++;

    newTicketTitle = "";
    searchText = "";

    notificationMessage =
        $"Le ticket « {ticket.Title} » a été ajouté.";
}
```

Nous allons la lire lentement.

---

# 18. Nettoyer le titre avec `Trim`

La première instruction est :

```csharp
var title = newTicketTitle.Trim();
```

`Trim` retire les espaces situés au début et à la fin du texte.

Si l’utilisateur saisit :

```text
"   Imprimante bloquée   "
```

la valeur nettoyée devient :

```text
"Imprimante bloquée"
```

Les espaces situés entre les mots sont conservés.

```text
Avant :
"   Mot de passe oublié   "

Après :
"Mot de passe oublié"
```

Nous plaçons le résultat dans une variable locale :

```csharp
title
```

Cette variable existe seulement pendant l’exécution de `AddTicket`.

---

# 19. Vérifier la valeur malgré le bouton désactivé

Le bouton est désactivé lorsque le titre est vide.

Nous vérifions pourtant encore la valeur dans la méthode :

```csharp
if (string.IsNullOrWhiteSpace(title))
{
    notificationMessage =
        "Veuillez saisir un titre.";

    return;
}
```

Pourquoi vérifier deux fois ?

Le bouton désactivé améliore l’interface. Il guide l’utilisateur normal.

Mais la méthode doit également protéger sa propre logique.

Nous ne voulons pas que `AddTicket` dépende uniquement de l’état visuel d’un bouton.

Cette méthode pourrait plus tard être appelée depuis un autre endroit du composant, ou l’interface pourrait évoluer.

Le mot :

```csharp
return;
```

interrompt immédiatement la méthode.

Aucun ticket n’est créé si le titre est vide.

---

# 20. Construire le nouvel objet

Nous créons ensuite un ticket :

```csharp
var ticket = new Ticket
{
    Id = nextTicketId,
    Title = title,
    IsClosed = false
};
```

L’identifiant provient de :

```csharp
nextTicketId
```

Le titre provient de la valeur nettoyée :

```csharp
title
```

Le ticket est ouvert au moment de sa création :

```csharp
IsClosed = false
```

Si l’état actuel est :

```text
nextTicketId = 3
title = "Écran noir"
```

l’objet créé contient :

```text
Id = 3
Title = "Écran noir"
IsClosed = false
```

---

# 21. Ajouter l’objet à la collection

Nous ajoutons le ticket à la liste :

```csharp
tickets.Add(ticket);
```

Avant :

```text
tickets
├── Ticket 1
└── Ticket 2
```

Après :

```text
tickets
├── Ticket 1
├── Ticket 2
└── Ticket 3
```

Blazor relance ensuite le rendu après l’événement du bouton.

La variable :

```csharp
tickets.Count
```

passe de `2` à `3`.

Le titre de la page devient :

```text
Tickets (3)
```

La boucle trouve le nouvel objet et produit une nouvelle carte.

---

# 22. Préparer l’identifiant suivant

Cette instruction :

```csharp
nextTicketId++;
```

augmente la variable d’une unité.

```text
3 devient 4
4 devient 5
5 devient 6
```

Le prochain ticket ne réutilisera donc pas le même identifiant.

Même si le ticket numéro 3 est ensuite supprimé, notre compteur continuera normalement avec 4.

Cela évite de réutiliser immédiatement un identifiant qui a déjà existé.

---

# 23. Vider les champs après la création

Après l’ajout, nous écrivons :

```csharp
newTicketTitle = "";
```

Comme le champ est lié avec :

```razor
@bind="newTicketTitle"
```

la nouvelle valeur C# est renvoyée vers l’interface.

Le champ devient vide.

C’est la direction inverse du binding :

```text
Variable C# modifiée par la méthode
        ↓
Champ HTML actualisé
```

Nous vidons également :

```csharp
searchText = "";
```

Cela supprime le filtre actif afin que le ticket nouvellement créé soit immédiatement visible, même si son titre ne correspondait pas à la recherche précédente.

Le champ de recherche est lui aussi actualisé automatiquement grâce à `@bind`.

Nous observons donc bien les deux directions :

```text
Utilisateur écrit
→ variable C#

Méthode modifie la variable
→ champ du navigateur
```

---

# 24. Afficher la notification

La dernière instruction prépare le message :

```csharp
notificationMessage =
    $"Le ticket « {ticket.Title} » a été ajouté.";
```

Le composant est rendu de nouveau.

La condition déjà présente :

```razor
@if (!string.IsNullOrWhiteSpace(notificationMessage))
```

devient vraie.

L’utilisateur voit :

```text
Le ticket « Écran noir » a été ajouté.
```

Une seule action modifie donc plusieurs parties de l’état :

```text
tickets
→ contient un objet supplémentaire

nextTicketId
→ augmente

newTicketTitle
→ redevient vide

searchText
→ redevient vide

notificationMessage
→ contient un message de confirmation
```

Blazor recalcule toutes les parties du markup qui dépendent de ces valeurs.

---

# 25. Une même variable peut être utilisée plusieurs fois

Prenons :

```csharp
private string newTicketTitle = "";
```

Cette variable est utilisée par le champ :

```razor
@bind="newTicketTitle"
```

par le compteur :

```razor
@newTicketTitle.Length
```

par le bouton :

```razor
disabled="@string.IsNullOrWhiteSpace(newTicketTitle)"
```

et par la méthode :

```csharp
var title = newTicketTitle.Trim();
```

Nous pouvons représenter cette relation ainsi :

```text
                        ┌── valeur du champ
                        │
newTicketTitle ─────────├── compteur de caractères
                        │
                        ├── état du bouton
                        │
                        └── création du ticket
```

C’est une idée essentielle des interfaces déclaratives.

Nous ne donnons pas manuellement une instruction à chaque élément visuel.

Nous décrivons plutôt :

> Voici ce que chaque élément doit afficher pour la valeur actuelle de `newTicketTitle`.

Quand la valeur change, Blazor recalcule le résultat.

---

# 26. `@bind` est sensible à la casse

Les directives Razor sont sensibles aux majuscules et aux minuscules.

La bonne écriture est :

```razor
@bind
```

et :

```razor
@bind:event
```

Ces écritures sont incorrectes :

```razor
@Bind
@Bind:Event
@BIND
```

La documentation Blazor précise que les attributs de binding sont sensibles à la casse.

C# est lui aussi sensible à la casse.

Ces deux noms seraient considérés comme différents :

```csharp
searchText
SearchText
```

Il faut donc recopier précisément le nom de la variable.

---

# 27. Éviter de combiner `@bind` et `@onchange`

On pourrait être tenté d’écrire :

```razor
<input
    @bind="newTicketTitle"
    @onchange="HandleChange" />
```

Mais `@bind` utilise déjà `onchange` par défaut.

Les deux mécanismes chercheraient donc à gérer le même attribut événementiel.

Pour exécuter une action après un binding, Blazor propose notamment :

```razor
@bind:after
```

Par exemple :

```razor
<input
    @bind="searchText"
    @bind:event="oninput"
    @bind:after="AfterSearchChanged" />
```

avec :

```csharp
private void AfterSearchChanged()
{
    // Action effectuée après la mise à jour de searchText.
}
```

La méthode indiquée par `@bind:after` est exécutée après l’affectation de la nouvelle valeur liée.

Nous n’en avons pas besoin pour notre recherche actuelle, car le nouveau rendu recalcule déjà automatiquement la liste visible.

Nous retiendrons simplement la règle :

> Ne mélange pas `@bind` et un gestionnaire du même événement sans raison précise.

---

# 28. Lier d’autres types de données

`@bind` ne fonctionne pas uniquement avec du texte.

## Une case à cocher

Nous pourrions ajouter :

```csharp
private bool showClosedTickets = true;
```

Puis :

```razor
<label>
    <input
        type="checkbox"
        @bind="showClosedTickets" />

    Afficher les tickets fermés
</label>
```

La case à cocher représente une valeur booléenne.

```text
Case cochée
→ showClosedTickets = true

Case décochée
→ showClosedTickets = false
```

## Un nombre

Nous pourrions écrire :

```csharp
private int maximumResults = 10;
```

Puis :

```razor
<input
    type="number"
    @bind="maximumResults" />
```

Blazor doit alors convertir le texte du champ en nombre entier.

## Une date

Nous pourrions déclarer :

```csharp
private DateTime requestedDate = DateTime.Today;
```

Puis :

```razor
<input
    type="date"
    @bind="requestedDate" />
```

Blazor fournit des mécanismes de conversion pour plusieurs types courants.

Nous n’allons pas ajouter ces champs au HelpDesk pour le moment. Ils deviendront plus pertinents lorsque nous construirons le véritable formulaire avec les composants `EditForm`, `InputText`, `InputSelect` et `InputDate`.

---

![Trajet complet de la saisie à la création d’un ticket](ressources/trajet-creation-ticket.png)

# 29. Les limites de notre création actuelle

Notre zone de création fonctionne, mais ce n’est pas encore un véritable formulaire Blazor.

Elle utilise :

```razor
<input>
<button>
```

et une méthode appelée par un clic.

Il manque encore plusieurs éléments importants :

* une validation structurée ;
* des messages d’erreur liés à chaque champ ;
* un modèle spécifique au formulaire ;
* une gestion de la soumission ;
* des composants de saisie Blazor ;
* des règles comme la longueur minimale ;
* la priorité du ticket ;
* la description ;
* le demandeur.

Nous ajouterons ces mécanismes plus tard avec `EditForm`.

Pour le moment, cette version est idéale pour comprendre le binding sans introduire en même temps tout le système de formulaires.

---

# 30. Ajouter les styles de la zone de saisie

Ouvre :

```text
Components/Pages/Tickets.razor.css
```

Ajoute :

```css
.ticket-tools {
    display: grid;
    gap: 1rem;
    max-width: 42rem;
    margin-bottom: 1.5rem;
    padding: 1rem;
    border: 1px solid #d7d7d7;
    border-radius: 0.5rem;
    background: #fafafa;
}

.ticket-tools h2 {
    margin: 0;
    font-size: 1.2rem;
}

.form-field {
    display: grid;
    gap: 0.35rem;
}

.form-field label {
    font-weight: 600;
}

.form-field input {
    width: 100%;
    padding: 0.6rem;
    border: 1px solid #777;
    border-radius: 0.35rem;
    font: inherit;
}

.form-field input:focus {
    outline: 0.18rem solid #8cb9f2;
    outline-offset: 0.1rem;
}

.field-help,
.search-summary {
    margin: 0;
    color: #555;
    font-size: 0.9rem;
}

.add-button {
    width: fit-content;
    padding: 0.55rem 0.9rem;
    border: 1px solid #245fa8;
    border-radius: 0.35rem;
    background: #245fa8;
    color: white;
    cursor: pointer;
}

.add-button:hover:not(:disabled) {
    background: #194a86;
}

.add-button:disabled {
    cursor: not-allowed;
    opacity: 0.55;
}
```

Le sélecteur :

```css
.add-button:hover:not(:disabled)
```

signifie :

> Applique ce style lorsque le bouton est survolé, sauf s’il est désactivé.

Le CSS ne décide pas si le bouton doit être désactivé.

Cette décision appartient toujours au markup Razor :

```razor
disabled="@string.IsNullOrWhiteSpace(newTicketTitle)"
```

---

# 31. Le code final de `Tickets.razor`

À la fin de ce chapitre, le composant peut contenir :

```razor
@page "/tickets"

@{
    var visibleTickets = GetVisibleTickets();
    var pageHeading = $"Tickets ({tickets.Count})";
}

<PageTitle>@pageHeading</PageTitle>

<h1>@pageHeading</h1>

@if (!string.IsNullOrWhiteSpace(notificationMessage))
{
    <p class="notification" role="status">
        @notificationMessage
    </p>
}

<section
    class="ticket-tools"
    aria-labelledby="ticket-tools-title">

    <h2 id="ticket-tools-title">
        Rechercher et créer
    </h2>

    <div class="form-field">
        <label for="ticket-search">
            Rechercher un ticket
        </label>

        <input
            id="ticket-search"
            type="search"
            placeholder="Exemple : imprimante"
            @bind="searchText"
            @bind:event="oninput" />

        @if (!string.IsNullOrWhiteSpace(searchText))
        {
            <p class="search-summary" role="status">
                @visibleTickets.Count résultat(s)
                pour « @searchText ».
            </p>
        }
    </div>

    <div class="form-field">
        <label for="new-ticket-title">
            Titre du nouveau ticket
        </label>

        <input
            id="new-ticket-title"
            type="text"
            maxlength="100"
            placeholder="Décrivez brièvement le problème"
            @bind="newTicketTitle"
            @bind:event="oninput" />

        <p
            id="new-ticket-title-help"
            class="field-help">

            @newTicketTitle.Length
            caractère(s) sur 100
        </p>
    </div>

    <button
        type="button"
        class="add-button"
        disabled="@string.IsNullOrWhiteSpace(newTicketTitle)"
        @onclick="AddTicket">

        Ajouter le ticket
    </button>
</section>

@if (tickets.Count == 0)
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
        @CountClosedTickets()
        sur
        @tickets.Count
    </p>

    <ul class="ticket-list">
        @foreach (var ticket in visibleTickets)
        {
            <li
                @key="ticket.Id"
                class="@GetTicketCssClass(ticket)">

                <h2>@ticket.Title</h2>

                <p class="ticket-reference">
                    Référence :
                    REF-@(ticket.Id.ToString("D4"))
                </p>

                <p class="ticket-status">
                    @if (ticket.IsClosed)
                    {
                        <span>Fermé</span>
                    }
                    else
                    {
                        <span>Ouvert</span>
                    }
                </p>

                <div class="ticket-actions">
                    @if (ticket.IsClosed)
                    {
                        <button
                            type="button"
                            @onclick="() => ReopenTicket(ticket)">

                            Rouvrir
                        </button>
                    }
                    else
                    {
                        <button
                            type="button"
                            @onclick="() => CloseTicket(ticket)">

                            Fermer
                        </button>
                    }

                    <button
                        type="button"
                        class="delete-button"
                        @onclick="() => DeleteTicket(ticket)">

                        Supprimer
                    </button>
                </div>
            </li>
        }
    </ul>
}

@code {
    private string notificationMessage = "";
    private string searchText = "";
    private string newTicketTitle = "";

    private int nextTicketId = 3;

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

    private void AddTicket()
    {
        var title = newTicketTitle.Trim();

        if (string.IsNullOrWhiteSpace(title))
        {
            notificationMessage =
                "Veuillez saisir un titre.";

            return;
        }

        var ticket = new Ticket
        {
            Id = nextTicketId,
            Title = title,
            IsClosed = false
        };

        tickets.Add(ticket);

        nextTicketId++;

        newTicketTitle = "";
        searchText = "";

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été ajouté.";
    }

    private void CloseTicket(Ticket ticket)
    {
        ticket.IsClosed = true;

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été fermé.";
    }

    private void ReopenTicket(Ticket ticket)
    {
        ticket.IsClosed = false;

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été rouvert.";
    }

    private void DeleteTicket(Ticket ticket)
    {
        var deletedTitle = ticket.Title;

        tickets.Remove(ticket);

        notificationMessage =
            $"Le ticket « {deletedTitle} » a été supprimé.";
    }

    private List<Ticket> GetVisibleTickets()
    {
        if (string.IsNullOrWhiteSpace(searchText))
        {
            return new List<Ticket>(tickets);
        }

        var visibleTickets = new List<Ticket>();
        var textToFind = searchText.Trim();

        foreach (var ticket in tickets)
        {
            if (ticket.Title.Contains(
                textToFind,
                StringComparison.OrdinalIgnoreCase))
            {
                visibleTickets.Add(ticket);
            }
        }

        return visibleTickets;
    }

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

Le fichier complet peut maintenant contenir :

```css
.ticket-tools {
    display: grid;
    gap: 1rem;
    max-width: 42rem;
    margin-bottom: 1.5rem;
    padding: 1rem;
    border: 1px solid #d7d7d7;
    border-radius: 0.5rem;
    background: #fafafa;
}

.ticket-tools h2 {
    margin: 0;
    font-size: 1.2rem;
}

.form-field {
    display: grid;
    gap: 0.35rem;
}

.form-field label {
    font-weight: 600;
}

.form-field input {
    width: 100%;
    padding: 0.6rem;
    border: 1px solid #777;
    border-radius: 0.35rem;
    font: inherit;
}

.form-field input:focus {
    outline: 0.18rem solid #8cb9f2;
    outline-offset: 0.1rem;
}

.field-help,
.search-summary {
    margin: 0;
    color: #555;
    font-size: 0.9rem;
}

.add-button {
    width: fit-content;
    padding: 0.55rem 0.9rem;
    border: 1px solid #245fa8;
    border-radius: 0.35rem;
    background: #245fa8;
    color: white;
    cursor: pointer;
}

.add-button:hover:not(:disabled) {
    background: #194a86;
}

.add-button:disabled {
    cursor: not-allowed;
    opacity: 0.55;
}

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

.notification {
    padding: 0.75rem 1rem;
    border: 1px solid #9bc4a5;
    border-radius: 0.4rem;
    background: #eef8f0;
}

.ticket-status {
    font-weight: 600;
}

.ticket-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: 1rem;
}

.ticket-actions button {
    padding: 0.45rem 0.8rem;
    border: 1px solid #777;
    border-radius: 0.35rem;
    background: white;
    cursor: pointer;
}

.ticket-actions button:hover {
    background: #f1f1f1;
}

.ticket-actions .delete-button {
    border-color: #a62c2c;
}

.ticket-actions .delete-button:hover {
    background: #fff0f0;
}
```

---

# 33. Le trajet complet d’une recherche

L’utilisateur saisit la lettre :

```text
i
```

Le navigateur déclenche `oninput`.

Grâce à :

```razor
@bind="searchText"
@bind:event="oninput"
```

Blazor place la valeur dans :

```csharp
searchText
```

Le composant est rendu de nouveau.

Cette instruction est réévaluée :

```razor
var visibleTickets = GetVisibleTickets();
```

La méthode parcourt les tickets et conserve ceux dont le titre contient `i`.

La boucle Razor utilise la nouvelle liste :

```razor
@foreach (var ticket in visibleTickets)
```

Blazor compare l’ancienne interface et la nouvelle.

Les tickets qui ne correspondent plus disparaissent de l’affichage.

```text
Touche saisie
    ↓
oninput
    ↓
@bind
    ↓
searchText
    ↓
GetVisibleTickets()
    ↓
visibleTickets
    ↓
nouveau rendu
    ↓
liste actualisée
```

---

# 34. Le trajet complet d’une création

L’utilisateur saisit :

```text
Connexion au VPN impossible
```

À chaque modification, `newTicketTitle` est mise à jour.

Le compteur affiche la longueur actuelle.

Le bouton devient actif parce que le texte n’est plus vide.

L’utilisateur clique sur `Ajouter le ticket`.

Blazor appelle :

```csharp
AddTicket()
```

La méthode nettoie le titre, crée un objet `Ticket`, l’ajoute à la liste, augmente l’identifiant suivant, vide les deux champs et prépare une notification.

Le nouveau rendu affiche :

* un ticket supplémentaire ;
* un nouveau total ;
* les champs vidés ;
* le bouton de nouveau désactivé ;
* le message de confirmation.

```text
Saisie
  ↓
newTicketTitle

Clic
  ↓
AddTicket()

Nouvel objet
  ↓
tickets.Add()

État modifié
  ↓
nouveau rendu

Interface actualisée
```

---

# 35. Ce qu’il faut retenir

Le binding relie une donnée C# à un élément de l’interface.

Une liaison dans un seul sens peut afficher une valeur C# :

```razor
value="@newTicketTitle"
```

La directive :

```razor
@bind="newTicketTitle"
```

crée une liaison bidirectionnelle.

```text
C# → interface
interface → C#
```

Par défaut, `@bind` utilise l’événement `onchange`.

```razor
<input @bind="newTicketTitle" />
```

Pour mettre la variable à jour pendant la saisie, nous utilisons :

```razor
<input
    @bind="newTicketTitle"
    @bind:event="oninput" />
```

Une variable liée peut contrôler plusieurs éléments de l’interface :

* la valeur d’un champ ;
* un compteur ;
* un message ;
* l’état d’un bouton ;
* le filtrage d’une liste.

Le binding ne remplace pas les méthodes métier. Il transmet la valeur saisie, puis nos méthodes décident comment l’utiliser.

Notre création de ticket fonctionne encore uniquement en mémoire. Un rechargement complet recrée la liste initiale.

La phrase essentielle du chapitre est :

> **`@bind` synchronise une valeur C# avec un élément de l’interface. Quand l’utilisateur modifie le champ, la variable change ; quand le code modifie la variable, l’élément affiché change à son tour.**
