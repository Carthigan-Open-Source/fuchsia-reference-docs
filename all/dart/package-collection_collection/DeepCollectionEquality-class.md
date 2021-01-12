
# DeepCollectionEquality class

    *<Null safety>*

<p>Deep equality on collections.</p>
<p>Recognizes lists, sets, iterables and maps and compares their elements using
deep equality as well.</p>
<p>Non-iterable/map objects are compared using a configurable base equality.</p>
<p>Works in one of two modes: ordered or unordered.</p>
<p>In ordered mode, lists and iterables are required to have equal elements
in the same order. In unordered mode, the order of elements in iterables
and lists are not important.</p>
<p>A list is only equal to another list, likewise for sets and maps. All other
iterables are compared as iterables only.</p>


**Implemented types**

- [Equality](../package-collection_collection/Equality-class.md)





## Constructors

[DeepCollectionEquality](../package-collection_collection/DeepCollectionEquality/DeepCollectionEquality.md) ([[Equality](../package-collection_collection/Equality-class.md) base = const DefaultEquality<Never>()])

   
_const_ 

[DeepCollectionEquality.unordered](../package-collection_collection/DeepCollectionEquality/DeepCollectionEquality.unordered.md) ([[Equality](../package-collection_collection/Equality-class.md) base = const DefaultEquality<Never>()])

Creates a deep equality on collections where the order of lists and
iterables are not considered important. That is, lists and iterables are
treated as unordered iterables.   
_const_ 


## Properties

##### [hashCode](../package-collection_collection/Equality/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/Equality/hashCode.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/Equality/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [equals](../package-collection_collection/DeepCollectionEquality/equals.md)(dynamic e1, dynamic e2) bool

Compare two elements for being equal. [...](../package-collection_collection/DeepCollectionEquality/equals.md)  
_override_

##### [hash](../package-collection_collection/DeepCollectionEquality/hash.md)(Object? o) int

Get a hashcode of an element. [...](../package-collection_collection/DeepCollectionEquality/hash.md)  
_override_

##### [isValidKey](../package-collection_collection/DeepCollectionEquality/isValidKey.md)(Object? o) bool

Test whether an object is a valid argument to <a href="../package-collection_collection/DeepCollectionEquality/equals.md">equals</a> and <a href="../package-collection_collection/DeepCollectionEquality/hash.md">hash</a>. [...](../package-collection_collection/DeepCollectionEquality/isValidKey.md)  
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





