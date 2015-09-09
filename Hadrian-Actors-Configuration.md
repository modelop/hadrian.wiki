A Hadrian-Actors topology is a JSON or YAML file describing a directed acyclic graph of connected scoring engines. At the top level, it is a map from user-supplied labels to nodes. Nodes may be sources, which read in data from outside of Hadrian-Actors, or they may be processors, which do some calculation. All nodes have a "destinations" section for sending data elsewhere, either other processors (by label) or outside of Hadrian-Actors. (Note the uneven hierarchy: sources and processors are both types of nodes, but destinations are attributes of a node.)

Like PFA files, all nodes have an input schema and an output schema, and the schemas of all connected nodes are checked at startup to ensure that data may flow between them. Hadrian-Actors also checks for cycles and missing labels.

The topology language can be extended by programs that include the Hadrian-Actors JAR to define new kinds of sources, processors, and destinations. It uses Java's `ServiceLoader` mechanism to load user-supplied subclasses of `ExtendedSource`, `ExtendedProcessor`, and `ExtendedDestination`.









