## Setup

Install [Akov.DataGenerator](https://www.nuget.org/packages/Akov.DataGenerator) NuGet package.

```
dotnet add package Akov.DataGenerator
```

## Changelog

| Version  | Change  |
|---|---|
| **1.5.2**  | Custom generators support added for attributes and mapper profiles. |
| **1.5.1**  | net7.0;net6.0;netstandard2.1 support added. |
| **1.5.0**  | Assigning the properties values added to mapper profiles.  |
| **1.4.1**  | `DG` extended with `GenerateObject` methods and `FileReadConfig`. |
| **1.4.0**  | Fluent mapper profiles added.  |
| **1.3.1**  | Min array size, range validation for `DgLength`, `DgSpacesCount`, `DgFailure` added.  |
| **1.3**  | `Akov.DataGenerator.Attributes` added.   |
| **1.0 - 1.2**  | *Not supported*. Generation based on json files only. |

## Usage

`Akov.DataGenerator` library helps to generate random data based on its internal [DataScheme](https://github.com/akovanev/DataGenerator/blob/master/Akov.DataGenerator/Scheme/DataScheme.cs).

There are three main ways how the `DataScheme` can be obtained.

* [Using json file](https://github.com/akovanev/DataGenerator/wiki/DataScheme#json-file)
* [Using DataGenerator.Attributes](https://github.com/akovanev/DataGenerator/wiki/DataScheme#datageneratorattributes)
* [Using mapper profiles](https://github.com/akovanev/DataGenerator/wiki/DataScheme#mapper-profile)

The [DG](https://github.com/akovanev/DataGenerator/blob/master/Akov.DataGenerator/DG.cs) output for the first two can then be represented as a json string or a generic object.
```csharp
string GenerateJson(DataScheme scheme)
T GenerateObject<T>(DataScheme scheme)
```

When dealing with profiles there is no public method populating the `DataScheme`. Instead you can directly get the output.
```csharp
string GenerateJson<T>(DgProfileBase profile)
T GenerateObject<T>(DgProfileBase profile)
```

## What should you be aware of?

At this moment, object generation is literally deserialization of the built json. 

*Json first* approach was chosen to introduce **Random Failure** feature. If it is enabled, then the generated json is supposed to be *invalid/incorrect* for some objects, and deserialization may fail unless specific error handling is added. Like in this [example](https://github.com/akovanev/DataGenerator/blob/09471d67d11e1c9df21a67d7d8f25d9a8d117d55/Akov.DataGenerator.Demo/StudentsSample/Responses/Student.cs#L49) based on `Newtonsoft.Json` usage. Unfortunately, `System.Text.Json` doesn't support this behavior yet.

