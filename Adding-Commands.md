# Adding/Editing Commands

Before you `npm install` (or `sudo npm install`):  

1. At the top of 'InsomBot/insombot/index.js' add your new module (ex. `MyModule`).

```javascript
var env = require('../../config.json'),
    Help = require('./Help.js'),
    Imgur = require('./Imgur.js'),
    Giphy = require('./Giphy.js'),
    Urban = require('./Urban.js'),
    MyAddition = require('./MyModule.js');

var InsomBot = function () {
    this.keywords = env.keywords;
    this.Help = new Help;
    this.Imgur = new Imgur;
    this.Giphy = new Giphy;
    this.Urban = new Urban;
    this.MyModule = new MyModule;
};
```

Open `MyModule.js` and be sure if has the function `Message` so it can automatically be called:

```javascript
MyModule.prototype.Message = function(keyword, message, callback)
{
    //dostuff
    return callback(stuff_you_want_to_return);
}
```