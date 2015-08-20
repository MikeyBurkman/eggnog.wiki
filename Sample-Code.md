# Sample Code

##### Let's use this file structure for our sample application:
```
index.js
package.json
node_modules/
  express/
    ...
src/
  server/
    index.js
  utils/
    config.js
```

## Module IDs
When a module depends upon another module, it will identify that module by its ID

### Local modules 
- These are the files in your application
  - In typical apps, you'd load them with require(id), where id is a relative path
- These IDs are determined by the filename and path of the file
- When we create our context (later), we'll specify the 'src' directory as our root
- The IDs for all of our modules will be the path/filename after `/src`, minus the .js suffix
  - For instance, `src/server/index.js` will have the ID `server/index`
  - Likewise, `src/utils/config.js` will have the ID `utils/config`

### Modules from node_modules
- These are dependencies that you would load with require(id), where id is whatever you have in package.json
- The IDs for these are the same as in package.json, except they are prefixed with `lib::`
  - For instance, `request` would have the ID `lib::request`

### Modules that are included with NodeJs but are not in node_modules
- These are dependencies like `fs` and `path`
- These are treated the same as node_module dependencies
  - `path` becomes `lib::path`

### Globals
- These are variables like `console` and `process`
- These use the prefix `global::`
  - `console` becomes `global::console`

## Module exports
### All modules will export a function
- These functions will only be called when the module is loaded
- The arguments will be injected by eggnog automatically when the module is loaded.

### We MUST provide inline comments to each argument to specify what each argument should be.
- Having `/* utils/config /* config` for an argument means that eggnog will try to inject the `utils/config` module for the `config` argument

## Sample Code!

##### src/server/index.js
```js
module.exports = function(
  /* utils/config */ config, 
  /* lib::express */ express, 
  /* global::console */ console) {
  
  // This is pretty much the Express.js Hello World app, verbatim.
  // The only difference is that we use arguments to the exported function 
  //  instead of using require().
  // The inline comments next to the arguments direct eggnog what to 
  //  provide for the arguments.
  
  var app = express();
  
  app.get('/', function (req, res) {
    res.send('Hello World!');
  });
  
  var server = app.listen(config.serverPort, function () {
    var host = server.address().address;
    var port = server.address().port;
    console.log('Example app listening at http://%s:%s', host, port);
  });
  
  return app;
};
```

##### src/utils/config.js
This is just a simple configuration module that has no dependencies.
Note that we import it to our `server/index` module directly by its name, not by its relative location.

```js
module.exports = function() {
  return {
    serverPort: 8080
    ...
  };
};
```

##### index.js
This file needs to be at the root of our project, alongside the node_modules directory
- eggnog assumes that node_modules is next to this file. (Assuming you require any external libraries.)
This file is responsible for telling eggnog where your application files are, and which one to load to start the app.
  - All of our source files are ./src
  - We will be starting by loading the file at src/server/index.js, which has the module ID `server/index`

```js
var eggnog = require('eggnog');

// All of our source files are ./src
var context = new eggnog.Context('./src');

// context.loadModule('server/index') will find the "server/index" module in the 'src' directory, 
//  load it and any transitive dependencies, and then execute its function, automatically supplying 
//  its transitive dependencies as the arguments.
// It returns whatever the main module returned.
var app = context.loadModule('server/index');
```

##### And launching our application is nothing special
```sh
node index.js
```