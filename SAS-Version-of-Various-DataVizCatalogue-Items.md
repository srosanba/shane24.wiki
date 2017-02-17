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
[![bullet graph](http://www.datavizcatalogue.com/images/buttons/SVG/on/bullet_chart.svg)](http://www.datavizcatalogue.com/methods/bullet_graph.html) | Bullet Graph | SGPLOT HIGHLOW with separate statements for each color/thickness.
[![calendar](http://www.datavizcatalogue.com/images/buttons/SVG/on/calendar.svg)](http://www.datavizcatalogue.com/methods/calendar.html) | Calendar | No built-in functionality.<br>Perhaps annotate?
[![candlestick chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/candlestick_chart.svg)](http://www.datavizcatalogue.com/methods/candlestick_chart.html) | Candlestick Chart | SGPLOT HIGHLOW statement (multiple).
[![chord diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/chord_diagram.svg)](http://www.datavizcatalogue.com/methods/chord_diagram.html) | Chord Diagram | SGPLOT SERIES with separate statements for outer circle and links.
[![choropleth map](http://www.datavizcatalogue.com/images/buttons/SVG/on/choropleth_map.svg)](http://www.datavizcatalogue.com/methods/choropleth.html) | Choropleth Map | SGPLOT POLYGON.<br>Also available in Visual Analytics.
[![circle packing](http://www.datavizcatalogue.com/images/buttons/SVG/on/circle_packing.svg)](http://www.datavizcatalogue.com/methods/circle_packing.html) | Circle Packing | SGPLOT BUBBLE with data manipulation to size and position the circles.
[![connection map](http://www.datavizcatalogue.com/images/buttons/SVG/on/connection_map.svg)](http://www.datavizcatalogue.com/methods/connection_map.html) | Connection Map | SGPLOT POLYGON (map) and SERIES (connections).
[![density plot](http://www.datavizcatalogue.com/images/buttons/SVG/on/density_plot.svg)](http://www.datavizcatalogue.com/methods/density_plot.html) | Density Plot | SGPLOT DENSITY. 
[![donut chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/donut_chart.svg)](http://www.datavizcatalogue.com/methods/donut_chart.html) | Donut Chart | GTL PIECHART with a filled circle annotation over the top of it. 
[![point map](http://www.datavizcatalogue.com/images/buttons/SVG/on/point map.svg)](http://www.datavizcatalogue.com/methods/dot_map.html) | Dot Map | SGPLOT POLYGON (map) and SCATTER (dots).<br>Also available in Visual Analytics.
[![dot matrix chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/dot_matrix_chart.svg)](http://www.datavizcatalogue.com/methods/dot_matrix_chart.html) | Dot Matrix Chart | SGPLOT SCATTER with data manipulation to determine the position/coloring.
[![error bars](http://www.datavizcatalogue.com/images/buttons/SVG/on/error_bars.svg)](http://www.datavizcatalogue.com/methods/error_bars.html) | Error Bars | SGPLOT SCATTER with options YERRORLOWER=/YERRORLOWER=.
[![flow chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/flow_chart.svg)](http://www.datavizcatalogue.com/methods/flow_chart.html) | Flow Chart | No built-in functionality.<br>Brett's macro and Sanjay's blog post are the two approaches I'm aware of.
[![flow map](http://www.datavizcatalogue.com/images/buttons/SVG/on/flow_map.svg)](http://www.datavizcatalogue.com/methods/flow_map.html) | Flow Map | SGPLOT POLYGON (map) and VECTOR (flows). 
[![gantt chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/gantt_chart.svg)](http://www.datavizcatalogue.com/methods/gantt_chart.html) | Gantt Chart | No built-in functionality.<br>Seems unlikely to be worth attempting in SAS.
[![heat map](http://www.datavizcatalogue.com/images/buttons/SVG/on/heat_map.svg)](http://www.datavizcatalogue.com/methods/heat_map.html) | Heatmap | SGPLOT HEATMAP.<br>Also available in Visual Analytics.
[![histogram](http://www.datavizcatalogue.com/images/buttons/SVG/on/histogram.svg)](http://www.datavizcatalogue.com/methods/histogram.html) | Histogram | SGPLOT HISTOGRAM.<br>Also available in Visual Analytics.
[![illustration diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/illustration_diagram.svg)](http://www.datavizcatalogue.com/methods/illustration_diagram.html) | Illustration Diagram | Annotate.
[![kagi chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/kagi_chart.svg)](http://www.datavizcatalogue.com/methods/kagi_chart.html) | Kagi Chart | SGPLOT SERIES with data manipulation.
[![line graph](http://www.datavizcatalogue.com/images/buttons/SVG/on/line_graph.svg)](http://www.datavizcatalogue.com/methods/line_graph.html) | Line Graph | SGPLOT SERIES.<br>Also available in Visual Analytics.
[![marimekko chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/marimekko_chart.svg)](http://www.datavizcatalogue.com/methods/marimekko_chart.html) | Marimekko Chart | SGPLOT BAND with data manipulation.
[![multiset bar chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/multiset_bar_chart.svg)](http://www.datavizcatalogue.com/methods/multiset_bar_chart.html) | Multi-set Bar Chart | SGPLOT VBAR with option GROUP=.
[![network diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/network_diagram.svg)](http://www.datavizcatalogue.com/methods/network_diagram.html) | Network Diagram | Visual Analytics.
[![nightingale rose chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/nightingale_rose_chart.svg)](http://www.datavizcatalogue.com/methods/nightingale_rose_chart.html) | Nightingale Rose Chart | SGPLOT POLYGON (wedges) and VECTOR (axes) with data manipulation. 
[![non ribbon chord diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/non_ribbon_chord_diagram.svg)](http://www.datavizcatalogue.com/methods/non_ribbon_chord_diagram.html) | Non-ribbon Chord Diagram | SGPLOT SCATTER and SERIES with data manipulation.
[![open-high-low-close chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/open-high-low-close chart.svg)](http://www.datavizcatalogue.com/methods/OHLC_chart.html) | Open-high-low-close Chart | SGPLOT HIGHLOW.
[![parallel coordinates](http://www.datavizcatalogue.com/images/buttons/SVG/on/parallel_coordinates.svg)](http://www.datavizcatalogue.com/methods/parallel_coordinates.html) | Parallel Coordinates Plot | No built-in functionality.<br>An SGF 2012 paper shows a solution using GTL SERIES, VECTOR, REFLINE, and SCATTER with data manipulation.
[![parallel sets](http://www.datavizcatalogue.com/images/buttons/SVG/on/parallel_sets.svg)](http://www.datavizcatalogue.com/methods/parallel_sets.html) | **Parallel Sets** | No built-in functionality.<br>Loosely related to SankeyBarChart.
[![pictogram chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/pictogram_chart.svg)](http://www.datavizcatalogue.com/methods/pictogram_chart.html) | Pictogram Chart | No built-in functionality.<br>SGPLOT SCATTER with SYMBOLIMAGE.
[![pie chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/pie_chart.svg)](http://www.datavizcatalogue.com/methods/pie_chart.html) | Pie Chart | GTL PIECHART.
[![point and figure chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/point_and_figure_chart.svg)](http://www.datavizcatalogue.com/methods/point_and_figure_chart.html) | Point and Figure Chart | No built-in functionality.<br>SGPLOT SCATTER with SYMBOLIMAGE.
[![population pyramid](http://www.datavizcatalogue.com/images/buttons/SVG/on/population_pyramid.svg)](http://www.datavizcatalogue.com/methods/population_pyramid.html) | Population Pyramid | GTL LATTICE HISTOGRAM. 
[![proportional area chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/proportional_area_chart.svg)](http://www.datavizcatalogue.com/methods/proportional_area_chart.html) | Proportional Area Chart | No built-in functionality.<br>Hated it!
[![radar chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/radar_chart.svg)](http://www.datavizcatalogue.com/methods/radar_chart.html) | Radar Chart | SGPLOT POLYGON (radar) and VECTOR (axes).
[![radial bar chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/radial_bar_chart.svg)](http://www.datavizcatalogue.com/methods/radial_bar_chart.html) | Radial Bar Chart | SGPLOT SERIES with data manipulation.
[![radial column chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/radial column chart.svg)](http://www.datavizcatalogue.com/methods/radial_column_chart.html) | Radial Column Chart | SGPLOT HIGHLOW (bars) and VECTOR (axes) with data manipulation.
[![sankey diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/sankey_diagram.svg)](http://www.datavizcatalogue.com/methods/sankey_diagram.html) | Sankey Diagram | Visual Analytics.
[![scatterplot](http://www.datavizcatalogue.com/images/buttons/SVG/on/scatterplot.svg)](http://www.datavizcatalogue.com/methods/scatterplot.html) | Scatterplot | SGPLOT SCATTER.<br>Also available in Visual Analytics.
[![span chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/span_chart.svg)](http://www.datavizcatalogue.com/methods/span_chart.html) | Span Chart | SGPLOT HIGHLOW.
[![spiral plot](http://www.datavizcatalogue.com/images/buttons/SVG/on/spiral_plot.svg)](http://www.datavizcatalogue.com/methods/spiral_plot.html) | Spiral Plot | SGPLOT SERIES (axis) and POLYGON (bars) with data manipulation.
[![stacked area graph](http://www.datavizcatalogue.com/images/buttons/SVG/on/stacked_area_graph.svg)](http://www.datavizcatalogue.com/methods/stacked_area_graph.html) | Stacked Area Graph | SGPLOT BAND.
[![stacked bar graph](http://www.datavizcatalogue.com/images/buttons/SVG/on/stacked_bar_graph.svg)](http://www.datavizcatalogue.com/methods/stacked_bar_graph.html) | Stacked Bar Graph | SGPLOT VBAR with option GROUP=.
[![stem and leaf plot](http://www.datavizcatalogue.com/images/buttons/SVG/on/stem_and_leaf_plot.svg)](http://www.datavizcatalogue.com/methods/stem_and_leaf_plot.html) | Stem and Leaf Plot | PROC UNIVARIATE.
[![stream graph](http://www.datavizcatalogue.com/images/buttons/SVG/on/stream_graph.svg)](http://www.datavizcatalogue.com/methods/stream_graph.html) | Stream Graph | SGPLOT BAND with data manipulation.
[![sunburst diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/sunburst_diagram.svg)](http://www.datavizcatalogue.com/methods/sunburst_diagram.html) | Sunburst Diagram | No built-in functionality.
[![tally chart](http://www.datavizcatalogue.com/images/buttons/SVG/on/tally_chart.svg)](http://www.datavizcatalogue.com/methods/tally_chart.html) | Tally Chart | No built-in functionality.
[![timeline](http://www.datavizcatalogue.com/images/buttons/SVG/on/timeline.svg)](http://www.datavizcatalogue.com/methods/timeline.html) | Timeline | No built-in functionality.<br>Perhaps ODS LAYOUT GRIDDED with PROC ODSTEXT.
[![time table](http://www.datavizcatalogue.com/images/buttons/SVG/on/time_table.svg)](http://www.datavizcatalogue.com/methods/time_table.html) | Timetable | No built-in functionality.<br>Perhaps PROC REPORT.
[![tree diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/tree_diagram.svg)](http://www.datavizcatalogue.com/methods/tree_diagram.html) | Tree Diagram | No built-in functionality.
[![treemap](http://www.datavizcatalogue.com/images/buttons/SVG/on/treemap.svg)](http://www.datavizcatalogue.com/methods/treemap.html) | Treemap | Visual Analytics.
[![venn diagram](http://www.datavizcatalogue.com/images/buttons/SVG/on/venn_diagram.svg)](http://www.datavizcatalogue.com/methods/venn_diagram.html) | Venn Diagram | No built-in functionality.
[![violin plot](http://www.datavizcatalogue.com/images/buttons/SVG/on/violin_plot.svg)](http://www.datavizcatalogue.com/methods/violin_plot.html) | Violin Plot | SGPLOT BAND (violins) and VBOX (box plot) with data manipulation.
[![word cloud](http://www.datavizcatalogue.com/images/buttons/SVG/on/word_cloud.svg)](http://www.datavizcatalogue.com/methods/word_cloud.html) | Word Cloud | Visual Analytics.

One possibility for this project: create a sas-datavizcatalogue repo and create extremely brief/terse SAS examples of each of these plots. There's even the option to purchase the data viz catalogue icons ($60) if we want to really go crazy. Not sure if the repo or the icons is a good idea. Just throwing things out there. Some pages might not even have fully formed examples, but would instead link out to external pages (e.g., See SGF 20xx paper by Author X for an example of how to produce this type of chart). Would be a ton of work though. 

Maybe turn it into a requests-driven project? E.g., we pick the low-hanging fruit, and we put stub pages out there for the more exotic ones, soliciting "issues" from the public. 

Or, maybe we just go with JW's original idea. Which is to pick one or two interesting things from the catalogue and create SAS macros (or papers). E.g., Parallel Coordinates Plot, Parallel Sets.

## Jeremy Advises...

Buy icons. Turn into a 3-column pdf. Distribute internally. Possibly down the road might create a github repo with quick SAS examples.