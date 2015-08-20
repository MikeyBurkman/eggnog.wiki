## eggnog ##
What require() should be.

eggnog is a simple, lightweight dependency injection framework for NodeJs
- Designed for making modular applications easy to write
- Minimal boilerplate -- Convention over configuration
- No config files or factories to define anything -- eggnog crawls your project for you
- Dependency injection allow for easier testing
- No need to require any special dependencies in your files -- eggnog acts more like a spec than a library

[Link to NPM](https://www.npmjs.com/package/eggnog)

Current Version: 1.1.0

- [What's wrong with require()?](https://github.com/MikeyBurkman/eggnog#whats-wrong-with-require)
- [What does eggnog do?](https://github.com/MikeyBurkman/eggnog#what-does-eggnog-do)
- [Why is that important?](https://github.com/MikeyBurkman/eggnog#why-is-that-important)
- [What type of projects can I use eggnog in?](https://github.com/MikeyBurkman/eggnog#what-type-of-projects-can-i-use-eggnog-in)
- [How do I start my app?](https://github.com/MikeyBurkman/eggnog#how-do-i-start-my-app-now)
- [Unit Testing](https://github.com/MikeyBurkman/eggnog#unit-testing)
- [Example Application](https://github.com/MikeyBurkman/eggnog#example-application)
- [Misc Notes](https://github.com/MikeyBurkman/eggnog#misc-notes)
- [Why is it Called eggnog?](https://github.com/MikeyBurkman/eggnog#why-is-it-called-eggnog)

### What's wrong with require()?
Importing dependencies with require() has several issues:
  - You are directly fetching the implementation, making unit testing much more difficult or even impossible.
  - Calls to require() can be scattered across a file, making it difficult to find which files depend on which
  - Paths to local files are always relative, meaning calls like `require('../../utils/logger');` are not uncommon. These are ugly and difficult to maintain.
  - require() allows for circular dependencies, but this only works when returning partial exports, and it's [confusing and complicated](http://nodejs.org/api/modules.html#modules_cycles). There's no reason your architecture should ever require circular dependencies.

### What does eggnog do?
  - Crawls your source code and automatically discovers your files.
  - Provides a total replacement for require() in user code. All dependencies (including global variables) are injected instead.
  - Provide a standard and lightweight convention to define modules and their dependencies.
  - Uses require() behind the scenes, so packages and files are imported the way you expect them to be.
  - Provides a way to specify mock implementations of dependencies, for easier unit testing.
  - Detects circular dependencies in your app.

### Why is all of that important?
  - All modules follow a standard convention. See at a glance what a module's dependencies are.
  - Local modules are always identified by their folder structure. A file at <app root>/foo/bar.js can be injected with the ID 'foo/bar', no matter where you are in the application.
  - Unit testing modules with dependencies like `request` can now be done without connecting to a server
  - Circular dependencies are almost always unintentional bugs that are sometimes difficult to find.

### What type of projects can I use eggnog in?
  - eggnog is as un-opinionated as possible. (Except for a few things like not having circular dependencies and not tying modules to external implementations.)
  - Build any type of application you like with it, big or small, CLI or web app.
  - eggnog does not interfere with popular frameworks like Express.

### Sample Application
See [[Sample Code|Sample Code]]

### Unit Testing
See [[Unit Testing|Unit Testing]]

### Example Application
See [this example app](https://github.com/MikeyBurkman/eggnog-exampleapp)

### Misc Notes

#### Linting
It's advised that you remove all NodeJs references from your lint config file, and only add the global `modules` variable, as that's really the only global variable your modules should be using. 

#### Module Loading
The module function will only be called if the module is either the starting module, or is a transitive dependency of the starting module. (A planned feature is to discover "dead" code that would never be called.)

##### Module IDs are case-insensitive
IDs for dependencies are case-insensitive for local modules. 
If you have two files who only differ by their casing, then you should probably rename one of them, because that's just bad form.

### Why is it called eggnog?
  - I wrote this right before Christmas, so I was feeling festive.
  - Cutesy names are popular these days.
  - Like Google, it works nicely as a verb.
  - There was no other JS project in NPM in with this name.

### Planned Features
  - A Mocha plugin to make it even easier to test
  - Partial imports, akin to ES6 `import {x} from './foo';`
  - Aspects around services (maybe)
  - Injecting collections of services (maybe)
