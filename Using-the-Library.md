## ObjectFactory
The class `com.schoste.ddd.Infrastructure.V1.Shared.Services.ObjectFactory` provides the logic for managed object creation.
There are
* methods to create instances of classes that are wrapped in a proxy (the `com.schoste.ddd.Infrastructure.V1.Shared.Services.AspectProxy<T>` to be precise) to enable Aspect Oriented Programming (AOP).
* methods to register certain implementations for a given interface to enable Dependency Injection (DI) and Inverse of Control (IoC) to a certain extend.

### Register
The method `com.schoste.ddd.Infrastructure.V1.Shared.Services.ObjectFactory.Register(Type clsInterface, Type implementingClass)` defines which actual class (parameter implementingClass) shall be used to create an instance for a given interface (parameter clsInterface) when the method `com.schoste.ddd.Infrastructure.V1.Shared.Services.ObjectFactory.CreateInstance<T>(params object[] args)` is called.

### CreateInstance
The method `com.schoste.ddd.Infrastructure.V1.Shared.Services.ObjectFactory.CreateInstance<T>(params object[] args)` creates an instance of the class that was previously registered via `com.schoste.ddd.Infrastructure.V1.Shared.Services.ObjectFactory.Register(Type clsInterface, Type implementingClass)` for type parameter T.