A visualization is the top-level object in Vega, and is the container for all visual elements. A visualization consists of a rectangular canvas (the space in which the visual elements reside) and a viewport (a window on to that canvas). In most cases the two are the same size; if the viewport is smaller then the region should be scrollable.

Within the visualization is a sub-region called the "data rectangle". All marks reside within the data rectangle. By default the data rectangle fills up the full canvas. Optional padding adds space between the borders of the canvas and data rectangle into which axes can be placed. Note that the total width and height of a visualization is determined by the data rectangle size and padding values.

_Visualization Properties_
* __name__ - [String] A unique name for the visualization specification.
* __width__ - [Integer] The total width, in pixels, of the data rectangle.
* __height__ - [Integer] The total height, in pixels, of the data rectangle.
* __viewport__ - [Array<Integer>] The width and height of the on-screen viewport, in pixels. If necessary, clipping and scrolling will be applied.
* __padding__ - [Number | Object] The internal padding, in pixels, from the edge of the visualization canvas to the data rectangle. If an object is provided, it must include {top, left, right, bottom} properties.
* __duration__ - [Number] The default transition duration, in milliseconds. This value may be overridden by mark-specific transition parameters.

The other major components of a visualization are:

* __data__ - [Array<Data>] Definitions of data to visualize. See the [[Data]] page.
* __scales__ - [Array<Scales>] Scale transform definitions (optional). See the [[Scales]] page.
* __axes__ - [Array<Axes>] Axis definitions (optional). See the [[Axes]] page.
* __marks__ - [Array<Marks>] Graphical mark definitions. See the [[Marks]] page.