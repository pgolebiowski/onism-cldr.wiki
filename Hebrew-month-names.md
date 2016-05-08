This page describes a use case *Hebrew month names*.

## Expected steps
  * Build a subset of the data to include the Hebrew month names, in every culture.
  * Write code to extract that data.

## Log

#### 1. Get CLDR JSON files
Hebrew month names can be found in [Hebrew calendar package][1]. Download the repository. Let's say the path to the downloaded directory is `"\hebrew"`.

#### 2. Write patterns
We wish to include only Hebrew month names, so everything else will be excluded.

```
*
!main.*.dates.calendars.hebrew.months
```

#### 3. Build the binary file
```csharp
var inputDirectory = @"\hebrew";
var outputFile = @"\some\file.bin";
var patterns = new PatternCollectionBuilder()
    .Exclude("*")
    .Include("main.*.dates.calendars.hebrew.months")
    .Build();

var builder = new CldrDataBuilder();
var data = builder.Build(inputDirectory, patterns);

data.WriteToFile(outputFile);
```

Right now the created file contains serialized data of Hebrew month names, in every culture.

#### 4. Extract that data
```csharp
var data = CldrData.LoadFromFile(outputFile);
var path = "dates.calendars.hebrew.months.format.abbreviated.1";
var locale = new CldrLocale
{
    Language = "en",
    Territory = "GB"
};

var value = data.Tree.SelectNode(path).GetValue(locale);
Console.WriteLine(value);
```

This prints out `Tishri`.

[1]:https://github.com/unicode-cldr/cldr-cal-hebrew-full
