## ReadMe description:

SAS implementation of "Safety Explorer - Snapshots"

1. This is primarily a tool to help validate the output from CF.
1. This is NOT a quick-start for CSR displays.

## Pre-24 write-up:

Something similar was attempted previously with the AE Explorer. The webcharts call was parsed and translated into a SAS macro. This macro then generated an static version of the chart that could be used to validate the interactive version. 

The scope of this item would be to identify all of the separate SE chart types and write macros for each of them. One aspect that is unclear is, will the SAS program detect what charts are in the SE, or will the user have to specify the charts to replicate manually? Will require some investigation into the structure of CF.
