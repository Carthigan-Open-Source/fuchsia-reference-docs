
# CombinedIterableView&lt;T> class

    *<Null safety>*

<p>A view of several iterables combined sequentially into a single iterable.</p>
<p>All methods and accessors treat the <a href="../package-collection_collection/CombinedIterableView-class.md">CombinedIterableView</a> as if it were a
single concatenated iterable, but the underlying implementation is based on
lazily accessing individual iterable instances. This means that if the
underlying iterables change, the <a href="../package-collection_collection/CombinedIterableView-class.md">CombinedIterableView</a> will reflect those
changes.</p>

**Inheritance**

- Object
- Iterable&lt;T>
- IterableBase&lt;T>
- CombinedIterableView




**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)


## Constructors

[CombinedIterableView](../package-collection_collection/CombinedIterableView/CombinedIterableView.md) (Iterable&lt;Iterable&lt;T>> _iterables)

Creates a combined view of <code>iterables</code>.   
_const_ 


## Properties

##### [first](../package-collection_collection/CombinedIterableView/first.md) &#8594; T

Returns the first element. [...](../package-collection_collection/CombinedIterableView/first.md)  
_read-only, inherited_

##### [hashCode](../package-collection_collection/CombinedIterableView/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/CombinedIterableView/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/CombinedIterableView/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/CombinedIterableView/isEmpty.md)  
_read-only, override_

##### [isNotEmpty](../package-collection_collection/CombinedIterableView/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/CombinedIterableView/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/CombinedIterableView/iterator.md) &#8594; Iterator&lt;T>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/CombinedIterableView/iterator.md)  
_read-only, override_

##### [last](../package-collection_collection/CombinedIterableView/last.md) &#8594; T

Returns the last element. [...](../package-collection_collection/CombinedIterableView/last.md)  
_read-only, inherited_

##### [length](../package-collection_collection/CombinedIterableView/length.md) &#8594; int

Returns the number of elements in <a href="../package-collection_collection/CombinedIterableView-class.md">this</a>. [...](../package-collection_collection/CombinedIterableView/length.md)  
_read-only, override_

##### [runtimeType](../package-collection_collection/CombinedIterableView/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/CombinedIterableView/single.md) &#8594; T

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/CombinedIterableView/single.md)  
_read-only, inherited_


## Methods

##### [any](../package-collection_collection/CombinedIterableView/any.md)(bool test(T element)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/CombinedIterableView/any.md)  
_inherited_

##### [cast](../package-collection_collection/CombinedIterableView/cast.md)&lt;R>() Iterable&lt;R>

Provides a view of this iterable as an iterable of <code>R</code> instances. [...](../package-collection_collection/CombinedIterableView/cast.md)  
_inherited_

##### [contains](../package-collection_collection/CombinedIterableView/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/CombinedIterableView/contains.md)  
_override_

##### [elementAt](../package-collection_collection/CombinedIterableView/elementAt.md)(int index) T

Returns the <code>index</code>th element. [...](../package-collection_collection/CombinedIterableView/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/CombinedIterableView/every.md)(bool test(T element)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/CombinedIterableView/every.md)  
_inherited_

##### [expand](../package-collection_collection/CombinedIterableView/expand.md)&lt;T>(Iterable&lt;T> f(T element)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/CombinedIterableView/expand.md)  
_inherited_

##### [firstWhere](../package-collection_collection/CombinedIterableView/firstWhere.md)(bool test(T element), {T orElse()}) T

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/CombinedIterableView/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/CombinedIterableView/fold.md)&lt;T>(T initialValue, T combine(T previousValue, T element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/CombinedIterableView/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/CombinedIterableView/followedBy.md)(Iterable&lt;T> other) Iterable&lt;T>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/CombinedIterableView/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/CombinedIterableView/forEach.md)(void f(T element)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [join](../package-collection_collection/CombinedIterableView/join.md)([String separator = ""]) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/CombinedIterableView/join.md)  
_inherited_

##### [lastWhere](../package-collection_collection/CombinedIterableView/lastWhere.md)(bool test(T element), {T orElse()}) T

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/CombinedIterableView/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/CombinedIterableView/map.md)&lt;T>(T f(T e)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/CombinedIterableView/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/CombinedIterableView/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/CombinedIterableView/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/CombinedIterableView/reduce.md)(T combine(T value, T element)) T

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/CombinedIterableView/reduce.md)  
_inherited_

##### [singleWhere](../package-collection_collection/CombinedIterableView/singleWhere.md)(bool test(T element), {T orElse()}) T

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/CombinedIterableView/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/CombinedIterableView/skip.md)(int count) Iterable&lt;T>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/CombinedIterableView/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/CombinedIterableView/skipWhile.md)(bool test(T value)) Iterable&lt;T>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/CombinedIterableView/skipWhile.md)  
_inherited_

##### [take](../package-collection_collection/CombinedIterableView/take.md)(int count) Iterable&lt;T>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/CombinedIterableView/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/CombinedIterableView/takeWhile.md)(bool test(T value)) Iterable&lt;T>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/CombinedIterableView/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/CombinedIterableView/toList.md)({bool growable: true}) List&lt;T>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/CombinedIterableView/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/CombinedIterableView/toSet.md)() Set&lt;T>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/CombinedIterableView/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/CombinedIterableView/toString.md)() String

Returns a string representation of (some of) the elements of <code>this</code>. [...](../package-collection_collection/CombinedIterableView/toString.md)  
_inherited_

##### [where](../package-collection_collection/CombinedIterableView/where.md)(bool test(T element)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/CombinedIterableView/where.md)  
_inherited_

##### [whereType](../package-collection_collection/CombinedIterableView/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/CombinedIterableView/whereType.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/CombinedIterableView/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/CombinedIterableView/operator_equals.md)  
_inherited_





