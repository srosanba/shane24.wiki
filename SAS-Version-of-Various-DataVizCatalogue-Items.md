## ReadMe description:

SAS version of something else from http://www.datavizcatalogue.com/

## Pre-24 write-up:

JW says: Maybe start with a list of the items on that catalogue web page and document how they can be created in SAS. That would actually be a really useful paper/resource (maybe a 1 page printable cheatsheet?). “A guide to advanced charting in SAS version X”

## How to Create Data Viz Catalogue Chart Types in SAS

Data Viz Cat | Chart Type | SAS Approach
--- | --- | --- 
[![arc diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/arc_diagram.svg)](http://www.datavizcatalogue.com/methods/arc_diagram.html) | Arc Diagram | No built-in functionality.<br>Could finesse with data manipulation, SGPLOT SCATTER and SERIES.
[![area graph](http://www.datavizcatalogue.com/images/buttons/SVG/on/area_graph.svg)](http://www.datavizcatalogue.com/methods/area_graph.html) | Area Graph | SGPLOT SERIES (line) and BAND (fill).
[![bar chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/bar_graph.svg)](http://www.datavizcatalogue.com/methods/bar_chart.html) | Bar Graph | SGPLOT VBAR or HBAR.<br>Also available in Visual Analytics.
[![box plot](http://www.datavizcatalogue.com/images/buttons/SVG/on/box_plot.svg)](http://www.datavizcatalogue.com/methods/box_plot.html) | Box and Whisker Plot | SGPLOT VBOX or HBOX.<br>Also available in Visual Analytics.
[![brainstorm](http://www.datavizcatalogue.com/images/buttons/SVG/on/brainstorm.svg)](http://www.datavizcatalogue.com/methods/brainstorm.html) | Brainstorm | No built-in functionality.<br>Perhaps annotate?
[![bubble chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/bubble_chart.svg)](http://www.datavizcatalogue.com/methods/bubble_chart.html) | Bubble Chart | SGPLOT BUBBLE.<br>Also available in Visual Analytics.
[![bubble map](http://www.datavizcatalogue.com/images/buttons/SVG/on/bubble_map.svg)](http://www.datavizcatalogue.com/methods/bubble_map.html) | Bubble Map | SGPLOT POLYGON (map) and BUBBLE (bubbles).<br>Also available in Visual Analytics.
[![bullet chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/bullet_chart.svg)](http://www.datavizcatalogue.com/methods/bullet_chart.html) | Bullet Graph | SGPLOT HIGHLOW with separate statements for each color/thickness.
[![calendar](http://www.datavizcatalogue.com/images/buttons/SVG/on/calendar.svg)](http://www.datavizcatalogue.com/methods/calendar.html) | Calendar | No built-in functionality.<br>Perhaps annotate?
[![candlestick chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/candlestick_chart.svg)](http://www.datavizcatalogue.com/methods/candlestick_chart.html) | Candlestick Chart | SGPLOT HIGHLOW statement (multiple).
[![chord diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/chord_diagram.svg)](http://www.datavizcatalogue.com/methods/chord_diagram.html) | Chord Diagram | SGPLOT SERIES with separate statements for outer circle and links.
[![choropleth map](http://www.datavizcatalogue.com/images/buttons/SVG/on/choropleth_map.svg)](http://www.datavizcatalogue.com/methods/choropleth_map.html) | Choropleth Map | SGPLOT POLYGON.<br>Also available in Visual Analytics.
[![circle packing](http://www.datavizcatalogue.com/images/buttons/SVG/on/circle_packing.svg)](http://www.datavizcatalogue.com/methods/circle_packing.html) | Circle Packing | SGPLOT BUBBLE with data manipulation to size and position the circles.
[![connection map](http://www.datavizcatalogue.com/images/buttons/SVG/on/connection_map.svg)](http://www.datavizcatalogue.com/methods/connection_map.html) | Connection Map | SGPLOT POLYGON (map) and SERIES (connections).
[![density plot](http://www.datavizcatalogue.com/images/buttons/SVG/on/density_plot.svg)](http://www.datavizcatalogue.com/methods/density_plot.html) | Density Plot | SGPLOT DENSITY. 
[![donut chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/donut_chart.svg)](http://www.datavizcatalogue.com/methods/donut_chart.html) | Donut Chart | GTL PIECHART with a filled circle annotation over the top of it. 
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Dot Map | SGPLOT POLYGON (map) and SCATTER (dots).<br>Also available in Visual Analytics.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Dot Matrix Chart | SGPLOT SCATTER with data manipulation to determine the position/coloring.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Error Bars | SGPLOT SCATTER with options YERRORLOWER=/YERRORLOWER=.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Flow Chart | No built-in functionality.<br>Brett's macro and Sanjay's blog post are the two approaches I'm aware of.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Flow Map | SGPLOT POLYGON (map) and VECTOR (flows). 
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Gantt Chart | No built-in functionality.<br>Seems unlikely to be worth attempting in SAS.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Heatmap | SGPLOT HEATMAP.<br>Also available in Visual Analytics.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Histogram | SGPLOT HISTOGRAM.<br>Also available in Visual Analytics.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Illustration Diagram | Annotate.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Kagi Chart | SGPLOT SERIES with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Line Graph | SGPLOT SERIES.<br>Also available in Visual Analytics.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Marimekko Chart | SGPLOT BAND with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Multi-set Bar Chart | SGPLOT VBAR with option GROUP=.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Network Diagram | Visual Analytics.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Nightingale Rose Chart | SGPLOT POLYGON (wedges) and VECTOR (axes) with data manipulation. 
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Non-ribbon Chord Diagram | SGPLOT SCATTER and SERIES with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Open-high-low-close Chart | SGPLOT HIGHLOW.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | **Parallel Coordinates Plot** | No built-in functionality.<br>An SGF 2012 paper shows a solution using GTL SERIES, VECTOR, REFLINE, and SCATTER with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | **Parallel Sets** | No built-in functionality.<br>Loosely related to SankeyBarChart.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Pictogram Chart | No built-in functionality.<br>SGPLOT SCATTER with SYMBOLIMAGE.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Pie Chart | GTL PIECHART.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Point and Figure Chart | No built-in functionality.<br>SGPLOT SCATTER with SYMBOLIMAGE.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Population Pyramid | GTL LATTICE HISTOGRAM. 
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Proportional Area Chart | No built-in functionality.<br>Hated it!
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Radar Chart | SGPLOT POLYGON (radar) and VECTOR (axes).
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Radial Bar Chart | SGPLOT SERIES with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Radial Column Chart | SGPLOT HIGHLOW (bars) and VECTOR (axes) with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Sankey Diagram | Visual Analytics.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Scatterplot | SGPLOT SCATTER.<br>Also available in Visual Analytics.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Span Chart | SGPLOT HIGHLOW.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Spiral Plot | SGPLOT SERIES (axis) and POLYGON (bars) with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Stacked Area Graph | SGPLOT BAND.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Stacked Bar Graph | SGPLOT VBAR with option GROUP=.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Stem and Leaf Plot | PROC UNIVARIATE.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Stream Graph | SGPLOT BAND with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Sunburst Diagram | No built-in functionality.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Tally Chart | No built-in functionality.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Timeline | No built-in functionality.<br>Perhaps ODS LAYOUT GRIDDED with PROC ODSTEXT.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Timetable | No built-in functionality.<br>Perhaps PROC REPORT.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Tree Diagram | No built-in functionality.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Treemap | Visual Analytics.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Venn Diagram | No built-in functionality.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Violin Plot | SGPLOT BAND (violins) and VBOX (box plot) with data manipulation.
[![](http://www.datavizcatalogue.com/images/buttons/SVG/on/.svg)](http://www.datavizcatalogue.com/methods/.html) | Word Cloud | Visual Analytics.

One possibility for this project: create a sas-datavizcatalogue repo and create extremely brief/terse SAS examples of each of these plots. There's even the option to purchase the data viz catalogue icons ($60) if we want to really go crazy. Not sure if the repo or the icons is a good idea. Just throwing things out there. Some pages might not even have fully formed examples, but would instead link out to external pages (e.g., See SGF 20xx paper by Author X for an example of how to produce this type of chart). Would be a ton of work though. 

Maybe turn it into a requests-driven project? E.g., we pick the low-hanging fruit, and we put stub pages out there for the more exotic ones, soliciting "issues" from the public. 

Or, maybe we just go with JW's original idea. Which is to pick one or two interesting things from the catalogue and create SAS macros (or papers). E.g., Parallel Coordinates Plot, Parallel Sets.

## Jeremy Advises...

Buy icons. Turn into a 3-column pdf. Distribute internally. Possibly down the road might create a github repo with quick SAS examples.