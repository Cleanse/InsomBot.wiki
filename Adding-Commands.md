# Adding/Editing Commands

At the top of 'InsomBot/insombot/index.js' add any required packages.

Add your command to the `this.triggers` object (Note this is also where you can edit the triggers):  
```javascript
var InsomBot = function() {  
    this.triggers = {  
        "!giphy": "Giphy",  
        "!img": "Imgur",  
        "!define": "Urban",  
        "!commands": "Commands"  
    }  
};
```
Create a method that corresponds to the object key list. For example, the object key `!commands` has a value of `Commands`, so we create the method:

```javascript
InsomBot.prototype.Commands = function(keyword, message, callback)
{
    var commandsAvailable = this.getKeywords(this.triggers);

    return callback("Commands available: " + commandsAvailable);
};
```