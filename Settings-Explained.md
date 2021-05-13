# Settings

```cs
/// <summary>
/// The generated codes should be contained in a namespace. The default is My.Namespace.
/// </summary>
public string ClientNamespace { get; set; } = "My.Namespace";
```

It is recommended to create a unique namespace for each Open API definition file to avoid generated classes sharing the same name, thus conflicting.

You may encounter a service publisher publishing multiple YAML/JSON files each with an API function (path) with some components identical among these YAML files. Technically you may have 2 ways to generate codes without naming conflits:
1. Generate codes for each YAML file one by one, each with a unique namespace.
1. Merge these YAML files into one, and the merging tool should merge all identical components into one component.
1. Ask the publisher to publish 1 YAML file for all these APIs in cohesion.
 
The 2nd one generates cleaner codes, as the publisher should have provided just 1 YAML file.

```cs
/// <summary>
/// How to create container class to group API functions.
/// </summary>
public ContainerNameStrategy ContainerNameStrategy { get; set; }

public enum ContainerNameStrategy
{
	/// <summary>
	/// All client functions will be constructed in a god class named after ContainerClassName
	/// </summary>
	None,

	/// <summary>
	/// Use tags
	/// </summary>
	Tags,

	/// <summary>
	/// Use path as resource for grouping, as a container class name.
	/// </summary>
	Path,
}
```
Open API definition does not care about namespace and class which are key features of many programming languages. You may try to use `Tags` or `Path` to group functions into classes, and use `None` to get a god class as last resort.

```cs
/// <summary>
/// Container class name when ContainerNameStrategy is None. The default is Misc.
/// </summary>
public string ContainerClassName { get; set; } = "Misc";
```
Having a god class is not too bad for small amount of API functions.

```cs
/// <summary>
/// Suffix of container class name if ContainerNameStrategy is not None. The default is "Client".
/// </summary>
public string ContainerNameSuffix { get; set; } = "Client";
```

"Proxy" could be a good choice too. This improves the readability of generated client API codes in a service broker.

```cs
/// <summary>
/// How to compose action name
/// </summary>
public ActionNameStrategy ActionNameStrategy { get; set; }

public enum ActionNameStrategy
{
	/// <summary>
	/// Either OperationId or MethodQueryParameters
	/// </summary>
	Default = 0,

	OperationId = 1,

	/// <summary>
	/// Compose something like GetSomeWhereById1AndId2. Generally used with ContainerNameStrategy.Path
	/// </summary>
	MethodQueryParameters = 2,

	PathMethodQueryParameters = 3,

	/// <summary>
	/// According to Open API specification, it is RECOMMENDED that the naming of operationId follows common programming naming conventions. 
	/// However, some YAML may name operationId after a valid function name. For example, "list-data-sets", "Search by name" or "SearchByName@WkUld". 
	/// Regular expression (regex) may be needed to pick up alphanumeric words from such operationId and create a valid function name.
	/// The default RegexForNormalizedOperationId is /w*.
	/// </summary>
	NormalizedOperationId = 4,
}
```
If the service publisher would use unique Operation IDs which may result in valid action/function names of source codes, this will be perfect. Otherwise, you may evaluate other ways of generating action names.


```cs
/// <summary>
/// To compose client function name through removing path prefix. Typically / or /api. The default is /.
/// The lenght of the prefix is used to remove path prefix. Applied when ActionNameStrategy is PathMethodQueryParameters.
/// </summary>
public string PathPrefixToRemove { get; set; } = "/";
```
This is used when `ActionNameStrategy` is `PathMethodQueryParameters`, and when `ContainerNameStrategy` is `Path`.

```cs
/// <summary>
/// The default is \w* for picking up alphanumeric words from some crikey operationIds through matching a list of words 
/// which will be merged into a function name in Pascal or camel casing. 
/// Applied when ActionNameStrategy is NorrmalizedOperationId.
/// </summary>
public string RegexForNormalizedOperationId { get; set; } = @"\w*";
```

This should be used together with ActionNameStrategy.NormalizedOperationId.

The YAML file provides unique operation IDs for each action, however, the IDs may contain some combinations of characters thus the IDs could not become directly valid function names in C# and TypeScript. You may define a regular expression to transform the IDs to function names, removing invalid combinations of characters, and hopefully then you get unique and valid function names.