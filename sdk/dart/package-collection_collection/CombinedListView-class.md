
# CombinedListView&lt;T> class

    *<Null safety>*

<p>A view of several lists combined into a single list.</p>
<p>All methods and accessors treat the <a href="../package-collection_collection/CombinedListView-class.md">CombinedListView</a> list as if it were a
single concatenated list, but the underlying implementation is based on
lazily accessing individual list instances. This means that if the
underlying lists change, the <a href="../package-collection_collection/CombinedListView-class.md">CombinedListView</a> will reflect those changes.</p>
<p>The index operator (<code>[]</code>) and <a href="../package-collection_collection/CombinedListView/length.md">length</a> property of a <a href="../package-collection_collection/CombinedListView-class.md">CombinedListView</a> are
both <code>O(lists)</code> rather than <code>O(1)</code>. A <a href="../package-collection_collection/CombinedListView-class.md">CombinedListView</a> is unmodifiable.</p>

**Inheritance**

- Object
- ListBase&lt;T>
- CombinedListView

**Implemented types**

- [UnmodifiableListView](../package-collection_collection/UnmodifiableListView-class.md)&lt;T>



**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)
- [ListComparableExtensions](../package-collection_collection/ListComparableExtensions.md)
- [ListExtensions](../package-collection_collection/ListExtensions.md)


## Constructors

[CombinedListView](../package-collection_collection/CombinedListView/CombinedListView.md) (List&lt;List&lt;T>> _lists)

Creates a combined view of <code>lists</code>.   
 


## Properties

##### [first](../package-collection_collection/UnmodifiableListView/first.md) &#8596; T

Returns the first element. [...](../package-collection_collection/UnmodifiableListView/first.md)  
_read / write, inherited_

##### [hashCode](../package-collection_collection/UnmodifiableListView/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/UnmodifiableListView/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/UnmodifiableListView/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/UnmodifiableListView/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/UnmodifiableListView/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/UnmodifiableListView/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/CombinedListView/iterator.md) &#8594; Iterator&lt;T>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/CombinedListView/iterator.md)  
_read-only, override_

##### [last](../package-collection_collection/UnmodifiableListView/last.md) &#8596; T

Returns the last element. [...](../package-collection_collection/UnmodifiableListView/last.md)  
_read / write, inherited_

##### [length](../package-collection_collection/CombinedListView/length.md) &#8596; int

The number of objects in this list. [...](../package-collection_collection/CombinedListView/length.md)  
_read / write, override_

##### [reversed](../package-collection_collection/UnmodifiableListView/reversed.md) &#8594; Iterable&lt;T>

Returns an <code>Iterable</code> of the objects in this list in reverse order.   
_read-only, inherited_

##### [runtimeType](../package-collection_collection/UnmodifiableListView/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/UnmodifiableListView/single.md) &#8594; T

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/UnmodifiableListView/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/CombinedListView/add.md)(T element) void

Adds <code>value</code> to the end of this list,
extending the length by one. [...](../package-collection_collection/CombinedListView/add.md)  
_inherited_

##### [addAll](../package-collection_collection/CombinedListView/addAll.md)(Iterable&lt;T> iterable) void

Appends all objects of <code>iterable</code> to the end of this list. [...](../package-collection_collection/CombinedListView/addAll.md)  
_inherited_

##### [any](../package-collection_collection/UnmodifiableListView/any.md)(bool test(T element)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/any.md)  
_inherited_

##### [asMap](../package-collection_collection/UnmodifiableListView/asMap.md)() Map&lt;int, T>

Returns an unmodifiable <code>Map</code> view of <code>this</code>. [...](../package-collection_collection/UnmodifiableListView/asMap.md)  
_inherited_

##### [cast](../package-collection_collection/CombinedListView/cast.md)&lt;R>() List&lt;R>

Returns a view of this list as a list of <code>R</code> instances. [...](../package-collection_collection/CombinedListView/cast.md)  
_inherited_

##### [clear](../package-collection_collection/CombinedListView/clear.md)() void

Removes all objects from this list;
the length of the list becomes zero. [...](../package-collection_collection/CombinedListView/clear.md)  
_override_

##### [contains](../package-collection_collection/UnmodifiableListView/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/UnmodifiableListView/contains.md)  
_inherited_

##### [elementAt](../package-collection_collection/UnmodifiableListView/elementAt.md)(int index) T

Returns the <code>index</code>th element. [...](../package-collection_collection/UnmodifiableListView/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/UnmodifiableListView/every.md)(bool test(T element)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/every.md)  
_inherited_

##### [expand](../package-collection_collection/UnmodifiableListView/expand.md)&lt;T>(Iterable&lt;T> f(T element)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/UnmodifiableListView/expand.md)  
_inherited_

##### [fillRange](../package-collection_collection/CombinedListView/fillRange.md)(int start, int end, [T? fill]) void

Sets the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
to the given <code>fillValue</code>. [...](../package-collection_collection/CombinedListView/fillRange.md)  
_inherited_

##### [firstWhere](../package-collection_collection/UnmodifiableListView/firstWhere.md)(bool test(T element), {T orElse()}) T

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/UnmodifiableListView/fold.md)&lt;T>(T initialValue, T combine(T previousValue, T element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/UnmodifiableListView/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/UnmodifiableListView/followedBy.md)(Iterable&lt;T> other) Iterable&lt;T>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/UnmodifiableListView/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/UnmodifiableListView/forEach.md)(void action(T element)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [getRange](../package-collection_collection/UnmodifiableListView/getRange.md)(int start, int end) Iterable&lt;T>

Returns an <code>Iterable</code> that iterates over the objects in the range
<code>start</code> inclusive to <code>end</code> exclusive. [...](../package-collection_collection/UnmodifiableListView/getRange.md)  
_inherited_

##### [indexOf](../package-collection_collection/UnmodifiableListView/indexOf.md)(Object? element, [int start = 0]) int

Returns the first index of <code>element</code> in this list. [...](../package-collection_collection/UnmodifiableListView/indexOf.md)  
_inherited_

##### [indexWhere](../package-collection_collection/UnmodifiableListView/indexWhere.md)(bool test(T element), [int start = 0]) int

Returns the first index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/indexWhere.md)  
_inherited_

##### [insert](../package-collection_collection/CombinedListView/insert.md)(int index, T element) void

Inserts the object at position <code>index</code> in this list. [...](../package-collection_collection/CombinedListView/insert.md)  
_inherited_

##### [insertAll](../package-collection_collection/CombinedListView/insertAll.md)(int index, Iterable&lt;T> iterable) void

Inserts all objects of <code>iterable</code> at position <code>index</code> in this list. [...](../package-collection_collection/CombinedListView/insertAll.md)  
_inherited_

##### [join](../package-collection_collection/UnmodifiableListView/join.md)([String separator = ""]) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/UnmodifiableListView/join.md)  
_inherited_

##### [lastIndexOf](../package-collection_collection/UnmodifiableListView/lastIndexOf.md)(Object? element, [int? start]) int

Returns the last index of <code>element</code> in this list. [...](../package-collection_collection/UnmodifiableListView/lastIndexOf.md)  
_inherited_

##### [lastIndexWhere](../package-collection_collection/UnmodifiableListView/lastIndexWhere.md)(bool test(T element), [int? start]) int

Returns the last index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/lastIndexWhere.md)  
_inherited_

##### [lastWhere](../package-collection_collection/UnmodifiableListView/lastWhere.md)(bool test(T element), {T orElse()}) T

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/UnmodifiableListView/map.md)&lt;T>(T f(T element)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/UnmodifiableListView/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/UnmodifiableListView/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/UnmodifiableListView/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/UnmodifiableListView/reduce.md)(T combine(T previousValue, T element)) T

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/UnmodifiableListView/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/CombinedListView/remove.md)(Object? element) bool

Removes the first occurrence of <code>value</code> from this list. [...](../package-collection_collection/CombinedListView/remove.md)  
_override_

##### [removeAt](../package-collection_collection/CombinedListView/removeAt.md)(int index) T

Removes the object at position <code>index</code> from this list. [...](../package-collection_collection/CombinedListView/removeAt.md)  
_inherited_

##### [removeLast](../package-collection_collection/CombinedListView/removeLast.md)() T

Pops and returns the last object in this list. [...](../package-collection_collection/CombinedListView/removeLast.md)  
_inherited_

##### [removeRange](../package-collection_collection/CombinedListView/removeRange.md)(int start, int end) void

Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive. [...](../package-collection_collection/CombinedListView/removeRange.md)  
_inherited_

##### [removeWhere](../package-collection_collection/CombinedListView/removeWhere.md)(bool test(T)) void

Removes all objects from this list that satisfy <code>test</code>. [...](../package-collection_collection/CombinedListView/removeWhere.md)  
_override_

##### [replaceRange](../package-collection_collection/CombinedListView/replaceRange.md)(int start, int end, Iterable&lt;T> newContents) void

Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
and inserts the contents of <code>replacement</code> in its place. [...](../package-collection_collection/CombinedListView/replaceRange.md)  
_inherited_

##### [retainWhere](../package-collection_collection/CombinedListView/retainWhere.md)(bool test(T)) void

Removes all objects from this list that fail to satisfy <code>test</code>. [...](../package-collection_collection/CombinedListView/retainWhere.md)  
_override_

##### [setAll](../package-collection_collection/CombinedListView/setAll.md)(int index, Iterable&lt;T> iterable) void

Overwrites objects of <code>this</code> with the objects of <code>iterable</code>, starting
at position <code>index</code> in this list. [...](../package-collection_collection/CombinedListView/setAll.md)  
_inherited_

##### [setRange](../package-collection_collection/CombinedListView/setRange.md)(int start, int end, Iterable&lt;T> iterable, [int skipCount = 0]) void

Copies the objects of <code>iterable</code>, skipping <code>skipCount</code> objects first,
into the range <code>start</code>, inclusive, to <code>end</code>, exclusive, of the list. [...](../package-collection_collection/CombinedListView/setRange.md)  
_inherited_

##### [shuffle](../package-collection_collection/CombinedListView/shuffle.md)([Random? random]) void

Shuffles the elements of this list randomly.   
_inherited_

##### [singleWhere](../package-collection_collection/UnmodifiableListView/singleWhere.md)(bool test(T element), {T orElse()}) T

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/UnmodifiableListView/skip.md)(int count) Iterable&lt;T>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/UnmodifiableListView/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/UnmodifiableListView/skipWhile.md)(bool test(T element)) Iterable&lt;T>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/UnmodifiableListView/skipWhile.md)  
_inherited_

##### [sort](../package-collection_collection/CombinedListView/sort.md)([int compare(T a, T b)]) void

Sorts this list according to the order specified by the <code>compare</code> function. [...](../package-collection_collection/CombinedListView/sort.md)  
_inherited_

##### [sublist](../package-collection_collection/UnmodifiableListView/sublist.md)(int start, [int? end]) List&lt;T>

Returns a new list containing the elements between <code>start</code> and <code>end</code>. [...](../package-collection_collection/UnmodifiableListView/sublist.md)  
_inherited_

##### [take](../package-collection_collection/UnmodifiableListView/take.md)(int count) Iterable&lt;T>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/UnmodifiableListView/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/UnmodifiableListView/takeWhile.md)(bool test(T element)) Iterable&lt;T>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/UnmodifiableListView/toList.md)({bool growable: true}) List&lt;T>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/UnmodifiableListView/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/UnmodifiableListView/toSet.md)() Set&lt;T>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/UnmodifiableListView/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/UnmodifiableListView/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [where](../package-collection_collection/UnmodifiableListView/where.md)(bool test(T element)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/where.md)  
_inherited_

##### [whereType](../package-collection_collection/UnmodifiableListView/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/UnmodifiableListView/whereType.md)  
_inherited_


## Operators

##### [operator +](../package-collection_collection/UnmodifiableListView/operator_plus.md)(List&lt;T> other) List&lt;T>

Returns the concatenation of this list and <code>other</code>. [...](../package-collection_collection/UnmodifiableListView/operator_plus.md)  
_inherited_

##### [operator ==](../package-collection_collection/UnmodifiableListView/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/UnmodifiableListView/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/CombinedListView/operator_get.md)(int index) T

Returns the object at the given <code>index</code> in the list
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_override_

##### [operator []=](../package-collection_collection/CombinedListView/operator_put.md)(int index, T value) void

Sets the value at the given <code>index</code> in the list to <code>value</code>
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_override_





