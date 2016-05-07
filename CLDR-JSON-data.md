## Overview
Note from [Unicode's site](http://cldr.unicode.org/development/development-process/design-proposals/json-packaging):
> CLDR's official locale data is, and probably always will be, published in XML format. [...] Currently, when a CLDR release is published, we generate the corresponding JSON data and include additional zip files as part of the CLDR distribution. [...] In this way, applications that desire to use the CLDR data in JSON format can simply specify the appropriate packages as a prerequisite, thus eliminating the need to copy and redistribute the data.

## Getting CLDR JSON data
There are three ways to get CLDR data in JSON format:

  1. **GitHub** - download packages ([repositories][unicode-cldr]) directly.

  2. **NPM / bower** - see the [specs][cldr-json-installation] to get guidelines on obtaining packages using [NPM](https://www.npmjs.com) or [bower](http://bower.io).

  3. **Official release** - each official CLDR release (with data in XML format) comes with a tool written in Java that allows you to generate JSON files yourself. Although this option is more complex, it gives you some influence on what kind of data is included in the result JSON data (you write your own `build.xml` file to specify it).

## Package organization
To get an idea of how the CLDR JSON data is organized in packages within [unicode-cldr][], please have a look at this project: [cldr-json][].


[cldr-json-installation]:https://github.com/unicode-cldr/cldr-json#installation
[unicode-cldr]:https://github.com/unicode-cldr
[cldr-json]: https://github.com/unicode-cldr/cldr-json
