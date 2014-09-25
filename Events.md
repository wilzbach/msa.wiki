### Event system

This component behaves according to the [BioJS 2 events guidelines](https://github.com/biojs/biojs2/wiki/Event-systems). This means that the (1) Observer pattern is used and (2) the function have the same name `on`, `off`, `once`.

However this component uses the mediator pattern, so you might listen to `g` - the event bus.

If you are trying to understand the Event handling of the views, this is mostly [delegated by Backbone](http://backbonejs.org/#View-delegateEvents).


#### Rows

```ruby
# residues
msa.on "residue:click", (data) ->
msa.on "residue:mousein", (data) ->
msa.on "residue:mouseout", (data) ->
```
data consists of

```ruby
seqId: row
rowPos: columnid
evt: original event
```

#### Rows

```ruby
# rows (click done by the label)
msa.on "row:click", (data) ->
msa.on "row:mousein", (data) ->
msa.on "row:mouseout", (data) ->
```

#### Columns

```ruby
# click done by the
msa.on "column:click", (data) ->
msa.on "column:mousein", (data) ->
msa.on "column:mouseout", (data) ->
```

#### Meta info

```ruby
msa.on "meta:click", (data) ->
msa.on "meta:mousein", (data) ->
msa.on "meta:mouseout", (data) ->
```

#### Sequence events

```ruby
msa.on "seq:add" # data = sequence object
```

#### Further events

```ruby
msa.on "redraw"
```

You can also listen to any change of any model. See Backbone [`listenTo`](http://backbonejs.org/#View-extend) for more details.

```
msa.g.zoomer.on "change:visibleText" (model,property) ->
```