> [Wiki](Home) ▸ [[Documentation]] ▸ **Runtime**

The Vega runtime takes a Vega spec as input, parses it, and generates an interactive visualization in your browser using HTML5 technologies.

## Basic Use

First, you'll need to create an HTML document to house your Vega visualization. Here's a basic scaffolding:

```html
<html>
  <head>
    <title>Vega Scaffolding</title>
    <link rel="stylesheet" href="http://trifacta.github.com/vega/css/vega.css"/>
    <script src="http://trifacta.github.com/vega/d3.v3.min.js"></script>
    <script src="http://trifacta.github.com/vega/vega.js"></script>
  </head>
  <body>
    <div id="vis"></div>
  </body>
<script type="text/javascript">
// parse a spec and create a visualization view
function parse(spec) {
  vg.parse.spec(spec, function(chart) { chart("#vis").update(); });
}
parse("url/to/your/vega/spec.json"):
</script>
</html>
```

The HTML headers import the necessary libraries (D3 and Vega) and standard Vega CSS definitions. The main starting point is then the method `vg.parse.spec`, which takes either a Vega JSON specification or a URL as input. The specification file is then loaded and parsed into a chart component.

Assuming no errors occur, the compiled chart component is returned by a callback. The callback argument `chart` above is a function that serves as a constructor for new chart instances. This constructor takes up to two arguments: the first is a reference to the DOM element that should contain the chart, and the second is an (optional) object containing named data sets. The data argument can be used to bind data sets at runtime for dynamic, reusable chart components. Only data sets whose names match definitions in the Vega specification will be considered.

Once the visualization component has been instantiated and configured, the `update()` method initiates visual encoding and rendering.

## View Component API

The `chart` constructor returns an instance of `vg.View`, which provides an API for further runtime customization of the visualization, including the addition of event listeners for interaction.

API Details TODO.