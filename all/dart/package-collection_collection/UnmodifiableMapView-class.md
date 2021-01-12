
# UnmodifiableMapView&lt;K, V> class

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L382)
    *<Null safety>*

<p>View of a <code>Map</code> that disallow modifying the map.</p>
<p>A wrapper around a <code>Map</code> that forwards all members to the map provided in
the constructor, except for operations that modify the map.
Modifying operations throw instead.</p>

**Inheritance**

- Object
- MapView&lt;K, V>
- UnmodifiableMapView






## Constructors

[UnmodifiableMapView](../package-collection_collection/UnmodifiableMapView/UnmodifiableMapView.md) (Map&lt;K, V> map)

   
 


## Properties

##### [entries](../package-collection_collection/UnmodifiableMapView/entries.md) &#8594; Iterable&lt;MapEntry&lt;K, V>>

The map entries of <a href="../package-collection_collection/UnmodifiableMapView-class.md">this</a>.   
_read-only, inherited_

##### [hashCode](../package-collection_collection/UnmodifiableMapView/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/UnmodifiableMapView/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/UnmodifiableMapView/isEmpty.md) &#8594; bool

Returns true if there is no key/value pair in the map.   
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/UnmodifiableMapView/isNotEmpty.md) &#8594; bool

Returns true if there is at least one key/value pair in the map.   
_read-only, inherited_

##### [keys](../package-collection_collection/UnmodifiableMapView/keys.md) &#8594; Iterable&lt;K>

The keys of <a href="../package-collection_collection/UnmodifiableMapView-class.md">this</a>. [...](../package-collection_collection/UnmodifiableMapView/keys.md)  
_read-only, inherited_

##### [length](../package-collection_collection/UnmodifiableMapView/length.md) &#8594; int

The number of key/value pairs in the map.   
_read-only, inherited_

##### [runtimeType](../package-collection_collection/UnmodifiableMapView/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [values](../package-collection_collection/UnmodifiableMapView/values.md) &#8594; Iterable&lt;V>

The values of <a href="../package-collection_collection/UnmodifiableMapView-class.md">this</a>. [...](../package-collection_collection/UnmodifiableMapView/values.md)  
_read-only, inherited_


## Methods

##### [addAll](../package-collection_collection/UnmodifiableMapView/addAll.md)(Map&lt;K, V> other) void

This operation is not supported by an unmodifiable map.   
_inherited_

##### [addEntries](../package-collection_collection/UnmodifiableMapView/addEntries.md)(Iterable&lt;MapEntry&lt;K, V>> entries) void

This operation is not supported by an unmodifiable map.   
_inherited_

##### [cast](../package-collection_collection/UnmodifiableMapView/cast.md)&lt;RK, RV>() Map&lt;RK, RV>

Provides a view of this map as having <code>RK</code> keys and <code>RV</code> instances,
if necessary. [...](../package-collection_collection/UnmodifiableMapView/cast.md)  
_override_

##### [clear](../package-collection_collection/UnmodifiableMapView/clear.md)() void

This operation is not supported by an unmodifiable map.   
_inherited_

##### [containsKey](../package-collection_collection/UnmodifiableMapView/containsKey.md)(Object? key) bool

Returns true if this map contains the given <code>key</code>. [...](../package-collection_collection/UnmodifiableMapView/containsKey.md)  
_inherited_

##### [containsValue](../package-collection_collection/UnmodifiableMapView/containsValue.md)(Object? value) bool

Returns true if this map contains the given <code>value</code>. [...](../package-collection_collection/UnmodifiableMapView/containsValue.md)  
_inherited_

##### [forEach](../package-collection_collection/UnmodifiableMapView/forEach.md)(void action(K key, V value)) void

Applies <code>f</code> to each key/value pair of the map. [...](../package-collection_collection/UnmodifiableMapView/forEach.md)  
_inherited_

##### [map](../package-collection_collection/UnmodifiableMapView/map.md)&lt;K2, V2>(MapEntry&lt;K2, V2> transform(K key, V value)) Map&lt;K2, V2>

Returns a new map where all entries of this map are transformed by
the given <code>f</code> function.   
_inherited_

##### [noSuchMethod](../package-collection_collection/UnmodifiableMapView/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/UnmodifiableMapView/noSuchMethod.md)  
_inherited_

##### [putIfAbsent](../package-collection_collection/UnmodifiableMapView/putIfAbsent.md)(K key, V ifAbsent()) V

This operation is not supported by an unmodifiable map.   
_inherited_

##### [remove](../package-collection_collection/UnmodifiableMapView/remove.md)(Object? key) V

This operation is not supported by an unmodifiable map.   
_inherited_

##### [removeWhere](../package-collection_collection/UnmodifiableMapView/removeWhere.md)(bool test(K key, V value)) void

This operation is not supported by an unmodifiable map.   
_inherited_

##### [toString](../package-collection_collection/UnmodifiableMapView/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [update](../package-collection_collection/UnmodifiableMapView/update.md)(K key, V update(V value), {V ifAbsent()}) V

This operation is not supported by an unmodifiable map.   
_inherited_

##### [updateAll](../package-collection_collection/UnmodifiableMapView/updateAll.md)(V update(K key, V value)) void

This operation is not supported by an unmodifiable map.   
_inherited_


## Operators

##### [operator ==](../package-collection_collection/UnmodifiableMapView/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/UnmodifiableMapView/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/UnmodifiableMapView/operator_get.md)(Object? key) V?

Returns the value for the given <code>key</code> or null if <code>key</code> is not in the map. [...](../package-collection_collection/UnmodifiableMapView/operator_get.md)  
_inherited_

##### [operator []=](../package-collection_collection/UnmodifiableMapView/operator_put.md)(K key, V value) void

This operation is not supported by an unmodifiable map.   
_inherited_





