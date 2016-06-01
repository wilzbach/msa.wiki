Welcome to the MSAViewer wiki!

This wiki is also open source and even you can edit it :)

Information for Users
--------------------------

The MSAViewer is a quick and easy visualization and analysis tool for Multiple Sequence Alignment (MSA) data of any size. 
The [User manual](User-manual) page provides information on how to use the MSAViewer and described its core features including interactive navigation through the alignment, application of popular color schemes, sorting, selecting and filtering. 

Information for Developers
--------------------------

### Important concepts

* [Events](Events)
* [G(lobals)](g(lobals)) (Config objects)
* [Models](Models)
* [Structure](Structure)
* [Views](Views)

__new__: This [talk](https://docs.google.com/presentation/d/11_TGbGBuhGfc4lwhRWEmM99LC8_JtBkAer7QeSY-SiY/) gives a introduction into the Model-View concept used in this MSA viewer

### New to the MSA

* [Dependencies](Dependencies)
* [Tools](Tools) (over the tools used)
* [Package overview](Package-list)

### Customizing

A good way to start is to have a look at the [menu](https://github.com/greenify/biojs-vis-msa/tree/master/src/menu/views) calls. Basically these calls show you how to interact with the MSA viewer.

The TOP-3 attributes of the MSA instance are:

* [`seqs`](Models) the sequences (a Backbone [Collection](http://backbonejs.org/#Collection)) 
* `el` the element itself
* [`g`](g(lobals)) globals you might want to change interactively.

### Packages used by MSAViewer

* tnt - phylogenetic tree visualization
* stat.seqs - consensus sequence calculation and visaualization
* xxx - sequence logo visualization

Help and Support
---------------

* Don't hesitate to open issue on [Github](https://github.com/wilzbach/msa/issues/new)
* Feel free to ping us on the [Gitter live chat](https://gitter.im/msa/msa)