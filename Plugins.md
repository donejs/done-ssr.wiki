**can-ssr** provides a plugins API so that third party modules can be run in SSR before the application is loaded. These plugins might do things like extend the Loader or wrap a specific module's code for various effects.

To use a plugin provide it by name in ssr options:

```js
var render = require("can-ssr")({
  config: __dirname + "/package.json!npm"
}, {
  plugins: ["foo"]
});
```

Plugins follow a naming convention so in this example the "foo" plugin resolves to the module `can-ssr-plugin-foo`. The idea is that plugins will be registered on NPM, so distinct names are needed.

can-ssr comes with 1 default plugin, canjs.

## can-ssr-plugin-canjs

The canjs plugin provides helpers to use with Stache. The main two are the **asset** helper and **isProduction**.