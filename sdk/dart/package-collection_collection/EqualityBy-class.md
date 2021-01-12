
# EqualityBy&lt;E, F> class

    *<Null safety>*

<p>Equality of objects based on derived values.</p>
<p>For example, given the class:</p>
<pre class="language-dart"><code class="language-dart">abstract class Employee {
  int get employmentId;
}
</code></pre>
<p>The following <a href="../package-collection_collection/Equality-class.md">Equality</a> considers employees with the same IDs to be equal:</p>
<pre class="language-dart"><code class="language-dart">EqualityBy((Employee e) =&gt; e.employmentId);
</code></pre>
<p>It's also possible to pass an additional equality instance that should be
used to compare the value itself.</p>


**Implemented types**

- [Equality](../package-collection_collection/Equality-class.md)&lt;E>





## Constructors

[EqualityBy](../package-collection_collection/EqualityBy/EqualityBy.md) (F comparisonKey(E), [[Equality](../package-collection_collection/Equality-class.md)&lt;F> inner = const DefaultEquality<Never>()])

   
 


## Properties

##### [hashCode](../package-collection_collection/Equality/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/Equality/hashCode.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/Equality/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [equals](../package-collection_collection/EqualityBy/equals.md)(E e1, E e2) bool

Compare two elements for being equal. [...](../package-collection_collection/EqualityBy/equals.md)  
_override_

##### [hash](../package-collection_collection/EqualityBy/hash.md)(E e) int

Get a hashcode of an element. [...](../package-collection_collection/EqualityBy/hash.md)  
_override_

##### [isValidKey](../package-collection_collection/EqualityBy/isValidKey.md)(Object? o) bool

Test whether an object is a valid argument to <a href="../package-collection_collection/EqualityBy/equals.md">equals</a> and <a href="../package-collection_collection/EqualityBy/hash.md">hash</a>. [...](../package-collection_collection/EqualityBy/isValidKey.md)  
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





