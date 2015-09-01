# Adding/Editing Commands

1. At the top of 'InsomBot/insombot/index.js' add any required packages.

2. Add your command to the `this.triggers` object (Note this is also where you can edit the triggers):  

```    var InsomBot = function() {  
        this.triggers = {  
            "!giphy": "Giphy",  
            "!img": "Imgur",  
            "!define": "Urban",  
            "!commands": "Commands"  
        }  
    };  ```

3. Create a method that corresponds to the object key list. For example, the object key `!commands` has a value of `Commands`, so we create the method:

    InsomBot.prototype.Commands = function(keyword, message, callback)
    {
        var commandsAvailable = this.getKeywords(this.triggers);

        return callback("Commands available: " + commandsAvailable);
    };