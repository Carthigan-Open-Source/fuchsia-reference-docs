
# UnmodifiableMapMixin&lt;K, V> class

    *<Null safety>*

<p>Mixin class that implements a throwing version of all map operations that
change the Map.</p>


**Implemented types**

- Map&lt;K, V>





## Constructors

[UnmodifiableMapMixin](../package-collection_collection/UnmodifiableMapMixin/UnmodifiableMapMixin.md) ()

   
 


## Properties

##### [entries](../package-collection_collection/UnmodifiableMapMixin/entries.md) &#8594; Iterable&lt;MapEntry&lt;K, V>>

The map entries of <a href="../package-collection_collection/UnmodifiableMapMixin-class.md">this</a>.   
_read-only, inherited_

##### [first](../package-collection_collection/UnmodifiableMapMixin/first.md) &#8592; dynamic

Throws an <code>UnsupportedError</code>;
operations that change the map are disallowed.   
_write-only_

##### [hashCode](../package-collection_collection/UnmodifiableMapMixin/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/UnmodifiableMapMixin/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/UnmodifiableMapMixin/isEmpty.md) &#8594; bool

Returns true if there is no key/value pair in the map.   
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/UnmodifiableMapMixin/isNotEmpty.md) &#8594; bool

Returns true if there is at least one key/value pair in the map.   
_read-only, inherited_

##### [keys](../package-collection_collection/UnmodifiableMapMixin/keys.md) &#8594; Iterable&lt;K>

The keys of <a href="../package-collection_collection/UnmodifiableMapMixin-class.md">this</a>. [...](../package-collection_collection/UnmodifiableMapMixin/keys.md)  
_read-only, inherited_

##### [last](../package-collection_collection/UnmodifiableMapMixin/last.md) &#8592; dynamic

Throws an <code>UnsupportedError</code>;
operations that change the map are disallowed.   
_write-only_

##### [length](../package-collection_collection/UnmodifiableMapMixin/length.md) &#8594; int

The number of key/value pairs in the map.   
_read-only, inherited_

##### [runtimeType](../package-collection_collection/UnmodifiableMapMixin/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [values](../package-collection_collection/UnmodifiableMapMixin/values.md) &#8594; Iterable&lt;V>

The values of <a href="../package-collection_collection/UnmodifiableMapMixin-class.md">this</a>. [...](../package-collection_collection/UnmodifiableMapMixin/values.md)  
_read-only, inherited_


## Methods

##### [addAll](../package-collection_collection/UnmodifiableMapMixin/addAll.md)(Map&lt;K, V> other) void

Throws an <code>UnsupportedError</code>;
operations that change the map are disallowed.   
_override_

##### [addEntries](../package-collection_collection/UnmodifiableMapMixin/addEntries.md)(Iterable&lt;MapEntry&lt;K, V>> newEntries) void

Adds all key/value pairs of <code>newEntries</code> to this map. [...](../package-collection_collection/UnmodifiableMapMixin/addEntries.md)  
_inherited_

##### [cast](../package-collection_collection/UnmodifiableMapMixin/cast.md)&lt;RK, RV>() Map&lt;RK, RV>

Provides a view of this map as having <code>RK</code> keys and <code>RV</code> instances,
if necessary. [...](../package-collection_collection/UnmodifiableMapMixin/cast.md)  
_inherited_

##### [clear](../package-collection_collection/UnmodifiableMapMixin/clear.md)() void

Throws an <code>UnsupportedError</code>;
operations that change the map are disallowed.   
_override_

##### [containsKey](../package-collection_collection/UnmodifiableMapMixin/containsKey.md)(Object? key) bool

Returns true if this map contains the given <code>key</code>. [...](../package-collection_collection/UnmodifiableMapMixin/containsKey.md)  
_inherited_

##### [containsValue](../package-collection_collection/UnmodifiableMapMixin/containsValue.md)(Object? value) bool

Returns true if this map contains the given <code>value</code>. [...](../package-collection_collection/UnmodifiableMapMixin/containsValue.md)  
_inherited_

##### [forEach](../package-collection_collection/UnmodifiableMapMixin/forEach.md)(void f(K key, V value)) void

Applies <code>f</code> to each key/value pair of the map. [...](../package-collection_collection/UnmodifiableMapMixin/forEach.md)  
_inherited_

##### [map](../package-collection_collection/UnmodifiableMapMixin/map.md)&lt;K2, V2>(MapEntry&lt;K2, V2> f(K key, V value)) Map&lt;K2, V2>

Returns a new map where all entries of this map are transformed by
the given <code>f</code> function.   
_inherited_

##### [noSuchMethod](../package-collection_collection/UnmodifiableMapMixin/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/UnmodifiableMapMixin/noSuchMethod.md)  
_inherited_

##### [putIfAbsent](../package-collection_collection/UnmodifiableMapMixin/putIfAbsent.md)(K key, V ifAbsent()) V

Throws an <code>UnsupportedError</code>;
operations that change the map are disallowed.   
_override_

##### [remove](../package-collection_collection/UnmodifiableMapMixin/remove.md)(Object? key) V

Throws an <code>UnsupportedError</code>;
operations that change the map are disallowed.   
_override_

##### [removeWhere](../package-collection_collection/UnmodifiableMapMixin/removeWhere.md)(bool predicate(K key, V value)) void

Removes all entries of this map that satisfy the given <code>predicate</code>.   
_inherited_

##### [toString](../package-collection_collection/UnmodifiableMapMixin/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [update](../package-collection_collection/UnmodifiableMapMixin/update.md)(K key, V update(V value), {V ifAbsent()}) V

Updates the value for the provided <code>key</code>. [...](../package-collection_collection/UnmodifiableMapMixin/update.md)  
_inherited_

##### [updateAll](../package-collection_collection/UnmodifiableMapMixin/updateAll.md)(V update(K key, V value)) void

Updates all values. [...](../package-collection_collection/UnmodifiableMapMixin/updateAll.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/UnmodifiableMapMixin/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/UnmodifiableMapMixin/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/UnmodifiableMapMixin/operator_get.md)(Object? key) V?

Returns the value for the given <code>key</code> or null if <code>key</code> is not in the map. [...](../package-collection_collection/UnmodifiableMapMixin/operator_get.md)  
_inherited_

##### [operator []=](../package-collection_collection/UnmodifiableMapMixin/operator_put.md)(K key, V value) void

Throws an <code>UnsupportedError</code>;
operations that change the map are disallowed.   
_override_





