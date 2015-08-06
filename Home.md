## Hadrian Wiki

This wiki provides documentation for the Hadrian ecosystem of tools.

### Installation and first steps

   * [How to install](Installation): start here

### Hadrian (Java/Scala/JVM)

<img src="https://github.com/opendatagroup/hadrian/wiki/hadrian.jpg" align="right">

**Hadrian** is a complete implementation of PFA in **Scala**, which can be accessed through any JVM language, principally **Java**. It focuses on model deployment, so it is flexible (can run in restricted environments) and fast.

   * [Complete API reference](http://opendatagroup.github.io/hadrian/hadrian-0.7.1/index.html#com.opendatagroup.hadrian.jvmcompiler.PFAEngine) (Scaladoc)
   * Using Hadrian directly
     * Loading, validating, and executing PFA on the Scala command prompt
     * Embedding Hadrian in your Java or Scala program
     * PFAEngine features
     * Static analysis of a PFA engine, including call graphs and mutability checks
     * Runtime analysis of a PFA engine, including memory use
     * Feeding data to Hadrian and interpreting the data that comes out
   * Ready-to-use Hadrian wrappers:
     * hadrian-standalone: command-line program that reads data from standard input and writes it to standard output: use this for testing or a simple shell-based workflow
     * hadrian-mr: Hadoop executable that runs two PFA files as mapper and reducer. Has built-in secondary sort: use this for running fast Hadoop jobs with no compilation
       * Usage as a model producer: snapshot and Aurelius
     * hadrian-gae: Java servlet that runs PFA as a service in Google App Engine or any servlet container, such as Tomcat, JBoss, or WildFly: this is the backend for [scoringengine.org](http://scoringengine.org/)
     * hadrian-actors: actor-based network of interacting PFA scoring engines: use this for building data pipelines in a JVM
       * Workflow configuration language

<br clear="right">

### Titus (Python)

<img src="https://github.com/opendatagroup/hadrian/wiki/titus.jpg" align="right">

**Titus** is a complete, independent implementation of PFA in pure **Python**. It focuses on model development, so it includes model producers and PFA manipulation tools in addition to runtime execution.

   * [Complete API reference](http://opendatagroup.github.io/hadrian/titus-0.7.1/) (Sphinx)
   * Loading, validating, and executing PFA in Titus
   * PFA development tools
     * PrettyPFA is a more human-readable syntax that converts into PFA: use this to write PFA "code"
       * PrettyPFA examples
         * [Simple example](PrettyPFA-Simple-Example): the quadratic formula
         * [Realistic example](PrettyPFA-Realistic-Example): manipulating an exoplanets dataset
       * PrettyPFA reference
         * [Titus functions](PrettyPFA-Titus-Functions) that produce PFA from PrettyPFA
         * [PrettyPFA complete reference](PrettyPFA-Reference) that shows how to produce any PFA structure from a PrettyPFA document
     * PFA navigation
     * JSON regular expressions: find and change parts of a PFA document with a declarative DSL
     * Convert PMML into PFA
   * Model producers in Titus
     * [CUSUM tutorial](Producing-CUSUM-models-in-Titus): an example of building a model primarily with PrettyPFA
     * [K-means reference](Producing-k-means-models-in-Titus): building cluster models with Titus
     * CART reference: building decision trees with Titus
     * Transformations producer: coordinates operations on Numpy arrays in the producer stage with PFA code in the runtime scoring engine, for developing pre- and post-processors
   * Ready-to-use Titus scripts:
     * pfainspector: command-line tool (with history and tab-complete) for inspecting PFA documents (or other JSON): use this to diagnose faulty PFA
     * pfachain: turns a linear sequence of PFA files into a combined PFA file, with schema-checking and renaming to avoid namespace collisions
     * pfaexternalize: moves large data blocks from a PFA file into external JSON for faster loading (uses [ijson](https://pypi.python.org/pypi/ijson))
     * pfarandom: given an input and output schema, creates a PFA file to fit these schama (the PFA file ignores input and generates random outputs)

<br clear="right">

### Aurelius (R)

<img src="https://github.com/opendatagroup/hadrian/wiki/aurelius.jpg" align="right">

<br clear="right">

### Antinous (Model development in JVM/Jython)

<img src="https://github.com/opendatagroup/hadrian/wiki/antinous.jpg" align="right">















<!--

, Titus, Aurelius, and Antinous: [Open Data Group](http://opendatagroup.com/)'s growing set of tools for building and running scoring engines with PFA.  See [scoringengine.org](http://scoringengine.org) for vendor-independent documentation on the PFA standard.

### Hadrian

<img src="https://github.com/opendatagroup/hadrian/wiki/hadrian.jpg" align="right">

Hadrian is a complete implementation of the PFA standard, intended for statically analyzing and running PFA scoring engines on the **Java Virtual Machine** (JVM).  It is written in Scala, though it may be used in any JVM language.

   * [Installation instructions](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Installation)
   * [Tutorials](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Tutorials)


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
