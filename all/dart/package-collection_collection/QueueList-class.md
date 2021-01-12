
# QueueList&lt;E> class

    *<Null safety>*

<p>A class that efficiently implements both <code>Queue</code> and <code>List</code>.</p>


**Implemented types**

- Queue&lt;E>

**Mixed in types**

- ListMixin&lt;E>


**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)
- [ListComparableExtensions](../package-collection_collection/ListComparableExtensions.md)
- [ListExtensions](../package-collection_collection/ListExtensions.md)


## Constructors

[QueueList](../package-collection_collection/QueueList/QueueList.md) ([int? initialCapacity])

Creates an empty queue. [...](../package-collection_collection/QueueList/QueueList.md)  
 

[QueueList.from](../package-collection_collection/QueueList/QueueList.from.md) (Iterable&lt;E> source)

Create a queue initially containing the elements of <code>source</code>.   
 _factory_


## Properties

##### [first](../package-collection_collection/QueueList/first.md) &#8596; E

Returns the first element. [...](../package-collection_collection/QueueList/first.md)  
_read / write, inherited_

##### [hashCode](../package-collection_collection/QueueList/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/QueueList/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/QueueList/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/QueueList/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/QueueList/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/QueueList/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/QueueList/iterator.md) &#8594; Iterator&lt;E>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/QueueList/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/QueueList/last.md) &#8596; E

Returns the last element. [...](../package-collection_collection/QueueList/last.md)  
_read / write, inherited_

##### [length](../package-collection_collection/QueueList/length.md) &#8596; int

Returns the number of elements in the iterable. [...](../package-collection_collection/QueueList/length.md)  
_read / write, override-setter_

##### [reversed](../package-collection_collection/QueueList/reversed.md) &#8594; Iterable&lt;E>

Returns an <code>Iterable</code> of the objects in this list in reverse order.   
_read-only, inherited_

##### [runtimeType](../package-collection_collection/QueueList/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/QueueList/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/QueueList/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/QueueList/add.md)(E element) void

Adds <code>value</code> at the end of the queue.   
_override_

##### [addAll](../package-collection_collection/QueueList/addAll.md)(Iterable&lt;E> iterable) void

Adds all elements of <code>iterable</code> at the end of the queue. The
length of the queue is extended by the length of <code>iterable</code>.   
_override_

##### [addFirst](../package-collection_collection/QueueList/addFirst.md)(E element) void

Adds <code>value</code> at the beginning of the queue.   
_override_

##### [addLast](../package-collection_collection/QueueList/addLast.md)(E element) void

Adds <code>value</code> at the end of the queue.   
_override_

##### [any](../package-collection_collection/QueueList/any.md)(bool test(E element)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/QueueList/any.md)  
_inherited_

##### [asMap](../package-collection_collection/QueueList/asMap.md)() Map&lt;int, E>

Returns an unmodifiable <code>Map</code> view of <code>this</code>. [...](../package-collection_collection/QueueList/asMap.md)  
_inherited_

##### [cast](../package-collection_collection/QueueList/cast.md)&lt;T>() [QueueList](../package-collection_collection/QueueList-class.md)&lt;T>

Provides a view of this queue as a queue of <code>R</code> instances, if necessary. [...](../package-collection_collection/QueueList/cast.md)  
_override_

##### [clear](../package-collection_collection/QueueList/clear.md)() void

Removes all objects from this list;
the length of the list becomes zero. [...](../package-collection_collection/QueueList/clear.md)  
_inherited_

##### [contains](../package-collection_collection/QueueList/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/QueueList/contains.md)  
_inherited_

##### [elementAt](../package-collection_collection/QueueList/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/QueueList/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/QueueList/every.md)(bool test(E element)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/QueueList/every.md)  
_inherited_

##### [expand](../package-collection_collection/QueueList/expand.md)&lt;T>(Iterable&lt;T> f(E element)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/QueueList/expand.md)  
_inherited_

##### [fillRange](../package-collection_collection/QueueList/fillRange.md)(int start, int end, [E? fill]) void

Sets the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
to the given <code>fillValue</code>. [...](../package-collection_collection/QueueList/fillRange.md)  
_inherited_

##### [firstWhere](../package-collection_collection/QueueList/firstWhere.md)(bool test(E element), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/QueueList/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/QueueList/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/QueueList/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/QueueList/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/QueueList/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/QueueList/forEach.md)(void action(E element)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [getRange](../package-collection_collection/QueueList/getRange.md)(int start, int end) Iterable&lt;E>

Returns an <code>Iterable</code> that iterates over the objects in the range
<code>start</code> inclusive to <code>end</code> exclusive. [...](../package-collection_collection/QueueList/getRange.md)  
_inherited_

##### [indexOf](../package-collection_collection/QueueList/indexOf.md)(Object? element, [int start = 0]) int

Returns the first index of <code>element</code> in this list. [...](../package-collection_collection/QueueList/indexOf.md)  
_inherited_

##### [indexWhere](../package-collection_collection/QueueList/indexWhere.md)(bool test(E element), [int start = 0]) int

Returns the first index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/QueueList/indexWhere.md)  
_inherited_

##### [insert](../package-collection_collection/QueueList/insert.md)(int index, E element) void

Inserts the object at position <code>index</code> in this list. [...](../package-collection_collection/QueueList/insert.md)  
_inherited_

##### [insertAll](../package-collection_collection/QueueList/insertAll.md)(int index, Iterable&lt;E> iterable) void

Inserts all objects of <code>iterable</code> at position <code>index</code> in this list. [...](../package-collection_collection/QueueList/insertAll.md)  
_inherited_

##### [join](../package-collection_collection/QueueList/join.md)([String separator = ""]) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/QueueList/join.md)  
_inherited_

##### [lastIndexOf](../package-collection_collection/QueueList/lastIndexOf.md)(Object? element, [int? start]) int

Returns the last index of <code>element</code> in this list. [...](../package-collection_collection/QueueList/lastIndexOf.md)  
_inherited_

##### [lastIndexWhere](../package-collection_collection/QueueList/lastIndexWhere.md)(bool test(E element), [int? start]) int

Returns the last index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/QueueList/lastIndexWhere.md)  
_inherited_

##### [lastWhere](../package-collection_collection/QueueList/lastWhere.md)(bool test(E element), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/QueueList/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/QueueList/map.md)&lt;T>(T f(E element)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/QueueList/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/QueueList/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/QueueList/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/QueueList/reduce.md)(E combine(E previousValue, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/QueueList/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/QueueList/remove.md)(Object? element) bool

Removes the first occurrence of <code>value</code> from this list. [...](../package-collection_collection/QueueList/remove.md)  
_inherited_

##### [removeAt](../package-collection_collection/QueueList/removeAt.md)(int index) E

Removes the object at position <code>index</code> from this list. [...](../package-collection_collection/QueueList/removeAt.md)  
_inherited_

##### [removeFirst](../package-collection_collection/QueueList/removeFirst.md)() E

Removes and returns the first element of this queue. [...](../package-collection_collection/QueueList/removeFirst.md)  
_override_

##### [removeLast](../package-collection_collection/QueueList/removeLast.md)() E

Removes and returns the last element of the queue. [...](../package-collection_collection/QueueList/removeLast.md)  
_override_

##### [removeRange](../package-collection_collection/QueueList/removeRange.md)(int start, int end) void

Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive. [...](../package-collection_collection/QueueList/removeRange.md)  
_inherited_

##### [removeWhere](../package-collection_collection/QueueList/removeWhere.md)(bool test(E element)) void

Removes all objects from this list that satisfy <code>test</code>. [...](../package-collection_collection/QueueList/removeWhere.md)  
_inherited_

##### [replaceRange](../package-collection_collection/QueueList/replaceRange.md)(int start, int end, Iterable&lt;E> newContents) void

Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
and inserts the contents of <code>replacement</code> in its place. [...](../package-collection_collection/QueueList/replaceRange.md)  
_inherited_

##### [retainWhere](../package-collection_collection/QueueList/retainWhere.md)(bool test(E element)) void

Removes all objects from this list that fail to satisfy <code>test</code>. [...](../package-collection_collection/QueueList/retainWhere.md)  
_inherited_

##### [~~retype~~](../package-collection_collection/QueueList/retype.md)&lt;T>() [QueueList](../package-collection_collection/QueueList-class.md)&lt;T>

   


##### [setAll](../package-collection_collection/QueueList/setAll.md)(int index, Iterable&lt;E> iterable) void

Overwrites objects of <code>this</code> with the objects of <code>iterable</code>, starting
at position <code>index</code> in this list. [...](../package-collection_collection/QueueList/setAll.md)  
_inherited_

##### [setRange](../package-collection_collection/QueueList/setRange.md)(int start, int end, Iterable&lt;E> iterable, [int skipCount = 0]) void

Copies the objects of <code>iterable</code>, skipping <code>skipCount</code> objects first,
into the range <code>start</code>, inclusive, to <code>end</code>, exclusive, of the list. [...](../package-collection_collection/QueueList/setRange.md)  
_inherited_

##### [shuffle](../package-collection_collection/QueueList/shuffle.md)([Random? random]) void

Shuffles the elements of this list randomly.   
_inherited_

##### [singleWhere](../package-collection_collection/QueueList/singleWhere.md)(bool test(E element), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/QueueList/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/QueueList/skip.md)(int count) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/QueueList/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/QueueList/skipWhile.md)(bool test(E element)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/QueueList/skipWhile.md)  
_inherited_

##### [sort](../package-collection_collection/QueueList/sort.md)([int compare(E a, E b)]) void

Sorts this list according to the order specified by the <code>compare</code> function. [...](../package-collection_collection/QueueList/sort.md)  
_inherited_

##### [sublist](../package-collection_collection/QueueList/sublist.md)(int start, [int? end]) List&lt;E>

Returns a new list containing the elements between <code>start</code> and <code>end</code>. [...](../package-collection_collection/QueueList/sublist.md)  
_inherited_

##### [take](../package-collection_collection/QueueList/take.md)(int count) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/QueueList/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/QueueList/takeWhile.md)(bool test(E element)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/QueueList/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/QueueList/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/QueueList/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/QueueList/toSet.md)() Set&lt;E>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/QueueList/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/QueueList/toString.md)() String

Returns a string representation of this object.   
_override_

##### [where](../package-collection_collection/QueueList/where.md)(bool test(E element)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/QueueList/where.md)  
_inherited_

##### [whereType](../package-collection_collection/QueueList/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/QueueList/whereType.md)  
_inherited_


## Operators

##### [operator +](../package-collection_collection/QueueList/operator_plus.md)(List&lt;E> other) List&lt;E>

Returns the concatenation of this list and <code>other</code>. [...](../package-collection_collection/QueueList/operator_plus.md)  
_inherited_

##### [operator ==](../package-collection_collection/QueueList/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/QueueList/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/QueueList/operator_get.md)(int index) E

Returns the object at the given <code>index</code> in the list
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_override_

##### [operator []=](../package-collection_collection/QueueList/operator_put.md)(int index, E value) void

Sets the value at the given <code>index</code> in the list to <code>value</code>
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_override_





