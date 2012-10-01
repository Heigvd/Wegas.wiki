1. Create a *wegas-tuto* folder in the *Web-Pages/* folder of the Wegas project.

2. Create a *wegas-tuto/db/wegas-tuto.css* file.

3. Create a *wegas-tuto/db/wegas-tuto-pages.json* file with the following content:
```json
        [{
            "id": 1,
            "type": "Text",
            "content": "Hello world"
        }]
```

4. Create a new game by sending the following json to [http://localhost:8080/Wegas/rest/GameModel/](http://localhost:8080/Wegas/rest/GameModel/) using *POST* method and *application/json* content-type.
```json
{
    "@class": "GameModel",
    "name": "Book",
    "cssUri":"wegas-tuto/css/wegas-tuto.css",
    "widgetsUri":"wegas-tuto/db/wegas-tuto-pages.json",
    "games": [{
        "@class": "Game",
        "name": "First game",
        "teams": [{
            "@class": "Team",
            "name": "Red",
            "players": [{
                "@class": "Player",
                "name": "Jo"
            }]
        }]
    }],
    "childVariableDescriptors":[{
        "@class":"NumberDescriptor",
        "name":"combatSkill",
        "editorLabel":"Talent de combat",
        "label":"Combat skill",
        "defaultInstance":{
            "@class":"NumberInstance",
            "value":1.0
        },
        "scope":{
            "@class":"TeamScope"
        },
        "minValue":1,
        "maxValue":20
    },{
        "@class":"NumberDescriptor",
        "name":"stamina",
        "editorLabel":"Vigueur",
        "label":"Stamina",
        "defaultInstance":{
            "@class":"NumberInstance",
            "value":1.0
        },
        "scope":{
            "@class":"TeamScope"
        },
        "minValue":1,
        "maxValue":20
    }]
}
```

Ce ficher permet de créer un object com.wegas.core.persistence.GameModel avec les propriétés suivantes:
* **@class** sert à préciser quel est ce fichier.
* **name** est le nom de votre jeu.
* **scriptLibrary** hashmap des scripts globaux utilisé par votre jeu (ici, aucun script n’est utilisé).
* **cssUri** est le chemin relatif permettant d’accéder au CSS de votre jeu.
* **widgetUri** est le chemin relatif permettant d’accéder au fichier « page » (la structure des interfaces) de votre jeu.
* **games** comportes les informations des parties (games), de leurs équipes (teams) et des joueurs (players). Les éléments **name** servent de token (mot-clef permettant, par exemple, de lier un joueur à une partie) et doivent être unique.
* **childVariableDescriptors** Les variables du jeu, il s’agit d’une liste d’objets VariableDescriptor. Les propriétés accessibles dans les classes java relatives (Wegas/source packages/…/persistence/[nom de la variable (descriptor ou instance)].java) ou plus simplement en créant la variable voulu dans l’éditeur puis en exportant le game model par client REST
    * **scope** Le paramètre « scope » doit être présent pour chaque variable. Il indique s’il existera une instance de cette variable pour chaque joueur (‘’@class’’ : ‘’PlayerScope’’), pour chaque équipe (‘’@class’’ : ‘‘TeamScope’’) et pour chaque scénario (‘’@class’’ : ‘’GameScope’’).

6. Go to <http://localhost:8080/Wegas/wegas-editor/view/lobby.html> where you will find your newly created game model. Select it and click on the game to edit it. You can find the player interface on <http://localhost:8080/Wegas/wegas-app/view/lobby.html>.