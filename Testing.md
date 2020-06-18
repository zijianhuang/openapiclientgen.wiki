
```batch
dir -Include openapi.yaml -Recurse /s
for /r %a in (.) do @if exist "%~fa\openapi.yaml" echo %~fa
```

[[Invalid YAML in OpenApi Directory]]