> [Wiki](Home) ▸ [[Documentation]] ▸ **Headless Mode**

Vega can be run server-side using node.js to render visualizations outside the browser. When running in "headless" mode, Vega can render specifications directly to PNG (using [node-canvas](https://github.com/LearnBoost/node-canvas)) or SVG (using [jsdom](https://github.com/tmpvar/jsdom)).

## Command Line Tools

Vega includes two command line tools for converting Vega JSON specifications to rendered PNG or SVG:

* __vg2png__: `vg2png [-b basedir] vega_json_file [output_png_file]`
* __vg2svg__: `vg2svg [-b basedir] [-h] vega_json_file [output_svg_file]`

If no output file is given, the resulting PNG or SVG data will be written to standard output, and so can be piped into other applications. The programs also accept the following (optional) parameters:

* __-b__, __--base__ - [String] A base directory to use for data and image loading. For web retrieval, use `-b http://host/data/`. For files, use `-b file:///dir/data/` (absolute paths) or `-b data/` (relative paths).
* __-h__, __--header__ - [Flag] Includes XML header and DOCTYPE in SVG output (vg2svg only).

Within the Vega project directories, you can use `./bin/vg2png` or `./bin/vg2svg`. If you import Vega using npm, the commands are accessible either locally (`./node_modules/bin/vg2png`) or globally (`vg2png`) depending on how you install the Vega package.

### Examples

In the top-level Vega directory, you can run the following from the command line.

Render the bar chart example to a PNG file:
```
bin/vg2png examples/spec/bar.json bar.png
```

Render the bar chart example to an SVG file, including XML headers:
```
bin/vg2svg -h examples/spec/bar.json bar.svg
```

Render the choropleth example to a PNG file. A base directory is specified for loading data files:
```
bin/vg2png -b examples/ examples/spec/bar.json bar.svg
```

Render the arc example to SVG and pipe through svg2pdf (requires svg2pdf):
```
bin/vg2svg examples/spec/arc.json | svg2pdf > arc.pdf
```

## Using Vega in node.js Projects

To include Vega in a node project, first install it from the command line using npm (`npm install vega`) or by including `"vega"` (version 1.2.0 or higher) among the installed dependencies in your package.json file. In your node.js JavaScript code, import Vega using `require("vega")`.

### Headless Rendering

To render visualizations within node.js, you can simply use the convenience method `vg.headless.render`.

* __vg.headless.render__(opt, callback) Given an options hash that includes a Vega specification, render a visualization and return the results through the provided callback function. The `opt` hash supports the following options:

    * _spec_ - [Object] _(required)_ A valid Vega JSON specification.
    * _renderer_ - [String] _(optional)_ The renderer to use. One of
      `"canvas"` or `"svg"`.
    * _data_ - [Object] _(optional)_ A hash of named data sets to use within
      the visualization. Useful for dynamic data binding at runtime.
    
    The callback function should have the signature `function(err, result)`.
    The result parameter is an object containing the rendered result;
    reference the property `canvas` to get the resulting node-canvas instance,
    or `svg` to get the resulting SVG text.

For example, the following code will render to a canvas and return it for subsequent processing. For more about the returned canvas object, see the the [node-canvas project](https://github.com/LearnBoost/node-canvas).

```
vg.headless.render({spec: spec, renderer:"canvas"}, function(err, result) {
  if (err) { /* handle error */ }
  var canvas = result.canvas;
  // do something with the node-canvas instance...
});
```

### Custom View Handling

Internally, Vega uses a custom view class (`vg.headless.View`) for browserless rendering. For custom handling, one can use this class directly. To do so, you must pass in the appropriate view constructor factory when parsing an input specification:
```
vg.parse.spec(spec, callback, vg.headless.View.Factory)
```
Just like the standard (browser-based) Vega runtime, the callback function will be called with a chart constructor function as its sole argument. You can then instantiate new view instances in the standard fashion.

If using a headless view in `"canvas"` rendering mode, you can retrieve the current canvas via the `view.canvas()` method. If using `"svg"` rendering mode, the generated SVG can be retrieved with the `view.svg()` method. The SVG is also written to a global document instance using jsdom. You can access or modify it using `d3.select("body").select("svg")`.

If you are creating multiple SVG-based instances, you may want to manually add new `div` elements to the jsdom tree to keep the instances separate, and use the `view.el(...)` method to target the SVG output to those divs. Otherwise, the generated SVG will be written directly to the `body` element of the global document instance.