## ReadMe description:

SAS version of stream graph.

## Pre-24 write-up:

Looks kind of busy to me. That said, investigate how such a plot would be produced in SAS (likely shares features with the later examples from Spencer's violin plot presentation). 

## Findings

Looks like the plotting code is the easy part (BAND statement with GROUP= option). The "hard" part will be the data manipulation in which all of the different band boundaries are calculated. Possible complications include:

* What order to put groups in.  
  * Is it alpha, rank-based, random, other?
* Groups disappearing and reappearing.  
  * I.e., how to feather them in and out of existence.
* How to label groups.
  * Especially when there are a large number of groups and/or small slivers.

## Tentative Conclusion

This is mostly data viz eye candy. An interactive version makes some sense. A static SAS version is probably not all that useful, at least not without an accompanying paneled supplement with fixed baselines.