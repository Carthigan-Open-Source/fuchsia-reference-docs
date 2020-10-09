
# NodeMatcher class


<p>Matcher for a particular Node in the VMO.</p>
<p>NodeMatchers may be valid or invalid. A valid NodeMatcher refers to
an actual node stored in the VMO, while an invalid NodeMatcher represents
a node that could not be found. The creation of an invalid NodeMatcher
records an error in the top-level matcher, and operations on it have
no effect.</p>



## Properties

##### [errors](../package-fuchsia_inspect_testing/NodeMatcher/errors.md) &#8594; [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)>

Gets the list of errors.   
_read-only_

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [at](../package-fuchsia_inspect_testing/NodeMatcher/at.md)([List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)> path) [NodeMatcher](../package-fuchsia_inspect_testing/NodeMatcher-class.md)

Get a NodeMatcher for the node at the given path below this one. [...](../package-fuchsia_inspect_testing/NodeMatcher/at.md)  


##### [missingChild](../package-fuchsia_inspect_testing/NodeMatcher/missingChild.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) void

Asserts that this Node does not have the named child.   


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [property](../package-fuchsia_inspect_testing/NodeMatcher/property.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [PropertyMatcher](../package-fuchsia_inspect_testing/PropertyMatcher-class.md)

Get a PropertyMatcher for a property on this node. [...](../package-fuchsia_inspect_testing/NodeMatcher/property.md)  


##### [propertyEquals](../package-fuchsia_inspect_testing/NodeMatcher/propertyEquals.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name, dynamic val) [PropertyMatcher](../package-fuchsia_inspect_testing/PropertyMatcher-class.md)

Checks that a property of this node equals the given value.   


##### [propertyNotEquals](../package-fuchsia_inspect_testing/NodeMatcher/propertyNotEquals.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name, dynamic val) [PropertyMatcher](../package-fuchsia_inspect_testing/PropertyMatcher-class.md)

Checks that a property of this node exists but does not equal the given value.   


##### [resetErrors](../package-fuchsia_inspect_testing/NodeMatcher/resetErrors.md)() void

Resets the recorded errors from the parent matcher.   


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





