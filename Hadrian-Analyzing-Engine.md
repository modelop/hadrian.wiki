## Analyzing a PFA engine

After loading a PFA file, Hadrian provides a list of [`com.opendatagroup.hadrian.jvmcompiler.PFAEngine`](http://opendatagroup.github.io/hadrian/hadrian-0.8.1/index.html#com.opendatagroup.hadrian.jvmcompiler.PFAEngine) instances. Because of intentional restrictions in the PFA language, a lot of useful information is available about the algorithm it represents without running it.

The [Hadrian Basic Use](https://github.com/opendatagroup/hadrian/wiki/Hadrian-Basic-Use) page describes how to create a `PFAEngine`, execute it, take snapshots and revert its state, and look at or convert its Abstract Syntax Tree (AST). This page explains how to statically analyze the `PFAEngine` without executing it.

### Call graph

A call graph is a directed graph in which functions are nodes and if function A calls function B, there is a directed edge from A to B. This graph can be used to determine if a PFA file calls any functions that are deemed unsafe or otherwise undesirable, if they're recursive, if the scoring engine has mutable state, etc.

The call graph is stored in `PFAEngine.callGraph`, which is a [`Map[String, Set[String]]`](http://www.scala-lang.org/api/current/#scala.collection.immutable.Map) from a string-based function name to the set of all functions it calls. Special forms and methods like `begin`, `action`, and `end` are given in parentheses.

`PFAEngine` has several convenience functions for common applications:

   * `calledBy`: determine which functions call a given function (reverse lookup, opposite of the `callGraph`'s `apply` method).
   * `callDepth`: determine how many levels deep this function calls other functions, terminating on library functions and special forms. The return type is `Double` so that recursive functions can be expressed as `Infinity`.
   * `isRecursive`: determine if this function _directly_ calls itself.
   * `hasRecursive`: determine if this function has any recursive loops (`isRecursive` implies `hasRecursive`, but not the other way around).
   * `hasSideEffects`: determine if a function has `"(cell-to)"` or `"(pool-to)"` anywhere in its subgraph. These are the only ways to modify the state of a PFA engine, so if `"(action)"` has side effects, then the PFA engine is mutable; if not, then the PFA engine is immutable.



