Validations in C# for POCO classes are generally done through [declarative attributes](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations) decorating each property. OpenApiClientGen can generate client API C# codes with respective attributes according to data constraints in OpenAPI definitions.

## Mappings

### Validations
| Constraints | Attributes |
| --- | --- |
| required | [Required](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.requiredattribute) |
| minLength | [MinLength](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.minlengthattribute) |
| maxLength | [MaxLength](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.maxlengthattribute) |
| minimum | [Range](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.rangeattribute) |
| maximum | Range |
| pattern | [RegularExpression](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.regularexpressionattribute) |
| date | [DateType(DataAnnotations.DataType.Date)](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.datatype) if [DateToDateOnly](https://github.com/zijianhuang/openapiclientgen/wiki/Settings-Explained#datetodateonly) is false |


### Examples of Generated Codes

* [Examples](https://github.com/zijianhuang/openapiclientgen/tree/master/Tests/SwagTests/Results)