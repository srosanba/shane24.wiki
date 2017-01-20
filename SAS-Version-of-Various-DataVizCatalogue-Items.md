## ReadMe description:

SAS version of something else from http://www.datavizcatalogue.com/

## Pre-24 write-up:

JW says: Maybe start with a list of the items on that catalogue web page and document how they can be created in SAS. That would actually be a really useful paper/resource (maybe a 1 page printable cheatsheet?). “A guide to advanced charting in SAS version X”

## How to Create in SAS's ODS Graphics

1. Arc Diagram  
  a. No built-in functionality. Would likely need to combine data manipulation with SGPLOT's SCATTER and SERIES statements.
1. Area Graph  
  a. Use SGPLOT's SERIES (line) and BAND (fill) statements.
1. Bar Chart  
  a. Use SGPLOT's VBAR or HBAR statement.
1. Box and Whisker Plot  
  a. Use SGPLOT's VBOX or HBOX statement.
1. Brainstorm  
  a. No built-in functionality. Perhaps annotate?
1. Bubble Chart  
  a. Use SGPLOT's BUBBLE statement.
1. Bubble Map  
  a. Use SGPLOT's POLYGON (map) and BUBBLE (bubbles) statements.
1. Bullet Graph  
  a. Use SGPLOT's HIGHLOW statement with separate statements for each color or thickness.
1. Calendar  
  a. No built-in functionality. Perhaps annotate?
1. Candlestick Chart  
  a. Use SGPLOT's HIGHLOW statement multiple times.
1. Chord Diagram  
  a. Use SGPLOT's SERIES statement with separate statements for outer circle and links.
1. Choropleth Map  
  a. Use SGPLOT's POLYGON statement.
1. Circle Packing  
  a. Use SGPLOT'S BUBBLE statement with data manipulation to size and position the circles.
1. Connection Map  
  a. Use SGPLOT's POLYGON (map) and SERIES (connections) statements.
1. Density Plot  
  a. Use SGPLOT's DENSITY statement. 
1. Donut Chart  
  a. Use GTL's PIECHART statement with a filled circle annotated over the top of it. 
1. Dot Map  
  a. Use SGPLOT's POLYGON (map) and SCATTER (dots) statements.
1. Dot Matrix Chart  
  a. Use SGPLOT's SCATTER statement with data manipulation to determine the position/coloring.
1. Error Bars  
  a. Use SGPLOT's SCATTER statement with YERRORLOWER/YERRORLOWER.
1. Flow Chart  
  a. No built-in functionality. Brett's macro and Sanjay's blog post are the two approaches I'm aware of.
1. Flow Map  
  a. Use SGPLOT's POLYGON (map) and VECTOR (flows) statements. 
1. Gantt Chart  
  a. 
1. Heatmap  
  a. Use SGPLOT's HEATMAP statement.
1. Histogram  
  a. Use SGPLOT's HISTOGRAM statement.
1. Illustration Diagram  
  a. 
1. Kagi Chart  
  a. 
1. Line Graph  
  a. Use SGPLOT's SERIES statement.
1. Marimekko Chart  
  a. 
1. Multi-set Bar Chart  
  a. Use SGPLOT's VBAR statement with GROUP= option.
1. Network Diagram  
  a. 
1. Nightingale Rose Chart  
  a. 
1. Non-ribbon Chord Diagram  
  a. 
1. Open-high-low-close Chart  
  a. 
1. Parallel Coordinates Plot  
  a. 
1. Parallel Sets  
  a. 
1. Pictogram Chart  
  a. 
1. Pie Chart  
  a. Use GTL's PIECHART statement.
1. Point and Figure Chart  
  a. 
1. Population Pyramid  
  a. 
1. Proportional Area Chart  
  a. 
1. Radar Chart  
  a. 
1. Radial Bar Chart  
  a. 
1. Radial Column Chart  
  a. 
1. Sankey Diagram  
  a. 
1. Scatterplot  
  a. Use SGPLOT's SCATTER statement.
1. Span Chart  
  a. 
1. Spiral Plot  
  a. 
1. Stacked Area Graph  
  a. 
1. Stacked Bar Graph  
  a. Use SGPLOT's VBAR statement with GROUP= option.
1. Stem and Leaf Plot  
  a. 
1. Stream Graph  
  a. 
1. Sunburst Diagram  
  a. 
1. Tally Chart  
  a. 
1. Timeline  
  a. 
1. Timetable  
  a. 
1. Tree Diagram  
  a. 
1. Treemap  
  a. 
1. Venn Diagram  
  a. 
1. Violin Plot  
  a. 
1. Word Cloud  
  a. 