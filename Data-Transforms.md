> [Wiki](Home) ▸ [[Documentation]] ▸ **Data Transforms**

A data transform performs operations on a data set prior to visualization. Common examples include filtering and grouping (e.g., group data points with the same stock ticker for plotting as separate lines). Other examples include layout functions (e.g., streamgraphs, treemaps, graph layout) that are run prior to mark encoding.

## Data Manipulation Transforms

These transforms can be used to manipulate the data: to filter and sort elements, form groups, and merge different data sets together.

### array
### copy
### facet
### filter
### flatten
### sort
### stats
### unique
### zip

## Visual Encoding Transformations

These transforms can be used to create more advanced visualizations, including layout algorithms and geographic projections.

### force
### geo
### geopath
### link
### pie
### stack

### treemap

Computes a squarified [treemap](http://en.wikipedia.org/wiki/Treemapping) layout. The __treemap__ transform is intended for visualizing hierarchical or faceted data with the __rect__ mark type.

_Properties_
* __padding__ [Number | Array<Number>] - The padding (in pixels) to provide around internal nodes in the treemap. For example, this might be used to create space to label the internal nodes. The padding value can either be a single number or an array of four numbers [top, right, bottom, left]. The default padding is zero pixels.
* __ratio__ [Number] - The target aspect ratio for the layout to optimize. The default value is the golden ratio, (1 + sqrt(5))/2 =~ 1.618.
* __round__ [Boolean] - If true, treemap cell dimensions will be rounded to integer pixels.
* __size__ [Array<Number>] - The dimensions [width, height] of the treemap layout. Defaults to the width and height of the data rectangle.
* __sticky__ [Boolean] - If true, repeated runs of the treemap will use cached partition boundaries. This results in smoother transition animations, at the cost of unoptimized aspect ratios. If _sticky_ is used, _do not_ reuse the same treemap encoder instance across data sets.
* __value__ [Field] - The values to use to determine the area of each leaf-level treemap cell.

_Output_

By default, the treemap layout sets the following values on each datum:
* __x__, __y__, __width__, __height__

### wordcloud