# SimpleInjector Extensions


## Property Injection

You can declare a property like this:

        [Inject]
        public MyClass InjectedProperty { get; set; }

And it will be injected, after construction, in the same way as a constructor argument of the same type.

(This is really a SimpleInjector feature that just has to be enabled anyway. This extension enables it by default and provides the _Inject_ attribute).

This is generally recommended only for configuration settings. A later version will provide a way to restrict the types that can be injected to properties (for example allowing only primitive (see below) types and specified classes (or classes with a certain attribute, or in a certain namespace)).

### Injecting properties on an existing instance

A method, _BuildUp_ (named for consistency with Microsoft Unity), is added to the container for this.


## Injection by Key and injection of primitive values

A lookup key can be provided, that is resolved to a value. e.g.

        [Inject("Key")]
        public MyClass InjectedProperty { get; set; }

When the key is the same as the property name, it can be specified like this:

        [Inject(InjectAttribute.CodeName)]
        public string InjectedProperty { get; set; }

The above is equivalent to:

        [Inject("InjectedProperty")]
        public string InjectedProperty { get; set; }

Primitive types are supported when a key is provided. (They generally wouldn't be useful if resolving only by type).

When no key is provided, the value is resolved by type only.

This is not yet, but will soon be, supported for constructor parameters (using the same attribute, and with the ability to use the parameter name as the key).

### Optional dependencies
By default, an exception is thrown if a value cannot be resolved for a property.

A property can be made optional (i.e. its value is not set if it cannot be resolved) like this:

        [Inject("Key", Required = false)]
        public string InjectedProperty { get; set; } = "Default value";

(It is not set to null, so in this example, it would have the value "Default value" if not resolved.)

Using optional dependencies can be a bad practice. This is recommended only for [convention over configuration](https://en.wikipedia.org/wiki/Convention_over_configuration) configuration of settings.

### Providers to look up values by key

You can register one or more providers that implement an interface that takes a key and type and returns a value.

    public interface IConfigProvider
    {
        /// <summary>
        /// Get a configuration value.
        /// </summary>
        /// <typeparam name="T">The returned value is cast to this.</typeparam>
        /// <param name="key"></param>
        /// <param name="requiredType">The type that the returned value should be.
        /// This must be assignable to <see cref="T"/>.
        /// A subtype of this may be returned.
        /// </param>
        /// <returns>true iff the key is found. If false, <paramref name="value"/> will be default(T).</returns>
        bool GetValue<T>(string key, Type requiredType, out T value);
    }

A few implementing classes are provided (some of these are still in development):
- Get values from a Registry key
- Get values from Windows environment variables
- Get values from command line arguments
- Read values from a configuration file (XML or INI) (Not implemented yet)
- Get values from a dictionary
- Read properties of an object (where the property name is the configuration key)

A chain of these can be used, so for example, configuration values could be read from a file, but with command-line parameters (where present) overriding it.

## Automatic Registration
Attributes are provided for automatic registration of types and instances.

e.g.  
To register a type to be returned when `IRegisteredInterface` is needed:

    [DiRegisterType(ForType = typeof(IRegisteredInterface))]
    public class ToBeRegisteredByType : IRegisteredInterface
    {
    }

To register a class to be created for the key (specified in the _Inject_ attribute) "RegisteredByName":

    [DiRegisterInstance(Name = "RegisteredByName")]
    public class ToHaveRegisteredInstance
    {
    }

## Restricted Interfaces of the Container
Sometimes classes other than the container setup may need access to the DI container. Generally this should only be done for some sort of extension of the DI framework, such as custom injection logic for some types of classes (e.g. a factory for presenters in an MVP framework, that populates some constructor parameters according to the context and others by general dependency injection).

Such classes generally shouldn't have access to all methods of the container, so interfaces providing limited functionality are provided.

A later version may provide the ability to register items and restrict what they can be injected into. (Injection of these interfaces could be restricted to classes in a certain namespace, for example).

    /// <summary>
    /// Abstraction of DI container,
    /// for use by consumers that only resolve items (get instances from the DI container).
    /// </summary>
    public interface IDiResolver
    {
        /// <summary>
        /// Get an instance of `serviceType` from the DI container.
        /// </summary>
        /// <typeparam name="T">Type to cast the result to (it may be any type that `serviceType` can be cast to).</typeparam>
        /// <param name="serviceType"></param>
        /// <returns></returns>
        T GetInstance<T>(Type serviceType);

        /// <summary>
        /// Return the implementation type to be returned for a given service type.
        /// </summary>
        /// <param name="serviceType"></param>
        /// <returns></returns>
        Type ResolveType(Type serviceType);

        /// <summary>
        /// Run property (and/or method) injection on a given instance.
        /// </summary>
        /// <returns><paramref name="instance"/></returns>
        /// <param name="instance"></param>
        T BuildUp<T>(T instance);
    }

    /// <summary>
    /// Provides the ability to register types with the DI container.
    /// </summary>
    public interface IDiTypeRegistrar
    {
        void RegisterType(Type serviceType, Type implementationType);
    }

## Chainable Contexts (in development)
It will support creation of a context with a _parent_ context, such that it delegates to the _parent_ context for anything that it cannot resolve.

This is implemented by a subclass of the Container, `ChainableContext`, with the additional method:

        /// <summary>
        /// Create a child context of this one.
        /// </summary>
        /// <returns></returns>
        public virtual ChainableContext CreateChildContext();

Items can then be registered with the child context (until a call to resolve something is done on that context), and items that can be resolved from the parent context (the one that the new one was created from) can also be resolved by the child context.

Child contexts can be used for local sections of a system, or for each thread in a multi-threaded system (with the parent context having only thread-safe items).

## Event Handler Injection
Events can be attributed to indicate that handlers should be injected:

        public delegate void MyDelegate(int param1, string param2);

        [Inject]
        public event MyDelegate MyEvent;

The above event would be injected with a handler that calls the _Execute_ method of this:

    [AutoEventHandler(typeof(MyDelegate))]
    public class TestEventHandler
    {
        public void Execute(int param1, string param2)
        {
        }
    }

The handlers can be registered by scanning assemblies. The class is registered as a singleton.

The _AutoEventHandler_ attribute specifies the delegate to be handled, and the parameters of the _Execute_ method match its parameters. An optional parameter (_Priority_) of the attribute can specify the order in which handlers of the same event fire.

This registers the handler for all events of the given delegate type. A later version will provide the ability to filter by a key specified in the _Inject_ attribute on the event.

Later versions may provide the ability to directly register a delegate with the container, to support different lifestyles, and support _Execute_ methods that don't take all of the parameters and/or have parameters injected from the DI container.


## Factory Creation
When a factory would just call a constructor with the same parameters as the factory method, the developer shouldn't have to write the factory.

Given the following class:

    public class ClassToBeCreatedByFactory
    {
        public ClassToBeCreatedByFactory(int param)
        {
            // ...
        }

        // ...
    }

You can take a dependency on `IFactory<ClassToBeCreatedByFactory,int>` (the type arguments are the type created by the factory and the parameter to its constructor), where IFactory is an interface for a factory (which creates the type given by its first generic parameter, by calling a constructor whose arguments match the rest of the generic parameters), and the framework will create an instance of a generic factory that implements it.

The generic factory interface is (with other versions for 0 to 5 parameters to the constructor):

    public interface IFactory<TInterface, TParam>
        where TInterface : class
    {
        TInterface Create(TParam param);
    }

You can use it like this:

    public class ClassThatNeedsFactory
    {
        public ClassThatNeedsFactory(IFactory<ClassToBeCreatedByFactory,int> factory)
        {
            TheFactory = factory;
        }

        public ClassToBeCreatedByFactory UseFactory(int param)
        {
            return TheFactory.Create(param);
        }

        public readonly IFactory<ClassToBeCreatedByFactory,int> TheFactory;
    }
