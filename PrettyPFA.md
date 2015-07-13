# Introduction to PrettyPFA

PFA is designed to be easy to manipulate algorithmically, since it is essentially an abstract syntax tree     rendered in JSON.  Programs can replace subtrees of a PFA expression by operating on maps and arrays in       memory, rather than the text of a source code file, in which parentheses or indentation would need to be      balanced.

But this same feature makes it difficult to read and construct by hand.  Therefore, Titus provides an         alternate syntax called "PrettyPFA" to make this easier.  PrettyPFA is a C-like syntax that compiles into PFA.
Normally, one would write a PrettyPFA file by hand, generate its equivalent PFA, and then operate on the PFA  to add or tune parameters derived from a machine learning algorithm. 


## Before you begin...

Download and install [Titus-Installation](../download_and_install).  This article was tested with Titus 0.5.14; newer      versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import `titus.prettypfa`:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import titus.prettypfa as prettypfa

## [Simple Example](PrettyPFA-Simple-Example)
This article is an introduction to PrettyPFA showing a couple of examples.

## [PrettyPFA Reference](PrettyPFA-Reference)
This is a complete reference to the PrettyPFA language and its correspondence to PFA.





