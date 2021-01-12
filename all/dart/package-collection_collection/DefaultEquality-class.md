
# DefaultEquality&lt;E> class

    *<Null safety>*

<p>Equality of objects that compares only the natural equality of the objects.</p>
<p>This equality uses the objects' own <code>Object.==</code> and <code>Object.hashCode</code> for
the equality.</p>
<p>Note that <a href="../package-collection_collection/DefaultEquality/equals.md">equals</a> and <a href="../package-collection_collection/DefaultEquality/hash.md">hash</a> take <code>Object</code>s rather than <code>E</code>s. This allows
<code>E</code> to be inferred as <code>Null</code> in const contexts where <code>E</code> wouldn't be a
compile-time constant, while still allowing the class to be used at runtime.</p>


**Implemented types**

- [Equality](../package-collection_collection/Equality-class.md)&lt;E>





## Constructors

[DefaultEquality](../package-collection_collection/DefaultEquality/DefaultEquality.md) ()

   
_const_ 


## Properties

##### [hashCode](../package-collection_collection/Equality/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/Equality/hashCode.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/Equality/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [equals](../package-collection_collection/DefaultEquality/equals.md)(Object? e1, Object? e2) bool

Compare two elements for being equal. [...](../package-collection_collection/DefaultEquality/equals.md)  
_override_

##### [hash](../package-collection_collection/DefaultEquality/hash.md)(Object? e) int

Get a hashcode of an element. [...](../package-collection_collection/DefaultEquality/hash.md)  
_override_

##### [isValidKey](../package-collection_collection/DefaultEquality/isValidKey.md)(Object? o) bool

Test whether an object is a valid argument to <a href="../package-collection_collection/DefaultEquality/equals.md">equals</a> and <a href="../package-collection_collection/DefaultEquality/hash.md">hash</a>. [...](../package-collection_collection/DefaultEquality/isValidKey.md)  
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





