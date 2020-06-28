# Levels of QA

## Level 1: Generate C# codes which should pass .NET Core compilation.
All test cases for generated C# codes.
## Level 2: C# codes are compared with previous ones which had been manually checked.

**Test Cases:**
* ToCsTypes
* ToCsFunctions
## Level 3: C# codes talk to the Web API service.

While OpenApiClientGen has been tested with hundreds of Open API Definition files from various API service providers through compiling the generated client APIs, however, you cannot assume the client API for a respective Web API service are correct without building integration test suites which talk to the Web API service.

### Pet Store
Test case: DemoClientApi

### eBay
Test case: eBay Broker

### Medicare Online
Test case: Medicare Online Broker

This one defines a lot parameters in HTTP headers which this codegen ignores. Such parameters should be handled through HTTP interception and headers callback.

# Constructing Test Cases
A few dozens of Swagger 2.0 definitions and a few hundreds of Open API 3.0/3.1 definitions from Open API Directory had been used.  

For collecting the 3.x definitions, the follow script is used:

```batch
dir -Include openapi.yaml -Recurse /s
for /r %a in (.) do @if exist "%~fa\openapi.yaml" echo %~fa
```

[[Invalid YAML in OpenApi Directory]]

During testing, a few definitions had been found possibly invalid.