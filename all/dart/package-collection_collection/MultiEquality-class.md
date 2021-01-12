
# MultiEquality&lt;E> class

    *<Null safety>*

<p>Combines several equalities into a single equality.</p>
<p>Tries each equality in order, using <a href="../package-collection_collection/Equality/isValidKey.md">Equality.isValidKey</a>, and returns
the result of the first equality that applies to the argument or arguments.</p>
<p>For <code>equals</code>, the first equality that matches the first argument is used,
and if the second argument of <code>equals</code> is not valid for that equality,
it returns false.</p>
<p>Because the equalities are tried in order, they should generally work on
disjoint types. Otherwise the multi-equality may give inconsistent results
for <code>equals(e1, e2)</code> and <code>equals(e2, e1)</code>. This can happen if one equality
considers only <code>e1</code> a valid key, and not <code>e2</code>, but an equality which is
checked later, allows both.</p>


**Implemented types**

- [Equality](../package-collection_collection/Equality-class.md)&lt;E>





## Constructors

[MultiEquality](../package-collection_collection/MultiEquality/MultiEquality.md) (Iterable&lt;[Equality](../package-collection_collection/Equality-class.md)&lt;E>> equalities)

   
_const_ 


## Properties

##### [hashCode](../package-collection_collection/Equality/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/Equality/hashCode.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/Equality/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [equals](../package-collection_collection/MultiEquality/equals.md)(E e1, E e2) bool

Compare two elements for being equal. [...](../package-collection_collection/MultiEquality/equals.md)  
_override_

##### [hash](../package-collection_collection/MultiEquality/hash.md)(E e) int

Get a hashcode of an element. [...](../package-collection_collection/MultiEquality/hash.md)  
_override_

##### [isValidKey](../package-collection_collection/MultiEquality/isValidKey.md)(Object? o) bool

Test whether an object is a valid argument to <a href="../package-collection_collection/MultiEquality/equals.md">equals</a> and <a href="../package-collection_collection/MultiEquality/hash.md">hash</a>. [...](../package-collection_collection/MultiEquality/isValidKey.md)  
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





