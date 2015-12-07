## Before you begin...

Download and install [Titus](Installation#case-4-you-want-to-install-titus-in-python) and [Numpy](http://www.numpy.org/).  This article was tested with Titus 0.8.2 and Numpy 1.8.2; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import `csv` and `titus.producer.cart`:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import csv
    >>> import titus.producer.cart as cart

Download the [MPG dataset](https://github.com/opendatagroup/hadrian/wiki/data/auto-mpg.tsv). This is a tab-separated values file in which the first line contains field names.

Learn about [categorical and regression trees (CART)](https://en.wikipedia.org/wiki/Decision_tree_learning) if you're not already familiar with it.
