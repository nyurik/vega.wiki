Interested in helping to improve Vega? This page provides a (non-comprehensive) list of ways to contribute. If you're thinking about taking on a sizable project, please post to [Vega discussion group](https://groups.google.com/forum/?fromgroups#!forum/vega-js) so that we can coordinate.

* Find a bug? Report it, or better yet, fix it and send a pull request! Bug reports should be submitted as issues on GitHub. Please include sufficient details that others can reproduce the bug.

* Develop new examples. Build out a corpus of stand-alone examples (both old and new) hosted through bl.ocks.org.

* Add custom SVG renderer for server-side use. JSDOM is noticeably slow; server-side SVG generation could likely be dramatically improved. For example, just building out a string buffer through a simple traversal of the scenegraph should be much faster.

* Add more efficient handling of loaded data files. Currently, a file is loaded for every request made, even if the same file has been previously loaded. First run tests to see how effective browser-level caching is at servicing duplicate requests. If warranted, build a Vega-specific data manager that prevents unnecessary duplicate loads.

* Refine text baseline calculation. 1) Devise improved bounds and layout calculations that work well across fonts. 2) Eliminate discrepancies between Canvas and SVG rendering.

* Optimize the code. Perform an inventory on Vega classes and methods; identify areas for improved performance or smaller file size. For example, a number of utility functions might be recast as internal functions rather than being bound to the `vg` namespace. This might result in smaller file size upon minification.

* Optimize build process. The ability to perform custom builds that drop unneeded components could lead to leaner deployments. Using an import system such as [SMASH](https://github.com/mbostock/smash) might help. 

* Develop unit and/or regression tests. Again, adding more control over the build process via SMASH or other tools might facilitate this process.

* Interaction! Vega supports declarative visualization design but not declarative interaction. A first step might be to implement (in JavaScript) a reusable set of basic interactions; examples include tooltips and brushing (for example, drag out a region, see the selection, get back a range query by inverting any scale transforms). Once basic interactions have been solidified, we might explore ways to express them directly within a Vega specification. EDIT TDH 7 Nov 2013: one type of interaction is clicking plot elements to show or hide subsets of data, and one way to declaratively express this is by defining a list of ggplots with clickSelects and showSelected aesthetics, as in the [animint R package](http://sugiyama-www.cs.titech.ac.jp/~toby/animint/index.html). For example, something similar could be implemented in Vega using showSelected and clickSelects mark properties.