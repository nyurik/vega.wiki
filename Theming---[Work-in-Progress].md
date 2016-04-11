The same set of charts can be rendered with different custom configs, creating different themes.  New configs can be created and used.

In the config, a number of properties can be set.  Many of these are properties that can also be set directly in the json specifications.  By setting it in the config, specifications that are not specified in the json chart will default to the setting outlined here.  A single json chart rendered with two different custom configs will create two different charts since the defaulted values will be set differently.

For example, below are two bar charts.  Both share the same json chart but are rendered with different configs. The first uses an excel custom config while the second uses a ggplot custom config.

![](https://github.com/vega/vega/blob/emily/theming-wip/theme/output_excel/excel_bar.png)

![](https://github.com/vega/vega/blob/emily/theming-wip/theme/output_ggplot/ggplot_bar.png)

## Axis Properties

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| orient            | String        | The orientation of the axis. One of top, bottom, left or right. The orientation can be used to further specialize the axis type (e.g., a y axis oriented for the right edge of the chart). By default, x axis is placed on the bottom and y axis is placed on the left.|
| ticks             | Number        | A desired number of ticks, for axes visualizing quantitative scales. The resulting number may be different so that values are "nice" (multiples of 2, 5, 10) and lie within the underlying scale's range.|
| padding           | Number        | The padding, in pixels, between ticks and text labels.|
| tickSize          | Number        | The size, in pixels, of major, minor and end ticks.|
| titleOffset       | Number        | The offset (in pixels) from the axis at which to place the title.|
| axisColor         | Color         | The axis fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| gridColor         | Color         | The grid fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| tickColor         | Color         | The tick fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| tickLabelColor    | Color         | The tick label fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| titleColor        | Color &#124; String | The title fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| axisWidth         | Number        | The width, in pixels, of axis.|
| tickWidth         | Number        | The width, in pixels, of ticks (major, minor and end).|
| gridWidth         | Number        | The width, in pixels, of gridlines.|
| gridOpacity       | Number        | The opacity, between 0 and 1, of gridlines.|
| tickLabelFont     | String        | The font for tick labels.|
| titleFont         | String        | The font for titles.|
| tickLabelFontSize | Number        | The size of tick labels.|
| titleFontSize     |  Number       | The size of titles.|
| titleFontWeight   | String &#124; Number | The weight for titles.  Can also specify a number between 100 and 900.|
| tickPlacement     | String        | The placement of ticks for ordinal scales. 'between' specifies tick marks to be between labels. (change to boolean?)|
| layer             | String        | A string indicating if the axis (and any gridlines) should be placed above or below the data marks. One of "front" (default) or "back". (changes end tick...?)|
| grid              | Boolean &#124; Object | A flag indicating if gridlines should be created in addition to ticks.  An object can instead be defined with keys that are types of scales and the value being a boolean.  Grids can specified to be true/false based on the type of scale being defined.|

### Scale Properties

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| padding           | Number        | For bar charts.  A number between 0 and 1 which represents the padding between bars.|
| outerPadding      | Number        | For bar charts.  A number between 0 and 1 which represents the two outer most padding.|

### General Properties

| Property          | Type          | Description    |
| :---------------- |:-------------:| :------------- |
| width             | Number        | The width, in pixels, of the chart.|
| height            | Number        | The height, in pixels, of the chart.|
| background        | Color         | The fill color for the background of the chart.|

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
| symbolColor         | Color &#124; String | The symbol fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified. (Need to fill with fill color regardless??)|
| labelFontSize       | Number        | The font size of labels.|
| labelFont           | String        | The font for labels.|
| symbolSize          | Number        | The pixel area of the symbol for marks. For example: in the case of circles, the radius is determined in part by the square root of the size value.|
| titleColor          | Color &#124; String | The legend title fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| symbolStrokeWidth   | Number        | The width, in pixels, of symbol stroke.|
| titleFont           | String        | The font for legend title.|
| titleFontSize       | Number        | The font size of legend title.|
| titleFontWeight     | String &#124; Number | The weight for legend titles.  Can also specify a number between 100 and 900.|
| labelBaseline       | String        | One of 'top', 'middle' or 'bottom' which specifies vertically where to align the legend.|
| symbolShape         | String        | The symbol shape to use in legends. One of circle, square, cross, diamond, triangle-up, or triangle-down.|
| labelAlign          | String        | The alignment of the legend. One of right, left, or center.|
| tickLabelFontSize   | Number        | The font size of tick labels.|
| gradientStrokeWidth | Number      | The width, in pixels, of the stroke around the gradient.|
| gradientStrokeColor | Color &#124; String | The legend title fill color. Can also set as 'default' which uses the defaultFill in config.marks if one is specified.|
| gradientHeight      | Number      | The height, in pixels, of the gradient.|
| gradientWidth       | Number      | The width, in pixels, of the gradient.|