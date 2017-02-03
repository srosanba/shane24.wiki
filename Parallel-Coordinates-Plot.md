## Examples

[Wikipedia](https://en.wikipedia.org/wiki/Parallel_coordinates): with ticks and bounding on axes, color by group.

[R on Github](https://github.com/ggobi/cranvas/wiki/Parallel-coordinates-plot): standardized (single) ticked axis and centered with box plots.

[HTML5](http://ncva.itn.liu.se/education-geovisual-analytics/parallel-coordinates-and-radar-chart?l=en): histograms to right of axis lines, min/max only.

[DataVizCatalogue](http://www.datavizcatalogue.com/methods/parallel_coordinates.html): show means only.

[Visualization Zoo](https://homes.cs.washington.edu/~jheer/files/zoo/): min/max only with semi-thick transparent axes.

[Berkeley](http://bdtnp.lbl.gov/Fly-Net/content/bid/pcx/ParallelCoordinates/ParallelCoordinates.html): lots of interesting content, including 3d stuff, but most interesting is the box plots by group.

## SAS Strategies

Can be done in [SAS VA](http://support.sas.com/documentation/cdl/en/vaug/68027/HTML/default/viewer.htm#n1ly3f4f5473zfn12vnbihjw2n4s.htm). 

The best ODS-based approach is from [Prashant Hebbar](https://support.sas.com/resources/papers/proceedings12/267-2012.pdf). 

Thinking of writing a macro. Current thought is to use %AxisOrder on each variable to select nice tick values, us PROC STANDARDIZE to put everything in a [0,1] setting, draw the lines with SERIES, then annotate the axes in place. The axis labels is likely to be the hardest part (how to specify them, what controls to offer, collision-avoidance, etc.). 

Alternatively, or perhaps as an option within the macro, maybe forego the %AxisOrder and simply plot everything on a min/max (or percentile) basis. 