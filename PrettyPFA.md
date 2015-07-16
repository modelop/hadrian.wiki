PFA is designed to be easy to manipulate algorithmically, since it is essentially an abstract syntax tree     rendered in JSON.  Programs can swap subtrees of a PFA expression by operating on maps and arrays in memory, rather than the text of a source code file.

But this same feature makes raw PFA difficult to read and construct by hand.  Therefore, Titus provides an         alternate syntax called "PrettyPFA" to make this easier.  PrettyPFA is a C-like syntax that compiles into PFA.
Normally, one would write a PrettyPFA file by hand, generate its equivalent PFA, and then operate on the PFA  to add or tune parameters derived from a machine learning algorithm. 

  * **Examples**
    * **[Simple example](PrettyPFA-Simple-Example)**: the quadratic formula.
    * **[Realistic example](PrettyPFA-Realistic-Example)**: manipulating an exoplanets dataset.
  * **Reference**
    * **[Titus functions](PrettyPFA-Titus-Functions)** that produce PFA from PrettyPFA.
    * **[PrettyPFA complete reference](PrettyPFA-Reference)** that shows how to produce any PFA structure from a PrettyPFA document.
