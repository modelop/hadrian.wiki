# Moving windows

## Before you begin...

[Download and install Titus](Installation#case-4-you-want-to-install-titus-in-python).  This article was tested with Titus 0.7.1; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import the following:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import random
    >>> 
    >>> import titus.prettypfa
    >>> from titus.genpy import PFAEngine

## Four kinds of moving windows

Moving windows are methods of pre-processing that aggregate over data collected at similar times. A window is a contiguous time interval that usually includes the most recent data record. The window length can be defined in terms of a fixed number of data records or a fixed time, where time is defined by one of the data fields. The window can move forward in steps of one data record or one full window (or anything in between, but the extremes are the most common cases).

That makes four interesting cases: sliding event-based windows, sliding time-based windows, jumping event-based windows, and jumping time-based windows. We take "sliding" to mean steps of one data record and "jumping" to mean steps of one whole window, and "event" to mean the window size is defined by a number of records, and "time" to mean that it is defined by a numerical field in the data. (We also assume that input data are sorted by this time field.)

Sliding windows are good for smooth transitions that yield a new result for each datum. Jumping windows are good for partitioning data into non-overlapping sets (so that uncertainties may be uncorrelated).

If the data arrive in regular intervals, there is no distinction between event-based windows and time-based windows, so use the simpler case (event-based windows). If the data arrive irregularly, then time-based windows may be necessary.

## Sliding event-based windows

Below is a naive but straightfoward implementation of a moving average.

```python
pfaDocument = titus.prettypfa.jsonNode('''
input: double
output: double
cells:
  window(array(double)) = []
action:
  a.mean(window to fcn(old: array(double) -> array(double)) {
    a.cycle(old, input, <<WINDOW_SIZE>>)
  })
''', WINDOW_SIZE=20)
engine, = PFAEngine.fromJson(pfaDocument)
```

The [`a.cycle` function](http://scoringengine.org/docs/library/#fcn:a.cycle) adds to the end of an array and removes elements from the beginning to ensure that it doesn't exceed a given size (here, 20). We use it to update a cell named `window` and then compute the [`a.mean` function](http://scoringengine.org/docs/library/#fcn:a.mean) of the result.

We can test it as a smoother of bumpy data. The smoothed version is a little behind the actual, but doesn't jump as much.

```python
for actual in xrange(100):
    bumpy = actual + random.gauss(0, 5)
    smooth = engine.action(bumpy)
    print "{0:6.3f} {1:6.3f}".format(bumpy - actual, smooth - actual)
```

For a moving average, this is overkill: we unnecessarily walk over the whole window each time to compute the mean, when we only needed to add incoming values and subtract outgoing ones. The [`stat.sample.updateWindow` function](http://scoringengine.org/docs/library/#fcn:stat.sample.updateWindow) handles this special case more efficiently.

```python
pfaDocument = titus.prettypfa.jsonNode('''
types:
  WindowItem = record(x: double,
                      w: double,
                      count: double,
                      mean: double,
                      WindowState)
input: double
output: double
cells:
  window(array(WindowItem)) = []
action:
  a.last(window to fcn(old: array(WindowItem) -> array(WindowItem)) {
    stat.sample.updateWindow(input, 1.0, old, <<WINDOW_SIZE>>)
  })["mean"]
''', WINDOW_SIZE=20)
engine, = PFAEngine.fromJson(pfaDocument)
```

If you wish, you can also add `variance: double` to this record and track the moving variance as well.

Although less efficient for moving averages, the `a.cycle` method handles unusual cases that require more general treatment, such as the most common recent string.

```python
pfaDocument = titus.prettypfa.jsonNode('''
input: string
output: string
cells:
  window(array(string)) = []
action:
  a.mode(window to fcn(old: array(string) -> array(string)) {
    a.cycle(old, input, <<WINDOW_SIZE>>)
  })
''', WINDOW_SIZE=6)
engine, = PFAEngine.fromJson(pfaDocument)

for x in "hello", "hello", "one", "two", "three", "three", "three", "hello":
    print engine.action(x)
```

## Jumping event-based windows

## Sliding time-based windows

## Jumping time-based windows
