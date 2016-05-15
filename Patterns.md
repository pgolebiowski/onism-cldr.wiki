## Description
The patterns list specifies a subset of JSON data that Onism should exclude. It works analogically to [gitignore](https://git-scm.com/docs/gitignore).

## Lines
Each line in the patterns list is considered separately.

  * A blank line serves as a separator for readability.
  * A line starting with `#` serves as a comment.

Apart from those cases, all the other lines are assumed to be valid patterns. Onism consumes patterns in a top-down manner. The outcome is deterministic and depends solely on the order of listed patterns - like in `gitignore`.

## Pattern

#### Format
A pattern is simply a [JPath](http://goessner.net/articles/JsonPath/), optionally preceded with `!`. All the features of JSON paths are supported by [Json.NET](http://www.newtonsoft.com/json).

#### Meaning
When Onism sees a JPath:

> Let's find nodes matched by the JPath. Mark them and all their descendant nodes with a label: *to be excluded*.

When Onism sees a JPath preceded with `!`:

> Let's find nodes matched by the JPath. Unmark them and all their descendant nodes from being excluded.

If you're interested in knowing how the subsetting algorithm works, click [here](Subsetting-algorithm).

## Examples

#### Simple
Exclude everything under `foo` except `foo.bar`.

```
foo.*
!foo.bar
```

#### Advanced
Exclude everything except names of exemplar cities for timezones in all English-speaking cultures.

```
# mark everything to be excluded
*

# except English-speaking cultures
!main.en-*
!main.en

# mark everything inside each culture to be excluded
main.*.*

# except names for exemplar cities for timezones
!main.*.dates.timeZoneNames.zone.*.*.exemplarCity
```
