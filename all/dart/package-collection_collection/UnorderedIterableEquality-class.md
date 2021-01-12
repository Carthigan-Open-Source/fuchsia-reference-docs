
# UnorderedIterableEquality&lt;E> class

    *<Null safety>*

<p>Equality of the elements of two iterables without considering order.</p>
<p>Two iterables are considered equal if they have the same number of elements,
and the elements of one set can be paired with the elements
of the other iterable, so that each pair are equal.</p>


## Constructors

[UnorderedIterableEquality](../package-collection_collection/UnorderedIterableEquality/UnorderedIterableEquality.md) ([[Equality](../package-collection_collection/Equality-class.md)&lt;E> elementEquality = const DefaultEquality<Never>()])

   
_const_ 


## Properties

##### [hashCode](../package-collection_collection/Equality/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/Equality/hashCode.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/Equality/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [equals](../package-collection_collection/UnorderedIterableEquality/equals.md)(Iterable&lt;E>? elements1, Iterable&lt;E>? elements2) bool

Compare two elements for being equal. [...](../package-collection_collection/UnorderedIterableEquality/equals.md)  
_inherited_

##### [hash](../package-collection_collection/UnorderedIterableEquality/hash.md)(Iterable&lt;E>? elements) int

Get a hashcode of an element. [...](../package-collection_collection/UnorderedIterableEquality/hash.md)  
_inherited_

##### [isValidKey](../package-collection_collection/UnorderedIterableEquality/isValidKey.md)(Object? o) bool

Test whether an object is a valid argument to <a href="../package-collection_collection/UnorderedIterableEquality/equals.md">equals</a> and <a href="../package-collection_collection/UnorderedIterableEquality/hash.md">hash</a>. [...](../package-collection_collection/UnorderedIterableEquality/isValidKey.md)  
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





