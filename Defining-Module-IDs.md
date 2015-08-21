When a module depends upon another module, it will identify that module by its ID

## Local Modules 
- These are the files in your application
  - In typical apps, you'd load them with require(id), where id is a relative path
- These IDs are determined by the filename and path of the file
- When we create our context (later), we'll specify the 'src' directory as our root
- The IDs for all of our modules will be the path/filename after `/src`, minus the .js suffix
  - For instance, `src/server/index.js` will have the ID `server/index`
  - Likewise, `src/utils/config.js` will have the ID `utils/config`

## External Modules
- These are dependencies you'd have in node_modules and package.json
- The IDs for these are the same as you'd use in require(), except they are prefixed with `lib::`
  - For instance, `request` would have the ID `lib::request`

## Core Modules
- These are dependencies like `fs` and `path`, which are required() like external modules, but are preinstalled with Node and do not need to be in package.json or node_modules
- The IDs are what you'd expect, but are prefixed with `core::`
  - `path` becomes `core::path`

## Globals
- These are variables like `console` and `process` that are always available in every scope
- These use the prefix `global::`
  - `console` becomes `global::console`