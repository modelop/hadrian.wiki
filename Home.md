## Hadrian Wiki

This wiki provides documentation for the Hadrian ecosystem of tools.

### Installation

[How to install](Installation): start here.

### Hadrian

<img src="https://github.com/opendatagroup/hadrian/wiki/hadrian.jpg" align="right">

<br clear="right">

### Titus

<img src="https://github.com/opendatagroup/hadrian/wiki/titus.jpg" align="right">

**Titus** is a complete, independent implementation of PFA in pure **Python**. It focuses on model development, so it includes model producers and PFA manipulation tools in addition to runtime execution.

   * Loading, validating, and executing PFA in Titus
   * PFA development tools
     * PrettyPFA is a more human-readable syntax that converts into PFA. Use this to write PFA "code."
       * PrettyPFA examples
         * [Simple example](PrettyPFA-Simple-Example): the quadratic formula.
         * [Realistic example](PrettyPFA-Realistic-Example): manipulating an exoplanets dataset.
       * PrettyPFA reference
         * [Titus functions](PrettyPFA-Titus-Functions) that produce PFA from PrettyPFA.
         * [PrettyPFA complete reference](PrettyPFA-Reference) that shows how to produce any PFA structure from a PrettyPFA document.
   * Model producers in Titus
     * [CUSUM tutorial](Producing-CUSUM-models-in-Titus): an example of building a model primarily with PrettyPFA.
     * [K-means reference](Producing-k-means-models-in-Titus): building cluster models with Titus.

<br clear="right">

### Aurelius

<img src="https://github.com/opendatagroup/hadrian/wiki/aurelius.jpg" align="right">

<br clear="right">

### Antinous

<img src="https://github.com/opendatagroup/hadrian/wiki/antinous.jpg" align="right">















<!--

, Titus, Aurelius, and Antinous: [Open Data Group](http://opendatagroup.com/)'s growing set of tools for building and running scoring engines with PFA.  See [scoringengine.org](http://scoringengine.org) for vendor-independent documentation on the PFA standard.

### Hadrian

<img src="https://github.com/opendatagroup/hadrian/wiki/hadrian.jpg" align="right">

Hadrian is a complete implementation of the PFA standard, intended for statically analyzing and running PFA scoring engines on the **Java Virtual Machine** (JVM).  It is written in Scala, though it may be used in any JVM language.

   * [Installation instructions](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Installation)
   * [Tutorials](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Tutorials)
   * [Complete API reference](http://opendatagroup.github.io/hadrian/hadrian-0.7.1/index.html#com.opendatagroup.hadrian.jvmcompiler.PFAEngine) (Scaladoc)

Hadrian is a library JAR that [can be embedded](Embedding-Hadrian) in any JVM-based workflow, including standalone Java programs, web servlets, actor frameworks, Hadoop map-reduce, Storm, Spark, and many other "big data" frameworks.  In addition to the Hadrian library, we include four sample embeddings:

  * [hadrian-standalone](Hadrian-Standalone): a command-line program that runs a PFA scoring engine (possibly multi-threaded) on data from standard input to standard output.  It may be used in a shell-based workflow or for quick tests.
  * [hadrian-mr](Hadrian-MR): a Hadoop map-reduce JAR that runs two PFA scoring engines as a mapper and a reducer.  PFA validity is checked before submitting the job, secondary sort semantics are built in, and it may be used with Antinous (see below) to produce models in Hadoop.
  * [hadrian-gae](Hadrian-GAE): a servlet container that runs PFA as a service in Google App Engine or any servlet container, such as Tomcat, JBoss, or WildFly.  This is used as a backend for the interactive examples on [scoringengine.org](http://scoringengine.org/).
  * [hadrian-actors](Hadrian-Actors): actor-based framework for running many PFA scoring engines in a complex workflow.  The directed, acyclic pipeline of connections between scoring engines is described by an extensible configuration language (in YAML).

<br clear="right">

### Titus

<img src="https://github.com/opendatagroup/hadrian/wiki/titus.jpg" align="right">

Titus is a complete implementation of PFA in **pure Python**, as well as a multipurpose toolkit for building, analyzing, and manipulating PFA.  All PFA execution, library functions, type-checking, and static analysis tools are independently implemented in Titus to provide a second implementation of the PFA specification.

  * [Installation instructions](Titus-Installation)
  * [Tutorials](Titus-Tutorials)
  * [Complete API reference](http://opendatagroup.github.io/hadrian/titus-0.7.1/) (Sphinx)

While the goal of Hadrian is to provide a flexible platform for rapid execution of PFA scoring engines, the goal of Titus is to provide an interactive toolkit for development.  This includes

  * Translation from [PrettyPFA](PrettyPFA), Python, and some PMML to PFA.
  * Canonical data mining models such as [k-means](https://github.com/opendatagroup/hadrian/wiki/Producing-k-means-models-in-Titus) and CART.
  * Command-line PFA-Inspector
  * Ready-made scripts, such as pfachain and pfaexternalize

<br clear="right">

### Aurelius

<img src="https://github.com/opendatagroup/hadrian/wiki/aurelius.jpg" align="right">

Aurelius is an library for producing PFA scoring engines from the **R programming language**.  It converts common R models to a form that can be included in a PFA document, and it converts R code into PFA code.  Aurelius can also integrate with Titus to check the validity of PFA output and execute PFA on small datasets for testing.

  * [Installation instructions](Aurelius-Installation)
  * [Tutorials](Aurelius-Tutorials)

<br clear="right">

### Antinous

<img src="https://github.com/opendatagroup/hadrian/wiki/antinous.jpg" align="right">

Antinous is not a PFA implementation, but a library that works in conjunction with Hadrian to produce models using **Jython**.  Specifically, it allows Python code to be executed anywhere that a PFA engine can run, such as Hadoop, and provides a suite of JVM-based model producers.

  * [Installation instructions](Antinous-Installation)
  * [Tutorials](Antinous-Tutorials)

-->
