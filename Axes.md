> [Wiki](Home) ▸ [[Documentation]] ▸ **Axes**

Axes provide axis lines, ticks and labels to convey how a spatial range represents a data range. Simply put, axes visualize scales. Vega currently supports axes for Cartesian (rectangular) coordinates. Future versions may introduce support for polar (circular) coordinates. Similar to scales, axes can be defined either at the top-level visualization, or as part of a __group__ mark.

Axes provide three types of tick marks: major, minor and end ticks. Minor ticks use smaller lines than major ticks. End ticks appear at the edges of the scales.

## Axis Properties

* __type__ - [String] The type of axis. One of `x` or `y`.
* __scale__ - [String] The name of the scale backing the axis component.
* __orient__ - [String] The orientation of the axis. One of `top`, `bottom`, `left` or `right`. The orientation can be used to further specialize the axis type (e.g., a `y` axis oriented for the `right` edge of the chart).
* __format__ - [String] The formatting pattern for axis labels. Vega uses [D3's format pattern](https://github.com/mbostock/d3/wiki/Formatting).
* __values__ - [Array] Explicitly set the visible axis tick values.
* __subdivide__ - [Number] If provided, sets the number of minor ticks between major ticks (the value 9 results in decimal subdivision).
* __tickPadding__ [Number] The padding, in pixels, between ticks and text labels.
* __tickSize__ - [Number] The size, in pixels, of major, minor and end ticks.
* __tickSizeMajor__ - [Number] The size, in pixels, of major ticks.
* __tickSizeMinor__ - [Number] The size, in pixels, of minor ticks.
* __tickSizeEnd__ - [Number] The size, in pixels, of end ticks.
* __offset__ - [Number] The offset, in pixels, by which to displace the axis from the edge of the enclosing group or data rectangle.