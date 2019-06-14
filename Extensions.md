You can easily integrate **Vortex** with any .Net library, but we have some extensions that will make your life even easier!

## Vortex AutoMapper Extensions

Extension methods for *IMapper* that returns maped data wrapped directly into a *Vortex's Monad/Functor* **Maybe**.

```csharp
using Equilaterus.Vortex.AutoMapper.Extensions;
...

// Returns IMaybe<DestinationType>
var maybeResult = IMapper.MaybeMap<DestinationType>(sourceEntity);
```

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

// It works even with nulls
var str = null
var maybeString = str.AsMaybe();
 // Returns string.Empty
var result = maybeString.Match(s => s, string.Empty);

// It works even with nulls
var str = null
// Throws an exception! Maybe could not be null.
var maybeString = new Maybe(str); 
// To manually create an Empty Maybe you should call
// the default Maybe constructor
var emptyMaybe = new Maybe();
```