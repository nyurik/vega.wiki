> [Wiki](Home) ▸ [[Documentation]] ▸ **Marks**

Marks are the basic visual building block of a visualization. Similar to other mark-based frameworks such as [Protovis](http://protovis.org), marks provide basic shapes whose properties can be set according to backing data. Mark properties can be simple constants or data fields, and [[Scales]] can be used to map from data to property values. The basic supported mark types are rectangles (`rect`), plotting symbols (`symbol`), general paths or polygons (`path`), circular arcs (`arc`), filled areas (`area`), lines (`line`), images (`image`) and text labels (`text`).

Each mark supports a set of visual _properties_ which determine the position and appearance of mark instances. Typically one mark instance is generated per input data element; the exceptions are the `line` and `area` mark types, which represent multiple data elements as a contiguous line or area shape.

There are three primary property sets: _enter_, _exit_ and _update_. _Enter_ properties are evaluated when data is processed for the first time and a mark instance is newly added to a scene. Similarly, _exit_ properties are evaluated when the data backing a mark is removed, and so the mark is leaving the visual scene. The _update_ properties are evaluated for all existing (non-exiting) mark instances. To better understand how enter, exit and update sets work, readers may wish to peruse [related D3 tutorials](http://bost.ocks.org/mike/join/). In addition, an optional _hover_ set determines visual properties when the mouse cursor hovers over a mark instance. Upon mouse out, the _update_ set is applied.

There is also a special group mark type (`group`) that can contain other marks, as well as local scale, axis and legend definitions. Groups can be used to create visualizations consisting of grouped or repeated elements; examples include stacked graphs (each stack is a separate group containing a series of data values) and small multiples displays (each plot is contained in its own group). See the [[Group Marks]] page for more.

A mark definition typically looks something like this:
```json
{
  "type": "rect",
  "from": {"data": "table"},
  "properties": {
    "enter": {...},
    "exit": {...},
    "update": {...},
    "hover": {...}
  }
}
```

## Top-Level Mark Properties

* __type__ [String] - The mark type (`rect`, `path`, `arc`, etc.)
* __name__ [String] - A unique name for the mark instance (optional). As of Vega v1.4.0, the SVG renderer adds the _unaltered_ name value as CSS class names on the enclosing SVG group (`g`) element for mark instances.
* __description__ [String] - An optional description of this mark. Can be used as a comment.
* __from__ [Object] - An object describing the data this mark set should visualize. The supported properties are `data` (the name of the data set to use) and `transform` (to provide an array of data transformations to apply). If the `data` property is not defined, the mark will attempt to inherit data from its parent group mark, if any. Otherwise, a default, single element data set is assumed.
* __properties__ [Object] - An object containing the property set definitions.
* __key__ - [String] A data field to use as a unique key for data binding. When a visualization's data is updated, the key value will be used to match data elements to existing mark instances. Use a key field to enable object constancy for transitions over dynamic data. If no key value is provided, the index in the data array is instead used to match data to mark instances.
* __delay__ - [ValueRef -> Number] The transition delay, in milliseconds, for mark updates. The delay can be set in conjunction with the backing data (possibly through a scale transform) to provide staggered animations.
* __ease__ - [String] The transition easing function for mark updates. The supported easing types are `linear`, `quad`, `cubic`, `sin`, `exp`, `circle`, and `bounce`, plus the modifiers `in`, `out`, `in-out`, and `out-in`. The default is `cubic-in-out`. For more details please see the [D3 ease function documentation](https://github.com/mbostock/d3/wiki/Transitions#wiki-d3_ease).

## Mark Property Sets

The rest of this page describes the available mark properties in greater detail. All visual mark property definitions are specified as name-value pairs in a property set (such as `update`, `enter`, or `exit`). The name is simply the name of the visual property. The value should be a _ValueRef_, as defined below.

## Value References

A value reference (or _ValueRef_) specifies the value for a given mark property. The value may be a constant or a value in the backing data, and may include the application of a scale transform to either.

* __value__ - [*] A constant value. If _field_ is specified, this value is ignored.
* __field__ - [String | Object] A field (property) from which to pull a data value. The corresponding data set is determined by the mark's _from_ property. Dot notation (`"data.price"`) is used to access nested properties; if a dot character is actually part of the property name, you must escape the dot with a backslash: `"some\.field"`. If the _field_ property is an object, then the field value will be determined _indirectly_. The object must have a "group" property, this references the parent group's data rather than the current marks' data. For example `{"group": "data.f"}` will use the value of the `data.f` field on the group's data as the field name to lookup on the current mark's data.
* __group__ - [String | Boolean] Similar to _field_, but references a property of the enclosing group's data, not the current mark. If `"width"` or `"height"` are specified, the width or height of the enclosing group mark is returned. Otherwise, the given named property will be retrieved from the the group mark's backing data element. _Advanced Use:_ If both the _group_ and _field_ parameters are specified (or _group_ is set to true), then a double lookup will occur: first the _field_ value will be retrieved, it will then be used as a property name to look up on the data object specified by the _group_ parameter.
* __scale__ - [String | Object] The name of a scale transform to apply. If the input is an object, it indicates a field value from which to dynamically lookup the scale name. For example `{"field": "data.s"}` will use the value of `data.s` on the current mark's data as the scale name, whereas `{"group": "data.t"}` will use the value of `data.t` on the current group's data as the scale name.
* __mult__ - [Number] A multiplier for the value, equivalent to (mult * value). Multipliers are applied after any scale transformation.
* __offset__ - [Number] A simple additive offset to bias the final value, equivalent to (value + offset). Offsets are added _after_ any scale transformation and multipliers.
* __band__ - [Boolean] If true, and _scale_ is specified, uses the range band of the scale as the retrieved value. This option is useful for determining widths with an ordinal scale.

### Examples

* `{"value": 5}` - The constant value `5`.
* `{"field": "data.price"}` - The value of `data.price`, for the current datum.
* `{"field": "index", "mult": 20}` - The value of `index` for the current datum, multiplied by 20.
* `{"scale": "x", "value": 0}` - The result of running the value `0` through the scale named `x`.
* `{"scale": "y", "field": "data.price"}` - The result of running `data.price` for the current datum through the scale named `y`.
* `{"scale": "x", "band": true}` - The range band width of the ordinal scale `x`. Note that the scale must be ordinal!
* `{"scale": "x", "band": true, "offset": -1}` - The range band width of the ordinal scale `x`, reduced (negative offset) by one pixel.

### Color References

Typically color values are specified as a single value indicating an RGB color. However, sometimes a designer may wish to target specific color fields or use a different color space. In this case a special Value Reference format can be used. In the following example, we can set the red and blue channels of an RGB color as constants, and determine the green channel from a scale transform.
```
"fill": {
 "r": {"value": 255},
 "g": {"scale": "green", "field": "data.g"},
 "b": {"value": 0}
}
```

Vega supports the following color spaces:
* [RGB](http://en.wikipedia.org/wiki/RGB_color_space), with properties `"r"`, `"g"`, and `"b"`.
* [HSL](http://en.wikipedia.org/wiki/HSL_and_HSV) (hue, saturation, lightness), with properties `"h"`, `"s"`, and `"l"`.
* [CIE LAB](http://en.wikipedia.org/wiki/Lab_color_space), with properties `"l"`, `"a"`, and `"b"`. A perceptual color space with distances based on human color judgments. The "L" dimension represents luminance, the "A" dimension represents green-red opposition and the "B" dimension represents blue-yellow opposition.
* HCL (hue, chroma, lightness) with properties `"h"`, `"c"`, and `"l"`. This is a version of LAB which uses polar coordinates for the AB plane.

## Shared Visual Properties

* __x__ [ValueRef -> Number] - The first (typically left-most) x-coordinate.
* __x2__ [ValueRef -> Number] - The second (typically right-most) x-coordinate.
* __width__ [ValueRef -> Number] - The width of the mark (if supported).
* __y__ [ValueRef -> Number] - The first (typically top-most) y-coordinate.
* __y2__ [ValueRef -> Number] - The second (typically bottom-most) y-coordinate.
* __height__ [ValueRef -> Number] - The height of the mark (if supported).
* __opacity__ [ValueRef -> Number] - The overall opacity.
* __fill__ [ValueRef -> Color] - The fill color.
* __fillOpacity__ [ValueRef -> Number] - The fill opacity.
* __stroke__ [ValueRef -> Color] - The stroke color.
* __strokeWidth__ [ValueRef -> Number] - The stroke width, in pixels.
* __strokeOpacity__ [ValueRef -> Number] - The stroke opacity.
* __strokeDash__ [ValueRef -> Array] - An array of alternating stroke, space lengths for creating dashed or dotted lines.
* __strokeDashOffset__ [ValueRef -> Number] - The offset (in pixels) into which to begin drawing with the stroke dash array.

For marks involving Cartesian extents (e.g., __rect__ marks), the horizontal dimensions are determined by (in order of precedence) the _x_ and _x2_ properties, the _x_ and _width_ properties, and the _x2_ and _width_ properties. If all three of _x_, _x2_ and _width_ are specified, the _width_ value is ignored. The _y_, _y2_ and _height_ properties are treated similarly. For marks without Cartesian extents (e.g., __path__, __arc__, etc) the same calculations are applied, but are only used to determine the mark's ultimate _x_ and _y_ position. That is, a _width_ property may affect the ultimate position, but otherwise is not visualized.

_Note:_ at the time of writing, the _strokeDash_ and _strokeDashOffset_ use bleeding-edge HTML5 canvas support, which can vary across browsers. Browsers with canvas implementations that do not support line dash or line dash offset will ignore these properties. Firefox only supports _strokeDash_ (through the `mozDash` proprietary canvas extension), not _strokeDashOffset_.


## rect

* (No additional properties.)

## symbol

* __size__ [ValueRef -> Number] - The pixel area of the symbol. For example: in the case of circles, the radius is determined in part by the square root of the size value.
* __shape__ [ValueRef -> String] - The symbol shape to use. One of `circle` (default), `square`, `cross`, `diamond`, `triangle-up`, or `triangle-down`

## path

* __path__ [ValueRef -> PathString] - A path definition in the form of an SVG Path string.

## arc

* __innerRadius__ [ValueRef -> Number] - The inner radius of the arc, in pixels.
* __outerRadius__ [ValueRef -> Number] - The outer radius of the arc, in pixels.
* __startAngle__ [ValueRef -> Number] - The start angle of the arc, in radians. A value of `0` indicates up or "north", increasing values proceed clockwise.
* __endAngle__ [ValueRef -> Number] - The end angle of the arc, in radians. A value of `0` indicates up or "north", increasing values proceed clockwise.

## area

* __interpolate__ [ValueRef -> String] - The line interpolation method to use. One of `linear`, `step-before`, `step-after`, `basis`, `basis-open`, `cardinal`, `cardinal-open`, `monotone`.
* __tension__ [ValueRef -> Number] - Depending on the interpolation type, sets the tension parameter.

## line

* __interpolate__ [ValueRef -> String] - The line interpolation method to use. One of `linear`, `step-before`, `step-after`, `basis`, `basis-open`, `basis-closed`, `bundle`, `cardinal`, `cardinal-open`, `cardinal-closed`, `monotone`.
* __tension__ [ValueRef -> Number] - Depending on the interpolation type, sets the tension parameter.

## image

* __url__ [ValueRef -> String] - The URL from which to retrieve the image.
* __align__ [ValueRef -> String] - The horizontal alignment of the image. One of `left`, `right`, `center`.
* __baseline__ [ValueRef -> String] - The vertical alignment of the image. One of `top`, `middle`, `bottom`.

## text

* __text__ [ValueRef -> String] - The text to display.
* __align__ [ValueRef -> String] - The horizontal alignment of the text. One of `left`, `right`, `center`.
* __baseline__ [ValueRef -> String] - The vertical alignment of the text. One of `top`, `middle`, `bottom`.
* __dx__ [ValueRef -> Number] - The horizontal margin, in pixels, between the text label and its anchor point. The value is ignored if the _align_ property is `center`.
* __dy__ [ValueRef -> Number] - The vertical margin, in pixels, between the text label and its anchor point. The value is ignored if the _baseline_ property is `middle`.
* __radius__ [ValueRef -> Number] - Polar coordinate radial offset, in pixels, of the text label from the origin determined by the `x` and `y` properties.
* __theta__ [ValueRef -> Number] - Polar coordinate angle, in radians, of the text label from the origin determined by the `x` and `y` properties. Values for `theta` follow the same convention of `arc` mark `startAngle` and `endAngle` properties: angles are measured in radians, with `0` indicating "north".
* __angle__ [ValueRef -> Number] - The rotation angle of the text, in degrees.
* __font__ [ValueRef -> String] - The typeface to set the text in (e.g., `Helvetica Neue`).
* __fontSize__ [ValueRef -> Number] - The font size, in pixels.
* __fontWeight__ [ValueRef -> String] - The font weight (e.g., `bold`).
* __fontStyle__ [ValueRef -> String] - The font style (e.g., `italic`).

## group

Group marks have the same visual properties as __rect__ marks. They can also contain children marks, as well as scales, axes and legends. See the [[Group Marks]] page for more details.