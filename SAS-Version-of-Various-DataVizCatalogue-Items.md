## ReadMe description:

SAS version of something else from http://www.datavizcatalogue.com/

## Pre-24 write-up:

JW says: Maybe start with a list of the items on that catalogue web page and document how they can be created in SAS. That would actually be a really useful paper/resource (maybe a 1 page printable cheatsheet?). “A guide to advanced charting in SAS version X”

## How to Create in SAS's ODS Graphics

Chart Type | SAS Approach
--- | --- 
Arc Diagram | No built-in functionality. Would likely need to combine data manipulation with SGPLOT's SCATTER and SERIES statements.
Area Graph | Use SGPLOT's SERIES (line) and BAND (fill) statements.
Bar Chart | Use SGPLOT's VBAR or HBAR statement.
Box and Whisker Plot | Use SGPLOT's VBOX or HBOX statement.
Brainstorm | No built-in functionality. Perhaps annotate?
Bubble Chart | Use SGPLOT's BUBBLE statement.
Bubble Map | Use SGPLOT's POLYGON (map) and BUBBLE (bubbles) statements.
Bullet Graph | Use SGPLOT's HIGHLOW statement with separate statements for each color or thickness.
Calendar | No built-in functionality. Perhaps annotate?
Candlestick Chart | Use SGPLOT's HIGHLOW statement multiple times.
Chord Diagram | Use SGPLOT's SERIES statement with separate statements for outer circle and links.
Choropleth Map | Use SGPLOT's POLYGON statement.
Circle Packing | Use SGPLOT'S BUBBLE statement with data manipulation to size and position the circles.
Connection Map | Use SGPLOT's POLYGON (map) and SERIES (connections) statements.
Density Plot | Use SGPLOT's DENSITY statement. 
Donut Chart | Use GTL's PIECHART statement with a filled circle annotated over the top of it. 
Dot Map | Use SGPLOT's POLYGON (map) and SCATTER (dots) statements.
Dot Matrix Chart | Use SGPLOT's SCATTER statement with data manipulation to determine the position/coloring.
Error Bars | Use SGPLOT's SCATTER statement with YERRORLOWER/YERRORLOWER.
Flow Chart | No built-in functionality. Brett's macro and Sanjay's blog post are the two approaches I'm aware of.
Flow Map | Use SGPLOT's POLYGON (map) and VECTOR (flows) statements. 
Gantt Chart | 
Heatmap | Use SGPLOT's HEATMAP statement.
Histogram | Use SGPLOT's HISTOGRAM statement.
Illustration Diagram | 
Kagi Chart | 
Line Graph | Use SGPLOT's SERIES statement.
Marimekko Chart | 
Multi-set Bar Chart | Use SGPLOT's VBAR statement with GROUP= option.
Network Diagram | 
Nightingale Rose Chart | 
Non-ribbon Chord Diagram | 
Open-high-low-close Chart | 
Parallel Coordinates Plot | 
Parallel Sets | 
Pictogram Chart | 
Pie Chart | Use GTL's PIECHART statement.
Point and Figure Chart | 
Population Pyramid | 
Proportional Area Chart | 
Radar Chart | 
Radial Bar Chart | 
Radial Column Chart | 
Sankey Diagram | 
Scatterplot | Use SGPLOT's SCATTER statement.
Span Chart | 
Spiral Plot | 
Stacked Area Graph | 
Stacked Bar Graph | Use SGPLOT's VBAR statement with GROUP= option.
Stem and Leaf Plot | 
Stream Graph | 
Sunburst Diagram | 
Tally Chart | 
Timeline | 
Timetable | 
Tree Diagram | 
Treemap | 
Venn Diagram | 
Violin Plot | 
Word Cloud | 