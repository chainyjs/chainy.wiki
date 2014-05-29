## Creating Plugins

If you've created an extension that you love, you can share it with others by making it into a plugin.

### Preparation

First create a new directory for your plugin to live in:

``` bash
mkdir chainy-plugin-myplugin
cd chainy-plugin-myplugin
```

#### Using the Chainy CLI (not yet done)
Then use the Chainy CLI to scaffold the structure of your plugin (it will ask you a few questions):

``` bash
chainy create-plugin
```

#### Using NPM
Until the chainy CLI is done, instead use the following, updating the values of the downloaded files to your needs;

``` bash
rm .gitignore; wget https://raw.github.com/chainy-plugins/map/master/.gitignore
rm .npmignore; wget https://raw.github.com/chainy-plugins/map/master/.npmignore
rm .travis.yml; wget https://raw.github.com/chainy-plugins/map/master/.travis.yml
rm Cakefile; wget https://raw.github.com/chainy-plugins/map/master/Cakefile
rm LICENSE.md; wget https://raw.github.com/chainy-plugins/map/master/LICENSE.md
rm CONTRIBUTING.md; wget https://raw.github.com/chainy-plugins/map/master/CONTRIBUTING.md
rm HISTORY.md; wget https://raw.github.com/chainy-plugins/map/master/HISTORY.md
rm README.md; wget https://raw.github.com/chainy-plugins/map/master/README.md
rm package.json; wget https://raw.github.com/chainy-plugins/map/master/package.json
mkdir -p lib test
mv *-test.js test
mv *.js lib
git init
git add .gitignore .npmignore .travis.yml CONTRIBUTING.md Cakefile HISTORY.md LICENSE.md README.md lib package.json test
git remote add origin https://github.com/chainy-plugins/YOURPLUGIN.git
```

Available `package.json` keywords:

- `chainy-action` for action extension types
- `chainy-utility` for utility extension types
- `chainy-custom` for custom extension types
- `chainy-setter` for extensions that set the chain's data
- `chainy-modifier` for extensions that modify the chain's data
- `chainy-extension` for all extension types
- `chainy-addon` for both chainy plugins and bundles
- `chainy` for anything relating to chainy


### Writing your Plugin

Then inside `lib/yourPluginName.js`, convert your extension from something that looks like this:

``` javascript
// uses the `addExtension` API call to define an action extension called `set`
require('chainy').create().addExtension('set', 'action', function(currentValue, newValue){
    return newValue
})

// or even something that looks like this, which
// uses the `action` API call to execute an unnamed action
require('chainy').create().action(function(currentValue, newValue){
    return newValue
})
```

Into something that looks like this:

``` javascript
module.exports = function(currentValue, newValue){
    return newValue
}
module.exports.extensionType = 'action'
```


### Publishing your Plugin

Then publish your plugin so that it can be installed by yourself and others:

``` bash
npm publish
```

