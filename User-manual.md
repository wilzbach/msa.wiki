
Input Data:
-----------
Data files can be provided to the MSAViewer via URL, file upload or through drag & drop.

1. MSA in FASTA or CLUSTAL formats. Example file in CLUSTAL format.
2. Sequence annotation in GFFv3 or JalView format. Example file in GFFv3 format.
3. Phylogenetic tree in Newick format. Example file in Newick format.

Once the MSA file is uploaded, the alignment can be visualized in two panels: the main panel and the overview (bird’s eye view) panel.

User’s control:
---------------

### Import

allows input file upload from an URL, disc drive or by drag & drop

### Sorting

alignment sorting by unique sequence identifiers, by sequence labels, sequences, sequence identity to the consensus sequence (calculated on the fly and is built of most frequent bases at each position of the alignment), and/or by the percentage of gaps. Also once the consensus sequence is calculated (triggered through the ‘Extras’ button -> ‘add consensus seq’), it can be put on top of the alignment

###  Filter
hide sequences and/or columns by a certain percent of sequence identity, by certain percentage of gaps or by selection

### Selection

search an alignment for a motif using a regular expression (e.g. K(K|R)RK for a nuclear localization signal) or invert the selection of columns and/or rows

### Vis. elements

show or hide the overview panel, the sequence logo representation of the alignment, meta information (i.e. the percentage of gaps and the sequence identity to the consensus sequence), a histogram representation of gaps and/or of amino acid conservation at each column in the alignment. Furthermore, column numbers, sequence counts and sequence labels can be shown/hidden from the visualization. 
You can use your `ctrlKey` or `metaKey` to select multiple residues, columns or sequences.

### Color scheme

choose one of the 15 pre-defined color schemes or select to use none

### Extras

allows adding the consensus sequence (composed of most frequent bases at each position in the alignment), increasing or decreasing the font size, or navigating to a certain column number through clicking on “jump to a column”

### Export

export the URL of the visualization for e.g. embedding it in your own website or as a high quality image. Exported can also be the entire alignment, selected sequences (both in FASTA format), or annotation features (in GFF format). Furthermore, the alignment can be viewed in JalView, which is launched automatically.