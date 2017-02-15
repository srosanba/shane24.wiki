## ReadMe description:

SAS version of something else from http://www.datavizcatalogue.com/

## Pre-24 write-up:

JW says: Maybe start with a list of the items on that catalogue web page and document how they can be created in SAS. That would actually be a really useful paper/resource (maybe a 1 page printable cheatsheet?). “A guide to advanced charting in SAS version X”

## How to Create Data Viz Catalogue Chart Types in SAS

Data Viz Cat | Chart Type | SAS Approach
--- | --- | --- 
[![arc diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/arc_diagram.svg)](http://www.datavizcatalogue.com/methods/arc_diagram.html) | Arc Diagram | No built-in functionality.<br>Could finesse with data manipulation, SGPLOT SCATTER and SERIES.
[![area graph](http://www.datavizcatalogue.com/images/buttons/SVG/on/area_graph.svg)](http://www.datavizcatalogue.com/methods/area_graph.html) | Area Graph | SGPLOT SERIES (line) and BAND (fill).
x | Bar Chart | SGPLOT VBAR or HBAR.<br>Also available in Visual Analytics.
x | Box and Whisker Plot | SGPLOT VBOX or HBOX.<br>Also available in Visual Analytics.
x | Brainstorm | No built-in functionality.<br>Perhaps annotate?
x | Bubble Chart | SGPLOT BUBBLE.<br>Also available in Visual Analytics.
x | Bubble Map | SGPLOT POLYGON (map) and BUBBLE (bubbles).<br>Also available in Visual Analytics.
x | Bullet Graph | SGPLOT HIGHLOW with separate statements for each color/thickness.
x | Calendar | No built-in functionality.<br>Perhaps annotate?
x | Candlestick Chart | SGPLOT HIGHLOW statement (multiple).
x | Chord Diagram | SGPLOT SERIES with separate statements for outer circle and links.
x | Choropleth Map | SGPLOT POLYGON.<br>Also available in Visual Analytics.
x | Circle Packing | SGPLOT BUBBLE with data manipulation to size and position the circles.
x | Connection Map | SGPLOT POLYGON (map) and SERIES (connections).
x | Density Plot | SGPLOT DENSITY. 
x | Donut Chart | GTL PIECHART with a filled circle annotation over the top of it. 
x | Dot Map | SGPLOT POLYGON (map) and SCATTER (dots).<br>Also available in Visual Analytics.
x | Dot Matrix Chart | SGPLOT SCATTER with data manipulation to determine the position/coloring.
x | Error Bars | SGPLOT SCATTER with options YERRORLOWER=/YERRORLOWER=.
x | Flow Chart | No built-in functionality.<br>Brett's macro and Sanjay's blog post are the two approaches I'm aware of.
x | Flow Map | SGPLOT POLYGON (map) and VECTOR (flows). 
x | Gantt Chart | No built-in functionality.<br>Seems unlikely to be worth attempting in SAS.
x | Heatmap | SGPLOT HEATMAP.<br>Also available in Visual Analytics.
x | Histogram | SGPLOT HISTOGRAM.<br>Also available in Visual Analytics.
x | Illustration Diagram | Annotate.
x | Kagi Chart | SGPLOT SERIES with data manipulation.
x | Line Graph | SGPLOT SERIES.<br>Also available in Visual Analytics.
x | Marimekko Chart | SGPLOT BAND with data manipulation.
x | Multi-set Bar Chart | SGPLOT VBAR with option GROUP=.
x | Network Diagram | Visual Analytics.
x | Nightingale Rose Chart | SGPLOT POLYGON (wedges) and VECTOR (axes) with data manipulation. 
x | Non-ribbon Chord Diagram | SGPLOT SCATTER and SERIES with data manipulation.
x | Open-high-low-close Chart | SGPLOT HIGHLOW.
x | **Parallel Coordinates Plot** | No built-in functionality.<br>An SGF 2012 paper shows a solution using GTL SERIES, VECTOR, REFLINE, and SCATTER with data manipulation.
x | **Parallel Sets** | No built-in functionality.<br>Loosely related to SankeyBarChart.
x | Pictogram Chart | No built-in functionality.<br>SGPLOT SCATTER with SYMBOLIMAGE.
x | Pie Chart | GTL PIECHART.
x | Point and Figure Chart | No built-in functionality.<br>SGPLOT SCATTER with SYMBOLIMAGE.
x | Population Pyramid | GTL LATTICE HISTOGRAM. 
x | Proportional Area Chart | No built-in functionality.<br>Hated it!
x | Radar Chart | SGPLOT POLYGON (radar) and VECTOR (axes).
x | Radial Bar Chart | SGPLOT SERIES with data manipulation.
x | Radial Column Chart | SGPLOT HIGHLOW (bars) and VECTOR (axes) with data manipulation.
x | Sankey Diagram | Visual Analytics.
x | Scatterplot | SGPLOT SCATTER.<br>Also available in Visual Analytics.
x | Span Chart | SGPLOT HIGHLOW.
x | Spiral Plot | SGPLOT SERIES (axis) and POLYGON (bars) with data manipulation.
x | Stacked Area Graph | SGPLOT BAND.
x | Stacked Bar Graph | SGPLOT VBAR with option GROUP=.
x | Stem and Leaf Plot | PROC UNIVARIATE.
x | Stream Graph | SGPLOT BAND with data manipulation.
x | Sunburst Diagram | No built-in functionality.
x | Tally Chart | No built-in functionality.
x | Timeline | No built-in functionality.<br>Perhaps ODS LAYOUT GRIDDED with PROC ODSTEXT.
x | Timetable | No built-in functionality.<br>Perhaps PROC REPORT.
x | Tree Diagram | No built-in functionality.
x | Treemap | Visual Analytics.
x | Venn Diagram | No built-in functionality.
x | Violin Plot | SGPLOT BAND (violins) and VBOX (box plot) with data manipulation.
x | Word Cloud | Visual Analytics.

One possibility for this project: create a sas-datavizcatalogue repo and create extremely brief/terse SAS examples of each of these plots. There's even the option to purchase the data viz catalogue icons ($60) if we want to really go crazy. Not sure if the repo or the icons is a good idea. Just throwing things out there. Some pages might not even have fully formed examples, but would instead link out to external pages (e.g., See SGF 20xx paper by Author X for an example of how to produce this type of chart). Would be a ton of work though. 

Maybe turn it into a requests-driven project? E.g., we pick the low-hanging fruit, and we put stub pages out there for the more exotic ones, soliciting "issues" from the public. 

Or, maybe we just go with JW's original idea. Which is to pick one or two interesting things from the catalogue and create SAS macros (or papers). E.g., Parallel Coordinates Plot, Parallel Sets.

## Jeremy Advises...

Buy icons. Turn into a 3-column pdf. Distribute internally. Possibly down the road might create a github repo with quick SAS examples.