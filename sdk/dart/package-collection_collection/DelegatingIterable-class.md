
# DelegatingIterable&lt;E> class

    *<Null safety>*

<p>An <code>Iterable</code> that delegates all operations to a base iterable.</p>
<p>This class can be used to hide non-<code>Iterable</code> methods of an iterable object,
or it can be extended to add extra functionality on top of an existing
iterable object.</p>





**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)


## Constructors

[DelegatingIterable](../package-collection_collection/DelegatingIterable/DelegatingIterable.md) (Iterable&lt;E> base)

Creates a wrapper that forwards operations to <code>base</code>.   
_const_ 


## Properties

##### [first](../package-collection_collection/DelegatingIterable/first.md) &#8594; E

Returns the first element. [...](../package-collection_collection/DelegatingIterable/first.md)  
_read-only, inherited_

##### [hashCode](../package-collection_collection/DelegatingIterable/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/DelegatingIterable/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/DelegatingIterable/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/DelegatingIterable/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/DelegatingIterable/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/DelegatingIterable/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/DelegatingIterable/iterator.md) &#8594; Iterator&lt;E>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/DelegatingIterable/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/DelegatingIterable/last.md) &#8594; E

Returns the last element. [...](../package-collection_collection/DelegatingIterable/last.md)  
_read-only, inherited_

##### [length](../package-collection_collection/DelegatingIterable/length.md) &#8594; int

Returns the number of elements in <a href="../package-collection_collection/DelegatingIterable-class.md">this</a>. [...](../package-collection_collection/DelegatingIterable/length.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/DelegatingIterable/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/DelegatingIterable/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/DelegatingIterable/single.md)  
_read-only, inherited_


## Methods

##### [any](../package-collection_collection/DelegatingIterable/any.md)(bool test(E)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/DelegatingIterable/any.md)  
_inherited_

##### [cast](../package-collection_collection/DelegatingIterable/cast.md)&lt;T>() Iterable&lt;T>

Provides a view of this iterable as an iterable of <code>R</code> instances. [...](../package-collection_collection/DelegatingIterable/cast.md)  
_inherited_

##### [contains](../package-collection_collection/DelegatingIterable/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/DelegatingIterable/contains.md)  
_inherited_

##### [elementAt](../package-collection_collection/DelegatingIterable/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/DelegatingIterable/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/DelegatingIterable/every.md)(bool test(E)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/DelegatingIterable/every.md)  
_inherited_

##### [expand](../package-collection_collection/DelegatingIterable/expand.md)&lt;T>(Iterable&lt;T> f(E)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/DelegatingIterable/expand.md)  
_inherited_

##### [firstWhere](../package-collection_collection/DelegatingIterable/firstWhere.md)(bool test(E), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/DelegatingIterable/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/DelegatingIterable/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/DelegatingIterable/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/DelegatingIterable/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/DelegatingIterable/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/DelegatingIterable/forEach.md)(void f(E)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [join](../package-collection_collection/DelegatingIterable/join.md)([String separator = '']) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/DelegatingIterable/join.md)  
_inherited_

##### [lastWhere](../package-collection_collection/DelegatingIterable/lastWhere.md)(bool test(E), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/DelegatingIterable/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/DelegatingIterable/map.md)&lt;T>(T f(E)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/DelegatingIterable/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/DelegatingIterable/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/DelegatingIterable/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/DelegatingIterable/reduce.md)(E combine(E value, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/DelegatingIterable/reduce.md)  
_inherited_

##### [~~retype~~](../package-collection_collection/DelegatingIterable/retype.md)&lt;T>() Iterable&lt;T>

   
_inherited_

##### [singleWhere](../package-collection_collection/DelegatingIterable/singleWhere.md)(bool test(E), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/DelegatingIterable/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/DelegatingIterable/skip.md)(int n) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/DelegatingIterable/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/DelegatingIterable/skipWhile.md)(bool test(E)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/DelegatingIterable/skipWhile.md)  
_inherited_

##### [take](../package-collection_collection/DelegatingIterable/take.md)(int n) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/DelegatingIterable/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/DelegatingIterable/takeWhile.md)(bool test(E)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/DelegatingIterable/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/DelegatingIterable/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/DelegatingIterable/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/DelegatingIterable/toSet.md)() Set&lt;E>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/DelegatingIterable/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/DelegatingIterable/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [where](../package-collection_collection/DelegatingIterable/where.md)(bool test(E)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/DelegatingIterable/where.md)  
_inherited_

##### [whereType](../package-collection_collection/DelegatingIterable/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/DelegatingIterable/whereType.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/DelegatingIterable/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/DelegatingIterable/operator_equals.md)  
_inherited_



## Static Methods

##### [~~typed~~](../package-collection_collection/DelegatingIterable/typed.md)&lt;E>(Iterable base) Iterable&lt;E>

Creates a wrapper that asserts the types of values in <code>base</code>. [...](../package-collection_collection/DelegatingIterable/typed.md)  
_@Deprecated(&#39;Use iterable.cast&lt;E&gt; instead.&#39;)_



