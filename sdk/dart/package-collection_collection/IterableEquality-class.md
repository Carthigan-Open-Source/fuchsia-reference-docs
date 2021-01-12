
# IterableEquality&lt;E> class

    *<Null safety>*

<p>Equality on iterables.</p>
<p>Two iterables are equal if they have the same elements in the same order.</p>
<p>The <a href="../package-collection_collection/IterableEquality/equals.md">equals</a> and <a href="../package-collection_collection/IterableEquality/hash.md">hash</a> methods accepts <code>null</code> values,
even if the <a href="../package-collection_collection/IterableEquality/isValidKey.md">isValidKey</a> returns <code>false</code> for <code>null</code>.
The <a href="../package-collection_collection/IterableEquality/hash.md">hash</a> of <code>null</code> is <code>null.hashCode</code>.</p>


**Implemented types**

- [Equality](../package-collection_collection/Equality-class.md)&lt;Iterable&lt;E>>





## Constructors

[IterableEquality](../package-collection_collection/IterableEquality/IterableEquality.md) ([[Equality](../package-collection_collection/Equality-class.md)&lt;E> elementEquality = const DefaultEquality<Never>()])

   
_const_ 


## Properties

##### [hashCode](../package-collection_collection/Equality/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/Equality/hashCode.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/Equality/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [equals](../package-collection_collection/IterableEquality/equals.md)(Iterable&lt;E>? elements1, Iterable&lt;E>? elements2) bool

Compare two elements for being equal. [...](../package-collection_collection/IterableEquality/equals.md)  
_override_

##### [hash](../package-collection_collection/IterableEquality/hash.md)(Iterable&lt;E>? elements) int

Get a hashcode of an element. [...](../package-collection_collection/IterableEquality/hash.md)  
_override_

##### [isValidKey](../package-collection_collection/IterableEquality/isValidKey.md)(Object? o) bool

Test whether an object is a valid argument to <a href="../package-collection_collection/IterableEquality/equals.md">equals</a> and <a href="../package-collection_collection/IterableEquality/hash.md">hash</a>. [...](../package-collection_collection/IterableEquality/isValidKey.md)  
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





