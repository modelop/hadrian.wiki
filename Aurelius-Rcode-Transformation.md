# Overview

PFA is produced by Aurelius in four stages: (1) a model is converted into a list-of-lists data structure, (2) code is written in R syntax and wrapped in `expression`, (3) `pfa.config` gathers all pieces of the scoring engine and produces a list-of-lists corresponding to the final PFA file, (4) `json` converts the list-of-lists to a serialized JSON string or output file.

At no point does Aurelius check the validity of the resulting PFA file; use Hadrian, Titus, or Titus-in-Aurelius (`pfa.engine`) for this crucial test.

The "code written in R syntax" cannot use arbitrary R functions. Only unary and binary operators (e.g. `+`, `-`, `==`, `<`, which are functions in R and PFA) are automatically converted to their counterparts. Functions called in prefix notation (e.g. `log(x)`, `print(x)`) must use PFA functions. Moreover, indexes, if used, start at zero (PFA convention), not one (R convention).

Some valid R syntax is "overloaded" with new meanings to supply information needed by PFA, such as type annotations. For instance, a function must be notated like this:

```R
function(x = avro.double, y = avro.string -> avro.boolean) {
  (x > 5  &&  y == "hello")
}
```

This allows PFA to know that `x` is a number, `y` is a string, and that the function returns a boolean. Apart from these differences, writing R code for PFA conversion is like writing executable R code.

Aurelius automatically identifies whether symbols (variable references) are local variables, cells, pools, function names, or unknown. If unknown, Aurelius searches for a variable in the current R scope with that name and uses its value as a substitution. This allows you to write:

```R
threshold <- 5
pfaExpression <- pfa.expr(quote(if (x < threshold) 0 else 1))
print(json(pfaExpression))
[1] {"if": {"<": ["x", 5]}, "then": 0, "else" 1}
```

to hard-code a `threshold` in the PFA expression.

Any type annotations encountered in the R code are treated as R expressions, evaluated immediately. For instance,

```R
pfaExpression <- pfa.expr(quote(new(type(), "[]")))
```

calls the `type()` function to generate an Avro schema. Think of R-to-PFA as compilation: a compiler evaluates types during compilation and generates code that evaluates values at runtime. The same is true in the R-to-PFA conversion.

# JSON as lists-of-lists

# Avro schema specification

# Code transformations

