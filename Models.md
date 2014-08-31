[Backbone models](http://backbonejs.org/#Model) are  used to describe the data.

You can modify the model with [get](http://backbonejs.org/#Model-get) and [set](http://backbonejs.org/#Model-set).

[Sequence](https://github.com/greenify/biojs-vis-msa/blob/master/src/model/Sequence.coffee)
---------

```
name: "" (alphanumeric string)
id: "" (unique!)
seq: "" (e.g. AZEDNNM)
```

[SeqCollection](https://github.com/greenify/biojs-vis-msa/blob/master/src/model/SequenceCol.coffee)
-------------

[Collection](http://backbonejs.org/#Collection) of sequences.

example obj.
```
[{id: 1, name: "i1", seq: "ABC"},
{id: 2, name: "i2", seq: "DEF"}]
```

Cool stuff you can do:
```
msa.seqs.pluck('id') // [1,2] (mapping)
msa.seqs.max(function(el){ el.get('name').length)) //  i2 (longest name)
msa.seqs.reduce(function(memo, el){ return memo += el.get('seq') } // ABCDEF (reducing)
```

There is even more possible - check it [out](http://backbonejs.org/#Collection).
