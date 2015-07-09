## Welcome to the Hadrian Wiki

This page is intended to be a table of contents / overview of the PFA ecosystem.  Refer to [scoringengine.org](http://scoringengine.org/) for motivation, introduction, and documentation of PFA standards.

***

**[Hadrian](https://github.com/opendatagroup/hadrian/wiki/Hadrian)**: Complete implementation of PFA for the **JVM (Java, Scala, ...)**.

  *Description and Scope*: Loads, validates, byte-compiles, and executes PFA scoring engines within a JVM.  Contains tools for analyzing PFA statically and at runtime.

  * [Installation instructions](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Installation)
  * [Tutorials and use cases](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Tutorials)

***

**[Titus](https://github.com/opendatagroup/hadrian/wiki/Titus)**: Complete implementation of PFA for **Python**.

  *Description and Scope*: Titus is used to load, validate, interpret and execute PFA scoring engines in pure Python.  Titus also encompasses a set of tools for the development and testing of PFA which:

  1. translate PrettyPFA, Python, and some PMML to PFA
  2. produce some canonical models such as k-means and CART
  3. interactively analyze PFA documents with the PFA Inspector script
  4. development tools, such as pfachain and pfaexternalize

  * [Installation instructions](https://github.com/opendatagroup/hadrian/wiki/Titus-Installation)
  * [Tutorials and use cases](https://github.com/opendatagroup/hadrian/wiki/Titus-Tutorials)

***

**[Aurelius](https://github.com/opendatagroup/hadrian/wiki/Aurelius)**: Tools for building PFA in an **R** envioronment.

  *Description and Scope*:  Aurelius is used to facilitate the translation of scoring procedures used by R models into PFA documents.  Out of the box it has the ability to translate the scoring procedure of R models from the packages `glm`, `glmnet`, `randomForest`, and `gbm`.  For other R models, it contains tools to convert a subset of the R language to PFA.  Aurelius integrates with Titus to test, validate and execute PFA.

  * [Installation instructions](https://github.com/opendatagroup/hadrian/wiki/Aurelius-Installation)
  * [Tutorials and use cases](https://github.com/opendatagroup/hadrian/wiki/Aurelius-Tutorials)

***

**[Antinous](https://github.com/opendatagroup/hadrian/wiki/Antinous)**: model producer in **Jython**

  *Description and Scope*:

  * encapsulates arbitrary Jython code in a PFA container
  * produces models using k-means

  * [Installation instructions](https://github.com/opendatagroup/hadrian/wiki/Antinous-Installation)
  * [Tutorials and use cases](https://github.com/opendatagroup/hadrian/wiki/Antinous-Tutorials)

***

**[Envelopes for Embedding PFA](https://github.com/opendatagroup/hadrian/wiki/Embedding-PFA)**

  * **[hadrian-standalone](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Standalone)**: runs multithreaded PFA on a command line
    * quick, simple testing in full Hadrian (as opposed to quicker testing in Titus)
    * may be used as a component of a shell-based workflow

  * **[hadrian-mr](https://github.com/opendatagroup/hadrian/wiki/Hadrian-MR)**: runs PFA in Hadoop
    * schema-matching and sanity checks before job execution
    * built-in secondary sort semantics
    * batch scoring with or without snapshot-as-output
    * may be used with Antinous to produce models in Hadoop

  * **[hadrian-gae](https://github.com/opendatagroup/hadrian/wiki/Hadrian-GAE)**: runs Hadrian on Google App Engine
    * PFA-as-a-service
    * backend for tutorial examples on [scoringengine.org](http://scoringengine.org/)

  * **[hadrian-actors](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Actors)**: complex directed acyclic workflows for PFA
    * actor-based framework capable of complex, multi-engine workflow topologies
    * extensible configuration language

