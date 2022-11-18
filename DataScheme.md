## Define

### Json file

Lets suppose we have the couple of models.

```csharp
class Product
{
    public string Name {get; set;}
    public Datetime LastUpdated {get; set;}
    public List<Sku> Skus {get; set;}
}

class Sku
{
    public string Name {get; set;}
    public decimal Price {get; set;}
}
```
`Product.Name`, is just like `Sku.Name`, should contain only symbols `[a-z0-9]`, the length should be between 10 and 20, and 10 and 50 respectively. Ranges for `LastUpdated` and `Price` are also defined. It is expected that all properties may receive incorrect data with varying degrees of probability. 

The json file may look like the one below.

```json
{
  "root": "Root",
  "definitions": [
    {
      "name": "Root",
      "properties": [
        {
          "name": "count",
          "type": "set",
          "pattern": "100"
        },
        {
          "name": "products",
          "type": "array",
          "pattern": "Product",
          "minLength" 100,
          "maxLength": 100
        }
      ]
    },
    {
      "name": "Product",
      "properties": [
        {
          "name": "name",
          "type": "string",
          "pattern": "abcdefghijklmnopqrstuvwxyz0123456789",
          "minLength": 10,
          "maxLength": 20,
          "minSpaceCount": 1,
          "maxSpaceCount": 2,
          "failure": {
            "nullable": 0.1,
            "custom": 0.1,
            "range": 0.05
          }
        },
        {
          "name": "lastUpdated",
          "type": "datetime",
          "pattern": "dd/MM/yy",
          "minValue": "20/10/19",
          "maxValue": "01/01/20",
          "failure": {
            "nullable": 0.1,
            "custom": 0.2,
            "range": 0.1
          }
        },
        {
          "name": "skus",
          "type": "array",
          "pattern": "Sku",
          "maxLength": 3
        }
      ]
    },
    {
      "name": "Sku",
      "properties": [
        {
          "name": "name",
          "type": "string",
          "pattern": "abcdefghijklmnopqrstuvwxyz0123456789",
          "minLength": 10,
          "maxLength": 50,
          "minSpaceCount": 1,
          "maxSpaceCount": 4,
          "failure": {
            "nullable": 0.25
          }
        },
        {
          "name": "price",
          "type": "double",
          "pattern": "0.00",
          "minValue": 0.0,
          "maxValue": 1999.99,
          "failure": {
            "nullable": 0.1,
            "custom": 0.05,
            "range": 0.15
          }
        }
      ]
    }
  ]
}
```

The `root` value `"Root"` specifies the `name` of the definition to entry. Every definition consists of a list of properties that may point to other definitions. There should not be circular references though.

The attributes, like the `name` and `type`, should be mandatory filled. For arrays and objects, and in some other cases, the `pattern` is also required. More information can be found here.
```

### DataGenerator.Attributes

### Mapper Profile