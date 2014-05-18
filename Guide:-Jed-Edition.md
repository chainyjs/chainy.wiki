
Quick Start Guide

First install Chainy

``` bash
npm install --save chainy
```

Then use it!

``` javascript
var Chainy = require('chainy')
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

But wait, there's more! We have plugins:

``` bash
npm install --save chainy-plugin-geojson
```

``` javascript
var Chainy = require('chainy').extend().require('geojson')
Chainy.create()
	.set(['some', 'geojson'])
	.map(function(item, next){
		return next(null, item.toUpperCase())
	})
	.geojson(function(item, next){
		return next(null, item.join(' ')+'!')
	})
	.done(function(err, result){
		if (err)  throw err
		console.log('result:', result)  // result: SOME DATA!
	})
```

Chainy comes with a common set of plugins by default, but you can get more control by using chainy-core.
To achieve the first example with **only** the plugins you will actually use, this is equivalent:


``` bash
npm install --save chainy-core chainy-set chainy-map chainy-swap chainy-done
```

Then use it!

``` javascript
var Chainy = require('chainy-core').extend().require('set', 'map', 'swap', 'done')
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
