## Before you begin...

[Download and install Titus](Installation#case-4-you-want-to-install-titus-in-python).  This article was tested with Titus 0.8.1; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import `PFAEngine`:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> from titus.genpy import PFAEngine

## Simplest possible scoring engines

Let's start with an engine that merely adds 10 to each input. That's something we can write inline.

```python
>>> engine, = PFAEngine.fromJson('''
... {"input": "double",
...  "output": "double",
...  "action": {"+": ["input", 10]}}
... ''')
```

For convenience, we could have written it in YAML (all of Titus's unit tests are written this way).

```python
>>> engine, = PFAEngine.fromYaml('''
... input: double
... output: double
... action: {"+": [input, 100]}
... ''')
```

Notice the comma (`,`) after `engine`. The `PFAEngine.fromJson` and `PFAEngine.fromYaml` functions produce a collection of `PFAEngine` objects from one PFA file (pass `multiplicity = 4` and drop the comma to see that). The comma makes the left-hand side a one-element tuple, effectively unpacking the singleton list. These scoring engines can run in parallel and share memory. For now, though, we're only interested in one scoring engine.




