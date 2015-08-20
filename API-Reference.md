# API Reference

The eggnog API is purposely very small.

You should only need to reference eggnog directly from your index.js file.

## eggnog object
`var eggnog = require('eggnog');`
The eggnog object contains only two constructors:

### Context
`constructor(srcDirectory: string)`
- Creates a `Context` object that scans the given `srcDirectory` for modules
  - This uses `process.cwd()` to locate the current directory, and appends `srcDirectory` to that
  - A future feature is to allow an environment variable to use instead of cwd

`loadModule(moduleId: string)`
- Loads the module with the given `moduleId` from the context, if it exists
  - Returns the value returned by that module's function

### TestContext
`constructor(srcDirectory: string)`
- Creates a `TestContext` object, in the same way that `new Constructor(srcDirectory)` does
  - Like `Context`, this uses `process.cwd()`

`createModule(moduleId: string, dependencies: object)`
- Creates a module for the given `moduleId`, injecting the `dependencies` object where necessary
  - If the corresponding module in `srcDirectory` requires a dependency 'x', then it is expected that `dependencies['x']` exists