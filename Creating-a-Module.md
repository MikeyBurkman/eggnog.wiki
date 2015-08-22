Creating a new module is simple.

## All Node modules will export a function
- These functions will only be called when the module is loaded
- The arguments will be injected by eggnog automatically when the module is loaded.
- If preferable, only particular properties of a module can be injected

## Defining dependencies for our module
- Dependencies are the arguments to the function
- You MUST provide inline comments to each argument to specify which module each argument corresponds to
- Having `/* utils/config /* config` for an argument means that eggnog will try to inject the `utils/config` module for the `config` argument

```js
module.exports = function(/* utils/config */ config) {
  ...
}
```

### Partial Imports
- If you only need a particular property from a module, you can change the inline comment like this:
```js
module.exports = function(/* utils/config.apiPort */ apiPort) {
  // apiPort is now the same as if we imported 'utils/config' and got config.apiPort
  ...
}
```
Nested properties are also supported:
```js
module.exports = function(/* utils/config.server.apiPort */ apiPort) {
  // apiPort is now the same as if we imported 'utils/config' and got config.server.apiPort 
  ...
}
```

Importing more than one property from a module can be done by using multiple arguments. There are currently no plans to support requesting multiple properties in a single import like ECMA6 has. (Personally I find the ECMA6 import syntax [unnecessarily verbose and ugly](http://www.2ality.com/2014/09/es6-modules-final.html#importing).)

## Exporting values for other modules
- Whatever is returned by the function is what will be provided to other modules that require it

```js
// Module foo
module.exports = function() {
  return 42;
}
```
```
// Module bar
module.exports = function( 
  /* foo */ foo, 
  /* global::console */ console) {
  
  console.log('The answer is: ', foo); // Prints 42
}
```