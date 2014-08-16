> “At a technical level, a Backbone view is simply a JavaScript object that manages a specific DOM element and its descendants.”

View
-----

```coffeescript
view = require("./view")

SimpleView = view.extend

  initialize: (data) ->
    @el.setAttribute "class", "simple_view"

  # map events to methods
  events: {
    "click": "fancy",
  }

  render: ->
    @el.textContent = "Represent the model"
    @
  
  fancy: (event) ->
    console.log "view clicked."

module.exports = SimpleView
```

View with subviews
-------------------

```coffeescript
view = require("./view")
pluginator = require("./pluginator")

ExtendedView = view.extend

  initialize: (data) ->
    @el.setAttribute "class", "extended_view"
    @addView "a", new AView()
    @addView "b", new BView()

  render: ->
    @renderSubviews()
    @

# mix and shake
pluginator.mixin ExtendedView::
module.exports = RowView
```