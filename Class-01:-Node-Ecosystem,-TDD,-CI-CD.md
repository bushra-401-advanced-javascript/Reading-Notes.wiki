# Reading, Research, and Discussion

### Running a JS Code Outside Of a Browser

**Originally, JS couldn't be run outside of a browser, and this related to the reason it was created for, which is implementing HTML pages with functionality and making them interactive.
But with the increasing popularity of JS, it was developed to be used for doing more things and it's not just a browser scripting language anymore.
Now you would run JS outside of a browser if you want to use it for server-side programming and back-end development, using NodeJS.**

### The Difference Between a Module And a Package

**Module is a source file that contains functions, global variables, classes ...
while a package is a set of modules _packaged_ together**
* Package > Module

### Node Package Manager (aka: npm)

**npm is a package manager for JS language and for NodeJS platform, it gathers modules where node can find them, and it is used for things like:**
- **publish node programs**
- **discover node programs**
- **install node programs**
- **develop node programs**

### 3 Different Ways To Export a Function From a Node Module

**Functions can be exported using the exports method as follows:**

1. `module.exports = function_name();`

2. `module.exports = {key-1:function1_name , key2:function2_name};`

3. ` module.exports = () => {function code here};`

***

# Terminology

**Term**|**Definition**
--------|-------------
Ecosystem (Software Ecosystem)|a collection of software projects, which are developed and co-evolve in the same environment -- organizational, social, or technical environment.
Node.js|an open-source, cross-platform, JavaScript runtime environment that executes JavaScript code outside of a web browser, built on Chrome's V8 JavaScript engine.
V8 Engine|an open-source JavaScript engine that executes JS code developed by The Chromium Project for Google Chrome and Chromium web browsers, written in C++.
Module|a source file that contains functions, global variables, classes, etc.
Package|a file directory that contains a set of modules.
Node Package Manager (npm)|a package manager for JS language and for NodeJS platform that handles managing node modules and the process of publishing, installing, discovering, and developing node programs.
Server|a computer or computer program that provides functionality for *clients* programs or devices.
Environment|the collection of hardware and software tools used to build software systems.
Interpreter|an interpreter is a computer program that directly executes instructions written in a programming or scripting language, without requiring them to be compiled into a machine language program.
Compiler|a computer program that translates computer code written in one programming language into another language (from a high-level programming language to a lower level language to create an executable program).
