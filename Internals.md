The goal of this document is to orient the reader to the internal structure of Vega. It assumes a general familiarity with js, and assumes that you are reading it along with the vega source code. 

To get started, it's helpful to be familiar with the overall conventions for how the source files are organised:

* All functions and objects live in the `vg` "namespace" (i.e. a js object). Each directory creates it's own namespace object (`vg.dir`) in `_package.js`. Smaller functions and constants are created in `dir/_package.js`.

* Otherwise, each file creates a single function (if it starts with a lower case letter) or a class (if it starts with an upper case letter) called `vg.dir.filename`.

* IIFE (immediately invoked function evaluation) is used extensively to control function/object visibility. Internal functions look like `function xxx(...) {...}`. External functions are either defined directly, or are the first function in file, and are the object returned by IIFE. Exported methods look like `prototype.xxx = function(...) {...}`.

* `setTimeout(callback, 1)` common pattern to ensure asynchronous callback is run on next tick. Node has a special function for this: `process.nextTick(callback)`.

Next, recall that vega plots are usually initiated by code like:

```js
function parse(uri) {
  vg.parse.spec(uri, function(chart) { view = chart({el:"#vis"}).update(); });
}
parse("uri/to/your/vega/spec.json");
```

(this is somewhat sloppy js code, but it makes the view object available at the top-level, and hence available for interactive exploration in the console)

Parsing and updating are the two key external entry points into Vega. These are described in more depth below, along with the important objects that they use.

## Parsing (`parse/spec.js`)

Parsing turns the json spec into a `View` object, replacing many properties with callbacks. Vega is designed around a clean separation between spec and data so that changing data performs minimal recomputation - this means that during the parsing phase the data is loaded, but not otherwise used to inform the plot.

`vg.parse.spec(spec, callback)`: coordinates parsing of all spec components, taking a json spec object and a callback function (called with View object) as inputs. This function returns nothing; instead the View output must be captured through the callback (this is necessary because loading data is asynchronous).

The components of the spec are parsed as follows:
  
1. `width`, `height` and `viewport` are extracted as-is from the json spec

2. `padding` is parsed with `vg.parse.padding(padding)`

3. `marks` is parsed with `vg.parse.marks(spec, width, height)`. This abstracts away the difference between the top level marks container and a group mark, by creating a new mark object with type "group", and with height, width, scales, axes, legends and marks from the top-level spec object. 

    1. Each mark is then parsed with `vg.parse.mark(mark)`

        1. Each element of `properties` is parsed with `vg.parse.properties(property)`, which converts the property spec into a function with arguments `item`, `group` and `trans`. This function is called during scene graph encoding, and modifies the properties of the `item`.
        
        2. The `from` element is parsed with `vg.parse.dataflow(from)`, creating a closure with arguments `db`, `group` and `parentData` that looks up the data from name and transform when needed.
        
        3. If the mark is a group, `vg.parse.mark` is called recursively for each enclosed `mark` element.

4. `data` is parsed with `vg.parse.data(spec.data, callback)`.  

    1. Each element of `data` is loaded as appropriate for its type. Remote loading happens asynchronously, so each attempt increments an internal `count`, which is decremented upon loading success or failure. 

    2. The model object contains the original data specification (now called `defs`), a map of loaded datasets indexed by their names (`load`), a map of datasets that are transformation of others (`source`) and a set of dataflow closures for transformed datasets (`flow`).

    3. When `count` is zero, the callback is activated on the next process tick, and the model object is returned.  (If this was in node, you'd [use nextTick](http://stackoverflow.com/questions/8112914) instead)

5. `scales`, `axes` and `legends` are not parsed at this point, but are instead added to the top-level group mark, and will be parsed every time the data is updated.

## View object (`core/View.js`)

The callback is called with a single argument, the View object. 

The view object is created by combining the parsed spec object (now called the plot definition) with [run-time options](https://github.com/trifacta/vega/wiki/Runtime#view-component-api). It happens in two steps: first a constructor function is created by supplying the parsed spec to a ViewFactory, which is either supplied to `vg.parse.spec`, or defaults to `vg.ViewFactory` (defined in `core/View.js` and `headless/View.js`). A view factory is a closure with one arg, run-time options.

The constructor:

1. Sets values `width`, `height`, `padding` and `viewport` from the def.

2. Creates appropriate renderer as requested by `opt.renderer` (e.g., either `"canvas"` or `"svg"`).

3. Generates a model object (described below) from the height, width, plot definition and data. Each data set is ingested by `vg.data.ingest()` (found in `data/_package.js`)

5. The appropriate DOM node is `initialize()`d.

## Model object (`core/Model.js`)

The model object is in charge of managing the connection between the data and plot definition, and creating the scene graph. It is initialised with data during the creation of the view, but most of the action happens when the plot is updated (see below): the model is built and encoded, then rendered by the view. Rendering is dispatched to the appropriate renderer (svg or canvas), given the full scene graph from the model, and optionally, the parts of the scene graph that should be re-rendered.

The key methods of the Model are:

* `data()`: given a data definition object (as created by `vg.parse.data`), this function...

* `build()`: generates the scene graph `vg.scene.build.call(model, marks definition, parent data for the plot, current scene graph)`

* `encode()`: `vg.scene.encode.call(m, scene, defs.marks, trans, request, item)`

## Scene graph (`scene/`)

The scene graph is a data structure that manages transitions between data sets - it is a tree with the same structure as the marks (only group marks can be branches), and each node contains a list with one element per data row. Every time the data is updated, the scene graph figures out which rows are added, deleted or updated.

[Jeff Heer's comments on the vega mailing list](https://groups.google.com/d/msg/vega-js/WjcW861zXx4/PXSq8KyjHv4J)

The scene graph is created by `vg.scene.build()`, which:

1. Creates a node in the scene graph using `buildNode()`.  A node is a map containing the mark definition (`def`), the mark type `marktype`, and whether or not it's interactive (`interactive`). It also has an array of `items`, one element for each row of the data.

2. Populates the children of the node with `buildItems()`. This create an item in the scene graph for each row of the data, with the status property indicating whether it is added (`ENTER`), updated (`UPDATE`) or deleted (`EXIT`).

3. Defines the transition behaviour with `buildTrans()`

4. If the mark is a group, copy the scales (if needed) and recurse across the children with `buildGroup()`. Copying the scales ensures animated transitions behave correctly (e.g., entering items are first positioned according to the previous scale, then animated to the current scale along with the updating items).

The scene graph is encoded by `vg.scene.encode()`, which evaluates the appropriate vega spec property (enter, update, exit) for each row in the dataset, updating the data structure as appropriate (`ENTER` -> `UPDATE`, `EXIT` -> deleted from scene graph). It switches between `encode()` and `update()` depending on the number of arguments (5 or 3 respectively). `encodeGroup()` operates recursively as well as updating scales (`vg.parse.scales()`), axes (`vg.parse.axes()`) and legends (`vg.parse.legends()`). 

Alternatively `vg.scene.encode()` can be passed a custom request which is used to call the `request` property. Requests are used to update selected items in-place (for example, upon mouse hover), avoiding a costly re-encoding of the full scene.

## Update

With these objects in place, `View.update()` is relatively simple. It:

* builds the model, if needed
* encodes the spec, modifying the properties of the scene graph objects
* renders the scene graph, by dispatching to a renderer

Now it serves to describe how the renderer works.

## Renderer (`svg/Renderer.js`, `canvas/Renderer.js`)

Both renderers have a context (`_ctx`) object on which the actual rendering methods are invoked. The key method is `.render(scene, scene items)` which sets up bounds and then calls `.draw()`.

`.draw()` looks up the specific drawing method from the `draw` element of `vg.canvas/svg.marks`, an internal function defined in the same file. This function is called for each encoded item in the graph, and is in charge of generating declarative svg (with d3) or calling canvas methods to actually do the drawing.