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