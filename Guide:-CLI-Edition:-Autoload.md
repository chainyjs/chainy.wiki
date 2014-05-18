## Installation

1. Create your project if you haven't already done so

  ``` bash
  mkdir my-chainy-project
  cd my-chainy-project
  npm init
  ```

1. Ensure npm is up to date

  ``` bash
  [sudo] npm update -g npm
  ```

1. Install chainy and a bundle of common plugins

   ```
   npm install --save chainy-bundle-common
   ```

## Use Chainy

The following will require all the installed plugins automatically, and using them convert each item in an array to uppercase and join them together with an exclamation mark at the end:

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
