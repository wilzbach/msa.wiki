
1. [msa](#msa): the main class that wraps everything together
*. [algo](#algo): used algorithms
*. [bone](#bone): patched backbone version with jBone and own view type (pluginator) with children support
*. [g](#g): global configuration object
* [menu](#menu): render the menu
* [model](#model): models in the project
* [views](#views): all different views to represent the models
  * [header](#views_header): views for the header area
  * [labels](#views_labels): views for the labels area
* [utils](#utils): some common helper libs

msa.coffee <a name=msa></a>
-------------

- requirement list
- pluginator.extend ... I am guessing that pluginator is some kind of project-wide plugin framework
- initialize variables
- "g is our global Mediator. It seems to be the event dispatch system, but many requre statements refer to "./g/{subcomponent}" which may mean that "g" is just a "global" namespace
- initialize takes a "data" argument. I suppose this must be constructed and supplied by some framework definition file (coffeescript build commands for the output file products)
- several inputs come in using "opts" which I am guessing is a predefined coffeescript variable name which functions like argc/argv (c main) or @ARGV (perl)
- 2 functions defined: initialize() and render()


subpackage "algo" <a name=algo></a>
----------------

- consensuscalc (loops over seqs, residues to build consensus count (for max occupant in column) .. this is a good, simple, concrete example for illustrating code framework usage and patterns)
- identitycalc (uses consensus. consider making this configurable, since there are multiple ways of calculating identity. Example : does 'X' aligned to 'X' count? or 'X' to 'B'? or 'X' to 'A' ?)


subpackage "bone" <a name=bone></a>
------------------

- extend (prototype chain manager for subclasses)
- pluginator (add/remove/get/render views, which are tied to created DOM div elements)
- view (A UI "chunk" .. following backbone [jbone]. has options around element: model, collection, el, id, attributes, className, tagName, events.  Also handle event delegation)



subpackage "g" <a name=g></a>
--------------

- colorator (exports Model.extend .. initializing default color scheme settings "taylor")
- columns (exports Model.extend .. array for tracking hidden columns [not sure if this is usable], conservation precomputed, consensus precomputed (with weights), scaling) .. all column based data structures
- config (mouse event settings?)
- consensus (calls algo/ConsensusCalc .. but not for deep alignments(!hardcoded limit))
- visOrdering (not clear, perhaps defining global visual placement coordinates for regions)
- visibility (set of flags for show/hide options)
- zoomer (sizes and positions of Dom elements and regions, scroll position and speeds, padding, )

subpackage "menu" <a name=menu></a>
-----------------

- defaultmenu (uses a number of components from "views" ; extremely simple menu construction - it would be very acceptable to modify the menu set through modifying this code. appearance set through sass class))
- menubuilder (add "nodes" (not clear what these are), and "builds" menu (apparent "factory" design pattern use). Some behaviors set here .. styles and timeouts. Also supports submenus)

subpackage "model" <a name=models></a>
------------------

- feature (display item with text, shape, size, color, border. Defaults set)
- featurecol (not immediately clear, but seems to be a feature collection class which can be probed to find all features with a set column (x) offset. I wonder if this covers amino acid code rendering (via DOM))
- seqcollection (collection of sequence objects .. sort of obvious. However, also refers to "models" which may be sequence objects, accessed through next and prev. getMaxLength() scans all seq lengths)
- sequence (data object to hold a sequence .. name/id/seq. Contains an embedded featurecol.)

subpackage "views" <a name=views></a>
------------------

- alignmentbody (listens to events from zoomer and columns, can be rendered, and vertically resized. queries zoomer.)
- canvasfontcache (caches letters (presumably for the amino acid code drawing) .. I assume for reuse to avoid additional javascript object creations for each position .. each letter tile is a convas? seems expensive, but maybe re-use is key. This does not cache fonts .. just rendered characters))
- canvasseqblock (Big Class (relative to others). an element representing a row of residues. calculates appropriate viewport based on scroll bar and positions letter canvas elements (I think). Handles drag/drop events for residue selection. Also shows any current selections (within row I think). Some "throttling" timing is done, presumably to prevent expensive repetitive redraw actions. This may be used both for the Amino Acid letter codes and the simple color blocks in the overview display [good reuse if so])
- overviewbox (holds color scheme, drawn rectangle with fillRect (so apparently does not leverage canvasseqblock ... but maybe appropriate since no scroll bar here. But also has selection drag/drop mouse code, and selection rendering code)
- stage (links and renders the main subviews: consensus, overview, header, body)

### header <a name=views_header></a>

- header/conservationview (uses svg to plot bar chart, captures mouse events over this view)
- header/headerblock (handles consensus, identity, conservation, markers ... the bar above the alignment block I think .. markers = ruler I think .. but I'm confusd why there is focus here on scrolling left. Maybe simply to limit scrolling based on the width of the text columns to the left of the alignment .. labels and metacell are referenced)
- header/markerview (marker is ruler .. show column numbers at intervals .. senses mouse events in markers)

### labels <a name=views_labels></a>

- labels/labelblock (a collection of labelrowview objects. talks with zoomer to set alignmentscrolltop, and sends scroll events (perhaps events are propogatd from labelrows?))
- labels/labelrowview (data object holding labels and metacell, style set by sass class)
- labels/labelview (renders checkbox, id, partition, name (the left hand margin text columns), and captures mouse events (hovers and clicks))
- labels/metaview (renders gap count, identity, external URL links (uniprot), captures mouse events (hovers, mouseovers, clicks))

subpackage "utils" <a name=utils></a>
----------------------------------

- bmath (random number generation. uniqueId does not seem to be checked for uniqueness)
- color (rgb color representation conversion)
- dom (utilities for temporary dom deletions and recursive deletions)
- mouse (access mouse coordinates and mouse wheel changes)
- seqgen (creates randomized sequences (testing? / samples?))
- svg (class for rect, line, polygon and (root) svg elements)
