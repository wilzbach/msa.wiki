Just a quick start guide into coffeescript

* `@` = `this`
* `::` = `.prototype`
* (args) ->  [...] = `function (args) { [...] }`
* `p unless true` -> `if (!true) {p;}`
* CS does not require parenthesis (add them in complicated cases - it isn't Haskell)
* CS does not require semi-colons
* CS does not require a return statement (it will return the latest value used)
* indentation has a meaning (mostly a dictionary, you need to indent function blocks)
* `?` is the existence operator (-> `typeof foo !== "undefined" && foo !== null;`)
