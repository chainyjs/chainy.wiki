If you find yourself always installing certain plugins again and again, you can create a bundle for them.

---

First create your bundle:

```
mkdir chainy-plugin-mybundle
cd chainy-plugin-mybundle
npm init  # create your bundle's package.json file
```

Then add the plugins you want bundled to your to the `peerDependencies` property of your bundle's `package.json` file, like so:

``` json
{
  "peerDependencies": {
    "chainy": "*",
    "chainy-plugin-count": "*",
    "chainy-plugin-log": "*",
    "chainy-plugin-map": "*",
    "chainy-plugin-pipe": "*",
    "chainy-plugin-push": "*",
    "chainy-plugin-set": "*",
    "chainy-plugin-swap": "*"
  }
}
```

This will automatically install those plugins in the person's project when run:

```
npm install --save chainy-plugin-mybundle
```

---

If you would like to save them from requiring each plugin individually:

``` javascript
require('chainy').subclass().require('count', 'log', 'map', 'pipe', 'push', 'set', 'swap')
```

And instead allow the user to get all those plugins required by just doing:

``` javascript
require('chainy').subclass().require('mybundle')
```

You can update your plugin's `index.js` file with:

``` javascript
module.exports = function(chain){
  chain.require('count', 'log', 'map', 'pipe', 'push', 'set', 'swap')
}
```

---

To simplify this a bit further, you can also make your plugin be require directly like so:

``` javascript
require('chainy-plugin-mybundle').subclass()
```

By updating your `index.js` file with:

``` javascript
module.exports = require('chainy').subclass().require('count', 'log', 'map', 'pipe', 'push', 'set', 'swap').freeze()
module.exports = function(chain){
  chain.require('count', 'log', 'map', 'pipe', 'push', 'set', 'swap')
}
```

---

As our bundle's plugins are listed via the `peerDependencies` field in our `package.json` file, we can also simplify their inclusion inside our bundle by doing:

``` javascript
var plugins = Object.keys(require('./package.json').peerDependencies).map(function(name){
	var match
	return (match = regex.exec(name)) && match.input.replace(regex, '')
}).filter(function(result){
	return !!result
})
module.exports = require('chainy').subclass().require(plugins).freeze()
module.exports = function(chain){
  chain.require(plugins)
}
```

---

Alternatively, we may add support for the following to chainy:

``` javascript
require('chainy').subclass().require()
```

To require everything that is actually installed.

It would work like so:

``` javascript
Chainy.prototype.require = Chainy.require = function(){
	var plugins = Object.keys(require('./package.json').dependencies).map(function(name){
		var match
		return (match = regex.exec(name)) && match.input.replace(regex, '')
	}).filter(function(result){
		return !!result
	})
}
```