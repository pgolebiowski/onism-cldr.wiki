## Locale

`CldrLocale` represents Unicode locale identifier used in CLDR JSON data. It consists of language, territory, script, and variant subtags. We can create one this way:

    var enGB = new CldrLocale
    {
        Language = "en",
        Territory = "GB"
    };

Locale is needed to extract information from `CldrTree` (all the standard packages will be there).

## Retrieving data
As you probably already know, there are 3 types of packages: `standard`, `supplemental`, and `segments`. These are also properties you can access using a `CldrData` instance.

### Standard
Onism uses dot-separated paths. As an example:

    data.Standard.SelectNode("localeDisplayNames.languages.sga")[enGB]

returns `"Old Irish"`.

### Supplemental & Segments
In `CldrData` these are stored as strings. They are basically serialized JSON objects containing CLDR data, merged in a safe way (no value is missing). You can use your favourite tool to browse those objects, I recommend `Json.NET`.