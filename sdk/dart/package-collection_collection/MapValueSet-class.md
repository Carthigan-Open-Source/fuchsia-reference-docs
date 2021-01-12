
# MapValueSet&lt;K, V> class

    *<Null safety>*

<p>Creates a modifiable <code>Set</code> view of the values of a <code>Map</code>.</p>
<p>The <code>Set</code> view assumes that the keys of the <code>Map</code> can be uniquely determined
from the values. The <code>keyForValue</code> function passed to the constructor finds
the key for a single value. The <code>keyForValue</code> function should be consistent
with equality. If <code>value1 == value2</code> then <code>keyForValue(value1)</code> and
<code>keyForValue(value2)</code> should be considered equal keys by the underlying map,
and vice versa.</p>
<p>Modifying the set will modify the underlying map based on the key returned
by <code>keyForValue</code>.</p>
<p>If the <code>Map</code> contents are not compatible with the <code>keyForValue</code> function,
the set will not work consistently, and may give meaningless responses or do
inconsistent updates.</p>
<p>This set can, for example, be used on a map from database record IDs to the
records. It exposes the records as a set, and allows for writing both
<code>recordSet.add(databaseRecord)</code> and <code>recordMap[id]</code>.</p>
<p>Effectively, the map will act as a kind of index for the set.</p>


**Implemented types**

- Set&lt;V>



**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)


## Constructors

[MapValueSet](../package-collection_collection/MapValueSet/MapValueSet.md) (Map&lt;K, V> _baseMap, K _keyForValue(V))

Creates a new <a href="../package-collection_collection/MapValueSet-class.md">MapValueSet</a> based on <code>_baseMap</code>. [...](../package-collection_collection/MapValueSet/MapValueSet.md)  
 


## Properties

##### [first](../package-collection_collection/MapValueSet/first.md) &#8594; V

Returns the first element. [...](../package-collection_collection/MapValueSet/first.md)  
_read-only, inherited_

##### [hashCode](../package-collection_collection/MapValueSet/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/MapValueSet/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/MapValueSet/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/MapValueSet/isEmpty.md)  
_read-only_

##### [isNotEmpty](../package-collection_collection/MapValueSet/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/MapValueSet/isNotEmpty.md)  
_read-only_

##### [iterator](../package-collection_collection/MapValueSet/iterator.md) &#8594; Iterator&lt;V>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/MapValueSet/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/MapValueSet/last.md) &#8594; V

Returns the last element. [...](../package-collection_collection/MapValueSet/last.md)  
_read-only, inherited_

##### [length](../package-collection_collection/MapValueSet/length.md) &#8594; int

Returns the number of elements in <a href="../package-collection_collection/MapValueSet-class.md">this</a>. [...](../package-collection_collection/MapValueSet/length.md)  
_read-only_

##### [runtimeType](../package-collection_collection/MapValueSet/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/MapValueSet/single.md) &#8594; V

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/MapValueSet/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/MapValueSet/add.md)(V value) bool

Adds <code>value</code> to the set. [...](../package-collection_collection/MapValueSet/add.md)  
_override_

##### [addAll](../package-collection_collection/MapValueSet/addAll.md)(Iterable&lt;V> elements) void

Adds all <code>elements</code> to this Set. [...](../package-collection_collection/MapValueSet/addAll.md)  
_override_

##### [any](../package-collection_collection/MapValueSet/any.md)(bool test(V)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/MapValueSet/any.md)  
_inherited_

##### [cast](../package-collection_collection/MapValueSet/cast.md)&lt;T>() Set&lt;T>

Provides a view of this iterable as an iterable of <code>R</code> instances. [...](../package-collection_collection/MapValueSet/cast.md)  


##### [clear](../package-collection_collection/MapValueSet/clear.md)() void

Removes all elements in the set.   
_override_

##### [contains](../package-collection_collection/MapValueSet/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/MapValueSet/contains.md)  


##### [containsAll](../package-collection_collection/MapValueSet/containsAll.md)(Iterable&lt;Object?> other) bool

Returns whether this Set contains all the elements of <code>other</code>.   
_override_

##### [difference](../package-collection_collection/MapValueSet/difference.md)(Set&lt;Object?> other) Set&lt;V>

Returns a new set with the the elements of <a href="../package-collection_collection/MapValueSet-class.md">this</a> that are not in <code>other</code>. [...](../package-collection_collection/MapValueSet/difference.md)  
_override_

##### [elementAt](../package-collection_collection/MapValueSet/elementAt.md)(int index) V

Returns the <code>index</code>th element. [...](../package-collection_collection/MapValueSet/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/MapValueSet/every.md)(bool test(V)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/MapValueSet/every.md)  
_inherited_

##### [expand](../package-collection_collection/MapValueSet/expand.md)&lt;T>(Iterable&lt;T> f(V)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/MapValueSet/expand.md)  
_inherited_

##### [firstWhere](../package-collection_collection/MapValueSet/firstWhere.md)(bool test(V), {V orElse()}) V

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/MapValueSet/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/MapValueSet/fold.md)&lt;T>(T initialValue, T combine(T previousValue, V element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/MapValueSet/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/MapValueSet/followedBy.md)(Iterable&lt;V> other) Iterable&lt;V>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/MapValueSet/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/MapValueSet/forEach.md)(void f(V)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [intersection](../package-collection_collection/MapValueSet/intersection.md)(Set&lt;Object?> other) Set&lt;V>

Returns a new set which is the intersection between <a href="../package-collection_collection/MapValueSet-class.md">this</a> and <code>other</code>. [...](../package-collection_collection/MapValueSet/intersection.md)  
_override_

##### [join](../package-collection_collection/MapValueSet/join.md)([String separator = '']) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/MapValueSet/join.md)  
_inherited_

##### [lastWhere](../package-collection_collection/MapValueSet/lastWhere.md)(bool test(V), {V orElse()}) V

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/MapValueSet/lastWhere.md)  
_inherited_

##### [lookup](../package-collection_collection/MapValueSet/lookup.md)(Object? element) V?

If an object equal to <code>object</code> is in the set, return it. [...](../package-collection_collection/MapValueSet/lookup.md)  
_override_

##### [map](../package-collection_collection/MapValueSet/map.md)&lt;T>(T f(V)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/MapValueSet/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/MapValueSet/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/MapValueSet/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/MapValueSet/reduce.md)(V combine(V value, V element)) V

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/MapValueSet/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/MapValueSet/remove.md)(Object? element) bool

Removes <code>value</code> from the set. Returns true if <code>value</code> was
in the set. Returns false otherwise. The method has no effect
if <code>value</code> value was not in the set.   
_override_

##### [removeAll](../package-collection_collection/MapValueSet/removeAll.md)(Iterable&lt;Object?> elements) void

Removes each element of <code>elements</code> from this set.   
_override_

##### [removeWhere](../package-collection_collection/MapValueSet/removeWhere.md)(bool test(V)) void

Removes all elements of this set that satisfy <code>test</code>.   
_override_

##### [retainAll](../package-collection_collection/MapValueSet/retainAll.md)(Iterable&lt;Object?> elements) void

Removes all elements of this set that are not elements in <code>elements</code>. [...](../package-collection_collection/MapValueSet/retainAll.md)  
_override_

##### [retainWhere](../package-collection_collection/MapValueSet/retainWhere.md)(bool test(V)) void

Removes all elements of this set that fail to satisfy <code>test</code>.   
_override_

##### [~~retype~~](../package-collection_collection/MapValueSet/retype.md)&lt;T>() Set&lt;T>

   


##### [singleWhere](../package-collection_collection/MapValueSet/singleWhere.md)(bool test(V), {V orElse()}) V

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/MapValueSet/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/MapValueSet/skip.md)(int n) Iterable&lt;V>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/MapValueSet/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/MapValueSet/skipWhile.md)(bool test(V)) Iterable&lt;V>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/MapValueSet/skipWhile.md)  
_inherited_

##### [take](../package-collection_collection/MapValueSet/take.md)(int n) Iterable&lt;V>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/MapValueSet/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/MapValueSet/takeWhile.md)(bool test(V)) Iterable&lt;V>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/MapValueSet/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/MapValueSet/toList.md)({bool growable: true}) List&lt;V>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/MapValueSet/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/MapValueSet/toSet.md)() Set&lt;V>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/MapValueSet/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/MapValueSet/toString.md)() String

Returns a string representation of this object.   


##### [union](../package-collection_collection/MapValueSet/union.md)(Set&lt;V> other) Set&lt;V>

Returns a new set which contains all the elements of <a href="../package-collection_collection/MapValueSet-class.md">this</a> and <code>other</code>. [...](../package-collection_collection/MapValueSet/union.md)  
_override_

##### [where](../package-collection_collection/MapValueSet/where.md)(bool test(V)) Iterable&lt;V>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/MapValueSet/where.md)  
_inherited_

##### [whereType](../package-collection_collection/MapValueSet/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/MapValueSet/whereType.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/MapValueSet/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/MapValueSet/operator_equals.md)  
_inherited_





