# Cours 7 — Événements, état et mise à jour de l’interface

Jusqu’à maintenant, notre application affiche des tickets, mais l’utilisateur ne peut pas agir sur eux.

La page lit une liste C#, décide quoi afficher grâce à Razor, puis produit une interface. Cependant, une fois la page visible, les tickets restent dans leur état initial.

Nous allons maintenant permettre à l’utilisateur de :

* fermer un ticket ouvert ;
* rouvrir un ticket fermé ;
* supprimer un ticket.

Ces actions vont nous permettre de comprendre le cycle fondamental d’une application Blazor interactive :

```text
L’utilisateur déclenche une action
              ↓
Blazor appelle une méthode C#
              ↓
La méthode modifie l’état du composant
              ↓
Blazor calcule la nouvelle interface
              ↓
Le navigateur affiche les changements
```

Ce mécanisme est au cœur de presque toutes les applications Blazor.

---

# 1. Qu’est-ce qu’un événement ?

Un **événement** est quelque chose qui se produit dans l’application.

Dans une interface web, il peut s’agir de :

```text
un clic sur un bouton ;
une touche pressée ;
un champ modifié ;
un formulaire envoyé ;
un élément survolé ;
une case cochée ;
un fichier sélectionné.
```

Le navigateur sait détecter ces actions.

Lorsqu’un utilisateur clique sur un bouton, le navigateur produit un événement appelé :

```text
click
```

En HTML et JavaScript, on parle d’un **événement du DOM**.

Le DOM, que nous avons déjà rencontré, est la représentation de la page construite par le navigateur.

Un bouton fait partie de cette représentation :

```html
<button>Fermer</button>
```

Quand l’utilisateur clique dessus, le navigateur signale :

> Un événement `click` vient de se produire sur ce bouton.

Blazor permet de relier cet événement à une méthode C#.

---

# 2. Un premier bouton interactif

Commençons par une action qui ne concerne pas encore un ticket précis.

Ajoute ce bouton sous le titre de `Tickets.razor` :

```razor
<button type="button" @onclick="ShowMessage">
    Tester le clic
</button>
```

Ajoute ensuite deux éléments dans le bloc `@code` :

```csharp
private string message = "";

private void ShowMessage()
{
    message = "Le bouton a été cliqué.";
}
```

Enfin, affiche la variable sous le bouton :

```razor
@if (!string.IsNullOrWhiteSpace(message))
{
    <p>@message</p>
}
```

Le début de la page ressemble maintenant à ceci :

```razor
<h1>@pageHeading</h1>

<button type="button" @onclick="ShowMessage">
    Tester le clic
</button>

@if (!string.IsNullOrWhiteSpace(message))
{
    <p>@message</p>
}
```

Lorsque la page apparaît, `message` contient une chaîne vide.

La condition :

```csharp
!string.IsNullOrWhiteSpace(message)
```

est donc fausse, et aucun paragraphe n’est affiché.

Lorsque l’utilisateur clique sur le bouton, Blazor appelle :

```csharp
ShowMessage()
```

La méthode modifie la variable :

```csharp
message = "Le bouton a été cliqué.";
```

Blazor produit alors une nouvelle version logique de l’interface. Cette fois, la condition est vraie, et le paragraphe apparaît.

```text
Le bouton a été cliqué.
```

---

# 3. Comprendre `@onclick`

Regardons précisément cette ligne :

```razor
<button type="button" @onclick="ShowMessage">
```

La partie :

```html
<button>
```

est du HTML.

Elle demande au navigateur d’afficher un bouton.

La partie :

```razor
@onclick="ShowMessage"
```

est un attribut directif Razor.

Elle indique à Blazor :

> Lorsque l’événement `click` se produit sur ce bouton, appelle la méthode C# `ShowMessage`.

Le nom HTML de l’événement est :

```text
onclick
```

Blazor ajoute le caractère `@` :

```text
@onclick
```

pour montrer qu’il ne s’agit pas d’un attribut HTML contenant du JavaScript, mais d’une liaison entre un événement du navigateur et du code .NET.

Il ne faut donc pas confondre :

```html
<button onclick="showMessage()">
```

qui appelle normalement une fonction JavaScript, et :

```razor
<button @onclick="ShowMessage">
```

qui demande à Blazor d’appeler une méthode C#.

---

# 4. Le navigateur n’appelle pas directement la méthode privée

Notre méthode est déclarée ainsi :

```csharp
private void ShowMessage()
```

Le mot `private` signifie que la méthode est accessible uniquement depuis sa propre classe.

Cela fonctionne parce que le markup Razor et le bloc `@code` deviennent les différentes parties de la même classe de composant.

On peut imaginer que le fichier est transformé en une classe proche de ceci :

```csharp
public class Tickets : ComponentBase
{
    private string message = "";

    private void ShowMessage()
    {
        message = "Le bouton a été cliqué.";
    }

    // Code généré pour produire l’interface.
}
```

Le bouton décrit par le markup appartient donc lui aussi au composant `Tickets`.

Le navigateur ne recherche pas publiquement une méthode appelée `ShowMessage`. Il signale simplement le clic à l’infrastructure Blazor.

Blazor sait ensuite quel composant et quel gestionnaire d’événement sont associés à ce bouton.

Un **gestionnaire d’événement** est la méthode exécutée en réponse à un événement.

Dans notre cas :

```text
Événement
= clic sur le bouton

Gestionnaire
= méthode ShowMessage
```

---

# 5. Le trajet du clic dans notre application actuelle

Nous avons créé `MiniHelpDesk` avec le mode :

```text
Interactive Server
```

Cela signifie que le code C# du composant s’exécute actuellement sur le serveur.

Le bouton est visible dans le navigateur, mais la méthode :

```csharp
ShowMessage()
```

s’exécute sur le serveur local démarré par `dotnet run`.

Le trajet est donc le suivant :

```text
1. L’utilisateur clique dans le navigateur

2. Le navigateur détecte l’événement click

3. Blazor transmet l’information au serveur

4. Le serveur retrouve l’instance du composant Tickets

5. Le serveur appelle ShowMessage()

6. La variable message est modifiée sur le serveur

7. Blazor calcule les changements de l’interface

8. Le serveur transmet ces changements au navigateur

9. Le navigateur affiche le paragraphe
```

Le navigateur et le serveur maintiennent pour cela une connexion interactive.

Cette communication est gérée par Blazor et ASP.NET Core. Nous étudierons plus tard le protocole et SignalR qui participent à ce fonctionnement.

Pour le moment, retiens surtout ceci :

> Le clic se produit dans le navigateur, mais notre méthode C# est exécutée sur le serveur parce que notre projet utilise Interactive Server.

En Interactive WebAssembly, la même méthode pourrait être exécutée directement dans le navigateur.

---

![Cycle d’un événement, modification de l’état et mise à jour de l’interface](ressources/evenement-etat-mise-a-jour-interface.png)

# 6. Qu’est-ce que l’état du composant ?

Avant le clic, la variable contient :

```csharp
message = "";
```

Après le clic :

```csharp
message = "Le bouton a été cliqué.";
```

Cette variable fait partie de l’**état** du composant.

L’état correspond à l’ensemble des informations actuelles utilisées par le composant.

Dans notre page, l’état comprend notamment :

```csharp
private string message;
private List<Ticket> tickets;
```

Les propriétés de chaque ticket font également partie des informations utilisées pour construire l’interface :

```csharp
ticket.Id
ticket.Title
ticket.IsClosed
```

Nous pouvons représenter l’état actuel ainsi :

```text
Composant Tickets
│
├── message
│   └── "Le bouton a été cliqué."
│
└── tickets
    ├── Ticket 1
    │   ├── Title = "Imprimante bloquée"
    │   └── IsClosed = false
    │
    └── Ticket 2
        ├── Title = "Mot de passe oublié"
        └── IsClosed = true
```

Le markup Razor est une description de ce que l’interface doit afficher pour cet état.

Quand l’état change, le résultat du markup peut lui aussi changer.

---

# 7. Pourquoi l’écran se met-il à jour ?

La méthode :

```csharp
private void ShowMessage()
{
    message = "Le bouton a été cliqué.";
}
```

ne contient aucune instruction comme :

```csharp
UpdateParagraph();
RefreshBrowser();
RewriteHtml();
```

Pourtant, l’écran change.

C’est Blazor qui gère cette mise à jour.

Après l’exécution d’un gestionnaire d’événement, Blazor relance normalement le rendu du composant.

Il évalue à nouveau le markup.

Avant le clic, cette condition était fausse :

```razor
@if (!string.IsNullOrWhiteSpace(message))
```

Après le clic, elle devient vraie.

Blazor compare alors l’ancienne représentation de l’interface avec la nouvelle.

```text
Ancienne interface :
aucun paragraphe

Nouvelle interface :
<p>Le bouton a été cliqué.</p>
```

Il détermine ensuite la différence et applique uniquement la modification nécessaire.

Ce processus est souvent appelé une mise à jour différentielle.

Le mot **différentiel** signifie ici que Blazor s’intéresse aux différences entre l’ancien et le nouveau rendu.

Il n’a pas besoin de recharger entièrement la page pour ajouter un paragraphe.

---

# 8. La page n’est pas entièrement rechargée

Quand tu cliques sur le bouton, observe l’onglet du navigateur.

La page ne disparaît pas avant de réapparaître. L’adresse ne change pas et le serveur ne renvoie pas un nouveau document HTML complet.

Blazor actualise seulement la partie nécessaire de l’interface.

```text
Rechargement complet traditionnel :

ancienne page supprimée
        ↓
nouvelle requête HTTP
        ↓
nouvelle page complète
        ↓
nouvel affichage


Mise à jour Blazor :

état modifié
        ↓
différence calculée
        ↓
élément concerné actualisé
```

Cette capacité donne aux applications Blazor un comportement proche d’une application interactive installée.

---

# 9. Fermer un ticket

Nous allons maintenant ajouter une action à chaque ticket ouvert.

Dans la boucle `foreach`, remplace la partie consacrée à l’état par ceci :

```razor
@if (ticket.IsClosed)
{
    <strong>Fermé</strong>
}
else
{
    <span>Ouvert</span>

    <button
        type="button"
        @onclick="() => CloseTicket(ticket)">
        Fermer
    </button>
}
```

Ajoute ensuite cette méthode dans `@code` :

```csharp
private void CloseTicket(Ticket ticket)
{
    ticket.IsClosed = true;
}
```

La méthode reçoit l’objet `Ticket` à fermer.

Elle modifie sa propriété :

```csharp
ticket.IsClosed = true;
```

Après le clic, le bouton disparaît et le texte :

```text
Fermé
```

apparaît à sa place.

---

# 10. Pourquoi ne peut-on pas simplement écrire `CloseTicket` ?

Pour notre premier bouton, nous avions écrit :

```razor
@onclick="ShowMessage"
```

La méthode ne demandait aucune information :

```csharp
private void ShowMessage()
```

Mais `CloseTicket` demande un paramètre :

```csharp
private void CloseTicket(Ticket ticket)
```

Blazor ne peut pas deviner seul quel objet de la liste doit être transmis.

Dans la boucle, plusieurs boutons existent :

```text
Bouton du ticket 1
Bouton du ticket 2
Bouton du ticket 3
```

Chacun doit transmettre le ticket auquel il appartient.

Nous écrivons donc :

```razor
@onclick="() => CloseTicket(ticket)"
```

Cette syntaxe crée une petite fonction qui appelle `CloseTicket` avec le bon ticket.

---

# 11. Comprendre l’expression lambda

Cette partie :

```csharp
() => CloseTicket(ticket)
```

est appelée une **expression lambda**.

Une expression lambda est une manière courte de définir une fonction sans lui donner de nom séparé.

Décomposons-la.

```csharp
()
```

représente les paramètres reçus par cette petite fonction.

Ici, elle n’en reçoit aucun directement.

Le symbole :

```csharp
=>
```

peut être lu :

> exécute ce qui suit

Enfin :

```csharp
CloseTicket(ticket)
```

est l’action exécutée.

Nous pouvons lire la lambda ainsi :

> Lorsque cette fonction est appelée, appelle `CloseTicket` en lui transmettant l’objet `ticket` actuel.

Le bouton possède donc son propre gestionnaire :

```razor
@onclick="() => CloseTicket(ticket)"
```

Lors de chaque passage de la boucle, `ticket` représente un objet différent.

Blazor associe ainsi le bon objet à chaque bouton.

---

# 12. Visualiser le résultat de la boucle

Imaginons que la liste contienne deux tickets ouverts.

Le code Razor est :

```razor
@foreach (var ticket in tickets)
{
    <button @onclick="() => CloseTicket(ticket)">
        Fermer
    </button>
}
```

Lors du premier passage, `ticket` représente le ticket 1.

Le gestionnaire peut être compris comme :

```csharp
() => CloseTicket(ticket1)
```

Lors du second passage :

```csharp
() => CloseTicket(ticket2)
```

Visuellement, les boutons peuvent avoir le même texte, mais ils ne transmettent pas le même objet.

```text
Imprimante bloquée
[Fermer] → CloseTicket(ticket 1)

Écran noir
[Fermer] → CloseTicket(ticket 2)
```

---

![Utilisation d’une lambda et de @key pour cibler le bon ticket](ressources/lambda-bouton-ticket-key.png)

# 13. Que se passe-t-il après la fermeture ?

Supposons que le premier ticket soit initialement :

```text
Title = "Imprimante bloquée"
IsClosed = false
```

Le markup produit :

```text
Imprimante bloquée
Ouvert
[Fermer]
```

L’utilisateur clique.

La méthode exécute :

```csharp
ticket.IsClosed = true;
```

L’objet devient :

```text
Title = "Imprimante bloquée"
IsClosed = true
```

Blazor relance le rendu.

La condition :

```razor
@if (ticket.IsClosed)
```

est maintenant vraie.

Le nouveau résultat est :

```text
Imprimante bloquée
Fermé
```

Le bouton n’est plus produit, car le bloc `else` n’est plus sélectionné.

Nous avons donc modifié l’interface en modifiant uniquement une propriété C#.

---

# 14. Ajouter une notification

Il est utile d’informer l’utilisateur que son action a réussi.

Remplace la variable de test `message` par une variable plus précise :

```csharp
private string notificationMessage = "";
```

Modifie `CloseTicket` :

```csharp
private void CloseTicket(Ticket ticket)
{
    ticket.IsClosed = true;

    notificationMessage =
        $"Le ticket « {ticket.Title} » a été fermé.";
}
```

Puis affiche cette notification sous le titre :

```razor
@if (!string.IsNullOrWhiteSpace(notificationMessage))
{
    <p class="notification" role="status">
        @notificationMessage
    </p>
}
```

Après le clic, l’utilisateur voit :

```text
Le ticket « Imprimante bloquée » a été fermé.
```

La propriété HTML :

```html
role="status"
```

est une information d’accessibilité.

Elle indique aux technologies d’assistance, comme certains lecteurs d’écran, que cette zone contient un message de statut susceptible de changer.

Nous ne ferons pas encore un cours complet sur l’accessibilité, mais il est utile de commencer à construire correctement nos interfaces.

---

# 15. Rouvrir un ticket

Pour le moment, un ticket fermé ne peut plus être modifié.

Ajoutons une méthode :

```csharp
private void ReopenTicket(Ticket ticket)
{
    ticket.IsClosed = false;

    notificationMessage =
        $"Le ticket « {ticket.Title} » a été rouvert.";
}
```

Puis modifions le markup :

```razor
@if (ticket.IsClosed)
{
    <strong>Fermé</strong>

    <button
        type="button"
        @onclick="() => ReopenTicket(ticket)">
        Rouvrir
    </button>
}
else
{
    <span>Ouvert</span>

    <button
        type="button"
        @onclick="() => CloseTicket(ticket)">
        Fermer
    </button>
}
```

Le bouton affiché dépend maintenant de l’état du ticket.

```text
Ticket ouvert
→ bouton Fermer

Ticket fermé
→ bouton Rouvrir
```

Quand l’utilisateur clique sur `Rouvrir`, la propriété devient :

```csharp
ticket.IsClosed = false;
```

Blazor relance le rendu et remplace automatiquement le bouton `Rouvrir` par `Fermer`.

---

# 16. Supprimer un ticket

Ajoutons maintenant un bouton de suppression après le bouton de statut :

```razor
<button
    type="button"
    class="delete-button"
    @onclick="() => DeleteTicket(ticket)">
    Supprimer
</button>
```

Puis ajoutons la méthode :

```csharp
private void DeleteTicket(Ticket ticket)
{
    var deletedTitle = ticket.Title;

    tickets.Remove(ticket);

    notificationMessage =
        $"Le ticket « {deletedTitle} » a été supprimé.";
}
```

La méthode commence par conserver le titre :

```csharp
var deletedTitle = ticket.Title;
```

Puis elle retire l’objet de la liste :

```csharp
tickets.Remove(ticket);
```

Enfin, elle prépare le message.

Lorsque Blazor relance le rendu, la boucle :

```razor
@foreach (var ticket in tickets)
```

ne rencontre plus l’objet supprimé.

L’élément correspondant n’est donc plus produit.

```text
Avant la suppression :

Ticket 1
Ticket 2

Après la suppression du ticket 1 :

Ticket 2
```

Le nombre affiché dans le titre est lui aussi recalculé :

```razor
var pageHeading = $"Tickets ({tickets.Count})";
```

Si nous passons de deux à un ticket, le titre devient automatiquement :

```text
Tickets (1)
```

---

# 17. Pourquoi conserver le titre avant la suppression ?

Nous aurions pu écrire :

```csharp
private void DeleteTicket(Ticket ticket)
{
    tickets.Remove(ticket);

    notificationMessage =
        $"Le ticket « {ticket.Title} » a été supprimé.";
}
```

Cela fonctionnerait encore dans notre exemple, car supprimer l’objet de la liste ne détruit pas immédiatement la variable locale `ticket`.

Mais conserver le titre avant la suppression rend l’intention plus claire :

```csharp
var deletedTitle = ticket.Title;
```

Nous préparons l’information dont nous aurons besoin, puis nous modifions la collection.

Ce style devient particulièrement utile lorsque la suppression réelle est effectuée dans une base de données ou par une API.

---

# 18. Le rôle de `type="button"`

Nos boutons contiennent :

```html
type="button"
```

Un bouton HTML peut avoir plusieurs rôles.

Dans un formulaire, un bouton sans type explicite peut être interprété comme un bouton de soumission.

Plus tard, notre page contiendra un formulaire de création de ticket.

En précisant :

```html
type="button"
```

nous disons :

> Ce bouton déclenche une action ordinaire. Il ne doit pas envoyer un formulaire.

Cette précision évite des comportements inattendus lorsque le composant évolue.

---

# 19. Identifier les éléments avec `@key`

Lorsqu’une boucle produit plusieurs éléments pouvant être ajoutés, déplacés ou supprimés, il peut être utile d’indiquer à Blazor l’identité de chaque élément.

Modifie l’ouverture du `<li>` :

```razor
<li
    @key="ticket.Id"
    class="@GetTicketCssClass(ticket)">
```

L’attribut directif :

```razor
@key="ticket.Id"
```

indique :

> Cet élément visuel représente le ticket portant cet identifiant.

Supposons que la liste contienne :

```text
Ticket 1
Ticket 2
Ticket 3
```

Si nous supprimons le ticket 2, Blazor peut utiliser les clés pour comprendre clairement que :

```text
Ticket 1 reste
Ticket 2 disparaît
Ticket 3 reste
```

Sans clé, Blazor peut parfois réutiliser les éléments selon leur position.

Pour une petite liste simple, le résultat semble souvent identique. Mais `@key` devient utile lorsque les éléments contiennent :

* des champs de saisie ;
* un état local ;
* un focus clavier ;
* des composants enfants ;
* des éléments régulièrement ajoutés ou supprimés.

La clé doit être stable et unique dans la liste. L’identifiant du ticket est donc un bon choix.

---

# 20. Le bouton est-il directement lié à l’objet HTML ?

Dans le navigateur, le bouton devient un véritable élément HTML.

Cependant, cette partie :

```razor
@onclick="() => DeleteTicket(ticket)"
```

n’est pas envoyée comme du texte C# dans le HTML.

Le navigateur ne reçoit pas :

```html
<button onclick="DeleteTicket(ticket)">
```

La méthode privée et l’objet C# ne sont pas exposés de cette manière.

Blazor enregistre plutôt une association interne entre :

* l’élément produit ;
* l’événement `click` ;
* le gestionnaire .NET correspondant.

Dans notre mode Interactive Server, lorsque le clic se produit, Blazor envoie au serveur une information permettant d’identifier le gestionnaire concerné.

Le serveur retrouve alors l’instance du composant et exécute la méthode.

---

# 21. Une instance du composant

Quand Blazor affiche `Tickets.razor`, il crée un objet représentant cette page.

On parle d’une **instance du composant**.

Cette instance contient sa propre liste et son propre message :

```text
Instance Tickets
├── tickets
└── notificationMessage
```

Un autre utilisateur qui ouvre l’application obtient normalement sa propre instance du composant.

Dans notre configuration Interactive Server :

```text
Utilisateur Alice
→ instance Tickets d’Alice sur le serveur

Utilisateur Bob
→ instance Tickets de Bob sur le serveur
```

Si Alice ferme un ticket dans sa liste locale, la liste de Bob n’est pas automatiquement modifiée.

Notre liste ne constitue pas encore une véritable donnée partagée. Elle appartient au composant.

C’est l’une des raisons pour lesquelles nous la déplacerons plus tard vers un service puis une base de données.

---

# 22. Que se passe-t-il lors d’un rafraîchissement complet ?

Ferme un ticket, puis actualise complètement la page avec le bouton de rafraîchissement du navigateur.

Le ticket reprend probablement sa valeur initiale.

Pourquoi ?

La liste est créée dans le composant :

```csharp
private List<Ticket> tickets =
[
    new Ticket
    {
        Id = 1,
        Title = "Imprimante bloquée",
        IsClosed = false
    },
    ...
];
```

Lors d’un rafraîchissement complet, l’ancien composant est abandonné et une nouvelle instance est créée.

Le code d’initialisation s’exécute de nouveau.

Le ticket 1 retrouve donc :

```csharp
IsClosed = false
```

Même chose pour un ticket supprimé : il réapparaît après le rafraîchissement, car la liste d’origine est recréée.

Nous venons de découvrir la limite de notre architecture actuelle :

> Les modifications existent seulement dans la mémoire de l’instance du composant.

Nous n’avons pas encore de persistance.

La **persistance** est le fait de conserver les données au-delà de la durée de vie immédiate du composant ou de l’application.

Une base de données fournira plus tard cette persistance.

---

# 23. Devons-nous appeler `StateHasChanged` ?

Blazor possède une méthode appelée :

```csharp
StateHasChanged()
```

Elle demande au composant de planifier un nouveau rendu.

Cependant, nous n’avons pas besoin de l’appeler ici.

Après un gestionnaire d’événement Blazor comme :

```csharp
CloseTicket()
```

ou :

```csharp
DeleteTicket()
```

Blazor relance normalement le rendu automatiquement.

Ces méthodes suffisent donc :

```csharp
private void CloseTicket(Ticket ticket)
{
    ticket.IsClosed = true;
}
```

Écrire ceci serait inutile dans notre situation :

```csharp
private void CloseTicket(Ticket ticket)
{
    ticket.IsClosed = true;
    StateHasChanged();
}
```

`StateHasChanged` devient surtout utile lorsque l’état est modifié par un mécanisme extérieur au cycle habituel des événements Blazor, par exemple :

* un minuteur ;
* un événement provenant d’un service ;
* une notification externe ;
* certains appels venant d’un autre thread.

Nous l’étudierons au moment où ce besoin apparaîtra.

La règle pour commencer est simple :

> Après un clic géré normalement par Blazor, ne rajoute pas automatiquement `StateHasChanged`.

---

# 24. Recevoir des informations sur le clic

Un gestionnaire peut recevoir un objet décrivant l’événement.

Par exemple :

```razor
<button type="button" @onclick="InspectClick">
    Inspecter le clic
</button>
```

Puis :

```csharp
private void InspectClick(MouseEventArgs eventArgs)
{
    notificationMessage =
        $"Position horizontale : {eventArgs.ClientX}";
}
```

Le type :

```csharp
MouseEventArgs
```

contient des informations liées à l’événement de souris.

Il peut notamment indiquer :

* les coordonnées du pointeur ;
* le bouton utilisé ;
* l’état de certaines touches du clavier.

Le nom `Args` est une abréviation d’`arguments`.

`MouseEventArgs` signifie donc approximativement :

> arguments ou informations de l’événement de souris.

Pour les actions ordinaires de notre HelpDesk, nous n’avons pas besoin de connaître la position du clic. Nous n’utiliserons donc pas ce code dans la version finale.

Mais il montre qu’un gestionnaire peut prendre plusieurs formes :

```csharp
private void HandleClick()
```

ou :

```csharp
private void HandleClick(MouseEventArgs eventArgs)
```

---

# 25. Les événements asynchrones

Certaines actions prennent du temps.

Par exemple :

* enregistrer un ticket dans une base de données ;
* appeler une API ;
* télécharger un fichier ;
* envoyer un message ;
* charger une liste.

Dans ce cas, le gestionnaire peut être asynchrone :

```csharp
private async Task SaveTicketAsync()
{
    await ticketService.SaveAsync();
}
```

Et le bouton reste écrit naturellement :

```razor
<button @onclick="SaveTicketAsync">
    Enregistrer
</button>
```

Le type de retour n’est plus :

```csharp
void
```

mais :

```csharp
Task
```

`Task` représente une opération susceptible de se terminer plus tard.

Le mot :

```csharp
await
```

demande d’attendre le résultat sans bloquer inutilement le fonctionnement de l’application.

Nous approfondirons `async`, `Task` et `await` lorsque nous connecterons notre interface à un service.

Pour le moment, nos actions modifient simplement des objets en mémoire. Elles peuvent donc rester synchrones et retourner `void`.

---

# 26. Éviter `async void`

Lorsqu’un gestionnaire devient asynchrone, il doit normalement retourner :

```csharp
Task
```

et non :

```csharp
void
```

La bonne forme est :

```csharp
private async Task SaveTicketAsync()
{
    await SaveAsync();
}
```

La forme suivante est généralement à éviter :

```csharp
private async void SaveTicketAsync()
{
    await SaveAsync();
}
```

Avec `async void`, Blazor et .NET ont plus de difficultés à suivre la fin de l’opération et à gérer correctement certaines erreurs.

Nous retiendrons donc :

```text
Gestionnaire synchrone
→ void

Gestionnaire asynchrone
→ Task
```

---

![Cycle d’un gestionnaire d’événement asynchrone retournant Task](ressources/evenement-asynchrone-task.png)

# 27. Ajouter les styles des actions

Ouvre :

```text
Components/Pages/Tickets.razor.css
```

Ajoute :

```css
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

Le CSS ne déclenche pas les événements. Il modifie uniquement l’apparence des boutons et du message.

Le comportement reste défini par :

```razor
@onclick
```

et par les méthodes C#.

---

# 28. Le code final de `Tickets.razor`

À la fin du chapitre, le fichier peut contenir :

```razor
@page "/tickets"

@{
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

# 29. Le code final de `Tickets.razor.css`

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

# 30. Le cycle complet d’une suppression

Suivons une dernière fois l’action de bout en bout.

L’utilisateur clique sur :

```text
Supprimer
```

Le navigateur détecte l’événement `click`.

Grâce à :

```razor
@onclick="() => DeleteTicket(ticket)"
```

Blazor sait quelle action .NET doit être exécutée et quel ticket transmettre.

Dans notre mode Interactive Server, l’information est envoyée au serveur.

Le serveur appelle :

```csharp
DeleteTicket(ticket)
```

La méthode exécute :

```csharp
tickets.Remove(ticket);
```

La liste fait partie de l’état du composant. Elle ne contient donc plus l’objet supprimé.

Blazor relance le rendu de `Tickets.razor`.

La boucle `foreach` parcourt la nouvelle liste.

Le ticket supprimé n’est plus produit.

Le titre utilise le nouveau nombre :

```csharp
tickets.Count
```

Le message de notification est affiché.

Blazor compare l’ancienne et la nouvelle interface.

Il transmet au navigateur les modifications nécessaires.

Le navigateur retire la carte du ticket et actualise le titre et le message.

```text
Clic
 ↓
Événement navigateur
 ↓
Gestionnaire C#
 ↓
État modifié
 ↓
Nouveau rendu
 ↓
Différence calculée
 ↓
Interface actualisée
```

---

# 31. Ce qu’il faut retenir

Un événement est une action détectée dans l’interface, comme un clic.

`@onclick` relie l’événement `click` d’un élément à un gestionnaire C#.

```razor
<button @onclick="ShowMessage">
```

Une méthode sans paramètre peut être utilisée directement.

```csharp
private void ShowMessage()
```

Lorsqu’une méthode doit recevoir un objet précis, nous pouvons utiliser une expression lambda.

```razor
@onclick="() => CloseTicket(ticket)"
```

L’état du composant correspond aux valeurs qu’il conserve actuellement.

```csharp
notificationMessage
tickets
ticket.IsClosed
```

Modifier l’état peut modifier le résultat du markup.

Après un événement Blazor, le composant est normalement rendu de nouveau automatiquement.

Il n’est généralement pas nécessaire d’appeler manuellement :

```csharp
StateHasChanged();
```

Blazor compare l’ancienne et la nouvelle représentation de l’interface afin d’appliquer uniquement les changements nécessaires.

`@key` aide Blazor à conserver l’identité des éléments d’une liste.

```razor
@key="ticket.Id"
```

Dans notre mode Interactive Server, le clic est détecté dans le navigateur, mais la méthode C# s’exécute sur le serveur.

Les données sont encore conservées uniquement dans la mémoire du composant. Elles sont donc réinitialisées lors d’un rechargement complet.

La phrase essentielle du chapitre est :

> **Dans Blazor, un événement relie une action de l’utilisateur à une méthode C#. Cette méthode modifie l’état du composant, puis Blazor recalcule l’interface et applique uniquement les changements nécessaires dans le navigateur.**
