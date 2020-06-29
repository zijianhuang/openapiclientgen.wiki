# Levels of QA
During the development, wide variety of tests had been carried out continuously to assure the quality of the code gen.

## Level 1: Generate codes should pass .NET Core compilation and Angular 2+ build.

All generated C# codes pass .NET Core compilation. 

And all cases generated Angular 2+ codes in test suite "NG2Tests" are examined through `ng build`.

## Level 2: Generated codes are compared with previous ones which had been manually checked.

**Cases in Test Suite "SwagTests"**


## Level 3: Generated codes talk to the Web API service.

While OpenApiClientGen has been tested with hundreds of Open API Definition files from various API service providers through compiling the generated client APIs, however, you cannot assume the client API for a respective Web API service are correct without building integration test suites which talk to the Web API service.

### Pet Store with `PetWebApi`

You need to make sure the PetWebApi is running through executing `StartPetsApi.ps1`.

C# Client API: "DemoClientApi"
C# Client Test Suite: "SwagApiTests/PetsApiIntegration"

TypeScript integration test suites:
* ng2
* aurelia
* axios
* fetchapi
* jq

### eBay
Test case: eBay Broker

You need to have proper credential and construct respective HTTP interception for authorization.

### Medicare Online
Test case: Medicare Online Broker

This one defines a lot parameters in HTTP headers which this CodeGen ignores. Such parameters should be handled through HTTP interception and headers callbacks.

# Constructing Test Cases
A few dozens of Swagger 2.0 definitions and a few hundreds of Open API 3.0/3.1 definitions from Open API Directory had been used.  

For collecting the 3.x definitions, the follow script is used:

```batch
dir -Include openapi.yaml -Recurse /s
for /r %a in (.) do @if exist "%~fa\openapi.yaml" echo %~fa
```

[[Invalid YAML in OpenApi Directory]]

During testing, a few definitions had been found possibly invalid.