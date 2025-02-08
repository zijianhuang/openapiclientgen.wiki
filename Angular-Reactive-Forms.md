["As of Angular 14-16, reactive forms are strictly typed by default."](https://angular.io/guide/typed-forms), however, constructing typed FormGroup in TypeScript codes is still a manual process. OpenApiClientGen can generate client API codes that generate FormGroups which include validation codes according to some data constraints of each data types

## Mappings

### Validations
| Constraints | NG Validators |
| --- | --- |
| required | required |
| minLength | minLength |
| maxLength | maxLength |
| minimum | min |
| maximum | max|
| pattern | pattern |


### Examples of Generated Codes

* [Primary Examples](https://github.com/zijianhuang/openapiclientgen/tree/master/Tests/SwagTsTests/NG2FormGroupResults)
* [More Examples](https://github.com/zijianhuang/openapiclientgen/tree/master/Tests/NG2Tests/Results) (More than 1000).


### OpenApi Date To DateOnly

[NgDateOnlyFormControlEnabled](https://github.com/zijianhuang/openapiclientgen/wiki/Settings-Explained#ngdateonlyformcontrolenabled)
