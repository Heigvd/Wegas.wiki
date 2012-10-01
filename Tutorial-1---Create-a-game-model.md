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

4. Create a new game by sending the following json to *wegaspath*/rest/GameModel/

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
            }]
        }