## Libraries

    using Onism.Cldr.Packages; // - for downloading
    using Onism.Cldr;          // - for using

## Downloading

In order to get CLDR data it is sufficient to just type:

    var package = CldrPackage.CalendarPersian;
    var data = CldrData.Download(package);

It will download the CLDR package with data for the Persian calendar. Of course you can also create `CldrData` from more packages:

    var packages = new CldrPackage[]
    {
        CldrPackage.LocaleNames,
        CldrPackage.Dates,
        CldrPackage.Miscellaneous
    };

    var data = CldrData.Download(packages);

## Specifying variant

For all packages of the standard type (`CldrStandardPackage` class) you can also customize their variant. Unicode delivers standard packages in two versions: modern and full. For more information see [CLDR Packages].

    CldrPackage.CalendarChinese.AsModern()
    CldrPackage.CalendarBuddhist.AsFull()  // - this is the default variant

## Downloading packages directly

You can also download packages directly. For that purpose just type `.Download()` on a specific package:

    CldrPackage.Dates.Download(@"\some\directory");

This will download the `Dates` package and save it to `\some\directory\cldr-dates-full.cldrpkg` file. If you open it like a usual JSON file, you will see all the downloaded contents.

Now you can create the `CldrData` from those downloaded packages. All you need to do is either provide the path to the directory where these `.cldrpkg` files can be found or directly a collection of paths:

    var packages = CldrPackage.GetPackages(); // - this selects ALL available packages

    foreach (var package in packages)
        package.Download(@"\some\directory");

    var data = CldrData.MergePackages(@"\some\directory");

[CLDR Packages]: https://github.com/pgolebiowski/Onism.Cldr/wiki/CLDR-Packages