# Concurrency

## Before you begin...

[Download and install Titus](Installation#case-4-you-want-to-install-titus-in-python).  This article was tested with Titus 0.7.1; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import the following:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import threading
    >>> import time
    >>> 
    >>> import titus.prettypfa
    >>> from titus.genpy import PFAEngine

## Running multiple scoring engines simultaneously

As a first illustration, let's make the simplest scoring engine possible (smallest number of bytes in a valid PFA file),

```python
pfaDocument = titus.prettypfa.jsonNode('''
input: int
output: int
action: input
''')
```

and make ten of them.

```python
engines = PFAEngine.fromJson(pfaDocument, multiplicity=10)
```

To run them at the same time, we need to put them into threads. (Don't worry about Python's global interpreter lock: even though this aspect of the Python implementation prevents us from maximizing all processors on a machine, we can still demonstrate concurrency issues.)

```python
output = []
class EngineThread(threading.Thread):
    def __init__(self, engine):
        super(EngineThread, self).__init__()
        self.engine = engine
    def run(self):
        instance = self.engine.instance  # each has a unique number
        for i in xrange(100):
            output.append(self.engine.action(instance))
            time.sleep(0.01)  # 10 ms

threads = map(EngineThread, engines)
```

Run them all and look at the output. The exact order of numbers depends on a race condition (which thread ran at which time), but they should be pretty well mixed.

```python
for t in threads: t.start()

print output
```

These scoring engines ran at the same time, but they didn't conflict because they don't share data. Even if they share the same read-only data, they can't conflict, so our next example should involve mutable state.

## Multiple mutable scoring engines with shared data

Let's have them share a counter and try to update it.

```python
pfaDocument = titus.prettypfa.jsonNode('''
input: null
output: null
cells:
  counter(int, shared: true) = 0
action:
  var currentValue = counter;
  counter = currentValue + 1;
  null
''')

engines = PFAEngine.fromJson(pfaDocument, multiplicity=10)

class EngineThread(threading.Thread):
    def __init__(self, engine):
        super(EngineThread, self).__init__()
        self.engine = engine
    def run(self):
        for i in xrange(100):
            self.engine.action(None)

threads = map(EngineThread, engines)

for t in threads: t.start()

print engines[0].cells["counter"].value
```

You might think the counter should be 1000 because 10 engines each updated it 100 times. (I get a value of about 100-200 with my computer's thread-switching.) The problem is that the "get counter value" and "update counter value" operations can be interleaved, such that a scoring engine's value can be out of date before it add one to it.

**Any updates to shared, mutable state should be performed in a transaction.**




