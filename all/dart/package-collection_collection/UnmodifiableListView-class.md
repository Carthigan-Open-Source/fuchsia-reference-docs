
# UnmodifiableListView&lt;E> class

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/collections.dart#L11)
    *<Null safety>*

<p>An unmodifiable <code>List</code> view of another List.</p>
<p>The source of the elements may be a <code>List</code> or any <code>Iterable</code> with
efficient <code>Iterable.length</code> and <code>Iterable.elementAt</code>.</p>

**Inheritance**

- Object
- ListBase&lt;E>
- UnmodifiableListView



**Implementers**

- [CombinedListView](../package-collection_collection/CombinedListView-class.md)

**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)
- [ListComparableExtensions](../package-collection_collection/ListComparableExtensions.md)
- [ListExtensions](../package-collection_collection/ListExtensions.md)


## Constructors

[UnmodifiableListView](../package-collection_collection/UnmodifiableListView/UnmodifiableListView.md) (Iterable&lt;E> source)

Creates an unmodifiable list backed by <code>source</code>. [...](../package-collection_collection/UnmodifiableListView/UnmodifiableListView.md)  
 


## Properties

##### [first](../package-collection_collection/UnmodifiableListView/first.md) &#8596; E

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

##### [iterator](../package-collection_collection/UnmodifiableListView/iterator.md) &#8594; Iterator&lt;E>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/UnmodifiableListView/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/UnmodifiableListView/last.md) &#8596; E

Returns the last element. [...](../package-collection_collection/UnmodifiableListView/last.md)  
_read / write, inherited_

##### [length](../package-collection_collection/UnmodifiableListView/length.md) &#8596; int

The number of objects in this list. [...](../package-collection_collection/UnmodifiableListView/length.md)  
_read / write, inherited-setter, override-getter_

##### [reversed](../package-collection_collection/UnmodifiableListView/reversed.md) &#8594; Iterable&lt;E>

Returns an <code>Iterable</code> of the objects in this list in reverse order.   
_read-only, inherited_

##### [runtimeType](../package-collection_collection/UnmodifiableListView/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/UnmodifiableListView/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/UnmodifiableListView/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/UnmodifiableListView/add.md)(E value) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [addAll](../package-collection_collection/UnmodifiableListView/addAll.md)(Iterable&lt;E> iterable) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [any](../package-collection_collection/UnmodifiableListView/any.md)(bool test(E element)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/any.md)  
_inherited_

##### [asMap](../package-collection_collection/UnmodifiableListView/asMap.md)() Map&lt;int, E>

Returns an unmodifiable <code>Map</code> view of <code>this</code>. [...](../package-collection_collection/UnmodifiableListView/asMap.md)  
_inherited_

##### [cast](../package-collection_collection/UnmodifiableListView/cast.md)&lt;R>() List&lt;R>

Returns a view of this list as a list of <code>R</code> instances. [...](../package-collection_collection/UnmodifiableListView/cast.md)  
_override_

##### [clear](../package-collection_collection/UnmodifiableListView/clear.md)() void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [contains](../package-collection_collection/UnmodifiableListView/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/UnmodifiableListView/contains.md)  
_inherited_

##### [elementAt](../package-collection_collection/UnmodifiableListView/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/UnmodifiableListView/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/UnmodifiableListView/every.md)(bool test(E element)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/every.md)  
_inherited_

##### [expand](../package-collection_collection/UnmodifiableListView/expand.md)&lt;T>(Iterable&lt;T> f(E element)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/UnmodifiableListView/expand.md)  
_inherited_

##### [fillRange](../package-collection_collection/UnmodifiableListView/fillRange.md)(int start, int end, [E? fillValue]) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [firstWhere](../package-collection_collection/UnmodifiableListView/firstWhere.md)(bool test(E element), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/UnmodifiableListView/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/UnmodifiableListView/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/UnmodifiableListView/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/UnmodifiableListView/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/UnmodifiableListView/forEach.md)(void action(E element)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [getRange](../package-collection_collection/UnmodifiableListView/getRange.md)(int start, int end) Iterable&lt;E>

Returns an <code>Iterable</code> that iterates over the objects in the range
<code>start</code> inclusive to <code>end</code> exclusive. [...](../package-collection_collection/UnmodifiableListView/getRange.md)  
_inherited_

##### [indexOf](../package-collection_collection/UnmodifiableListView/indexOf.md)(Object? element, [int start = 0]) int

Returns the first index of <code>element</code> in this list. [...](../package-collection_collection/UnmodifiableListView/indexOf.md)  
_inherited_

##### [indexWhere](../package-collection_collection/UnmodifiableListView/indexWhere.md)(bool test(E element), [int start = 0]) int

Returns the first index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/indexWhere.md)  
_inherited_

##### [insert](../package-collection_collection/UnmodifiableListView/insert.md)(int index, E element) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [insertAll](../package-collection_collection/UnmodifiableListView/insertAll.md)(int at, Iterable&lt;E> iterable) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [join](../package-collection_collection/UnmodifiableListView/join.md)([String separator = ""]) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/UnmodifiableListView/join.md)  
_inherited_

##### [lastIndexOf](../package-collection_collection/UnmodifiableListView/lastIndexOf.md)(Object? element, [int? start]) int

Returns the last index of <code>element</code> in this list. [...](../package-collection_collection/UnmodifiableListView/lastIndexOf.md)  
_inherited_

##### [lastIndexWhere](../package-collection_collection/UnmodifiableListView/lastIndexWhere.md)(bool test(E element), [int? start]) int

Returns the last index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/lastIndexWhere.md)  
_inherited_

##### [lastWhere](../package-collection_collection/UnmodifiableListView/lastWhere.md)(bool test(E element), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/UnmodifiableListView/map.md)&lt;T>(T f(E element)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/UnmodifiableListView/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/UnmodifiableListView/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/UnmodifiableListView/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/UnmodifiableListView/reduce.md)(E combine(E previousValue, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/UnmodifiableListView/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/UnmodifiableListView/remove.md)(Object? element) bool

This operation is not supported by an unmodifiable list.   
_inherited_

##### [removeAt](../package-collection_collection/UnmodifiableListView/removeAt.md)(int index) E

This operation is not supported by an unmodifiable list.   
_inherited_

##### [removeLast](../package-collection_collection/UnmodifiableListView/removeLast.md)() E

This operation is not supported by an unmodifiable list.   
_inherited_

##### [removeRange](../package-collection_collection/UnmodifiableListView/removeRange.md)(int start, int end) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [removeWhere](../package-collection_collection/UnmodifiableListView/removeWhere.md)(bool test(E element)) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [replaceRange](../package-collection_collection/UnmodifiableListView/replaceRange.md)(int start, int end, Iterable&lt;E> iterable) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [retainWhere](../package-collection_collection/UnmodifiableListView/retainWhere.md)(bool test(E element)) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [setAll](../package-collection_collection/UnmodifiableListView/setAll.md)(int at, Iterable&lt;E> iterable) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [setRange](../package-collection_collection/UnmodifiableListView/setRange.md)(int start, int end, Iterable&lt;E> iterable, [int skipCount = 0]) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [shuffle](../package-collection_collection/UnmodifiableListView/shuffle.md)([Random? random]) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [singleWhere](../package-collection_collection/UnmodifiableListView/singleWhere.md)(bool test(E element), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/UnmodifiableListView/skip.md)(int count) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/UnmodifiableListView/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/UnmodifiableListView/skipWhile.md)(bool test(E element)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/UnmodifiableListView/skipWhile.md)  
_inherited_

##### [sort](../package-collection_collection/UnmodifiableListView/sort.md)([Comparator&lt;E>? compare]) void

This operation is not supported by an unmodifiable list.   
_inherited_

##### [sublist](../package-collection_collection/UnmodifiableListView/sublist.md)(int start, [int? end]) List&lt;E>

Returns a new list containing the elements between <code>start</code> and <code>end</code>. [...](../package-collection_collection/UnmodifiableListView/sublist.md)  
_inherited_

##### [take](../package-collection_collection/UnmodifiableListView/take.md)(int count) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/UnmodifiableListView/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/UnmodifiableListView/takeWhile.md)(bool test(E element)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/UnmodifiableListView/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/UnmodifiableListView/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/UnmodifiableListView/toSet.md)() Set&lt;E>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/UnmodifiableListView/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/UnmodifiableListView/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [where](../package-collection_collection/UnmodifiableListView/where.md)(bool test(E element)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableListView/where.md)  
_inherited_

##### [whereType](../package-collection_collection/UnmodifiableListView/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/UnmodifiableListView/whereType.md)  
_inherited_


## Operators

##### [operator +](../package-collection_collection/UnmodifiableListView/operator_plus.md)(List&lt;E> other) List&lt;E>

Returns the concatenation of this list and <code>other</code>. [...](../package-collection_collection/UnmodifiableListView/operator_plus.md)  
_inherited_

##### [operator ==](../package-collection_collection/UnmodifiableListView/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/UnmodifiableListView/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/UnmodifiableListView/operator_get.md)(int index) E

Returns the object at the given <code>index</code> in the list
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_override_

##### [operator []=](../package-collection_collection/UnmodifiableListView/operator_put.md)(int index, E value) void

This operation is not supported by an unmodifiable list.   
_inherited_





