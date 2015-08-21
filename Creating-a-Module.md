Creating a new module is simple.

## All Node modules will export a function
- These functions will only be called when the module is loaded
- The arguments will be injected by eggnog automatically when the module is loaded.

## Defining dependencies for our moculde
- Dependencies are the arguments to the function
- You MUST provide inline comments to each argument to specify which module each argument corresponds to
- Having `/* utils/config /* config` for an argument means that eggnog will try to inject the `utils/config` module for the `config` argument

```js
module.exports = function(/* utils/config */ config) {
  ...
}
```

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