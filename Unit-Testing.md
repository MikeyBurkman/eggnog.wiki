Because each module defines what its dependencies are, but not how to find them, it is possible to manually inject mock dependencies into a single module, and then run tests on that module. 

eggnog makes this easy and simple

### First, create a TestContext
Instead of a regular `Context`, we create a `TestContext`.
This will allow you to create a single module, while manually providing its dependencies.

```js
var eggnog = require('eggnog');

// Instead of a regular Context, create a TestContext
// 
var context = new eggnog.TestContext('/src');
```

### Next, create the module to be tested
- Let's assume we want to test the module `services/myService`, which has a dependency on `global::console`.
- We'll build this module, and provide a dependencies object, which simply maps module IDs to objects to use for that module.

```js
var service = context.createModule('services/myService', {
  'global::console': {
    log: function(msg) {
      ...
    }
  }
});
```

Our `service` now has the mock console injected to it, and tests can be run against `service`.
You'd likely use a mock/spy for the dependencies and then run assertions on them

### Notes:
- eggnog is not a testing framework
  - eggnog merely allows you to create modules with mock dependencies
  - Use Mocha or Karma or some sort of real test framework to write your tests
- It is not possible (or at least not easy) to use a mix of real and mock implementations
  - This is on purpose. Using real implementations of dependencies would not make this a unit test.
- Create a new module for each individual test, to make sure each test is completely independent of the others
  - Remember, eggnog uses require() behind the scenes, which caches each file. Building modules is cheap.
- You could of course just bypass eggnog, require your module directly, and pass in your mocks as function arguments. However, eggnog lets you name each dependency, which makes it easier to read, and also verifies that all dependencies are provided.

See [the full example app](https://github.com/MikeyBurkman/eggnog-exampleapp) for a better example of Mocha testing with eggnog 