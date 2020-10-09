
# Inspect class


<p><a href="../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> exposes a structured tree of internal component state.</p>
<p>The <a href="../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> object maintains a hierarchy of <a href="../package-fuchsia_inspect_inspect/Node-class.md">Node</a> objects whose data are
exposed for reading by specialized tools such as iquery.</p>
<p>The classes exposed by this library do not support reading.</p>


## Constructors

[Inspect](../package-fuchsia_inspect_inspect/Inspect/Inspect.md) ()

Returns a singleton <a href="../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> instance at root.inspect   
 _factory_

[Inspect.forTesting](../package-fuchsia_inspect_inspect/Inspect/Inspect.forTesting.md) ([FakeVmoHolder](../package-fuchsia_inspect_testing/FakeVmoHolder-class.md) vmo, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)

Returns a new <a href="../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> object at <name>.inspect backed by a fake VMO
intended for unit testing inspect integrations, so that they can run as
host tests.</name>   
 _factory_

[Inspect.named](../package-fuchsia_inspect_inspect/Inspect/Inspect.named.md) ([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)

Returns a new <a href="../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> object at <name>.inspect
If called multiple times with the same name within a process, a unique
number will be appended, though any existing file will be overwritten.</name> [...](../package-fuchsia_inspect_inspect/Inspect/Inspect.named.md)  
 _factory_


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [health](../package-fuchsia_inspect_inspect/Inspect/health.md) &#8594; HealthNode

The health <a href="../package-fuchsia_inspect_inspect/Node-class.md">Node</a> of this Inspect tree. [...](../package-fuchsia_inspect_inspect/Inspect/health.md)  
_read-only_

##### [root](../package-fuchsia_inspect_inspect/Inspect/root.md) &#8594; [Node](../package-fuchsia_inspect_inspect/Node-class.md)

The root <a href="../package-fuchsia_inspect_inspect/Node-class.md">Node</a> of this Inspect tree. [...](../package-fuchsia_inspect_inspect/Inspect/root.md)  
_read-only_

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


## Static Properties

##### [nameToInstanceCount](../package-fuchsia_inspect_inspect/Inspect/nameToInstanceCount.md) &#8596; [Map](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Map-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html), [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)>

Maps an inspect instance name to the number of instantiations
of that inspector. Used to deduplicate requests for
similarly named inspectors.   
_read / write_


## Static Methods

##### [configure](../package-fuchsia_inspect_inspect/Inspect/configure.md)({[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) vmoSizeBytes}) void

Optionally configure global settings for inspection. [...](../package-fuchsia_inspect_inspect/Inspect/configure.md)  


##### [onDemand](../package-fuchsia_inspect_inspect/Inspect/onDemand.md)([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name, OnDemandRootFn rootNodeCallback) void

Mounts an <a href="../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> file at <name>.inspect whose contents are
dynamically created by rootNodeCallback on each read.</name> [...](../package-fuchsia_inspect_inspect/Inspect/onDemand.md)  




