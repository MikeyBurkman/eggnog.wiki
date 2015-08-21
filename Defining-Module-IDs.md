When a module depends upon another module, it will identify that module by its ID

## Local modules 
- These are the files in your application
  - In typical apps, you'd load them with require(id), where id is a relative path
- These IDs are determined by the filename and path of the file
- When we create our context (later), we'll specify the 'src' directory as our root
- The IDs for all of our modules will be the path/filename after `/src`, minus the .js suffix
  - For instance, `src/server/index.js` will have the ID `server/index`
  - Likewise, `src/utils/config.js` will have the ID `utils/config`

## Modules from node_modules
- These are dependencies that you would load with require(id), where id is whatever you have in package.json
- The IDs for these are the same as in package.json, except they are prefixed with `lib::`
  - For instance, `request` would have the ID `lib::request`

## Core Modules
- These are dependencies like `fs` and `path`, which are required() normally, but do not need to be in package.json or node_modules
- The IDs are what you'd expect, but are prefixed with `core::`
  - `path` becomes `core::path`

## Globals
- These are variables like `console` and `process`
- These use the prefix `global::`
  - `console` becomes `global::console`