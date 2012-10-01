1. Create a *wegas-test* folder in the *Web-Pages/* folder. 

2. Create a *wegas-test/db/wegas-tuto-pages.json* file with the following content:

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

3. Create a new game by sending the following json to *wegaspath*/rest/GameModel/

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

2. 