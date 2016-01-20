## Overview

In addition to providing a general way to plug Jython code into PFA applications, Antinous produces models. Only k-means has been implemented.

## Producer interface

Antinous producers adhere to the following suite of abstract interfaces in `com.opendatagroup.hadrian.antinous.producer`.

   * A `Dataset` is a source of training data, filled in Jython and used by the producer to make a model. It has at least these methods:
     * `revert(): Unit` empties the `Dataset`

   * A `Model` is what a producer makes, something that can be converted into PFA. It has at least these methods:
     * `pfa: AnyRef` makes a PFA cell or pool item representing the model using `JsonObject`, `JsonArray`, and primitive types
     * `pfa(options: java.util.Map[String, AnyRef]): AnyRef` makes PFA with options (probably coming from Jython)
     * `avroType: AvroType` declares the Avro type of the PFA cell or pool item

   * A `Producer[D <: Dataset, M <: Model]` uses a `Dataset` to produce a `Model`. It has at least these methods:
     * `dataset: D` the dataset
     * `optimize(): Unit` updates the state of the producer in-place to improve the model (possibly many times)
     * `model: M` get the current state of the model

   * A `JsonObject[X]` is a `java.util.Map[String, X]` for representing `Model` data as PFA
   * A `JsonArray[X]` is a `java.util.List[X]` for representing `Model` data as PFA

