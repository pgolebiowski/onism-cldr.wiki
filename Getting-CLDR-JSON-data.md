# Getting CLDR JSON data

Note from [Unicode's site][1]:
> CLDR's official locale data is, and probably always will be, published in XML format. [...] Currently, when a CLDR release is published, we generate the corresponding JSON data and include additional zip files as part of the CLDR distribution. [...] In this way, applications that desire to use the CLDR data in JSON format can simply specify the appropriate packages as a prerequisite, thus eliminating the need to copy and redistribute the data.

There are three ways to get CLDR JSON data:

  1. **GitHub** - download [CLDR Packages][2] (repositories) directly.

  2. **NPM / bower** - see the [specs](https://github.com/unicode-cldr/cldr-json#installation) to get guidelines on obtaining packages using [NPM](https://www.npmjs.com) or [bower](http://bower.io).

  3. **Official release** - each official CLDR release (with data in XML format) comes with a tool written in Java that allows to generate JSON files yourself. Although this option is more complex, it gives you some influence on what kind of data is included in the result JSON data (you write your own `build.xml` file to specify it).

[1]:http://cldr.unicode.org/development/development-process/design-proposals/json-packaging
[2]: https://github.com/pgolebiowski/Onism.Cldr/wiki/CLDR-Packages
