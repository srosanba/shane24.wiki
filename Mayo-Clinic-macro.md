## ReadMe description:

Expand functionality in Mayo Clinic macro.

## Pre-24 write-up:

Agustin says that RhoFed is using a macro from the Mayo Clinic that helps reporting of model-based output. Kaitie Lawson is doing some work already. Agustin suggested that the macro could see to have a couple of additions:  

1. Small sample size results in exact tests.
1. One of logistic or survivial is not in the macro.

Would need to discuss with Kaitie first to see if she wants/needs the help. 

## Details from Kaitie:

There are three macros: table, tablemrg, and stable. 

macro | description
--- | ---
table | produces demographics tables with tests of differences across groups. 
tablemrg | combines results from multiple calls to table.
stable | produce survival tables with median and cox statistics.

Kaitie's Wish List of Updates

1. Logistic Regression (STABLE Macro)  
  a. No logistic regression analyses are currently available with the macro.  Would be great to add this and format the output appropriately.  
  b. Small counts logistic regression
1. Missing Options  
  a. Will do missing in the BY statement and include or exclude this group from analyses.  Will also display a missing level within a variable. It will not display missing BY values AND missing variables AND do analyses/summaries (only Ns).  
  b. Would be nice to have a ‘Shell’ for data without missing values when other variables have missing values.
1. Dual By Statements  
  a. If you want to have two by groups (i.e. treatment within stratum) you have to make 4 different groups and the display doesn’t look great.  
  b. Only does an analysis across all by variables.  Would like to do across and between different BY groups. 
1. Output Shells  
  a. Would be AMAZING if when a table was output, a specs shell would also get output!
1. Character pvalues compatible with RhoTables  
  a. Currently p-values are output as character with ‘~’ to print super scripts.  You either have to strip the pvalue of the superscript or find the correct numeric p-value to convert it to character before passing to RhoTables.  Would be nice if this variable were already created.
1. Spacing  
  a. Currently every variable has a space between it and the next variable in the table.  For long tables, it would be nice to be able to remove that extra line space if needed.
1. ODS Output Stream  
  a. Currently, only output option is RTF.  It would be nice to have a PDF option.
1. Put nbys in macro variables  
  a. Currently NBY is a variable in the output dataset.  Would be GREAT if the BY variable names and numbers were put into macro variables to be later called by RhoTables.
