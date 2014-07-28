> [Wiki](Home) ▸ [[Documentation]] ▸ **Data Transforms**

A data transform performs operations on a data set prior to visualization. Common examples include filtering and grouping (e.g., group data points with the same stock ticker for plotting as separate lines). Other examples include layout functions (e.g., stream graphs, treemaps, graph layout) that are run prior to mark encoding.

In Vega, transformation is described as a [data property](https://github.com/trifacta/vega/wiki/Data#data-properties) or a property of marks's [`from` property](https://github.com/trifacta/vega/wiki/Marks#wiki-top-level-mark-properties). All transform definitions must include a `"type"` parameter, which specifies the transform to apply. Each transform then has a set of transform-specific parameters. Transformation workflows are defined as an array of transforms; each transform is then evaluated in the specified order.  

For example, transformations can be added to Vega's data spec:

```
  "data":[
    {
      "name": "stats",
      "source": "table",
      "transform": [
        {"type": "facet", "keys": ["data.x"]},
        {"type": "stats", "value": "data.y"}
      ]
    },
    ...
  ]
```

or added to marks's `from` property:
```
  "marks": [
    {
      "type": "group",
      "from": {
        "data": "fields",
        "transform": [{"type": "cross"}]
      },
      ...
    }
  ],
```
(From [the Scatterplot Matrix Example](http://trifacta.github.io/vega/editor/index.html?spec=scatter_matrix))

Many transforms accept data attributes, or fields (denoted below as "Field"), as parameters. Data field parameters are strings that describe either individual attributes (e.g., `"index"`) or access paths (e.g., `"data.price"`). Data fields can also access array indices: for example `"data.list.0"` is equivalent to `data.list[0]` in normal JavaScript.

## Data Manipulation Transforms

These **transforms** can be used to manipulate the data: to filter and sort elements, form groups, and merge different data sets together.

**Data Manipulation Transforms**:
[array](#-array), [copy](#-copy), [cross](#-cross), [facet](#-facet), [filter](#-filter), [flatten](#-flatten), [fold](#-fold), [formula](#-formula), [slice](#-slice), [sort](#-sort), [stats](#-stats), [truncate](#-truncate), [unique](#-unique), [window](#-window), [zip](#-zip)

-----
### ▸ array

Map a data object to an array of selected values.

_Properties_
* __fields__ - [Array&lt;Field&gt;] An array of field references to copy into an array, preserving the order specified.

_Output_

The __array__ transform outputs a new array instance for each datum.

_Example_

```json
{"type": "array", "fields": ["data.x", "data.y"]}
```
This example generates new 2-element arrays containing the `data.x` and `data.y` values, in that order.

-----
### ▸ copy

Copies values within a sub-element to the top-level data object. This can be useful for "promoting" raw input values to fields on the wrapping data object.

_Properties_
* __from__ - [Field] The name of the object to copy values from.
* __fields__ - [Array&lt;String&gt;] The individual field values to copy.
* __as__ - [Array&lt;String&gt;] The name field names to copy the values to. This array must be identical in length to the _fields_ parameter.

_Output_

The __copy__ transform will populate the requested _fields_ in the top-level of the datum.

_Example_

```json
{"type": "copy", "from": "data", "fields": ["source", "target"]}
```
This example copies the fields `data.source` and `data.target` to the top-level datum. This particular example can be useful for defining source and target fields on network edges.

-----
### ▸ cross

Compute the cross-product of two data sets.

_Properties_
* __with__ - [String] The name of the secondary data set to cross with the primary data. If unspecified, the primary data is crossed with itself.
* __diagonal__ [Boolean] If false, items along the "diagonal" of the cross-product (those elements with the same index in their respective array) will _not_ be included in the output. This parameter is true by default.

_Output_

The __cross__ transform outputs an array of data objects with two properties: one containing an item from the primary data set (named `a` by default), and an item from the secondary data set (named `b` by default). These names can be changed by setting the transforms output map. For example, the parameter `"output": {"left":"thing1", "right":"thing2"}`, causes the properties `thing1` and `thing2` to be used instead of `a` and `b`.

_Example_

```json
{"type": "cross", "diagonal": false}
```
This example crosses a data set with itself, ignoring entries with the same indices (e.g., along the diagonal). If the input data is `[1, 2, 3]`, then the __cross__ transform will output:
```json
[
  {"a":1, "b":2},
  {"a":1, "b":3},
  {"a":2, "b":1},
  {"a":2, "b":3},
  {"a":3, "b":1},
  {"a":3, "b":2},
]
```

-----
### ▸ facet

Organizes a data set into groups or "facets". The __facet__ transform is useful for creating collections of data that are then passed along to group marks to create hierarchical structure in a visualization. It can also be used (in conjunction with the __stats__ transform) to compute descriptive statistics over subgroups of data. In this sense, it is similar to a "group by" operation in SQL.

_Properties_
* __keys__ - [Array&lt;Field&gt;] The fields to use as keys. Each unique set of key values corresponds to a single facet in the output.
* __sort__ - [String | Array&lt;String&gt;] Optional sort criteria to use for sorting values within each facet.

_Output_

The __facet__ transform returns a transformed data set organized into facets. Vega uses a standardized data structure for representing hierarchical or faceted data, which consists of a hierarchy of objects with __key__ and __values__ properties.

_Example_

```json
{"type": "facet", "keys": ["data.category"]}
```
Facets the data according to the values of the `data.category` attribute. Given the following input data:

```
[
  {"category":"A", "value":0},
  {"category":"B", "value":1},
  {"category":"A", "value":2},
  {"category":"B", "value":3}
]
```

The facet transform produces a hierarchical collection of data arrays:
```
{
  "values": [
    {
       "key": "A",
       "keys": ["A"],
       "values": [{"category":"A", "value":0}, {"category":"A", "value":2}]
    },
    {
      "key": "B",
      "keys": ["B"],
      "values": [{"category":"B", "value":1}, {"category":"B", "value":3}]
    }
  ]
}
```

Each facet (group) is bundled into a "sentinel" object that includes:
* A string concatenating all key values (`key`). This can be useful in conjunction with ordinal scales.
* An ordered array of individual key values (`keys`).
* The array of grouped data objects (`values`).

When a faceted data set is the input data for a group mark, Vega will automatically lookup the `values` array and pass it down as the data source for any marks contained within each enclosing group mark instance.

-----
### ▸ filter

Filters elements from a data set to remove unwanted items.

_Properties_
* __test__ - [String] A string containing an expression (in JavaScript syntax) for the filter predicate. The expression language includes the variable `d`, corresponding to the current data object. All methods and constants of the JavaScript `Math` object are also supported (no prefix required).

_Output_

The __filter__ transform returns a new data set containing only elements that match the filter _test_.

_Examples_

```json
{"type": "filter", "test": "d.data.x > 10"}
```
This example retains only data elements for which the field `data.x` is greater than 10.

```json
{"type": "filter", "test": "log(d.data.y)/LN10 > 2"}
```
This example retains only data elements for which the base-10 logarithm of `data.y` is greater than 2.

-----
### ▸ flatten

Converts a faceted or hierarchical data set back into a flat, tabular structure.

_Properties_
_None_

_Output_

The __flatten__ transform returns an array of flattened data values.

_Example_

```json
{"type": "flatten"}
```
Flattens a faceted or tree data set.

-----
### ▸ fold

Collapse ("fold") one or more data properties into two properties: a key property (containing the original data property name) and a value property (containing the data value). The __fold__ transform is useful for mapping matrix or cross-tabulation data into a standardized format.

_Properties_
* __fields__ - [Array&lt;Field&gt;] An array of field references indicating the data properties to fold.

_Output_

The __fold__ transform outputs a new array of data objects, each with four properties: `index` (a counter from 0 up), `data` (an original input data object), `key` (an extracted property name), and `value` (an extracted data value).

_Example_

```json
{"type": "fold", "fields": ["data.gold", "data.silver"]}
```
This example folds the `data.gold` and `data.silver` properties. Given the following input data:
```json
[
  {"data": {"country": "USA", "gold":10, "silver":20}}, 
  {"data": {"country": "Canada", "gold":7, "silver":26}}
]
```
this example will produce the following output:
```json
[
  {"index": 0, "key":"data.gold", "value":10, "data": {"country": "USA", "gold":10, "silver":20}},
  {"index": 1, "key":"data.silver", "value":20, "data": {"country": "USA", ...}},
  {"index": 2, "key":"data.gold", "value":7, "data": {"country": "Canada", ...}},
  {"index": 3, "key":"data.silver", "value":26, "data": {"country": "Canada", ...}}
]
```

-----
### ▸ formula

Extends data elements with new values according to a calculation formula.

_Properties_
* __field__ - [String] The property name in which to store the computed formula value.
* __expr__ - [String] A string containing an expression (in JavaScript syntax) for the formula. The expression language includes the variable `d`, corresponding to the current data object. All methods and constants of the JavaScript `Math` object are also supported (no prefix required).

_Output_

The __formula__ transform returns the input data set, with each element extended with the computed formula value.

_Examples_

```json
{"type": "formula", "field": "logx", "expr": "log(d.data.x)/LN10"}
```
This example computes the base-10 logarithm of `data.x` and stores the result on each datum as the `"logx"` property.

```json
{"type": "formula", "field": "xy", "expr": "abs(d.data.x * d.data.y)"}
```
This example computes the absolute value of `data.x` times `data.y`, and stores the result on each datum as the `"xy"` property.

-----
### ▸ slice

"Slices" an array to produce a subset of the input data.

_Properties_
* __by__ - [Number | Array[Number] | String] Indicates the sub-array of data to copy. For example, `3` will copy everything from the third element onwards, `-2` will copy the last two elements, `[3, 7]` will copy elements three through seven, exclusive. There are also three special options: `"max"`, `"min"`, and `"median"`, which extract a single element (either the max, min or median value) according to the __field__ parameter.
* __field__ - [Field] The data field for which to copy the maximum, minimum or median value, as specified by the __by__ parameter. This parameter has no effect if the __by__ parameter is not one of `"max"`, `"min"`, or `"median"`.

_Output_

The __slice__ transform outputs a new array instance containing a subset of the input array.

_Examples_

```json
{"type": "slice", "by": 3}
```
Copy the data, except for the first three elements.

```json
{"type": "slice", "by": -3}
```
Copy the last three elements of the input data.

```json
{"type": "slice", "by": [2,10]}
```
Copy elements two through ten of the input data.

```json
{"type": "slice", "by": "min", "field": "data.score"}
```
Copies only the element with the minimum value of `data.score`.

-----
### ▸ sort

Sorts the values of a data set (whether it be flat or faceted).

_Properties_
* __by__ - [Field | Array&lt;Field&gt;] A list of fields to use as sort criteria. By default, ascending order is assumed. Field names may be prepended with a "-" (minus) character to indicate descending order.

_Output_

The __sort__ transform returns the input data set with elements sorted in place.

_Example_

```json
{"type": "sort", "by": "-index"}
```
This example sorts a data set in descending order by the value of the `index` field.

-----
### ▸ stats

Computes descriptive statistics for a data set. If the data set is faceted, this transform will compute stats separately for each facet. By default, the __stats__ operator computes minimum, maximum, sum, mean (average), sample variance and sample standard deviation statistics.

_Properties_
* __value__ - [Field] The field for which to compute the statistics. This field should contain quantitative values.
* __median__ - [Boolean] If true, the median statistic will also be computed.
* __assign__ - [Boolean] If true, a `stats` property will be added to each individual data element. This property references an object containing all the computed statistics. This option is useful if you want construct downstream formulas that reference both individual values and aggregate statistics.

_Output_

By default, the __stats__ transform sets the following values on each datum:
* __count__, __min__, __max__, __sum__, __mean__, __variance__, __stdev__

In addition, a __median__ property may be included if requested.

If the data set is faceted, the statistics will be stored on each facet's root element. If the input data is flat, the __stats__ transform will return a new object with the statistics values.

_Example_

```json
{"type": "stats", "median": true}
```
This example computes descriptive statistics, including the median.

-----
### ▸ truncate

Truncates (shortens) a string to specified length.

_Properties_
* __value__ - [Field] The field containing the string value to truncate.
* __output__ - [String] The name of the field in which to store the truncated value. Defaults to `"truncate"`.
* __limit__ - [Number] The maximum length of the truncated string.
* __position__ - [String] The position in the string from which to remove text. One of `"left"`, `"middle"` or `"right"` (the default).
* __ellipsis__ - [String] The text to use as an ellipsis for truncated text. Defaults to `"..."`.
* __wordbreak__ - [Boolean] If true, the truncation algorithm will truncate along word boundaries.

_Output_

The __truncate__ transform adds a new property to the input data, whose name is determined by the __output__ parameter.

_Example_

```json
{"type": "truncate", "value": "data.text", "output": "text", "limit": 50, "wordbreak": true}
```
Truncates the text in the field `data.text` to 50 characters, respecting word breaks, and stores the result in the `text` field of the data element.

-----
### ▸ unique

Given an input data set, constructs a new data set containing the unique values for a requested field.

_Properties_
* __field__ - [Field] The data field for which to compute unique values.
* __as__ - [String] The field name under which to store the unique values in the new data set.

_Output_

The __unique__ transform produces a new data set consisting of objects with a single defined property, named according to the _as_ parameter.

_Example_

```json
{"type": "unique", "field": "data.category", "as": "value"}
```
This example extracts all unique values of `data.category` in the input data, and produces a new data set in which each object contains a unique value in the `value` property.

-----
### ▸ window

Performs a "sliding window" over a data array and outputs each window frame.

_Properties_
* __size__ - [Number] The size (in number of elements) of the sliding window. Defaults to `2`.
* __step__ - [Number] The step size (in number of elements) by which to advance the window per frame. Defaults to `1`.

_Output_

The __window__ transform outputs a faceted data set, where each facet contains one frame of the sliding window.

_Example_

```json
{"type": "window", "size": 2, "step": 1}
```
Returns all consecutive pairs of elements in the data set.

```json
{"type": "window", "size": 3, "step": 2}
```
Returns triples (three consecutive elements) in the data set, such that the last value of the previous triple is first value in the next triple (because the step size is 2).

-----
### ▸ zip

Merges two data sets together according to a provided join key. If no join key is provided, the data sets are merged by their indices. In essence, __zip__ extends a data set with values from another data set. When matching by index and the secondary (`with`) data set is shorter than the primary data set, the zip transform will cycle through values.

_Properties_
* __with__ - [String] The name of the secondary data set to "zip" with the current, primary data set.
* __as__ - [String] The name of the field in which to store the secondary data set values.
* __key__ - [Field] The field in the primary data set to match against the secondary data set.
* __withKey__ [Field] The field in the secondary data set to match against the primary data set.
* __default__ - [*] A default value to use if no matching key value is found. If not specified `undefined` is used as the default value. The default value is applied only when key values are specified. It will not be used when matching by index.

_Output_

The __zip__ transform extends the primary data set with values from a matching member of the secondary ("`with`") data set, and stores the value from the secondary data in the field specified by the _as_ parameter.

_Example_  (from [Choropleth Example](http://trifacta.github.io/vega/editor/index.html?spec=choropleth))

```json
{
  "type": "zip",
  "key": "data.id",
  "with": "unemp",
  "withKey": "data.id",
  "as": "value",
  "default": null
}
```
This example matches records in the input data with records in the data set named "unemployment", where the values of `data.id` (primary data) and `data.key` (secondary data) match. Matching values in the secondary data are added to the primary data in the field named "value".

## Visual Encoding Transforms

Visual encoding transforms can be used to create more advanced visualizations, including layout algorithms and geographic projections.

**Visual Encoding Transforms**:
[force](#-force), [geo](#-geo), [geopath](#-geopath), [link](#-link), [pie](#-pie), [stack](#-stack), [treemap](#-treemap), [wordcloud](#-wordcloud)

-----
### ▸ force

Performs force-directed layout for network data. Force-directed layouts treat nodes as charged particles and edges (links among nodes) as springs, and uses a physics simulation to determine node positions. The __force__ transform acts on two data sets: one containing nodes and one containing links. Apply the transform to the node data, and include the name of the link data as a transform parameter.

_Properties_
* __links__ [String] - The name of the link (edge) data set. Objects in this data set must have appropriately defined `source` and `target` attributes.
* __size__ [Array<Number>] - The dimensions [width, height] of this force layout. Defaults to the width and height of the enclosing data rectangle or group.
* __iterations__ [Number] - The number of iterations to run the force directed layout. The default value is 500.
* __charge__ [Number | Field] - The strength of the charge each node exerts. If the parameter value is a number, it will be used for all nodes. If the parameter is a field definition, the _charge_ will be determined by the data. The default value is -30. Negative values indicate a repulsive force, positive values an attractive force.
* __linkDistance__ [Number | Field] - Determines the length of edges, in pixels. If the parameter value is a number, it will be used for all edges. If the parameter is a field definition, the _linkDistance_ will be determined by the data. The default value is 20.
* __linkStrength__ [Number | Field] - Determines the tension of edges (the spring constant). If the parameter value is a number, it will be used for all edges. If the parameter is a field definition, the _linkStrength_ will be determined by the data. The default value is 1.
* __friction__ [Number] - The strength of the friction force used to stabilize the layout.
* __theta__ [Number] - The theta parameter for the Barnes-Hut algorithm, which is used to compute charge forces between nodes.
* __gravity__ [Number] - The strength of the pseudo-gravity force that pulls nodes towards the center of the layout area.
* __alpha__ [Number] - A "temperature" parameter that determines how much node positions are adjusted at each step.

_Output_

By default, the __force__ transform sets the following values on each node datum:
* __x__, __y__, __px__, __py__, __fixed__, __weight__, __index__

_Example_

```json
{"type": "force", "links": "edges", "linkDistance": 70, "charge": -100, "iterations": 1000}
```

This example assumes a data set named "`edges`" has already been defined, and has appropriate `source` and `target` attributes that reference the graph nodes.

-----
### ▸ geo

Performs a cartographic projection. Given longitude and latitude values, sets corresponding x and y properties for a mark.

_Properties_
* __projection__ [String] - The type of cartographic projection to use. Defaults to `"mercator"`. The __geo__ transform accepts any projection supported by the D3 projection plug-in (for example, `albersUsa`, `albers`, `hammer`, `winkel3`, etc).
* __lon__ [Field] - The input longitude values.
* __lat__ [Field] - The input latitude values.
* __center__ [Array<Number>] - The center of the projection. The value should be a two-element array of numbers.
* __translate__ [Array<Number>] - The translation of the projection. The value should be a two-element array of numbers.
* __scale__ [Number] - The scale of the projection.
* __rotate__ [Number] - The rotation of the projection.
* __precision__ [Number] - The desired precision of the projection.
* __clipAngle__ [Number] - The clip angle of the projection.

_Output_

By default, the __geo__ transform sets the following values on each datum:
* __x__, __y__

_Example_

```json
{
  "type": "geo",
  "lat": "data.latitude",
  "lon": "data.longitude",
  "projection": "winkel3",
  "scale": 300,
  "translate": [960, 500]
}
```

This example computes a Winkel3 projection for lat/lon pairs stored in the `data.latitude` and `data.longitude` attributes.

-----
### ▸ geopath

Creates paths for geographic regions, such as countries, states and counties. Given a GeoJSON Feature data value, produces a corresponding path definition, subject to a specified cartographic projection. The __geopath__ transform is intended for use with the __path__ mark type.

_Properties_
* __value__ [Field] - The data field containing GeoJSON Feature data.
* __projection__ [String] - The type of cartographic projection to use. Defaults to `"mercator"`. The __geo__ transform accepts any projection supported by the D3 projection plug-in (for example, `albersUsa`, `albers`, `hammer`, `winkel3`, etc).
* __center__ [Array<Number>] - The center of the projection. The value should be a two-element array of numbers.
* __translate__ [Array<Number>] - The translation of the project. The value should be a two-element array of numbers.
* __scale__ [Number] - The scale of the projection.
* __rotate__ [Number] - The rotation of the projection.
* __precision__ [Number] - The desired precision of the projection.
* __clipAngle__ [Number] - The clip angle of the projection.

_Output_

By default, the __geopath__ transform sets the following values on each datum:
* __path__

_Example_

```json
{
  "type": "geopath",
  "value": "data",
  "projection": "winkel3",
  "scale": 300,
  "translate": [960, 500]
}
```

This example creates path definitions using a Winkel3 projection applied to GeoJSON data stored in the `data` attribute of input data elements.

-----
### ▸ link

Computes a path definition for connecting nodes within a node-link network or tree diagram.

_Properties_
* __source__ [Field] - The data field that references the source node for this link.
* __target__ [Field] - The data field that references the target node for this link.
* __shape__ [String] - A string describing the path shape to use. One of `"line"` (default), `"curve"`, `"diagonal"`, `"diagonalX"`, or `"diagonalY"`.
* __tension__ [Number] - A tension parameter in the range [0,1] for the "tightness" of `"curve"`-shaped links.

_Output_

By default, the __link__ transform sets the following values on each datum:
* __path__

_Example_

```json
{"type": "link", "shape": "line"}
```
Creates straight-line links.

```json
{"type": "link", "shape": "curve", "tension": 0.15}
```
Creates curved links with a limited amount of curvature (tension = 0.15).

-----
### ▸ pie

Computes a pie chart layout. Given a set of data values, sets startAngle and endAngle properties for a mark. The __pie__ encoder is intended for use with the __arc__ mark type.

_Properties_
* __sort__ [Boolean] - If true, will sort the data prior to computing angles.
* __value__ [Field] - The data values to encode as angular spans. If this property is omitted, all pie slices will have equal spans.

_Output_

By default, the __pie__ transform sets the following values on each datum:
* __startAngle__, __endAngle__, __midAngle__

_Examples_

```json
{"type": "pie", "value": "data.price"}
```

Computes angular widths for pie slices based on the field `data.price`.

```json
{"type": "pie"}
```

Computes angular widths for equal-width pie slices.

-----
### ▸ stack

Computes layout values for stacked graphs, as in stacked bar charts or stream graphs.

_Properties_
* __point__ [Field] - The data field determining the "points" at which to stack. When values are stacked vertically, this corresponds to the x-coordinates.
* __height__ [Field] - The data field determining the thickness or "height" of a stacks.
* __offset__ [String] - The baseline offset style. One of `"zero"` (default), `"silhouette"`, `"wiggle"`, or `"expand"`. The `"silhouette"` offset will center the stacks, while "`wiggle`" will attempt to minimize changes in slope to make the graph easier to read. If `"expand"` is chosen, the output values will be in the range [0,1].
* __order__ [String] - The sort order for stack layers. One of `default` (default), `reverse`, or `inside-out`.

_Output_

By default, the __stack__ transform sets the following values on each datum:
* __y__,  __y2__

_Example_

```json
{"type": "facet", "keys": ["data.group"]}
{"type": "stack", "point": "data.x", "height": "data.y"}
```

This example first applies a __facet__ transform to split the data into groups (stacks) according to the field `data.group`. Next, it applies a __stack__ transform to determine a stacked graph layout.

-----
### ▸ treemap

Computes a squarified [treemap](http://en.wikipedia.org/wiki/Treemapping) layout. The __treemap__ transform is intended for visualizing hierarchical or faceted data with the __rect__ mark type.

_Properties_
* __padding__ [Number | Array<Number>] - The padding (in pixels) to provide around internal nodes in the treemap. For example, this might be used to create space to label the internal nodes. The padding value can either be a single number or an array of four numbers [top, right, bottom, left]. The default padding is zero pixels.
* __ratio__ [Number] - The target aspect ratio for the layout to optimize. The default value is the golden ratio, (1 + sqrt(5))/2 =~ 1.618.
* __round__ [Boolean] - If true, treemap cell dimensions will be rounded to integer pixels.
* __size__ [Array<Number>] - The dimensions [width, height] of the treemap layout. Defaults to the width and height of the enclosing data rectangle or group.
* __sticky__ [Boolean] - If true, repeated runs of the treemap will use cached partition boundaries. This results in smoother transition animations, at the cost of unoptimized aspect ratios. If _sticky_ is used, _do not_ reuse the same treemap encoder instance across data sets.
* __value__ [Field] - The values to use to determine the area of each leaf-level treemap cell.

_Output_

By default, the treemap transform sets the following values on each datum:
* __x__, __y__, __width__, __height__

_Example_

```json
{"type": "treemap", "value": "data.price"}
```

Computes a treemap layout where elements are sized according to the field `data.price`. This example assumes the input data is hierarchical or has already been suitably faceted.

-----
### ▸ wordcloud

Computes a word cloud layout, similar to [Wordle](http://www.wordle.net/). The __wordcloud__ transform is intended for visualizing words or phrases with the __text__ mark type.

_Properties_
* __font__ [String] - The font face to use within the word cloud.
* __fontSize__ [Field] - The font size for a word, in pixels.
* __fontStyle__ [String] - The font style (e.g., `"italic"`) to use.
* __fontWeight__ [String] - The font weight (e.g., `"bold"`) to use.
* __padding__ [Number | Array<Number>] - The padding (in pixels) to provide around text in the word cloud. The padding value can either be a single number or an array of four numbers [top, right, bottom, left]. The default padding is zero pixels.
* __rotate__ [Field | Object] - The rotation angle for a word. The input value can either be a data field reference, or an object describing an assignment policy. For example, the object `{"random": [0, 30, 60]}` will randomly assign one of 0, 30  or 60 degrees, while `{"alternate": [0, 30, 60]}` will repeatedly assign the angles 0, 30 and 60 degrees in order.
* __size__ [Array<Number>] - The dimensions [width, height] of the wordcloud layout. Defaults to the width and height of the enclosing data rectangle or group.
* __text__ [Field] - The data field containing the text to visualize for each datum.

_Output_

By default, the wordcloud transform sets the following values on each datum:
* __x__, __y__, __font__, __fontSize__, __angle__

_Example_

```json
{
  "type": "wordcloud",
  "text": "data.text",
  "font": "Helvetica Neue",
  "fontSize": "data.value",
  "rotate": {"random": [-60,-30,0,30,60]}
}
```

Computes a word cloud layout using random angles in the set [-60,-30,0,30,60].