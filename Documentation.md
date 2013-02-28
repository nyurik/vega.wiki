Vega is a visualization grammar: a declarative format for describing and creating data visualizations. Other, existing grammars (Wilkinson's Grammar of Graphics, Wickham's ggplot2 and Tableau's VizQL) focus on rapid generation of charts to support analysis. However, in service of rapid specification these systems make a number of decisions on behalf of the user, and also impose limits on the type of visualizations one can create. Vega is intended to be lower-level, enabling fine-gained control of the visualization design -- but without requiring programming. Vega's model of visualization design is intimately influenced by the Protovis and D3 frameworks.

A Vega specification is simply a JSON object that describes a visualization. A specification describes the data sets used, scale transforms and encoding algorithms, axes, and visual marks (rectangles, lines, shapes, etc) whose properties may depend on the data. In effect, Vega specifications can serve as a "file format" for custom visualization designs. These specifications may be read and interpreted by a runtime system to dynamically create visualizations, or a specification may be cross-compiled to provide a reusable visualization component, in the form of editable code for a specific visualization framework (such as D3).

While designed to be a general (platform-agnostic) specification, Vega has been initially designed for creating web-based visualizations using HTML5 technologies. This orientation has inevitably sculpted the specification language to this domain.

= Vega Specifications =

* [[Visualization]]
* [[Data]]
* [[Scales]]
* [[Axes]]
* [[Marks]]
