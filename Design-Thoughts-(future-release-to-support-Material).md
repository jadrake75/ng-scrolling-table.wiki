
* Styles used in ng-scrolling-table should inherit/reflect styles (or at least close promixate) those of Material design. Highlight color, primary color, border color etc. should all be derived from the equivalent themes in Material.

For the future, Angular 2.0 will drastically change the interaction of existing components.  As such, the library should be positioned to better adapt to the 2.0 design principles.  Some suggestions include

* Always favor declarative over imperative/programmatic handling. Try and avoid "model" knowledge in directives.  Favor the DOM as the source of record if possible.
* Use events to trigger interaction between directives vs. direct calling.  Use a set of published "event names" to handle things like "selection", "sorting", "collapsing", "resizing" etc.
* avoid the use of jQuery and Angular jqLite functionality.  jqLite is going away, and jQuery as a maintstream may follow in time.  the DOM methods should be sufficient on ever-green browsers
* simplify defaults.  Curently when you add the table directive to get resizing and selection you have to implement additional directives.  this is wrong.  It should be implicit with an opt-out property/directive
* explore virtual scrolling for all tables with Enzy library.  Need to see how this handles column sizing/rendering as different data sizes are brought into the virtual viewport.

The end goals should be maintained

1.  Focus on augmentation as opposed to rewriting.  HTML table tags are good at rendering tables and laying out cells - it is what they are implying.  Don't try to create div tables or some other nonesense.  Augment what is there to make it more powerful.
2.  Minimal dependency on third-party libraries.  Keep it pure and minimalist.
3.  Provide the key aspects of functionality a user expects (see below)
4.  Performance is paramount.

Core Features That Need to be Build / Maintained

* Augment standard HTML tables elements
* Tables should scroll vertically when placed within a confined space with the headers been sticky
* Provide modern look and feel table with appropriate styling of headers etc.
* Support wrap-around text and flowing of column widths based on content.  Should not have to declare all the column widths!
* Support resizing of columns (unless marked as fixed)
* Support reordering of column **(not present)**
* Support the ability to hide/show columns
* Support the adaptive responsive behavior via column prioritization (columns of lesser importance should "drop off" if insufficient width is available) **(not present)**
* Support sorting of column and provide basic "sort" for text (with ability to override behavior, including supporting Remote Sort - implies new row data fetched)  **(not present)**
* Support inline editing of cell values (provide a way to do this declaratively)  **(not present)**
* Support the ability to support single or multi-line selection
* Support the ability to gracefully handle empty tables while still restricting "some" screen real-estate
* Performant in tracking changes to rows (modification, inserts and deletes)