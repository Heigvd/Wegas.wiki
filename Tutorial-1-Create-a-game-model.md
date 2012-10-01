1. Create a *wegas-tuto* folder in the *Web-Pages/* folder of the Wegas project.

2. Create a *wegas-tuto/db/wegas-tuto.css* file.

3. Create a *wegas-tuto/db/wegas-tuto-pages.json* file with the following content:

        [{
            "id": 1,
            "label": "Main layout",
            "type": "List",
            "cssClass": "layout",
            "children": [{
                    "label":"pageLoader",
                    "type": "PageLoader",
                    "id": "maindisplayarea",
                    "cssClass": "body",
                    "pageId": 2
                }]
            }
        }, {
            "id": 2,
            "type": "Text",
            "content": "Hello world"
        }]

4. Create a new game by sending the following json to [http://localhost:8080/Wegas/rest/GameModel/](http://localhost:8080/Wegas/rest/GameModel/) using *POST* method and *application/json* content-type.

        {
            "@class": "GameModel",
            "id": "999",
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
            }],
        }

6. Go to [http://localhost:8080/Wegas/wegas-editor/view/lobby.html](http://localhost:8080/Wegas/wegas-editor/view/lobby.html) where you will find your newly created game model. Select it and click on the game to edit it. You can find the player interface on [http://localhost:8080/Wegas/wegas-app/view/lobby.html](http://localhost:8080/Wegas/wegas-app/view/lobby.html).