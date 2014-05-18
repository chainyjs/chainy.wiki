If you find yourself always installing certain plugins again and again, you can create a bundle for them.

Create a directory for your bundle:

``` bash
mkdir chainy-plugin-mybundle
cd chainy-plugin-mybundle
```

Then use the Chainy CLI to create our bundle for the `set`, `map`, and `swap` plugins:

``` bash
chainy create-bundle set map swap
```

Then publish your bundle so that it can be installed by yourself and others:

``` bash
npm publish
```
