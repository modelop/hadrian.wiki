# Basic clustering models

## Before you begin...

[Download and install Titus](Installation#case-4-you-want-to-install-titus-in-python).  This article was tested with Titus 0.7.1; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import the following:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import random
    >>> import math
    >>> 
    >>> import titus.prettypfa
    >>> from titus.genpy import PFAEngine

## The basic form

To use the functions in `model.cluster.*`, declare your clusters as records with a "center" field. (The centers don't have to be arrays of numbers: they can be arrays of any type `X` as long as you have a metric function that can find distances on `X`.)

```python
pfaDocument = titus.prettypfa.jsonNode('''
types:
  Cluster = record(Cluster,
                   center: array(double),
                   population: int)
input: array(double)
output: Cluster
cells:
  clusters(array(Cluster)) = []
action:
  model.cluster.closest(input, clusters, metric.simpleEuclidean)
''')
```

This scoring engine returns the whole cluster object for each match. You could consider adding an "id" (`string`) field and return the id of the closest cluster.

## Producing a model

Since `titus.producer.kmeans` already has an implementation of k-means clustering, let's build [hierarchical clusters])(https://en.wikipedia.org/wiki/Hierarchical_clustering) (complete linkage).

```python
def randomPoint():
    return [random.gauss(0, 1), random.gauss(0, 1), random.gauss(0, 1)]

def pointDistance(xpoint, ypoint):
    return math.sqrt(sum((xi - yi)**2 for xi, yi in zip(xpoint, ypoint)))

def setDistance(xset, yset):
    maxDistance = None
    for xpoint in xset:
        for ypoint in yset:
            d = pointDistance(xpoint, ypoint)
            if maxDistance is None or d > maxDistance:
                maxDistance = d
    return maxDistance

dataset = [randomPoint() for x in xrange(100)]

clusters = [[x] for x in dataset]

DISTANCE_CUTOFF = 3.0
while len(clusters) > 1:
    distance, besti, bestj = None, None, None
    for i in xrange(len(clusters)):
        for j in xrange(i + 1, len(clusters)):
            d = setDistance(clusters[i], clusters[j])
            if distance is None or d < distance:
                distance = d
                besti = i
                bestj = j

    if distance > DISTANCE_CUTOFF:
        break

    clusters.append(clusters[besti] + clusters[bestj])
    del clusters[bestj]
    del clusters[besti]
```

## Insert the model into PFA

The clusters as I've defined them aren't in the right format for my `Cluster` type above, so I'll have to convert them before inserting them.

```python
def makeCluster(list):
    center = [0.0] * len(list[0])
    for vector in list:
        for i in xrange(len(center)):
            center[i] += vector[i] / len(list)
    return {"center": center, "population": len(list)}

pfaDocument["cells"]["clusters"]["init"] = map(makeCluster, clusters)
```

## Test it!

```python
engine, = PFAEngine.fromJson(pfaDocument)

for point in dataset:
    print "{0:70s} -> {1}".format(point, engine.action(point))
```
