# Cours 9 — Créer des composants réutilisables

Notre application fonctionne, mais la page `Tickets.razor` devient progressivement volumineuse.

Elle s’occupe maintenant de plusieurs choses à la fois :

```text
Afficher le titre de la page
Afficher les notifications
Gérer la recherche
Créer de nouveaux tickets
Parcourir la liste
Afficher chaque ticket
Afficher les boutons d’action
Fermer, rouvrir et supprimer les tickets
```

Pour deux tickets, cela reste supportable. Mais imaginons que l’affichage d’un ticket devienne plus riche.

Nous pourrions bientôt vouloir montrer :

```text
Le titre
La référence
Le statut
La priorité
La date de création
Le nom du demandeur
Une description
Des boutons d’action
Une pièce jointe
```

La page `Tickets.razor` finirait par contenir plusieurs centaines de lignes.

Nous allons donc appliquer l’une des idées fondamentales de Blazor :

> Une interface est construite en assemblant plusieurs composants spécialisés.

Un composant Blazor est une portion autonome de l’interface. Il peut être imbriqué dans d’autres composants, réutilisé plusieurs fois et recevoir des informations de son composant parent.

---

# 1. Le problème dans notre code actuel

Notre boucle contient actuellement tout l’affichage d’un ticket :

```razor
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
                ...
            </div>
        </li>
    }
</ul>
```

Cette boucle fait deux choses différentes.

Elle parcourt la collection :

```razor
@foreach (var ticket in visibleTickets)
```

mais elle décrit également en détail la présentation d’un ticket :

```razor
<h2>@ticket.Title</h2>
```

et ses actions :

```razor
<button>Fermer</button>
<button>Rouvrir</button>
<button>Supprimer</button>
```

Nous allons séparer ces responsabilités.

La page conservera la responsabilité de la liste :

```text
Quels tickets existent ?
Quels tickets correspondent à la recherche ?
Que faire lorsqu’un ticket doit être fermé ou supprimé ?
```

Le nouveau composant aura la responsabilité d’une seule carte :

```text
Comment présenter un ticket ?
Quels boutons afficher selon son état ?
Comment signaler une action demandée par l’utilisateur ?
```

---

# 2. Parent et enfant

Lorsqu’un composant en utilise un autre, nous parlons généralement de composant **parent** et de composant **enfant**.

Dans notre application :

```text
Tickets.razor
    └── TicketCard.razor
```

`Tickets.razor` sera le parent.

`TicketCard.razor` sera l’enfant.

Le parent possède la liste :

```csharp
private List<Ticket> tickets;
```

Il crée une carte pour chaque élément :

```text
Tickets.razor
├── TicketCard pour le ticket 1
├── TicketCard pour le ticket 2
└── TicketCard pour le ticket 3
```

Chaque carte doit recevoir le ticket qu’elle doit afficher.

Nous allons donc mettre en place une première direction de communication :

```text
Composant parent
      ↓ transmet des données
Composant enfant
```

Dans Blazor, cette communication est assurée par les **paramètres de composant**.

---

# 3. Créer le dossier des composants de tickets

Dans le dossier :

```text
Components
```

crée un nouveau dossier appelé :

```text
Tickets
```

Attention : ce dossier ne doit pas être placé dans `Components/Pages`.

La structure devient :

```text
MiniHelpDesk
└── Components
    ├── Layout
    ├── Pages
    │   └── Tickets.razor
    │
    ├── Tickets
    │   └── TicketCard.razor
    │
    ├── App.razor
    ├── Routes.razor
    └── _Imports.razor
```

Le dossier `Pages` contient principalement les composants possédant une route.

Le dossier `Tickets` contiendra des composants spécialisés dans l’affichage et la manipulation visuelle des tickets.

Notre nouveau composant n’aura pas sa propre adresse.

Il ne contiendra donc pas :

```razor
@page
```

Il sera utilisé à l’intérieur de la page `/tickets`.

---

# 4. Créer `TicketCard.razor`

Dans :

```text
Components/Tickets
```

crée le fichier :

```text
TicketCard.razor
```

Place temporairement ce contenu dans le fichier :

```razor
<article class="ticket">
    <h2>Ticket temporaire</h2>

    <p>
        Ce contenu provient de TicketCard.
    </p>
</article>
```

Nous avons créé un composant Razor ordinaire.

Il ne possède pas de directive :

```razor
@page
```

Nous ne pouvons donc pas ouvrir une adresse comme :

```text
/ticket-card
```

En revanche, nous pouvons l’utiliser dans un autre composant comme une nouvelle balise.

---

# 5. Rendre le composant visible depuis la page

Comme `TicketCard` se trouve dans le dossier :

```text
Components/Tickets
```

son namespace logique est normalement :

```text
MiniHelpDesk.Components.Tickets
```

Ouvre :

```text
Components/_Imports.razor
```

et ajoute :

```razor
@using MiniHelpDesk.Components.Tickets
```

Cette directive rend les composants de ce namespace accessibles dans les fichiers concernés.

Nous pourrons donc écrire :

```razor
<TicketCard />
```

plutôt que d’avoir à employer un nom plus long.

---

# 6. Utiliser notre premier composant enfant

Dans `Tickets.razor`, remplace temporairement toute la liste par :

```razor
@if (visibleTickets.Count > 0)
{
    <TicketCard />
}
```

Enregistre puis ouvre la page `/tickets`.

Tu dois voir :

```text
Ticket temporaire

Ce contenu provient de TicketCard.
```

La balise :

```razor
<TicketCard />
```

ne correspond pas à une balise HTML standard.

Le navigateur ne connaît pas naturellement une balise appelée `TicketCard`.

Razor reconnaît qu’il s’agit d’un composant .NET et crée une instance de la classe correspondant au fichier `TicketCard.razor`.

Le composant produit ensuite son propre HTML :

```html
<article class="ticket">
    <h2>Ticket temporaire</h2>
    <p>Ce contenu provient de TicketCard.</p>
</article>
```

Le navigateur reçoit le résultat HTML, et non la balise Blazor originale.

---

# 7. Balise HTML et composant Blazor

Comparons :

```razor
<article>
```

et :

```razor
<TicketCard />
```

La première commence par une lettre minuscule.

Elle est interprétée comme un élément HTML.

La seconde commence par une majuscule.

Elle est interprétée comme un composant Razor.

```text
<article>
→ élément HTML

<TicketCard>
→ composant Blazor
```

C’est aussi pour cette raison que les noms de composants Razor doivent commencer par une majuscule.

Un fichier appelé :

```text
ticketCard.razor
```

serait un mauvais choix.

Nous utilisons :

```text
TicketCard.razor
```

---

![Composant parent, composants enfants, paramètres et @key](ressources/parent-enfants-parametres-key.png)

# 8. Le composant doit recevoir un ticket

Pour le moment, `TicketCard` affiche un texte fixe :

```razor
<h2>Ticket temporaire</h2>
```

Nous voulons plutôt lui transmettre un véritable objet `Ticket`.

Dans `TicketCard.razor`, remplace le contenu par :

```razor
<article class="ticket">
    <h2>@Ticket.Title</h2>

    <p>
        Référence :
        REF-@(Ticket.Id.ToString("D4"))
    </p>
</article>

@code {
    [Parameter]
    public Ticket? Ticket { get; set; }
}
```

Nous avons ajouté une propriété :

```csharp
public Ticket? Ticket { get; set; }
```

et l’attribut :

```csharp
[Parameter]
```

Cet attribut indique à Blazor :

> Cette propriété peut recevoir une valeur fournie par le composant parent.

Les paramètres de composants sont transmis par le parent à l’aide d’attributs placés sur la balise du composant. Ils doivent normalement être déclarés sous la forme de propriétés automatiques, sans logique personnalisée dans leurs accesseurs `get` ou `set`.

---

# 9. Qu’est-ce qu’un attribut C# ?

La syntaxe :

```csharp
[Parameter]
```

est un **attribut C#**.

Un attribut ajoute une information particulière à un élément du code.

Il ne s’agit pas de la même chose qu’un attribut HTML comme :

```html
class="ticket"
```

Comparons :

```csharp
[Parameter]
public Ticket? Ticket { get; set; }
```

et :

```html
<article class="ticket">
```

Dans le premier cas, `[Parameter]` informe Blazor du rôle de la propriété C#.

Dans le second, `class` fournit une information au navigateur et au CSS.

Le mot « attribut » est employé dans les deux contextes, mais il ne désigne pas exactement le même mécanisme.

---

# 10. Transmettre le ticket depuis le parent

Retourne dans `Tickets.razor`.

Remplace :

```razor
<TicketCard />
```

par :

```razor
<TicketCard Ticket="visibleTickets[0]" />
```

Le nom :

```razor
Ticket=
```

correspond à la propriété du composant enfant :

```csharp
public Ticket? Ticket { get; set; }
```

La valeur :

```csharp
visibleTickets[0]
```

représente le premier objet de la liste visible.

Le trajet est donc :

```text
Tickets.razor
    │
    │ Ticket="visibleTickets[0]"
    ↓
TicketCard.razor
    │
    │ propriété Ticket
    ↓
@Ticket.Title
```

Le parent fournit l’objet.

L’enfant l’utilise pour construire son interface.

---

# 11. Pourquoi avons-nous utilisé `Ticket?` ?

Nous avons écrit :

```csharp
public Ticket? Ticket { get; set; }
```

Le point d’interrogation signifie que la propriété peut être nulle.

Mais notre markup utilise directement :

```razor
@Ticket.Title
```

Le compilateur peut donc nous avertir :

> `Ticket` pourrait être nul.

Nous pourrions protéger le markup :

```razor
@if (Ticket is not null)
{
    <h2>@Ticket.Title</h2>
}
```

Cela fonctionne, mais une carte de ticket sans ticket n’a pas vraiment de sens.

Nous voulons déclarer que le parent doit obligatoirement fournir ce paramètre.

---

# 12. Déclarer un paramètre obligatoire

Modifie la propriété :

```csharp
[Parameter, EditorRequired]
public Ticket Ticket { get; set; } = default!;
```

Nous avons maintenant deux attributs :

```csharp
[Parameter, EditorRequired]
```

`Parameter` indique que la propriété reçoit une valeur du parent.

`EditorRequired` indique aux outils de développement que le paramètre doit normalement être fourni.

Si nous écrivons :

```razor
<TicketCard />
```

sans donner de ticket, l’éditeur ou la compilation peut produire un avertissement.

La documentation recommande `[EditorRequired]` pour signaler un paramètre obligatoire. Cette vérification intervient principalement pendant le développement et la compilation : elle ne constitue pas une garantie d’exécution et ne remplace pas toutes les vérifications nécessaires.

---

# 13. Comprendre `default!`

Cette partie peut sembler étrange :

```csharp
= default!;
```

Décomposons-la.

Pour un type référence comme `Ticket`, la valeur par défaut est :

```csharp
null
```

Le mot :

```csharp
default
```

représente cette valeur par défaut.

Mais nous affirmons que Blazor fournira le véritable ticket avant que le composant ne l’utilise.

Le caractère :

```csharp
!
```

est appelé l’opérateur de suppression d’avertissement de nullabilité.

Il indique au compilateur :

> Je sais que cette propriété reçoit initialement une valeur nulle, mais je m’attends à ce qu’elle soit correctement renseignée avant son utilisation.

La ligne complète :

```csharp
[Parameter, EditorRequired]
public Ticket Ticket { get; set; } = default!;
```

ne crée pas un ticket.

Elle indique seulement au compilateur de ne pas produire un avertissement à cet endroit.

Le véritable objet doit toujours venir du parent.

---

# 14. Pourquoi ne pas utiliser le mot-clé `required` ?

C# possède aussi un mot-clé :

```csharp
required
```

Nous pourrions être tentés d’écrire :

```csharp
[Parameter]
public required Ticket Ticket { get; set; }
```

Ce n’est pas la forme recommandée pour les paramètres Blazor.

Les composants sont souvent créés par le framework, puis leurs paramètres sont affectés par un mécanisme interne. La documentation recommande donc `[EditorRequired]` et déconseille l’utilisation de `required` ou de `init` pour les paramètres de composants.

Nous conservons :

```csharp
[Parameter, EditorRequired]
public Ticket Ticket { get; set; } = default!;
```

---

# 15. Afficher toutes les cartes

Retourne dans `Tickets.razor`.

Remplace la carte unique par une boucle :

```razor
<ul class="ticket-list">
    @foreach (var ticket in visibleTickets)
    {
        <li @key="ticket.Id">
            <TicketCard Ticket="ticket" />
        </li>
    }
</ul>
```

À chaque passage, la page crée une nouvelle instance de `TicketCard`.

Premier passage :

```text
ticket = Imprimante bloquée
```

Blazor produit conceptuellement :

```razor
<TicketCard Ticket="ticket1" />
```

Deuxième passage :

```text
ticket = Mot de passe oublié
```

Blazor produit :

```razor
<TicketCard Ticket="ticket2" />
```

Chaque instance reçoit donc son propre objet.

```text
Tickets.razor
│
├── TicketCard
│   └── Ticket = ticket 1
│
└── TicketCard
    └── Ticket = ticket 2
```

---

# 16. Le parent transmet une référence vers l’objet

`Ticket` est une classe.

Lorsqu’un objet de classe est transmis au composant enfant, le parent et l’enfant accèdent au même objet en mémoire.

```text
Parent
  │
  └──────┐
         ↓
    Objet Ticket 1
         ↑
  ┌──────┘
Enfant
```

L’enfant peut donc lire :

```csharp
Ticket.Title
Ticket.Id
Ticket.IsClosed
```

Techniquement, il pourrait également modifier :

```csharp
Ticket.IsClosed = true;
```

Mais nous allons volontairement éviter cette approche.

Nous voulons que le parent reste responsable de l’état de la liste.

---

# 17. Qui doit modifier les tickets ?

Nous pourrions placer cette méthode directement dans l’enfant :

```csharp
private void CloseTicket()
{
    Ticket.IsClosed = true;
}
```

Le composant enfant modifierait alors lui-même l’objet reçu.

Pour une très petite application, cela pourrait sembler pratique.

Mais la répartition des responsabilités deviendrait confuse.

Le parent possède :

```csharp
private List<Ticket> tickets;
```

Il gère aussi :

* le nombre de tickets ;
* les notifications ;
* le filtrage ;
* la suppression ;
* la création ;
* les futurs appels à un service ou à une base de données.

Il est donc préférable que le parent reste responsable des modifications.

Le composant enfant doit plutôt dire :

> L’utilisateur demande la fermeture de ce ticket.

Le parent décidera ensuite comment répondre.

```text
Enfant
→ signale une intention

Parent
→ applique la modification
```

Nous allons donc construire la communication inverse.

---

![Communication entre composants par paramètres et EventCallback](ressources/communication-parametres-eventcallback.png)

# 18. Les deux directions de communication

Nous avons déjà mis en place :

```text
Parent
   ↓ paramètre
Enfant
```

Le parent transmet le ticket à la carte.

Nous devons maintenant mettre en place :

```text
Enfant
   ↓ événement
Parent
```

L’enfant doit pouvoir signaler :

```text
Demande de fermeture
Demande de réouverture
Demande de suppression
```

Dans Blazor, ce mécanisme utilise :

```text
EventCallback
```

---

# 19. Qu’est-ce qu’un callback ?

Le mot **callback** peut être traduit par :

> fonction de rappel

L’idée générale est la suivante.

Le parent donne à l’enfant un moyen de le rappeler plus tard.

```text
Parent :
« Voici la méthode à utiliser
si l’utilisateur demande une fermeture. »

Enfant :
« D’accord. Je l’appellerai
quand mon bouton sera sélectionné. »
```

Le parent transmet donc une action.

L’enfant ne sait pas nécessairement ce que cette action fera.

Il sait seulement quand elle doit être déclenchée.

---

# 20. Ajouter le callback de fermeture

Dans le bloc `@code` de `TicketCard.razor`, ajoute :

```csharp
[Parameter]
public EventCallback<Ticket> OnClose { get; set; }
```

Cette propriété est également un paramètre.

Mais au lieu de recevoir une donnée comme un titre ou un ticket, elle reçoit un mécanisme permettant de rappeler le parent.

La partie :

```csharp
EventCallback<Ticket>
```

signifie :

> Ce callback transmettra un objet de type `Ticket`.

Microsoft recommande d’utiliser la forme fortement typée `EventCallback<TValue>` lorsqu’une valeur est transmise. Elle permet notamment de détecter plus facilement les incompatibilités de types.

---

# 21. Ajouter le bouton dans l’enfant

Dans `TicketCard.razor`, ajoute :

```razor
@if (!Ticket.IsClosed)
{
    <button
        type="button"
        @onclick="RequestCloseAsync">

        Fermer
    </button>
}
```

Puis ajoute la méthode :

```csharp
private Task RequestCloseAsync()
{
    return OnClose.InvokeAsync(Ticket);
}
```

Quand l’utilisateur clique, Blazor appelle :

```csharp
RequestCloseAsync()
```

Cette méthode ne ferme pas directement le ticket.

Elle exécute :

```csharp
OnClose.InvokeAsync(Ticket)
```

On peut lire cette instruction ainsi :

> Déclenche le callback `OnClose` et transmets-lui le ticket de cette carte.

La méthode `InvokeAsync` sert à invoquer un `EventCallback`. Le callback peut appeler une méthode synchrone ou asynchrone du parent.

---

# 22. Pourquoi la méthode retourne-t-elle `Task` ?

Nous écrivons :

```csharp
private Task RequestCloseAsync()
```

car :

```csharp
OnClose.InvokeAsync(Ticket)
```

renvoie un objet `Task`.

Le callback du parent pourrait un jour effectuer une opération asynchrone, par exemple :

```text
Appeler une API
Enregistrer dans une base de données
Attendre une réponse du serveur
```

En retournant directement le `Task`, nous permettons à Blazor de suivre correctement la fin de l’opération et les éventuelles erreurs.

Nous aurions aussi pu écrire :

```csharp
private async Task RequestCloseAsync()
{
    await OnClose.InvokeAsync(Ticket);
}
```

Les deux versions conviennent ici.

La forme courte :

```csharp
private Task RequestCloseAsync()
{
    return OnClose.InvokeAsync(Ticket);
}
```

évite un `async` et un `await` inutiles lorsque nous nous contentons de retourner l’opération.

---

# 23. Relier le callback au parent

Retourne dans `Tickets.razor`.

Notre méthode de fermeture existe déjà :

```csharp
private void CloseTicket(Ticket ticket)
{
    ticket.IsClosed = true;

    notificationMessage =
        $"Le ticket « {ticket.Title} » a été fermé.";
}
```

Nous devons maintenant transmettre cette méthode au composant enfant.

Modifie la balise :

```razor
<TicketCard
    Ticket="ticket"
    OnClose="CloseTicket" />
```

Le paramètre :

```razor
Ticket="ticket"
```

transmet la donnée.

Le paramètre :

```razor
OnClose="CloseTicket"
```

transmet le gestionnaire.

Le composant enfant peut maintenant déclencher le callback, qui appellera la méthode du parent.

---

# 24. Le trajet complet d’une fermeture

Suivons le clic depuis le début.

La page crée la carte :

```razor
<TicketCard
    Ticket="ticket"
    OnClose="CloseTicket" />
```

L’enfant reçoit :

```text
Ticket
→ objet à afficher

OnClose
→ méthode CloseTicket du parent
```

L’utilisateur clique sur le bouton de l’enfant :

```razor
<button @onclick="RequestCloseAsync">
```

L’enfant exécute :

```csharp
OnClose.InvokeAsync(Ticket);
```

Blazor appelle alors dans le parent :

```csharp
CloseTicket(ticket);
```

Le parent modifie :

```csharp
ticket.IsClosed = true;
```

et prépare la notification.

Le parent est rendu de nouveau.

Il transmet le ticket modifié à l’enfant.

L’enfant reçoit maintenant :

```csharp
Ticket.IsClosed == true
```

Il n’affiche plus le bouton `Fermer`.

```text
Clic dans TicketCard
        ↓
RequestCloseAsync
        ↓
OnClose.InvokeAsync(Ticket)
        ↓
CloseTicket dans Tickets.razor
        ↓
Ticket.IsClosed = true
        ↓
Nouveau rendu du parent
        ↓
Nouvelle valeur transmise à TicketCard
        ↓
Interface actualisée
```

Lorsqu’un callback d’un enfant appelle une méthode du parent, Blazor relance normalement le rendu du parent automatiquement. Il n’est pas nécessaire d’appeler manuellement `StateHasChanged` dans la méthode du parent.

---

# 25. Ajouter les autres callbacks

Dans `TicketCard.razor`, ajoute :

```csharp
[Parameter]
public EventCallback<Ticket> OnReopen { get; set; }

[Parameter]
public EventCallback<Ticket> OnDelete { get; set; }
```

Le composant possède maintenant trois sorties :

```text
OnClose
OnReopen
OnDelete
```

Ajoute les méthodes :

```csharp
private Task RequestReopenAsync()
{
    return OnReopen.InvokeAsync(Ticket);
}

private Task RequestDeleteAsync()
{
    return OnDelete.InvokeAsync(Ticket);
}
```

Ces méthodes signalent l’action au parent sans modifier directement la collection.

---

# 26. Construire les boutons de la carte

Le markup de `TicketCard.razor` peut maintenant devenir :

```razor
<article class="@GetTicketCssClass()">
    <h2>@Ticket.Title</h2>

    <p class="ticket-reference">
        Référence :
        REF-@(Ticket.Id.ToString("D4"))
    </p>

    <p class="ticket-status">
        @if (Ticket.IsClosed)
        {
            <span>Fermé</span>
        }
        else
        {
            <span>Ouvert</span>
        }
    </p>

    <div class="ticket-actions">
        @if (Ticket.IsClosed)
        {
            <button
                type="button"
                @onclick="RequestReopenAsync">

                Rouvrir
            </button>
        }
        else
        {
            <button
                type="button"
                @onclick="RequestCloseAsync">

                Fermer
            </button>
        }

        <button
            type="button"
            class="delete-button"
            @onclick="RequestDeleteAsync">

            Supprimer
        </button>
    </div>
</article>
```

La méthode CSS devient :

```csharp
private string GetTicketCssClass()
{
    if (Ticket.IsClosed)
    {
        return "ticket ticket-closed";
    }

    return "ticket ticket-open";
}
```

La méthode n’a plus besoin de recevoir le ticket en paramètre.

Le composant possède déjà sa propriété :

```csharp
Ticket
```

---

# 27. Relier les trois événements dans le parent

Dans `Tickets.razor`, la boucle devient :

```razor
<ul class="ticket-list">
    @foreach (var ticket in visibleTickets)
    {
        <li>
            <TicketCard
                @key="ticket.Id"
                Ticket="ticket"
                OnClose="CloseTicket"
                OnReopen="ReopenTicket"
                OnDelete="DeleteTicket" />
        </li>
    }
</ul>
```

Chaque carte reçoit quatre éléments :

```text
Ticket
→ la donnée à afficher

OnClose
→ la méthode à appeler pour fermer

OnReopen
→ la méthode à appeler pour rouvrir

OnDelete
→ la méthode à appeler pour supprimer
```

Nous obtenons une interface claire entre le parent et l’enfant.

---

# 28. Une interface entre composants

Ici, le mot **interface** ne désigne pas encore une interface C# déclarée avec le mot-clé `interface`.

Il désigne le contrat visible du composant.

Le composant `TicketCard` annonce :

```text
J’ai besoin d’un Ticket.

Je peux signaler :
- OnClose
- OnReopen
- OnDelete
```

Son utilisation devient donc lisible sans ouvrir immédiatement son code :

```razor
<TicketCard
    Ticket="ticket"
    OnClose="CloseTicket"
    OnReopen="ReopenTicket"
    OnDelete="DeleteTicket" />
```

Un développeur comprend déjà :

* quelle donnée entre dans le composant ;
* quels événements peuvent en sortir.

---

# 29. Paramètres d’entrée et événements de sortie

Nous pouvons représenter `TicketCard` ainsi :

```text
                 Ticket
                   ↓
          ┌──────────────────┐
          │                  │
          │   TicketCard     │
          │                  │
          └──────────────────┘
            ↓       ↓       ↓
         OnClose OnReopen OnDelete
```

Le paramètre `Ticket` est une entrée.

Les callbacks sont des sorties.

```text
Données descendantes
Parent → enfant

Événements remontants
Enfant → parent
```

Cette circulation est un modèle extrêmement courant dans les interfaces à composants.

---

# 30. Pourquoi ne pas transmettre directement toute la liste ?

Nous aurions pu donner à l’enfant :

```csharp
List<Ticket>
```

puis lui demander de rechercher et modifier son propre ticket.

Mais `TicketCard` n’a pas besoin de connaître toute la collection.

Il doit seulement connaître :

```text
Le ticket qu’il affiche
Les actions qu’il peut signaler
```

Un composant est plus facile à comprendre et à réutiliser lorsqu’il reçoit uniquement ce dont il a réellement besoin.

On parle parfois de **faible couplage**.

Cela signifie que le composant dépend le moins possible des détails extérieurs.

Notre carte ne sait pas :

* où la liste est stockée ;
* comment les identifiants sont générés ;
* comment la recherche fonctionne ;
* comment le ticket sera enregistré plus tard ;
* si le parent utilise une API ou une base de données.

Elle présente un ticket et signale des intentions.

---

# 31. Ne pas modifier directement ses paramètres

Une propriété marquée `[Parameter]` est principalement un canal permettant au parent de transmettre une valeur à l’enfant.

Il faut éviter que l’enfant réaffecte directement son propre paramètre :

```csharp
private void ReplaceTicket()
{
    Ticket = new Ticket();
}
```

Lors d’un nouveau rendu, le parent pourrait lui transmettre de nouveau l’ancienne valeur et écraser cette modification.

La recommandation générale de Microsoft est de ne pas créer de composants qui écrivent directement dans leurs paramètres après leur premier rendu. Les paramètres doivent surtout représenter les valeurs fournies par le parent.

Dans notre architecture, nous allons plus loin : le composant enfant ne modifie pas non plus lui-même l’état métier du ticket. Il déclenche un callback et laisse le parent décider.

---

# 32. Pourquoi le parent est-il rendu de nouveau ?

Quand le composant enfant déclenche :

```csharp
OnDelete.InvokeAsync(Ticket)
```

la méthode du parent supprime le ticket :

```csharp
tickets.Remove(ticket);
```

Blazor sait qu’un événement a été traité.

Le parent est donc rendu de nouveau.

La méthode :

```csharp
GetVisibleTickets()
```

est exécutée avec la nouvelle collection.

La boucle ne contient plus le ticket supprimé.

Blazor retire alors le composant enfant correspondant.

```text
Avant :

Tickets.razor
├── TicketCard 1
├── TicketCard 2
└── TicketCard 3

Suppression du ticket 2

Après :

Tickets.razor
├── TicketCard 1
└── TicketCard 3
```

Les composants dérivés de `ComponentBase` sont notamment rendus après la réception de nouveaux paramètres et après la gestion d’un événement. En règle générale, Blazor détermine automatiquement quels composants doivent être rendus de nouveau.

---

# 33. Le rôle de `@key` avec les composants enfants

Nous avons placé :

```razor
@key="ticket.Id"
```

directement sur `TicketCard` :

```razor
<TicketCard
    @key="ticket.Id"
    Ticket="ticket"
    ... />
```

Cette clé associe l’instance du composant à l’identifiant du ticket.

Supposons que la liste contienne :

```text
TicketCard pour le ticket 1
TicketCard pour le ticket 2
TicketCard pour le ticket 3
```

Si le ticket 2 disparaît, Blazor sait que :

```text
L’instance liée à la clé 2 doit disparaître.

Les instances liées aux clés 1 et 3
représentent toujours les mêmes tickets.
```

Cette identité deviendra particulièrement importante lorsque `TicketCard` possédera son propre état local ou des champs de saisie.

---

# 34. Le problème des styles après le découpage

Avant la création de `TicketCard`, le fichier :

```text
Tickets.razor.css
```

contenait des règles comme :

```css
.ticket {
    padding: 1rem;
}
```

Mais le HTML portant la classe `ticket` est maintenant produit dans :

```text
TicketCard.razor
```

et non plus directement dans :

```text
Tickets.razor
```

Avec l’isolation CSS, les styles d’un fichier `.razor.css` sont normalement limités au markup produit par le composant correspondant. Un fichier `Tickets.razor.css` ne cible donc pas automatiquement les éléments internes produits par `TicketCard.razor`.

Il faut déplacer les styles spécifiques à la carte dans :

```text
TicketCard.razor.css
```

---

# 35. Créer `TicketCard.razor.css`

Dans le même dossier que `TicketCard.razor`, crée :

```text
TicketCard.razor.css
```

La structure doit être :

```text
Components
└── Tickets
    ├── TicketCard.razor
    └── TicketCard.razor.css
```

Le nom de base doit correspondre :

```text
TicketCard.razor
TicketCard.razor.css
```

Cette convention permet à Blazor d’associer la feuille de style au composant.

Place ces styles dans le nouveau fichier :

```css
.ticket {
    height: 100%;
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

# 36. Nettoyer `Tickets.razor.css`

Le fichier `Tickets.razor.css` reste responsable du style général de la page :

* outils de recherche ;
* formulaire simple de création ;
* notification ;
* disposition de la liste.

Retire les styles déplacés vers `TicketCard.razor.css`.

Le fichier de la page peut maintenant contenir :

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

.notification {
    padding: 0.75rem 1rem;
    border: 1px solid #9bc4a5;
    border-radius: 0.4rem;
    background: #eef8f0;
}

.ticket-list {
    display: grid;
    gap: 1rem;
    padding: 0;
    list-style: none;
}

.ticket-list > li {
    min-width: 0;
}
```

---

# 37. Le code final de `TicketCard.razor`

```razor
<article class="@GetTicketCssClass()">
    <h2>@Ticket.Title</h2>

    <p class="ticket-reference">
        Référence :
        REF-@(Ticket.Id.ToString("D4"))
    </p>

    <p class="ticket-status">
        @if (Ticket.IsClosed)
        {
            <span>Fermé</span>
        }
        else
        {
            <span>Ouvert</span>
        }
    </p>

    <div class="ticket-actions">
        @if (Ticket.IsClosed)
        {
            <button
                type="button"
                @onclick="RequestReopenAsync">

                Rouvrir
            </button>
        }
        else
        {
            <button
                type="button"
                @onclick="RequestCloseAsync">

                Fermer
            </button>
        }

        <button
            type="button"
            class="delete-button"
            @onclick="RequestDeleteAsync">

            Supprimer
        </button>
    </div>
</article>

@code {
    [Parameter, EditorRequired]
    public Ticket Ticket { get; set; } = default!;

    [Parameter]
    public EventCallback<Ticket> OnClose { get; set; }

    [Parameter]
    public EventCallback<Ticket> OnReopen { get; set; }

    [Parameter]
    public EventCallback<Ticket> OnDelete { get; set; }

    private Task RequestCloseAsync()
    {
        return OnClose.InvokeAsync(Ticket);
    }

    private Task RequestReopenAsync()
    {
        return OnReopen.InvokeAsync(Ticket);
    }

    private Task RequestDeleteAsync()
    {
        return OnDelete.InvokeAsync(Ticket);
    }

    private string GetTicketCssClass()
    {
        if (Ticket.IsClosed)
        {
            return "ticket ticket-closed";
        }

        return "ticket ticket-open";
    }
}
```

---

# 38. Le code final de `TicketCard.razor.css`

```css
.ticket {
    height: 100%;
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

# 39. Le code final de `Tickets.razor`

La page conserve la recherche, la création et la gestion de la collection, mais délègue l’affichage d’un ticket à `TicketCard`.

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

        <p class="field-help">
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
            <li>
                <TicketCard
                    @key="ticket.Id"
                    Ticket="ticket"
                    OnClose="CloseTicket"
                    OnReopen="ReopenTicket"
                    OnDelete="DeleteTicket" />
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
}
```

---

![Répartition des responsabilités entre parent et enfant](ressources/responsabilites-parent-enfant-css.png)

# 40. La nouvelle structure des responsabilités

Avant le découpage :

```text
Tickets.razor
├── gestion de la collection
├── recherche
├── création
├── notifications
├── présentation de chaque ticket
├── boutons de chaque ticket
└── styles des cartes
```

Après le découpage :

```text
Tickets.razor
├── possède la collection
├── recherche les tickets
├── crée les tickets
├── ferme, rouvre et supprime
├── affiche les notifications
└── crée une TicketCard par ticket

TicketCard.razor
├── reçoit un ticket
├── présente le ticket
├── choisit les boutons visibles
└── signale les actions au parent

TicketCard.razor.css
└── définit l’apparence de la carte
```

Chaque fichier possède maintenant une mission plus claire.

---

# 41. La carte mentale de la communication

Quand la page est rendue :

```text
Tickets.razor
      │
      │ Ticket="ticket"
      ↓
TicketCard.razor
```

Quand l’utilisateur clique :

```text
TicketCard.razor
      │
      │ OnClose.InvokeAsync(Ticket)
      ↓
Tickets.razor
      │
      │ CloseTicket(ticket)
      ↓
État modifié
```

Puis les nouvelles données redescendent :

```text
Tickets.razor rendu de nouveau
      │
      │ Ticket mis à jour
      ↓
TicketCard rendu de nouveau
```

Le cycle complet est donc :

```text
Donnée descend
      ↓
Enfant affiche
      ↓
Utilisateur agit
      ↓
Événement remonte
      ↓
Parent modifie l’état
      ↓
Donnée actualisée redescend
```

---

# 42. Ce qu’il faut retenir

Un composant est une partie autonome et réutilisable de l’interface.

Un composant parent peut contenir plusieurs composants enfants.

Le parent transmet des données à l’enfant avec des paramètres :

```csharp
[Parameter]
public Ticket Ticket { get; set; }
```

Dans le markup du parent :

```razor
<TicketCard Ticket="ticket" />
```

`[EditorRequired]` signale aux outils que le paramètre doit être fourni :

```csharp
[Parameter, EditorRequired]
public Ticket Ticket { get; set; } = default!;
```

Le parent transmet les données vers l’enfant.

```text
Parent → enfant
```

L’enfant fait remonter des actions au parent avec `EventCallback<T>` :

```csharp
[Parameter]
public EventCallback<Ticket> OnClose { get; set; }
```

L’enfant déclenche le callback avec :

```csharp
await OnClose.InvokeAsync(Ticket);
```

Le parent relie le callback à sa méthode :

```razor
<TicketCard OnClose="CloseTicket" />
```

Nous préférons laisser le parent posséder et modifier l’état principal, tandis que l’enfant présente les données et signale les intentions de l’utilisateur.

Les styles propres au composant sont placés dans un fichier portant le même nom :

```text
TicketCard.razor
TicketCard.razor.css
```

La phrase essentielle du chapitre est :

> **Dans Blazor, les données descendent du parent vers l’enfant grâce aux paramètres, tandis que les actions remontent de l’enfant vers le parent grâce à `EventCallback`.**
