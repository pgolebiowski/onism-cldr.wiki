## Path format
For traversing `CldrTree`, you can use simple JSON paths.

#### Path segments
  1. `[0]` - indexed children
  2. `foo` - keyed children
  3. `['f.o.o']` - keyed children (with special characters)

#### Building a path
  * Start with any segment.
  * If you want to add segment `1` or `3`, just append it.
  * If you want to add segment `2`, append `.` first.

## Examples
```
a
a.b
a.b[0]
a.b[0]['f.o.o']
a.b[0]['f.o.o'].c
a.b[0]['f.o.o'].c.d
a.b[0]['f.o.o'].c.d[3]
```
