Share your code with user `fmcarvalho` in a private Github repository named `iselpi2122-your_number`.

## Homework 01

* Install [node.js](https://nodejs.org) version LTS (_long-term support_)

## Homework 02

Complete the 3 exercises at the end of Chapter 2 - Program Structure:

1. [Looping Triangle](https://eloquentjavascript.net/02_program_structure.html#i_umoXp9u0e7)
1. [FizzBuzz](https://eloquentjavascript.net/02_program_structure.html#i_rebKE3gdjV)
1. [Chessboard](https://eloquentjavascript.net/02_program_structure.html#i_swb9JBtSQQ)

## Homework 03

Complete the 3 exercises at the end of Chapter 3 - Functions:

1. [Minimum](https://eloquentjavascript.net/03_functions.html#i_XTmO7z7MPq)
1. [Recursion](https://eloquentjavascript.net/03_functions.html#i_jxl1p970Fy)
1. [Bean counting](https://eloquentjavascript.net/03_functions.html#i_3rsiDgC2do)


## Homework 04

Implement `function inspect(obj)`:
* Prints on `console` pairs of properties names and values (`name = value; ...`) of given `obj`.
* Whenever a property is a method (function), then it prints the result of that method call.
  * Consider only parameterless methods and ignore further methods.

## Homework 05

Complete the 2 exercises at the end of Chapter 4 - Data Structures: Objects and Arrays:

1. [A list](https://eloquentjavascript.net/04_data.html#i_nSTX34CM1M)
1. [Deep Comparison](https://eloquentjavascript.net/04_data.html#i_IJBU+aXOIC)

## Homework 06

Implement the 3 exercises at the end of Chapter 5 - Higher-order functions:

1. [Flattening](https://eloquentjavascript.net/05_higher_order.html#i_aIOczlLyX1)
1. [Your own loop](https://eloquentjavascript.net/05_higher_order.html#i_gKQ1S54F4o)
1. [Everything](https://eloquentjavascript.net/05_higher_order.html#i_SmbRSAd5GA)

## Homework 07

Implement the function `tracksOfTopArtist(country)` that returns the tracks for
the first artist in the top artists of the given `country`.

This function should  reuse the functions `getTopArtists(country)` and
`getTopTracks(artist)`.

## Homework 08

Using the function `getBodySize(url)` implement another function `sumBodiesSizes(...urls)`
that returns the sum of the response bodies' lengths for given `urls`.

**DO NOT use either `Promise.all()` or `new Promise((...))`**

## Homework 09

Add to `tasks-db.js` module an `updateTask(username, id, due, title, description)` that updates
the task with `ìd` of user `username` with new data.
Also, implement the corresponding unit test.

## Homework 10

Add to the web app of `lesson28-tasky-ui-template-engine`
a route for `/users/:username/tasks` that renders a view 
with a table containing the tasks for that `username`.

Link each user presented in `/users` with corresponding 
`/users/:username/tasks`.

Add the bootstrap class `table` to that table to enhance its look and feel.