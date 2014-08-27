Views are hierarchical

[![MSA Structure](http://i.imgur.com/HWCf22il.jpg)](http://i.imgur.com/HWCf22i.jpg)

[MSA Main view](https://github.com/greenify/biojs-vis-msa/blob/master/src/msa.coffee)
---------------

* Menu
* [Stage](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/Stage.coffee)
 - [OverviewBox](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/OverviewBlock.coffee)
 - [HeaderBlock](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/header/HeaderBlock.coffee)
    * [Conservation](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/header/ConservationView.coffee)
    * [MarkerView](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/header/MarkerView.coffee)
 - [AlignmentBody](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/AlignmentBody.coffee)
   * [LabelBlock](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/labels/LabelBlock.coffee)
     - x [LabelRowView](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/labels/LabelRowView.coffee) (Array! for each row)
        - [LabelView](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/labels/LabelView.coffee)
        - [MetaView](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/labels/MetaView.coffee)
    * [SeqBlock](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/SeqBlock.coffee)
      - x [SeqView](https://github.com/greenify/biojs-vis-msa/blob/master/src/views/SeqView.coffee) (Array! for each row)

All elements listed are views or containers of views.