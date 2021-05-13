# Settings

```cs
/// <summary>
/// The generated codes should be contained in a namespace. The default is My.Namespace.
/// </summary>
public string ClientNamespace { get; set; } = "My.Namespace";
```

It is recommended to create a unique namespace for each Open API definition file to avoid generated classes sharing the same name, thus conflicting.

There are some service publishers publishing multiple YAML/JSON files each with an API function (path) with some components identical among these YAML files. Technically you may have 2 ways to generate codes without naming conflits:
1. Generate codes for each YAML file one by one, each with a unique namespace.
1. Merge these files into one, and the merging tool should merge all identical components into one component.
 
