Starting your application requires just a few steps:

## Create a new file at the root of your application
- This file needs to be at the root of our project, alongside the node_modules directory
- eggnog assumes that node_modules is next to this file. (Assuming you require any external libraries.)
- This file is responsible for telling eggnog where your application files are, and which one to load to start the app.

## Require the `eggnog` module (the old-fashioned way)
```js
var eggnog = require('eggnog');
```

## Create an eggnog Context, telling it where your source code is
- Make sure your source code is in some subdirectory, like `src`!
- **Note!** eggnog assumes that the source directory is relative to where node is being executed from
```js
var context = new eggnog.Context('./src');
```

## Load the starting module
- In the below case, we assume our starting module is `main/moduleId`, which would be in `src/main/moduleId.js`
- The `app` variable contains whatever the module returned, if anything
```js
var app = context.loadModule('main/moduleId`);
```

## Start your application
- Really nothing special here
- Let's assume the file we've been working with is called `index.js`
```sh
node index.js
```

See the [[Sample Code|Sample Code]] for a complete example
