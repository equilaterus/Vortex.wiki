## Vortex purpose

**Vortex** is a framework to handle modern development complexity using **functional programming** concepts and structures. Basically you can use it with any other .Net Core library as **Vortex** is completely agnostic to your .Net tech stack.

## Guidelines for web development

* Your business logic should be static and built with [Pure Functions](https://en.wikipedia.org/wiki/Pure_function). Here is [an example](https://github.com/equilaterus/VortexSamples.ConcurrentOrdering/blob/master/src/ConcurrentOrdering.Domain/Behaviors/OrderBehavior.cs).

* Your controllers should be built with **Vortex Monands** -[here is an example](https://github.com/equilaterus/VortexSamples.ConcurrentOrdering/blob/master/src/ConcurrentOrdering.Web/Controllers/Api/OrderController.cs).
  * Controllers is the only point where you should use Dependency Injection to receive things like *Repositories*, *Automapper* or any other component with [Side-Effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science))
  * We encourage you to use a Global Error handling, in that way you can set-up a common error code *framework* to interact with client application instead of using special cases for each endpoint of your API.


