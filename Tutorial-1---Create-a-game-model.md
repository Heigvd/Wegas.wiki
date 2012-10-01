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
            }]
        }



6. Create the variables to be used in your game by posting the following to [http://localhost:8080/Wegas/rest/GameModel/999/VariableDescriptor](http://localhost:8080/Wegas/rest/GameModel/999/VariableDescriptor)

6. Go to [http://localhost:8080/Wegas/wegas-editor/view/lobby.html](http://localhost:8080/Wegas/wegas-editor/view/lobby.html) where you will find your newly created game model. Select it and click on the game to edit it. You can find the player interface on [http://localhost:8080/Wegas/wegas-app/view/lobby.html](http://localhost:8080/Wegas/wegas-app/view/lobby.html).