**Lessons:**
* _04-10-2021_ - [Lesson 01 - Intro](#aula-01)
* _04-10-2021_ - [Lesson 02 - JavaScript Environment - Chapter 1 and 2](#aula-02)
* _07-10-2021_ - [Lesson 03 - Functions - Chapter 3](#aula-03)

**Reference Book**: 
* [Eloquent JavaScript (Marijn Haverbeke)](https://eloquentjavascript.net/)

---

## <a name="aula-01">Lesson 01 - Introduction</a>

* Evaluation rules
* Bibliography
* Reference documentation - [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web)
***
* Historical review of JavaScript since:
  * 1995 as an auxiliary browser _scripting_ language 
  * to nowadays and NodeJS as managed runtime environment (VM).
* JavaScript fulfilling 2 roles:
  1. high-level programming language (e.g. Java, C, etc.)
  2. and, intermediate representation (e.g. bytecodes, IL) in deployable modules.
* JavaScript characteristics: **interpreted**, **untyped**, and **dynamic**.
* [Duck Typing](https://en.wikipedia.org/wiki/Duck_typing)
* Dynamic -- e.g. adding and removing properties at runtime:
   * `obj.new_prop` -- adding a new property to `obj`
   * `delete obj.prop` -- removing a property from `obj`
***
* SLIDES: [pi-week01.pdf](slides/pi-week01.pdf)
* [Homework 1](homework#homework-01)


## <a name="aula-02">Lesson 02 - JavaScript Environment  - Chapter 1 and 2</a>

* JavaScript single-threaded:
  * _single-threaded_ programming model.
  * Non-blocking IO (asynchronous)
  * IO operations perform concurrently (e.g. file access, HTTP requests, etc)
* **Node.js**:
  * = `VM` +  packages (libraries) and dependencies management.
  * = `V8 ` +  `NPM` _package manager_
* **V8 JavaScript Engine** -- open-source JavaScript engine developed for Google Chrome created by Lars Bak and first released in 2008.
* NPM:
  * `package.json`
  * `npm init`
  * `npm install <pkg> --save` -- downloads `<pkg>` and updates `package.json`
  * local repository `node_modules` -- Include it in `.gitignore`
  * `npm install` -- download dependencies specified in `package.json`
* Development environment:
   * `use strict`
   * **ESLint** -- Javascript _linter_
   * Editor e.g. Visual Code, Notepad, InteliJ, etc.
* Scopes:
   * `let` and `const` – _Temporal Dead Zone_ **cannot** be accessed out of declaration block.
   * ~~`var` - function scope. AVOID it~~
***
* SLIDES: [pi-week01.pdf](slides/pi-week01.pdf)
* [Homework 2](homework#homework-02)

## <a name="aula-03">Lesson 03 - Functions - Chapter 3</a>

* EcmaScript - type system: `Object` and **Primitives** (all others that are not `Object`)
* Primitive Types: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
* operator `typeof`
***
* Function definition, e.g. `const square = function(x) { return x * x }`
* local scope `<versus>` global scope
* _nested scope_
* Functions as values ([First-class function](https://en.wikipedia.org/wiki/First-class_function))
* Declaration notation, e.g. `function square(x) { return x * x }`
* Arrow functions -- aka _lambdas_, e.g. `const square = x => x * x`
* **Closures** -- A function that references _bindings_ from _local scopes_ around it
```js
function multiplier(factor) {
    return number => number * factor // factor is a binding from the multiplier call
}
```
***
* SLIDES: [pi-week02.pdf](slides/pi-week02.pdf)
* [Homework 3](homework#homework-03)
