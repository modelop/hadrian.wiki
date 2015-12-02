## Motivation

Since PFA is JSON, it is easier to inspect, build, or edit if you have good tools for manipulating JSON. JSON is represented in Python as `None`, `True`, `False`, integers, floating-point numbers, strings, Python lists of the above, and Python dictionaries of the above. Titus's "JSON regular expressions" provide a declarative language for manipulating these structures.

"JSON regular expressions" work like regular expressions for text, except that they apply to tree structures, rather than substrings of text. The `titus.producer.tools` library provides classes for defining patterns, performing JSON-tree searches using those patterns, and using pattern-matches for extractions or modifications.

Keep in mind that, despite the name, these "regular expressions" are _not_ matching the string representation of the JSON, but the Python structure (effectively a DOM).

## JSON patterns

When you do `from titus.producer.tools import *`, you get a Python-based DSL for pattern matching. The [pfainspector](Titus-pfainspector) goes one step further and provides a shorter, regex-inspired syntax for the same pattern matching functions. The table below shows all of the patterns and their pfainspector equivalents.

| Python class | Example | pfainspector syntax | Matches |
|:-------------|:--------|:--------------------|:--------|
| NoneType | `None` | `null` | `null` and only `null` |
| bool | `True`, `False` | `true`, `false` | only `true` and `false` |
| int | `123` | `123` | exact number in JSON |
| float | `3.14` | `3.14` | exact number in JSON |
| str | `"hello"` | `"hello"` | exact string in JSON |
| list | `[1, True, "hello"]` | `[1, true, "hello"]` | exact array in JSON, may contain non-trivial patterns |
| dict | `{"one": 1, "two": None}` | `{one: 1, "two": null}` | exact object in JSON, may contain non-trivial patterns in the _values_ (not _keys_) |
| Any | `Any()` | `_` _(underscore)_ | anything: any structure or leaf node |
|     | `Any(int, str)` | _(no equivalent)_ | specified Python classes |
|     | `Any(int, long, float)` | `#` _(hash sign)_ | any number |
| LT | `LT(3.14)` | `# < 3.14` | number less than specified value |
| LE | `LE(3.14)` | `# <= 3.14` | number less than or equal to specified value |
| GT | `GT(3.14)` | `# > 3.14` | number greater than specified value |
| GE | `GE(3.14)` | `# >= 3.14` | number greater than or equal to specified value |
| Approx | `Approx(3.14, 0.01)` | `3.14 +- 0.01` | number with a two-sided range |
| RegEx | `RegEx("some.*string")` | `/some.*string/` | strings by (ordinary) regular expression with [Python regex syntax](https://docs.python.org/2/library/re.html#regular-expression-syntax) |
|       | `RegEx("some.*string", flags="i")` | `/some.*string/i` | Python regular expression [flags](https://docs.python.org/2/library/re.html#re.I) |
|       | `RegEx("from", "to")` | `/from/to/` | regular expression with replacement text (only used by functions that change the JSON) |
| Start | `Start(1, 2, 3)` | `[1, 2, 3, ...]` | JSON array that begins with specified values, may contain non-trivial patterns |
| End | `End(8, 9, 10)` | `[..., 8, 9, 10]` | JSON array that ends with specified values, may contain non-trivial patterns |
| Min | `Min(key1=value1, key2=value2)` | `{key1: value1, "key2": value2, ...}` | JSON object that contains _at least_ a given set of key-value pairs, which may contain non-trivial _values_ (not _keys_) |
| Group | `Group(name=pattern)` | `(pattern)` | associates a pattern with a given name in Python or number in pfainspector (matched patterns are labeled by numbers starting with 1) |
| Or | `Or(p1, p2, p3)` | `(p1 | p2 | p3)` | matches if any sub-pattern matches (pfainspector needs group) |
| And | `And(p1, p2, p3)` | `(p1 & p2 & p3)` | matches if all sub-patterns match (pfainspector needs group) |








