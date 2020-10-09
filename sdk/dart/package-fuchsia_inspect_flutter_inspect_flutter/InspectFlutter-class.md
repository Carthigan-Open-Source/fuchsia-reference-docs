
# InspectFlutter class


<p>This class provides methods to convert from Flutter DiagnosticsNodes to
Inspect format nodes.</p>


## Constructors

[InspectFlutter](../package-fuchsia_inspect_flutter_inspect_flutter/InspectFlutter/InspectFlutter.md) ()

   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_



## Static Methods

##### [exposeDiagnosticsTree](../package-fuchsia_inspect_flutter_inspect_flutter/InspectFlutter/exposeDiagnosticsTree.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) void

Mounts an <a href="../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> file at name.inspect to the hub that exposes the root
diagnostic hierarchy for this component.   


##### [inspectFromDiagnostic](../package-fuchsia_inspect_flutter_inspect_flutter/InspectFlutter/inspectFromDiagnostic.md)(dynamic diagnostics, [Node](../package-fuchsia_inspect_inspect/Node-class.md) parent) void

Converts an diagnostics tree into a Node tree
Creates a Node with Inspect data based on what
information was in the DiagnosticsNode and attaches
it to the parent   
_@visibleForTesting_



