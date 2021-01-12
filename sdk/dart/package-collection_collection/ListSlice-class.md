
# ListSlice&lt;E> class

    *<Null safety>*

<p>A list view of a range of another list.</p>
<p>Wraps the range of the <a href="../package-collection_collection/ListSlice/source.md">source</a> list from <a href="../package-collection_collection/ListSlice/start.md">start</a> to <a href="../package-collection_collection/ListSlice/end.md">end</a>
and acts like a fixed-length list view of that range.
The source list must not change length while a list slice is being used.</p>

**Inheritance**

- Object
- ListBase&lt;E>
- ListSlice




**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)
- [ListComparableExtensions](../package-collection_collection/ListComparableExtensions.md)
- [ListExtensions](../package-collection_collection/ListExtensions.md)


## Constructors

[ListSlice](../package-collection_collection/ListSlice/ListSlice.md) (List&lt;E> source, int start, int end)

Creates a slice of <code>source</code> from <code>start</code> to <code>end</code>.   
 


## Properties

##### [end](../package-collection_collection/ListSlice/end.md) &#8594; int

The end index of the slice.   
_read-only_

##### [first](../package-collection_collection/ListSlice/first.md) &#8596; E

Returns the first element. [...](../package-collection_collection/ListSlice/first.md)  
_read / write, inherited_

##### [hashCode](../package-collection_collection/ListSlice/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/ListSlice/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/ListSlice/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/ListSlice/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/ListSlice/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/ListSlice/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/ListSlice/iterator.md) &#8594; Iterator&lt;E>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/ListSlice/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/ListSlice/last.md) &#8596; E

Returns the last element. [...](../package-collection_collection/ListSlice/last.md)  
_read / write, inherited_

##### [length](../package-collection_collection/ListSlice/length.md) &#8596; int

The number of objects in this list. [...](../package-collection_collection/ListSlice/length.md)  
_read / write, final, override_

##### [reversed](../package-collection_collection/ListSlice/reversed.md) &#8594; Iterable&lt;E>

Returns an <code>Iterable</code> of the objects in this list in reverse order.   
_read-only, inherited_

##### [runtimeType](../package-collection_collection/ListSlice/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/ListSlice/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/ListSlice/single.md)  
_read-only, inherited_

##### [source](../package-collection_collection/ListSlice/source.md) &#8594; List&lt;E>

The original list backing this slice.   
_final_

##### [start](../package-collection_collection/ListSlice/start.md) &#8594; int

The start index of the slice.   
_final_


## Methods

##### [add](../package-collection_collection/ListSlice/add.md)(E element) void

Adds <code>value</code> to the end of this list,
extending the length by one. [...](../package-collection_collection/ListSlice/add.md)  
_override_

##### [addAll](../package-collection_collection/ListSlice/addAll.md)(Iterable&lt;E> iterable) void

Appends all objects of <code>iterable</code> to the end of this list. [...](../package-collection_collection/ListSlice/addAll.md)  
_override_

##### [any](../package-collection_collection/ListSlice/any.md)(bool test(E element)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/ListSlice/any.md)  
_inherited_

##### [asMap](../package-collection_collection/ListSlice/asMap.md)() Map&lt;int, E>

Returns an unmodifiable <code>Map</code> view of <code>this</code>. [...](../package-collection_collection/ListSlice/asMap.md)  
_inherited_

##### [cast](../package-collection_collection/ListSlice/cast.md)&lt;R>() List&lt;R>

Returns a view of this list as a list of <code>R</code> instances. [...](../package-collection_collection/ListSlice/cast.md)  
_inherited_

##### [clear](../package-collection_collection/ListSlice/clear.md)() void

Removes all objects from this list;
the length of the list becomes zero. [...](../package-collection_collection/ListSlice/clear.md)  
_override_

##### [contains](../package-collection_collection/ListSlice/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/ListSlice/contains.md)  
_inherited_

##### [elementAt](../package-collection_collection/ListSlice/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/ListSlice/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/ListSlice/every.md)(bool test(E element)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/ListSlice/every.md)  
_inherited_

##### [expand](../package-collection_collection/ListSlice/expand.md)&lt;T>(Iterable&lt;T> f(E element)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/ListSlice/expand.md)  
_inherited_

##### [fillRange](../package-collection_collection/ListSlice/fillRange.md)(int start, int end, [E? fill]) void

Sets the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
to the given <code>fillValue</code>. [...](../package-collection_collection/ListSlice/fillRange.md)  
_inherited_

##### [firstWhere](../package-collection_collection/ListSlice/firstWhere.md)(bool test(E element), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/ListSlice/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/ListSlice/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/ListSlice/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/ListSlice/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/ListSlice/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/ListSlice/forEach.md)(void action(E element)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [getRange](../package-collection_collection/ListSlice/getRange.md)(int start, int end) Iterable&lt;E>

Returns an <code>Iterable</code> that iterates over the objects in the range
<code>start</code> inclusive to <code>end</code> exclusive. [...](../package-collection_collection/ListSlice/getRange.md)  
_inherited_

##### [indexOf](../package-collection_collection/ListSlice/indexOf.md)(Object? element, [int start = 0]) int

Returns the first index of <code>element</code> in this list. [...](../package-collection_collection/ListSlice/indexOf.md)  
_inherited_

##### [indexWhere](../package-collection_collection/ListSlice/indexWhere.md)(bool test(E element), [int start = 0]) int

Returns the first index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/ListSlice/indexWhere.md)  
_inherited_

##### [insert](../package-collection_collection/ListSlice/insert.md)(int index, E element) void

Inserts the object at position <code>index</code> in this list. [...](../package-collection_collection/ListSlice/insert.md)  
_override_

##### [insertAll](../package-collection_collection/ListSlice/insertAll.md)(int index, Iterable&lt;E> iterable) void

Inserts all objects of <code>iterable</code> at position <code>index</code> in this list. [...](../package-collection_collection/ListSlice/insertAll.md)  
_override_

##### [join](../package-collection_collection/ListSlice/join.md)([String separator = ""]) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/ListSlice/join.md)  
_inherited_

##### [lastIndexOf](../package-collection_collection/ListSlice/lastIndexOf.md)(Object? element, [int? start]) int

Returns the last index of <code>element</code> in this list. [...](../package-collection_collection/ListSlice/lastIndexOf.md)  
_inherited_

##### [lastIndexWhere](../package-collection_collection/ListSlice/lastIndexWhere.md)(bool test(E element), [int? start]) int

Returns the last index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/ListSlice/lastIndexWhere.md)  
_inherited_

##### [lastWhere](../package-collection_collection/ListSlice/lastWhere.md)(bool test(E element), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/ListSlice/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/ListSlice/map.md)&lt;T>(T f(E element)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/ListSlice/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/ListSlice/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/ListSlice/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/ListSlice/reduce.md)(E combine(E previousValue, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/ListSlice/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/ListSlice/remove.md)(Object? element) bool

Removes the first occurrence of <code>value</code> from this list. [...](../package-collection_collection/ListSlice/remove.md)  
_override_

##### [removeAt](../package-collection_collection/ListSlice/removeAt.md)(int index) E

Removes the object at position <code>index</code> from this list. [...](../package-collection_collection/ListSlice/removeAt.md)  
_override_

##### [removeLast](../package-collection_collection/ListSlice/removeLast.md)() E

Pops and returns the last object in this list. [...](../package-collection_collection/ListSlice/removeLast.md)  
_override_

##### [removeRange](../package-collection_collection/ListSlice/removeRange.md)(int start, int end) void

Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive. [...](../package-collection_collection/ListSlice/removeRange.md)  
_override_

##### [removeWhere](../package-collection_collection/ListSlice/removeWhere.md)(bool test(E element)) void

Removes all objects from this list that satisfy <code>test</code>. [...](../package-collection_collection/ListSlice/removeWhere.md)  
_override_

##### [replaceRange](../package-collection_collection/ListSlice/replaceRange.md)(int start, int end, Iterable&lt;E> newContents) void

Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
and inserts the contents of <code>replacement</code> in its place. [...](../package-collection_collection/ListSlice/replaceRange.md)  
_override_

##### [retainWhere](../package-collection_collection/ListSlice/retainWhere.md)(bool test(E element)) void

Removes all objects from this list that fail to satisfy <code>test</code>. [...](../package-collection_collection/ListSlice/retainWhere.md)  
_override_

##### [reverseRange](../package-collection_collection/ListSlice/reverseRange.md)(int start, int end) void

Reverses a range of elements.   


##### [setAll](../package-collection_collection/ListSlice/setAll.md)(int index, Iterable&lt;E> iterable) void

Overwrites objects of <code>this</code> with the objects of <code>iterable</code>, starting
at position <code>index</code> in this list. [...](../package-collection_collection/ListSlice/setAll.md)  
_inherited_

##### [setRange](../package-collection_collection/ListSlice/setRange.md)(int start, int end, Iterable&lt;E> iterable, [int skipCount = 0]) void

Copies the objects of <code>iterable</code>, skipping <code>skipCount</code> objects first,
into the range <code>start</code>, inclusive, to <code>end</code>, exclusive, of the list. [...](../package-collection_collection/ListSlice/setRange.md)  
_override_

##### [shuffle](../package-collection_collection/ListSlice/shuffle.md)([Random? random]) void

Shuffles the elements of this list randomly.   
_override_

##### [shuffleRange](../package-collection_collection/ListSlice/shuffleRange.md)(int start, int end, [Random? random]) void

Shuffles a range of elements. [...](../package-collection_collection/ListSlice/shuffleRange.md)  


##### [singleWhere](../package-collection_collection/ListSlice/singleWhere.md)(bool test(E element), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/ListSlice/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/ListSlice/skip.md)(int count) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/ListSlice/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/ListSlice/skipWhile.md)(bool test(E element)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/ListSlice/skipWhile.md)  
_inherited_

##### [slice](../package-collection_collection/ListSlice/slice.md)(int start, [int? end]) [ListSlice](../package-collection_collection/ListSlice-class.md)&lt;E>

A fixed length view of a range of this list. [...](../package-collection_collection/ListSlice/slice.md)  


##### [sort](../package-collection_collection/ListSlice/sort.md)([int compare(E a, E b)]) void

Sorts this list according to the order specified by the <code>compare</code> function. [...](../package-collection_collection/ListSlice/sort.md)  
_override_

##### [sortRange](../package-collection_collection/ListSlice/sortRange.md)(int start, int end, int compare(E a, E b)) void

Sort a range of elements by <code>compare</code>.   


##### [sublist](../package-collection_collection/ListSlice/sublist.md)(int start, [int? end]) List&lt;E>

Returns a new list containing the elements between <code>start</code> and <code>end</code>. [...](../package-collection_collection/ListSlice/sublist.md)  
_inherited_

##### [take](../package-collection_collection/ListSlice/take.md)(int count) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/ListSlice/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/ListSlice/takeWhile.md)(bool test(E element)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/ListSlice/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/ListSlice/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/ListSlice/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/ListSlice/toSet.md)() Set&lt;E>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/ListSlice/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/ListSlice/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [where](../package-collection_collection/ListSlice/where.md)(bool test(E element)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/ListSlice/where.md)  
_inherited_

##### [whereType](../package-collection_collection/ListSlice/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/ListSlice/whereType.md)  
_inherited_


## Operators

##### [operator +](../package-collection_collection/ListSlice/operator_plus.md)(List&lt;E> other) List&lt;E>

Returns the concatenation of this list and <code>other</code>. [...](../package-collection_collection/ListSlice/operator_plus.md)  
_inherited_

##### [operator ==](../package-collection_collection/ListSlice/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/ListSlice/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/ListSlice/operator_get.md)(int index) E

Returns the object at the given <code>index</code> in the list
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_override_

##### [operator []=](../package-collection_collection/ListSlice/operator_put.md)(int index, E value) void

Sets the value at the given <code>index</code> in the list to <code>value</code>
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_override_





