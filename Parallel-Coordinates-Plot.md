## Repo

The content below represents the initial shane24 treatment of this topic. This work lead to an independent repository that lives [here](https://github.com/srosanba/sas-parallel-coordinates-plot).

If you want to know how that repository came to be, read on...

## Examples

[Wikipedia](https://en.wikipedia.org/wiki/Parallel_coordinates): with ticks and bounding on axes, color by group.

[R on Github](https://github.com/ggobi/cranvas/wiki/Parallel-coordinates-plot): standardized (single) ticked axis and centered with box plots.

[HTML5](http://ncva.itn.liu.se/education-geovisual-analytics/parallel-coordinates-and-radar-chart?l=en): histograms to right of axis lines, min/max only.

[DataVizCatalogue](http://www.datavizcatalogue.com/methods/parallel_coordinates.html): show means only.

[Visualization Zoo](https://homes.cs.washington.edu/~jheer/files/zoo/): min/max only with semi-thick transparent axes.

[Berkeley](http://bdtnp.lbl.gov/Fly-Net/content/bid/pcx/ParallelCoordinates/ParallelCoordinates.html): lots of interesting content, including 3d stuff, but most interesting is the box plots by group.

## Primary Differentiation

* [Percentiles](https://camo.githubusercontent.com/ae6957f5ee19b9ed8940738a0b24325928248a41/687474703a2f2f696d6775722e636f6d2f6e775250562e706e67) vs. [Actual values](https://en.wikipedia.org/wiki/Parallel_coordinates#/media/File:ParCorFisherIris.png)
* For actual values: [Min/max only](http://ncva.itn.liu.se/education-geovisual-analytics/parallel-coordinates-and-radar-chart/1.529856/WorldPCPlotNiger-Sweden-GermanyWeb.png) vs. [Tick values](http://www.datavizcatalogue.com/methods/images/top_images/SVG/parallel_coordinates.svg)
* Bonus features  
  * Overlay [mean/median](http://www.datavizcatalogue.com/methods/images/anatomy/SVG/parallel_coordinates.svg)  
  * Overlay [boxplot](https://camo.githubusercontent.com/e90e51c46fa4d301ee28203129c172fa4496f9ad/687474703a2f2f696d6775722e636f6d2f33635645392e706e67)  
  * Overlay [histogram](http://ncva.itn.liu.se/education-geovisual-analytics/parallel-coordinates-and-radar-chart/1.529856/WorldPCPlotNiger-Sweden-GermanyWeb.png)

## SAS Strategies

Can be done in [SAS VA](http://support.sas.com/documentation/cdl/en/vaug/68027/HTML/default/viewer.htm#n1ly3f4f5473zfn12vnbihjw2n4s.htm), but only as a consequence of a clustering process, so VA is not really usable as a general parallel coordinates plotting tool. 

The best ODS-based approach is from [Prashant Hebbar](https://support.sas.com/resources/papers/proceedings12/267-2012.pdf). I'm not in love with this approach. The individual axis ranges are hardcoded. The standardization is done individually. There are separate vectorPlots for each variable. The axes are done with referenceLine and scatterPlot statements which feel somewhat forced. But, who knows: maybe after some fiddling I will end up realizing that this is in fact the most efficient approach. 

Thinking of writing a macro. Naive thought is to use %AxisOrder on each variable to select nice tick values, use PROC STANDARDIZE to put everything in a [0,1] setting, draw the lines with a (possibly grouped) SERIES, then annotate the axes in place. The axis labels are likely to be the hardest part (how to specify them, what controls to offer, collision-avoidance, etc.). 

Alternatively, or perhaps as an option within the macro, maybe forego the %AxisOrder and simply plot everything on a min/max (or percentile) basis. 

## First Pass at Something in SAS
![fisher iris](https://github.com/srosanba/shane24/blob/master/img/iris.png)

## Enhancements list

1. ~~Min/Max tick marks only.~~
1. Outer axes only, but consolidated across measures (i.e., no standardization).
1. ~~Add minimum and maximum values for each measure below and above plots.~~
1. ~~Add full axes for each measure.~~
1. Overlay statistics (mean/median) for each by group. 
1. Overlay boxplots for non-grouped data.
1. Overlay histograms for non-grouped data.
1. Overlay boxplots for grouped data.

## Different styles of y-axis

`axistype=percentiles`

![percentiles](https://github.com/srosanba/shane24/blob/master/img/iris_noby_percentiles.png)

`axistype=minmaxtext`

![minmaxtext](https://github.com/srosanba/shane24/blob/master/img/iris_noby_minmaxtext.png)

`axistype=minmaxvalues`

![minmaxvalues](https://github.com/srosanba/shane24/blob/master/img/iris_noby_minmaxvalues.png)

`axistype=datavalues`

![datavalues](https://github.com/srosanba/shane24/blob/master/img/iris_noby_datavalues.png)

`other=mmv`

![mmv](https://github.com/srosanba/shane24/blob/master/img/iris_noby_ppmmv.png)

`linecolor=orange`

![orange](https://github.com/srosanba/shane24/blob/master/img/cars_noby_ppmmv.png)

`other=backlight`

![backlight](https://github.com/srosanba/shane24/blob/master/img/cars_noby_backlight.png)

## Design Decisions

- Two best looks seem to be:  
  - Standardize data and show percentiles on yaxis/y2axis.  
  - Use %axisorder to pick tick ranges and use backlighting to show tick values.
- Best implementation is likely with axistype=percentiles|datavalues.
- Toying with the idea of having a data-prep step and then a plotting step.  
  - There are too many options to deal with in the plotting to reasonably incorporate all of them into macro parameters. Might make more sense to generate basic plotting code in the spirit of TMPLOUT and let the user deal with customization on the back end.
- Structure of macro would be to deal with each var separately.  
  - Run %axisorder based on original values.  
  - Normalize to either percentiles or datavalues standards.  
  - Stack back together again.
  - Deal with legend bits (special records and format).  
  - Plotting code for by and non-by versions (separate vs. branching).