
# CanonicalizedMap&lt;C, K, V> class

    *<Null safety>*

<p>A map whose keys are converted to canonical values of type <code>C</code>.</p>
<p>This is useful for using case-insensitive String keys, for example. It's
more efficient than a <code>LinkedHashMap</code> with a custom equality operator
because it only canonicalizes each key once, rather than doing so for each
comparison.</p>


**Implemented types**

- Map&lt;K, V>





## Constructors

[CanonicalizedMap](../package-collection_collection/CanonicalizedMap/CanonicalizedMap.md) (C canonicalize(K key), {bool isValidKey(K key)})

Creates an empty canonicalized map. [...](../package-collection_collection/CanonicalizedMap/CanonicalizedMap.md)  
 

[CanonicalizedMap.from](../package-collection_collection/CanonicalizedMap/CanonicalizedMap.from.md) (Map&lt;K, V> other, C canonicalize(K key), {bool isValidKey(K key)})

Creates a canonicalized map that is initialized with the key/value pairs
of <code>other</code>. [...](../package-collection_collection/CanonicalizedMap/CanonicalizedMap.from.md)  
 


## Properties

##### [entries](../package-collection_collection/CanonicalizedMap/entries.md) &#8594; Iterable&lt;MapEntry&lt;K, V>>

The map entries of <a href="../package-collection_collection/CanonicalizedMap-class.md">this</a>.   
_read-only, override_

##### [hashCode](../package-collection_collection/CanonicalizedMap/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/CanonicalizedMap/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/CanonicalizedMap/isEmpty.md) &#8594; bool

Returns true if there is no key/value pair in the map.   
_read-only, override_

##### [isNotEmpty](../package-collection_collection/CanonicalizedMap/isNotEmpty.md) &#8594; bool

Returns true if there is at least one key/value pair in the map.   
_read-only, override_

##### [keys](../package-collection_collection/CanonicalizedMap/keys.md) &#8594; Iterable&lt;K>

The keys of <a href="../package-collection_collection/CanonicalizedMap-class.md">this</a>. [...](../package-collection_collection/CanonicalizedMap/keys.md)  
_read-only, override_

##### [length](../package-collection_collection/CanonicalizedMap/length.md) &#8594; int

The number of key/value pairs in the map.   
_read-only, override_

##### [runtimeType](../package-collection_collection/CanonicalizedMap/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [values](../package-collection_collection/CanonicalizedMap/values.md) &#8594; Iterable&lt;V>

The values of <a href="../package-collection_collection/CanonicalizedMap-class.md">this</a>. [...](../package-collection_collection/CanonicalizedMap/values.md)  
_read-only, override_


## Methods

##### [addAll](../package-collection_collection/CanonicalizedMap/addAll.md)(Map&lt;K, V> other) void

Adds all key/value pairs of <code>other</code> to this map. [...](../package-collection_collection/CanonicalizedMap/addAll.md)  
_override_

##### [addEntries](../package-collection_collection/CanonicalizedMap/addEntries.md)(Iterable&lt;MapEntry&lt;K, V>> entries) void

Adds all key/value pairs of <code>newEntries</code> to this map. [...](../package-collection_collection/CanonicalizedMap/addEntries.md)  
_override_

##### [cast](../package-collection_collection/CanonicalizedMap/cast.md)&lt;K2, V2>() Map&lt;K2, V2>

Provides a view of this map as having <code>RK</code> keys and <code>RV</code> instances,
if necessary. [...](../package-collection_collection/CanonicalizedMap/cast.md)  
_override_

##### [clear](../package-collection_collection/CanonicalizedMap/clear.md)() void

Removes all pairs from the map. [...](../package-collection_collection/CanonicalizedMap/clear.md)  
_override_

##### [containsKey](../package-collection_collection/CanonicalizedMap/containsKey.md)(Object? key) bool

Returns true if this map contains the given <code>key</code>. [...](../package-collection_collection/CanonicalizedMap/containsKey.md)  
_override_

##### [containsValue](../package-collection_collection/CanonicalizedMap/containsValue.md)(Object? value) bool

Returns true if this map contains the given <code>value</code>. [...](../package-collection_collection/CanonicalizedMap/containsValue.md)  
_override_

##### [forEach](../package-collection_collection/CanonicalizedMap/forEach.md)(void f(K, V)) void

Applies <code>f</code> to each key/value pair of the map. [...](../package-collection_collection/CanonicalizedMap/forEach.md)  
_override_

##### [map](../package-collection_collection/CanonicalizedMap/map.md)&lt;K2, V2>(MapEntry&lt;K2, V2> transform(K, V)) Map&lt;K2, V2>

Returns a new map where all entries of this map are transformed by
the given <code>f</code> function.   
_override_

##### [noSuchMethod](../package-collection_collection/CanonicalizedMap/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/CanonicalizedMap/noSuchMethod.md)  
_inherited_

##### [putIfAbsent](../package-collection_collection/CanonicalizedMap/putIfAbsent.md)(K key, V ifAbsent()) V

Look up the value of <code>key</code>, or add a new value if it isn't there. [...](../package-collection_collection/CanonicalizedMap/putIfAbsent.md)  
_override_

##### [remove](../package-collection_collection/CanonicalizedMap/remove.md)(Object? key) V?

Removes <code>key</code> and its associated value, if present, from the map. [...](../package-collection_collection/CanonicalizedMap/remove.md)  
_override_

##### [removeWhere](../package-collection_collection/CanonicalizedMap/removeWhere.md)(bool test(K key, V value)) void

Removes all entries of this map that satisfy the given <code>predicate</code>.   
_override_

##### [~~retype~~](../package-collection_collection/CanonicalizedMap/retype.md)&lt;K2, V2>() Map&lt;K2, V2>

   


##### [toString](../package-collection_collection/CanonicalizedMap/toString.md)() String

Returns a string representation of this object.   
_override_

##### [update](../package-collection_collection/CanonicalizedMap/update.md)(K key, V update(V), {V ifAbsent()}) V

Updates the value for the provided <code>key</code>. [...](../package-collection_collection/CanonicalizedMap/update.md)  
_override_

##### [updateAll](../package-collection_collection/CanonicalizedMap/updateAll.md)(V update(K key, V value)) void

Updates all values. [...](../package-collection_collection/CanonicalizedMap/updateAll.md)  
_override_


## Operators

##### [operator ==](../package-collection_collection/CanonicalizedMap/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/CanonicalizedMap/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/CanonicalizedMap/operator_get.md)(Object? key) V?

Returns the value for the given <code>key</code> or null if <code>key</code> is not in the map. [...](../package-collection_collection/CanonicalizedMap/operator_get.md)  
_override_

##### [operator []=](../package-collection_collection/CanonicalizedMap/operator_put.md)(K key, V value) void

Associates the <code>key</code> with the given <code>value</code>. [...](../package-collection_collection/CanonicalizedMap/operator_put.md)  
_override_





