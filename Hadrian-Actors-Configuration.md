# Overview

A Hadrian-Actors topology is a JSON or YAML file describing a directed acyclic graph of connected scoring engines. The basic unit in the configuration file is a node, a labeled entity that may be connected to other nodes through its destinations.

Nodes may be sources, which read in data from outside of Hadrian-Actors, or they may be processors, which do some transformation of the data. All nodes have a "destinations" attribute that sends data elsewhere, either other processors (by label) or outside of Hadrian-Actors. (Note the uneven hierarchy: sources and processors are both types of nodes, but destinations are attributes of a node.)

All sources have an output schema and all processors have both input and output schemas. At startup, Hadrian-Actors ensures (a) that all destination nodes linked by label exist, (b) that the output schema of the first node and input schema of the next node match exactly (not just one-sided acceptance), and (c) that there are no cycles in the graph.

The topology language can be extended by programs that include the Hadrian-Actors JAR to define new kinds of sources, processors, and destinations. It uses Java's `ServiceLoader` mechanism to load user-supplied subclasses of `ExtendedSource`, `ExtendedProcessor`, and `ExtendedDestination`.

# Configuration language

A Hadrian-Actors topology may be expressed as JSON or YAML. No special YAML features are used (YAML files are converted into JSON before processing). In this documentation, I refer to JSON objects (sets of key-value pairs) as "maps" and JSON arrays (ordered sequences) as "lists".

The top level of a configuration file is a map from user-supplied node labels to node configuration blocks. You may have as many nodes as you wish, and nodes do not need to be connected to anything (though they're not useful unless they are).

## Nodes

A node is represented by a map from attributes to values. Unlike node labels, which may be any string, node attributes must be one of the built-in or extended name-type combinations.

The type of node is determined by the existence of one (and only one) of the following attributes.

| Name | Description | Other restrictions |
|:-----|:------------|:-------------------|
| `file-source` | source is a file handle, which may be a physical file or a named pipe in UNIX | see [File Source](#file-source) below |
| `pfa-engine` | processor is a PFA scoring engine, which may be an external file or embedded in the topology | see [PFA Engine](#pfa-engine) below |
| `jar-engine` | processor is Java bytecode in an external JAR | see [JAR Engine](#jar-engine) below |
| `shell-engine` | processor is an external process, connected through standard input/standard output | see [Shell Engine](#shell-engine) below |

## File Source

## PFA Engine

## JAR Engine

## Shell Engine





