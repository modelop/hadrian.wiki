When you first look at an auto-generated PFA file, it often looks like this:

```
{"input": {"type": "record", "fields": [{"name": "x1", "type": "string"}, {"name": "x2",
"type": ["null", "double"]}], "name": "Input"}, "output": "Output", "action": [{"let":
{"derived": {"type": {"type": "record", "fields": [{"name": "x1", "type": "string"},
{"name": "x2", "type": "double"}], "name": "Derived"}, "new": {"x1": {"s.lower": [{"attr":
"input", "path": [{"string": "x1"}]}]}, "x2": {"u.imputeX2": [{"attr": "input", "path":
[{"string": "x2"}]}]}}}}}, {"let": {"scores": {"a.map": [{"cell": "forest"}, {"params":
[{"tree": "TreeNode"}], "ret": "string", "do": [{"model.tree.simpleWalk": ["derived",
"tree", {"params": [{"d": "Derived"}, {"node": "TreeNode"}], "ret": "boolean", "do":
[{"model.tree.simpleTest": ["d", "node"]}]}]}]}]}}}, {"let": {"winner": {"a.mode":
["scores"]}}}, {"let": {"breakdown": {"type": {"type": "map", "values": "double"}, "new":
{"bad": {"/": [{"a.count": ["scores", {"string": "bad"}]}, {"a.len": ["scores"]}]},
"good": {"/": [{"a.count": ["scores", {"string": "good"}]}, {"a.len": ["scores"]}]}}}}},
{"type": {"type": "record", "fields": [{"name": "winner", "type": "string"}, {"name":
"breakdown", "type": {"type": "map", "values": "double"}}], "name": "Output"}, "new":
{"winner": "winner", "breakdown": "breakdown"}}], "fcns": {"imputeX2": {"params":
[{"possiblyNull": ["null", "double"]}], "ret": "double", "do": [{"ifnotnull": {"x":
"possiblyNull"}, "then": {"do": [{"cell": "runningAverage", "to": {"params": [{"old":
"RunningAverage"}], "ret": "RunningAverage", "do": [{"stat.sample.updateEWMA": ["x", 0.1,
...
```

Technically, it's human-readable, but it isn't organized well enough to be practical. Fortunately, Titus provides some tools for navigating PFA and making sense of it.

## Before you begin...

[Download and install Titus](Installation#case-4-you-want-to-install-titus-in-python).  This article was tested with Titus 0.8.1; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import `json` and `look`:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import json
    >>> from titus.producer.tools import look

and download [myModel.pfa](https://github.com/opendatagroup/hadrian/wiki/model/myModel.pfa). Also, verify that you can run the `pfainspector` script (it gets installed in your executable path when you install Titus).

## Direct inspection in Python

PFA documents are pure JSON, so you can load them with Python's `json` module.

```python
pfaDocument = json.load(open("myModel.pfa"))
```

This loads the JSON text into Python objects with the following substitutions:

| JSON type | Example | Python object | Example |
|:----------|:--------|:--------------|:--------|
| null | `null` | None | `None` |
| boolean | `true`, `false` | bool | `True`, `False` |
| number | `3`, `3.14` | int, long, float | `3`, `3.14` |
| string | `"hello"` | str | `'hello'` |
| array | `[1, 2, 3]` | list | `[1, 2, 3]` |
| object | `{"one": 1, "two": 2}` | dict | `{'one': 1, 'two': 2}` |









