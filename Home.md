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

        [Inject("Key")]
        public string InjectedProperty { get; set; }

Primitive types are supported when a key is provided. (They generally wouldn't be useful if resolving only by type).

When no key is provided, the value is resolved by type only.


This is not yet, but will soon be, supported for constructor parameters (using the same attribute, and with the ability to use the parameter name as the key):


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
    - Get values from Windows environment variables key
    - Read values from a configuration file (XML or INI) (Not implemented yet)
    - Get values from a dictionary
    - Read properties of an object
    - Get values from command line arguments


## Automatic Registration

