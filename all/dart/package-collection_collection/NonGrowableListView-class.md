
# NonGrowableListView&lt;E> class

    *<Null safety>*

<p>A fixed-length list.</p>
<p>A <code>NonGrowableListView</code> contains a <code>List</code> object and ensures that
its length does not change.
Methods that would change the length of the list,
such as <a href="../package-collection_collection/NonGrowableListMixin/add.md">add</a> and <a href="../package-collection_collection/NonGrowableListMixin/remove.md">remove</a>, throw an <code>UnsupportedError</code>.
All other methods work directly on the underlying list.</p>
<p>This class <em>does</em> allow changes to the contents of the wrapped list.
You can, for example, <a href="../package-collection_collection/DelegatingList/sort.md">sort</a> the list.
Permitted operations defer to the wrapped list.</p>

**Inheritance**

- Object
- [DelegatingList](../package-collection_collection/DelegatingList-class.md)&lt;E>
- NonGrowableListView


**Mixed in types**

- [NonGrowableListMixin](../package-collection_collection/NonGrowableListMixin-class.md)&lt;E>


**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)
- [ListComparableExtensions](../package-collection_collection/ListComparableExtensions.md)
- [ListExtensions](../package-collection_collection/ListExtensions.md)


## Constructors

[NonGrowableListView](../package-collection_collection/NonGrowableListView/NonGrowableListView.md) (List&lt;E> listBase)

   
 


## Properties

##### [first](../package-collection_collection/NonGrowableListView/first.md) &#8596; E

Returns the first element. [...](../package-collection_collection/NonGrowableListView/first.md)  
_read / write, inherited_

##### [hashCode](../package-collection_collection/DelegatingList/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/DelegatingList/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/DelegatingList/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/DelegatingList/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/DelegatingList/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/DelegatingList/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/DelegatingList/iterator.md) &#8594; Iterator&lt;E>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/DelegatingList/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/NonGrowableListView/last.md) &#8596; E

Returns the last element. [...](../package-collection_collection/NonGrowableListView/last.md)  
_read / write, inherited_

##### [length](../package-collection_collection/NonGrowableListView/length.md) &#8596; int

Returns the number of elements in <a href="../package-collection_collection/NonGrowableListView-class.md">this</a>. [...](../package-collection_collection/NonGrowableListView/length.md)  
_read / write, inherited_

##### [reversed](../package-collection_collection/DelegatingList/reversed.md) &#8594; Iterable&lt;E>

Returns an <code>Iterable</code> of the objects in this list in reverse order.   
_read-only, inherited_

##### [runtimeType](../package-collection_collection/DelegatingList/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/DelegatingList/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/DelegatingList/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/NonGrowableListMixin/add.md)(E value) bool

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [addAll](../package-collection_collection/NonGrowableListMixin/addAll.md)(Iterable&lt;E> iterable) void

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [any](../package-collection_collection/DelegatingList/any.md)(bool test(E)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/DelegatingList/any.md)  
_inherited_

##### [asMap](../package-collection_collection/DelegatingList/asMap.md)() Map&lt;int, E>

Returns an unmodifiable <code>Map</code> view of <code>this</code>. [...](../package-collection_collection/DelegatingList/asMap.md)  
_inherited_

##### [cast](../package-collection_collection/DelegatingList/cast.md)&lt;T>() List&lt;T>

Provides a view of this iterable as an iterable of <code>R</code> instances. [...](../package-collection_collection/DelegatingList/cast.md)  
_inherited_

##### [clear](../package-collection_collection/NonGrowableListMixin/clear.md)() void

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [contains](../package-collection_collection/DelegatingList/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/DelegatingList/contains.md)  
_inherited_

##### [elementAt](../package-collection_collection/DelegatingList/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/DelegatingList/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/DelegatingList/every.md)(bool test(E)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/DelegatingList/every.md)  
_inherited_

##### [expand](../package-collection_collection/DelegatingList/expand.md)&lt;T>(Iterable&lt;T> f(E)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/DelegatingList/expand.md)  
_inherited_

##### [fillRange](../package-collection_collection/DelegatingList/fillRange.md)(int start, int end, [E? fillValue]) void

Sets the objects in the range <code>start</code> inclusive to <code>end</code> exclusive
to the given <code>fillValue</code>. [...](../package-collection_collection/DelegatingList/fillRange.md)  
_inherited_

##### [firstWhere](../package-collection_collection/DelegatingList/firstWhere.md)(bool test(E), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/DelegatingList/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/DelegatingList/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/DelegatingList/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/DelegatingList/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/DelegatingList/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/DelegatingList/forEach.md)(void f(E)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [getRange](../package-collection_collection/DelegatingList/getRange.md)(int start, int end) Iterable&lt;E>

Returns an <code>Iterable</code> that iterates over the objects in the range
<code>start</code> inclusive to <code>end</code> exclusive. [...](../package-collection_collection/DelegatingList/getRange.md)  
_inherited_

##### [indexOf](../package-collection_collection/DelegatingList/indexOf.md)(E element, [int start = 0]) int

Returns the first index of <code>element</code> in this list. [...](../package-collection_collection/DelegatingList/indexOf.md)  
_inherited_

##### [indexWhere](../package-collection_collection/DelegatingList/indexWhere.md)(bool test(E), [int start = 0]) int

Returns the first index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/DelegatingList/indexWhere.md)  
_inherited_

##### [insert](../package-collection_collection/NonGrowableListMixin/insert.md)(int index, E element) void

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [insertAll](../package-collection_collection/NonGrowableListMixin/insertAll.md)(int index, Iterable&lt;E> iterable) void

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [join](../package-collection_collection/DelegatingList/join.md)([String separator = '']) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/DelegatingList/join.md)  
_inherited_

##### [lastIndexOf](../package-collection_collection/DelegatingList/lastIndexOf.md)(E element, [int? start]) int

Returns the last index of <code>element</code> in this list. [...](../package-collection_collection/DelegatingList/lastIndexOf.md)  
_inherited_

##### [lastIndexWhere](../package-collection_collection/DelegatingList/lastIndexWhere.md)(bool test(E), [int? start]) int

Returns the last index in the list that satisfies the provided <code>test</code>. [...](../package-collection_collection/DelegatingList/lastIndexWhere.md)  
_inherited_

##### [lastWhere](../package-collection_collection/DelegatingList/lastWhere.md)(bool test(E), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/DelegatingList/lastWhere.md)  
_inherited_

##### [map](../package-collection_collection/DelegatingList/map.md)&lt;T>(T f(E)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/DelegatingList/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/DelegatingList/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/DelegatingList/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/DelegatingList/reduce.md)(E combine(E value, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/DelegatingList/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/NonGrowableListMixin/remove.md)(Object? value) bool

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [removeAt](../package-collection_collection/NonGrowableListMixin/removeAt.md)(int index) E

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [removeLast](../package-collection_collection/NonGrowableListMixin/removeLast.md)() E

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [removeRange](../package-collection_collection/NonGrowableListMixin/removeRange.md)(int start, int end) void

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [removeWhere](../package-collection_collection/NonGrowableListMixin/removeWhere.md)(bool test(E)) void

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [replaceRange](../package-collection_collection/NonGrowableListMixin/replaceRange.md)(int start, int end, Iterable&lt;E> iterable) void

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [retainWhere](../package-collection_collection/NonGrowableListMixin/retainWhere.md)(bool test(E)) void

Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.   
_inherited_

##### [~~retype~~](../package-collection_collection/DelegatingList/retype.md)&lt;T>() List&lt;T>

   
_inherited_

##### [setAll](../package-collection_collection/DelegatingList/setAll.md)(int index, Iterable&lt;E> iterable) void

Overwrites objects of <code>this</code> with the objects of <code>iterable</code>, starting
at position <code>index</code> in this list. [...](../package-collection_collection/DelegatingList/setAll.md)  
_inherited_

##### [setRange](../package-collection_collection/DelegatingList/setRange.md)(int start, int end, Iterable&lt;E> iterable, [int skipCount = 0]) void

Copies the objects of <code>iterable</code>, skipping <code>skipCount</code> objects first,
into the range <code>start</code>, inclusive, to <code>end</code>, exclusive, of the list. [...](../package-collection_collection/DelegatingList/setRange.md)  
_inherited_

##### [shuffle](../package-collection_collection/DelegatingList/shuffle.md)([Random? random]) void

Shuffles the elements of this list randomly.   
_inherited_

##### [singleWhere](../package-collection_collection/DelegatingList/singleWhere.md)(bool test(E), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/DelegatingList/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/DelegatingList/skip.md)(int n) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/DelegatingList/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/DelegatingList/skipWhile.md)(bool test(E)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/DelegatingList/skipWhile.md)  
_inherited_

##### [sort](../package-collection_collection/DelegatingList/sort.md)([int compare(E, E)]) void

Sorts this list according to the order specified by the <code>compare</code> function. [...](../package-collection_collection/DelegatingList/sort.md)  
_inherited_

##### [sublist](../package-collection_collection/DelegatingList/sublist.md)(int start, [int? end]) List&lt;E>

Returns a new list containing the elements between <code>start</code> and <code>end</code>. [...](../package-collection_collection/DelegatingList/sublist.md)  
_inherited_

##### [take](../package-collection_collection/DelegatingList/take.md)(int n) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/DelegatingList/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/DelegatingList/takeWhile.md)(bool test(E)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/DelegatingList/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/DelegatingList/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/DelegatingList/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/DelegatingList/toSet.md)() Set&lt;E>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/DelegatingList/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/DelegatingList/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [where](../package-collection_collection/DelegatingList/where.md)(bool test(E)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/DelegatingList/where.md)  
_inherited_

##### [whereType](../package-collection_collection/DelegatingList/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/DelegatingList/whereType.md)  
_inherited_


## Operators

##### [operator +](../package-collection_collection/DelegatingList/operator_plus.md)(List&lt;E> other) List&lt;E>

Returns the concatenation of this list and <code>other</code>. [...](../package-collection_collection/DelegatingList/operator_plus.md)  
_inherited_

##### [operator ==](../package-collection_collection/DelegatingList/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/DelegatingList/operator_equals.md)  
_inherited_

##### [operator []](../package-collection_collection/DelegatingList/operator_get.md)(int index) E

Returns the object at the given <code>index</code> in the list
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_inherited_

##### [operator []=](../package-collection_collection/DelegatingList/operator_put.md)(int index, E value) void

Sets the value at the given <code>index</code> in the list to <code>value</code>
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.   
_inherited_





