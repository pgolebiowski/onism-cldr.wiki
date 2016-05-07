> work in progress...

## Locale
`CldrLocale` represents Unicode locale identifier used in CLDR JSON data. It consists of language, territory, script, and variant subtags. We can create one this way:

    var enGB = new CldrLocale
    {
        Language = "en",
        Territory = "GB"
    };

Locale is needed to extract information from `CldrTree`.
