1. La plupart des fichiers requis par le jeu (CSS, pages, variables, widget générales) seront chargés grâce, entre-autre, au fichier « Game Model ». Les widgets spécifiques au jeu ne seront envoyés dynamiquement au client uniquement qu’en spécifiant leur existence dans le fichier « wegas-loader.js ». Ce fichier se trouve dans les dossiers « Wegas/Web Pages/wegas-app/js ». Ce fichier contient une variable nommée « CONFIG » qui contient un objet avec une variable « groups ». Cette dernière contient la variable « module » qui contient tous les widgets qui peuvent être appelé. Pour ajouter un widget qui est propre à votre jeu, suivez l’exemple suivant (deux widgets ajoutés) :

    ```js
/**book CYOA**/
'wegas-book': {
    path: 'wegas-book/js/wegas-book-fight.js',
    requires:['wegas-book-fight', 'wegas-book-dice'],
    ix_provides: "Fight"
},                  
'wegas-book-dice': {
     path: 'wegas-book/js/wegas-book-dice.js',
     ix_provides: "Dice"
},
    ```
    La première ligne (‘wegas-book, wegas-book-dice’) est la référence du module contenant le widget à l’objet global « YUI ».
    « Path » indique l’uri du module contenant le widget à ajouter.
    « Requires » est un tableau de référence aux modules utilisé par ce widget.
    « ix_provides » est le nom du widget requis


2. Un widget est un composant d’interface graphique. Il s’agit d’un objet YUI qui permet de découper sont interface en éléments réutilisable.

  La documentation détaillé de YUI sur les widget se trouve à se trouve à cette adresse :
[http://yuilibrary.com/yui/docs/widget/](http://yuilibrary.com/yui/docs/widget/)

  Pour mieux comprendre le fonctionnement des widgets, créons un dé (widget « dice ») pour un jeu nommé « book »
  Les widgets créés pour Wegas héritent du widget de base de YUI. Pour créer un widget,
créez un nouveau fichier « wegas-book-dice.js » puis ajoutez  votre module (qui contiendra votre widget) dans l’objet global « YUI » en écrivant cette ligne :

  ```js
YUI.add( "wegas-book-dice", function ( Y ) {
};
  ```

  La fonction « add » demande deux paramètres : le nom du module auquel on veut ajouter une fonction (votre widget) et cette  fonction. Il est également possible, après la fonction, d’ajouter la version minimum de YUI pour utiliser ce widget ainsi qu’un tableau des éléments requis par le widget (inutile ici car déjà précisé dans le loader).

  Dans la fonction, il généralement écrit en tout premier simplement « "use strict"; ». Cette ligne permet de préciser que chaque erreur doit être relevée par le navigateur. Ceci permet de corriger plus facilement les problèmes qui peuvent survenir lors de la création d’un widget. 
  
  Ensuite, certaine variable globale du module (ou de la fonction) sont précisé. En général, seul deux variables globales sont précisés : La variable « CONTENTBOX » qui permet de simplifié l’accès à l’élément du DOM qui entoure les widgets (la boundingbox deuxième élément DOM existant autour de chaque widget) peut aussi être précisé) et la variable Dice (dans notre cas) qui contiendra le widget du même nom.
Avant de rentrer dans le cœur du widget, il est important de préciser le « namespace » du widget et donc l’endroit où cet élément sera accessible.

  Après cela, il est possible de créer le widget en lui-même et assigné à notre variable « Dice ». Pour cela une méthode « Y.Base.create() » existe et doit être inscrite dans notre élément globale « Dice » Cette méthode prends en paramètre le nom de notre widget (identique au module puisque ce dernier ne contient qu’un widget), le widget parent (Y.Widget) ainsi qu’un tableau de widget dont les attributs (ATTRS) et méthodes seront automatiquement ajouté à celui-ci. Les deux derniers paramètres sont deux objets : les méthodes et les attributs propres à votre nouveau widget que nous détaillerons ci-après.
Votre widget doit maintenant ressembler à ceci :

  ```js
YUI.add( "wegas-book-dice", function ( Y ) {
    "use strict";

    var CONTENTBOX = "contentBox", Dice;

    Dice = Y.Base.create( "wegas-book-dice", Y.Widget, [ Y.WidgetChild, Y.Wegas.Widget, Y.Wegas.persistence.Editable ], {}, {} });

    Y.namespace( "Wegas" ).Dice = Dice;
});
  ```

  Il est maintenant possible de créer le widget en lui-même.


  L’objet contenant les « méthodes » du widget vous laisse le libre choix de ce que vous voulez créer.  5 méthode représentant le cycle de vie d’un widget et hérité de « Y.Widget » sont néanmoins souvent redéfinit. Il s’agit des fonctions « initializer », « renderUI », « bindUI », « syncUI » et « destroy ».
 
  La fonction « init » est appelée automatiquement une seule fois au moment de la création du widget. Il fait office de constructeur du widget.	
Exemple d’appel : `monDe = new Y.Wegas.Dice() ;`

La fonction « renderUI » doit être appelée la première fois qu’il est demandé d’afficher le contenu du widget. Cette fonction demande en paramètre un sélecteur qui lui permet de savoir à quel endroit (nœud) du DOM s’afficher. Ce nœud du DOM sera la « Bounding Box » du widget.	
Exemple d’appel : `monDe.render(‘.maclass’) ;`

La fonction « bindUI » est appelées automatiquement la première fois que l’objet est affiché (fin de la méthode « renderUI »). Il contient toutes les méthodes permettant d’agir sur le widget (surveillance des actions sur les boutons de l’interface par exemple.) 

La fonction « syncUI » n’est pas appelée automatiquement mais peut être appelée à chaque fois qu’un élément du widget doit être synchronisé (modification du contenu ou de l’affichage). Elle est souvent appelée après une action définie dans la fonction bindUI.
Exemple d’appel : `monDe.sync() ;`

Finalement, la fonction « destroy » est appelée automatiquement au moment de la destruction du widget. Elle permet de détruire proprement les fonctions et sous-widgets liés à ce widget.	
Exemple d’appel : `monDe.destroy() ;`

A cela, il est bien sûre possible de créer les méthodes et variables propres à ce widget.


Le deuxième objet, les attributs, est un liste de paramètre comme représenté ci-dessous :

```javascript
ATTRS : {
    min: {
        type: "Integer",
        value: 1
    },
    max: {
        type: "Integer",
        value: 6                
    }
}
```

Ces attributs peuvent être précisés lors de la création du widget. Par exemple en faisant :

`monDe = new Y.Wegas.Dice({
     min :1,
     max :10
});`

C’est également ce qui se passe lorsque ces attributs sont précisés dans l’élément de tpe « Dice » dans le fichier « wegas-book-pages.json de ce jeu. Remarquez que ces attributs peuvent avoir des paramètres comme :
* Un « type » pour n’accepter qu’un seul type de variable
* Une « value » qui sera la valeur par défaut de l’attribut
* Un « validator » qui est une fonction permettant de restreindre les valeurs possibles (par exemple « Y.Lang.isArray » ou une fonction de votre création).


Ci-dessous, un exemple complet du widget « dice », prêt à l’utilisation, est présenté. Ce widget est constitué d’un bouton (Y.Wegas.Button) (possédant un label et une info-bulle (tooltip) personnalisable) et d’éléments DOM permettant d’afficher la valeur résultante du jet de dé. Il est possible d’activer une animation affichants des valeurs d’aléatoire de dé.  Lorsque le dé est jeté, le widget « lance » (fire) un évenement « diceRolling » et lorsque le résultat final affiché (animation finit si elle est activée) est finit, un événement « diceRolled » est lancé. Le bouton permettant de « lancer » le dé est inutilisable pendant que le résultat est en train d’être calculé.

```javascript
YUI.add( "wegas-book-dice", function ( Y ) {
    "use strict";

    var CONTENTBOX = "contentBox", Dice;

    Dice = Y.Base.create( "wegas-book-dice", Y.Widget, [ Y.WidgetChild, Y.Wegas.Widget, Y.Wegas.persistence.Editable ], {
        
        result:0,
        handlers: new Array(),
        rollButton:null,
        isRolling:false,
        
        rollDice: function(when, iteration){
            var cb = this.get(CONTENTBOX), result,
            min = parseInt(this.get("min")), max = parseInt(this.get("max"));
            result = Math.ceil(Math.random()*(max-min+1))+min-1;
            cb.one(".result").setHTML();
            cb.one(".result").append("<p class='result-value-"+result+"'>"+result+"</p>");
            if(this.get("animated").indexOf("true")>-1 && iteration>0){
                Y.later(when, this, Y.bind(this.rollDice, this, when+Math.ceil(when/4), iteration-1));
            }
            else{
                this.result = result;
                this.fire("diceRolled");
                this.isRolling = false;
            }
        },
        
        initializer: function(){
            this.publish("diceRolling", {});
            this.publish("diceRolled", {});
            this.rollButton = new Y.Wegas.Button({
                label:this.get("label"),
                tooltip: this.get("tooltip")
            });
        },
        
        renderUI: function(){
            var cb = this.get(CONTENTBOX);
            cb.append("<div class='wegas-dice'></div>");
            cb.one(".wegas-dice").append("<div class='button'></div>");
            cb.one(".wegas-dice").append("<div class='result'></div>");
            this.rollButton.render(cb.one('.wegas-dice .button'));
        },
        
        bindUI: function(){
            var cb = this.get(CONTENTBOX);
            this.handlers.push(cb.one(".wegas-dice .button").delegate('click', function(){
                if(this.isRolling || this.rollButton.get("disabled")) return;
                this.isRolling = true;
                this.fire("diceRolling");
                this.rollDice(30, 12);
            }, "button", this));
        },
        
        destroy: function(){
            var i;
            for (i=0; i<this.handlers.length;i++) {
                this.handlers[i].detach();
            }
            this.rollButton.destroy();
        }  

    }, {
        ATTRS : {
            min: {
                type: "Integer",
                value: 1
            },
            max: {
                type: "Integer",
                value: 6                
            },
            animated: {
                type : "Boolean",
                value : "false"
            },
            label:{
                type : "String",
                value : "Lancer le dé"
            },
            tooltip:{
                type : "String",
                value : null
            }
        }
    });

    Y.namespace( "Wegas" ).Dice = Dice;
});
```

2. Add the newly created widget to the *wegas-tuto/db/wegas-tuto-pages.json* file: 

  ```js
Todo
  ```