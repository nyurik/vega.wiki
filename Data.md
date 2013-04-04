> [Wiki](Home) ▸ [[Documentation]] ▸ **Data**

The basic data model used by Vega is _tabular_ data, similar to a spreadsheet or database table. Individual data sets are assumed to contain a collection of records (or "rows"), which may contain any number of named data attributes (fields, or "columns"). Upon load, Vega maps each data record into a data object. Raw input data (the original rows) are stored in the `data` property of this container object. Derived values (from statistical or visual encoding transforms) are then stored directly as properties of the container object.

For example, if a Vega spec loads input JSON data like this:
```json
[{"x":0, "y":3}, {"x":1, "y":5}]
```
the input data is then loaded into data objects like this:
```json
[{"index":0, "data":{"x":0, "y":3}}, {"index":1, "data":{"x":1, "y":5}}]
```

Data sets can be specified directly (either through including the data inline or providing a URL from which to load the data), or bound dynamically at runtime (by providing data at chart instantiation time). Note that loading data from a URL will be subject to the policies of your runtime environment (e.g., cross-domain request rules).

## Examples

Here is an example defining data directly in a specification:
```json
{"name": "table", "values": [12, 23, 47, 6, 52, 19]}
```

One can also load data from an external file (in this case, JSON):
```json
{"name": "points", "url": "data/points.json"}
```

Or, one can simply declare the existence of a data set. The data can then be dynamically provided when the visualization is instantiated (see the [[Runtime]] documentation for more):
```json
{"name": "table"}
```

Finally, one might copy an existing data set and/or apply data transforms. In this case, we create a new data set ("stats") by computing statistics for data groups (facets) computed from the "table" data set:
```json
{
  "name": "stats",
  "source": "table",
  "transform": [
    {"type": "facet", "keys": ["data.x"]},
    {"type": "stats", "value": "data.y"}
  ]
}
```

## Data Properties

* __name__ - [String] A unique name for the data set.
* __format__ - [Object] An object that specifies the format for the data file, if loaded from a URL. The currently supported formats are `json` (JavaScript Object Notation), `csv` (comma-separated values) and `tsv` (tab-separated values). These options are specified by the `type` property of the _format_ object. For other parameters, see the Formats documentation below.
* __values__ - [JSON] The actual data set to use. The _values_ property allows data to be inlined directly within the specification itself.
* __source__ - [String] The name of another data set to use as the source for this data set. The _source_ property is particularly useful in combination with a transform pipeline to derive new data.
* __url__ - [String] A URL from which to load the data set. Use the _format_ property to ensure the loaded data is correctly parsed. If the _format_ property is not specified, the data is assumed to be in a row-oriented JSON format.
* __transform__ - [Array&lt;Transform&gt;] An array of transforms to perform on the data. Transform operators will be run on the default data, as provided by late-binding or as specified by the _source_, _values_, or _url_ properties. See the [[Data Transforms]] documentation for more details.

## Formats

The supported formats for loading data from external files are:

-----
### ▸ json

Loads a JavaScript Object Notation (JSON) file. Assumes row-oriented data, where each row is an object with named attributes. This is the default file format, and so will be used if no `format` parameter is provided. If specified, the `format` parameter should have a `type` property of `"json"`, and can also accept the following:

* __parse__ [Object] - A collection of parsing instructions that can be used to define the data types of string-valued attributes in the JSON file. Each instruction is a name-value pair, where the name is the name of the attribute, and the value is the desired data type (one of `"number"`, "`boolean`" or "`date`"). For example, `"parse": {"modified_on":"date"}` ensures that the `modified_on` value in each row of the input data is parsed as a Date value.
* __property__ [String] - The JSON property containing the desired data. This parameter can be used when the loaded JSON file may have surrounding structure or meta-data. For example `"property": "values.features"` is equivalent to retrieving `json.values.features` from the loaded JSON object.

-----
### ▸ csv

Load a comma-separated values (CSV) file. The `format` parameter should have a `type` property of `"csv"`, and can also accept the following:

* __parse__ [Object] - A collection of parsing instructions that can be used to define the data types of attributes in the CSV file. By default, all attributes are treated as string-typed data. Each instruction is a name-value pair, where the name is the name of the attribute, and the value is the desired data type (one of `"number"`, "`boolean`" or "`date`"). For example, `"parse": {"y":"number"}` ensures that the `y` value in each row of the input data is parsed as a numerical value.

-----
### ▸ tsv

Load a tab-separated values (TSV) file. The `format` parameter should have a `type` property of `"tsv"`, and can also accept the following:

* __parse__ [Object] - A collection of parsing instructions that can be used to define the data types of attributes in the TSV file. By default, all attributes are treated as string-typed data. Each instruction is a name-value pair, where the name is the name of the attribute, and the value is the desired data type (one of `"number"`, "`boolean`" or "`date`"). For example, `"parse": {"y":"number"}` ensures that the `y` value in each row of the input data is parsed as a numerical value.

## Transforms

Data sets can also be manipulated by a number of transforms. Transformations are specified as an array of transform definitions. See the [[Data Transforms]] documentation for more details.