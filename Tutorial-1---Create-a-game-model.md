1. Create a new game by sending the following json to *wegaspath*/rest/GameModel/

        {
            "@class": "GameModel",
            "name": "Book",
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