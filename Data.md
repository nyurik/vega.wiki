Data is assumed to be represented in a tabular format, with data attributes accessible by unique names. Data bindings can be lazy (with data provided at chart instantiation time), or specified in advance (either through including the data inline or providing a URL from which to load the data).

## Data Properties

* __name__ - [String] A unique name for the data set.
* __format__ - [Object] An object that specifies the format for the data file, if loaded from a URL. The currently supported formats are `json` (JavaScript Object Notation), `csv` (comma-separated values) and `tsv` (tab-separated values). These options are specified by the `type` property of the _format_ object. For other parameters, see below.
* __values__ - [JSON] The actual data set to use. The _values_ property allows data to be inlined directly within the specification itself.
* __source__ - [String] The name of another data set to use as the source for this data set. The _source_ property is particularly useful in combination with a transform pipeline to derive new data.
* __url__ - [String] A URL from which to load the data set. Use the _type_ property to ensure the loaded data is correctly parsed. If the _type_ property is not specified, the data is assumed to be in a row-oriented JSON format.
* __transform__ - [Array<Transform>] An array of transforms to perform on the data. Transform operators will be run on the default data, as provided by late-binding or as specified by the _source_, _values_, or _url_ properties.

## Data Formats

Supported formats for loaded data:

### json

Loads a JavaScript Object Notation (JSON) file. Assumes row-oriented data, where each row is an object with named attributes.

### csv

Load a comma-separated values (CSV) file.

### tsv

Load a tab-separated values (TSV) file.

## Data Transforms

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
### wordcloud
