
# Node class


<p>A named node in the Inspect tree that can have <a href="../package-fuchsia_inspect_inspect/Node-class.md">Node</a>s and
properties under it.</p>


## Constructors

[Node.deleted](../package-fuchsia_inspect_inspect/Node/Node.deleted.md) ()

Creates a Node that never does anything. [...](../package-fuchsia_inspect_inspect/Node/Node.deleted.md)  
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_

##### [valid](../package-fuchsia_inspect_inspect/Node/valid.md) &#8594; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Returns true only if this node is present in underlying storage.   
_read-only_


## Methods

##### [boolProperty](../package-fuchsia_inspect_inspect/Node/boolProperty.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [BoolProperty](../package-fuchsia_inspect_inspect/BoolProperty-class.md)

Returns an <a href="../package-fuchsia_inspect_inspect/BoolProperty-class.md">BoolProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/boolProperty.md)  


##### [byteDataProperty](../package-fuchsia_inspect_inspect/Node/byteDataProperty.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [ByteDataProperty](../package-fuchsia_inspect_inspect/ByteDataProperty-class.md)

Returns a <a href="../package-fuchsia_inspect_inspect/ByteDataProperty-class.md">ByteDataProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/byteDataProperty.md)  


##### [child](../package-fuchsia_inspect_inspect/Node/child.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [Node](../package-fuchsia_inspect_inspect/Node-class.md)

Returns a child <a href="../package-fuchsia_inspect_inspect/Node-class.md">Node</a> with <code>name</code>. [...](../package-fuchsia_inspect_inspect/Node/child.md)  


##### [delete](../package-fuchsia_inspect_inspect/Node/delete.md)() void

Deletes this node and any children from underlying storage. [...](../package-fuchsia_inspect_inspect/Node/delete.md)  


##### [doubleProperty](../package-fuchsia_inspect_inspect/Node/doubleProperty.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [DoubleProperty](../package-fuchsia_inspect_inspect/DoubleProperty-class.md)

Returns a <a href="../package-fuchsia_inspect_inspect/DoubleProperty-class.md">DoubleProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/doubleProperty.md)  


##### [intProperty](../package-fuchsia_inspect_inspect/Node/intProperty.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [IntProperty](../package-fuchsia_inspect_inspect/IntProperty-class.md)

Returns an <a href="../package-fuchsia_inspect_inspect/IntProperty-class.md">IntProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/intProperty.md)  


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [stringProperty](../package-fuchsia_inspect_inspect/Node/stringProperty.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name) [StringProperty](../package-fuchsia_inspect_inspect/StringProperty-class.md)

Returns a <a href="../package-fuchsia_inspect_inspect/StringProperty-class.md">StringProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/stringProperty.md)  


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





