# Java #

# JavaScript #
## Space conventions ##
Example
```
If (ttt = 0) {
    example: function (str) {
            return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
        }
}
```
## JsDoc General Information ##
JSDoc module allows generating the JavaScript documentation. To recognize automatically the comments from a Js document, there are some rules.

1. The first tag in the JS file should be _@fileoverview_. This tag allows the plugin JSDoc to recognize that the file must be parsed and also allows him to interpret the tags _@authors_ and _@version_
1. For declaring the class you need to use the tag _@class_ preceded by _@name_ tag with the name of the class
1. A class can also extend another one. For this, two tags exists : _@extends_ and _@augments_
1. To comment a method, it is important to start with the tag _@methodOf class name #_
   **Attention** the # at end of the tag, means that is NOT a static method
1. To comment a static method, it is important to start with the tag _@methodOf class name _
   **Attention** This time there is no # at end of the tag, this indicate that is a static method. To be clear, directly after _@methodOf_ add the tag _@static_ 
1. For add an event, you must use the tag _@memberOf Class name#_ followed by tags _@name_ and _@event_
1. JSDoc didn’t contain a tag for attributes (ATTRS), follow the attributes example

For complete examples you can refer to [wegas-app.js](https://github.com/Heigvd/Wegas/blob/master/src/main/webapp/wegas-app/js/wegas-app.js) and [wegas-editor.js](https://github.com/Heigvd/Wegas/blob/master/src/main/webapp/wegas-editor/js/wegas-editor.js) files

## Comment conventions ##
### First file tag ###
``` 
@fileoverview
Eventual description of the JS file content
@authors authors name
```

### Class ###
``` 
@name Class name
@class Class description
```

### Extends class ###
```
@name Class name
@extends Extended class name
@class Class description
```

### Method ###
```
@methodOf Class name#
@name Method name
@param Prameter Parameter description
@return {type} Return description
@description Method description
```

### Static method ###
```
 @methodOf Class name
 @static
 @name Method name
 @description Method description
```

### Private method ###
```
 @methodOf Class name#
 @private
 @name Method name
 @description Method description
```

### Event ###
```
 @memberOf Class name#
 @name Event name
 @event
 @description Event description
```

### Attributes convention ###
```
 @memberOf Class name#
 @name attrributes
 @description
 <p><strong>Method</strong></p>
   <ul>
    <li>base: Base Url for app, <i>default: /Wegas/</i></li>
    <li>layoutSrc : xxxxxxxxxxxxxxx</li>
 </ul>
```

## Links ###
Wiki jsdoc plugin : [http://code.google.com/p/jsdoc-toolkit/w/list](http://code.google.com/p/jsdoc-toolkit/w/list)

Available tags : [http://code.google.com/p/jsdoc-toolkit/wiki/TagReference](http://code.google.com/p/jsdoc-toolkit/wiki/TagReference)