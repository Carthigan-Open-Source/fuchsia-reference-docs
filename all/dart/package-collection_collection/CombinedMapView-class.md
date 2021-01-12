
# CombinedMapView&lt;K, V> class

    *<Null safety>*

<p>Returns a new map that represents maps flattened into a single map.</p>
<p>All methods and accessors treat the new map as-if it were a single
concatenated map, but the underlying implementation is based on lazily
accessing individual map instances. In the occasion where a key occurs in
multiple maps the first value is returned.</p>
<p>The resulting map has an index operator (<code>[]</code>) that is <code>O(maps)</code>, rather
than <code>O(1)</code>, and the map is unmodifiable, but underlying changes to these
maps are still accessible from the resulting map.</p>
<p>The <code>length</code> getter is <code>O(M)</code> where M is the total number of entries in
all maps, since it has to remove duplicate entries.</p>

**Inheritance**

- Object
- MapMixin&lt;K, V>
- MapBase&lt;K, V>
- UnmodifiableMapBase&lt;K, V>
- CombinedMapView






## Constructors

[CombinedMapView](../package-collection_collection/CombinedMapView/CombinedMapView.md) (Iterable&lt;Map&lt;K, V>> _maps)

Create a new combined view of multiple maps. [...](../package-collection_collection/CombinedMapView/CombinedMapView.md)  
 


## Properties

##### [entries](../package-collection_collection/CombinedMapView/entries.md) &#8594; Iterable&lt;MapEntry&lt;K, V>>

The map entries of <a href="../package-collection_collection/CombinedMapView-class.md">this</a>.   
_read-only, inherited_

##### [hashCode](../package-collection_collection/CombinedMapView/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/CombinedMapView/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/CombinedMapView/isEmpty.md) &#8594; bool

Returns true if there is no key/value pair in the map.   
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/CombinedMapView/isNotEmpty.md) &#8594; bool

Returns true if there is at least one key/value pair in the map.   
_read-only, inherited_

##### [keys](../package-collection_collection/CombinedMapView/keys.md) &#8594; Iterable&lt;K>

The keys of <a href="../package-collection_collection/CombinedMapView-class.md">this</a>. [...](../package-collection_collection/CombinedMapView/keys.md)  
_read-only, override_

##### [length](../package-collection_collection/CombinedMapView/length.md) &#8594; int

The number of key/value pairs in the map.   
_read-only, inherited_

##### [runtimeType](../package-collection_collection/CombinedMapView/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [values](../package-collection_collection/CombinedMapView/values.md) &#8594; Iterable&lt;V>

The values of <a href="../package-collection_collection/CombinedMapView-class.md">this</a>. [...](../package-collection_collection/CombinedMapView/values.md)  
_read-only, inherited_


## Methods

##### [addAll](../package-collection_collection/CombinedMapView/addAll.md)(Map&lt;K, V> other) void

This operation is not supported by an unmodifiable map.   
_inherited_

##### [addEntries](../package-collection_collection/CombinedMapView/addEntries.md)(Iterable&lt;MapEntry&lt;K, V>> entries) void

This operation is not supported by an unmodifiable map.   
_inherited_

##### [cast](../package-collection_collection/CombinedMapView/cast.md)&lt;RK, RV>() Map&lt;RK, RV>

Provides a view of this map as having <code>RK</code> keys and <code>RV</code> instances,
if necessary. [...](../package-collection_collection/CombinedMapView/cast.md)  
_inherited_

##### [clear](../package-collection_collection/CombinedMapView/clear.md)() void

This operation is not supported by an unmodifiable map.   
_inherited_

##### [containsKey](../package-collection_collection/CombinedMapView/containsKey.md)(Object? key) bool

Returns true if this map contains the given <code>key</code>. [...](../package-collection_collection/CombinedMapView/containsKey.md)  
_inherited_

##### [containsValue](../package-collection_collection/CombinedMapView/containsValue.md)(Object? value) bool

Returns true if this map contains the given <code>value</code>. [...](../package-collection_collection/CombinedMapView/containsValue.md)  
_inherited_

##### [forEach](../package-collection_collection/CombinedMapView/forEach.md)(void action(K key, V value)) void

Applies <code>f</code> to each key/value pair of the map. [...](../package-collection_collection/CombinedMapView/forEach.md)  
_inherited_

##### [map](../package-collection_collection/CombinedMapView/map.md)&lt;K2, V2>(MapEntry&lt;K2, V2> transform(K key, V value)) Map&lt;K2, V2>

Returns a new map where all entries of this map are transformed by
the given <code>f</code> function.   
_inherited_

##### [noSuchMethod](../package-collection_collection/CombinedMapView/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/CombinedMapView/noSuchMethod.md)  
_inherited_

##### [putIfAbsent](../package-collection_collection/CombinedMapView/putIfAbsent.md)(K key, V ifAbsent()) V

This operation is not supported by an unmodifiable map.   
_inherited_

##### [remove](../package-collection_collection/CombinedMapView/remove.md)(Object? key) V

This operation is not supported by an unmodifiable map.   
_inherited_

##### [removeWhere](../package-collection_collection/CombinedMapView/removeWhere.md)(bool test(K key, V value)) void

This operation is not supported by an unmodifiable map.   
_inherited_

##### [toString](../package-collection_collection/CombinedMapView/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [update](../package-collection_collection/CombinedMapView/update.md)(K key, V update(V value), {V ifAbsent()}) V

This operation is not supported by an unmodifiable map.   
_inherited_

##### [updateAll](../package-collection_collection/CombinedMapView/updateAll.md)(V update(K key, V value)) void

This operation is not supported by an unmodifiable map.   
_inherited_


## Operators

##### [operator ==](../package-collection_collection/CombinedMapView/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/CombinedMapView/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/CombinedMapView/operator_get.md)(Object? key) V?

Returns the value for the given <code>key</code> or null if <code>key</code> is not in the map. [...](../package-collection_collection/CombinedMapView/operator_get.md)  
_override_

##### [operator []=](../package-collection_collection/CombinedMapView/operator_put.md)(K key, V value) void

This operation is not supported by an unmodifiable map.   
_inherited_





