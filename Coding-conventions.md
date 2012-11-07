# Java

# JavaScript
## Space conventions
exemple
 `If (ttt = 0) { <br />
    example: function (str) { <br />
            return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;'); <br />
        } <br />
}`
## JsDoc General Information
JSDoc module allows generating the JavaScript documentation. To recognize automatically the comments from a Js document, there are some rules.

1. The first tag in the JS file should be _@fileoverview_. This tag allows the plugin JSDoc to recognize that the file must be parsed and also allows him to interpret the tags _@authors_ and _@version_
2. For declaring the class you need to use the tag _@class_ preceded by _@name_ tag with the name of the class
3. A class can also extend another one. For this, two tags exists : _@extends_ and _@augments_
4. To comment a method, it is important to start with the tag _@methodOf class name #_
   **Attention** the # at end of the tag, means that is NOT a static method
5. To comment a static method, it is important to start with the tag _@methodOf class name _
   **Attention** This time there is no # at end of the tag, this indicate that is a static method. To be clear, directly after _@methodOf_ add the tag _@static_ 
6. For add an event, you must use the tag _@memberOf Class name#_ followed by tags _@name_ and _@event_
7. JSDoc didn’t contain a tag for attributes (ATTRS), follow the attributes example

For complete examples you can refer to [wegas-app.js](https://github.com/Heigvd/Wegas/blob/master/src/main/webapp/wegas-app/js/wegas-app.js) and [wegas-editor.js](https://github.com/Heigvd/Wegas/blob/master/src/main/webapp/wegas-editor/js/wegas-editor.js) files

## Comment conventions
### First file tag
 @ fileoverview <br />
 Eventual description of the JS file content <br />
 @ authors authors name <br />

### Class
 @name Class name <br />
 @class Class description <br />

### Extends class
 @name Class name <br />
 @extends Extended class name <br />
 @class Class description <br />

### Method
 @methodOf Class name# <br />
 @name Method name <br />
 @param Prameter Parameter description <br />
 @return {type} Return description <br />
 @description Method description <br />

### Static method
 @methodOf Class name <br />
 @static <br />
 @name Method name <br />
 @description Method description <br />

### Private method
 @methodOf Class name# <br />
 @private <br />
 @name Method name <br />
 @description Method description <br />

### Event
 @memberOf Class name# <br />
 @name Event name <br />
 @event <br />
 @description Event description<br />

### Attributes convention
 @memberOf Class name# <br />
 @name attrributes <br />
 @description <br />
`<p><strong>Method</strong></p>`<br />
` <ul>`<br />
`    <li>base: Base Url for app, <i>default: /Wegas/</i></li>`<br />
`    <li>layoutSrc : xxxxxxxxxxxxxxx</li>`<br />
` </ul>`<br />

## Links
Wiki jsdoc plugin : [http://code.google.com/p/jsdoc-toolkit/w/list](http://code.google.com/p/jsdoc-toolkit/w/list)

Available tags : [http://code.google.com/p/jsdoc-toolkit/wiki/TagReference](http://code.google.com/p/jsdoc-toolkit/wiki/TagReference)