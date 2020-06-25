# Levels of QA

## Level 1: Generate C# codes which should pass .NET Core compilation.
All test cases for generated C# codes.
## Level 2: C# codes are compared with previous ones which had been manually checked.

**Test Cases:**
* ToCsTypes
* ToCsFunctions
## Level 3: C# codes talk to the Web service.

**Test Cases:**
* DemoClientApi
* 
* Medicare Online Broker

### Pet Store
Test case: DemoClientApi

### eBay
Test case: eBay Broker
### Medicare Online
Test case: Medicare Online Broker

This one defines a lot parameters in HTTP headers which this codegen ignores. Such parameters should be handled through HTTP interception and headers callback.

# Constructing Test Cases

```batch
dir -Include openapi.yaml -Recurse /s
for /r %a in (.) do @if exist "%~fa\openapi.yaml" echo %~fa
```

[[Invalid YAML in OpenApi Directory]]