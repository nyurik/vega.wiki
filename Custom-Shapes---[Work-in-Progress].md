Symbols are used in chart marks and legends.  There are six predefined symbol shapes: circle, cross, diamond, square, triangle-up and triangle-down. 

Custom shapes can be created and set as the symbol.  This can be in either the json spec or in the config file.  Instead of specifying a particular shape, the value can be set to the SVG path of a shape.  Shapes are drawn within a unit square, from -0.5 to 0.5 in both the x and y directions.

![](https://github.com/vega/vega/blob/emily/theming-wip/theme/wiki_images/unit_scale.png)

### Sizing
The size property can be used to scale the shape.  Size is the area, in pixels, of the square the custom shape is drawn within.

### Handlebars
The handle bar notation allows for computations to be done on the fly.

```{{-1 / Math.sqrt(2 * (Math.tan(40 * Math.PI / 180)))}}```

Before drawing the shape, equations within handlebars will be computed into numbers.

### Predefined Variables
Any of the Math.* math symbols can be used.  There is also a predefined variable called ```tan30``` that can be used.

### Custom Shape Placement
Custom shapes can be defined in either the json spec or the config.  In the json spec, the svg path string can be used as the value for symbol shape.

```json
"properties": {
  "symbols": {
    "shape": {
      "value": "M-0.5,-0.5L0.5,-0.5 0.5,0.5 -0.5,0.5Z"
    }
  }
}
```

Custom shapes can also be defined in the config in the config.customShapes object.  The keys are the names of shapes that can then be referred to in json specs while the values are the svg path string.
```
config.customShapes = {
  small_square: "M-0.5,-0.5L0.5,-0.5 0.5,0.5 -0.5,0.5Z"
};
```
```json
"properties": {
  "symbols": {
    "shape": {
      "value": "small_square"
    }
  }
}
```

### Examples
Although there is a limited set of default shapes, a whole range of custom shapes can be created.  Below are a few examples.

#####House

![](https://github.com/vega/vega/blob/emily/custom-shapes/wiki_images/house.png)

```json
"symbols": {
  "size": {"value": 5000},
  "fill": {"value": "#000"},
  "shape": {
    "value": "M-0.5,0L0,-0.5 0.5,0 0.3,0 0.3,0.5 0.05,0.5 0.05,0.2 -0.05,0.2 -0.05,0.5 -0.3,0.5 -0.3,0 -0.5,0Z"
  }
}
```

#####Heart

![](https://github.com/vega/vega/blob/emily/custom-shapes/wiki_images/heart.png)

```json
"symbols": {
  "size": {"value": 40000},
  "shape": {
    "value": "M0.3408,0.0984c0.0507,0,0.0919,0.0413,0.0919,0.0923c0,0.0262,-0.0109,0.0498,-0.0283,0.0666L0.256,0.4071L0.105,0.2546c-0.0158,-0.0166,-0.0256,-0.0391,-0.0256,-0.0639c0-0.051,0.0411,-0.0923,0.0919,-0.0923c0.0382,0,0.0709,0.0234,0.0848,0.0568C0.2698,0.1219,0.3026,0.0984,0.3408,0.0984 M0.3408,0.083z"
  }
}
```
By setting the ```stroke``` and ```strokeColor```, it is also possible to create an outline of the shape instead.

#####Star

![](https://github.com/vega/vega/blob/emily/custom-shapes/wiki_images/star_outline.png)

```json
"symbols": {
  "size": {"value": 10000},
  "fill": {"value": "#FFF"},
  "stroke": {"value": "#000"},
  "strokeWidth": {"value": 5},
  "shape": {
    "value": "M0,0.2L0.2351,0.3236 0.1902,0.0618 0.3804,-0.1236 0.1175,-0.1618 0,-0.4 -0.1175,-0.1618 -0.3804,-0.1236 -0.1902,0.0618 -0.2351,0.3236 0,0.2Z" 
  }
}
```