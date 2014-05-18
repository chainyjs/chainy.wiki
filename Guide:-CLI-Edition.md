## Installation

First we'll install the [Chainy CLI](https://github.com/bevry/chainy-cli) and the [Common Plugin Bundle](http://github.com/chainyjs/chainy-plugin-common)

``` bash
npm install -g chainy-cli
chainy install common
```

If you don't want to use the Chainy CLI, the above is the same as:

``` bash
npm install --save chainy chainy-plugin-common
```


## Using Chainy

Now that we've got Chainy and some common plugins installed, let's get started:

``` javascript
var Chainy = require('chainy').subclass().require('set', 'map', 'swap', 'done')
Chainy.create()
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


## Using Chainy on the Client-Side

Chainy works on the client-side for use inside web pages!

You can use the `bundle` action in the Chainy CLI to produce a bundle for the client-side that includes all your installed plugins:

```
chainy bundle > out.js
```

Alternatively, you can create your bundle manually by doing:

```
npm install -g browserify
browserify -r chainy chainy-plugin-...
```