
# IterableZip&lt;T> class

    *<Null safety>*

<p>Iterable that iterates over lists of values from other iterables.</p>
<p>When <a href="../package-collection_collection/IterableZip/iterator.md">iterator</a> is read, an <code>Iterator</code> is created for each <code>Iterable</code> in
the <code>Iterable</code> passed to the constructor.</p>
<p>As long as all these iterators have a next value, those next values are
combined into a single list, which becomes the next value of this
<code>Iterable</code>'s <code>Iterator</code>. As soon as any of the iterators run out,
the zipped iterator also stops.</p>

**Inheritance**

- Object
- Iterable&lt;List&lt;T>>
- IterableBase&lt;List&lt;T>>
- IterableZip




**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)


## Constructors

[IterableZip](../package-collection_collection/IterableZip/IterableZip.md) (Iterable&lt;Iterable&lt;T>> iterables)

   
 


## Properties

##### [first](../package-collection_collection/IterableZip/first.md) &#8594; List&lt;T>

Returns the first element. [...](../package-collection_collection/IterableZip/first.md)  
_read-only, inherited_

##### [hashCode](../package-collection_collection/IterableZip/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/IterableZip/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/IterableZip/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/IterableZip/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/IterableZip/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/IterableZip/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/IterableZip/iterator.md) &#8594; Iterator&lt;List&lt;T>>

Returns an iterator that combines values of the iterables' iterators
as long as they all have values.   
_read-only, override_

##### [last](../package-collection_collection/IterableZip/last.md) &#8594; List&lt;T>

Returns the last element. [...](../package-collection_collection/IterableZip/last.md)  
_read-only, inherited_

##### [length](../package-collection_collection/IterableZip/length.md) &#8594; int

Returns the number of elements in <a href="../package-collection_collection/IterableZip-class.md">this</a>. [...](../package-collection_collection/IterableZip/length.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/IterableZip/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/IterableZip/single.md) &#8594; List&lt;T>

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/IterableZip/single.md)  
_read-only, inherited_


## Methods

##### [any](../package-collection_collection/IterableZip/any.md)(bool test(List&lt;T> element)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/IterableZip/any.md)  
_inherited_

##### [cast](../package-collection_collection/IterableZip/cast.md)&lt;R>() Iterable&lt;R>

Provides a view of this iterable as an iterable of <code>R</code> instances. [...](../package-collection_collection/IterableZip/cast.md)  
_inherited_

##### [contains](../package-collection_collection/IterableZip/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/IterableZip/contains.md)  
_inherited_

##### [elementAt](../package-collection_collection/IterableZip/elementAt.md)(int index) List&lt;T>

Returns the <code>index</code>th element. [...](../package-collection_collection/IterableZip/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/IterableZip/every.md)(bool test(List&lt;T> element)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/IterableZip/every.md)  
_inherited_

##### [expand](../package-collection_collection/IterableZip/expand.md)&lt;T>(Iterable&lt;T> f(List&lt;T> element)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/IterableZip/expand.md)  
_inherited_

##### [firstWhere](../package-collection_collection/IterableZip/firstWhere.md)(bool test(List&lt;T> element), {List&lt;T> orElse()}) List&lt;T>

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/IterableZip/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/IterableZip/fold.md)&lt;T>(T initialValue, T combine(T previousValue, List&lt;T> element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/IterableZip/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/IterableZip/followedBy.md)(Iterable&lt;List&lt;T>> other) Iterable&lt;List&lt;T>>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/IterableZip/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/IterableZip/forEach.md)(void f(List&lt;T> element)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [join](../package-collection_collection/IterableZip/join.md)([String separator = ""]) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/IterableZip/join.md)  
_inherited_

##### [lastWhere](../package-collection_collection/IterableZip/lastWhere.md)(bool test(List&lt;T> element), {List&lt;T> orElse()}) List&lt;T>

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/IterableZip/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/IterableZip/map.md)&lt;T>(T f(List&lt;T> e)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/IterableZip/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/IterableZip/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/IterableZip/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/IterableZip/reduce.md)(List&lt;T> combine(List&lt;T> value, List&lt;T> element)) List&lt;T>

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/IterableZip/reduce.md)  
_inherited_

##### [singleWhere](../package-collection_collection/IterableZip/singleWhere.md)(bool test(List&lt;T> element), {List&lt;T> orElse()}) List&lt;T>

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/IterableZip/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/IterableZip/skip.md)(int count) Iterable&lt;List&lt;T>>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/IterableZip/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/IterableZip/skipWhile.md)(bool test(List&lt;T> value)) Iterable&lt;List&lt;T>>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/IterableZip/skipWhile.md)  
_inherited_

##### [take](../package-collection_collection/IterableZip/take.md)(int count) Iterable&lt;List&lt;T>>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/IterableZip/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/IterableZip/takeWhile.md)(bool test(List&lt;T> value)) Iterable&lt;List&lt;T>>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/IterableZip/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/IterableZip/toList.md)({bool growable: true}) List&lt;List&lt;T>>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/IterableZip/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/IterableZip/toSet.md)() Set&lt;List&lt;T>>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/IterableZip/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/IterableZip/toString.md)() String

Returns a string representation of (some of) the elements of <code>this</code>. [...](../package-collection_collection/IterableZip/toString.md)  
_inherited_

##### [where](../package-collection_collection/IterableZip/where.md)(bool test(List&lt;T> element)) Iterable&lt;List&lt;T>>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/IterableZip/where.md)  
_inherited_

##### [whereType](../package-collection_collection/IterableZip/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/IterableZip/whereType.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/IterableZip/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/IterableZip/operator_equals.md)  
_inherited_





