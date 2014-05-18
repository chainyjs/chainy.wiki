## Installation

Create your project if you haven't already done so

``` bash
mkdir my-chainy-project
cd my-chainy-project
npm init
```

Ensure npm is up to date

``` bash
[sudo] npm update -g npm
```

Install chainy with the common plugin bundle to our project

```
npm install --save chainy-bundle-common
```

Alternatively, if you're a power-user wanting to manually specify exactly which plugins to install instead of using the bundle, you can do that too:

``` bash
npm install --save chainy-plugin-set chainy-plugin-map chainy-plugin-swap
```


## Use Chainy

The following will use all our installed plugins to convert each item in an array to uppercase and join them together with an exclamation mark at the end:

``` javascript
require('chainy').create()
    .set(['some', 'data'])
    .map(function(item, next){
        return next(null, item.toUpperCase())
    })
    .swap(function(item, next){
        return next(null, item.join(' ')+'!')
    })
    .done(function(err, result){
        if (err)  throw err
        console.log('result:', result)  // result: SOME DATA!
    })
```

Alternatively, if you're a power-user wanting to manually specify exactly which installed plugins should be loaded instead of loading them automatically, you can do that too:

``` bash
require('chainy').subclass({requireInstalled: false}).require('set', 'map', 'swap').create()
```


## Using Chainy on the Client-Side

You can create a browserify bundle using:

```
npm install -g browserify
browserify -r chainy-core chainy-plugin-set chainy-plugin-map chainy-plugin-swap -o browser.js
```

If that's too much for you, you can use the Chainy CLI to do the same thing:

```
npm install -g chainy
chainy bundle -o browser.js
```
