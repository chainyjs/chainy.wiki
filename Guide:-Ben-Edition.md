
Quick Start Guide

First install what we need

``` bash
npm install --save chainy chainy-set chainy-map chainy-swap chainy-done
```

Then use it!

``` javascript
var Chainy = require('chainy').extend().require('set', 'map', 'swap', 'done')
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

But we'll get tired of installing all those plugins, so we can use a bundle:

``` bash
npm install --save chainy chainy-common
```

Then use it!

``` javascript
var Chainy = require('chainy').extend().require('common')
```