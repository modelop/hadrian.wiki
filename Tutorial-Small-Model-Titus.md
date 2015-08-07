# Tutorial 1: small model in Titus

## Before you begin...

[Download and install Titus](Installation#case-4-you-want-to-install-titus-in-python).  This article was tested with Titus 0.7.1; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import `titus.prettypfa` and `PFAEngine`:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import titus.prettypfa as prettypfa
    >>> from titus.genpy import PFAEngine

## Small model

To get started, let's assume you have some extremely simple model to convert to PFA, something so simple that you could put it together by hand. Usually, we would build models algorithmically, but building one manually will help us focus on the core functionality and concepts. Model building algorithms are diverse and specialized.

Suppose, for instance, that you want to convert this decision tree to PFA:

<center>
<img src="https://github.com/opendatagroup/hadrian/wiki/IrisDataDecisionTreeDepth3.png" vspace="20">
</center>

and score it with 