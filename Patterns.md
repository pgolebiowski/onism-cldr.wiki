## Description
The `patterns` file specifies a subset of JSON data that Onism should exclude. It works analogically to [gitignore](https://git-scm.com/docs/gitignore).

## Lines
Each line in the `patterns` file is considered separately.

  * A blank line serves as a separator for readability.
  * A line starting with `#` serves as a comment.

Apart from those cases, all the other lines are assumed to be valid patterns. Onism consumes patterns in a top-down manner. The outcome is deterministic and depends solely on the order of listed patterns.

## Pattern format
A pattern is simply a [JPath](http://goessner.net/articles/JsonPath/), optionally preceded with `!`. All the features of JSON paths are supported internally by [Json.NET](http://www.newtonsoft.com/json).

## Behavior
When Onism sees a pattern without `!` (so a pure JPath):

> Let's find nodes matched by the JPath. Mark them and all their descendant nodes with ***to be excluded*** label.

When Onism sees a pattern with `!`:

> Let's find nodes matched by the JPath. Unmark them and all their descendant nodes from being excluded.

## Example

#### Simple
Exclude everything under foo except foo.bar.

```
foo.*
!foo.bar
```

#### Advanced
Exclude everything except for names of exemplar cities for timezones in all English-speaking cultures.

```
# exclude everything
*

# except English-speaking cultures
!main.en-*
!main.en

# exclude everything inside each culture
main.*.*

# except names for exemplar cities for timezones
!main.*.dates.timeZoneNames.zone.*.*.exemplarCity
```
