# Motivation

[PMML is similar to PFA](http://dmg.org/pfa/docs/motivation/#flexibility-and-safety) in that both file formats are meant to encapsulate statistical models for transport between systems. But whereas PMML encodes one of several predefined models, PFA provides tools to encode new models by composing primitives. Therefore, any PMML model can be converted into PFA, but some PFA models can't be converted into PMML.

Converting a specific PMML model into PFA is easy: look up the corresponding functions, read the PMML's XML, and write the PFA's JSON. However, a script that converts _any_ PMML into the corresponding PFA is hard to write (about as hard as implementing PMML, for the same reasons).

Titus has a stub implementation of a general PMML to PFA converter that supports preprocessing transformations and decision trees. It could be expanded to include other models by adding the appropriate translations, one model type at a time. This document shows how to use Titus's converter, assuming that your input PMML satisfies the coverage.

## Before you begin...

[Download and install Titus](Installation#case-4-you-want-to-install-titus-in-python).  This article was tested with Titus 0.8.1; newer versions should work with no modification.  Python >= 2.6 and < 3.0 is required.

Launch a Python prompt and import `pmmlToNode`, `PFAEngine`, and `look`:

    Python 2.7.6
    Type "help", "copyright", "credits" or "license" for more information.
    >>> from titus.pmml.reader import pmmlToNode
    >>> from titus.genpy import PFAEngine
    >>> from titus.producer.tools import look

The `titus.pmml.reader` module has several functions for converting PMML:

   * `pmmlToJson` returns a JSON string, already serialized and ready for transmission
   * `pmmlToNode` returns a Python structure representing the JSON, which is more convenient for examination and manipulation
   * `pmmlToAst` returns an [EngineConfig](http://opendatagroup.github.io/hadrian/titus-0.8.1/titus.pfaast.EngineConfig.html#titus.pfaast.EngineConfig) (PFA abstract syntax tree), which is convenient for context-sensitive traversals or transformations.

## Trivial PMML documents

The simplest PMML document allowed by its XSD is

```xml
pmmlDocument = '''
<PMML version="4.2">
    <Header copyright=""/>
    <DataDictionary>
        <DataField name="x" optype="continuous" dataType="double" />
    </DataDictionary>
</PMML>
'''
```








