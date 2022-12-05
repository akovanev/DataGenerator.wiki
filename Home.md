## Setup

Install [Akov.DataGenerator](https://www.nuget.org/packages/Akov.DataGenerator) NuGet package.

```
dotnet add package Akov.DataGenerator
```

[Changelog](https://github.com/akovanev/DataGenerator/wiki/Changelog)

## Usage

`Akov.DataGenerator` library helps to generate random data based on its internal [DataScheme](https://github.com/akovanev/DataGenerator/blob/master/Akov.DataGenerator/Scheme/DataScheme.cs).

There are three main ways how the `DataScheme` can be obtained.

* [Using json file](https://github.com/akovanev/DataGenerator/wiki/DataScheme#json-file)
* [Using DataGenerator.Attributes](https://github.com/akovanev/DataGenerator/wiki/DataScheme#datageneratorattributes)
* [Using mapper profiles](https://github.com/akovanev/DataGenerator/wiki/DataScheme#mapper-profile)

The [DG](https://github.com/akovanev/DataGenerator/blob/master/Akov.DataGenerator/DG.cs) output for the first two can then be represented as a json string or a generic object or collection.
```csharp
// Get DataScheme
DataScheme GetFromFile(string filename)
DataScheme GetFromType<T>()

// Generate data
string GenerateJson(DataScheme scheme)
string GenerateJsonCollection(DataScheme scheme, int count)
T GenerateObject<T>(DataScheme scheme)
IEnumerable<T> GenerateObjectCollection<T>(DataScheme scheme, int count)
```

When dealing with profiles there is no public method populating the `DataScheme`. Instead you can directly get the output.
```csharp
string GenerateJson<T>(DgProfileBase profile)
string GenerateJsonCollection<T>(DgProfileBase profile, int count)
T GenerateObject<T>(DgProfileBase profile)
IEnumerable<T> GenerateObjectCollection<T>(DgProfileBase profile, int count)
```

#### Use last run results

This option can be useful if a test failed and you would like to run it again against the same data.  

```csharp
var runBehavior = new StoreToFileRunBehavior();
var dg = new DG(new StudentGeneratorFactory(), runBehavior: runBehavior);
dg.GenerateJson<StudentCollection>(profile!, useLast: true);
// Clear data when not needed anymore
runBehavior.ClearResult(nameof(StudentCollection)); 

```

## What should you be aware of?

At this moment, object generation is literally deserialization of the built json. 

*Json first* approach was chosen to introduce **Random Failure** feature. If it is enabled, then the generated json is supposed to be *invalid/incorrect* for some objects, and deserialization may fail unless specific error handling is added. Like in this [example](https://github.com/akovanev/DataGenerator/blob/09471d67d11e1c9df21a67d7d8f25d9a8d117d55/Akov.DataGenerator.Demo/StudentsSample/Responses/Student.cs#L49) based on `Newtonsoft.Json` usage. Unfortunately, `System.Text.Json` doesn't support this behavior yet.

