If you find yourself always installing certain plugins again and again, you can create a bundle for them.

First create a directory for your plugin

```
mkdir chainy-plugin-mybundle
cd chainy-plugin-mybundle
```

Setup a `package.json` file your plugin with some defaults, ensure it's name is `docpad-bundle-yourbundlename`

```
npm init
```

Then add the plugins you want bundled to your to the `peerDependencies` property of your bundle's `package.json` file, like so:

``` json
{
  "peerDependencies": {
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

Then publish your plugin:

```
npm publish
```
