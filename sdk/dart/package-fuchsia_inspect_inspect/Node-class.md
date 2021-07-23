


# Node class






    *[<Null safety>](https://dart.dev/null-safety)*



<p>A named node in the Inspect tree that can have <a href="../package-fuchsia_inspect_inspect/Node-class.md">Node</a>s and
properties under it.</p>



## Constructors

[Node.deleted](../package-fuchsia_inspect_inspect/Node/Node.deleted.md) ()

Creates a Node that never does anything. [...](../package-fuchsia_inspect_inspect/Node/Node.deleted.md)   


## Properties

##### [hashCode](../package-fuchsia_inspect_inspect/Node/hashCode.md) &#8594; int



The hash code for this object. [...](../package-fuchsia_inspect_inspect/Node/hashCode.md)  
_read-only, inherited_



##### [runtimeType](../package-fuchsia_inspect_inspect/Node/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.   
_read-only, inherited_



##### [valid](../package-fuchsia_inspect_inspect/Node/valid.md) &#8594; bool



Returns true only if this node is present in underlying storage.   
_read-only_




## Methods

##### [boolProperty](../package-fuchsia_inspect_inspect/Node/boolProperty.md)(String name) [BoolProperty](../package-fuchsia_inspect_inspect/BoolProperty-class.md)?



Returns an <a href="../package-fuchsia_inspect_inspect/BoolProperty-class.md">BoolProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/boolProperty.md)  




##### [byteDataProperty](../package-fuchsia_inspect_inspect/Node/byteDataProperty.md)(String name) [ByteDataProperty](../package-fuchsia_inspect_inspect/ByteDataProperty-class.md)?



Returns a <a href="../package-fuchsia_inspect_inspect/ByteDataProperty-class.md">ByteDataProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/byteDataProperty.md)  




##### [child](../package-fuchsia_inspect_inspect/Node/child.md)(String name) [Node](../package-fuchsia_inspect_inspect/Node-class.md)?



Returns a child <a href="../package-fuchsia_inspect_inspect/Node-class.md">Node</a> with <code>name</code>. [...](../package-fuchsia_inspect_inspect/Node/child.md)  




##### [delete](../package-fuchsia_inspect_inspect/Node/delete.md)() void



Deletes this node and any children from underlying storage. [...](../package-fuchsia_inspect_inspect/Node/delete.md)  




##### [doubleProperty](../package-fuchsia_inspect_inspect/Node/doubleProperty.md)(String name) [DoubleProperty](../package-fuchsia_inspect_inspect/DoubleProperty-class.md)?



Returns a <a href="../package-fuchsia_inspect_inspect/DoubleProperty-class.md">DoubleProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/doubleProperty.md)  




##### [intProperty](../package-fuchsia_inspect_inspect/Node/intProperty.md)(String name) [IntProperty](../package-fuchsia_inspect_inspect/IntProperty-class.md)?



Returns an <a href="../package-fuchsia_inspect_inspect/IntProperty-class.md">IntProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/intProperty.md)  




##### [noSuchMethod](../package-fuchsia_inspect_inspect/Node/noSuchMethod.md)(Invocation invocation) dynamic



Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_inspect_inspect/Node/noSuchMethod.md)  
_inherited_



##### [stringProperty](../package-fuchsia_inspect_inspect/Node/stringProperty.md)(String name) [StringProperty](../package-fuchsia_inspect_inspect/StringProperty-class.md)?



Returns a <a href="../package-fuchsia_inspect_inspect/StringProperty-class.md">StringProperty</a> with <code>name</code> on this node. [...](../package-fuchsia_inspect_inspect/Node/stringProperty.md)  




##### [toString](../package-fuchsia_inspect_inspect/Node/toString.md)() String



A string representation of this object. [...](../package-fuchsia_inspect_inspect/Node/toString.md)  
_inherited_




## Operators

##### [operator ==](../package-fuchsia_inspect_inspect/Node/operator_equals.md)(Object other) bool



The equality operator. [...](../package-fuchsia_inspect_inspect/Node/operator_equals.md)  
_inherited_











