# Tutorials and Examples
Titus is the primary tool for developing and testing PFA.  This page is a good place to start for new developers of PFA. 

## [PrettyPFA](PrettyPFA)
PFA is designed to be easy to manipulate algorithmically, since it is essentially an abstract syntax tree     rendered in JSON.  Programs can replace subtrees of a PFA expression by operating on maps and arrays in       memory, rather than the text of a source code file, in which parentheses or indentation would need to be      balanced.

But this same feature makes it difficult to read and construct by hand.  Therefore, Titus provides an         alternate syntax called "PrettyPFA" to make this easier.  PrettyPFA is a C-like syntax that compiles into PFA.
Normally, one would write a PrettyPFA file by hand, generate its equivalent PFA, and then operate on the PFA  to add or tune parameters derived from a machine learning algorithm.

***

## [CUSUM](Producing-CUSUM-models-in-Titus)
This document presents two examples of constructing cumulative sum models ([see CUSUM](http://en.wikipedia.org/wiki/CUSUM)) in PFA for scoring streaming data.

## [K-Means](Producing-k-means-models-in-Titus)
A few *model producers* are contained in Titus.  This document demonstrates how one can train the Titus [K-Means clustering](https://en.wikipedia.org/wiki/K-means_clustering) model producer on a sample of artificial data.  Then it covers how to generate PFA to associate new data with clusters. 

## [Naive Bayes](Producing-Naive-Bayes-models-in-Titus)


