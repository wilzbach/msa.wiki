There are three different types of selection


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