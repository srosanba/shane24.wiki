## ReadMe description:

SAS version of something else from http://www.datavizcatalogue.com/

## Pre-24 write-up:

JW says: Maybe start with a list of the items on that catalogue web page and document how they can be created in SAS. That would actually be a really useful paper/resource (maybe a 1 page printable cheatsheet?). “A guide to advanced charting in SAS version X”

## How to Create Data Viz Catalogue Chart Types in SAS

Chart Type | SAS Approach
--- | --- 
Arc Diagram | No built-in functionality.<br>Could finesse with data manipulation, SGPLOT SCATTER and SERIES.
Area Graph | SGPLOT SERIES (line) and BAND (fill).
Bar Chart | SGPLOT VBAR or HBAR.<br>Also available in Visual Analytics.
Box and Whisker Plot | SGPLOT VBOX or HBOX.<br>Also available in Visual Analytics.
Brainstorm | No built-in functionality.<br>Perhaps annotate?
Bubble Chart | SGPLOT BUBBLE.<br>Also available in Visual Analytics.
Bubble Map | SGPLOT POLYGON (map) and BUBBLE (bubbles).<br>Also available in Visual Analytics.
Bullet Graph | SGPLOT HIGHLOW with separate statements for each color/thickness.
Calendar | No built-in functionality.<br>Perhaps annotate?
Candlestick Chart | SGPLOT HIGHLOW statement (multiple).
Chord Diagram | SGPLOT SERIES with separate statements for outer circle and links.
Choropleth Map | SGPLOT POLYGON.<br>Also available in Visual Analytics.
Circle Packing | SGPLOT BUBBLE with data manipulation to size and position the circles.
Connection Map | SGPLOT POLYGON (map) and SERIES (connections).
Density Plot | SGPLOT DENSITY. 
Donut Chart | GTL PIECHART with a filled circle annotation over the top of it. 
Dot Map | SGPLOT POLYGON (map) and SCATTER (dots).<br>Also available in Visual Analytics.
Dot Matrix Chart | SGPLOT SCATTER with data manipulation to determine the position/coloring.
Error Bars | SGPLOT SCATTER with options YERRORLOWER=/YERRORLOWER=.
Flow Chart | No built-in functionality.<br>Brett's macro and Sanjay's blog post are the two approaches I'm aware of.
Flow Map | SGPLOT POLYGON (map) and VECTOR (flows). 
Gantt Chart | No built-in functionality.<br>Seems unlikely to be worth attempting in SAS.
Heatmap | SGPLOT HEATMAP.<br>Also available in Visual Analytics.
Histogram | SGPLOT HISTOGRAM.<br>Also available in Visual Analytics.
Illustration Diagram | Annotate.
Kagi Chart | SGPLOT SERIES with data manipulation.
Line Graph | SGPLOT SERIES.<br>Also available in Visual Analytics.
Marimekko Chart | SGPLOT BAND with data manipulation.
Multi-set Bar Chart | SGPLOT VBAR with option GROUP=.
Network Diagram | Visual Analytics.
Nightingale Rose Chart | No built-in functionality.
Non-ribbon Chord Diagram | SGPLOT SCATTER and SERIES with data manipulation.
Open-high-low-close Chart | SGPLOT HIGHLOW.
**Parallel Coordinates Plot** | No built-in functionality.<br>An SGF 2012 paper shows a solution using GTL SERIES, VECTOR, REFLINE, and SCATTER with data manipulation.
**Parallel Sets** | No built-in functionality.<br>Loosely related to SankeyBarChart.
Pictogram Chart | No built-in functionality.<br>SGPLOT SCATTER with SYMBOLIMAGE.
Pie Chart | GTL PIECHART.
Point and Figure Chart | No built-in functionality.<br>SGPLOT SCATTER with SYMBOLIMAGE.
Population Pyramid | GTL LATTICE HISTOGRAM. 
Proportional Area Chart | No built-in functionality.<br>Hated it!
Radar Chart | 
Radial Bar Chart | 
Radial Column Chart | 
Sankey Diagram | Visual Analytics.
Scatterplot | SGPLOT SCATTER.<br>Also available in Visual Analytics.
Span Chart | 
Spiral Plot | 
Stacked Area Graph | 
Stacked Bar Graph | SGPLOT VBAR with option GROUP=.
Stem and Leaf Plot | 
Stream Graph | 
Sunburst Diagram | 
Tally Chart | 
Timeline | 
Timetable | 
Tree Diagram | 
Treemap | Visual Analytics.
Venn Diagram | 
Violin Plot | 
Word Cloud | Visual Analytics.

One possibility for this project: create a sas-datavizcatalogue repo and create extremely brief/terse SAS examples of each of these plots. There's even the option to purchase the data viz catalogue icons ($60) if we want to really go crazy. Not sure if the repo or the icons is a good idea. Just throwing things out there. Some pages might not even have fully formed examples, but would instead link out to external pages (e.g., See SGF 20xx paper by Author X for an example of how to produce this type of chart). Would be a ton of work though. 

Maybe turn it into a requests-driven project? E.g., we pick the low-hanging fruit, and we put stub pages out there for the more exotic ones, soliciting "issues" from the public. 

Or, maybe we just go with JW's original idea. Which is to pick one or two interesting things from the catalogue and create SAS macros (or papers). E.g., Parallel Coordinates Plot, Parallel Sets.

## Jeremy Advises...

Buy icons. Turn into a 3-column pdf. Distribute internally. Possibly down the road might create a github repo with quick SAS examples.