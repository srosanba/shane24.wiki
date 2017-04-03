## ReadMe description:

Learn to use StatRep, the SAS-promoted package for producing papers that contain text, code, and results all in one file. 

## Pre-24 write-up:

StatRep is a LaTeX-based package for creating documents that include text, code, and results all in one file. The process involves writing/formatting the text in LaTeX (i.e., a programming language). 

1. You embed all of the SAS code within the LaTeX file but use special syntax to selectively display only the desired subset of the SAS code in the document. 
1. You compile the file to generate a preliminary document and a SAS program. 
1. You then run the SAS program to generate the outputs. 
1. Finally you recompile the file to pull in the outputs. 

Applications would include:

1. Writing conference papers.
1. Writing articles for publication.

Initial investigation would be to see how long it takes to write the world's simplest paper from scratch. Eventual goal is to determine how complicated it would be to teach others at Rho how to use the package. For instance, if it was just for creating SUG papers, could a template be provided from which papers could easily be written?

## Links

Home page for [StatRep](http://support.sas.com/rnd/app/papers/statrep.html).

StatRep [manual](http://support.sas.com/rnd/app/papers/statrep/statrepmanual.pdf).

Link to [Arnold/Kuhfeld paper](http://support.sas.com/resources/papers/proceedings12/324-2012.pdf).

Link to SAS Community page on [TeX and LaTeX](http://www.sascommunity.org/wiki/TeX_and_LaTeX).

Michelle Krummel's *excellent* tutorials on [youtube](https://www.youtube.com/user/mrskrummel).

## Progress

In one shane24/graphcis24 session I was able to install the necessary software, learn enough LaTeX to be dangerous, and draft the first 1.75 pages of a SESUG paper. Here are links to the [PDF](https://github.com/srosanba/shane24/blob/master/src/pcp.pdf) and [TEX](https://github.com/srosanba/shane24/blob/master/src/pcp.tex) files. 

## Should we or shouldn't we move forward with this? 

* The package does have the advantage of binding code and output together, making it easy to change your mind and rewrite vast sections of your paper with little penalty. 
* I could imagine being able to create conference-specific seed documents from which papers could be written (there appears to be a SAS Communities page devoted to this).  
* I could also image folks using this package when trying to generate output that isn't (yet) meant for publication.
* If we are creating outputs for which there are ultra-strict formatting requirements (e.g., papers going to journals?), then this might not be the best choice. Conforming to ultra-strict requirements does not appear to be trivial, especially in comparison to Word.

## Tentative Plan

JW advises to present what I've learned so far to RhoSUG. 

Additionally, I would like to spend another day or two playing around with this to see if I could make a wiki that includes install instructions and sample TEX files for (1) a beginner example and (2) a SUG paper. The SAS Community link above will be key in item (2).

## Conclusion

A repository was created ([sas-statrep](https://github.com/srosanba/sas-statrep)) containing "Streamlined instructions for getting started with the StatRep package."