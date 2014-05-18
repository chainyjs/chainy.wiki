The Chainy CLI provides the following commands:

- `chainy install[-plugin|-bundle] <pluginOrBundleName...>`
  - installs mentioned chainy bundles and plugins
  - note: using install will first attempt a bundle, if that fails, it will attempt a plugin, don't be mean
  - if there is a conflict, or you want to avoid the speed penalty for this double try, then using the more specific `install-plugin` and `install-bundle` commands
- `chainy browserify [args for browserify]`
  - browserifies your installed chainy plugins
- `chainy [create-]bundle <pluginOrBundleName...>`
  - scaffolds a new chainy bundle with the mentioned plugins/bundles
  - this will use yeoman for the scaffolding
- `chainy [create-]plugin`
  - scaffolds a new chainy plugin
  - this will use yeoman for the scaffolding