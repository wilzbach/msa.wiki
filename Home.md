Welcome to the MSA wiki!
This wiki is also open source and even you can edit it :)

Here is a list of pointers that help you to understand the structure of this project.

__new__: This [talk](https://docs.google.com/presentation/d/11_TGbGBuhGfc4lwhRWEmM99LC8_JtBkAer7QeSY-SiY/) gives a introduction into the Model-View concept used in this MSA viewer

Important concepts
-----------------

* [Events](Events)
* [G(lobals)](g(lobals)) (Config objects)
* [Models](Models)
* [Structure](Structure)
* [Views](Views)

New to the MSA
--------------

* [CoffeeScript 101](CoffeeScript-101)
* [Dependencies](Dependencies)
* [Tools](Tools) (over the tools used)
* [Package overview](Package-list)

Customizing
------------

A good way to start is to have a look at the [menu](https://github.com/greenify/biojs-vis-msa/tree/master/src/menu/views) calls. Basically these calls show you how to interact with the MSA viewer.

The TOP-3 attributes of the MSA instance are:

* [`seqs`](Models) the sequences (a Backbone [Collection](http://backbonejs.org/#Collection)) 
* `el` the element itself
* [`g`](g(lobals)) globals you might want to change interactively.

Help and support
---------------

Either have a look whether your question is already answered:

* [User manual](User-manual)
* [FAQ](FAQ)

Otherwise ping us on #biojs, [gitter](https://gitter.im/greenify/biojs-vis-msa)
For plain old email conversation, use this [contact info](https://www.npmjs.org/~greenify).