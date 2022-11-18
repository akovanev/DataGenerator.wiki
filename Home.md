## Setup

Install [Akov.DataGenerator](https://www.nuget.org/packages/Akov.DataGenerator) NuGet package.

```
dotnet add package Akov.DataGenerator
```

## Usage

`Akov.DataGenerator` library helps to generate random data based on the [DataScheme](https://github.dev/akovanev/DataGenerator/blob/master/Akov.DataGenerator/Scheme/DataScheme.cs).

There are three main ways how the `DataScheme` can be obtained.

* [Using json](https://github.com/akovanev/DataGenerator/wiki/Input-Json-Scheme)
* [Using DataGenerator.Attributes](https://github.com/akovanev/DataGenerator/wiki/DataGenerator-Attributes)
* [Using fluent profiles](https://github.com/akovanev/DataGenerator/wiki/Fluent-Profiles)

The [DG](https://github.dev/akovanev/DataGenerator/blob/master/Akov.DataGenerator/DG.cs) output for the first two can then be represented as a json string or a generic object.
```csharp
string GenerateJson(DataScheme scheme)
T GenerateObject<T>(DataScheme scheme)
```

When dealing with profiles there is no public method populating the `DataScheme`. Instead you can directly get the output.
```csharp
string GenerateJson<T>(DgProfileBase profile)
T GenerateObject<T>(DgProfileBase profile)
```