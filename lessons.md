**Lessons:**
* _04-10-2021_ - [Lesson 01 - Intro](#aula-01)
* _04-10-2021_ - [Lesson 02 - JavaScript Environment - Chapter 1 and 2](#aula-02)
* _07-10-2021_ - [Lesson 03 - Functions - Chapter 3](#aula-03)
* _11-10-2021_ - [Lesson 04 - Arrays and Objects - Chapter 4](#aula-04)
* _11-10-2021_ - [Lesson 05 - Exercises](#aula-05)
* _14-10-2021_ - [Lesson 06 - Higher-order functions - Chapter 5](#aula-06)
* _18-10-2021_ - [Lesson 07 - Tests and Modules - Chapter 8 and 10](#aula-07)
* _18-10-2021_ - [Lesson 08 - Secret life of Objects - Chapter 6](#aula-08)
* _21-10-2021_ - [Lesson 09 - Secret life of Objects - Chapter 6](#aula-09)
* _25-10-2021_ - [Lesson 10 - Asynchronous Programming - Chapter 11](#aula-10)
* _25-10-2021_ - [Lesson 11 - Asynchronous Programming - Chapter 11](#aula-11)
* _28-10-2021_ - [Lesson 12 - Asynchronous Programming - Chapter 11](#aula-12)
* _04-11-2021_ - [Lesson 13 - HTTP - MDN Basics of HTTP](#aula-13)
* _08-11-2021_ - [Lesson 14 - Introducing Express (a Web Framework)](#aula-14)
* _08-11-2021_ - Lesson 15 - Checkpoint of Assignment 1
* _11-11-2021_ - [Lesson 16 - Basics of Express](#aula-16)
* _15-11-2021_ - [Lesson 17 - Integration tests](#aula-17)
* _15-11-2021_ - [Lesson 18 - OpenAPI](#aula-18)
* _21-11-2021_ - Lesson 19 - Assignment 2 - Laboratory and app.swaggerhub.com
* _21-11-2021_ - Lesson 20 - Assignment 2 - Laboratory and app.swaggerhub.com
* _25-11-2021_ - [Lesson 22 - Web Api and in--memory repository](#aula-22)
* _28-11-2021_ - Lesson 23 - Assignment 2 - Laboratory
* _28-11-2021_ - Lesson 24 - Assignment 2 - Laboratory
* _02-12-2021_ - [Lesson 25 - HTML and CSS](#aula-25)
* _06-12-2021_ - Lesson 26 - Assignment 2 - Laboratory
* _06-12-2021_ - Lesson 27 - Assignment 2 - Laboratory
* _09-12-2021_ - [Lesson 28 - Template engine](#aula-28)
* _13-12-2021_ - [Lesson 29 - Web Forms](#aula-29)
* _13-12-2021_ - [Lesson 30 -  Commanding-Databases-via HTTP](#aula-30)
* _16-12-2021_ - [Lesson 31 -  Tasks Module with ElasticSearch](#aula-31)
* _03-01-2022_ - Lesson 32 - Assignment 3 - Laboratory
* _03-01-2022_ - Lesson 33 - Assignment 3 - Laboratory
* _06-01-2022_ - [Lesson 34 - Frontend Js and DOM](#aula-34)
* _10-01-2022_ - [Lesson 35 - Frontend Js, DOM and fetch()](#aula-35)
* _10-01-2022_ - [Lesson 36 - Cookies and Session](#aula-36)
* _13-01-2022_ - [Lesson 37 - Authentication and `passport`](#aula-37)
* _17-01-2022_ - [Lesson 38 - Authentication and `passport`: login/logout](#aula-38)
* _17-01-2022_ - Lesson 39 - Assignment 4 - Laboratory
* _20-01-2022_ - Lesson 40 - Assignment 4 - Laboratory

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

## <a name="aula-04">Lesson 04 - Arrays and Objects - Chapter 4</a>

* Array -- A data type for storing sequences of values.
* Properties accessors -- _Bracket notation_ vs _Dot notation_
* Array methods: `push()` and `pop()`
* Objects as collections of _properties_ (`<=>` fields in JVM and `!=` of getters and setters).
* Object expression, e.g. `{...}`
* JSON (JavaScript Object Notation)
* Reflection through `Object.keys()` and `Object.assign()`
* Immutable values _versus_ Mutability
* Identity _versus_ Equality
***
* SLIDES: [pi-week02.pdf](slides/pi-week02.pdf)

## <a name="aula-05">Lesson 05 - Exercises</a>

[Chapter 4 - Exercise 1 - The sum of a range](https://eloquentjavascript.net/04_data.html#i_8ZspxiCEC/)

Write a `range` function that takes 3 arguments, `start`, `end` and `step`, and
returns an array numbers from `start` up to (and including) `end` incremented by
`step`.

The function call `range(1, 10, 2)` should return `[1, 3, 5, 7, 9]`.
Make sure it also works with negative step values so that `range(5, 2, -1)`
produces `[5, 4, 3, 2]`.
***
* [Homework 5](homework#homework-05)

## <a name="aula-06">Lesson 06 - Higher-order functions - Chapter 5</a>

* Review [Homework 5](homework#homework-05)
***
* `for...in` statement iterates over all _enumerable properties_
* `for...of` statement creates a loop iterating over _iterable objects_ (`<=>` Java `for(.. : ..)` and C# `foreach(.. in ..)`)
* Comparing Imperative approach _versus_ Functional
* Expresses _How_ rather than _What_
* Higher-order functions
***
* SLIDES: [pi-week02.pdf](slides/pi-week02.pdf)
***
* [Homework 6](homework#homework-06)

## <a name="aula-07">Lesson 07 - Tests and Modules - Chapter 8 and 10</a>

* **CommonJS**
* `require('path')`
* `module.exports = ...`
***
* EcmaScript modules
* ES module’s interface is not a single value but a set of named bindings.
* A binding named `default`, it is treated as the module’s main exported value.
* ES module imports happen before a module’s script starts running.
* An exporting module may change the value of the binding at any time, and the modules that import it will see its new value.
***
* JavaScript Testing Frameworks: _nodeunit_, _mocha_, _jest_, etc
* Using _jest_:
  1. `npm install --save-dev jest`  
  3. `npm install --save-dev @types/jest` -- To provide full typing and e.g. intellisense in VS Code
  3. `jest --init` -- Generate a basic configuration file
  4. `"env": { ... "jest/globals": true}` -- to avoid ES Lint errors on Jest use.
  4. `npm i -D @babel/preset-env` and add to a `babel.config.js` the following `module.exports = {presets: ['@babel/preset-env']}` to allow ES modules.
  4. `npm run test` calls `jest` to run tests
  5. `jest --coverage` to check code coverage
* Code Coverage
***
* `toBe` for identity comparison.
* `toEqual` fir equality.

## <a name="aula-08">Lesson 08 - Secret life of Objects - Chapter 6</a>

* Review [Homework 6](homework#homework-06)
* Prototypes
* `{}` - instance with a prototype of `Object`
* `Object.create(studentPrototype)` - instance with given prototype
* Prototype shared across instances with that prototype.
***
* SLIDES: [pi-week03.pdf](slides/pi-week03.pdf)

## <a name="aula-09">Lesson 09 - Secret life of Objects - Chapter 6</a>

* Constructor -- called with `new` and implicitly returns `this` (newbie object)
* Accessing `prototype` from constructor function.
* Adding a method to `Array` prototype. E.g.
```js
Array.prototype.flatten = function() {return this.reduce((p, c) => p.concat(c),[])}
```
***
* Node.js:  Google's **V8 JavaScript engine** + **event loop** + **low-level I/O API**;
* _Felix Geisendörfer_: “everything runs in parallel except your code.”
* Example blocking the event loop.
***
* SLIDES: [pi-week03.pdf](slides/pi-week03.pdf)
* SLIDES: [pi-week04-async.pdf](slides/pi-week04-async.pdf)

## <a name="aula-10">Lesson 10 - Asynchronous Programming - Chapter 11</a>

* Distinguishing between **synchronous** versus **Asynchronous** calls.
* Asynchronous alternatives examples:
   1. _callback_ `(err, data) => {...}` -- `err` and `data` are 2 possible results.
   2. `EventEmitters` `.on('error’, callback)` e `.on('data’, callback)`.
   3. _Promise_  - e.g. Java `CompletableFuture`, .Net `Task`, Js `Promise`, etc
   4. `async`/`await` -- in most environments e.g. Dotnet, Python, Js, etc. except Java.
   5. suspend functions, e.g. Kotlin
* _Promise_ - Container for an asynchronous result: _successful_ or _failure_.
* _https://en.wikipedia.org/wiki/Futures_and_promises_
* Comparing multiple HTTP request through **synchronous** versus **Asynchronous** calls, with modules `sync-request` vs `node-fetch`.
* Js `Promise`:
  * 3 possible states: _Pending_, _Fulfilled_ (success) or _Rejected_ (error) 
  * chaining a callback: `….then(callback)` or `….catch(callback)`
  * `then()` and `catch()` return new `Promise` objects
* Chaining `Promises` through `then()` that behaves like `flatMap()`
***
* SLIDES: [pi-week04-async.pdf](slides/pi-week04-async.pdf)

## <a name="aula-11">Lesson 11 - Asynchronous Programming - Chapter 11</a>

* Using `fs` promises based API
* Example: implementing a utility `copy` operation
* Dealing with errors
***
* Example: Accessing Last.fm Web API (e.g. RESTFull API)
* RESTFull API: HTTP based + Resources by URI
* HTTP URL conforms to the syntax of URI with five components:
  * `scheme`://[`authority`]`path`[?`query`] [#`fragment`]
* Resources representation in JSON
* `JSON.parse()` and `JSON.stringify()`
* Implementing `getTopTracks(artist)` and `getTopArtists(country)`
***
* [Homework 7](homework#homework-07) and [Homework 8](homework#homework-08)
***
* SLIDES: [pi-week04-async.pdf](slides/pi-week04-async.pdf)


## <a name="aula-12">Lesson 12 - Asynchronous Programming - Chapter 11</a>

* [Homework 8](homework#homework-08)
* Alert to the eventually **sequential** execution resulting of inlining continuations
* Keep it **concurrent** and chase _scalability_
* First dispatch concurent operations and collect `Promise` instances.
***
* `Promise.all()` - takes an iterable of promises and returns a single `Promise`
that resolves to an array of the results of the input promises.
* `async` / `await` -- "_allows you to write pseudo-synchronous code to describe asynchronous computation._":
  * Forgetting `try/catch` may lead to _Unresolved Promises Warning_!
  * Chaining consecutive `await` calls may lead to a _sequential_ execution!
***
* SLIDES: [pi-week04-async.pdf](slides/pi-week04-async.pdf)

## <a name="aula-13">Lesson 13 - HTTP - MDN Basics of HTTP</a>

* [Basics of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP)
* [HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
* [Client requests and Server responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Session)
* [Identifying resources on the Web](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Identifying_resources_on_the_Web)
* Uniform Resource Identifiers (URIs)
* [MIME types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)
* [Content Negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation)
***
HTTP server in Node.js with standard `http` module
* `const server = http.createServer((req, res) => ...)` - instance of HTTP server.
* `server.listen(8000)` - run and listen on port.
* `res.writeHead(statusCode[, statusMessage][, headers])`
* `res.write(chunk)` -  sends a chunk of the response body.
* `res.end([data])` - signals that response headers and body have been sent
***
Playing both _server_ and _client_ roles, e.g.:
* `<--- html ---` _drum-web-app_ `<--- json ---`  _vinyl-web-api_ `<--- json ---` _last.fm_

<a target="_blank" href="pi-week06-HTTP.gif">
    <img width="720" src="https://raw.githubusercontent.com/wiki/isel-leic-pi/PI-2122i-LEIC52D/pi-week06-HTTP.gif">
</a>

* SLIDES: [pi-week06-HTTP.pdf](slides/pi-week06-HTTP.pdf)

## <a name="aula-14">Lesson 14 - Introducing Express (a Web Framework)</a>

* [Web Frameworks](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#web_frameworks)
* [Introducing Express](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#introducing_express)
* [What does express code look like](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#what_does_express_code_look_like)
* [Helloworld Express](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#helloworld_express)
* [Creating route _handlers_](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#creating_route_handlers)
* [Using **middleware**](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#using_middleware)
* [Serving static files](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#serving_static_files)
* [Handling Errors](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#handling_errors)

## <a name="aula-16">Lesson 16 - Basics of Express</a>

* _Routing_ : `app.METHOD(PATH, HANDLER)`
  * `app` is an instance of express.
   * `METHOD` is an HTTP request method, in lowercase.
   * `PATH` is a path on the server.
   * `HANDLER` is the function executed when the route is matched.
* `HANDLER` - [Route handlers](https://expressjs.com/en/guide/routing.html#route-handlers) - `function(req, resp, next)`
* `app.use(PATH, HANDLER)` - for any method.
* `app.use(HANDLER)      ` - for any method and any path.
* [route parameters](https://expressjs.com/en/guide/routing.html#route-parameters) - `/path/:param1/`
* `req.params` - route parameters specified in path
* `req.query` - query string parameters
* `resp.send()` -- includes call to `end()` and `content-type` as HTML
* `resp.json()` -- serializes (`JSON.stringify`) to  JSON and `content-type` as JSON.
* Error Handler -- added at the end of the pipeline by default.
* Error Handler custom - `function(err, req, resp, next)`
***
* Composing _pipelines_ through [express.Router](https://expressjs.com/en/guide/routing.html#express-router): 
   * _A Router instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”._
***
* Implementing `tasks-web-api.js` on top of `tasks-db.js`, which provides a promises-based API.
* `tasks-db.js`:
  * `Task` object with properties: `username`, `id`, `title`, `dueDate`, `description`
  * `getAll(username): Promise<Array<Task>>`
  * `getTask(username, id): Promise<Task>`
  * `deleteTask(username, id): Promise<undefined>`
  * `insertTask(username, due, title, description): Promise<Task>` -- Allow repetitions with distinct `id`s.
  * `updateTask(username, id, due, title, description): Promise<Task>`
* Implementing `tasks-web-api.js` routes:
  * `get /users/:username/tasks` - Response body with a JSON array containing all Task objects for that `username`
  * `get /users/:username/tasks/:taskId` - Response body with a JSON object for that task with `taskId`
  * `delete /users/:username/tasks/:taskId` - Removes the task with `taskId` from user `username`
  * `post /users/:username/tasks` - Response body with a JSON object for newly created task
  * `update /users/:username/tasks/:taskId` - Updates the task properties
  ***
  * [Homework 9](homework#homework-09)

## <a name="aula-17">Lesson 17 - Integration tests</a>

* Homework 9 - Implement `updateTask` in `tasks-db`
***
* Error Handler -- added at the end of the pipeline by default.
* Error Handler custom - `function(err, req, resp, next)`
* `next(err)` -- pass errors to Express.
***
* _Integration tests_ -- testing functionality by groups of modules
* `supertest`:
```js
const request = require('supertest')
const express = require('express')
/**
 * Setup express instance and routes
 */
const app = express()
require('./../lib/tasky-routes')(app)

test('Get all tasks for username gamboa', () => {
    return request(app)
        .get('/users/gamboa/tasks')
        .set('Accept', 'application/json')
        .expect('Content-Type', /json/)
        .expect(200)
        .then(resp => {
            expect(resp.body.length).toBe(3)
        })
})
```

## <a name="aula-18">Lesson 18 - OpenAPI</a>

* [OpenAPI standard](https://oai.github.io/Documentation/specification-structure.html)
* Swagger UI tool to visualize and interact with the API’s resources. 
  * It’s automatically generated from your OpenAPI Specification.
* `swagger-ui-express` -- serve auto-generated swagger-ui API docs from express, based on a OpenAPI definition.
```js
const swaggerUi = require('swagger-ui-express')
const YAML = require('yamljs')
const openapi = YAML.load('./openapi.yaml')
...
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(openapi))
```
* `jest-openapi` -- Jest matchers for asserting that HTTP responses satisfy an OpenAPI spec.
```js
const jestOpenAPI = require('jest-openapi').default
jestOpenAPI(process.cwd() +  '/openapi.yaml')
...
    expect(resp).toSatisfyApiSpec()
    expect(resp.body).toSatisfySchemaInApiSpec('task')
```
* `router.put('/users/:username/tasks/:taskId', (req, res, next) => {...`
* `app.use(express.json())` - to parse HTTP request body and fullfil `req.body`

## <a name="aula-22">Lesson 22 - Web Api and in--memory repository</a>

* Martin Fowler “_Enterprise applications are about the display, manipulation, and storage of large amounts of often complex data and the support or automation of business processes with that data_” [Fowler, 2003]. 
* Simplistic view: &#128194; `-->` `Data Layer` `-->` `Domain` `-->` `UI` `-->` &#128100;
* 3 Layers or Tiers
* Example: BD SQL `-->` JDBC `-->` Model + Services `-->` HTML + CSS + Css `-->` &#127760;
* Example:
```
Last.fm API     ---> fetch ---> lastfm  \
                                           ---> service ---> web-api
tasks.json File ---> fs    ---> tasks-db/
```
* Replacing `tasks-db` by `tasks-in-mem` (_in memory_)
* Using `Promise.resolve(...)` and `Promise.reject(...)` to comply with a Promises-based API.
***
* SLIDES: [pi-week07-webapi-router-serv-repo.pdf](slides/pi-week07-webapi-router-serv-repo.pdf)

## <a name="aula-25">Lesson 25 - HTML and CSS</a>

* HTML: structure and content semantics
* E.g. semantic elements: `<caption>`, `<thead>`, `<nav>`, etc
* Elements, Tags and Attributes
* Text nodes
* HTML basics:
   * `<!DOCTYPE html>`
   * `<html>`, `<body>`
   * `<head>`
   * `<meta charset="utf-8">`
* _self-closing elements_: `<img>`, `<br>`, `<hr>`, etc
* Box model
* _Margin_, _Border_ e _Padding_
* Block <vs> Inline elements.
***
* CSS: styling language to define HTML content presentation.
* CSS: _Selector_, _Properties_ e _Values_
* Syntax: `selector { property: value; ...}`
* Type selector e.g. `elementname`; Class selector `.classname`; ID selector `#idname`;
* _inline_, _internal_ e _external_ styles.
***
* **GetBootstrap**
* `<link href="bootstrap.min.css" rel="stylesheet">`
* Responsive, mobile-first front-end web development
***
* [Serving static files](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction#serving_static_files)
* Project folder structure: 
  * `lib` - backend modules
  * `public` - static resources
  * `views` - dynamic views

## <a name="aula-28">Lesson 28 - Template engine</a>

* _Web templates_ (such as JSP, Handlebars or Thymeleaf) are based in HTML documents,
which are augmented with template specific _markers_ (e.g. `<%`, `{{}}` or `${}`) representing
dynamic information that can be replaced at runtime by the results of corresponding
computations to produce a _view_
* Handlebars - https://github.com/pillarjs/hbs
* `model` -- **context object** -- accessed in the _view_ through `{{.}}`
* Layouts and `{{{body}}}`
* Express with handlebars:
  1. `npm install --save hbs`
  2. `app.set('view engine', 'hbs')`
  4. `resp.render(<view name>, <context object>)`
*  _view handlebars_ : 
   * `{{#each property-array}} … {{/each}}`
   * `{{#if }} ...{{/else }}`
***
* [Homework 10](homework#homework-10)

## <a name="aula-29">Lesson 29 - Web Forms</a>

* [Web Form](https://developer.mozilla.org/en-US/docs/Learn/Forms/Sending_and_retrieving_form_data) - "_convenient user-friendly way to configure an HTTP request to send data to a server._"
* On the client side the `<form>` element defines how the data will be sent.
  * the `action` attribute defines **where** the data gets sent (e.g. URL).
  * the `method` attribute defines **how** data is sent.
  * the `enctype` attribute lets you specify the value of the `Content-Type` HTTP header.
  * by default, `enctype` value is `application/x-www-form-urlencoded`
* A form submitted with the GET method sends the data appended to the URL.
* A form submitted with the POST method includes the data in the request body (i.e. _payload_).
* Server side Express: `app.use(bodyParser.urlencoded({ extended: false }))`
* Body parameters on `req.body`
* Post/Redirect/Get (PRG) idiom that lets the page shown after a form submission be reloaded, shared, or bookmarked without ill effects.

## <a name="aula-30">Lesson 30 -  Commanding-Databases-via HTTP</a>

* Download: https://www.elastic.co/downloads/elasticsearch
* ElasticSearch - Resources are JSON documents
* ElasticSearch - _schema-free_ + RESTful + NoSQL
* ElasticSearch - Stores and indexes JSON documents  via HTTP:
  * [Elasticsearch Guide 7.16 » REST APIs » Document APIs » Index API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html)
* _run_: `> elasticsearch`
* RESTFull API: HTTP based + Resources by URI
  * HTTP GET - returns a resource
  * HTTP PUT - updates a resource identified by given URI
  * HTTP POST - inserts a new resources and generates a new URI
  * HTTP DELETE - removes a resource
* URI for a document = `<elastic host>:<port>/index/_doc_/<_id>`
* Document properties:
```js
{
  _id: ...     // unique identifier
  _source: ... // JSON document body
}
```
* Use cases:
   * `curl http://localhost:9200/_cat             ` -- info about the _cluster_
   * `curl http://localhost:9200/_cat/indices     ` -- listing _indexes_
   * `curl -X PUT http://localhost:9200/tasks     ` -- Create the index `tasks`
   * `curl http://localhost:9200/tasks            ` -- details about a particular _index_, e.g. `tasks`
   * `curl http://localhost:9200/tasks/_search    ` -- listing documents of an _index_, e.g. `tasks`
* Manipulate documents. E.g. document with `_id` = `x9zy7`: 
   * Get: `curl http://localhost:9200/tasks/_doc_/x9zy7`
   * Remove: `curl -X DELETE http://localhost:9200/tasks/_doc_/x9zy7`
   * Update: `curl -X PUT http://localhost:9200/tasks/_doc_/x9zy7 --data "...."`
   * Inserting a new document, which returns the value of the auto generated `_id`. E.g:
```
curl -X POST --data "@task-data.json" -H "Content-Type: application/json" http://localhost:9200/tasks/_doc
```

## <a name="aula-31">Lesson 31 -  Tasks Module with ElasticSearch</a>

* Migrate in-memory data model to ElasticSearchElastic
<table>
<tr>
<th>In memory</th>
<th>In ElasticSearch</th>
</tr>
<tr>
<td>

```js
{
  'muadib': [
    { id: 'sad57y', title: 'swim', dueDate: '...', ...},
    { id: '21hj3k', title: 'study', dueDate: '...', ...},
    ...
  ],
  'feyd': [
    { id: 'kmo42l', title: 'fight', dueDate: '...', ...},
    ...
  ],
}
```

</td>
<td>

```js
{
  _id: 'uV2nwn0BaIv9r1KSpjHl',
  _source: { username: 'muadib', title: 'swim', dueDate: '...', ...},
}
{
  _id: 'ul2nwn0BaIv9r1KSqzEr',
  _source: {  username: 'muadib', title: 'study', dueDate: '...', ...},
}
{
  _id: 'u12nwn0BaIv9r1KSrjGK',
  _source: {  username: 'feyd', title: 'fight', dueDate: '...', ...},
}
...
```

</td>
</tr>
</table>

* [ElasticSearch support to control when changes are visible to search](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-refresh.html)

## <a name="aula-34">Lesson 34 - Frontend Js and DOM</a>

* _front-end_ -- Resources in HTML, CSS and JavaScript to produce a GUI
* `<script type='text/javascript' src='/js/tasky.js'></script>`
* [JavaScript DOM API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction):
  * Data representation of the objects that comprise the structure and content of a document on the web.
  * API that enables the connection between web pages to scripts/programming languages.
* `fetch()` - Browser API to perform HTTTP request in Javascript.
  * `node-fetch` shares the same API of `fetch()`
***
* Use cases of Javascript DOM:
  * `window` - reference to a `Window` object that contains a `document`
  * `document` – reference to root `Element`
  * `document.location` – information about the URL of the document
  * `document.getElementById(<String>)` - return an `Element` by its id
  * `<Element>.addEventListener(type: String, listener: Function)`
  * `<Node>.querySelector(<selector>)` – first occurrence 
  * `<Node>.querySelectorAll(<selector>)` – returns a list of `Node` objects with all occurrences
  * `<Node>.insertAdjacentHTML(position, String)` - where `position` may be: `'afterbegin'`, `'beforeend'`, etc
  * `<Node>.innerHTML` - gets or sets the HTML or XML markup contained within the element.
  * `<Node>.remove()` - removes the node from the document it belongs to.
***
* `Event` – _EventHandler_ and _EventListener_
```js
interface EventTarget : Node{ 
   void  addEventListener(String type, EventListener listener, bool Capture/Buble);
}
```
* e.g. `buttonElement.addEventListener('click', function (event) {...})`
* Alternative: `node.["on" + type] = handler()`: **AVOID** it in HTML documents.
  * Event handler property as a placeholder, to which a single event handler can be assigned.
***
* SLIDES: [pi-week09-webapi-router-and-webapp.pdf](slides/pi-week09-webapi-router-and-webapp.pdf)

## <a name="aula-35">Lesson 35 - Frontend Js, DOM and fetch()</a>

Tasky  Web App:
* Implement server routes to handle:
  * delete on `/api/users/:username/tasks/:taskId`
  * put on `/api/users/:username`
* Using `document.location.href`
* Using `fetch('api/...', {method: 'DELETE', ...})` or `PUT` to former routes.
* **NOTICE** the browser does not refresh (nor redirect) on response status 300 for a request via `fetch()`.
* [HTML data attributes](https://developer.mozilla.org/en-US/docs/Learn/HTML/Howto/Use_data_attributes) for extensibility and data that should be associated with elements.
***
* SLIDES: [pi-week09-webapi-router-and-webapp.pdf](slides/pi-week09-webapi-router-and-webapp.pdf)

## <a name="aula-36">Lesson 36 - Cookies and Session</a>

* **Authentications** includes:
     * 1x Credentials `--->` User `--->` User Id (on session state)
     * Further requests: User ID `---->` User (on Web App)
***
* **Cookies** keep stateful information across different HTTP requests.
* Request header `Cookie` and response header `Set-Cookie`
* **Cookies** attributes: `expires`, `domain` e `path`.
* Module `cookie-parser`.
* Use cases:
   * Read: `req.cookies`
   * Write: `resp.cookie(key, value)`
* Setup Middleware for session state: `app.use(expressSession({...}))`
* `req.session` - read write properties kept in session state
***
* SLIDES: [pi-week10-cookies-session-authentication.pdf](slides/pi-week10-cookies-session-authentication.pdf)

## <a name="aula-37">Lesson 37 - Authentication and `passport`</a>

* **Authentications** includes:
     * 1x Credentials `--->` User `--->` _user Id_ (on session state)
     * Further requests: _user ID_ `---->` User (on Web App)
* `passport` includes:
   1. `passport.session()` - _middleware_ to:  
      * **session** `--->` _user Id_ `---- deserialize --->` User `---->` `req.user`.
   2. `passport.initialize()` - _middleware_ that setup `req` with methods: 
      * `req.login(user, cb)`: User `--->` `req.user` `--->` _user Id_ `--->` **session**
      * `req.logout()`: deletes `req.user` and deletes _user Id_ from **session**.
      * `req.isAuthenticated()`: `true` or `false` as a result of `req.login()` or `req.logout()`.
* `req.login(user, callback)`:
   * Uses  **`passport.serialize`** function: User `--->` _user Id_
   * Error if it fails to create a new session for the user.
* `passport.session()`:
   * Uses **`passport.deserialize`** function: _user Id_ `--->` User
***
* Middleware
* Manage routes access based on authentication through `req.user`
* Implement signup on _tasky_ web app
* Flash messages on redirect: save on session, then read and delete it.
***
* SLIDES: [pi-week10-cookies-session-authentication.pdf](slides/pi-week10-cookies-session-authentication.pdf)

## <a name="aula-38">Lesson 38 - Authentication and `passport`: login/logout</a>

* Implement login and logout on _tasky_ web app
* `res.locals` - contains local variables available only to the view(s).
  * Useful for _state_ used by `layout.hbs`
  * e.g. `res.locals.alert = req.session.alert`
```hbs
{{#if alert}}<div class="alert><strong>{{alert.title}}</strong>{{alert.message}}...
```
  * e.g. `res.locals.user = req.user`
```hbs
{{#if user}}<h1 class="display-6">{{user.username}}...
```
