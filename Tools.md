see also the [Dependencies](Dependencies).

### Gulp (build system)

This project uses gulp, "the streaming build system". The gulp github page doesn't say what gulp does. Wikipedia stub says "The General Utility Lattice Package", a non-sense name. and says "a program for performing a variety of types of simulation on materials ... also pretty meaningless. From http://www.smashingmagazine.com/2014/06/11/building-with-gulp/ we have "Gulp is a build system, meaning that you can use it to automate common tasks in the development of a website. It's built on Node.js, and both the Gulp source and your Gulp file, where you define tasks, are written in JavaScript (or something like CoffeeScript, if you so choose). This makes it perfect if you're a front-end developer: You can write tasks to lint your JavaScript and CSS, parse your templates, and compile your LESS when the file has changed (and these are just a few examples), and in a language that you're probably already familiar with."

So gulp sounds like "make" or "mvn"

### Coffeelint (coding style)

we have coffeelint.json, which is a config file to "lint" coffeescript. What is linting? From http://www.coffeelint.org/ , "CoffeeLint is a style checker that helps keep CoffeeScript code clean and consistent. CoffeeScript does a great job at insulating programmers from many of JavaScript's bad parts, but it won't help enforce a consistent style across a code base. CoffeeLint can help with that."

So coffeelint is a codestyle enforcement tool

### SASS (CSS preprocessor)

We use SASS. (see msa.sass) From http://sass-lang.com/, this is a css extension language "syntactically awesome style sheets" ... you "program" your style sheets using variables and macros

### npm

We use npm, which is the main package manager for Node.js. From wikipedia, Node.js is "a cross-platform runtime environment for server-side and networking applications. Node.js applications are written in JavaScript, and can be run within the Node.js runtime"

### Node

So Node.js is an application runtime framework, like java. The runtime engine is provided by Google (Google's V8 Javascript engine).