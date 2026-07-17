# Cours 2 — Comment fonctionne réellement une application web ?

Dans le chapitre précédent, nous avons vu pourquoi Blazor existe : il permet aux développeurs .NET de construire des interfaces web interactives avec C#, tout en utilisant les technologies habituelles du Web.

Mais pour comprendre Blazor, il faut maintenant comprendre le terrain sur lequel il fonctionne.

Nous allons donc partir d’une action très simple :

> Tu ouvres ton navigateur et tu tapes l’adresse du HelpDesk.

Par exemple :

```text
https://helpdesk.entreprise.com/tickets
```

À première vue, tu vois seulement une page qui apparaît. Pourtant, plusieurs opérations ont lieu en quelques fractions de seconde.

Nous allons suivre ce trajet étape par étape.

---

## 1. Le navigateur : la porte d’entrée de l’utilisateur

Le navigateur est le logiciel que l’utilisateur emploie pour accéder aux applications web.

Il peut s’agir de :

```text
Google Chrome
Microsoft Edge
Mozilla Firefox
Safari
```

Le navigateur joue plusieurs rôles à la fois.

Il permet d’abord à l’utilisateur d’indiquer l’adresse qu’il souhaite visiter. Ensuite, il contacte le serveur correspondant. Il reçoit des fichiers et des données, puis il transforme ces informations en une page visible et interactive.

Autrement dit, le navigateur ne reçoit généralement pas une image toute faite de la page.

Il reçoit plutôt des instructions telles que :

```html
<h1>Mes tickets</h1>

<button>Créer un ticket</button>
```

Puis il comprend :

> Je dois afficher un grand titre contenant “Mes tickets”, puis un bouton portant le texte “Créer un ticket”.

Le navigateur est donc à la fois :

* un outil de communication avec le serveur ;
* un interprète des technologies web ;
* un moteur d’affichage ;
* un environnement d’exécution pour le code client.

Le mot **client** est important.

Dans une communication informatique, on appelle généralement **client** le programme qui demande quelque chose.

Ici :

```text
Le navigateur demande une page
```

Il joue donc le rôle de client.

---

## 2. Qu’est-ce qu’une adresse web ?

Reprenons notre adresse :

```text
https://helpdesk.entreprise.com/tickets
```

Une adresse de ce type est appelée une **URL**.

URL signifie :

```text
Uniform Resource Locator
```

On peut traduire cela par :

> adresse permettant de localiser une ressource.

Une ressource peut être :

* une page ;
* une image ;
* un fichier ;
* une vidéo ;
* des données ;
* une action proposée par une API.

Décomposons l’adresse.

```text
https://helpdesk.entreprise.com/tickets
│       │                       │
│       │                       └── chemin
│       └── nom de domaine
└── protocole
```

### Le protocole

La première partie est :

```text
https
```

Un **protocole** est un ensemble de règles de communication.

Quand deux personnes parlent, elles doivent utiliser une langue et respecter certaines conventions. En informatique, deux programmes ont également besoin de règles communes.

HTTP est le protocole principal utilisé pour les échanges sur le Web.

HTTPS est sa version sécurisée.

La lettre `S` signifie :

```text
Secure
```

Avec HTTPS, les informations échangées entre le navigateur et le serveur sont chiffrées.

Le **chiffrement** consiste à transformer les informations afin qu’une personne interceptant la communication ne puisse pas les lire facilement.

Sans chiffrement, une communication pourrait ressembler à une carte postale : le contenu est visible pendant son transport.

Avec HTTPS, elle ressemble davantage à une enveloppe fermée dont seuls le navigateur et le serveur savent interpréter le contenu.

---

### Le nom de domaine

La partie suivante est :

```text
helpdesk.entreprise.com
```

Il s’agit du **nom de domaine**.

Ce nom permet d’identifier le serveur ou le service que l’on souhaite contacter.

Les ordinateurs ne communiquent pas réellement en utilisant uniquement des noms comme :

```text
helpdesk.entreprise.com
```

Ils utilisent des adresses numériques appelées **adresses IP**.

Une adresse IP peut ressembler à ceci :

```text
192.0.2.25
```

Le nom de domaine est donc une forme plus facile à mémoriser pour les humains.

Un système appelé **DNS** permet de traduire le nom de domaine en adresse IP.

DNS signifie :

```text
Domain Name System
```

On peut le comparer à un annuaire téléphonique.

Tu connais le nom :

```text
helpdesk.entreprise.com
```

Le DNS retrouve l’adresse numérique correspondante :

```text
192.0.2.25
```

Le navigateur peut alors contacter la bonne machine.

Le fonctionnement simplifié est donc :

```text
Navigateur :
« Quelle est l’adresse de helpdesk.entreprise.com ? »

DNS :
« Son adresse est 192.0.2.25. »
```

---

### Le chemin

La dernière partie est :

```text
/tickets
```

Il s’agit du **chemin** de la ressource demandée.

Le nom de domaine identifie l’application ou le serveur général.

Le chemin indique ce que l’utilisateur souhaite consulter dans cette application.

Par exemple :

```text
/                    Page d’accueil
/tickets             Liste des tickets
/tickets/15          Ticket numéro 15
/users               Liste des utilisateurs
/settings            Paramètres
```

Une adresse complète peut donc être comprise ainsi :

```text
https://helpdesk.entreprise.com/tickets
```

Le navigateur dit approximativement :

> Je souhaite contacter de manière sécurisée l’application située sur `helpdesk.entreprise.com` et lui demander la ressource `/tickets`.

![Analyse d’une URL, résolution DNS et connexion au serveur](ressources/navigation-url-dns.png)

---

## 3. La requête HTTP

Après avoir trouvé le serveur, le navigateur lui envoie une **requête HTTP**.

Une requête est un message contenant une demande.

Pour consulter la liste des tickets, cette requête pourrait être représentée ainsi :

```http
GET /tickets
```

Le mot `GET` indique le type d’action souhaitée.

Dans ce cas, `GET` signifie approximativement :

> Donne-moi cette ressource.

Le navigateur ajoute également d’autres informations.

Une requête réelle contient notamment des **en-têtes**, appelés headers en anglais.

Ces en-têtes peuvent indiquer :

* le type de navigateur ;
* les langues préférées ;
* les formats acceptés ;
* les cookies disponibles ;
* des informations d’authentification.

Exemple simplifié :

```http
GET /tickets HTTP/1.1
Host: helpdesk.entreprise.com
Accept-Language: fr
Cookie: session=abc123
```

Ne cherche pas encore à mémoriser cette syntaxe.

Il faut seulement comprendre qu’une requête ne contient pas uniquement l’adresse. Elle peut également transmettre un contexte au serveur.

Dans cet exemple, le navigateur dit :

> Je demande `/tickets`, je préfère une réponse en français et je possède un cookie de session.

---

## 4. Qu’est-ce qu’un cookie ?

Un cookie est une petite information que le serveur demande au navigateur de conserver.

Supposons que tu te connectes au HelpDesk avec ton nom et ton mot de passe.

Une fois ton identité vérifiée, le serveur peut envoyer au navigateur une information de session :

```text
session=abc123
```

Le navigateur la conserve.

Lors des requêtes suivantes, il la renvoie automatiquement au serveur.

![Requête HTTP et cycle d’un cookie de session](ressources/requete-http-cookie-session.png)

Le serveur peut alors retrouver l’utilisateur associé à cette session.

Il faut éviter une mauvaise interprétation :

> Un cookie n’est pas forcément un outil publicitaire.

Un cookie est simplement un mécanisme de stockage utilisé par le navigateur. Il peut servir à de nombreux besoins :

* maintenir une connexion ;
* conserver une préférence de langue ;
* mémoriser un panier ;
* enregistrer certains choix de l’utilisateur.

Nous approfondirons la sécurité des cookies dans un chapitre ultérieur.

---

## 5. Le serveur reçoit la demande

La requête arrive maintenant sur la machine qui héberge le HelpDesk.

Sur cette machine fonctionne un programme serveur.

Dans notre cas, ce programme pourrait être une application :

```text
ASP.NET Core
```

ASP.NET Core est le framework web de .NET.

Son rôle est notamment de :

* recevoir les requêtes HTTP ;
* déterminer quelle partie du programme doit répondre ;
* vérifier les droits de l’utilisateur ;
* exécuter la logique nécessaire ;
* produire une réponse.

Le trajet devient :

```text
Navigateur
    ↓ requête HTTP
Serveur ASP.NET Core
```

Le serveur examine la demande :

```http
GET /tickets
```

Il doit maintenant comprendre quelle partie du programme correspond à `/tickets`.

Cette opération est appelée le **routage**.

---

## 6. Le routage

Le routage consiste à associer une adresse à une partie de l’application.

Dans Blazor, une page peut contenir :

```razor
@page "/tickets"
```

Cette ligne signifie :

> Ce composant doit être utilisé lorsque l’utilisateur visite l’adresse `/tickets`.

Un autre composant pourrait contenir :

```razor
@page "/tickets/{id:int}"
```

Il pourrait répondre à des adresses comme :

```text
/tickets/15
/tickets/24
/tickets/128
```

Le nombre représente alors l’identifiant d’un ticket précis.

Dans une API ASP.NET Core, on pourrait aussi trouver :

```csharp
app.MapGet("/api/tickets", ...);
```

Cela signifie :

> Lorsque le serveur reçoit une requête GET vers `/api/tickets`, il doit exécuter le code associé.

Le routage est donc une sorte de standard téléphonique.

![Routage des adresses vers une page Blazor ou un endpoint API](ressources/routage-pages-api.png)

Le mot **endpoint** désigne un point d’entrée accessible par une adresse.

Par exemple :

```text
GET /api/tickets
```

est un endpoint permettant de lire les tickets.

---

## 7. Le serveur exécute la logique

Le serveur sait maintenant quelle partie de l’application doit traiter la demande.

Il peut devoir effectuer plusieurs opérations.

Prenons la demande :

```text
Afficher les tickets de l’utilisateur connecté.
```

Le serveur pourrait suivre ce raisonnement :

![Traitement d’une requête par le serveur et accès aux données](ressources/logique-serveur-acces-donnees.png)

Le serveur ne doit pas simplement faire confiance à ce que demande le navigateur.

Supposons que l’utilisateur demande :

```text
/tickets/500
```

Le serveur doit vérifier :

> Cet utilisateur a-t-il réellement le droit de consulter le ticket 500 ?

Cette vérification doit être réalisée côté serveur.

Pourquoi ?

Parce que tout ce qui vient du navigateur peut être modifié par l’utilisateur.

Même si un bouton n’est pas visible à l’écran, un utilisateur expérimenté peut fabriquer manuellement une requête HTTP.

Le navigateur n’est donc jamais considéré comme une autorité de confiance.

Le serveur doit appliquer les règles importantes.

---

## 8. La base de données

Le serveur a souvent besoin de données persistantes.

Le mot **persistant** signifie que les informations restent disponibles après l’arrêt ou le redémarrage de l’application.

Si nous créons simplement une liste en mémoire :

```csharp
var tickets = new List<Ticket>();
```

les données disparaissent généralement lorsque le programme s’arrête.

Une base de données permet de conserver les informations plus durablement.

Elle peut contenir des tables telles que :

```text
Users
Tickets
Comments
Attachments
```

Une table peut être imaginée comme un tableau organisé.

Par exemple, la table `Tickets` pourrait contenir :

| Id | Title               | Status     | OwnerId |
| -: | ------------------- | ---------- | ------: |
|  1 | Imprimante bloquée  | New        |      15 |
|  2 | Mot de passe oublié | Closed     |      22 |
|  3 | Écran noir          | InProgress |      15 |

Le serveur peut envoyer une demande à la base de données :

> Donne-moi tous les tickets dont `OwnerId` vaut 15.

La base renvoie les résultats.

```text
Navigateur
    ↓
Serveur
    ↓
Base de données
    ↑
Serveur
    ↑
Navigateur
```

Le navigateur ne doit généralement pas accéder directement à la base de données.

Le serveur joue le rôle d’intermédiaire sécurisé.

---

## 9. La réponse HTTP

Une fois le traitement terminé, le serveur envoie une **réponse HTTP**.

La réponse contient notamment un **code de statut**.

Ce code indique le résultat général de l’opération.

Voici quelques exemples importants.

```text
200 OK
```

La demande a réussi.

```text
404 Not Found
```

La ressource demandée n’existe pas.

```text
401 Unauthorized
```

L’utilisateur doit s’authentifier.

Le nom anglais est parfois trompeur : `401` signifie généralement que l’utilisateur n’est pas correctement authentifié.

```text
403 Forbidden
```

L’utilisateur est identifié, mais il n’a pas le droit d’effectuer cette action.

```text
500 Internal Server Error
```

Une erreur inattendue s’est produite sur le serveur.

Une réponse simplifiée pourrait ressembler à ceci :

```http
HTTP/1.1 200 OK
Content-Type: text/html

<h1>Mes tickets</h1>
<p>Imprimante bloquée</p>
```

Le serveur indique :

> La demande a réussi, et le contenu envoyé est du HTML.

---

## 10. Le type de contenu

Le serveur peut envoyer différents types de réponses.

Il ne renvoie pas toujours une page HTML.

Il peut envoyer :

* du HTML ;
* du JSON ;
* une image ;
* un fichier PDF ;
* du CSS ;
* du JavaScript ;
* un fichier WebAssembly.

Le serveur utilise généralement un en-tête nommé :

```text
Content-Type
```

pour indiquer la nature du contenu.

Exemples :

```text
text/html
```

Le contenu est du HTML.

```text
application/json
```

Le contenu est du JSON.

```text
text/css
```

Le contenu est une feuille de style CSS.

```text
application/wasm
```

Le contenu est un fichier WebAssembly.

Le navigateur doit connaître le type de contenu afin de savoir comment le traiter.

![Réponse HTTP, codes de statut et types de contenu](ressources/reponse-http-content-type.png)

---

## 11. HTML : la structure de la page

Supposons que le serveur renvoie :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <title>HelpDesk</title>
</head>
<body>
    <h1>Mes tickets</h1>

    <ul>
        <li>Imprimante bloquée</li>
        <li>Mot de passe oublié</li>
    </ul>

    <button>Créer un ticket</button>
</body>
</html>
```

Le HTML décrit la structure de la page.

Il contient des **balises**.

Une balise indique la nature d’un élément.

Par exemple :

```html
<h1>Mes tickets</h1>
```

`h1` signifie qu’il s’agit d’un titre principal.

```html
<p>Bienvenue</p>
```

`p` signifie paragraphe.

```html
<button>Créer</button>
```

`button` représente un bouton.

```html
<ul>
    <li>Ticket 1</li>
    <li>Ticket 2</li>
</ul>
```

`ul` représente une liste non ordonnée, et `li` un élément de cette liste.

Le navigateur lit ces balises et construit une représentation interne de la page.

---

## 12. Le DOM

Cette représentation interne s’appelle le **DOM**.

DOM signifie :

```text
Document Object Model
```

On peut le traduire par :

> modèle objet du document.

Le navigateur transforme le HTML en une structure d’objets organisée comme un arbre.

Avec ce HTML :

```html
<body>
    <h1>Mes tickets</h1>

    <ul>
        <li>Ticket 1</li>
        <li>Ticket 2</li>
    </ul>
</body>
```

le navigateur construit mentalement quelque chose comme :

![Transformation du HTML en DOM et application des styles CSS](ressources/html-dom-css.png)

Pourquoi cette structure est-elle importante ?

Parce qu’une application interactive doit pouvoir modifier certains éléments sans reconstruire toute la page.

Par exemple, après la création d’un ticket, elle peut ajouter un nouvel élément à la liste.

```text
Avant :
Ticket 1
Ticket 2

Après :
Ticket 1
Ticket 2
Ticket 3
```

Le navigateur peut modifier le DOM afin d’ajouter uniquement le nouvel élément.

Blazor travaille avec cette idée : lorsque l’état d’un composant change, il détermine les modifications nécessaires dans l’interface.

---

## 13. CSS : l’apparence

Le HTML indique ce que sont les éléments.

Le CSS indique à quoi ils ressemblent.

Prenons ce HTML :

```html
<button class="primary-button">
    Créer un ticket
</button>
```

Nous pouvons ajouter du CSS :

```css
.primary-button {
    background-color: navy;
    color: white;
    padding: 10px;
    border-radius: 6px;
}
```

Le navigateur comprend alors que le bouton doit avoir :

* un fond bleu foncé ;
* un texte blanc ;
* un espace intérieur ;
* des angles arrondis.

Le CSS ne change pas la nature du bouton.

Il change son apparence.

Nous pouvons résumer ainsi :

```text
HTML
= qu’est-ce que l’élément ?

CSS
= à quoi ressemble-t-il ?
```

Une application Blazor continue d’utiliser pleinement HTML et CSS.

---

## 14. JavaScript : le comportement traditionnel dans le navigateur

Historiquement, JavaScript est le langage principal utilisé pour programmer le comportement dans un navigateur.

Par exemple :

```html
<button id="createButton">
    Créer un ticket
</button>

<p id="message"></p>
```

Puis en JavaScript :

```javascript
const button = document.getElementById("createButton");
const message = document.getElementById("message");

button.addEventListener("click", function () {
    message.textContent = "Le ticket a été créé.";
});
```

Le code dit :

> Lorsque l’utilisateur clique sur le bouton, modifie le texte du paragraphe.

JavaScript peut donc :

* détecter des événements ;
* modifier le DOM ;
* effectuer des calculs ;
* appeler un serveur ;
* stocker certaines informations dans le navigateur.

Blazor permet d’exprimer une grande partie de ce comportement en C#.

Par exemple :

```razor
<button @onclick="CreateTicket">
    Créer un ticket
</button>

<p>@message</p>

@code {
    private string message = "";

    private void CreateTicket()
    {
        message = "Le ticket a été créé.";
    }
}
```

Le résultat visible peut être comparable.

La différence est que le comportement est écrit en C# et géré par Blazor.

![Comparaison du comportement interactif en JavaScript et avec Blazor](ressources/comportement-javascript-blazor.png)

---

## 15. Page statique et page interactive

Il faut maintenant distinguer deux concepts.

Une page peut être **statique**.

Cela signifie que le serveur produit du HTML, le navigateur l’affiche, mais aucune logique particulière ne réagit ensuite aux actions de l’utilisateur.

Par exemple :

```html
<h1>Horaires du HelpDesk</h1>
<p>Du lundi au vendredi, de 8 h à 18 h.</p>
```

Cette page n’a pas besoin de bouton, de formulaire ou de mise à jour dynamique.

Elle peut simplement être affichée.

À l’inverse, une page est **interactive** lorsqu’elle réagit aux actions de l’utilisateur.

Par exemple :

![Différence entre une page statique et une page interactive](ressources/page-statique-interactive.png)

Dans Blazor, l’interactivité peut être gérée de plusieurs manières.

Le code C# peut s’exécuter :

* sur le serveur ;
* dans le navigateur ;
* selon un choix automatique.

Mais quel que soit le mode, l’utilisateur voit une interface dans son navigateur.

---

## 16. Le navigateur et le serveur peuvent communiquer plusieurs fois

Une erreur fréquente consiste à imaginer le fonctionnement ainsi :

```text
Le navigateur demande une page
Le serveur répond
La communication est terminée
```

Cela peut être vrai pour une page très simple, mais une application moderne communique souvent plusieurs fois avec le serveur.

Prenons le HelpDesk.

Au premier chargement :

```text
Navigateur → demande la page
Serveur → envoie la page
```

Ensuite, l’utilisateur cherche un ticket :

```text
Navigateur → demande les tickets contenant “imprimante”
Serveur → envoie les résultats
```

Puis il crée un ticket :

```text
Navigateur → envoie les informations du formulaire
Serveur → enregistre le ticket
Serveur → confirme la création
```

Enfin, l’application télécharge une pièce jointe :

```text
Navigateur → demande le fichier
Serveur → envoie le fichier
```

Une application web est donc souvent une conversation continue.

```text
Navigateur ↔ serveur
```

---

## 17. Une API

Lorsque le navigateur demande des données plutôt qu’une page HTML complète, il communique souvent avec une **API**.

API signifie :

```text
Application Programming Interface
```

Une API est une interface destinée à la communication entre programmes.

Imaginons l’adresse suivante :

```text
https://helpdesk.entreprise.com/api/tickets
```

Le navigateur peut envoyer :

```http
GET /api/tickets
```

Le serveur renvoie alors du JSON :

```json
[
  {
    "id": 1,
    "title": "Imprimante bloquée",
    "status": "New"
  },
  {
    "id": 2,
    "title": "Mot de passe oublié",
    "status": "Closed"
  }
]
```

JSON signifie :

```text
JavaScript Object Notation
```

Malgré son nom, JSON est utilisé par de très nombreux langages, notamment C#.

C’est un format texte permettant de représenter des données.

Le navigateur reçoit les données, puis l’application les affiche.

![Récupération de données JSON au moyen d’une API](ressources/api-json-interface.png)

La frontière n’est pas absolue, mais cette distinction est utile pour commencer.

---

## 18. Application web traditionnelle avec rechargement complet

Les premières applications web fonctionnaient souvent ainsi :

```text
1. L’utilisateur clique sur un lien
2. Le navigateur demande une nouvelle page
3. Le serveur reconstruit toute la page
4. Le navigateur remplace l’ancienne page
```

Par exemple, lorsque l’utilisateur cliquait sur « Page 2 », toute la page était rechargée.

```text
Page 1
   ↓ clic
Nouvelle requête HTTP
   ↓
Page 2 complète
```

Ce fonctionnement reste valable et peut être parfaitement adapté à certains sites.

---

## 19. Application web interactive moderne

Une application web moderne évite souvent de recharger toute la page pour chaque petite action.

Elle peut demander uniquement les données nécessaires, puis modifier une partie de l’écran.

Par exemple :

```text
L’utilisateur ferme un ticket
        ↓
Le navigateur envoie l’identifiant au serveur
        ↓
Le serveur met à jour le ticket
        ↓
Le navigateur modifie uniquement la ligne correspondante
```

L’impression donnée à l’utilisateur est plus proche de celle d’une application installée sur son ordinateur.

C’est ce type d’expérience que Blazor permet de construire avec ses composants.

---

## 20. Qu’est-ce que l’état ?

Une application interactive doit conserver des informations sur sa situation actuelle.

On appelle cela l’**état**.

Dans un compteur :

```csharp
private int count = 3;
```

la valeur `3` fait partie de l’état du composant.

Dans un formulaire :

```csharp
private string title = "Imprimante bloquée";
```

le texte saisi fait partie de l’état.

Dans une liste de tickets :

```csharp
private List<Ticket> tickets = new();
```

la liste actuelle fait partie de l’état.

L’état peut être conservé à différents endroits :

* dans le composant ;
* sur le serveur ;
* dans le navigateur ;
* dans une base de données ;
* dans l’adresse URL ;
* dans un cookie ;
* dans un stockage local.

La question :

> Où se trouve l’état ?

est centrale pour comprendre les différents modes de Blazor.

Avec Interactive Server, une grande partie de l’état du composant est conservée sur le serveur.

Avec Interactive WebAssembly, l’état du composant se trouve dans le navigateur.

![Emplacement de l’état en Interactive Server et Interactive WebAssembly](ressources/emplacement-etat-blazor.png)

Nous y reviendrons en détail plus tard.

---

## 21. Le trajet complet d’une page HelpDesk

Reprenons maintenant tout le scénario.

Tu saisis :

```text
https://helpdesk.entreprise.com/tickets
```

Le navigateur commence par analyser l’adresse.

Il comprend :

```text
Protocole : HTTPS
Serveur : helpdesk.entreprise.com
Chemin : /tickets
```

Il utilise le DNS pour trouver l’adresse IP du serveur.

Ensuite, il ouvre une connexion sécurisée et envoie une requête HTTP :

```http
GET /tickets
```

Le serveur ASP.NET Core reçoit la requête.

Le routage associe `/tickets` à la page ou au composant correspondant.

Le serveur peut vérifier le cookie de connexion.

Il interroge éventuellement la base de données.

Il produit une réponse contenant :

* du HTML ;
* du CSS ;
* du JavaScript ;
* des fichiers Blazor ;
* ou des données JSON.

Le navigateur reçoit les fichiers.

Il construit le DOM à partir du HTML.

Il applique les styles CSS.

Il démarre le code nécessaire à l’interactivité.

Enfin, il affiche la page.

![Trajet complet d’une page HelpDesk, de l’URL à l’affichage](ressources/trajet-complet-page-helpdesk.png)

---

# Ce qu’il faut retenir

Une application web implique au minimum un navigateur et généralement un serveur.

Le navigateur est le client : il demande des ressources, reçoit des réponses et affiche l’interface.

Le serveur reçoit les requêtes, applique les règles métier, accède aux données et construit les réponses.

HTTP est le protocole utilisé pour leurs échanges.

Une URL indique :

* le protocole ;
* le serveur ;
* le chemin demandé.

Le HTML décrit la structure de la page.

Le CSS décrit son apparence.

JavaScript est le langage traditionnellement utilisé pour programmer le comportement dans le navigateur.

Blazor permet d’écrire une grande partie de ce comportement avec C#.

Le DOM est la représentation interne de la page que le navigateur peut modifier.

Une page statique affiche principalement du contenu.

Une page interactive réagit aux actions de l’utilisateur et met à jour son état.

La phrase essentielle de ce chapitre est :

> **Une application web est une conversation entre un navigateur et un serveur : le navigateur demande des ressources ou des actions, le serveur traite ces demandes, puis le navigateur transforme les réponses en une interface visible et interactive.**

Le prochain chapitre sera consacré aux fondations techniques de Blazor : **C#, .NET, ASP.NET Core, Razor et le rôle précis de chacun**.
