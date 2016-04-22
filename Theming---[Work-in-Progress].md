The same set of charts can be rendered with different custom configs, creating different themes.  New configs can be created and used.

In the config, a number of properties can be set.  Many of these are properties that can also be set directly in the json specifications.  By setting it in the config, specifications that are not specified in the json chart will default to the setting outlined here.  A single json chart rendered with two different custom configs will create two different charts since the defaulted values will be set differently.

For example, below are two bar charts.  Both share the same json chart but are rendered with different configs. The first uses an excel custom config while the second uses a ggplot custom config.

![](https://github.com/vega/vega/blob/emily/theming-wip/theme/wiki_images/excel_chart.png)![](https://github.com/vega/vega/blob/emily/theming-wip/theme/wiki_images/ggplot_chart.png)

Each of these sections below, except for properties under the general section, are defined as objects.  The main sections include config.load, config.scale, config.render, config.scene, config.axis, config.axis_x, config.axis_y, config.legend, config.marks, config.color, config.range and config.customShapes.  Properties are set as key value pairs within the objects.

### General Properties

In the general section, the properties are directly set to a value instead of being contained within an outer object.  For example, ```config.width = 400;``` and ```config.height = 200;```

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| width             | Number        | The width, in pixels, of the chart.|
| height            | Number        | The height, in pixels, of the chart.|
| background        | Color         | The fill color for the background of the chart.|
| padding           | Number &#124; Object &#124; String | The internal padding, in pixels, from the edge of the visualization canvas to the data rectangle. If an object is provided, it must include {top, left, right, bottom} properties. Two string values are also acceptable: "auto" (the default) and "strict". For more information, see the [padding property](https://github.com/vega/vega/wiki/Visualization)|
| autopadInset      | Number        | The inset padding for automatic padding calculation.|

## Axis Properties

These properties are for config.axis, config.axis_x and config.axis_y.  Properties that are specified in config.axis_x or config.axis_y will only modify that specific axis.  If the same property is specified in config.axis, the property in config.axis_x and config.axis_y will take precedence. 

```
config.axis = {
  orient: 'bottom',
  ticks: 10,
  axisColor: '#979797',
};

config.axis_x = {
  tickSize: 10,
  grid: {
    ordinal: false,
    default: true
  }
}

config.axis_y = {
  tickSize: 0,
  grid: true
} 
```

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| orient            | String        | The orientation of the axis. One of top, bottom, left or right. The orientation can be used to further specialize the axis type (e.g., a y axis oriented for the right edge of the chart). By default, x axis is placed on the bottom and y axis is placed on the left.|
| axisWidth         | Number        | The width, in pixels, of axis.|
| axisColor         | Color         | The axis fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| padding           | Number        | The padding, in pixels, between ticks and text labels.|
| ticks             | Number        | A desired number of ticks, for axes visualizing quantitative scales. The resulting number may be different so that values are "nice" (multiples of 2, 5, 10) and lie within the underlying scale's range.|
| tickSize          | Number        | The size, in pixels, of major, minor and end ticks.|
| tickWidth         | Number        | The width, in pixels, of ticks (major, minor and end).|
| tickColor         | Color         | The tick fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| tickPlacement     | String        | The placement of ticks for ordinal scales. 'between' specifies tick marks to be between labels. (change to boolean?)|
| tickLabelColor    | Color         | The tick label fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| tickLabelFont     | String        | The font for tick labels.|
| tickLabelFontSize | Number        | The size of tick labels.|
| grid              | Boolean &#124; Object | A flag indicating if gridlines should be created in addition to ticks.  An object can instead be defined with keys that are types of scales and the value being a boolean.  Grids can specified to be true/false based on the type of scale being defined.|
| gridWidth         | Number        | The width, in pixels, of gridlines.|
| gridColor         | Color         | The grid fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| gridOpacity       | Number        | The opacity, between 0 and 1, of gridlines.|
| gridDash          | Array         | An array of alternating stroke for gridlines, space lengths for creating dashed or dotted lines.|
| layer             | String        | A string indicating if the axis (and any gridlines) should be placed above or below the data marks. One of "front" (default) or "back". (changes end tick...?)|
| titleOffset       | Number        | The offset (in pixels) from the axis at which to place the title.|
| titleOffsetAutoMin| Number        | TODO|
| titleOffsetAutoMax| Number        | TODO|
| titleOffsetAutoMargin | Number        | TODO|
| titleColor        | Color &#124; String | The title fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| titleFont         | String        | The font for titles.|
| titleFontSize     |  Number       | The size of titles.|
| titleFontWeight   | String &#124; Number | The weight for titles.  Can also specify a number between 100 and 900.|

### Scale Properties

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| time              | Scale         | Specifies time look up tables.  All d3.scale.* instances supported.|
| utc               | Scale         | Specifies utc look up tables.  All d3.scale.* instances supported.|
| padding           | Number        | For bar charts.  A number between 0 and 1 which represents the padding between bars.|
| outerPadding      | Number        | For bar charts.  A number between 0 and 1 which represents the two outer most padding.|

### Marks Properties

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| defaultFill       | Color &#124; String | The 'default' fill color predefined.  The string 'default' can be used in configs or json files for marks and axis colors.  It will use the string predefined here in place of 'default'.|
| symbolSize        | Number        | The pixel area of the symbol for marks. For example: in the case of circles, the radius is determined in part by the square root of the size value.|

### Legend Properties

| Property            | Type          | Description    |
| :------------------ |:-------------:| :------------- |
| orient              | String        | The orientation of the legend. One of "left" or "right". This determines how the legend is positioned within the scene.|
| offset              | Number        | The horizontal offset, in pixels, by which to displace the legend from the edge of the enclosing group or data rectangle.|
| padding             | Number        | The padding, in pixels, from the offset specified.  This is added to both x and y directions.|
| labelColor          | Color &#124; String | The label fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| labelFontSize       | Number        | The font size of labels.|
| labelFont           | String        | The font for labels.|
| labelAlign          | String        | The alignment of the legend. One of right, left, or center.|
| labelBaseline       | String        | One of 'top', 'middle' or 'bottom' which specifies vertically where to align the legend.|
| labelOffset         | Number        | TODO|
| symbolShape         | String        | The symbol shape to use in legends. One of circle, square, cross, diamond, triangle-up, or triangle-down.|
| symbolColor         | Color &#124; String | The symbol fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified. (Need to fill with fill color regardless??)|
| symbolSize          | Number        | The pixel area of the symbol for marks. For example: in the case of circles, the radius is determined in part by the square root of the size value.|
| symbolStrokeWidth   | Number        | The width, in pixels, of symbol stroke.|
| titleColor          | Color &#124; String | The legend title fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| titleFont           | String        | The font for legend title.|
| titleFontSize       | Number        | The font size of legend title.|
| titleFontWeight     | String &#124; Number | The weight for legend titles.  Can also specify a number between 100 and 900.|
| tickLabelFontSize   | Number        | The font size of tick labels.|
| gradientStrokeWidth | Number      | The width, in pixels, of the stroke around the gradient.|
| gradientStrokeColor | Color &#124; String | The legend title fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| gradientHeight      | Number      | The height, in pixels, of the gradient.|
| gradientWidth       | Number      | The width, in pixels, of the gradient.|

### Scene Properties

These properties modify the chart's scenegraph.  The scenegraph is what encloses the marks (including group marks) of a chart.  This does not include items like legends, axis and ticks.  To change an area including those items, the background property should instead be modified.  For more information on the scenegraph definition, take a look at the [scenegraph read me](https://github.com/vega/vega-scenegraph/blob/master/README.md).

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| fill              | Color         | The scenegraph background color.|
| fillOpacity       | Number        | The scenegraph opacity.|
| stroke            | Color         | The stroke color around the scenegraph.|
| strokeOpacity     | Number        | The stroke opacity around the scenegraph.|
| strokeWidth       | Number        | The stroke width around the scenegraph.|
| strokeDash        | Array        | An array of alternating stroke around the scenegraph, space lengths for creating dashed or dotted lines.|
| strokeDashOffset  | Number        | The offset (in pixels) into which to begin drawing with the stroke dash array around the scenegraph.|

### Load Properties

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| baseURL           | String        | The base url for loading external data files.  Used only for server-side operation.|
| domainWhiteList   | Array &#124; false | Allows domain restriction when using data loading via XHR.  To enable, set it to a list of allowed domains e.g., ['wikipedia.org', 'eff.org']|

### Render Properties

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| retina            | Boolean       | Modifies for retina displays.|

### Color Properties
(TODO: not sure when this is defaulted to)

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| rgb            | Array       | An array specifying "r", "g", and "b".|
| lab            | Array       | An array specifying "h", "s", and "l" (hue, saturation, lightness).|
| hcl            | Array       | An array with properties "l", "a", and "b". A perceptual color space with distances based on human color judgments. The "L" dimension represents luminance, the "A" dimension represents green-red opposition and the "B" dimension represents blue-yellow opposition..|
| hsl            | Array       | An array with properties "h", "c", and "l" (hue, chroma, lightness). This is a version of LAB which uses polar coordinates for the AB plane.|

### Range Properties

Custom ranges can be added here.  By doing so, the ranges predefined here can be used in json specifications for range properties.  The values should be of type Array.  Custom ranges can include array's of colors and different shapes.

```config
config.range = {
  category10:  d3.scale.category10().range(),
  shapes: [
    'circle',
    'cross',
    'diamond',
    'square',
    'triangle-down',
    'triangle-up'
  ]
};

```

```json
"scales": [
    {
      "name": "shapes",
      "type": "ordinal",
      "domain": {"data": "nodes", "field": "group"},
      "range": "shapes"
    }
  ]
```