# Cours 10 — Construire et valider un formulaire Blazor

Dans le chapitre précédent, notre page permettait déjà de créer un ticket avec un champ texte et un bouton.

Le mécanisme était simple :

```text id="tx33w8"
L’utilisateur saisit un titre
        ↓
@bind remplit newTicketTitle
        ↓
L’utilisateur clique sur Ajouter
        ↓
AddTicket crée l’objet
```

Cette première version était utile pour comprendre la liaison de données. Mais une véritable création de ticket demande davantage d’informations.

Nous voulons maintenant demander :

```text id="pzzlmw"
un titre ;
une description ;
une priorité.
```

Nous voulons également empêcher certaines données incorrectes :

```text id="12v2gm"
titre vide ;
titre trop court ;
description absente ;
priorité non sélectionnée.
```

Nous pourrions écrire toutes ces vérifications manuellement dans `AddTicket`. Mais plus le formulaire grandit, plus cette méthode devient difficile à lire.

Blazor fournit donc un système spécialisé pour gérer :

* le modèle en cours de saisie ;
* les champs qui ont été modifiés ;
* les règles de validation ;
* les messages d’erreur ;
* la soumission du formulaire.

Ce système repose principalement sur le composant :

```text id="zsfe28"
EditForm
```

---

# 1. Un formulaire représente une donnée en cours de construction

Jusqu’ici, nous utilisions une simple variable :

```csharp id="9bx015"
private string newTicketTitle = "";
```

Cette variable suffisait tant que le formulaire ne contenait qu’un titre.

Mais notre nouveau formulaire contiendra plusieurs valeurs.

Nous pourrions créer trois variables séparées :

```csharp id="1b0sx1"
private string title = "";
private string description = "";
private TicketPriority? priority;
```

Cela fonctionnerait, mais ces valeurs décrivent toutes le même objet en cours de création.

Il est plus naturel de les regrouper dans une classe :

```text id="75j3ai"
NewTicketFormModel
├── Title
├── Description
└── Priority
```

Le formulaire entier sera donc lié à un objet C#.

```text id="syjrba"
Champs de l’interface
        ↕
Objet NewTicketFormModel
```

Quand l’utilisateur saisira un titre, la propriété `Title` sera modifiée.

Quand il choisira une priorité, la propriété `Priority` sera modifiée.

Quand il soumettra le formulaire, nous utiliserons cet objet pour construire un véritable `Ticket`.

---

# 2. Pourquoi ne pas utiliser directement la classe `Ticket` ?

![Formulaire Blazor, modèle dédié et annotations](ressources/formulaire-modele-annotations.png)

Nous possédons déjà :

```csharp id="etka9p"
public class Ticket
```

Nous pourrions techniquement l’utiliser directement comme modèle du formulaire.

Mais la donnée en cours de saisie et le ticket accepté par l’application ne jouent pas exactement le même rôle.

Un véritable ticket possède déjà :

```text id="r1txk2"
un identifiant ;
un état ouvert ou fermé ;
une priorité définitive.
```

Le formulaire, lui, représente une proposition encore incomplète.

Pendant la saisie :

```text id="dq4iia"
le titre peut être vide ;
la priorité peut ne pas être sélectionnée ;
la description peut être trop courte.
```

Nous allons donc séparer les deux concepts :

```text id="ib0fsk"
NewTicketFormModel
→ données en cours de saisie, éventuellement invalides

Ticket
→ donnée acceptée par l’application
```

Cette séparation nous permettra plus tard de modifier le formulaire sans obliger le modèle métier `Ticket` à représenter tous les états temporaires de la saisie.

---

# 3. Créer l’énumération des priorités

Dans le dossier :

```text id="r8tsqz"
Models
```

crée un fichier :

```text id="12pks5"
TicketPriority.cs
```

Ajoute :

```csharp id="xfv8ov"
namespace MiniHelpDesk.Models;

public enum TicketPriority
{
    Low,
    Normal,
    High
}
```

Une **énumération**, ou `enum`, permet de représenter un choix parmi un ensemble limité de valeurs.

Ici, une priorité ne peut être que :

```text id="ih9jw0"
Low
Normal
High
```

Dans l’interface, nous afficherons les traductions françaises :

```text id="cb2vsd"
Faible
Normale
Haute
```

Mais dans le code, nous conservons des valeurs structurées plutôt que des chaînes libres.

Sans énumération, un développeur pourrait écrire accidentellement :

```csharp id="0oeumj"
Priority = "Hute";
```

ou :

```csharp id="5k31ar"
Priority = "Très super urgente";
```

Avec une énumération, C# limite les valeurs disponibles.

---

# 4. Créer le modèle du formulaire

Toujours dans `Models`, crée :

```text id="19v5nj"
NewTicketFormModel.cs
```

Ajoute :

```csharp id="c5zzqm"
using System.ComponentModel.DataAnnotations;

namespace MiniHelpDesk.Models;

public sealed class NewTicketFormModel
{
    [Required(
        ErrorMessage = "Le titre est obligatoire.")]

    [StringLength(
        100,
        MinimumLength = 5,
        ErrorMessage =
            "Le titre doit contenir entre 5 et 100 caractères.")]

    public string Title { get; set; } = "";

    [Required(
        ErrorMessage = "La description est obligatoire.")]

    [StringLength(
        500,
        MinimumLength = 10,
        ErrorMessage =
            "La description doit contenir entre 10 et 500 caractères.")]

    public string Description { get; set; } = "";

    [Required(
        ErrorMessage = "Sélectionnez une priorité.")]

    public TicketPriority? Priority { get; set; }
}
```

Cette classe contient les trois propriétés du formulaire.

Mais elle contient également des lignes placées entre crochets :

```csharp id="10yutc"
[Required]
[StringLength]
```

Ce sont des attributs de validation.

---

# 5. Les annotations de données

Le namespace :

```csharp id="iz32uc"
System.ComponentModel.DataAnnotations
```

fournit des attributs permettant de décrire des règles de validation.

On les appelle souvent :

```text id="dl3nwv"
data annotations
```

ou, en français :

```text id="x8fp42"
annotations de données
```

Prenons :

```csharp id="6s85ah"
[Required(
    ErrorMessage = "Le titre est obligatoire.")]
```

`Required` signifie que la propriété doit recevoir une valeur.

La propriété suivante est donc obligatoire :

```csharp id="j4jfve"
public string Title { get; set; } = "";
```

L’option :

```csharp id="5mjpc2"
ErrorMessage = "Le titre est obligatoire."
```

définit le message à afficher lorsque la règle n’est pas respectée.

Le modèle ne contient donc pas seulement les valeurs. Il décrit aussi certaines conditions nécessaires pour que ces valeurs soient acceptables.

---

# 6. Limiter la longueur d’un texte

Cette règle :

```csharp id="u54pyx"
[StringLength(
    100,
    MinimumLength = 5,
    ErrorMessage =
        "Le titre doit contenir entre 5 et 100 caractères.")]
```

signifie que le titre doit contenir :

```text id="86nrmn"
au minimum 5 caractères ;
au maximum 100 caractères.
```

Un titre comme :

```text id="1lx68j"
Bug
```

ne contient que trois caractères.

Il est donc invalide.

Un titre comme :

```text id="ujp05y"
Connexion au VPN impossible
```

respecte la règle.

La description utilise une limite différente :

```text id="pcucfd"
entre 10 et 500 caractères
```

Nous demandons une description un peu plus détaillée que le titre.

Le framework `DataAnnotationsValidator` relie les attributs comme `Required` et `StringLength` au système de validation du formulaire.

---

# 7. Pourquoi la priorité est-elle nullable ?

La propriété est déclarée ainsi :

```csharp id="du2fe2"
public TicketPriority? Priority { get; set; }
```

Le point d’interrogation signifie que la propriété peut temporairement ne contenir aucune priorité.

Au chargement du formulaire :

```text id="1xz0yf"
Priority = null
```

Cela représente la situation :

> L’utilisateur n’a encore rien choisi.

L’attribut :

```csharp id="jx7gq3"
[Required]
```

rend cette absence invalide au moment de la validation.

Si nous avions écrit :

```csharp id="8zyxpa"
public TicketPriority Priority { get; set; }
```

C# lui aurait automatiquement donné la première valeur de l’énumération.

Le formulaire aurait alors semblé posséder une priorité choisie alors que l’utilisateur n’aurait encore effectué aucun choix.

---

# 8. Mettre à jour la classe `Ticket`

Ouvre :

```text id="krr6dw"
Models/Ticket.cs
```

Modifie-la :

```csharp id="5tv57u"
namespace MiniHelpDesk.Models;

public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public string Description { get; set; } = "";

    public TicketPriority Priority { get; set; }

    public bool IsClosed { get; set; }
}
```

Un ticket accepté contient maintenant obligatoirement :

```text id="5sx3ku"
un titre ;
une description ;
une priorité ;
un état.
```

Contrairement au formulaire, sa priorité n’est pas nullable :

```csharp id="u3nu7h"
public TicketPriority Priority { get; set; }
```

Quand un objet `Ticket` est créé, la validation du formulaire doit déjà avoir garanti qu’une priorité a été sélectionnée.

---

# 9. Mettre à jour les tickets initiaux

Dans `Tickets.razor`, les tickets existants doivent maintenant recevoir une description et une priorité.

Remplace la liste initiale par :

```csharp id="hjrmbo"
private List<Ticket> tickets =
[
    new Ticket
    {
        Id = 1,
        Title = "Imprimante bloquée",
        Description =
            "L’imprimante du deuxième étage ne répond plus.",
        Priority = TicketPriority.Normal,
        IsClosed = false
    },
    new Ticket
    {
        Id = 2,
        Title = "Mot de passe oublié",
        Description =
            "L’utilisateur ne peut plus ouvrir sa session.",
        Priority = TicketPriority.High,
        IsClosed = true
    }
];
```

Le projet compile désormais avec les nouvelles propriétés.

---

# 10. Mettre à jour `TicketCard`

Ouvre :

```text id="3osjlj"
Components/Tickets/TicketCard.razor
```

Ajoute la description et la priorité sous la référence :

```razor id="s2y14x"
<p class="ticket-priority">
    <strong>Priorité :</strong>
    @GetPriorityLabel(Ticket.Priority)
</p>

<p class="ticket-description">
    @Ticket.Description
</p>
```

Ajoute ensuite cette méthode dans `@code` :

```csharp id="hhrzp8"
private static string GetPriorityLabel(
    TicketPriority priority)
{
    return priority switch
    {
        TicketPriority.Low => "Faible",
        TicketPriority.Normal => "Normale",
        TicketPriority.High => "Haute",
        _ => "Inconnue"
    };
}
```

Le mot-clé :

```csharp id="rkqnia"
switch
```

permet ici de transformer une valeur de l’énumération en texte destiné à l’utilisateur.

```text id="9ojmi5"
TicketPriority.Low
→ Faible

TicketPriority.Normal
→ Normale

TicketPriority.High
→ Haute
```

Le cas :

```csharp id="6jx8xt"
_ => "Inconnue"
```

sert de solution de secours si une valeur inattendue apparaît.

---

# 11. Ajouter les styles de la description

Dans :

```text id="yvpv2z"
TicketCard.razor.css
```

ajoute :

```css id="g6t1va"
.ticket-priority {
    margin-bottom: 0.5rem;
}

.ticket-description {
    line-height: 1.5;
}
```

Le modèle métier et la carte savent maintenant gérer les nouvelles informations.

Nous pouvons enfin construire le véritable formulaire.

---

# 12. Retirer l’ancienne création rapide

Dans `Tickets.razor`, supprime le champ :

```razor id="mhhv0m"
<input
    id="new-ticket-title"
    ...
    @bind="newTicketTitle" />
```

Supprime aussi l’ancien bouton :

```razor id="lbz6v9"
<button
    type="button"
    @onclick="AddTicket">
```

Enfin, retire la variable :

```csharp id="2rzpcz"
private string newTicketTitle = "";
```

Nous allons la remplacer par un objet complet :

```csharp id="z8yxup"
private NewTicketFormModel newTicket = new();
```

La variable `newTicket` représente désormais tout le formulaire.

```text id="8k1x2e"
newTicket.Title
newTicket.Description
newTicket.Priority
```

---

# 13. Créer un `EditForm`

Dans la section de création, ajoute :

```razor id="3qhdeh"
<EditForm
    Model="newTicket"
    OnValidSubmit="AddTicket"
    OnInvalidSubmit="HandleInvalidSubmit"
    FormName="CreateTicket">

    <DataAnnotationsValidator />

    <ValidationSummary />

    <button type="submit">
        Ajouter le ticket
    </button>
</EditForm>
```

`EditForm` est un composant Blazor spécialisé dans l’édition d’un objet.

La propriété :

```razor id="3pc0n8"
Model="newTicket"
```

indique quel objet représente les valeurs du formulaire.

À partir de ce modèle, `EditForm` crée un objet interne appelé `EditContext`. Cet `EditContext` suit notamment les champs modifiés et les messages de validation, puis il est transmis aux composants de saisie présents dans le formulaire.

Nous pouvons représenter la structure ainsi :

```text id="lni4c3"
EditForm
│
├── Model : newTicket
│
├── EditContext
│   ├── champs modifiés
│   ├── état de validation
│   └── messages d’erreur
│
└── composants de saisie
```

---

# 14. Le nom du formulaire

Nous avons ajouté :

```razor id="srhw3i"
FormName="CreateTicket"
```

Cela donne un nom unique au formulaire.

Notre composant est actuellement interactif, donc ce nom n’est pas strictement nécessaire pour traiter le clic interactif. Il est néanmoins recommandé de nommer chaque formulaire, notamment pour éviter des erreurs si le formulaire est un jour utilisé en rendu statique ou envoyé par une requête HTTP traditionnelle.

Nous choisissons un nom décrivant son rôle :

```text id="7fx3m5"
CreateTicket
```

Si la page contenait un autre formulaire, il devrait porter un autre nom.

---

# 15. Le validateur d’annotations

Cette ligne est essentielle :

```razor id="pdvenj"
<DataAnnotationsValidator />
```

Elle relie l’`EditContext` du formulaire aux règles que nous avons placées sur `NewTicketFormModel`.

Sans ce composant, les attributs :

```csharp id="9789p1"
[Required]
[StringLength]
```

ne participeraient pas automatiquement à la validation de ce formulaire.

`DataAnnotationsValidator` peut être placé n’importe où à l’intérieur du `EditForm`, mais il est généralement placé immédiatement après son ouverture.

---

# 16. Le résumé de validation

Nous avons également ajouté :

```razor id="gz28fp"
<ValidationSummary />
```

Ce composant affiche la liste globale des erreurs du formulaire.

Si l’utilisateur soumet un formulaire vide, il peut afficher :

```text id="ldmlpi"
Le titre est obligatoire.
La description est obligatoire.
Sélectionnez une priorité.
```

Ce résumé donne une vue d’ensemble.

Nous ajouterons également un message près de chaque champ pour que l’utilisateur sache immédiatement où se trouve le problème.

```text id="66lhgi"
ValidationSummary
→ vue générale des erreurs

ValidationMessage
→ erreur associée à un champ précis
```

---

# 17. Ajouter le champ du titre

Dans `EditForm`, après le résumé, ajoute :

```razor id="7o87h7"
<div class="form-field">
    <label for="new-ticket-title">
        Titre
    </label>

    <InputText
        id="new-ticket-title"
        class="form-input"
        maxlength="100"
        @bind-Value="newTicket.Title" />

    <ValidationMessage
        For="() => newTicket.Title" />
</div>
```

`InputText` ressemble à un champ HTML, mais il s’agit d’un composant Blazor.

Compare :

```razor id="a2rnu7"
<input @bind="searchText" />
```

et :

```razor id="egxuz6"
<InputText @bind-Value="newTicket.Title" />
```

Le premier est un élément HTML.

Le second est un composant Blazor spécialisé dans l’édition d’une chaîne de caractères à l’intérieur d’un formulaire.

Les modèles Blazor importent normalement le namespace `Microsoft.AspNetCore.Components.Forms` dans `_Imports.razor`, ce qui rend disponibles `EditForm`, `InputText`, `ValidationMessage` et les autres composants de formulaire.

---

# 18. Pourquoi écrit-on `@bind-Value` ?

Avec un élément HTML, nous utilisions :

```razor id="fo2dt8"
@bind="searchText"
```

Avec `InputText`, nous utilisons :

```razor id="p9xp38"
@bind-Value="newTicket.Title"
```

`InputText` est un composant possédant un paramètre appelé :

```csharp id="we9ir6"
Value
```

`@bind-Value` indique donc :

> Relie la propriété `newTicket.Title` au paramètre `Value` du composant.

La majuscule est importante.

```text id="8neasc"
Élément HTML :
@bind

Composant InputText :
@bind-Value
```

Le framework décrit `InputText` comme un composant d’entrée destiné aux chaînes de caractères et utilise `@bind-Value` pour relier sa propriété `Value` au modèle.

---

# 19. Le message associé au titre

Cette ligne :

```razor id="m3jvwb"
<ValidationMessage
    For="() => newTicket.Title" />
```

indique que le composant doit afficher les erreurs concernant la propriété :

```csharp id="lb8ry1"
newTicket.Title
```

La partie :

```csharp id="fwh8jo"
() => newTicket.Title
```

est une expression lambda.

Elle ne sert pas ici à modifier la propriété.

Elle permet à Blazor d’identifier précisément le champ auquel les messages appartiennent.

Si le titre est trop court, le message apparaît directement sous le champ :

```text id="g3hf5o"
Le titre doit contenir entre 5 et 100 caractères.
```

---

# 20. Ajouter la description

Ajoute ensuite :

```razor id="7lng38"
<div class="form-field">
    <label for="new-ticket-description">
        Description
    </label>

    <InputTextArea
        id="new-ticket-description"
        class="form-input"
        rows="4"
        maxlength="500"
        @bind-Value="newTicket.Description" />

    <ValidationMessage
        For="() => newTicket.Description" />
</div>
```

`InputTextArea` représente une zone de texte multiligne.

L’attribut :

```razor id="e8n9gs"
rows="4"
```

demande une hauteur initiale d’environ quatre lignes.

L’attribut :

```razor id="2jgwze"
maxlength="500"
```

aide le navigateur à empêcher une saisie supérieure à cinq cents caractères.

Cette limite visible améliore l’expérience utilisateur, mais la véritable règle reste également présente dans le modèle :

```csharp id="ry5ofr"
[StringLength(500, MinimumLength = 10)]
```

Il est important de ne pas reposer uniquement sur les attributs HTML, car ce qui vient du navigateur peut être modifié ou contourné.

---

# 21. Ajouter la priorité

Ajoute :

```razor id="nyck2u"
<div class="form-field">
    <label for="new-ticket-priority">
        Priorité
    </label>

    <InputSelect
        id="new-ticket-priority"
        class="form-input"
        @bind-Value="newTicket.Priority">

        <option value="">
            Sélectionnez une priorité
        </option>

        <option value="@TicketPriority.Low">
            Faible
        </option>

        <option value="@TicketPriority.Normal">
            Normale
        </option>

        <option value="@TicketPriority.High">
            Haute
        </option>
    </InputSelect>

    <ValidationMessage
        For="() => newTicket.Priority" />
</div>
```

`InputSelect` est un composant Blazor représentant une liste de choix.

La première option utilise une valeur vide :

```razor id="p402jv"
<option value="">
```

Elle correspond à :

```csharp id="96cdpx"
newTicket.Priority = null
```

Les autres options correspondent aux valeurs de l’énumération.

```text id="vu7vks"
Faible
→ TicketPriority.Low

Normale
→ TicketPriority.Normal

Haute
→ TicketPriority.High
```

Le composant transforme donc le choix visible en une valeur C# structurée.

---

# 22. Ajouter les boutons du formulaire

Sous les champs, ajoute :

```razor id="7n5sbi"
<div class="form-actions">
    <button
        type="submit"
        class="add-button">

        Ajouter le ticket
    </button>

    <button
        type="button"
        class="secondary-button"
        @onclick="ResetNewTicketForm">

        Effacer
    </button>
</div>
```

Le premier bouton possède :

```html id="6md1dp"
type="submit"
```

Cela signifie :

> Soumets le formulaire auquel appartient ce bouton.

Il n’appelle pas directement `AddTicket` avec `@onclick`.

C’est `EditForm` qui reçoit la soumission, valide le modèle, puis décide quel gestionnaire appeler.

Le second bouton possède :

```html id="7414ip"
type="button"
```

Il ne soumet donc pas le formulaire.

Il appelle simplement :

```csharp id="13y8pa"
ResetNewTicketForm
```

---

# 23. `OnValidSubmit`

![Pipeline de validation d’un EditForm Blazor](ressources/pipeline-validation-editform.png)

L’ouverture du formulaire contient :

```razor id="dgijtv"
OnValidSubmit="AddTicket"
```

Cela signifie :

> Appelle `AddTicket` seulement si le formulaire est valide.

Le trajet est maintenant :

```text id="31thpv"
L’utilisateur soumet
        ↓
EditForm demande la validation
        ↓
DataAnnotationsValidator examine le modèle
        ↓
Toutes les règles sont valides ?
        ↓ oui
AddTicket est appelée
```

La documentation recommande `OnValidSubmit` lorsque la méthode ne doit être exécutée qu’après une validation réussie.

---

# 24. `OnInvalidSubmit`

Nous avons également :

```razor id="dyrl9k"
OnInvalidSubmit="HandleInvalidSubmit"
```

Si au moins une règle échoue, `AddTicket` n’est pas appelée.

Blazor appelle plutôt :

```csharp id="f1m3xb"
HandleInvalidSubmit
```

Le trajet devient :

```text id="edbtsb"
L’utilisateur soumet
        ↓
Validation
        ↓
Une règle échoue
        ↓
Messages affichés
        ↓
HandleInvalidSubmit est appelée
```

Nous utiliserons cette méthode pour afficher un message général.

---

# 25. Le formulaire complet

La section de création peut maintenant contenir :

```razor id="1vqqzh"
<section
    class="ticket-form-section"
    aria-labelledby="create-ticket-title">

    <h2 id="create-ticket-title">
        Créer un ticket
    </h2>

    <div class="ticket-form">
        <EditForm
            Model="newTicket"
            OnValidSubmit="AddTicket"
            OnInvalidSubmit="HandleInvalidSubmit"
            FormName="CreateTicket">

            <DataAnnotationsValidator />

            <ValidationSummary />

            <div class="form-field">
                <label for="new-ticket-title">
                    Titre
                </label>

                <InputText
                    id="new-ticket-title"
                    class="form-input"
                    maxlength="100"
                    @bind-Value="newTicket.Title" />

                <ValidationMessage
                    For="() => newTicket.Title" />
            </div>

            <div class="form-field">
                <label for="new-ticket-description">
                    Description
                </label>

                <InputTextArea
                    id="new-ticket-description"
                    class="form-input"
                    rows="4"
                    maxlength="500"
                    @bind-Value="newTicket.Description" />

                <ValidationMessage
                    For="() => newTicket.Description" />
            </div>

            <div class="form-field">
                <label for="new-ticket-priority">
                    Priorité
                </label>

                <InputSelect
                    id="new-ticket-priority"
                    class="form-input"
                    @bind-Value="newTicket.Priority">

                    <option value="">
                        Sélectionnez une priorité
                    </option>

                    <option value="@TicketPriority.Low">
                        Faible
                    </option>

                    <option value="@TicketPriority.Normal">
                        Normale
                    </option>

                    <option value="@TicketPriority.High">
                        Haute
                    </option>
                </InputSelect>

                <ValidationMessage
                    For="() => newTicket.Priority" />
            </div>

            <div class="form-actions">
                <button
                    type="submit"
                    class="add-button">

                    Ajouter le ticket
                </button>

                <button
                    type="button"
                    class="secondary-button"
                    @onclick="ResetNewTicketForm">

                    Effacer
                </button>
            </div>
        </EditForm>
    </div>
</section>
```

---

# 26. La nouvelle méthode `AddTicket`

Dans `@code`, remplace l’ancienne méthode par :

```csharp id="bo0zvn"
private void AddTicket()
{
    var ticket = new Ticket
    {
        Id = nextTicketId,
        Title = newTicket.Title.Trim(),
        Description = newTicket.Description.Trim(),
        Priority = newTicket.Priority!.Value,
        IsClosed = false
    };

    tickets.Add(ticket);
    nextTicketId++;

    searchText = "";
    newTicket = new NewTicketFormModel();

    notificationMessage =
        $"Le ticket « {ticket.Title} » a été ajouté.";
}
```

Nous n’effectuons plus manuellement les vérifications comme :

```csharp id="2wjdbd"
if (string.IsNullOrWhiteSpace(title))
```

`AddTicket` n’est appelée que lorsque la validation a réussi.

Nous pouvons donc nous concentrer sur la création de l’objet métier.

---

# 27. Pourquoi utilisons-nous `!` sur la priorité ?

Cette ligne contient :

```csharp id="1jaivf"
newTicket.Priority!.Value
```

La propriété est nullable :

```csharp id="5ez2xm"
TicketPriority?
```

Mais `OnValidSubmit` n’appelle `AddTicket` que si la règle `[Required]` est respectée.

Nous savons donc qu’une valeur existe.

Le compilateur C#, lui, ne comprend pas automatiquement la relation entre :

```csharp id="fzav48"
[Required]
```

et :

```razor id="sub5b0"
OnValidSubmit
```

Le caractère :

```csharp id="l60ada"
!
```

lui indique :

> À cet endroit, nous savons que la valeur n’est pas nulle.

Puis :

```csharp id="mwisjk"
.Value
```

récupère la valeur réelle de l’énumération.

---

# 28. Réinitialiser le formulaire

Après la création, nous écrivons :

```csharp id="3h6xii"
newTicket = new NewTicketFormModel();
```

Nous ne vidons pas seulement chaque propriété une par une.

Nous remplaçons le modèle par un nouvel objet vide.

```text id="r9yw34"
Ancien modèle
├── Title = "Écran noir"
├── Description = "..."
└── Priority = High

Nouveau modèle
├── Title = ""
├── Description = ""
└── Priority = null
```

Lors du nouveau rendu, `EditForm` reçoit ce nouvel objet et crée un nouvel état d’édition.

Les valeurs et les anciens messages de validation disparaissent avec l’ancien modèle.

La méthode du bouton `Effacer` utilise le même principe :

```csharp id="hlxysj"
private void ResetNewTicketForm()
{
    newTicket = new NewTicketFormModel();
    notificationMessage = "";
}
```

---

# 29. Gérer un formulaire invalide

Ajoute :

```csharp id="lp7fwc"
private void HandleInvalidSubmit()
{
    notificationMessage =
        "Le ticket n’a pas été créé. " +
        "Corrigez les champs signalés.";
}
```

Quand la validation échoue :

* le ticket n’est pas ajouté ;
* les messages apparaissent ;
* une notification générale informe l’utilisateur.

```text id="ss2nli"
Le ticket n’a pas été créé.
Corrigez les champs signalés.
```

Cette méthode ne doit pas répéter toutes les règles.

Les erreurs détaillées sont déjà fournies par :

```razor id="fp8xzw"
ValidationSummary
ValidationMessage
```

---

# 30. Quand la validation se produit-elle ?

Blazor distingue généralement la validation d’un champ et celle du modèle complet.

Un champ est notamment validé lorsqu’il signale sa modification, ce qui se produit généralement lorsque l’utilisateur quitte un `InputText` après avoir modifié sa valeur.

Le modèle complet est validé lors de la soumission du formulaire.

Exemple :

```text id="kpqezv"
L’utilisateur écrit "Bug"
        ↓
Il quitte le champ
        ↓
Le titre est validé
        ↓
Message :
"Le titre doit contenir entre 5 et 100 caractères."
```

Puis, lorsqu’il clique sur `Ajouter le ticket`, tous les champs sont validés.

---

# 31. Validation et mode Interactive Server

Notre projet utilise actuellement :

```text id="j4azc7"
Interactive Server
```

Le composant et son `EditContext` s’exécutent donc sur le serveur.

Quand un champ change ou que le formulaire est soumis :

```text id="yuxavf"
Navigateur
    ↓ transmet l’événement et les valeurs
Serveur
    ↓ valide le modèle
Navigateur
    ↑ reçoit les mises à jour et les erreurs
```

Le système de validation suit l’endroit où le composant s’exécute : sur le serveur en Interactive Server et dans le navigateur en Interactive WebAssembly.

Cela nous permettra plus tard de comparer le même formulaire selon les modes de rendu.

---

# 32. Les classes CSS de validation

Les composants de saisie Blazor peuvent recevoir des classes représentant leur état.

On retrouve généralement des classes comme :

```text id="ne4ob8"
modified
valid
invalid
```

Par exemple, après modification d’un champ invalide, l’élément peut conceptuellement posséder :

```html id="mwcmy4"
class="form-input modified invalid"
```

Après correction :

```html id="xiif3r"
class="form-input modified valid"
```

Nous pouvons donc styliser ces états dans :

```text id="wr5cdh"
Tickets.razor.css
```

Ajoute :

```css id="pu4pmh"
.form-input.invalid {
    border-color: #b42318;
}

.form-input.modified.valid {
    border-color: #247a3c;
}

.validation-message {
    margin: 0;
    color: #b42318;
    font-size: 0.9rem;
}

.validation-errors {
    padding-left: 1.25rem;
    color: #b42318;
}
```

`ValidationMessage` produit normalement une classe :

```text id="fhkfpf"
validation-message
```

et `ValidationSummary` une liste utilisant :

```text id="gyp7ki"
validation-errors
```

Nous rendons ainsi les erreurs visibles sans dépendre uniquement de la couleur, car les messages textuels restent présents.

---

# 33. Ajouter les styles du formulaire

Ajoute également :

```css id="3dz7o0"
.ticket-form-section {
    max-width: 42rem;
    margin-bottom: 2rem;
    padding: 1rem;
    border: 1px solid #d7d7d7;
    border-radius: 0.5rem;
    background: #fafafa;
}

.ticket-form-section h2 {
    margin-top: 0;
}

.ticket-form form {
    display: grid;
    gap: 1rem;
}

.form-input {
    width: 100%;
    padding: 0.6rem;
    border: 1px solid #777;
    border-radius: 0.35rem;
    font: inherit;
}

textarea.form-input {
    resize: vertical;
}

.form-input:focus {
    outline: 0.18rem solid #8cb9f2;
    outline-offset: 0.1rem;
}

.form-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
}

.secondary-button {
    padding: 0.55rem 0.9rem;
    border: 1px solid #777;
    border-radius: 0.35rem;
    background: white;
    cursor: pointer;
}

.secondary-button:hover {
    background: #f1f1f1;
}
```

---

# 34. Le rôle de l’`EditContext`

Même si nous ne créons pas directement l’`EditContext`, il est utile de comprendre ce qu’il fait.

Lorsque nous écrivons :

```razor id="kx2iyb"
<EditForm Model="newTicket">
```

Blazor crée conceptuellement :

```csharp id="ubqlb8"
var editContext = new EditContext(newTicket);
```

Il utilise ensuite cet objet pour conserver des informations comme :

```text id="hbi388"
Le champ Title a-t-il été modifié ?
Le champ Description est-il valide ?
Quels messages appartiennent à Priority ?
Le formulaire entier est-il valide ?
```

Les composants internes récupèrent cet objet automatiquement.

```text id="t41buw"
EditForm
└── EditContext
    ├── InputText Title
    ├── InputTextArea Description
    ├── InputSelect Priority
    ├── DataAnnotationsValidator
    ├── ValidationMessage
    └── ValidationSummary
```

On dit que l’`EditContext` est fourni comme une **valeur en cascade** aux composants enfants du formulaire.

Nous étudierons les valeurs en cascade plus tard.

---

# 35. `Model` ou `EditContext`

`EditForm` peut recevoir directement :

```razor id="aj1is6"
Model="newTicket"
```

ou un `EditContext` que nous construisons nous-mêmes :

```razor id="jt7b8s"
EditContext="editContext"
```

Il ne faut pas fournir les deux en même temps. Cela provoque une erreur d’exécution.

Pour notre formulaire, `Model` suffit.

Nous utiliserons directement un `EditContext` lorsque nous aurons besoin de :

* surveiller finement les modifications ;
* ajouter une validation personnalisée ;
* déclencher manuellement une validation ;
* manipuler les messages d’erreur ;
* connaître l’état global du formulaire.

---

# 36. Une validation d’interface n’est pas une autorisation

Notre formulaire empêche maintenant un utilisateur normal de créer facilement un ticket invalide.

Mais il faut retenir une règle importante :

> Une interface ne constitue jamais la seule protection de l’application.

Un utilisateur peut :

* modifier le HTML ;
* fabriquer une requête ;
* appeler directement une future API ;
* contourner le bouton et le navigateur habituel.

Lorsque nous créerons notre API, le serveur devra donc valider les données reçues même si le formulaire Blazor les a déjà validées.

```text id="j7omcz"
Validation du formulaire
→ aide l’utilisateur et évite les erreurs ordinaires

Validation du serveur ou de l’API
→ protège réellement le traitement des données
```

Nous reviendrons sur cette frontière de confiance dans le chapitre de sécurité.

---

# 37. La validation améliorée de .NET 10

Notre modèle actuel est simple :

```text id="2ek8ja"
NewTicketFormModel
├── Title
├── Description
└── Priority
```

Toutes les propriétés se trouvent directement sur l’objet principal.

Le fonctionnement classique de `DataAnnotationsValidator` suffit donc.

.NET 10 propose également une validation améliorée pour les objets imbriqués et les collections. Cette fonctionnalité demande notamment l’enregistrement de `AddValidation`, un modèle déclaré dans un fichier C# séparé et l’attribut `[ValidatableType]` sur le modèle racine.

Nous n’ajoutons pas encore cette configuration.

Elle deviendra utile lorsque notre formulaire contiendra par exemple :

```text id="uhcx9a"
NewTicketFormModel
└── Requester
    ├── Name
    └── Email
```

Pour ce chapitre, restons sur le fonctionnement de base afin de bien comprendre `EditForm`.

---

# 38. Tester les différents cas

Lance :

```bash id="8hwm61"
dotnet watch
```

Ouvre `/tickets`, puis essaie les scénarios suivants.

## Soumission entièrement vide

Clique directement sur :

```text id="j7spvw"
Ajouter le ticket
```

Tu dois voir les trois erreurs :

```text id="zh7lzc"
Le titre est obligatoire.
La description est obligatoire.
Sélectionnez une priorité.
```

## Titre trop court

Saisis :

```text id="rrntqm"
Bug
```

Le titre doit être refusé.

## Description trop courte

Saisis :

```text id="h8umfu"
Ça plante
```

Cette description ne contient pas dix caractères utiles selon le comptage exact et peut déclencher la règle.

## Priorité absente

Remplis le titre et la description, mais laisse :

```text id="k4fgef"
Sélectionnez une priorité
```

La création doit être refusée.

## Formulaire valide

Saisis par exemple :

```text id="z4asjk"
Titre :
Connexion au VPN impossible

Description :
La connexion échoue après la saisie du mot de passe.

Priorité :
Haute
```

Le ticket doit apparaître dans la liste avec sa description et sa priorité.

Le formulaire doit ensuite être vidé.

---

# 39. Le code final de `NewTicketFormModel.cs`

```csharp id="i9wqhl"
using System.ComponentModel.DataAnnotations;

namespace MiniHelpDesk.Models;

public sealed class NewTicketFormModel
{
    [Required(
        ErrorMessage = "Le titre est obligatoire.")]

    [StringLength(
        100,
        MinimumLength = 5,
        ErrorMessage =
            "Le titre doit contenir entre 5 et 100 caractères.")]

    public string Title { get; set; } = "";

    [Required(
        ErrorMessage = "La description est obligatoire.")]

    [StringLength(
        500,
        MinimumLength = 10,
        ErrorMessage =
            "La description doit contenir entre 10 et 500 caractères.")]

    public string Description { get; set; } = "";

    [Required(
        ErrorMessage = "Sélectionnez une priorité.")]

    public TicketPriority? Priority { get; set; }
}
```

---

# 40. Le code final de `TicketPriority.cs`

```csharp id="tyjvmu"
namespace MiniHelpDesk.Models;

public enum TicketPriority
{
    Low,
    Normal,
    High
}
```

---

# 41. Le code final de `Ticket.cs`

```csharp id="t0bbgl"
namespace MiniHelpDesk.Models;

public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public string Description { get; set; } = "";

    public TicketPriority Priority { get; set; }

    public bool IsClosed { get; set; }
}
```

---

# 42. Le bloc `@code` final de `Tickets.razor`

Les parties principales deviennent :

```razor id="nsp5xs"
@code {
    private string notificationMessage = "";
    private string searchText = "";

    private NewTicketFormModel newTicket = new();

    private int nextTicketId = 3;

    private List<Ticket> tickets =
    [
        new Ticket
        {
            Id = 1,
            Title = "Imprimante bloquée",
            Description =
                "L’imprimante du deuxième étage ne répond plus.",
            Priority = TicketPriority.Normal,
            IsClosed = false
        },
        new Ticket
        {
            Id = 2,
            Title = "Mot de passe oublié",
            Description =
                "L’utilisateur ne peut plus ouvrir sa session.",
            Priority = TicketPriority.High,
            IsClosed = true
        }
    ];

    private void AddTicket()
    {
        var ticket = new Ticket
        {
            Id = nextTicketId,
            Title = newTicket.Title.Trim(),
            Description = newTicket.Description.Trim(),
            Priority = newTicket.Priority!.Value,
            IsClosed = false
        };

        tickets.Add(ticket);
        nextTicketId++;

        searchText = "";
        newTicket = new NewTicketFormModel();

        notificationMessage =
            $"Le ticket « {ticket.Title} » a été ajouté.";
    }

    private void HandleInvalidSubmit()
    {
        notificationMessage =
            "Le ticket n’a pas été créé. " +
            "Corrigez les champs signalés.";
    }

    private void ResetNewTicketForm()
    {
        newTicket = new NewTicketFormModel();
        notificationMessage = "";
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
            var titleMatches = ticket.Title.Contains(
                textToFind,
                StringComparison.OrdinalIgnoreCase);

            var descriptionMatches =
                ticket.Description.Contains(
                    textToFind,
                    StringComparison.OrdinalIgnoreCase);

            if (titleMatches || descriptionMatches)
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

La recherche porte désormais sur le titre **ou** sur la description.

---

# 43. Le trajet complet d’une soumission valide

![Trajet complet d’une soumission de formulaire](ressources/trajet-soumission-formulaire.png)

L’utilisateur saisit les trois valeurs.

Chaque composant de saisie modifie une propriété de :

```csharp id="uc0ncg"
newTicket
```

L’utilisateur sélectionne le bouton de type `submit`.

`EditForm` demande la validation de son `EditContext`.

`DataAnnotationsValidator` examine :

```text id="al0rpv"
Required sur Title
StringLength sur Title
Required sur Description
StringLength sur Description
Required sur Priority
```

Toutes les règles sont respectées.

`OnValidSubmit` appelle :

```csharp id="qrm0xz"
AddTicket()
```

La méthode transforme `NewTicketFormModel` en `Ticket`.

Le ticket est ajouté à la collection.

Un nouveau modèle vide remplace l’ancien.

Blazor rend de nouveau la page.

```text id="vcxm1f"
Saisie
  ↓
NewTicketFormModel
  ↓
Soumission
  ↓
EditContext
  ↓
DataAnnotationsValidator
  ↓
OnValidSubmit
  ↓
AddTicket
  ↓
Nouvel objet Ticket
  ↓
Liste mise à jour
  ↓
Interface actualisée
```

---

# 44. Le trajet d’une soumission invalide

L’utilisateur laisse la description vide.

Il soumet le formulaire.

`DataAnnotationsValidator` trouve une erreur :

```text id="0kvaxf"
La description est obligatoire.
```

`AddTicket` n’est pas appelée.

`HandleInvalidSubmit` prépare la notification générale.

`ValidationSummary` affiche l’erreur dans le résumé.

`ValidationMessage` l’affiche sous la description.

Le composant `InputTextArea` reçoit un état invalide et peut être stylisé avec une bordure rouge.

```text id="jklw0d"
Soumission
  ↓
Validation échoue
  ↓
OnInvalidSubmit
  ↓
Aucun Ticket créé
  ↓
Messages affichés
```

---

# 45. Ce qu’il faut retenir

`EditForm` est le composant Blazor spécialisé dans la gestion d’un formulaire.

Il est lié à un objet grâce à :

```razor id="pd4cpz"
Model="newTicket"
```

À partir de cet objet, il crée un `EditContext` qui suit les modifications et les erreurs.

Les composants intégrés comme :

```text id="rf4mv0"
InputText
InputTextArea
InputSelect
```

participent à ce contexte.

Pour ces composants, la liaison s’écrit :

```razor id="z1tdok"
@bind-Value
```

`DataAnnotationsValidator` active les règles déclarées avec :

```csharp id="qq222u"
[Required]
[StringLength]
```

`ValidationMessage` affiche l’erreur d’un champ précis.

```razor id="cxn4u1"
<ValidationMessage
    For="() => newTicket.Title" />
```

`ValidationSummary` affiche une vue globale des erreurs.

`OnValidSubmit` appelle une méthode seulement lorsque le modèle est valide.

```razor id="mvxle1"
OnValidSubmit="AddTicket"
```

`OnInvalidSubmit` permet de réagir à une soumission invalide.

```razor id="aytk9s"
OnInvalidSubmit="HandleInvalidSubmit"
```

Le bouton principal doit posséder :

```html id="32r3bg"
type="submit"
```

Le modèle du formulaire peut être différent du modèle métier final.

```text id="bh4n49"
NewTicketFormModel
→ saisie temporaire

Ticket
→ donnée acceptée
```

La phrase essentielle de ce chapitre est :

> **Un `EditForm` relie un objet C# à plusieurs composants de saisie, suit leur état grâce à un `EditContext`, applique les règles de validation du modèle et n’exécute `OnValidSubmit` que lorsque les données sont valides.**
