
# DelegatingQueue&lt;E> class

    *<Null safety>*

<p>A <code>Queue</code> that delegates all operations to a base queue.</p>
<p>This class can be used to hide non-<code>Queue</code> methods of a queue object, or it
can be extended to add extra functionality on top of an existing queue
object.</p>


**Implemented types**

- Queue&lt;E>



**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)


## Constructors

[DelegatingQueue](../package-collection_collection/DelegatingQueue/DelegatingQueue.md) (Queue&lt;E> queue)

   
_const_ 


## Properties

##### [first](../package-collection_collection/DelegatingQueue/first.md) &#8594; E

Returns the first element. [...](../package-collection_collection/DelegatingQueue/first.md)  
_read-only, inherited_

##### [hashCode](../package-collection_collection/DelegatingQueue/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/DelegatingQueue/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/DelegatingQueue/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/DelegatingQueue/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/DelegatingQueue/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/DelegatingQueue/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/DelegatingQueue/iterator.md) &#8594; Iterator&lt;E>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/DelegatingQueue/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/DelegatingQueue/last.md) &#8594; E

Returns the last element. [...](../package-collection_collection/DelegatingQueue/last.md)  
_read-only, inherited_

##### [length](../package-collection_collection/DelegatingQueue/length.md) &#8594; int

Returns the number of elements in <a href="../package-collection_collection/DelegatingQueue-class.md">this</a>. [...](../package-collection_collection/DelegatingQueue/length.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/DelegatingQueue/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/DelegatingQueue/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/DelegatingQueue/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/DelegatingQueue/add.md)(E value) void

Adds <code>value</code> at the end of the queue.   
_override_

##### [addAll](../package-collection_collection/DelegatingQueue/addAll.md)(Iterable&lt;E> iterable) void

Adds all elements of <code>iterable</code> at the end of the queue. The
length of the queue is extended by the length of <code>iterable</code>.   
_override_

##### [addFirst](../package-collection_collection/DelegatingQueue/addFirst.md)(E value) void

Adds <code>value</code> at the beginning of the queue.   
_override_

##### [addLast](../package-collection_collection/DelegatingQueue/addLast.md)(E value) void

Adds <code>value</code> at the end of the queue.   
_override_

##### [any](../package-collection_collection/DelegatingQueue/any.md)(bool test(E)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/DelegatingQueue/any.md)  
_inherited_

##### [cast](../package-collection_collection/DelegatingQueue/cast.md)&lt;T>() Queue&lt;T>

Provides a view of this iterable as an iterable of <code>R</code> instances. [...](../package-collection_collection/DelegatingQueue/cast.md)  


##### [clear](../package-collection_collection/DelegatingQueue/clear.md)() void

Removes all elements in the queue. The size of the queue becomes zero.   
_override_

##### [contains](../package-collection_collection/DelegatingQueue/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/DelegatingQueue/contains.md)  
_inherited_

##### [elementAt](../package-collection_collection/DelegatingQueue/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/DelegatingQueue/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/DelegatingQueue/every.md)(bool test(E)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/DelegatingQueue/every.md)  
_inherited_

##### [expand](../package-collection_collection/DelegatingQueue/expand.md)&lt;T>(Iterable&lt;T> f(E)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/DelegatingQueue/expand.md)  
_inherited_

##### [firstWhere](../package-collection_collection/DelegatingQueue/firstWhere.md)(bool test(E), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/DelegatingQueue/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/DelegatingQueue/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/DelegatingQueue/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/DelegatingQueue/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/DelegatingQueue/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/DelegatingQueue/forEach.md)(void f(E)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [join](../package-collection_collection/DelegatingQueue/join.md)([String separator = '']) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/DelegatingQueue/join.md)  
_inherited_

##### [lastWhere](../package-collection_collection/DelegatingQueue/lastWhere.md)(bool test(E), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/DelegatingQueue/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/DelegatingQueue/map.md)&lt;T>(T f(E)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/DelegatingQueue/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/DelegatingQueue/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/DelegatingQueue/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/DelegatingQueue/reduce.md)(E combine(E value, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/DelegatingQueue/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/DelegatingQueue/remove.md)(Object? object) bool

Remove a single instance of <code>value</code> from the queue. [...](../package-collection_collection/DelegatingQueue/remove.md)  
_override_

##### [removeFirst](../package-collection_collection/DelegatingQueue/removeFirst.md)() E

Removes and returns the first element of this queue. [...](../package-collection_collection/DelegatingQueue/removeFirst.md)  
_override_

##### [removeLast](../package-collection_collection/DelegatingQueue/removeLast.md)() E

Removes and returns the last element of the queue. [...](../package-collection_collection/DelegatingQueue/removeLast.md)  
_override_

##### [removeWhere](../package-collection_collection/DelegatingQueue/removeWhere.md)(bool test(E)) void

Removes all elements matched by <code>test</code> from the queue. [...](../package-collection_collection/DelegatingQueue/removeWhere.md)  
_override_

##### [retainWhere](../package-collection_collection/DelegatingQueue/retainWhere.md)(bool test(E)) void

Removes all elements not matched by <code>test</code> from the queue. [...](../package-collection_collection/DelegatingQueue/retainWhere.md)  
_override_

##### [~~retype~~](../package-collection_collection/DelegatingQueue/retype.md)&lt;T>() Queue&lt;T>

   


##### [singleWhere](../package-collection_collection/DelegatingQueue/singleWhere.md)(bool test(E), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/DelegatingQueue/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/DelegatingQueue/skip.md)(int n) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/DelegatingQueue/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/DelegatingQueue/skipWhile.md)(bool test(E)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/DelegatingQueue/skipWhile.md)  
_inherited_

##### [take](../package-collection_collection/DelegatingQueue/take.md)(int n) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/DelegatingQueue/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/DelegatingQueue/takeWhile.md)(bool test(E)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/DelegatingQueue/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/DelegatingQueue/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/DelegatingQueue/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/DelegatingQueue/toSet.md)() Set&lt;E>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/DelegatingQueue/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/DelegatingQueue/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [where](../package-collection_collection/DelegatingQueue/where.md)(bool test(E)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/DelegatingQueue/where.md)  
_inherited_

##### [whereType](../package-collection_collection/DelegatingQueue/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/DelegatingQueue/whereType.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/DelegatingQueue/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/DelegatingQueue/operator_equals.md)  
_inherited_



## Static Methods

##### [~~typed~~](../package-collection_collection/DelegatingQueue/typed.md)&lt;E>(Queue base) Queue&lt;E>

Creates a wrapper that asserts the types of values in <code>base</code>. [...](../package-collection_collection/DelegatingQueue/typed.md)  
_@Deprecated(&#39;Use queue.cast&lt;E&gt; instead.&#39;)_



