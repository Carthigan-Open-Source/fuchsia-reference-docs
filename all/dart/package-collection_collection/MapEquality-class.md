
# MapEquality&lt;K, V> class

    *<Null safety>*

<p>Equality on maps.</p>
<p>Two maps are equal if they have the same number of entries, and if the
entries of the two maps are pairwise equal on both key and value.</p>
<p>The <a href="../package-collection_collection/MapEquality/equals.md">equals</a> and <a href="../package-collection_collection/MapEquality/hash.md">hash</a> methods accepts <code>null</code> values,
even if the <a href="../package-collection_collection/MapEquality/isValidKey.md">isValidKey</a> returns <code>false</code> for <code>null</code>.
The <a href="../package-collection_collection/MapEquality/hash.md">hash</a> of <code>null</code> is <code>null.hashCode</code>.</p>


**Implemented types**

- [Equality](../package-collection_collection/Equality-class.md)&lt;Map&lt;K, V>>





## Constructors

[MapEquality](../package-collection_collection/MapEquality/MapEquality.md) ({[Equality](../package-collection_collection/Equality-class.md)&lt;K> keys: const DefaultEquality<Never>(), [Equality](../package-collection_collection/Equality-class.md)&lt;V> values: const DefaultEquality<Never>()})

   
_const_ 


## Properties

##### [hashCode](../package-collection_collection/Equality/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/Equality/hashCode.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/Equality/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [equals](../package-collection_collection/MapEquality/equals.md)(Map&lt;K, V>? map1, Map&lt;K, V>? map2) bool

Compare two elements for being equal. [...](../package-collection_collection/MapEquality/equals.md)  
_override_

##### [hash](../package-collection_collection/MapEquality/hash.md)(Map&lt;K, V>? map) int

Get a hashcode of an element. [...](../package-collection_collection/MapEquality/hash.md)  
_override_

##### [isValidKey](../package-collection_collection/MapEquality/isValidKey.md)(Object? o) bool

Test whether an object is a valid argument to <a href="../package-collection_collection/MapEquality/equals.md">equals</a> and <a href="../package-collection_collection/MapEquality/hash.md">hash</a>. [...](../package-collection_collection/MapEquality/isValidKey.md)  
_override_

##### [noSuchMethod](../package-collection_collection/Equality/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/Equality/noSuchMethod.md)  
_inherited_

##### [toString](../package-collection_collection/Equality/toString.md)() String

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](../package-collection_collection/Equality/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/Equality/operator_equals.md)  
_inherited_





