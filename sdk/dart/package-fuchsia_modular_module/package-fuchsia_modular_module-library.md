
# module library



## Classes

##### [Intent](../package-fuchsia_modular_module/Intent-class.md)

An <a href="../package-fuchsia_modular_module/Intent-class.md">Intent</a> is a fundamental building block of module development.
Modules will either be started with an intent or will receive an
intent after they have been launched. It is up to the module author
to decide how to respond to the intents that they receive. [...](../package-fuchsia_modular_module/Intent-class.md)

##### [Module](../package-fuchsia_modular_module/Module-class.md)

The <a href="../package-fuchsia_modular_module/Module-class.md">Module</a> class provides a mechanism for module authors
to interact with the underlying framework. The main responsibilities
of the <a href="../package-fuchsia_modular_module/Module-class.md">Module</a> class are to implement the intent handler
interface and the lifecycle interface. 

##### [NoopViewProvider](../package-fuchsia_modular_module/NoopViewProvider-class.md)

A concrete implementation of the <a href="../package-fuchsia_modular_module/ViewProvider-class.md">ViewProvider</a> class. This class
is intended to be used to create a module that explicitly does not
provide a view. This is typically only the case in tests. [...](../package-fuchsia_modular_module/NoopViewProvider-class.md)

##### [ViewProvider](../package-fuchsia_modular_module/ViewProvider-class.md)

TODO(fxbug.dev/56605): remove. 









## Exceptions / Errors

##### [ModuleStateException](../package-fuchsia_modular_module/ModuleStateException-class.md)

An <a href="https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Exception-class.html">Exception</a> indicating that the Module is in an
invalid state. This exception should only be thrown when
the module is in a state which is cannot recover from and
will need to crash. 


