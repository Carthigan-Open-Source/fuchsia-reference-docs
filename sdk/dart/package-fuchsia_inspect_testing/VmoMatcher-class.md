
# VmoMatcher class


<p>A matcher for testing the structure of Inspect data written to a VMO.</p>
<p>This matcher aggregates errors from attempting to access or match
values stored in the VMO. The set of aggregated errors may be taken
and reset using the |errors| getter for the purposes of unit testing an
Inspect hierarchy.</p>
<p>Note that this class is not optimized for efficiency, and should only
be used in tests.</p>


## Constructors

[VmoMatcher](../package-fuchsia_inspect_testing/VmoMatcher/VmoMatcher.md) (VmoHolder _holder)

Create a new matcher that matches against the given VmoHolder.   
 


## Properties

##### [errors](../package-fuchsia_inspect_testing/VmoMatcher/errors.md) &#8594; [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)>

Gets the list of errors.   
_read-only_

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [node](../package-fuchsia_inspect_testing/VmoMatcher/node.md)() [NodeMatcher](../package-fuchsia_inspect_testing/NodeMatcher-class.md)

Retrieve the root node matcher, which can be used to match against
nested properties and children.   


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [resetErrors](../package-fuchsia_inspect_testing/VmoMatcher/resetErrors.md)() void

Resets the recorded errors from this VmoMatcher.   


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





