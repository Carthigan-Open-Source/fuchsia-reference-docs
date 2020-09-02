
# NoopViewProvider class


<p>A concrete implementation of the <a href="../package-fuchsia_modular_module/ViewProvider-class.md">ViewProvider</a> class. This class
is intended to be used to create a module that explicitly does not
provide a view. This is typically only the case in tests.</p>
<pre class="language-dart"><code>void main() {
  ModuleWithViewProviderImpl()
   ..registerViewProvider(NoopViewProvider());
}
</code></pre>

**Inheritance**

- [Object](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object-class.html)
- [ViewProvider](../package-fuchsia_modular_module/ViewProvider-class.md)
- NoopViewProvider






## Constructors

[NoopViewProvider](../package-fuchsia_modular_module/NoopViewProvider/NoopViewProvider.md) ()

   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [createView](../package-fuchsia_modular_module/NoopViewProvider/createView.md)([EventPair](../zircon/EventPair-class.md) token, [InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md) incomingServices, [InterfaceHandle](../package-fidl_fidl/InterfaceHandle-class.md) outgoingServices) [Future](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-async/Future-class.html)&lt;void>

   


##### [createViewWithViewRef](../package-fuchsia_modular_module/NoopViewProvider/createViewWithViewRef.md)([EventPair](../zircon/EventPair-class.md) token, dynamic viewRefControl, dynamic viewRef) [Future](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-async/Future-class.html)&lt;void>

   


##### [noSuchMethod](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [toString](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





