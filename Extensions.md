You can easily integrate **Vortex** with any .Net library, but we have some extensions that will make your life even easier!

## Vortex AutoMapper Extensions

Extension methods for *IMapper* that returns maped data wrapped directly into a *Vortex's Monad/Functor* **Maybe**.

```csharp
using Equilaterus.Vortex.AutoMapper.Extensions;
...

// Returns IMaybe<DestinationType>
var maybeResult = IMapper.MaybeMap<DestinationType>(sourceEntity);
```

### Real world example

In our Sample Project ConcurrentOrdering we used MaybeMap in [this controller](https://github.com/equilaterus/VortexSamples.ConcurrentOrdering/blob/master/src/ConcurrentOrdering.Web/Controllers/Api/ProductController.cs), seamlessly integrating *AutoMapper* in a method written with **Vortex**.

### Links

* [Github Repo](https://github.com/equilaterus/Vortex.AutoMapper.Extensions)
* [Nuget.org Release](https://www.nuget.org/packages/Equilaterus.Vortex.AutoMapper.Extensions/)

## Any other .Net type

We've included extended methods to wrap any object into a **Vortex** **Maybe**.

```csharp
using Equilaterus.Vortex.Helpers;
...

// Returns Maybe<YourObjectType>
var str = "Vortex Rocks!"
var maybeString = str.AsMaybe();

// Returns "Vortex Rocks!"
var result = maybeString.Match(s => s, string.Empty); 

```

If your object is null it will return an **Empty Maybe**.

```csharp
using Equilaterus.Vortex.Helpers;
...

// Returns Maybe<YourObjectType>
var str = null;
var maybeString = str.AsMaybe();

// Returns ""
var result = maybeString.Match(s => s, string.Empty); 

```