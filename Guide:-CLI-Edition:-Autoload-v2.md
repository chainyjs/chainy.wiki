## Installation

Create your project if you haven't already done so:

``` bash
mkdir my-chainy-project
cd my-chainy-project
```

Note: Chainy CLI is not yet done, do:

```
npm install --save chainy chainy-bundle-common
```

Install the Chainy CLI:

``` bash
npm install -g chainy-cli
```

Using the Chainy CLI to install chainy and some common plugins to our project:

``` bash
chainy install common
```


## Use Chainy

The following will autoload our installed plugins, using them to convert each item in the specified array to uppercase then join them together with an exclamation mark at the end:

``` javascript
require('chainy').create().require('set map swap')
    .set(['some', 'data'])
    .map(function(item){
        return item.toUpperCase()
    })
    .swap(function(data){
        return data.join(' ')
    })
    .done(function(err, result){
        if (err)  throw err
        console.log('result:', result)  // result: SOME DATA!
    })
```

You can also use the map and swap plugins asynchronously:

``` javascript
require('chainy').create().require('set map swap')
    .set(['some', 'data'])
    .map(function(item, next){
        return next(null, item.toUpperCase())
    })
    .swap(function(data, next){
        return next(null, data.join(' ')+'!')
    })
    .done(function(err, result){
        if (err)  throw err
        console.log('result:', result)  // result: SOME DATA!
    })
```


## Use Chainy on the Client-Side

You can create a browserify bundle of chainy and all the installed plugins using the Chainy CLI that we installed earlier and the `bundle` command:

```
chainy browserify -o browser.js
```


## Power Users

If you'd prefer to specify exactly which plugins to install (instead of using any bundles), you can do that too (note this should just be part of the normal guide, as this will be intuitively know if we get them install a non-bundled plugin):

``` bash
chainy install set map swap
```

If you'd prefer to use npm directly to install plugins and bundles (instead of using the Chainy CLI), you can do that too:

``` bash
npm install --save chainy-bundle-common
npm install --save chainy-plugin-set chainy-plugin-map chainy-plugin-swap
```

If you'd prefer to specify exactly which installed plugins should be loaded (instead of automatically loading all the installed plugins), you can do that too:

``` bash
require('chainy-core').subclass().require('set', 'map', 'swap').create()
```

If you'd prefer to specify exactly which installed plugins should be bundled with browserify (instead of automatically bundling all the installed plugins), you can do that too:

```
npm install -g browserify
browserify -r chainy-plugin-set -r chainy-plugin-map -r chainy-plugin-swap -o browser.js
```