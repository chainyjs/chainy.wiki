This page is under construction.


## Existing Examples

[See the `examples` directory](https://github.com/bevry/chainy/blob/master/examples#files)


## Existing Extensions

[See the `src/lib/plugins` directory](https://github.com/bevry/chainy/blob/master/src/lib/plugins#files)


## Writing Extensions

There are three extension types in Chainy:

- `action`  which is an extension added to the chain's task runner queue
- `utility` which is an extension added directly to the chain's object
- `custom`  which is an extension that adds itself

The default extension type is `action`.


### Action Extensions

Action extensions are for when you want to perform an action on the data or with it. They are run serially (one after the other, in sequence), ensuring that the previous action has completed, before the next action begins.

The following defines an action extension that sets the chain's data with the passed argument:

``` javascript
require('chainy').create().require('log')
    .addExtension('set', 'action', function(data){
	this.data = data
    })
    .log()  // null
    .set('some data')
    .log()  // some data
```

Actions can accept an optional completion callback argument as the last argument. It doesn't have to be named in any special way, the only condition is that it isn't provided by the user when they call your action, as it is something we inject ourselves.

Completion callbacks can accept as many arguments you wish to send them (which can be useful for debugging purposes when combined with the `debug` plugin), but generally they only ever accept a single argument for errors.

The following defines an action extension that uses a completion callback to set the chain's data after 10 seconds:

``` javascript
require('chainy').create().require('log')
    .addExtension('set', 'action', function(data, next){
        var chain = this;
	setTimeout(function(){
            chain.data = data
            return next()
        }, 1000*10)
    })
    .log()  // null
    .set('some data')
    .log()  // some data
```

Actions can accept as many or as little arguments as they want, however a completion callback must be used if any of the arguments are optional.


#### Utility Extensions

Utility extensions are for when you want to interact with the chainy instance rather than with it's data. It's useful for extensions like progress bars and debug helpers that listen to the progress of the actions and output data as they complete.

See the `progress` plugin for an example of a utility extension that listens to ...



## Old


Plugins are injected into the Chainy prototype using the `Chainy.addPlugin(name, method)` method:

- `name` is a string for the key that the plugin is inserted at, e.g. `Chainy.addPlugin('hello', function(){return 'world';})` has the plugin injected at `Chainy.prototype.hello`, making it availably via `chainyInstance.hello()`

- `method` is a synchronous or asynchronous method that you defined that will perform the action of your plugin


You can also use `Chainy.require(arrayOfPlugins)` to require bundled plugins with chainy, or to commonjs require an external plugin with the prefix`chainy-`. For example, running `Chainy.require(['set', 'hello'])` will require the bundled add plugin and the external plugin with the package name `chainy-hello`.


To avoid polluting the global Chainy prototype with your plugins, it is recommended that you use `Chainy.extend()` to create a local subclass of chainy that you can inject plugins into safely without polluting the global Chainy prototype:

``` javascript
var Chainy = require('chainy').extend().require(['set', 'log', 'done']);
```


Things to know about creating plugins:

1. The context (what `this` means) of the plugin method is set to the chain that the plugin is executing on:

	``` javascript
	// when doing the following
	chainyInstance.hello()
	// the context of hello's plugin method when executed will be that of `chainyInstance`
	```

2. The context is important, as your plugin will use it to apply the changes of the data back to the chain:

	``` javascript
	Chainy.addPlugin('x5', function(){
		this.data = this.data.map(function(value){
			return value*5;
		});
	});
	Chainy.create().set([1,2,3]).x5().log() // [5, 10, 15]
	```

3. You can accept arguments in your plugin:

	``` javascript
	Chainy.addPlugin('x', function(n){
		this.data = this.data.map(function(value){
			return value*n;
		});
	});
	Chainy.create().set([1,2,3]).x(10).log() // [10, 20, 30]
	```

4. You can make your plugin asynchronous by accepting an unspecified-by-the-user completion callback as the last argument:

	``` javascript
	Chainy.addPlugin('download', function(url, next){
		var chainyInstance = this;
		require('request')(url, function(err, response, body){
			if ( err )  return next(err);
			chainyInstance.data = body;
			return next();
		});
	});
	Chainy.create().download('http://some.url').log() // outputs whatever http://some.url pointed to
	// notice how the user only provides the `url` argument, chainy provides the `next` argument
	```

5. Plugin methods aren't fired directly, instead they are fired as tasks in the taskgroup runner of the chain. This allows tasks to be executed serially (one after the other) as well as safe error handling if a task fails (the chain stop executing more tasks and will exit). You can safely handle errors like so:

	``` javascript
	Chainy.addPlugin('oops', function(){
		throw new Error('something went wrong!');
	});
	Chainy.create().oops().done(function(err, chainData}){
		if ( err )  console.log('error:', err.stack or err);
		console.log('data:', chainData);
	});
	```


---

# Ben's Guide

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

---

# Jed's Guide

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


---

# Ben's Compromise

Quick Start Guide

First install what we need

``` bash
npm install --save chainy-common
```

Then use it!

``` javascript
var Chainy = require('chainy-common')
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

We can also just use the plugins we need:

``` bash
npm install --save chainy chainy-set chainy-map chainy-swap chainy-done
```

Then use it!

``` javascript
var Chainy = require('chainy').extend().require('set', 'map', 'swap', 'done')
```
