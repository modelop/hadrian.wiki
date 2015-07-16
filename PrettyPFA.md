PFA is designed to be easy to manipulate algorithmically, since it is essentially an abstract syntax tree     rendered in JSON.  Programs can swap subtrees of a PFA expression by operating on maps and arrays in memory, rather than the text of a source code file.

But this same feature makes raw PFA difficult to read and construct by hand.  Therefore, Titus provides an         alternate syntax called "PrettyPFA" to make this easier.  PrettyPFA is a C-like syntax that compiles into PFA.
Normally, one would write a PrettyPFA file by hand, generate its equivalent PFA, and then operate on the PFA  to add or tune parameters derived from a machine learning algorithm. 

## [Simple Example](PrettyPFA-Simple-Example)

This article is an introduction to PrettyPFA showing a couple of examples.

## [PrettyPFA Reference](PrettyPFA-Reference)

This is a complete reference to the PrettyPFA language and its correspondence to PFA.
