
# DelegatingMap&lt;K, V> class

    *<Null safety>*

<p>A <code>Map</code> that delegates all operations to a base map.</p>
<p>This class can be used to hide non-<code>Map</code> methods of an object that extends
<code>Map</code>, or it can be extended to add extra functionality on top of an
existing map object.</p>


**Implemented types**

- Map&lt;K, V>


**Implementers**

- [EqualityMap](../package-collection_collection/EqualityMap-class.md)



## Constructors

[DelegatingMap](../package-collection_collection/DelegatingMap/DelegatingMap.md) (Map&lt;K, V> base)

   
_const_ 


## Properties

##### [entries](../package-collection_collection/DelegatingMap/entries.md) &#8594; Iterable&lt;MapEntry&lt;K, V>>

The map entries of <a href="../package-collection_collection/DelegatingMap-class.md">this</a>.   
_read-only, override_

##### [hashCode](../package-collection_collection/DelegatingMap/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/DelegatingMap/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/DelegatingMap/isEmpty.md) &#8594; bool

Returns true if there is no key/value pair in the map.   
_read-only, override_

##### [isNotEmpty](../package-collection_collection/DelegatingMap/isNotEmpty.md) &#8594; bool

Returns true if there is at least one key/value pair in the map.   
_read-only, override_

##### [keys](../package-collection_collection/DelegatingMap/keys.md) &#8594; Iterable&lt;K>

The keys of <a href="../package-collection_collection/DelegatingMap-class.md">this</a>. [...](../package-collection_collection/DelegatingMap/keys.md)  
_read-only, override_

##### [length](../package-collection_collection/DelegatingMap/length.md) &#8594; int

The number of key/value pairs in the map.   
_read-only, override_

##### [runtimeType](../package-collection_collection/DelegatingMap/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [values](../package-collection_collection/DelegatingMap/values.md) &#8594; Iterable&lt;V>

The values of <a href="../package-collection_collection/DelegatingMap-class.md">this</a>. [...](../package-collection_collection/DelegatingMap/values.md)  
_read-only, override_


## Methods

##### [addAll](../package-collection_collection/DelegatingMap/addAll.md)(Map&lt;K, V> other) void

Adds all key/value pairs of <code>other</code> to this map. [...](../package-collection_collection/DelegatingMap/addAll.md)  
_override_

##### [addEntries](../package-collection_collection/DelegatingMap/addEntries.md)(Iterable&lt;MapEntry&lt;K, V>> entries) void

Adds all key/value pairs of <code>newEntries</code> to this map. [...](../package-collection_collection/DelegatingMap/addEntries.md)  
_override_

##### [cast](../package-collection_collection/DelegatingMap/cast.md)&lt;K2, V2>() Map&lt;K2, V2>

Provides a view of this map as having <code>RK</code> keys and <code>RV</code> instances,
if necessary. [...](../package-collection_collection/DelegatingMap/cast.md)  
_override_

##### [clear](../package-collection_collection/DelegatingMap/clear.md)() void

Removes all pairs from the map. [...](../package-collection_collection/DelegatingMap/clear.md)  
_override_

##### [containsKey](../package-collection_collection/DelegatingMap/containsKey.md)(Object? key) bool

Returns true if this map contains the given <code>key</code>. [...](../package-collection_collection/DelegatingMap/containsKey.md)  
_override_

##### [containsValue](../package-collection_collection/DelegatingMap/containsValue.md)(Object? value) bool

Returns true if this map contains the given <code>value</code>. [...](../package-collection_collection/DelegatingMap/containsValue.md)  
_override_

##### [forEach](../package-collection_collection/DelegatingMap/forEach.md)(void f(K, V)) void

Applies <code>f</code> to each key/value pair of the map. [...](../package-collection_collection/DelegatingMap/forEach.md)  
_override_

##### [map](../package-collection_collection/DelegatingMap/map.md)&lt;K2, V2>(MapEntry&lt;K2, V2> transform(K, V)) Map&lt;K2, V2>

Returns a new map where all entries of this map are transformed by
the given <code>f</code> function.   
_override_

##### [noSuchMethod](../package-collection_collection/DelegatingMap/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/DelegatingMap/noSuchMethod.md)  
_inherited_

##### [putIfAbsent](../package-collection_collection/DelegatingMap/putIfAbsent.md)(K key, V ifAbsent()) V

Look up the value of <code>key</code>, or add a new value if it isn't there. [...](../package-collection_collection/DelegatingMap/putIfAbsent.md)  
_override_

##### [remove](../package-collection_collection/DelegatingMap/remove.md)(Object? key) V?

Removes <code>key</code> and its associated value, if present, from the map. [...](../package-collection_collection/DelegatingMap/remove.md)  
_override_

##### [removeWhere](../package-collection_collection/DelegatingMap/removeWhere.md)(bool test(K, V)) void

Removes all entries of this map that satisfy the given <code>predicate</code>.   
_override_

##### [~~retype~~](../package-collection_collection/DelegatingMap/retype.md)&lt;K2, V2>() Map&lt;K2, V2>

   


##### [toString](../package-collection_collection/DelegatingMap/toString.md)() String

Returns a string representation of this object.   
_override_

##### [update](../package-collection_collection/DelegatingMap/update.md)(K key, V update(V), {V ifAbsent()}) V

Updates the value for the provided <code>key</code>. [...](../package-collection_collection/DelegatingMap/update.md)  
_override_

##### [updateAll](../package-collection_collection/DelegatingMap/updateAll.md)(V update(K, V)) void

Updates all values. [...](../package-collection_collection/DelegatingMap/updateAll.md)  
_override_


## Operators

##### [operator ==](../package-collection_collection/DelegatingMap/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/DelegatingMap/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/DelegatingMap/operator_get.md)(Object? key) V?

Returns the value for the given <code>key</code> or null if <code>key</code> is not in the map. [...](../package-collection_collection/DelegatingMap/operator_get.md)  
_override_

##### [operator []=](../package-collection_collection/DelegatingMap/operator_put.md)(K key, V value) void

Associates the <code>key</code> with the given <code>value</code>. [...](../package-collection_collection/DelegatingMap/operator_put.md)  
_override_



## Static Methods

##### [~~typed~~](../package-collection_collection/DelegatingMap/typed.md)&lt;K, V>(Map base) Map&lt;K, V>

Creates a wrapper that asserts the types of keys and values in <code>base</code>. [...](../package-collection_collection/DelegatingMap/typed.md)  
_@Deprecated(&#39;Use map.cast&lt;K, V&gt; instead.&#39;)_



