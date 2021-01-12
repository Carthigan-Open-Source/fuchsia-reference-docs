
# MapKeySet&lt;E> class

    *<Null safety>*

<p>An unmodifiable <code>Set</code> view of the keys of a <code>Map</code>.</p>
<p>The set delegates all operations to the underlying map.</p>
<p>A <code>Map</code> can only contain each key once, so its keys can always
be viewed as a <code>Set</code> without any loss, even if the <code>Map.keys</code>
getter only shows an <code>Iterable</code> view of the keys.</p>
<p>Note that <a href="../package-collection_collection/MapKeySet/lookup.md">lookup</a> is not supported for this set.</p>



**Mixed in types**

- [UnmodifiableSetMixin](../package-collection_collection/UnmodifiableSetMixin-class.md)&lt;E>


**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)


## Constructors

[MapKeySet](../package-collection_collection/MapKeySet/MapKeySet.md) (Map&lt;E, dynamic> _baseMap)

   
 


## Properties

##### [first](../package-collection_collection/MapKeySet/first.md) &#8594; E

Returns the first element. [...](../package-collection_collection/MapKeySet/first.md)  
_read-only, inherited_

##### [hashCode](../package-collection_collection/UnmodifiableSetMixin/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/UnmodifiableSetMixin/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/MapKeySet/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/MapKeySet/isEmpty.md)  
_read-only_

##### [isNotEmpty](../package-collection_collection/MapKeySet/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/MapKeySet/isNotEmpty.md)  
_read-only_

##### [iterator](../package-collection_collection/MapKeySet/iterator.md) &#8594; Iterator&lt;E>

Returns a new <code>Iterator</code> that allows iterating the elements of this
<code>Iterable</code>. [...](../package-collection_collection/MapKeySet/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/MapKeySet/last.md) &#8594; E

Returns the last element. [...](../package-collection_collection/MapKeySet/last.md)  
_read-only, inherited_

##### [length](../package-collection_collection/MapKeySet/length.md) &#8594; int

Returns the number of elements in <a href="../package-collection_collection/MapKeySet-class.md">this</a>. [...](../package-collection_collection/MapKeySet/length.md)  
_read-only_

##### [runtimeType](../package-collection_collection/UnmodifiableSetMixin/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/MapKeySet/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/MapKeySet/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/UnmodifiableSetMixin/add.md)(E value) bool

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [addAll](../package-collection_collection/UnmodifiableSetMixin/addAll.md)(Iterable&lt;E> elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [any](../package-collection_collection/MapKeySet/any.md)(bool test(E)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/MapKeySet/any.md)  
_inherited_

##### [cast](../package-collection_collection/MapKeySet/cast.md)&lt;T>() Set&lt;T>

Provides a view of this iterable as an iterable of <code>R</code> instances. [...](../package-collection_collection/MapKeySet/cast.md)  


##### [clear](../package-collection_collection/UnmodifiableSetMixin/clear.md)() void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [contains](../package-collection_collection/MapKeySet/contains.md)(Object? element) bool

Returns true if the collection contains an element equal to <code>element</code>. [...](../package-collection_collection/MapKeySet/contains.md)  


##### [containsAll](../package-collection_collection/MapKeySet/containsAll.md)(Iterable&lt;Object?> other) bool

Returns whether this Set contains all the elements of <code>other</code>.   
_override_

##### [difference](../package-collection_collection/MapKeySet/difference.md)(Set&lt;Object?> other) Set&lt;E>

Returns a new set with the the elements of <a href="../package-collection_collection/MapKeySet-class.md">this</a> that are not in <code>other</code>. [...](../package-collection_collection/MapKeySet/difference.md)  
_override_

##### [elementAt](../package-collection_collection/MapKeySet/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/MapKeySet/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/MapKeySet/every.md)(bool test(E)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/MapKeySet/every.md)  
_inherited_

##### [expand](../package-collection_collection/MapKeySet/expand.md)&lt;T>(Iterable&lt;T> f(E)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/MapKeySet/expand.md)  
_inherited_

##### [firstWhere](../package-collection_collection/MapKeySet/firstWhere.md)(bool test(E), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/MapKeySet/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/MapKeySet/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/MapKeySet/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/MapKeySet/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/MapKeySet/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/MapKeySet/forEach.md)(void f(E)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [intersection](../package-collection_collection/MapKeySet/intersection.md)(Set&lt;Object?> other) Set&lt;E>

Returns a new set which is the intersection between <a href="../package-collection_collection/MapKeySet-class.md">this</a> and <code>other</code>. [...](../package-collection_collection/MapKeySet/intersection.md)  
_override_

##### [join](../package-collection_collection/MapKeySet/join.md)([String separator = '']) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/MapKeySet/join.md)  
_inherited_

##### [lastWhere](../package-collection_collection/MapKeySet/lastWhere.md)(bool test(E), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/MapKeySet/lastWhere.md)  
_inherited_

##### [lookup](../package-collection_collection/MapKeySet/lookup.md)(Object? element) E

Throws an <code>UnsupportedError</code> since there's no corresponding method for
<code>Map</code>s.   
_override_

##### [map](../package-collection_collection/MapKeySet/map.md)&lt;T>(T f(E)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/MapKeySet/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/UnmodifiableSetMixin/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/UnmodifiableSetMixin/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/MapKeySet/reduce.md)(E combine(E value, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/MapKeySet/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/UnmodifiableSetMixin/remove.md)(Object? value) bool

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [removeAll](../package-collection_collection/UnmodifiableSetMixin/removeAll.md)(Iterable elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [removeWhere](../package-collection_collection/UnmodifiableSetMixin/removeWhere.md)(bool test(E)) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [retainAll](../package-collection_collection/UnmodifiableSetMixin/retainAll.md)(Iterable elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [retainWhere](../package-collection_collection/UnmodifiableSetMixin/retainWhere.md)(bool test(E)) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [~~retype~~](../package-collection_collection/MapKeySet/retype.md)&lt;T>() Set&lt;T>

   


##### [singleWhere](../package-collection_collection/MapKeySet/singleWhere.md)(bool test(E), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/MapKeySet/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/MapKeySet/skip.md)(int n) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/MapKeySet/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/MapKeySet/skipWhile.md)(bool test(E)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/MapKeySet/skipWhile.md)  
_inherited_

##### [take](../package-collection_collection/MapKeySet/take.md)(int n) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/MapKeySet/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/MapKeySet/takeWhile.md)(bool test(E)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/MapKeySet/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/MapKeySet/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/MapKeySet/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/MapKeySet/toSet.md)() Set&lt;E>

Creates a <code>Set</code> containing the same elements as this iterable. [...](../package-collection_collection/MapKeySet/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/MapKeySet/toString.md)() String

Returns a string representation of this object.   


##### [union](../package-collection_collection/MapKeySet/union.md)(Set&lt;E> other) Set&lt;E>

Returns a new set which contains all the elements of <a href="../package-collection_collection/MapKeySet-class.md">this</a> and <code>other</code>. [...](../package-collection_collection/MapKeySet/union.md)  
_override_

##### [where](../package-collection_collection/MapKeySet/where.md)(bool test(E)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/MapKeySet/where.md)  
_inherited_

##### [whereType](../package-collection_collection/MapKeySet/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/MapKeySet/whereType.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/UnmodifiableSetMixin/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/UnmodifiableSetMixin/operator_equals.md)  
_inherited_





