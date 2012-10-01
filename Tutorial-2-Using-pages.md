1. Update the *wegas-tuto/db/wegas-tuto-pages.json* file with the following content:
```json
        [{
            "id": 1,
            "label": "Main layout",
            "type": "List",
            "cssClass": "layout",
            "children": [{
                    "type":"List",
                    "direction": "horizontal",
                    "cssClass":"menu",
                    "children":[{
                            "type": "VariableDisplay",
                            "label": "Combat skills",
                            "view": "text",
                            "variable": "combatSkill",
                            "dataSource": "VariableDescriptor"
                        }, {
                            "type": "VariableDisplay",
                            "label": "Stamina",
                            "view": "text",
                            "variable": "stamina",
                            "dataSource": "VariableDescriptor"
                        }
                    ]}, {
                    "label":"pageLoader",
                    "type": "PageLoader",
                    "id": "maindisplayarea",
                    "cssClass": "body",
                    "pageId": 2
                }]
        },{
            "id":2,
            "label":"Page 1",
            "cssClass":"book-page",
            "type":"List",
            "children":[{
                    "type": "Text",
                    "content":"Bienvenue, ceci est la première page de ce tutoriel. La page (élément général existant sur chaque 'interface' du jeu) contient un titre ainsi que la valeure de vigueur (stamina) et de combat (combat skill) de notre héros. Cette page est constituée également d'une sous-page (inteface changeante du jeu) contenant un widget 'list' qui contient un widget 'text' (ce texte) ainsi qu'un widget 'button' (le bouton ci-dessous). Cliquez sur ce dernier pour aller à la sous-page suivante."
                },{
                    "type":"List",
                    "label":"Choices",
                    "cssClass":"book-choice",
                    "children":[{
                            "type": "Button",
                            "cssClass": "book-bouton",
                            "tooltip":"Aller à la page 2",
                            "label":"Suivant",
                            "plugins": [{
                                    "fn": "OpenPageAction",
                                    "cfg": {
                                        "subpageId": 3,
                                        "targetPageLoaderId": "maindisplayarea"
                                    }
                                }]
                        }]
                }
            ]
        },{
            "id":3,
            "label":"Page 2",
            "cssClass":"book-page",
            "type":"List",
            "children":[{
                    "type": "Text",
                    "content":"Cette deuxième sous-page contient un widget 'fight' créer exclusivement pour les scénarios de ce jeu. Cliquez sur combattre pour réduire la vigueur (stamina) de l'adversaire à 0"
                }]
        }]
```

2. Edit your page css in the *wegas-tuto/db/wegas-tuto.css* file with the following: 
```css
        .body {
            margin:10px;
        }
        .menu {
            color: white;
            background: green;
        }
        .wegas-variabledisplay {
            margin:10px;
        }
```

3. Reload page