`g` is the semiglobal namespace (for this msa instance) and is used as [Mediator](http://en.wikipedia.org/wiki/Mediator_pattern) and event bus.

You can change any property of the `g` attribute.

* [config](https://github.com/greenify/biojs-vis-msa/blob/master/src/g/config.coffee)   (global user settings)
* [columns](https://github.com/greenify/biojs-vis-msa/blob/master/src/g/columns.coffee)  (properties that apply to all columns, e.g. hidden state)
* [colorscheme](https://github.com/greenify/biojs-vis-msa/blob/master/src/g/colorscheme.coffee)
* [selcol](https://github.com/greenify/biojs-vis-msa/blob/master/src/g/selection/SelectionCol.coffee)  (user selection, backbone collection)
* [vis](https://github.com/greenify/biojs-vis-msa/blob/master/src/g/visibility.coffee)  (visible subviews)
* [zoomer](https://github.com/greenify/biojs-vis-msa/blob/master/src/g/zoomer.coffee) (width, height, fontsize ...)

Every view will listen to the corresponding change events of this.

So to hide the markers, do a call like this:

```
msa.g.vis.set("conserv", false)
```

You can also predefine those properties in the msa constructor:

```
new msa({vis: {conserv: false}, ...})
```
