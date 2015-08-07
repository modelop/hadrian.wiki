# Tutorial 1: small model in Titus

## Before you begin...

[Download and install Titus](Installation#case-4-you-want-to-install-titus-in-python).  This article was tested with Titus 0.7.1; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import `titus.prettypfa` and `PFAEngine`:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import titus.prettypfa as prettypfa
    >>> from titus.genpy import PFAEngine

## Small model

To get started, let's assume you have some extremely simple model to convert to PFA. Usually, models are built algorithmically, but building one manually will help us focus on the core functionality. Model building algorithms are diverse and specialized.

Suppose, for instance, that you want to convert this decision tree to PFA:

<center>
<img src="https://github.com/opendatagroup/hadrian/wiki/images/IrisDataDecisionTreeDepth3.png" vspace="20">
</center>

and score it with [iris.csv](data/iris.csv). There are several ways we can do this:

   1. express the decision tree splits as PFA if-statements;
   2. express the decision tree splits as model data and write PFA code to walk over that model data;
   3. express the decision tree splits as a PFA tree, such that the tree-walking library functions recognize them and know how to walk over them.

Usually, we would only consider the third option, but the progression illustrates some basic facts about PFA.

## Model as PFA if-statements

This method is like hard-coding a model in a traditional programming language: we'll be writing code like the following.

```C
if (petal_length_cm < 2.5)
    return "setosa";
else if (petal_length_cm < 4.8)
    return "versicolor";
else if (petal_width_cm < 1.7)
    return "versicolor";
else
    return "virginica";
```

Unlike the C syntax above, PFA is entirely expressed in JSON. Here's how to do that with Titus on a Python prompt.

```python
>>> pfaDocument = {
...     "input": {"type": "record",
...               "name": "Iris",
...               "fields": [
...                   {"name": "sepal_length_cm", "type": "double"},
...                   {"name": "sepal_width_cm", "type": "double"},
...                   {"name": "petal_length_cm", "type": "double"},
...                   {"name": "petal_width_cm", "type": "double"},
...                   {"name": "class", "type": "string"}
...               ]},
...     "output": "string",
...     "action": [
...         {"if": {"<": ["input.petal_length_cm", 2.5]},
...          "then": {"string": "Iris-setosa"},
...          "else":
...              {"if": {"<": ["input.petal_length_cm", 4.8]},
...               "then": {"string": "Iris-versicolor"},
...               "else":
...                   {"if": {"<": ["input.petal_width_cm", 1.7]},
...                   "then": {"string": "Iris-versicolor"},
...                   "else": {"string": "Iris-virginica"}}
...              }
...         }
...     ]}
>>> engine, = PFAEngine.fromJson(pfaDocument)
```

Be careful to include a comma (`,`) after the word `engine`. This is to unpack the list of scoring engines that `PFAEngine.fromJson` returns: you may ask for a collection of scoring engines with `multiplicity=N` and the function always returns a list for consistency. The comma is a convenient way of [unpacking a singleton list in Python](http://stackoverflow.com/a/303697/1623645).

If this function returns without error, then the PFA is valid and the engine was built. You can execute the engine like this:

```python
>>> engine.action({"sepal_length_cm": 5.1, "sepal_width_cm": 3.5,
...                "petal_length_cm": 1.4, "petal_width_cm": 0.2,
...                "class": "Iris-setosa"})
'Iris-setosa'
```

and like this:

```python
>>> import csv
>>> 
>>> dataset = csv.reader(open("iris.csv"))
>>> fields = dataset.next()
>>> 
>>> numCorrect = 0.0
>>> numTotal = 0.0
>>> for datum in dataset:
...     asRecord = dict(zip(fields, datum))
...     if engine.action(asRecord) == asRecord["class"]:
...         numCorrect += 1.0
...     numTotal += 1.0
... 
>>> print "accuracy", numCorrect/numTotal
accuracy 0.953333333333
```

Although the JSON-based syntax is more cumbersome to write manually, it is more convenient to generate automatically. Here is an example that builds random trees of depth 5.

```python
>>> import random
>>> 
>>> def makeTree(depth):
...     if depth == 0:
...         return {"string": random.choice(["Iris-setosa", "Iris-versicolor", "Iris-virginica"])}
...     else:
...         field = random.choice(["sepal_length_cm", "sepal_width_cm", "petal_length_cm", "petal_width_cm"])
...         split = abs(random.gauss(3.46, 1.97))
...         return {"if": {"<": ["input." + field, split]},
...                 "then": makeTree(depth - 1),
...                 "else": makeTree(depth - 1)}
... 
>>> pfaDocument["action"] = makeTree(5)
>>> engine, = PFAEngine.fromJson(pfaDocument)
```

The PFA code is easy to generate because JSON is more simply structured than most programming languages (excluding Lisp). And actually, what I've been calling "JSON" is data built from Python dictionaries, lists, strings, numbers, and `True`, `False`, `None`. It is what Python's `json.load` would deserialize from JSON and `json.dump` would write to JSON.

But when we do write PFA by hand, the JSON syntax gets in the way. Fortunately, we have alternatives. Titus has a parser for [PrettyPFA](PrettyPFA-Reference), a syntax that makes PFA easier for humans to write. PrettyPFA is not the only such syntax: Titus has a Python-to-PFA converter (try `from titus.producer.expression import pfa as pythonToPFA`), but the Python syntax wasn't a good fit to PFA and we find PrettyPFA to be easier to use. Aurelius is another converter: it translates R syntax into PFA.

HERE

