## Motivation

PFA is sufficiently expressive to implement a wide variety of scoring engines, but model producers tend to be more complex. Ordinarily, one would produce a model with some non-PFA tool, such as R, Scikit-Learn, or MLlib, and then convert the resulting model into a PFA scoring engine afterward. This production process is overseen by a data analyst and should be in a dynamic language for flexibility. The final scoring engine is scaled out, sometimes to such a degree that it cannot be fully overseen by a human operator, and should be in a static language like PFA. The model-producing and model-execution environments are different because they have different needs.

However, sometimes you want to mix the two environments, at least partially. Data preprocessing applied to model training must be exactly the same as data preprocessing applied to the online scoring engine, and a good way to ensure exact reproducibility is to use exactly the same code. [Titus has tools](Preprocessing-in-Titus) for applying the same preprocessing expressions to Numpy arrays and PFA, but sometimes you even want to use the same workflow, such as Hadoop ([Hadrian-MR](Hadrian-MR)) or servlets ([Hadrian-GAE](Hadrian-GAE)). You want to run your model producer in the same way you'd run your PFA models, but you don't want to implement your training algorithm in PFA.

Antinous provides this functionality. It is a [Jython](http://www.jython.org/) library (Python for the JVM) that runs Python scripts anywhere that a PFA engine could run. Python is a dynamic language without the strictness or guarantees of PFA, which is good for model development. The only restriction that Antinous requires is that these Python scripts have a well-defined input and output schema and begin-action-end cycle, like PFA.

## Overview

Antinous is a library, not an application, the way that Hadrian is a library rather than an application. It provides functions to access Jython-masquerading-as-PFA, but it doesn't impose a particular workflow. Hadrian applications, such as Hadrian-Standalone, can include Antinous as a dependency rather than Hadrian as a dependency to get this additional ability. Hadrian-Standalone is an example of a Hadrian application with this feature, so we'll use it in the following examples.

## Before you begin...

Download the [pre-built Hadrian-Standalone JAR](Installation#case-2-you-want-to-use-pre-built-jar-files-for-one-of-the-hadrian-containers) with all dependencies, including Antinous. This article was tested with Hadrian 0.8.3; newer versions should work with no modification.

## Simple example

Consider a minimal PFA scoring engine, one that adds 100 to every input. (Or, not so minimal, since it does it by calling `emit`, rather than just mapping the `input + 100` expression.)

```json
{"input": "double",
 "output": "double",
 "method": "emit",
 "action": {"emit": {"+": ["input", 100]}}}
```

The equivalent Antinous Jython script is

```python
from antinous import *

input = double
output = double

def action(input):
    emit(input + 100)
```

We can run them both on numbers from 1 to 10 by calling Hadrian-Standalone like this:

    seq 1 10 | java -jar target/hadrian-standalone-TRUNK-jar-with-dependencies.jar -i json -o json test.pfa
    seq 1 10 | java -jar target/hadrian-standalone-TRUNK-jar-with-dependencies.jar -i json -o json test.py







