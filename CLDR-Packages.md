To get an idea of how the CLDR JSON data is organised within [unicode-cldr][], please have a look at this project: [cldr-json][]. It basically consists of a readme file which lays it out.

## Package Organisation

The CLDR is large and its structure may be hard to understand. I will try my best to shed some light on how it has been organised by Unicode.

### 1. Standard
Standard packages contain data for localisation. These packages have both their "full" and "modern" variant. Each package has `main` directory. All the relevant files are located in `main/**/*.json`.
* [cldr-dates][]
* cldr-cal-[type] - ([buddhist][], [chinese][], [coptic][], [dangi][], [ethiopic][], [hebrew][], [indian][], [islamic][], [japanese][], [persian][], or [roc][])
* [cldr-localenames][]
* [cldr-misc][]
* [cldr-numbers][]
* [cldr-units][]

An efficient optimisation is being performed for all the standard packages. For more information see [package parsing](https://github.com/pgolebiowski/Onism.Cldr/wiki/CLDR-Packages#package-parsing) below.

### 2. Supplemental
There is just one package of this type: [cldr-core][]. It contains supplementary information about locales. Everything is provided in English. As for the relevant files, there are stored in: `supplemental/*.json`, `availableLocales.json`, and `defaultContent.json`.

Supplemental data tree is already minimized and delivered "as is", without any modifications to the structure.

### 3. Segments
There is just one package of this type: [cldr-segments-modern] package (yes, only modern, the full variant does not exist). It contains line breaking data from Unicode's ULI project. Relevant files can be found in `segments/**/*.json`. As of December 2015, there are only 14 types of locales supported. This is a minor package.

The structure of the [cldr-segments-modern] package is similar to those of the **standard** type. Therefore a similar modification is being performed.

## Data Structure
Unicode uses four types of JSON tokens: `Object`, `Property`, `Array`, and `String`. However, in case of all the **standard** packages, they consist exclusively of: `Object`, `Property`, and `String`.

## Package parsing
Once downloaded, each package is being parsed in order to create a more efficient structure - in terms of memory and data retrieval.

[unicode-cldr]: https://github.com/unicode-cldr
[cldr-json]: https://github.com/unicode-cldr/cldr-json

[cldr-core]: https://github.com/unicode-cldr/cldr-core
[cldr-dates]: https://github.com/unicode-cldr?query=cldr-dates
[cldr-localenames]: https://github.com/unicode-cldr?query=cldr-localenames
[cldr-misc]: https://github.com/unicode-cldr?query=cldr-misc
[cldr-numbers]: https://github.com/unicode-cldr?query=cldr-numbers
[cldr-segments-modern]: https://github.com/unicode-cldr/cldr-segments-modern
[cldr-units]: https://github.com/unicode-cldr?query=cldr-units
[buddhist]: https://github.com/unicode-cldr?query=cldr-cal-buddhist
[chinese]: https://github.com/unicode-cldr?query=cldr-cal-chinese
[coptic]: https://github.com/unicode-cldr?query=cldr-cal-coptic
[dangi]: https://github.com/unicode-cldr?query=cldr-cal-dangi
[ethiopic]: https://github.com/unicode-cldr?query=cldr-cal-ethiopic
[hebrew]: https://github.com/unicode-cldr?query=cldr-cal-hebrew
[indian]: https://github.com/unicode-cldr?query=cldr-cal-indian
[islamic]: https://github.com/unicode-cldr?query=cldr-cal-islamic
[japanese]: https://github.com/unicode-cldr?query=cldr-cal-japanese
[persian]: https://github.com/unicode-cldr?query=cldr-cal-persian
[roc]: https://github.com/unicode-cldr?query=cldr-cal-roc
[modern]: https://github.com/unicode-cldr?query=modern
[full]: https://github.com/unicode-cldr?query=full