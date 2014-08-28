There are three different types of selection

[See the source](https://github.com/greenify/biojs-vis-msa/tree/master/src/g/selection).

1) RowSelection
-----------------

```
seqId: <string>
```

2) ColumnSelection
-------------------

```
xStart: <int>
xEnd: <int>
```

Example [bin](http://jsbin.com/sesufi/1/edit).


3) PosSelection (combination of Column and Row)
-------------------------------------------------

```
seqId: <string>
xStart: <int>
xEnd: <int>
```
The global selection obj is `msa.selcol`. It is a [Backbone collection](http://backbonejs.org/#Collection).

```
msa.selcol.add(<selection>])
msa.selcol.reset([<selection>])
```

An example JSBin for a [PosSelection](http://jsbin.com/pagociwixako/1/edit)