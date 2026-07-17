# Cours 1 — Pourquoi Blazor existe-t-il ?

Avant de toucher au code, nous allons répondre à la question la plus importante :

> Pourquoi Microsoft a-t-il créé Blazor alors qu’il était déjà possible de fabriquer des applications web ?

Pour le comprendre, imaginons que nous devions construire notre application HelpDesk quelques années avant l’apparition de Blazor.

---

## 1. Une application web possède généralement deux côtés

Quand une personne utilise le HelpDesk, elle se trouve devant son navigateur : Chrome, Edge, Firefox ou Safari.

Elle voit une interface avec une liste de tickets, des boutons, un formulaire et peut-être un menu.

Mais toutes les opérations ne se déroulent pas dans son navigateur.

Quand elle demande à consulter ses tickets, il faut probablement contacter un ordinateur distant qui possède l’application, vérifier son identité, interroger une base de données et renvoyer les résultats.

Nous obtenons donc deux côtés :

![Architecture front-end et back-end de l’application HelpDesk](ressources/architecture-front-end-back-end-helpdesk.png)

La partie qui se trouve devant l’utilisateur est généralement appelée le **front-end**.

La partie qui s’exécute sur le serveur est appelée le **back-end**.

Ces deux termes anglais peuvent être traduits simplement ainsi :

```text
Front-end  = la partie visible et interactive de l’application
Back-end   = la partie serveur qui traite et conserve les données
```

Le front-end n’est pas uniquement l’apparence. Il contient aussi le comportement de l’interface : ce qui doit se produire lorsqu’on clique, lorsqu’on saisit un texte ou lorsqu’on sélectionne une option.

Le back-end, de son côté, applique les véritables règles de l’application. Par exemple, il vérifie qu’un utilisateur a le droit de consulter un ticket avant de lui envoyer les informations.

---

## 2. Le développement web traditionnel dans l’écosystème Microsoft

Les développeurs travaillant avec les technologies Microsoft utilisaient déjà depuis longtemps **C# et .NET** pour construire la partie serveur de leurs applications.

Voici un exemple très simplifié de code C# pouvant exister sur le serveur :

```csharp
public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public bool IsClosed { get; set; }
}
```

Cette classe représente un ticket.

Elle indique qu’un ticket possède :

* un identifiant ;
* un titre ;
* une information indiquant s’il est fermé.


La classe `Ticket` décrit donc à quoi ressemble un ticket dans notre programme.

Les développeurs pouvaient utiliser C# pour enregistrer ce ticket dans une base de données, le rechercher, le modifier ou vérifier qui avait le droit de le consulter.

Mais lorsqu’ils voulaient construire une interface très interactive dans le navigateur, ils utilisaient généralement JavaScript ou TypeScript, souvent avec un framework tel que React, Angular ou Vue.

L’architecture ressemblait alors à ceci :

![Architecture web traditionnelle dans l’écosystème Microsoft](ressources/architecture-web-traditionnelle-microsoft.png)

Ce modèle fonctionne très bien et reste extrêmement utilisé. Blazor n’a pas été créé parce que JavaScript ne fonctionnerait pas.

Le problème est plutôt que l’équipe doit travailler dans **deux univers techniques différents**.

---

## 3. Le problème des deux univers

Imaginons que notre modèle de ticket existe côté serveur en C# :

```csharp
public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public bool IsClosed { get; set; }
}
```

L’interface écrite en JavaScript pourrait avoir besoin de sa propre représentation du ticket :

```javascript
function Ticket(id, title, isClosed) {
    this.id = id;
    this.title = title;
    this.isClosed = isClosed;
}
```

Les deux morceaux de code décrivent presque la même chose.

Le premier appartient au monde C# et .NET. Le second appartient au monde JavaScript.

Imaginons maintenant que nous ajoutions une priorité au ticket.

Le développeur modifie le modèle C# :

```csharp
public class Ticket
{
    public int Id { get; set; }

    public string Title { get; set; } = "";

    public bool IsClosed { get; set; }

    public int Priority { get; set; }
}
```

Il faut ensuite penser à modifier la représentation JavaScript :

```javascript
function Ticket(id, title, isClosed, priority) {
    this.id = id;
    this.title = title;
    this.isClosed = isClosed;
    this.priority = priority;
}
```

Ce n’est pas catastrophique, mais cela montre que l’application contient deux représentations du même concept.

Une équipe peut également devoir maîtriser :

![Duplication d’un modèle Ticket entre .NET et TypeScript](ressources/duplication-modeles-dotnet-typescript.png)

**NuGet** est le système utilisé par .NET pour télécharger des bibliothèques.

**npm** joue un rôle comparable dans l’écosystème JavaScript.

Une grande équipe spécialisée peut parfaitement gérer cette séparation. Mais pour une équipe déjà très compétente en C# et .NET, il est naturel de se demander :

> Serait-il possible de construire aussi l’interface interactive avec C# ?

C’est dans ce contexte que Blazor prend tout son sens.

---

## 4. L’idée fondamentale de Blazor

L’idée de Blazor est la suivante :

> Permettre aux développeurs .NET de construire des interfaces web interactives avec C#, Razor, HTML et CSS.

Microsoft présente aujourd’hui Blazor comme un framework permettant de créer des interfaces web interactives avec .NET dans une application ASP.NET Core. ([Microsoft Learn][1])

Le mot **framework** désigne un ensemble organisé d’outils et de règles qui nous aide à construire une application.

Blazor fournit notamment des outils pour :

* afficher des données ;
* réagir aux clics ;
* gérer les champs de saisie ;
* naviguer entre les pages ;
* construire des formulaires ;
* organiser l’interface en composants.

Prenons ce petit exemple :

```razor
<h1>HelpDesk</h1>

<p>@message</p>

<button @onclick="CreateTicket">
    Créer un ticket
</button>

@code {
    private string message = "Aucun ticket créé.";

    private void CreateTicket()
    {
        message = "Le ticket a été créé.";
    }
}
```

![Composition d’une interface Blazor avec Razor, HTML, CSS et C#](ressources/composant-blazor-razor-html-csharp.png)

Même sans connaître toute la syntaxe, tu peux déjà reconnaître deux parties.

La première ressemble à du HTML :

```razor
<h1>HelpDesk</h1>

<p>@message</p>

<button>
    Créer un ticket
</button>
```

Elle décrit ce que l’utilisateur voit.

La seconde est du C# :

```csharp
private string message = "Aucun ticket créé.";

private void CreateTicket()
{
    message = "Le ticket a été créé.";
}
```

Elle décrit l’état et le comportement du composant.

Razor permet de relier les deux.

Lorsque l’utilisateur clique sur le bouton, Blazor appelle la méthode C# `CreateTicket`. La variable `message` change, puis Blazor actualise le paragraphe affiché.

---

# 5. Qu’est-ce que Razor ?

Razor est une syntaxe permettant de mélanger du contenu web et du code C#.

Dans cet exemple :

```razor
<p>@message</p>
```

la balise `<p>` appartient au HTML.

La partie :

```razor
@message
```

demande à Razor d’utiliser la variable C# appelée `message`.

Le caractère `@` sert fréquemment de passage entre le monde du HTML et celui du C#.

Autre exemple :

```razor
@if (ticket.IsClosed)
{
    <p>Ce ticket est fermé.</p>
}
```

Ici, la condition est écrite en C#, tandis que le paragraphe produit est du HTML.

Razor existait avant Blazor. ASP.NET l’utilisait déjà pour fabriquer des pages HTML sur le serveur. Blazor a réutilisé et développé cette syntaxe pour créer des composants interactifs.

Il ne faut donc pas confondre les deux :

```text
Razor
= la syntaxe qui permet de mélanger HTML et C#

Blazor
= le framework qui utilise notamment Razor pour construire
  des interfaces à base de composants
```

---

# 6. Qu’est-ce qu’un composant ?

Blazor construit l’interface à partir de **composants**.

Un composant est une partie autonome et réutilisable de l’interface.

Dans notre HelpDesk, nous pourrions avoir :

![Décomposition de l’application HelpDesk en composants Blazor](ressources/decomposition-composants-helpdesk.png)

Chaque élément peut devenir un composant.

Par exemple, une carte de ticket pourrait ressembler à ceci :

```razor
<article>
    <h2>@Title</h2>
    <p>Priorité : @Priority</p>

    <button @onclick="Close">
        Fermer le ticket
    </button>
</article>

@code {
    private string Title = "Imprimante en panne";

    private string Priority = "Haute";

    private void Close()
    {
        // Nous ajouterons le comportement plus tard.
    }
}
```

Ce composant réunit trois choses.

Il possède d’abord une représentation visuelle :

```razor
<article>
    ...
</article>
```

Il possède ensuite un état :

```csharp
private string Title = "Imprimante en panne";
private string Priority = "Haute";
```

Enfin, il possède un comportement :

```csharp
private void Close()
{
}
```

Cette manière d’organiser les interfaces n’est pas propre à Blazor. React, Angular et Vue utilisent eux aussi des modèles fondés sur des composants.

La différence est que Blazor permet d’écrire le comportement de ces composants en C#.

---

# 7. Blazor ne remplace pas le Web

Il serait tentant de résumer Blazor ainsi :

> Avec Blazor, on n’a plus besoin de HTML, de CSS ou de JavaScript.

Cette affirmation serait fausse.

Blazor utilise toujours les technologies fondamentales du Web.

Le HTML reste responsable de la structure :

```html
<h1>Mes tickets</h1>
<button>Ajouter</button>
```

Le CSS reste responsable de l’apparence :

```css
button {
    background-color: navy;
    color: white;
}
```

Le navigateur reste le programme qui affiche l’interface.

Le protocole HTTP reste utilisé pour communiquer avec le serveur.

JavaScript reste présent dans le fonctionnement interne du navigateur et peut encore être utilisé lorsqu’une fonctionnalité n’est pas directement accessible depuis Blazor.

Blazor ne supprime donc pas le Web. Il fournit une nouvelle façon de **programmer une interface web**.

Nous pourrions le représenter ainsi :

![Blazor s’appuie sur C#, Razor, HTML, CSS, HTTP et parfois JavaScript](ressources/blazor-technologies-web.png)

---

# 8. Pourquoi ne pouvait-on pas simplement exécuter C# dans le navigateur ?

Pour comprendre cette question, il faut revenir au rôle du navigateur.

Les navigateurs ont été conçus pour comprendre les technologies du Web, notamment :

```text
HTML
CSS
JavaScript
```

Le navigateur ne sait pas prendre naturellement un fichier C# comme celui-ci :

```csharp
private void CloseTicket()
{
    ticket.IsClosed = true;
}
```

et l’exécuter directement.

Le code C# a besoin de la plateforme .NET et de son environnement d’exécution.

Nous pouvons déjà retenir cette relation :

```text
C#
= le langage dans lequel le développeur écrit

.NET
= la plateforme qui fournit le moteur et les bibliothèques

Blazor
= le framework web construit sur .NET
```

Pour que du C# puisse fonctionner dans le navigateur, il fallait trouver un moyen d’y faire fonctionner un environnement .NET.

C’est là que **WebAssembly** intervient.

---

# 9. Le rôle de WebAssembly

WebAssembly est une technologie standard prise en charge par les navigateurs modernes.

Elle fournit une forme d’instructions binaires que le navigateur peut exécuter dans un environnement contrôlé.

Elle ne permet pas uniquement d’utiliser C#. Des technologies écrites dans différents langages peuvent cibler WebAssembly.

Dans le cas de Blazor WebAssembly, Microsoft a adapté le runtime .NET pour qu’il puisse fonctionner dans le navigateur.

Le schéma général devient :

![Exécution du code C# dans le navigateur grâce à WebAssembly](ressources/execution-csharp-webassembly-navigateur.png)

Le **runtime** est le moteur chargé d’exécuter le programme.

Nous étudierons WebAssembly beaucoup plus en détail dans un prochain cours. Pour le moment, il suffit de comprendre son rôle :

> WebAssembly a rendu possible l’exécution d’un environnement .NET dans le navigateur, ce qui permet à Blazor d’y exécuter du code C#.

Le premier projet public Blazor a d’ailleurs été présenté en février 2018 comme une expérience permettant de construire des interfaces web avec C#, Razor et HTML, exécutées dans le navigateur grâce à WebAssembly. ([Microsoft for Developers][2])

---

# 10. Blazor a ensuite appris à fonctionner sur le serveur

L’histoire ne s’arrête pas à WebAssembly.

Microsoft s’est rendu compte que le modèle de composants Blazor pouvait être utile même sans exécuter le code C# directement dans le navigateur.

Une autre possibilité a donc été développée :

```text
Le composant s’affiche dans le navigateur
mais son code C# s’exécute sur le serveur.
```

Dans ce modèle, lorsqu’un utilisateur clique sur un bouton, l’information est envoyée au serveur. Le serveur exécute la méthode C#, calcule la modification de l’interface et renvoie cette modification au navigateur.

```text
Utilisateur clique sur « Fermer »
              ↓
Le navigateur transmet le clic
              ↓
Le serveur exécute CloseTicket()
              ↓
Le serveur calcule le nouvel affichage
              ↓
Le navigateur actualise l’écran
```

Cette approche est devenue Blazor Server.

Le modèle serveur a été expérimenté dès 2018, puis intégré officiellement à ASP.NET Core 3.0 en 2019. Blazor WebAssembly a ensuite obtenu son support de production en mai 2020. ([Microsoft for Developers][3])

Nous obtenions alors deux grandes possibilités :

![Comparaison entre Blazor Server, Blazor WebAssembly et Blazor Web App](ressources/comparaison-blazor-server-webassembly.png)

Le point remarquable est que la façon d’écrire le composant reste très proche dans les deux cas.

---

# 11. Pourquoi existe-t-il plusieurs modes ?

Chaque façon d’exécuter Blazor possède des avantages et des contraintes.

Avec Blazor Server, le navigateur télécharge relativement peu de code, mais les interactions dépendent d’une connexion avec le serveur.

Avec Blazor WebAssembly, une partie plus importante de l’application doit être téléchargée, mais les interactions locales peuvent ensuite être exécutées directement dans le navigateur.

Il n’existe donc pas un mode parfait dans toutes les situations.

Prenons deux parties différentes de notre HelpDesk.

Le tableau de bord d’administration consulte continuellement des données sensibles et des services internes. Il pourrait être intéressant de conserver son exécution sur le serveur.

À l’inverse, un éditeur de brouillon qui compte les caractères et applique des filtres locaux pourrait fonctionner efficacement dans le navigateur.

Microsoft a donc progressivement unifié les différents modèles. Avec .NET 8, arrivé en 2023, la Blazor Web App a permis de combiner le rendu serveur, l’interactivité serveur et l’interactivité WebAssembly dans une même architecture, voire sur une même page. ([Microsoft for Developers][4])

C’est l’origine de ce que ton cursus appelle probablement l’**approche hybride** ou mixte.

Nous n’allons pas encore étudier ces modes en détail. Il est simplement important de comprendre qu’ils ne sont pas apparus arbitrairement.

Ils correspondent à plusieurs réponses possibles à cette question :

> Où devons-nous exécuter le composant : sur le serveur ou dans le navigateur ?

---

# 12. Blazor aujourd’hui

Aujourd’hui, Blazor peut être décrit ainsi :

> Blazor est un framework web de la plateforme .NET qui permet de construire des interfaces avec des composants Razor écrits en HTML, CSS et C#.

Ces composants peuvent fonctionner de plusieurs façons :

```text
Sur le serveur, uniquement pour produire du HTML

Sur le serveur, avec une interactivité maintenue à distance

Dans le navigateur, grâce à WebAssembly

Selon une stratégie automatique combinant serveur et navigateur
```

La documentation Microsoft présente actuellement Blazor comme un framework de composants web pouvant être hébergés côté serveur, exécutés côté navigateur avec un runtime .NET WebAssembly ou intégrés à des applications natives avec Blazor Hybrid. ([Microsoft Learn][1])

---

# 13. Où se place chaque technologie ?

Voici la carte mentale à retenir.

![Place de C#, .NET, ASP.NET Core, Blazor, Razor et WebAssembly](ressources/pile-technologique-blazor.png)

Relisons cette carte lentement.

**C#** est le langage. C’est ce que nous écrivons.

**.NET** est la plateforme qui permet d’exécuter le code C# et qui fournit de nombreuses bibliothèques.

**ASP.NET Core** est la partie de .NET spécialisée dans les applications web.

**Blazor** appartient à ASP.NET Core et sert principalement à construire des interfaces web avec des composants.

**Razor** est la syntaxe qui permet de placer du C# dans du contenu HTML.

**WebAssembly** est une technologie du navigateur qui permet notamment à un runtime .NET de fonctionner côté client.

---

# 14. Ce que Blazor cherche réellement à apporter

Blazor ne cherche pas simplement à remplacer un langage par un autre.

Il cherche surtout à proposer aux développeurs .NET un modèle cohérent pour construire toute une application.

Une équipe peut utiliser :

```text
C# pour les composants
C# pour la logique métier
C# pour les API
C# pour les services
C# pour les tests
.NET pour les bibliothèques
ASP.NET Core pour le serveur
```

Cela peut faciliter :

* le partage de certaines compétences ;
* la réutilisation de certains modèles ;
* l’utilisation des mêmes outils ;
* l’intégration avec l’écosystème .NET ;
* la maintenance par une équipe déjà spécialisée en C#.

Mais il faut éviter une conclusion excessive.

Un bon développeur Blazor doit toujours comprendre :

* le navigateur ;
* le serveur ;
* HTML ;
* CSS ;
* HTTP ;
* la sécurité web ;
* parfois JavaScript.

Blazor permet d’écrire davantage de C#, mais il ne dispense pas de comprendre le Web.

---

# 15. Résumé du chapitre

Nous étions partis d’une application traditionnellement divisée en deux mondes :

![Synthèse des apports de Blazor dans l’écosystème .NET](ressources/apport-blazor-ecosysteme-dotnet.png)

Cette organisation fonctionne, mais elle demande à l’équipe de maîtriser plusieurs écosystèmes.

Blazor a été créé pour offrir aux développeurs .NET une autre possibilité : construire l’interface web interactive à partir de composants écrits avec Razor, HTML, CSS et C#.

WebAssembly a permis à .NET de fonctionner dans le navigateur. Microsoft a ensuite développé une autre méthode permettant d’exécuter les composants sur le serveur. Ces deux chemins expliquent pourquoi Blazor propose aujourd’hui plusieurs modes de rendu.

La phrase essentielle de ce premier cours est donc :

> **Blazor est un framework .NET qui permet de créer des interfaces web interactives avec des composants Razor et du C#, en exécutant ces composants sur le serveur, dans le navigateur ou selon une combinaison des deux.**

## Vérification de compréhension

Essaie maintenant de répondre avec tes propres mots à cette question :

> **Quel problème Blazor cherche-t-il à résoudre pour une équipe qui utilise déjà C# et .NET ?**

[1]: https://learn.microsoft.com/en-us/aspnet/core/blazor/?view=aspnetcore-10.0&utm_source=chatgpt.com "ASP.NET Core Blazor"
[2]: https://devblogs.microsoft.com/dotnet/blazor-experimental-project/?utm_source=chatgpt.com "A new experiment: Browser-based web apps with .NET ..."
[3]: https://devblogs.microsoft.com/dotnet/blazor-0-6-0-experimental-release-now-available/?utm_source=chatgpt.com "Blazor 0.6.0 experimental release now available - .NET Blog"
[4]: https://devblogs.microsoft.com/dotnet/announcing-asp-net-core-in-dotnet-8/?utm_source=chatgpt.com "Announcing ASP.NET Core in .NET 8"
