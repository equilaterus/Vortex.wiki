![](https://scontent.feoh3-1.fna.fbcdn.net/v/t1.0-9/62360176_2234307496653965_6675081645655064576_o.png?_nc_cat=109&_nc_eui2=AeHZMj4IZM-yn47gl87UJ7FROR_XiYbde3-UiJbtjzPTiiX2s33cWSlNjcaW5mdQLxHybRekqczmzImuvyspai1NX55lvGJBn-HROlHLXCo3sQ&_nc_ohc=IsnDUDl746UAQmIHQT267F3cRhTJZK8zAFeyEAVpQuKHdpMmkXWCyYyEQ&_nc_ht=scontent.feoh3-1.fna&oh=13be5a2a375fbebce618303ad5f6ddf3&oe=5E4191DD)

> With a monadic architecture your applications are going to have a pure business logic that allows you to write easy tests and do not depend of any other layer. 

> Also, your side effects are going to be centralized. Instead of injecting the dependencies throughout your project, you just have to inject the behavior with the monads giving live the pure business logic interacting with the exterior world.

## Vortex purpose

**Vortex** is a framework to handle modern development complexity using **functional programming** concepts and structures. Basically you can use it with any other .Net Core library as **Vortex** is completely agnostic to your .Net tech stack.

## Guidelines for web development

* Your business logic should be static and built with [Pure Functions](https://en.wikipedia.org/wiki/Pure_function). Here is [an example](https://github.com/equilaterus/VortexSamples.ConcurrentOrdering/blob/master/src/ConcurrentOrdering.Domain/Behaviors/OrderBehavior.cs).

* Your controllers should be built with **Vortex Monands** -[here is an example](https://github.com/equilaterus/VortexSamples.ConcurrentOrdering/blob/master/src/ConcurrentOrdering.Web/Controllers/Api/OrderController.cs).
  * Controllers is the only point where you should use Dependency Injection to receive things like *Repositories*, *Automapper* or any other component with [Side-Effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science))
  * We encourage you to use a Global Error handling, in that way you can set-up a common error code *framework* to interact with client application instead of using special cases for each endpoint of your API.

By following those rules you will have:

1. A testable business logic that doesn't depend on any other component ([test example](https://github.com/equilaterus/VortexSamples.ConcurrentOrdering/blob/master/test/ConcurrentOrdering.Domain.Tests/OrderBehaviorTest.cs)).

2. A centralized point that receives Dependency Injected components and executes them in a more controlled way than spread them throughout the project.

